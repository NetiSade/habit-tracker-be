# Habit Tracker API

The Node.js backend for my habit tracker. It handles accounts, habits and a daily activity log, and serves the React Native client in [habit-tracker-mobile](https://github.com/NetiSade/habit-tracker-mobile) and the web client in [habit-tracker-web](https://github.com/NetiSade/habit-tracker-web).

## Features

- **Auth:** sign up, email verification, login, forgot and reset password
- **JWT sessions:** short-lived access tokens (15 minutes) and refresh tokens (7 days), passwords hashed with bcrypt
- **Habits:** create, rename, reorder by priority and soft delete (a deleted habit can come back with its history)
- **Daily tracking:** mark a habit done or not done for a given date, stored as an activity log
- **Summary:** completed vs. active habits for each day in a date range
- **Hardening:** Helmet headers, rate limiting (100 requests per 15 minutes per IP), request size limits, CORS allow list
- **Health check:** `/health` reports the MongoDB connection state, and the server keeps retrying when the database is down

## Tech stack

Node.js, Express, TypeScript, MongoDB with Mongoose, JSON Web Tokens, bcrypt, Resend for email, deployed on Vercel.

## API

| Method | Path | Description |
| --- | --- | --- |
| POST | `/auth/register` | Create an account and send a verification email |
| POST | `/auth/verify-email` | Verify the email address |
| POST | `/auth/login` | Get an access token and a refresh token |
| POST | `/auth/refresh-token` | Get a new access token |
| GET | `/auth/verify-token` | Check that the current token is valid |
| POST | `/auth/forgot-password` | Email a password reset link |
| POST | `/auth/reset-password` | Set a new password |
| GET | `/habits/:userId?date=` | Habits for a day, with done status |
| POST | `/habits` | Create a habit |
| PUT | `/habits/:userId` | Rename or reorder habits in one bulk write |
| POST | `/habits/:userId/:habitId/toggle` | Mark a habit done or not done for a date |
| DELETE | `/habits/:habitId` | Soft delete a habit |
| GET | `/habits/:userId/summary?start_date=&end_date=` | Daily summary for a date range |
| GET | `/health` | Server and database status |

## Running locally

```bash
npm install
npm run dev
```

Create a `.env` file (it is not committed) with:

```
MONGODB_URI=
JWT_SECRET=
REFRESH_TOKEN_SECRET=
RESEND_API_KEY=
EMAIL_VERIFICATION_URL=
PASSWORD_RESET_URL=
WEB_APP_ORIGIN=
PORT=3000
```

`npm run build` compiles to `dist/`, and `npm start` runs the compiled server.
