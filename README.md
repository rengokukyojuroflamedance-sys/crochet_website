# Crochet Creations — Vite + React + Tailwind Starter

This project is a minimal, ready-to-run frontend + demo checkout for a crochet shop.

## Features
- Vite + React app
- Tailwind CSS styling
- Product list, cart, demo checkout (no real payments)
- Gallery, contact, newsletter UI
- Deployment notes included

## Quick start

1. Install dependencies:
```bash
npm install
# or
yarn
```

2. Initialize Tailwind (if needed) — already configured in this repo.

3. Run development server:
```bash
npm run dev
```

4. Build for production:
```bash
npm run build
```

## Adding real payments (Stripe)
This project includes a simulated payment flow. To accept real payments:
- Create a Stripe account and a server endpoint that creates PaymentIntents.
- Use official Stripe docs: https://stripe.com/docs/payments/accept-a-payment
- Example server code (simple Express + Stripe) is provided in `server/README.md`.

## Backend (optional)
A simple Express server scaffold is included under `/server` with instructions to wire Stripe / email sending.

## Deploy
- Netlify/Vercel: connect your repo and deploy — Vite apps work out of the box.
- GitHub Pages: use `gh-pages` or build and upload `dist` folder.

Enjoy! — If you want, I can:
- Integrate Stripe server code and test keys.
- Deploy to Netlify / Vercel for you.
- Replace placeholder images and texts with your branding.


## Added features (admin, firebase, payments, instagram)

- Admin panel scaffold at `/admin` (uses Firestore). Configure Firebase and enable Firestore rules.
- Firebase config placeholder: `src/firebase.js`. Use Vite env variables (VITE_FIREBASE_*).
- Server endpoints in `server/index.js`:
  - POST /api/create-payment-intent  (Stripe PaymentIntent) - expects {amount}
  - POST /api/razorpay-order         (Razorpay order) - expects {amount}
  - GET  /api/instagram              (fetch Instagram posts) - needs INSTAGRAM_ACCESS_TOKEN env var
- Add your SVG logo to `public/logo.svg` and reference it from the frontend.
- To enable automated deployments, use the supplied GitHub Actions workflow (see .github/).
