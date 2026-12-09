# ParkEasy — Smart QR Parking & Station Management

ParkEasy is a full-stack, QR-based parking discovery, slot reservation, gate check-in/out, and wallet billing platform built with a **Node.js + Express + MongoDB** backend and an **Expo React Native** (Android, iOS, and Web) mobile app.

---

## Key Features

- **Car Owner (User):**
  - Live GPS & pin-based nearby parking search (`$geoNear` with OpenStreetMap interactive map).
  - Real-time slot availability updates over **Socket.IO**.
  - Atomic slot reservation with signed **JWT QR tickets** and free cancellation before entry.
  - Digital wallet with transaction ledger, simulated card recharge (with idempotency keys), and profile QR for cash top-ups.
  - Parking history, automated expiry sweep for no-shows, and feedback/ratings.
- **Site Handler (Gate Operator):**
  - Camera QR scanner for automatic **Entry / Exit** processing and hourly billing (`ceil(hours) * hourlyRate`, minimum charge enforced).
  - Cash shortfall settlement when wallet balance is insufficient.
  - Walk-in booth booking and cash wallet recharge via user profile QR.
- **Admin:**
  - Network-wide dashboard stats, site & slot CRUD (with auto-slot generation), handler assignment, user management, and parking/recharge/feedback reports.

---

## Tech Stack

| Layer | Technologies |
| :--- | :--- |
| **Backend** | Node.js (ESM), Express, MongoDB + Mongoose, Socket.IO, JWT (`jsonwebtoken`), Zod, `bcryptjs`, `node-cron`, Helmet, CORS, `express-rate-limit` |
| **Mobile / Web** | React Native, Expo SDK 58, React Navigation, Zustand, Axios, Socket.IO Client, `expo-camera`, `expo-location`, `expo-notifications`, `expo-secure-store`, OpenStreetMap tiles |
| **Testing** | Jest, Supertest, `mongodb-memory-server` |

---

## Project Structure

```text
Parkeasy/
├── package.json                  # Root workspace scripts delegating to backend/
├── .gitignore
├── backend/
│   ├── package.json              # Backend scripts (dev, start, build, seed, test)
│   ├── .env.example              # Environment variable template
│   ├── src/
│   │   ├── app.js                # Express app, middleware, /api/v1 & / mounts
│   │   ├── server.js             # HTTP server + Socket.IO + graceful shutdown
│   │   ├── config/               # env.js, db.js (Atlas / embedded dev MongoDB)
│   │   ├── models/               # Mongoose schemas (User, ParkingSite, ParkingSlot, Booking, Transaction, Payment, Feedback)
│   │   ├── controllers/          # auth, parking, wallet, handler, admin
│   │   ├── routes/               # health, auth, parking, wallet, handler, admin
│   │   ├── validations/          # Zod request schemas
│   │   ├── middleware/           # auth, authorize, validate, rateLimiter, errorHandler
│   │   ├── services/             # tokenService, paymentService, socketService
│   │   ├── jobs/                 # expireBookingsJob.js (cron every minute)
│   │   ├── scripts/              # seedAdmin.js, buildCheck.js
│   │   └── utils/                # ApiResponse, AppError, asyncHandler, transactionHelper
│   └── tests/                    # auth, billing_and_cash, booking_concurrency, geo_search, payment_idempotency
└── mobile/
    ├── package.json              # Expo scripts (start, android, ios, web)
    ├── app.json                  # Expo & EAS configuration
    ├── eas.json                  # EAS Build profiles (development, preview APK, production AAB)
    ├── App.js                    # Root ErrorBoundary, NavigationContainer, notifications setup
    └── src/
        ├── api/client.js         # Axios instance, auto LAN / prod URL resolution, 401 refresh queue
        ├── store/                # Zustand stores (authStore, parkingStore)
        ├── navigation/           # RootNavigator, AuthNavigator, UserTabs, HandlerTabs, AdminTabs
        ├── screens/              # auth/, user/, handler/, admin/
        ├── components/           # common/ (MapViewWrapper, Icons, UI), QR/
        ├── hooks/                # useSocketEvent.js
        └── utils/                # socket, storage, notifications, alertSound, confirmAlert, theme
```

---

## Entity-Relationship (ER) Diagram

