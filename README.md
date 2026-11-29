# Stupid Designs (`https://stupiddesigns.com`)
Documentation for the Stupid Designs website

A full-stack parody e-commerce application showcasing deliberately bad software practices, absurd system-design concepts, and satirical tech products, paired with a Spring Boot backend and React frontend.

## Overview

- **Frontend (`Useless Products Frontend`):** React storefront for browsing satirical products, categories, and search results, managing a shopping cart, stepping through delivery and payment selection, and viewing a humorous order confirmation, alongside corporate-life hacks, jokes, complexity guides, and fictional system-design examples. (https://github.com/barch0206/Useless-products-frontend)
- **Backend (`Useless-Products-Backend`):** Spring Boot service providing a PostgreSQL-backed product catalog, pagination, filtering, search, random sampling, JWT + refresh-token authentication with Argon2id, Bucket4j rate limiting, per-user carts, and stock-aware simulated checkout.
(https://github.com/barch0206/Useless-Products-Backend)

## Tech Stack

| Layer | Technologies |
|---|---|
| Frontend | React, local JSON/data modules, Docker, Nginx |
| Backend | Java 17+, Spring Boot 3.2, Spring Web, Spring Security, JPA/Hibernate, PostgreSQL, OAuth2 JWT, Argon2id, Bucket4j, Maven |
| Deployment | Docker, Nginx, Maven |

## Frontend Architecture & Flow

- Entry point in `index.js` mounts `App.js` to coordinate navigation and site sections.
- Product, category, and search views load catalog data from local JSON and data modules.
- Product and cart helper modules handle item additions, quantity updates, and cart totals through delivery selection, payment selection, and order confirmation.
- Dedicated components provide themed editorial sections, jokes, complexity guides, and humorous system-design demonstrations.
- Supports local execution and containerized serving via Docker and Nginx.

## Backend API Summary

Base URL: `http://localhost:8080`  
Protected routes require: `Authorization: Bearer <accessToken>`

### Catalog Endpoints (`/api/v1`)

- `GET /api/v1/health` — Returns service health status.
- `GET /api/v1/products` — Lists products with `offset` (default `0`), `limit` (default `10`, max `20`), `category`, and `featured` filters.
- `GET /api/v1/products/random` — Returns random products with `total` (default `10`, max `50`) and optional `excludeId`.
- `GET /api/v1/products/search` — Searches products by required query `q` and optional `limit` (default `10`, max `20`).
- `GET /api/v1/products/{slug}` — Fetches a single product by slug (`404` if not found).
- `GET /api/v1/products/exhibit` — Returns one randomly selected product.

### Authentication Endpoints

- `POST /register` — Registers a user and returns an access token, refresh token, and user profile (`201`).
- `POST /login` — Authenticates a user and returns an access token, refresh token, and user profile (`200`).
- `GET /me` — Returns the authenticated user profile.
- `POST /refresh` — Issues a new access and refresh token pair from a refresh token.
- `POST /logout` — Invalidates a refresh token (`204`).

### Cart & Checkout Endpoints (`/api/v1`, Authenticated)

- `GET /api/v1/cart` — Returns the current user's cart items, line totals, and `totalPriceCents`.
- `PUT /api/v1/cart/items/{productId}` — Sets item quantity and returns the updated cart.
- `DELETE /api/v1/cart/items/{productId}` — Removes an item from the cart (`204`).
- `DELETE /api/v1/cart` — Clears all items from the cart (`204`).
- `POST /api/v1/checkout` — Atomically computes fulfilled vs. unfulfilled quantities, decrements stock, keeps unfulfilled quantities in the cart, and reports refund amounts without processing external payments.

### Error Responses

- `400 Bad Request` — Invalid input or parameter limits
- `401 Unauthorized` — Missing or invalid authentication credentials
- `404 Not Found` — Unknown active product or resource
- `429 Too Many Requests` — Catalog rate limit exceeded
- `500 Internal Server Error` — Unexpected server error

## Key Engineering Highlights

- End-to-end full-stack architecture pairing a React storefront flow with a Spring Boot and PostgreSQL backend.
- Token-based authentication combining JWT access tokens, opaque refresh tokens, and Argon2id password hashing.
- Rate-limited catalog access via Bucket4j and atomic stock-aware checkout calculations.
- Containerized setup designed for local runs and Docker/Nginx deployment.
