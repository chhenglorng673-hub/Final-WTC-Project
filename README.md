# Gossip Girl — Lipstick E-commerce

React (Vite) frontend + Firebase backend (Auth, Firestore, Storage), with
three user roles: **customer**, **staff**, **admin**.

## 1. Firebase project setup

1. Go to the [Firebase Console](https://console.firebase.google.com) → Create project.
2. Enable **Authentication** → Sign-in method → Email/Password.
3. Enable **Firestore Database** (start in production mode).
4. Enable **Storage** (for product images).
5. Project Settings → Your apps → add a Web app → copy the config values.
6. Copy `.env.example` to `.env` and paste in those values.

## 2. Install & run

```bash
npm install
npm run dev
```

## 3. Deploy Firestore rules

```bash
npm install -g firebase-tools
firebase login
firebase init firestore   # point it at this project, keep firestore.rules
firebase deploy --only firestore:rules
```

## 4. Creating your first admin

New sign-ups always get the `customer` role (see `AuthContext.register`).
To promote your first admin: register a normal account, then in the
Firebase Console → Firestore → `users/{your-uid}`, manually change
`role` to `admin`. After that, you can manage roles from the Admin
Dashboard's Users table.

## 5. Payments (Stripe)

The Cart page calls `VITE_CREATE_CHECKOUT_SESSION_URL`, which should point
to a Firebase Cloud Function that creates a Stripe Checkout Session using
your Stripe **secret** key (never expose the secret key in the React app).
That function isn't included here yet — it needs its own deploy with the
`firebase-functions` + `stripe` npm packages. Ask me for it once you're
ready to wire up payments, and I'll scaffold `functions/index.js` for you.

## 6. Folder structure

```
src/
  firebase/config.js       Firebase init
  contexts/AuthContext.jsx Auth state + role lookup, login/register/reset
  contexts/CartContext.jsx Cart state
  components/              Navbar, ProductCard, ProtectedRoute
  pages/                   Public pages (Home, Shop, Cart, etc.)
  pages/dashboard/         Role-gated dashboards
firestore.rules            Server-side access control by role
```

## 7. Roles recap

| Role     | Can do |
|----------|--------|
| customer | Browse, buy, view own orders |
| staff    | + manage products, update order status |
| admin    | + manage user roles |
