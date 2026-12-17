# E-commerce: React + Node.js + MongoDB

Fullstack study project: a product catalog with a REST API and a shopping cart.

## Stack

- **Frontend:** React 18, TypeScript, Vite, Tailwind CSS, React Router, Axios
- **Backend:** Node.js, Express, Mongoose (MongoDB)

## Features

- Product CRUD (list, view, create, edit and delete) through the REST API
- Shopping cart with shared state in React Context
- Product form with required-field validation, currency mask and toast feedback

## Architecture

- **Backend** (`ecommerce-backend/`): layered structure, routes → controllers → services → Mongoose models, with route paths and status messages kept as constants.
- **Frontend** (`ecommerce-frontend/`): `core/` (routes, API client, context), `pages/` (home, product, cart, error) and `shared/` (reusable form and UI components).

## API

| Method | Path | Description |
|---|---|---|
| GET | `/product` | List products |
| GET | `/product/:id` | Get one product |
| POST | `/product/create` | Create a product |
| PUT | `/product/:id` | Update a product |
| DELETE | `/product/:id` | Delete a product |

## Running locally

Requirements: Node.js and a local MongoDB.

```bash
# backend (http://localhost:3001)
cd ecommerce-backend
cp .env.example .env   # set DBNAME
npm install
npm run dev

# frontend (http://localhost:5173)
cd ecommerce-frontend
npm install
npm run dev
```
