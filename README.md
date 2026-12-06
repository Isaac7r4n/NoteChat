# NoteChat

A secure messaging web application built with the MERN stack, developed as my final-year university project.

## Features

- User registration and login
- Secure authentication with JWT access tokens and refresh tokens
- Passwords hashed with bcrypt
- One-to-one conversations with message history
- Indexed MongoDB queries for fast message loading

## Tech stack

- **Frontend:** React (deployed on Vercel)
- **Backend:** Node.js, Express (deployed on Render)
- **Database:** MongoDB with Mongoose

## Project structure

```
backend/    Express API, authentication, Mongoose models
frontend/   React client
```

## Run locally

**Backend**
```bash
cd backend
npm install
npm start
```

Create a `.env` file in `backend/`:
```
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_access_token_secret
JWT_REFRESH_SECRET=your_refresh_token_secret
```

**Frontend**
```bash
cd frontend
npm install
npm start
```
