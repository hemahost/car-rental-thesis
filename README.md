# Car Rental Platform

Full-stack car rental application where users can search, book and pay for cars, or describe what they need to an AI assistant and get a recommendation from the cars that are actually available.

Bachelor's thesis project, BSc Computer Science, Eötvös Loránd University (2026).

## Features

**Customers**
- Browse and filter cars, save favorites and write reviews
- Check availability by date and book a car
- Pay with Stripe; cancelling a paid booking triggers a refund
- Unpaid bookings expire after 3 minutes, so cars are not blocked

**Accounts and security**
- Email and password login with JWT, password reset by email
- Google and GitHub login (OAuth)
- Two-factor authentication with an authenticator app (TOTP)
- Separate user and admin roles

**Admin dashboard**
- Statistics and management of cars, users and bookings

**AI assistant**
- Answers questions such as "a 7-seat SUV under 100 per day from 10 to 14 May"
## How the AI assistant works

```mermaid
flowchart LR
    A[User message] --> B[OpenAI extracts filters as JSON]
    B --> C[Backend validates filters]
    C --> D[(PostgreSQL: matching, available cars)]
    D --> E[OpenAI writes a recommendation]
    E --> F[Answer and car cards]
```

- **Real cars only:** the database selects the cars, and the model is instructed to recommend only from that list.
- **Validated output:** extracted values are checked before they reach the database query. Dates, horsepower and mileage are also parsed in code.
- **Fallbacks:** if the recommendation call is slow or fails, the backend builds the answer itself from the database results.
- **Stays on topic:** unrelated questions are redirected to car rental.

## Tech stack

| Part | Technology |
| --- | --- |
| Frontend | Angular 21, TypeScript, SCSS |
| Backend | Node.js, Express, TypeScript |
| Database | PostgreSQL 16, Prisma |
| Authentication | JWT, Passport (Google, GitHub), TOTP |
| Integrations | OpenAI API, Stripe, Nodemailer |
| API docs and tests | Swagger, Postman, Node test runner, Vitest |
## Run it locally

You need Node.js, npm and Docker. Angular 21 requires a recent Node.js version (22 LTS or newer is the simplest choice).

```bash
git clone https://github.com/hemahost/car-rental-thesis.git
cd car-rental-thesis

# Database
docker compose up -d

# Backend: http://localhost:3000
cd backend
cp .env.example .env      # then fill in your own values
npm install
npx prisma db push
npm run seed              # sample cars; deletes existing cars and bookings
npm run dev
```

In a second terminal, from the project root:

```bash
# Frontend: http://localhost:4200
cd frontend
npm install
npm start
```

The AI assistant, payments, social login and emails need your own OpenAI, Stripe, Google/GitHub and SMTP credentials in `.env`. Use Stripe test keys.

The seed script creates a local demo admin account and prints its login. Do not use it in production.

- **API documentation:** http://localhost:3000/api-docs
- **Postman collection:** `postman/`

## Tests

```bash
cd backend && npm test
cd frontend && npm test
```

Run each command from the project root. Backend tests cover authentication rules, booking expiration, booking helpers and the assistant's filter handling.

## Project structure

```
backend/    Express API, Prisma schema, tests
frontend/   Angular application
postman/    API collection and environment
```

## Author

Mahammad Handamzada: [Portfolio](https://mahammad-handamzada.vercel.app) | [LinkedIn](https://www.linkedin.com/in/mahammadhandamzada/)

## License

[MIT](LICENSE)
