# Sulfire Site

Catalog website for Sulfire fire-safety products, with contact, login, and admin screens.

Live site: https://www.sulfire.com.br/

## Screenshot

TODO: add a screenshot of the live site.

## Features

- Multi-page product and company pages
- Admin login and catalog management screens
- Contact form
- Calls the Sulfire API at `https://api.sulfire.com.br`

## Tech Stack

- React 18, TypeScript, Vite
- React Router, TanStack Query, Axios
- MUI and Tailwind CSS
- Firebase client SDK
- Motion

## Getting Started

```bash
npm install
npm run dev
```

The Vite dev server is configured on port 8080.

Create a `.env` file with the Firebase client variables used in the code:

- `VITE_FIREBASE_API_KEY`
- `VITE_FIREBASE_AUTH_DOMAIN`
- `VITE_FIREBASE_PROJECT_ID`
- `VITE_FIREBASE_STORAGE_BUCKET`
- `VITE_FIREBASE_MESSAGING_SENDER_ID`
- `VITE_FIREBASE_APP_ID`
- `VITE_FIREBASE_MEASUREMENT_ID`

Build with `npm run build`.

## Project Status

The site is live on the company domain. Catalog data comes from `api.sulfire.com.br`.
