# Hotel System

Full-stack hotel management system with booking, room management, 
check-in/out, and payment processing.

---

## Stack

Go · PostgreSQL · Vue 3 · TypeScript · Tailwind CSS · Docker

---

## Features

- Room management — add, update, availability tracking
- Booking system — reservations with conflict detection
- Check-in / Check-out — guest flow management
- Payments — M-Pesa (Daraja API) and card payments
- Admin dashboard — built with Vue 3 + TypeScript

---

## Quick Start

**Prerequisites:** Go 1.22+, PostgreSQL 15+, Node.js 18+

```bash
git clone https://github.com/0xkimani/Hotel-System.git
cd Hotel-System
cp .env.example .env   # fill in your credentials
make migrate
make run
```

Frontend:
```bash
cd frontend
npm install
npm run dev
```

---

## Environment Variables

See `.env.example` for full list.

| Variable | Description |
|----------|-------------|
| `DATABASE_URL` | PostgreSQL DSN |
| `MPESA_CONSUMER_KEY` | Daraja API key |
| `MPESA_CONSUMER_SECRET` | Daraja API secret |
| `JWT_SECRET` | Min 32 chars |
| `APP_ENV` | `development` or `production` |

---

## License

MIT © 2026 Hotel System