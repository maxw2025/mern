# MERN Workout Tracker

A full-stack workout tracking app built with MongoDB, Express, React, and Node.js.

## Features

- User registration and login with JWT authentication
- Create, view, and delete workout records
- React Context API for state management

## Tech Stack

- Frontend: React 19, React Router v7
- Backend: Node.js, Express
- Database: MongoDB Atlas
- Auth: JWT, bcrypt

## Getting Started

### Backend

```bash
cd backend
npm install
```

Create `backend/.env`:

```
PORT=4000
MONGO_URI=your_mongodb_atlas_connection_string
SECRET=your_jwt_secret
```

```bash
npm run dev
```

### Frontend

```bash
cd frontend
npm install
npm start
```

App runs at `http://localhost:3000`

## API Endpoints

| Method | Endpoint          | Auth |
| ------ | ----------------- | ---- |
| POST   | /api/user/signup  | No   |
| POST   | /api/user/login   | No   |
| GET    | /api/workouts     | Yes  |
| POST   | /api/workouts     | Yes  |
| DELETE | /api/workouts/:id | Yes  |

## Author

Max W — [GitHub](https://github.com/maxw2025)