```mermaid
erDiagram
    USER {
        ObjectId _id PK
        string name
        string email UK
        string phone
        string passwordHash
        string role "user | handler | admin"
        string vehicleNumber
        number walletBalance
        ObjectId assignedSite FK "nullable, for handlers"
        boolean isActive
        date createdAt
        date updatedAt
    }

    PARKING_SITE {
        ObjectId _id PK
        string name
        string address
        string area
        string postalCode
        object location "GeoJSON Point [lng, lat] (2dsphere)"
        number hourlyRate
        number minimumCharge
        number totalSlots
        boolean isActive
        date createdAt
        date updatedAt
    }

    PARKING_SLOT {
        ObjectId _id PK
        ObjectId site FK
        string slotNumber "unique per site"
        string status "available | reserved | occupied | disabled"
        date createdAt
        date updatedAt
    }

    BOOKING {
        ObjectId _id PK
        ObjectId user FK
        ObjectId site FK
        ObjectId slot FK
        string vehicleNumber
        string status "booked | active | completed | cancelled | expired"
        date bookedFrom
        date bookedUntil
        date entryTime
        date exitTime
        number amount
        string paymentMode "wallet | cash | mixed"
        string createdBy "user | handler"
        ObjectId handler FK "nullable"
        date createdAt
        date updatedAt
    }

    TRANSACTION {
        ObjectId _id PK
        ObjectId user FK
        string type "recharge | parking | refund"
        number amount
        string method "card | handler_cash | wallet"
        string status "pending | completed | failed"
        string gatewayRef
        ObjectId booking FK "nullable"
        ObjectId handler FK "nullable"
        date createdAt
        date updatedAt
    }

    PAYMENT {
        ObjectId _id PK
        string orderId UK
        ObjectId user FK
        number amount
        string currency
        string status "created | processing | completed | failed"
        string idempotencyKey
        string cardLast4
        string cardBrand
        string failureReason
        ObjectId transaction FK "nullable"
        date createdAt
        date updatedAt
    }

    FEEDBACK {
        ObjectId _id PK
        ObjectId user FK
        number rating "1 to 5"
        string message
        date createdAt
        date updatedAt
    }

    PARKING_SITE ||--o{ PARKING_SLOT : "contains"
    PARKING_SITE ||--o{ USER : "assigned to handler"
    USER ||--o{ BOOKING : "makes"
    USER |o--o{ BOOKING : "handles"
    PARKING_SITE ||--o{ BOOKING : "hosts"
    PARKING_SLOT ||--o{ BOOKING : "allocated to"
    USER ||--o{ TRANSACTION : "owns"
    USER |o--o{ TRANSACTION : "processes cash"
    BOOKING |o--o{ TRANSACTION : "generates"
    USER ||--o{ PAYMENT : "initiates"
    TRANSACTION |o--o| PAYMENT : "linked to"
    USER ||--o{ FEEDBACK : "submits"
```

---

## Getting Started (Local Development)

### Prerequisites
- **Node.js** v18+ (tested on Node v26)
- **MongoDB Atlas** URI or local MongoDB instance *(in `development` mode with a `localhost` URI, the backend automatically starts a local embedded MongoDB in `backend/.mongo_dev` if no external server is running)*
- **Expo Go** app on Android/iOS (or a web browser)

### 1. Backend Setup
```powershell
cd backend
npm install
```

Create `backend/.env` from `backend/.env.example` and configure your values:
```env
NODE_ENV=development
PORT=5000
MONGODB_URI=mongodb+srv://<user>:<password>@cluster0.mongodb.net/parkeasy?retryWrites=true&w=majority
JWT_ACCESS_SECRET=your_access_secret
JWT_ACCESS_EXPIRES_IN=15m
JWT_REFRESH_SECRET=your_refresh_secret
JWT_REFRESH_EXPIRES_IN=7d
JWT_QR_SECRET=your_qr_secret
CORS_ORIGIN=*
```

Seed initial demo accounts and parking sites (one-time):
```powershell
npm run seed
```

Start the backend server:
```powershell
npm run dev
```
Verify health check at `http://localhost:5000/api/v1/health`.

### 2. Mobile / Web App Setup
In a second terminal:
```powershell
cd mobile
npm install
npx expo start
```
- Press **`w`** (or run `npm run web`) to open the web client.
- Scan the QR code with **Expo Go** on your phone (on the same Wi-Fi network as your PC).
- Use the **Server** pill at the bottom of the login screen to switch between your local LAN URL (`http://<PC_IP>:5000/api/v1`) and your live cloud API (`https://parkeasy-7qe2.onrender.com/api/v1`).

---

## Demo Accounts & Test Cards

| Role | Email | Password |
| :--- | :--- | :--- |
| **Admin** | `admin@parkeasy.com` | `Admin@12345` |
| **Handler** | `handler@parkeasy.com` | `Handler@12345` |
| **Car Owner** | `user@parkeasy.com` | `User@12345` |

### Simulated Payment Gateway Cards
- **Success:** `4242 4242 4242 4242` (any future `MM/YYYY`, any 3-digit CVV)
- **Deliberate Failure:** `4000 0000 0000 0002`
- **Card Declined:** Any other 16-digit card number

---

## Verification, Testing & Builds

### Backend Checks & Tests
```powershell
cd backend
npm run build   # Syntax & ESM import check across all backend source files
npm test        # Runs Jest + Supertest suites (auth, billing, concurrency, geo, idempotency)
```

### Mobile / EAS Builds
```powershell
cd mobile
npx expo export --platform web              # Static web export to mobile/dist
eas build --platform android --profile preview     # Cloud Android APK
eas build --platform android --profile production  # Cloud Play Store AAB
```

---

## API Documentation

For the full REST endpoint table and Postman collection structure, see [backend/README.md](./backend/README.md).
