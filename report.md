# TradeFloor — Project Report
**Course:** Advanced Database Management Systems (ADBMS) — 4th Semester  
**Student:** Muhammad Abdullah Shafique  
**Roll No:** BSAI-24060  
**Institution:** Information Technology University (ITU), Lahore

---

## 1. Project Title and Description

**TradeFloor** is a campus micro-economy exchange platform built exclusively for ITU students. It allows students to buy and sell items — textbooks, electronics, event tickets, and services — using a **real-time limit order book**, the same mechanism used by professional financial exchanges.

Unlike simple classified ad platforms, TradeFloor automatically matches buyers and sellers at compatible prices, generates cryptographically secure settlement codes for physical meetups, and tracks reputation for every user based on completed trades. The system is fully deployed on AWS and accessible at a live public IP.

---

## 2. Objectives and Scope

### Objectives
- Design and implement a **production-grade PostgreSQL database** demonstrating advanced ADBMS concepts: triggers, stored procedures, materialized views, isolation levels, and row-level locking.
- Build a **FastAPI async backend** that integrates tightly with the database layer rather than using ORM for business logic.
- Create a **React frontend** that is responsive, real-time, and visually polished.
- Implement **end-to-end email verification** for ITU domain accounts using an external SMTP provider.
- Deploy the complete stack to **AWS EC2** for live access.

### Scope
- Restricted to `@itu.edu.pk` email addresses only.
- Supports five item categories: `textbook`, `ticket`, `electronics`, `service`, `other`.
- Physical settlement only — no payment processing; cash on campus.
- Reviews and ratings are post-trade only; one review per party per trade.

---

## 3. Implementation Details

### 3.1 Technology Stack

| Layer | Technology |
|---|---|
| Database | PostgreSQL 16 with pgcrypto |
| ORM / Async Driver | SQLAlchemy 2.0 (async) + asyncpg |
| Backend Framework | FastAPI (Python 3.11) |
| Authentication | JWT (HS256) via `python-jose` |
| Email Delivery | SendGrid SMTP (port 587) |
| Frontend | React 18 + Vite |
| Web Server | Nginx (reverse proxy) |
| Hosting | AWS EC2 (t2.micro, Ubuntu 22.04) |
| Process Manager | systemd |

---

### 3.2 Database Architecture

The database is structured across six SQL scripts executed in order:

#### Tables (01_create_tables.sql)

| Table | Purpose | Key Constraints |
|---|---|---|
| `users` | Registered ITU students | `UNIQUE` email, `reputation >= 0`, `is_verified` boolean |
| `items` | Tradeable goods/services | `CHECK` on category enum |
| `orders` | Live order book (BUY/SELL) | Partial index on `(item_id, order_type, price)` for matching |
| `trades` | Append-only settled trade ledger | `PENDING → COMPLETED` only via trigger |
| `reviews` | Post-trade peer ratings | `UNIQUE (trade_id, reviewer_id)` — one review per person per trade |

#### Triggers (02_triggers_and_rules.sql)

Three triggers enforce data integrity at the database level, independent of application code:

1. **`trg_no_delete_trades`** — Permanently blocks any `DELETE` on the `trades` table. The trade ledger is append-only and serves as an audit trail.
2. **`trg_restrict_trade_update`** — Ensures only `status` and `completed_at` can be updated, and only for `PENDING` trades. All other columns (price, quantity, orders) are immutable once set.
3. **`trg_reputation_on_complete`** — Fires `AFTER UPDATE` when a trade transitions `PENDING → COMPLETED`. Atomically increments reputation by 1 for both the buyer and the seller.

#### Stored Procedures (03_stored_procedures.sql)

**`generate_release_code()`** — Uses `pgcrypto.gen_random_bytes(4)` to produce a cryptographically secure 6-digit numeric code. This is superior to `RANDOM()` which is a pseudo-random, session-seeded function.

**`match_order(p_order_id INTEGER)`** — The core matching engine:
- Runs inside a `SERIALIZABLE` transaction initiated by the FastAPI backend.
- Uses `SELECT ... FOR UPDATE SKIP LOCKED` — a non-blocking row-level lock. Concurrent sessions skip contested rows rather than queuing, giving exchange-grade throughput.
- Implements price-time priority: best price matched first; ties broken by order age (FIFO).
- Supports partial fills — an order for quantity 3 can match against multiple smaller orders.
- Calls `generate_release_code()` for each trade and refreshes the materialized view on completion.

**`confirm_trade(p_trade_id, p_release_code, p_seller_user_id)`** — Called by the seller after the physical meetup. Validates the release code and marks the trade `COMPLETED`, which fires the reputation trigger.

#### Materialized Views (04_materialized_views.sql)

**`order_book_depth`** — Aggregates all `ACTIVE` orders by item, type, and price. Powers the Market Radar page. Refreshed concurrently after every trade so reads never block writes.

**`trade_history_summary`** — Per-item statistics for completed trades: average price, total volume, 24-hour volume, and last trade price.

#### Permissions (05_permissions.sql)

