# Backend Ledger API — Secure Double-Entry Transaction Service

A Node.js + Express + MongoDB microservice I built to model how real financial systems move money — not by mutating a balance field, but through an **immutable double-entry ledger**.

Users can register, open accounts, transfer funds, and check balances. Every transfer creates paired CREDIT / DEBIT ledger entries, uses idempotency keys to prevent double-charges, and runs inside MongoDB sessions for consistency.

---

## Why I Built This

I wanted hands-on experience with the kind of problems banking and fintech backends actually care about:

- Balance as a derived value, not a stored mutable field
- Idempotent APIs for safe retries
- JWT auth with proper logout (token blacklist)
- Immutable audit trails for money movement
- System-level funding flows (seed money into accounts)

---

## Tech Stack

| Layer | Technology |
|--------|------------|
| Runtime | Node.js |
| Framework | Express 5 |
| Database | MongoDB + Mongoose 9 |
| Auth | JWT, bcrypt, cookie + Bearer token |
| Email | Nodemailer (Gmail OAuth2) |
| Config | dotenv |

---

## Features

- User registration, login, and logout with JWT (3-day expiry)
- Token blacklist on logout with TTL auto-cleanup
- Account creation with `ACTIVE` / `FROZEN` / `CLOSED` status
- Balance computed as `CREDIT − DEBIT` from the ledger
- Idempotent peer-to-peer transfers with unique keys
- ACID-style multi-document transactions via MongoDB sessions
- System-user endpoint to inject initial funds
- Email notifications on registration and successful transfers

---

## Project Structure

```
backend-ledger/
├── server.js                 # App entry — DB connect + listen on :3000
├── src/
│   ├── app.js                # Express app & route mounting
│   ├── config/db.js          # MongoDB connection
│   ├── middleware/           # JWT auth + system-user guard
│   ├── routes/               # auth, accounts, transactions
│   ├── controllers/          # Request handlers & transfer flow
│   ├── models/               # user, account, transaction, ledger, blacklist
│   └── services/             # Email service (Nodemailer)
└── package.json
```

---

## Data Model (Core Idea)

| Model | Role |
|--------|------|
| **User** | Email, name, hashed password; optional `systemUser` flag |
| **Account** | Belongs to a user; status + currency (default INR) |
| **Transaction** | from → to, amount, status, unique `idempotencyKey` |
| **Ledger** | Immutable CREDIT/DEBIT rows linked to an account + transaction |
| **TokenBlacklist** | Logged-out JWTs (expire after 3 days) |

Money never lives as a raw `balance` field on the account. Balance is always derived from ledger history.

---

## API Overview

Base URL: `http://localhost:3000`

### Health
| Method | Endpoint | Auth | Description |
|--------|----------|------|-------------|
| GET | `/` | No | Service health check |

### Auth — `/api/auth`
| Method | Endpoint | Auth | Description |
|--------|----------|------|-------------|
| POST | `/register` | No | Create user, return JWT |
| POST | `/login` | No | Login, return JWT |
| POST | `/logout` | Optional | Blacklist token & clear cookie |

### Accounts — `/api/accounts`
| Method | Endpoint | Auth | Description |
|--------|----------|------|-------------|
| POST | `/` | Yes | Create account for logged-in user |
| GET | `/` | Yes | List my accounts |
| GET | `/balance/:accountId` | Yes | Get account balance |

### Transactions — `/api/transactions`
| Method | Endpoint | Auth | Description |
|--------|----------|------|-------------|
| POST | `/` | Yes | Transfer funds between accounts |
| POST | `/system/initial-funds` | System user | Seed funds into an account |

---

## Transfer Flow (High Level)

1. Validate `fromAccount`, `toAccount`, `amount`, `idempotencyKey`
2. Reject duplicate / in-progress transfers via idempotency key
3. Ensure both accounts are `ACTIVE`
4. Derive sender balance from ledger; reject if insufficient
5. Start MongoDB session
6. Create transaction (`PENDING`)
7. Write DEBIT ledger entry (sender)
8. Write CREDIT ledger entry (receiver)
9. Mark transaction `COMPLETED` and commit
10. Send success email to the sender

---

## Getting Started

### Prerequisites

- Node.js (v18+ recommended)
- MongoDB instance (local or Atlas)
- Gmail OAuth2 credentials (for email; optional if you skip that path)

### Setup

```bash
git clone <your-repo-url>
cd backend-ledger
npm install
```

Create a `.env` file in the root:

```env
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_jwt_secret

EMAIL_USER=your_gmail
CLIENT_ID=your_google_oauth_client_id
CLIENT_SECRET=your_google_oauth_client_secret
REFRESH_TOKEN=your_google_oauth_refresh_token
```

### Run

```bash
# development (nodemon)
npm run dev

# production
npm start
```

Server runs on **http://localhost:3000**.

---

## Example Requests

### Register

```http
POST /api/auth/register
Content-Type: application/json

{
  "name": "Ujjwal",
  "email": "ujjwal@example.com",
  "password": "secret123"
}
```

### Create Account

```http
POST /api/accounts
Authorization: Bearer <token>
```

### Transfer

```http
POST /api/transactions
Authorization: Bearer <token>
Content-Type: application/json

{
  "fromAccount": "<accountId>",
  "toAccount": "<accountId>",
  "amount": 500,
  "idempotencyKey": "unique-key-001"
}
```

### Check Balance

```http
GET /api/accounts/balance/<accountId>
Authorization: Bearer <token>
```

---

## What I Focused On

- **Correctness over shortcuts** — balances come from ledger math, not a mutable field
- **Safe retries** — idempotency keys stop duplicate transfers
- **Auth that actually logs out** — JWT blacklist with TTL
- **Clear domain boundaries** — routes → controllers → models → services

---

## Author

**Ujjwal Kumar Singh**

Built as a backend/fintech systems project to practice ledger design, auth, and transactional APIs.
