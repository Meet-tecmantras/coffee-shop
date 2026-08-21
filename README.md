# Brew & Bloom Coffee Shop

A full-stack coffee shop storefront for coffee beans, brewing tools, machines, ready-to-drink coffee, and coffee education.

## Features

- Responsive React storefront with home, shop, journal, product detail, cart count, and admin views.
- Product catalog filtering and search.
- In-memory Express API for products and blog posts.
- Admin forms to publish products and blog posts while the server is running.
- Vite frontend proxy and backend health check.

## Run locally

```bash
npm install
npm run dev
```

Open the Vite URL shown in the terminal. The backend runs on `http://localhost:3001`.

Data is stored in memory and resets when the backend restarts. Replace the arrays in `backend/server.ts` with a database when persistent storage is needed.
