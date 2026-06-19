# Investment Portfolio Tracker

A full-stack web application for tracking stock and mutual fund investments, calculating profit/loss, and visualizing portfolio performance.

## Overview

Users sign up, log in, and add holdings (stocks or mutual funds) to their portfolio. The app records buy/sell transactions, automatically maintains weighted-average cost basis per holding, fetches/refreshes current market prices, and computes unrealized profit & loss. A dashboard visualizes asset allocation and historical portfolio value using Chart.js.

## Tech Stack

**Frontend:** React 18, React Router, Context API (state management), Axios, Chart.js (react-chartjs-2), plain CSS (custom design system, no framework lock-in)

**Backend:** Node.js, Express, PostgreSQL, Prisma ORM, JWT authentication, bcrypt for password hashing

**Deployment:** Frontend → Vercel/Netlify. Backend → Render/Railway/Heroku. Database → Supabase/Neon/Railway Postgres.

## Project Structure

```
/portfolio-tracker
├── README.md
├── backend/
│   ├── prisma/
│   │   └── schema.prisma
│   ├── src/
│   │   ├── index.js
│   │   ├── config/db.js
│   │   ├── routes/ (auth, holdings, transactions, portfolio)
│   │   ├── controllers/ (matching controllers)
│   │   ├── middleware/auth.js
│   │   └── utils/pnlCalculator.js
│   ├── package.json
│   └── .env.example
└── frontend/
    ├── src/
    │   ├── App.jsx, main.jsx
    │   ├── context/AuthContext.jsx
    │   ├── pages/ (Login, Signup, Dashboard, Holdings, Transactions)
    │   ├── components/ (Navbar, HoldingCard, AddHoldingModal, TransactionTable, ProtectedRoute)
    │   ├── charts/ (AllocationPieChart, PerformanceLineChart)
    │   └── services/api.js
    ├── package.json
    └── vite.config.js
```

## Database Schema

**User**: id, name, email (unique), passwordHash, createdAt
**Holding**: id, userId, symbol, name, type (STOCK | MUTUAL_FUND), quantity, avgBuyPrice, currentPrice, createdAt
**Transaction**: id, userId, holdingId, type (BUY | SELL), quantity, price, transactionDate, createdAt

Relationships: User 1—N Holding, User 1—N Transaction, Holding 1—N Transaction.

## API Endpoints

### Auth
| Method | Endpoint | Description |
|---|---|---|
| POST | /api/auth/signup | Register new user, returns JWT |
| POST | /api/auth/login | Authenticate, returns JWT |
| GET | /api/auth/me | Get current logged-in user (protected) |

### Holdings (all protected)
| Method | Endpoint | Description |
|---|---|---|
| GET | /api/holdings | List all holdings for logged-in user |
| POST | /api/holdings | Add a new holding |
| PUT | /api/holdings/:id | Update a holding (e.g. refresh price) |
| DELETE | /api/holdings/:id | Remove a holding |

### Transactions (all protected)
| Method | Endpoint | Description |
|---|---|---|
| GET | /api/transactions | List all transactions (most recent first) |
| POST | /api/transactions | Record a BUY/SELL — auto-updates the holding's quantity & weighted-average price |

### Portfolio (all protected)
| Method | Endpoint | Description |
|---|---|---|
| GET | /api/portfolio/summary | Total invested, current value, total P/L, P/L % |
| GET | /api/portfolio/allocation | Data for the allocation pie chart |
| GET | /api/portfolio/performance | Time series of portfolio value for the line chart |

## P/L Calculation Logic

```
currentValue   = quantity * currentPrice
investedValue  = quantity * avgBuyPrice
unrealizedPnL  = currentValue - investedValue
pnlPercent     = (unrealizedPnL / investedValue) * 100
```

On each BUY, the holding's `avgBuyPrice` is recalculated as a quantity-weighted average of the old position and the new purchase. On each SELL, quantity is reduced and realized P/L is computed against the existing average cost, leaving `avgBuyPrice` unchanged for the remaining shares.

## Setup & Installation

### Prerequisites
Node.js 18+, PostgreSQL 14+ running locally or a cloud connection string.

### Backend
```bash
cd backend
npm install
cp .env.example .env        # fill in DATABASE_URL and JWT_SECRET
npx prisma migrate dev --name init
npx prisma generate
npm run dev                 # starts on http://localhost:5000
```

### Frontend
```bash
cd frontend
npm install
npm run dev                 # starts on http://localhost:5173
```

The frontend expects the backend at `http://localhost:5000/api` (configurable in `frontend/src/services/api.js`).

## Key Features

- JWT-based signup/login with bcrypt-hashed passwords
- Add/edit/delete stock and mutual fund holdings
- Transaction logging that automatically recalculates weighted-average cost and quantity
- Dashboard with total invested, current value, and P/L (₹/% with color-coded gain/loss)
- Asset allocation pie chart and portfolio value-over-time line chart (Chart.js)
- Sortable, paginated transaction history table
- Protected routes on the frontend via a React Context-based auth guard

## Notes on Live Prices

This project ships with a mock price-update endpoint (`PUT /api/holdings/:id` accepts a `currentPrice` field) so it runs fully offline. To wire up real prices, swap the mock in `backend/src/utils/pnlCalculator.js` for a real market-data API (e.g. Alpha Vantage, NSE/BSE India APIs) and cache responses server-side with a short TTL to respect rate limits.