A dedicated `tf_app` database role is used by the application. It has `SELECT`, `INSERT`, `UPDATE` on application tables but cannot `DROP`, `DELETE` from the trades table, or modify schema — following the principle of least privilege.

---

### 3.3 Backend Architecture

```
backend/
├── app/
│   ├── main.py          # FastAPI app, CORS, router registration, lifespan
│   ├── config.py        # Pydantic Settings — reads all config from .env
│   ├── database.py      # Async SQLAlchemy engine and session factory
│   ├── models.py        # SQLAlchemy ORM models (Users, Items, Orders, Trades)
│   ├── schemas.py       # Pydantic request/response schemas
│   ├── auth.py          # bcrypt password hashing, JWT creation/verification
│   ├── dependencies.py  # get_current_user, get_verified_user FastAPI deps
│   ├── email_service.py # aiosmtplib async email — verification & trade alerts
│   └── routers/
│       ├── users.py     # Register, login, verify-email, profile
│       ├── orders.py    # Place order (triggers matching engine), list, cancel
│       ├── trades.py    # Pending trades, trade history, confirm (release code)
│       ├── market.py    # Market Radar data, order book depth, orders-at-price
│       └── reviews.py   # Submit review, list submitted, public user reviews
```

All database transactions for order placement use `SERIALIZABLE` isolation, explicitly set via SQLAlchemy's `execution_options`. The matching engine stored procedure is called over raw SQL (`text()`) to leverage PostgreSQL-specific features unavailable through the ORM.

---

### 3.4 Frontend Architecture

```
frontend/src/
├── pages/
│   ├── Landing.jsx       # Public home page with platform overview
│   ├── Register.jsx      # ITU email registration form
│   ├── Login.jsx         # JWT login
│   ├── VerifyEmail.jsx   # Token verification from email link
│   ├── Dashboard.jsx     # User stats: reputation, avg rating, orders, trades
│   ├── MarketRadar.jsx   # Live order book (auto-polls every 5 seconds)
│   ├── BrowseItems.jsx   # Item catalogue with inline order placement
│   ├── MyOrders.jsx      # User's order history with cancel functionality
│   └── MyTrades.jsx      # Pending + completed trades, release code, reviews
├── components/
│   └── Navbar.jsx        # Sticky navbar with hamburger menu for mobile
├── context/
│   └── AuthContext.jsx   # JWT storage, user state, login/logout
└── api/
    └── axios.js          # Axios instance with JWT auth header injection
```

---

## 4. Features and Functionalities

### 4.1 User Registration and Email Verification
- Registration is restricted to `@itu.edu.pk` email addresses (validated server-side by regex).
- On registration, a UUID token is generated and emailed via SendGrid SMTP.
- The email contains a styled HTML button linking to `/verify?token=...`.
- Clicking the link verifies the account; the token is cleared from the database immediately.
- Clicking the link a second time (common with email client pre-fetching) shows a friendly "already verified" message instead of an error.
- Unverified users cannot place orders or access protected routes.

### 4.2 Limit Order Placement
- Users choose an item, set BUY or SELL, enter a price (PKR) and quantity.
- Orders are active for 7 days before automatic expiry.
- On submission, the matching engine runs synchronously inside a SERIALIZABLE transaction.
- If a match is found, a trade is created instantly and both users are notified by email.

### 4.3 Matching Engine
- Price-time priority: cheapest asks matched first for BUY orders; highest bids for SELL orders.
- Self-trade prevention: users cannot match against their own orders.
- Partial fills: a single order can be partially filled across multiple counterparty orders.
- Concurrent safety: `SELECT FOR UPDATE SKIP LOCKED` ensures no two sessions can contest the same order row.

### 4.4 Market Radar (Live Order Book)
- Displays real-time bids and asks for any item, aggregated by price level.
- Auto-refreshes every 5 seconds via polling.
- Clicking the eye icon on any price level opens a popup showing the public profiles of buyers/sellers at that level, including: name, degree, batch, reputation score, average review rating, and order quantity.
- Spread and last trade price are displayed above the order book.

### 4.5 Physical Settlement with Release Code
- When a trade is matched, the buyer receives a 6-digit cryptographic release code (via the UI and by email).
- The buyer meets the seller on campus, inspects the item, and pays cash. Only then shares the code.
- The seller enters the code in the "My Trades" page. The system validates it and marks the trade `COMPLETED`.
- Reputation (+1) is automatically awarded to both parties by a database trigger.
- The release code is persisted in `sessionStorage` on the Market Radar page so it survives page polls and re-renders.

### 4.6 My Trades Page
- **Pending tab:** Shows active trades. Buyers see their release code with a warning; sellers see a code-entry form.
- **Completed tab:** Shows trade history with counterparty info (name, degree, batch).
- After completion, an inline **star rating form** appears for each trade, allowing both buyer and seller to rate their experience (1–5 stars) with an optional written comment.
- Stars animate on hover (scale + color transition). Labels show Terrible / Poor / Okay / Good / Excellent.
- Once submitted, the form is replaced by a green "✓ You have reviewed this trade." badge.

