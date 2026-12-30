# Bistro Boss Server

Backend API for a restaurant ("Bistro Boss") practice project, built while learning Express, MongoDB, JWT, and Stripe (2023). The whole server is a single `index.js` file, with `vercel.json` for deployment.

Main routes:

- `GET /menu`, `GET /reviews` — list menu items and reviews
- `POST /user`, `GET /users`, `GET /users/admin/:email`, `PATCH /user/admin/:id` — users and admin role
- `POST /jwt` — issue a JWT; protected routes check it with a `verifyJWT` middleware, admin routes also use `verifyAdmin`
- `GET /carts`, `POST /carts`, `DELETE /carts/:id` — cart items
- `POST /items`, `DELETE /item/:id` — admin menu management
- `POST /create-payment-intent`, `POST /payment` — Stripe card payment intent and recording a payment (also clears the paid cart items)
- `GET /user-stats` — counts of users/products/orders and total revenue

Data lives in MongoDB collections: `user`, `menu`, `reviews`, `carts`, `payment`.

## Tech

Node.js, Express 4, MongoDB Node driver 5, `jsonwebtoken`, Stripe, `cors`, `dotenv`.

## Run

Create a `.env` file with `DB_USER`, `DB_PASSWORD`, `JWT_SECRETE_TOKEN`, and `STRIPE_PAYMENT_KEY` (optionally `PORT`, defaults to 5000), then:

```bash
npm install
npm start
```

> Learning/practice project, kept for reference. It is a single-file learning server, not production-hardened (for example, some routes have no auth checks).
