# Blog App with Microservices

A full-stack blog platform built with a microservices architecture.

## Tech Stack

- Frontend: Next.js 15, React 19, TypeScript, Tailwind CSS
- User Service: Node.js, Express, TypeScript, MongoDB, Google OAuth
- Author Service: Node.js, Express, TypeScript, PostgreSQL (Neon), Cloudinary, RabbitMQ, Gemini AI
- Blog Service: Node.js, Express, TypeScript, PostgreSQL (Neon), Redis, RabbitMQ

## Project Structure

```text
blog-microservice-project/
  frontend/
  services/
    user/
    author/
    blog/
```

## Architecture Overview

- `frontend` calls all backend services directly via HTTP.
- `user` handles auth and user profiles.
- `author` handles blog creation/update/delete and AI writing helpers.
- `blog` handles blog reads, comments, saved blogs, and caching.
- `author` publishes cache invalidation events to RabbitMQ.
- `blog` consumes RabbitMQ events and refreshes Redis cache.

## Default Local Ports

- Frontend: `3000`
- User service: `5000`
- Author service: `5001`
- Blog service: `5002`

These values are expected by the frontend constants in `frontend/src/context/AppContext.tsx`.

## Prerequisites

Install and run the following locally:

- Node.js 18+
- npm
- MongoDB (for user service)
- PostgreSQL / Neon database (for author + blog services)
- Redis
- RabbitMQ
- Cloudinary account
- Google OAuth credentials
- Gemini API key (for AI endpoints)

## Environment Variables

Create `.env` files in each service directory.

### `services/user/.env`

```env
PORT=5000
MONGO_URI=mongodb://127.0.0.1:27017
JWT_SEC=replace_with_jwt_secret

Cloud_Name=replace_with_cloudinary_cloud_name
Cloud_Api_Key=replace_with_cloudinary_api_key
Cloud_Api_Secret=replace_with_cloudinary_api_secret

Google_Client_id=replace_with_google_client_id
Google_client_secret=replace_with_google_client_secret
```

### `services/author/.env`

```env
PORT=5001
DB_URL=replace_with_neon_or_postgres_connection_url
JWT_SEC=replace_with_jwt_secret

Cloud_Name=replace_with_cloudinary_cloud_name
Cloud_Api_Key=replace_with_cloudinary_api_key
Cloud_Api_Secret=replace_with_cloudinary_api_secret

Rabbimq_Host=localhost
Rabbimq_Username=guest
Rabbimq_Password=guest

Gemini_Api_Key=replace_with_gemini_api_key
```

### `services/blog/.env`

```env
PORT=5002
DB_URL=replace_with_neon_or_postgres_connection_url
JWT_SEC=replace_with_jwt_secret

REDIS_URL=redis://127.0.0.1:6379
USER_SERVICE=http://localhost:5000

Rabbimq_Host=localhost
Rabbimq_Username=guest
Rabbimq_Password=guest
```

## Installation

Install dependencies in each app:

```bash
cd frontend && npm install
cd ../services/user && npm install
cd ../author && npm install
cd ../blog && npm install
```

## Run in Development

Start each service in separate terminals.

### 1) User service

```bash
cd services/user
npm run dev
```

### 2) Author service

```bash
cd services/author
npm run dev
```

### 3) Blog service

```bash
cd services/blog
npm run dev
```

### 4) Frontend

```bash
cd frontend
npm run dev
```

Open `http://localhost:3000`.

## Build for Production

Run in each service/frontend as needed:

```bash
npm run build
npm start
```

## API Summary

### User service (`/api/v1`)

- `POST /login`
- `GET /me`
- `GET /user/:id`
- `POST /user/update`
- `POST /user/update/pic`

### Author service (`/api/v1`)

- `POST /blog/new`
- `POST /blog/:id`
- `DELETE /blog/:id`
- `POST /ai/title`
- `POST /ai/descripiton` (spelling is as implemented)
- `POST /ai/blog`

### Blog service (`/api/v1`)

- `GET /blog/all`
- `GET /blog/:id`
- `POST /comment/:id`
- `GET /comment/:id`
- `DELETE /comment/:commentid`
- `POST /save/:blogid`
- `GET /blog/saved/all`

## Notes

- CORS is enabled on all services.
- Blog and author services auto-create SQL tables at startup if needed.
- Redis is used for blog list/single-blog caching.
- RabbitMQ is used for cache invalidation messaging.
