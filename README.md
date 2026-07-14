<div align="center">

# 🎓 KnowitTuition

### Nigeria's All-in-One Edtech & Bill Payment Platform

[![Live](https://img.shields.io/badge/Live-knowittuition.ng-6C63FF?style=for-the-badge&logo=google-chrome&logoColor=white)](https://knowittuition.ng)
[![Platform](https://img.shields.io/badge/Platform-Android%20%7C%20Web-0D1B2A?style=for-the-badge&logo=android&logoColor=white)](https://knowittuition.ng)
[![API](https://img.shields.io/badge/API-Node.js%20%2F%20Express-339933?style=for-the-badge&logo=node.js&logoColor=white)](https://api.knowittuition.ng)
[![Status](https://img.shields.io/badge/Status-Production-00C851?style=for-the-badge)](https://knowittuition.ng)

*Helping Nigerian students access exam materials, practice tests, and utility payments — all in one place.*

</div>

---

## 📱 Screenshots

<table>
  <tr>
    <td align="center"><b>Home Dashboard</b></td>
    <td align="center"><b>Scratch Cards</b></td>
    <td align="center"><b>Electricity Bill</b></td>
  </tr>
  <tr>
    <td><img src="assets/screenshot-dashboard.jpg" width="220" alt="Home Dashboard"/></td>
    <td><img src="assets/screenshot-scratch-cards.jpg" width="220" alt="Scratch Cards"/></td>
    <td><img src="assets/screenshot-electricity.jpg" width="220" alt="Electricity Bill"/></td>
  </tr>
</table>

> 🌗 The app supports both **light and dark mode** — automatically follows system preference.

---

## 🚀 What It Does

KnowitTuition is a full-stack Nigerian edtech platform that combines:

| Feature | Description |
|---|---|
| 🎫 **Exam Scratch Cards** | Buy WAEC, NECO, NABTEB scratch cards from inventory |
| 📱 **Airtime & Data** | Purchase airtime and data bundles for all Nigerian networks |
| ⚡ **Electricity Bills** | Pay PHCN/DISCO electricity bills with instant token delivery |
| 📝 **JAMB Services** | JAMB PIN purchase, result checking, and exam reprints |
| 🧠 **Practice Exams** | AI-powered past questions and self-challenge mode |
| 💳 **Wallet System** | Fund via Paystack (card/transfer), spend on any service |
| 🤖 **WhatsApp Bot** | Full service access via WhatsApp for feature-phone users |
| 📊 **Admin Portal** | Real-time dashboard for managing users, inventory, and transactions |

---

## 🏗️ Architecture

```
┌─────────────────────────────────────────────────────────┐
│                      CLIENTS                            │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐  │
│  │  Mobile App  │  │  Web Portal  │  │ WhatsApp Bot │  │
│  │ React Native │  │  HTML/JS     │  │  (in-process)│  │
│  │   (Expo)     │  │  (Static)    │  │              │  │
│  └──────┬───────┘  └──────┬───────┘  └──────┬───────┘  │
└─────────┼─────────────────┼─────────────────┼───────────┘
          │                 │                 │
          └─────────────────┼─────────────────┘
                            ▼
┌─────────────────────────────────────────────────────────┐
│               SPINAL — Node.js / Express API            │
│                   api.knowittuition.ng                  │
│                                                         │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌────────┐  │
│  │   Auth   │  │ Services │  │  Admin   │  │Webhook │  │
│  │  (JWT)   │  │  Router  │  │  Portal  │  │Handler │  │
│  └──────────┘  └──────────┘  └──────────┘  └────────┘  │
│                                                         │
│  ┌──────────────────────────────────────────────────┐   │
│  │              Service Layer                        │   │
│  │  Paystack │ VTPass │ NaijaResultPin │ Puppeteer  │   │
│  └──────────────────────────────────────────────────┘   │
└───────────────────────────┬─────────────────────────────┘
                            │
          ┌─────────────────┼──────────────────┐
          ▼                 ▼                  ▼
   ┌─────────────┐  ┌─────────────┐   ┌──────────────┐
   │  MySQL DB   │  │  Hostinger  │   │  VPS Scraper │
   │  (MariaDB)  │  │   (Files)   │   │  (Puppeteer) │
   └─────────────┘  └─────────────┘   └──────────────┘
```

---

## 🛠️ Tech Stack

### Backend (Spinal API)
| Technology | Usage |
|---|---|
| **Node.js 18 + Express 4** | Core API server |
| **MySQL / MariaDB** | Primary database |
| **JWT + bcrypt** | Authentication & password hashing |
| **Paystack** | Payment gateway (card, bank transfer, virtual accounts) |
| **Nodemailer + custom templates** | Transactional email system |
| **WhatsApp Cloud API** | WhatsApp bot via Meta Business |
| **Puppeteer** | Headless browser for NABTEB/NBAIS result scraping |
| **SSH2 + custom deploy.js** | Zero-downtime SFTP deployment pipeline |

### Frontend (Web)
| Technology | Usage |
|---|---|
| **Vanilla HTML/CSS/JS** | Student & admin portals |
| **Bootstrap 5** | Responsive layout |
| **Custom CSS (glassmorphism)** | Modern UI design system |
| **Paystack Inline JS** | Checkout popup |

### Mobile (Knowit Mobile)
| Technology | Usage |
|---|---|
| **React Native + Expo SDK 54** | Cross-platform mobile app |
| **expo-router 6** | File-based navigation |
| **React Query (TanStack)** | Server state & caching |
| **Gluestack UI** | Component library |
| **EAS Build** | Cloud build + Play Store delivery |

### Infrastructure
| Component | Provider |
|---|---|
| **API + Web Hosting** | Hostinger (Shared, CloudLinux + Passenger) |
| **Scraper VPS** | DigitalOcean (PM2-managed) |
| **Email** | SMTP via Hostinger |
| **Payments** | Paystack |
| **Mobile Builds** | Expo Application Services (EAS) |

---

## 📁 Project Structure

```
knowit-platform/
│
├── Knowit web/
│   ├── Spinal/                      # 🔧 Node.js / Express API
│   │   ├── src/
│   │   │   ├── controllers/         # Business logic per domain
│   │   │   │   ├── authController.js
│   │   │   │   ├── examCardController.js
│   │   │   │   ├── airtimeController.js
│   │   │   │   ├── walletController.js
│   │   │   │   └── webhookController.js
│   │   │   ├── routes/              # Express routers
│   │   │   ├── services/            # External API clients
│   │   │   │   ├── paystackService.js
│   │   │   │   ├── emailService.js
│   │   │   │   └── whatsappBot/     # WhatsApp bot engine
│   │   │   ├── middleware/          # Auth, rate limiting, fraud detection
│   │   │   ├── utils/              
│   │   │   └── config/              # DB connection, environment
│   │   └── server.js
│   │
│   ├── portal/                      # 🖥️  Admin portal (static HTML/JS)
│   ├── student/                     # 🎓 Student-facing pages
│   └── styles/                      # Shared CSS
│
└── knowit-mobile/                   # 📱 React Native / Expo App
    ├── app/
    │   ├── (tabs)/
    │   │   ├── index.tsx            # Dashboard
    │   │   ├── services/            # Airtime, data, electricity, cards
    │   │   ├── wallet.tsx           # Wallet & funding
    │   │   └── profile/            
    │   └── _layout.tsx
    ├── components/
    ├── constants/
    │   └── service-catalog.ts       # All VAS product definitions
    └── hooks/
        └── useApi.ts               # Axios + React Query integration
```

---

## 🔌 API Design — Sample Endpoints

All endpoints are prefixed with `https://api.knowittuition.ng/api/`

### Authentication
```http
POST /auth/register          # Create account
POST /auth/login             # Login → returns JWT
POST /auth/refresh           # Refresh access token
POST /auth/forgot-password   # Send reset link
```

### Wallet
```http
GET  /wallet/balance         # Get current balance
POST /wallet/initialize-deposit  # Create Paystack checkout session
GET  /wallet/transactions    # Paginated transaction history
```

### Services
```http
GET  /services/exam-cards/types          # List available card types + prices
POST /services/exam-cards/buy            # Purchase from inventory (wallet)
POST /services/exam-cards/checkout       # Guest checkout via Paystack
GET  /services/airtime/networks          # Available networks
POST /services/airtime/purchase          # Buy airtime
POST /services/electricity/purchase     # Pay electricity bill
POST /services/jamb/purchase            # Buy JAMB PIN
```

### Webhooks
```http
POST /webhooks/paystack      # Paystack charge.success / transfer events
```

---

## 🔒 Key Engineering Decisions

### Atomic Webhook Deduplication
Paystack fires `charge.success` multiple times (retry policy). To prevent issuing duplicate exam pins, all webhook fulfillment is guarded by a DB-level unique constraint:

```js
// Instead of a SELECT-then-check (race condition):
// ❌ const [existing] = await db.query('SELECT id WHERE reference = ?', [ref]);

// We INSERT with a UNIQUE key — second call throws ER_DUP_ENTRY atomically:
// ✅
try {
  await db.query(
    'INSERT INTO webhook_processing_log (paystack_reference) VALUES (?)',
    [paystackReference]
  );
} catch (err) {
  if (err.code === 'ER_DUP_ENTRY') return; // Already processed — stop
  throw err;
}
```

### Inventory-First Fulfillment
Exam cards are purchased in bulk by admin and stored in `exam_card_inventory`. When a user buys, the system issues from stock rather than calling an external API per transaction — reducing latency and cost.

```
User pays → Webhook fires → Pull from inventory (LIMIT N FOR UPDATE)
                         → Mark as 'used' → Email PIN → Record transaction
                         ↓ (only if stock = 0)
                         → Fallback: purchase from NaijaResultPin API
```

### Zero-Downtime Deploy Pipeline
Custom `deploy.js` script uses SSH2/SFTP to upload changed files directly to the Hostinger server, then touches `restart.txt` to trigger a Passenger graceful reload — no build step, no CI/CD server needed.

---

## 📊 Database Schema (Core Tables)

```sql
-- Users & Auth
users              (id, name, email, phone, password_hash, role, created_at)
user_pins          (user_id, pin_hash, created_at)

-- Wallet
wallets            (user_id, balance, currency)
transactions       (id, user_id, type, category, amount, status, 
                    reference, provider, description, metadata, 
                    balance_before, balance_after, created_at)

-- Exam Card Inventory
exam_card_types    (id, name, code, selling_price, cost_price)
exam_card_inventory(id, card_type_id, pin, serial_no, status, 
                    batch_reference, used_at, created_at)

-- Services
airtime_transactions    (id, user_id, network, phone, amount, status, ...)
electricity_transactions(id, user_id, disco, meter_no, amount, token, ...)

-- Webhook Safety
webhook_processing_log  (id, paystack_reference UNIQUE, processed_at)
webhook_logs           (id, provider, event_type, reference, status, ...)
```

---

## 🤖 WhatsApp Bot Flow

The bot runs **in-process** within the Spinal API (same Node.js instance), giving it direct access to the database and all services — no extra server needed.

```
User → "Hi" → Bot sends main menu
  ├── "Buy Scratch Cards" → Exam type menu → Payment flow
  ├── "Buy Airtime" → Network select → Amount → Confirm
  ├── "Buy Data" → Network → Plan select → Confirm
  ├── "Check Wallet" → Returns current balance
  └── "Practice Exam" → Subject select → Question flow
```

---

## 🌍 Live Product

| Platform | URL |
|---|---|
| 🌐 Web App | [knowittuition.ng](https://knowittuition.ng) |
| 📱 Android App | Available on Google Play |
| 🤖 WhatsApp Bot | Via the web app |

---

## 👨‍💻 About the Developer

Built and maintained by **Christopher Nwafor** — a full-stack engineer specializing in fintech infrastructure, edtech platforms, and mobile-first African consumer apps.

[![Portfolio](https://img.shields.io/badge/Portfolio-Visit-6C63FF?style=for-the-badge)](https://knowittuition.ng)
[![GitHub](https://img.shields.io/badge/GitHub-KrisNwafor-181717?style=for-the-badge&logo=github)](https://github.com/KrisNwafor)

---

> ⚠️ *This is a public showcase repository. Source code, credentials, and proprietary business logic are not included.*
