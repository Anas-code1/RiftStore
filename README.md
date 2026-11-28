# RiftStore — Storefront and Catalog API

> An e-commerce prototype pairing a React shopping interface with a separate product and category API.

## Technology

- **Storefront:** React 19, Vite, Tailwind CSS, React Router, Axios
- **API:** Node.js, Express, MongoDB/Mongoose
- **Feedback:** `react-hot-toast`

## Context and features

RiftStore explores a product-browsing and cart experience. The storefront includes home, product-detail, and cart routes, with cart state shared through React context. A separately located API project exposes product and category routes backed by MongoDB.

## Repository layout

- `rift-com/` — Vite/React storefront (`npm run dev`, `npm run build`)
- `khareedo-api/aboubakarch-khareedo-api/` — Express/Mongoose API (`npm run dev` or `npm start`)

Run `npm install` in each project directory before starting it. Configure the API's MongoDB connection using local environment settings; do not commit credentials. No payment processing or end-to-end deployment configuration is documented here.

## Scope

The cart behavior is demonstrated in the client. No verified purchase, payment, conversion, or performance metrics are available.