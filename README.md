# GroupIT

REST API for an event-planning app: users create events, invite participants, track what each guest brings and hire service providers. Built with Express and Prisma between August and October 2022, with a Vercel deployment update in September 2023.

## Features

- Sign up and log in with bcrypt-hashed passwords and a JWT stored in an httpOnly cookie (30 minute expiry).
- Create, update and delete events; add or remove participants, who can confirm attendance or leave an event.
- Shared item lists per event: the host sets what is needed and each participant records what they bring.
- Service providers (catering, furniture, entertainment and more) with a minimum headcount and price, which can be attached to events.
- Relational data model managed with Prisma migrations, with cascading deletes.

## Tech stack

- Node.js 18, Express 4
- Prisma ORM (the schema targets MySQL)
- jsonwebtoken, bcrypt, cookie-parser, cors
- Nodemailer
- Deployed on Vercel (`vercel.json`)

## Getting started

Create a `.env` file with the variables listed below, then run:

```bash
npm install
npm run build          # prisma migrate deploy && prisma generate
npm run dev            # nodemon index.js, or `npm start` for node index.js
```

Environment variables:

- `DATABASE_URL`: database connection string used by Prisma
- `SECRET_KEY`: secret used to sign and verify JWTs
- `EMAIL_KEY`: password for the Gmail account used by Nodemailer
- `PORT`: optional, defaults to 5000

Note: the committed migration history was generated against PostgreSQL, while `prisma/schema.prisma` now uses MySQL. On a fresh MySQL database, `npx prisma db push` may be needed instead of `migrate deploy`.

## API

All routes take and return JSON. Routes marked "auth" require the `access_token` cookie.

| Base path | Main routes |
| --- | --- |
| `/auth` | `POST /login`, `GET /logout`, `GET /getSession` (auth) |
| `/user` | `POST /` (sign up), `GET /all`, `GET /getUser`, `PUT /password`, `DELETE /` (auth) |
| `/event` | `GET /all`, `GET /own`, `POST /getEvent`, `POST /participants`, `POST /`, `PUT /`, `DELETE /`, `POST /addUser`, `DELETE /user`, `PUT /confirm`, `DELETE /quit` |
| `/itemList` | `POST /toBring`, `POST /brought`, `POST /setToBring`, `POST /setBrought` |
| `/provider` | `GET /all`, `GET /`, `GET /myServices`, `POST /create`, `PUT /update`, `DELETE /`, `POST /add`, `DELETE /event`, `GET /providersOfEvent`, `GET /eventsOfProvider` |