### 4.7 Post-Trade Review System
- One review allowed per trade per reviewer (enforced by database UNIQUE constraint).
- Reviews are anonymous — only the star rating and comment are visible publicly.
- Average rating and review count appear in:
  - The **Market Radar popup** (alongside reputation and order quantity)
  - The **Dashboard stat cards** (user's own rating)
  - The **public profile endpoint** `/api/users/profile/{id}`

### 4.8 Dashboard
- Four stat cards: Reputation, Avg Rating (with live stars), Active Orders, Pending Trades.
- Recent orders and pending trades listed with quick-navigation links.
- Alert banner when pending trades require action.

### 4.9 Browse Items
- Full item catalogue with category filter.
- Inline buy/sell order placement directly from the item card.
- Items span five categories: textbooks, tickets, electronics, services, and other.

### 4.10 My Orders
- Lists all orders with status (ACTIVE, FILLED, PARTIALLY_FILLED, CANCELLED, EXPIRED).
- Active orders can be cancelled; cancellation refreshes the materialized view immediately.

### 4.11 Mobile Responsiveness
- Hamburger menu on screens ≤ 680px wide.
- All grids collapse to single-column on small screens.
- Cards, font sizes, and padding scale down for readability.
- Release code box adapts to full width on mobile.
- Tables gain horizontal scrolling.

---

## 5. Instructions for Running the Project

### Prerequisites
- PostgreSQL 16+ with pgcrypto extension
- Python 3.11+
- Node.js 20+

### Database Setup
```bash
# Connect as postgres superuser
psql -U postgres

# Create database
CREATE DATABASE tradefloor;
\c tradefloor

# Run scripts in order
\i database/01_create_tables.sql
\i database/02_triggers_and_rules.sql
\i database/03_stored_procedures.sql
\i database/04_materialized_views.sql
\i database/05_permissions.sql

# Seed data
\i database/seed_items_only.sql
\i database/seed_test_users.sql
```

### Backend Setup
```bash
cd backend
python -m venv venv
venv\Scripts\activate        # Windows
pip install -r requirements.txt

# Create .env file
# (copy the template below and fill in values)
uvicorn app.main:app --reload --host 0.0.0.0 --port 8000
```

**`.env` template:**
```ini
DATABASE_URL=postgresql+asyncpg://tf_app:tf_secure_pass_2026@localhost:5432/tradefloor
JWT_SECRET=your_64_char_secret_here
JWT_ALGORITHM=HS256
ACCESS_TOKEN_EXPIRE_MINUTES=1440
SMTP_HOST=smtp.sendgrid.net
SMTP_PORT=587
SMTP_USER=apikey
SMTP_PASS=your_sendgrid_api_key
SMTP_FROM=your_verified_sender@email.com
APP_NAME=TradeFloor
FRONTEND_URL=http://localhost:5173
```

### Frontend Setup
```bash
cd frontend
npm install
npm run dev
```

### Test Users (pre-seeded)
| Name | Email | Password |
|---|---|---|
| Ali Raza | ali@itu.edu.pk | `testpass123` |
| Sara Khan | sara@itu.edu.pk | `testpass123` |
| Omar Sheikh | omar@itu.edu.pk | `testpass123` |

### Deployed Access

Access the app at `http://13.51.112.183/`.

---

## 6. Screenshots

> *(Screenshots to be inserted here)*

**Suggested screenshots:**
1. Landing Page
2. Registration + Email Verification Flow
3. Dashboard with Stats
4. Market Radar — Live Order Book
5. Market Radar — User Profile Popup (with star rating)
6. Browse Items — Inline Order Placement
7. My Orders — Order Management
8. My Trades — Pending (Release Code View)
9. My Trades — Completed (Review Form with Stars)
10. Mobile View — Hamburger Menu
11. AWS Deployment — Live URL

---

## 7. Additional Information

### ADBMS Concepts Demonstrated

| Concept | Where Used |
|---|---|
| Stored Procedures | `match_order()`, `confirm_trade()`, `generate_release_code()`, `expire_old_orders()` |
| Triggers | Append-only trades, update restriction, automatic reputation increment |
| Materialized Views | `order_book_depth` (Market Radar), `trade_history_summary` (ticker data) |
| SERIALIZABLE Isolation | All order placement transactions |
| `SELECT FOR UPDATE SKIP LOCKED` | Matching engine — non-blocking concurrent order matching |
| pgcrypto | Cryptographically secure 6-digit release code generation |
| Role-Based Permissions | `tf_app` role with minimal required privileges |
| Partial Indexes | `idx_orders_matching` — only indexes `ACTIVE` orders |
| Foreign Keys & CHECK Constraints | All tables — data integrity enforced at the DB layer |
| Window Functions | Average rating computation using `AVG() OVER (PARTITION BY)` |

### Security Measures
- Passwords hashed with bcrypt (cost factor 12).
- JWT tokens signed with HS256; expire after 24 hours.
- Email verification required before any trading access.
- Release codes generated by `pgcrypto` (OS entropy source), not `RANDOM()`.
- Database role `tf_app` cannot DROP tables or DELETE trades.
- Self-trade prevention built into the matching engine.
- CORS restricted to the known frontend origin.
- All environment variables loaded from `.env` — no secrets in source code.