# MERN Project — Campus Connect

Campus Connect — a MERN stack social feed tailored for campus communities. Premium UI, JWT auth, posts, and profiles.

## Overview
- Frontend: React + Vite
- Backend: Node.js + Express
- Database: MongoDB (Mongoose models included)
- Auth: JWT-based authentication

This repository contains a sample campus social app with features to register/login users, create and view posts, and manage user profiles.

## Features
- Authentication (register/login) with JWT
- Create, list and like posts
- Editable user profile
- Clean, responsive premium glassmorphism UI

## Quickstart (development)

1. Install dependencies for backend and frontend

```bash
# Backend
cd backend
npm install

# Frontend
cd ../frontend
npm install
```

2. Environment variables (backend)

Create a `.env` file in `backend/` with at least:

```
PORT=5000
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_jwt_secret
```

3. Run backend and frontend

```bash
# start backend (nodemon recommended)
cd backend
npm run dev

# in another terminal, run frontend
cd ../frontend
npm run dev
```

4. Open the frontend at `http://localhost:5174` and backend at `http://localhost:5000` (API prefix `/api`).

## Production build

```bash
cd frontend
npm run build

# Serve static files or deploy to hosting
```

## Project structure

- `backend/` — Express server, controllers, routes, models
- `frontend/` — React + Vite application, components, pages

## API Endpoints (examples)
- `POST /api/auth/register` — register user
- `POST /api/auth/login` — login, receive JWT
- `GET /api/posts` — list posts
- `POST /api/posts/create` — create a post (protected)
- `GET /api/user/profile` — get current user profile (protected)
- `PUT /api/user/update` — update profile (protected)

## Notes
- Make sure MongoDB is reachable from your environment (set `MONGO_URI`).
- For production, use a stronger `JWT_SECRET` and HTTPS.

## License
MIT