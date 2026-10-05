# Unfazed Backend - Mental Health Practice Management API & Real-Time Engine

The **Unfazed Backend** is a modular RESTful API and WebSocket service built with **Node.js**, **Express 5**, **MongoDB (Mongoose)**, and **Socket.io**. It powers the entire Unfazed mental health platform, orchestrating therapist authentication, client CRM, calendar availability & appointment scheduling, clinical session documentation (SOAP/DAP notes), payment processing with GST invoice generation, and tier-based feature entitlement enforcement.

---

## 📑 Table of Contents

- [Architecture & Design Principles](#-architecture--design-principles)
- [Key Features](#-key-features)
- [Technology Stack & Dependencies](#-technology-stack--dependencies)
- [Project Directory Structure](#-project-directory-structure)
- [Database Schema & Data Models](#-database-schema--data-models)
- [Resilient Database Strategy](#-resilient-database-strategy)
- [Tier Entitlement System](#-tier-entitlement-system)
- [Complete REST API Reference](#-complete-rest-api-reference)
  - [Authentication (`/api/auth`)](#1-authentication-apiauth)
  - [Therapist & Profile Management (`/api/therapists`)](#2-therapist--profile-management-apitherapists)
  - [Client CRM (`/api/clients`)](#3-client-crm-apiclients)
  - [Scheduling & Bookings (`/api/scheduling`)](#4-scheduling--bookings-apischeduling)
  - [Payments & Invoicing (`/api/payments`)](#5-payments--invoicing-apipayments)
  - [Clinical Session Notes (`/api/notes`)](#6-clinical-session-notes-apinotes)
  - [Analytics (`/api/analytics`)](#7-analytics-apianalytics)
  - [System Health (`/api/health`)](#8-system-health-apihealth)
- [Socket.io Real-Time Chat Service](#-socketio-real-time-chat-service)
- [Payment Gateway & PDF Invoice Generation](#-payment-gateway--pdf-invoice-generation)
- [Environment Variables](#-environment-variables)
- [Installation & Local Setup](#-installation--local-setup)
- [Deployment Guide](#-deployment-guide)

---

## 🏗 Architecture & Design Principles

The backend is built with a separation-of-concerns pattern:

```mermaid
flowchart TD
    ClientApp[Frontend / Client Request] --> ExpressApp[Express 5 Web Server]
    ExpressApp --> AuthMiddleware[JWT Auth & Interceptors]
    AuthMiddleware --> EntitlementMW[Entitlement Gatekeeper]
    EntitlementMW --> RouteHandlers[Route Controllers]
    
    RouteHandlers --> MongooseModels[Mongoose ODM]
    MongooseModels --> MongoDB[(MongoDB / In-Memory DB)]
    
    RouteHandlers --> InvoiceService[PDFKit Invoice Service]
    RouteHandlers --> NotificationService[Notification Service]
    RouteHandlers --> EntitlementService[Entitlement Service]
    
    ClientApp <--> SocketIOServer[Socket.io Chat Engine]
```

- **Controller-Service-Model Separation**: Routes direct traffic to controllers, which leverage shared services (`entitlementService`, `invoiceService`, `notificationService`) and persist through Mongoose models.
- **Fail-Safe In-Memory Fallbacks**: For zero-downtime demonstrations, all controllers incorporate in-memory mock datasets and stateful stores that allow the backend to serve client requests even when a live MongoDB connection is offline or restarting.
- **Single Source of Truth for Feature Access**: Feature gating (client caps, note template formats, advanced analytics) is centrally evaluated via `entitlementService.js`.

---

## ⚡ Key Features

1. **Therapist Auth & Auto-Slug Generation**: Secure JWT login/registration with automatic URL slug provisioning (e.g. `dr-ashmita-singh`).
2. **Dynamic Slot Scheduling & Double-Booking Prevention**: Checks weekly schedules and date overrides against booked sessions to prevent conflicting bookings.
3. **Clinical Notes Suite**: Supports **SOAP** (Subjective, Objective, Assessment, Plan), **DAP** (Description, Assessment, Plan), and **Freeform** notes with strict separation between therapist-private and client-shared notes.
4. **Automated GST Invoice Generation**: Dynamically creates downloadable, formatted PDF invoices using `PDFKit` calculating GST (18%) and platform fee breakdowns.
5. **Razorpay Integration & Simulation**: Integrated Razorpay order creation, signature verification, and automated fallbacks for test mode.
6. **Multi-Tier Entitlement Guard**: Dynamic permission resolution for `Free`, `Starter`, `Pro`, and `Enterprise` subscriptions.
7. **Real-time Live Chat**: Bi-directional messaging between therapists and clients grouped by unique session rooms.

---

## 🛠 Technology Stack & Dependencies

| Category | Technology | Purpose |
| :--- | :--- | :--- |
| **Runtime** | Node.js (v18+) | JavaScript runtime engine |
| **Framework** | Express.js (v5.2.1) | HTTP routing and middleware framework |
| **Database** | MongoDB & Mongoose (v9.9.3) | Schema-based document database & ODM |
| **Embedded DB** | `mongodb-memory-server` | Zero-configuration local database fallback |
| **Real-Time** | `socket.io` (v4.8.3) | WebSocket communication for messaging |
| **Auth & Security** | `jsonwebtoken`, `bcryptjs`, `cors` | Token-based auth, hashing, cross-origin security |
| **Payments** | `razorpay` (v2.9.8) | Payment order generation & verification |
| **PDF Generation** | `pdfkit` (v0.20.2) | Programmatic PDF invoice creation |
| **Email/Alerts** | `nodemailer` (v10.0.1) | Transactional email notifications |
| **File Uploads** | `multer` (v2.3.0) | Multipart form & document parsing |
| **Dev Tooling** | `nodemon` (v3.1.14), `dotenv` | Hot reloading & environment configuration |

---

## 📁 Project Directory Structure

```
unfazed-backend/
├── server.js                      # Application entry point & Socket.io server bootstrap
├── package.json                   # Dependencies, scripts, and package metadata
├── src/
│   ├── app.js                     # Express app setup, CORS, route mounting, & error handlers
│   ├── config/
│   │   ├── db.js                  # Native MongoDB + MongoMemoryServer auto-repair connection
│   │   └── razorpay.js            # Razorpay SDK initialization
│   ├── controllers/
│   │   ├── analyticsController.js # Revenue metrics, appointment distributions & stats
│   │   ├── authController.js      # Register, login, and profile fetching
│   │   ├── clientController.js    # Therapist CRM, intake data, client records
│   │   ├── noteController.js      # Clinical notes (SOAP, DAP, private vs. shared)
│   │   ├── paymentController.js   # Razorpay orders, verification, invoice downloads, packages
│   │   ├── schedulingController.js# Weekly schedules, slot calculation, session booking
│   │   └── therapistController.js # Public directory, profile editing, reviews & ratings
│   ├── middleware/
│   │   ├── authMiddleware.js      # JWT token authentication & header injection
│   │   ├── entitlementMiddleware.js# Dynamic entitlement enforcement middleware
│   │   └── errorHandler.js        # Global error interception & JSON response formatter
│   ├── models/
│   │   ├── Availability.js        # Weekly hours, buffer times, and date-specific overrides
│   │   ├── Client.js              # Client contact info, intake forms, consent logs
│   │   ├── ClientPackage.js       # Package purchases & remaining session credits
│   │   ├── Lead.js                # Corporate & inquiry lead captures
│   │   ├── Package.js             # Discounted multi-session bundle definitions
│   │   ├── Payment.js             # Financial transactions, GST, fees, and receipts
│   │   ├── Review.js              # Public reviews, ratings, and client testimonials
│   │   ├── Session.js             # Booked therapy appointments, meeting URLs, statuses
│   │   ├── SessionNote.js         # Clinical notes (private vs. shared, SOAP/DAP/Freeform)
│   │   ├── SubscriptionTierConfig.js # Dynamic feature limits per tier
│   │   └── Therapist.js           # Therapist credentials, pricing, bio, slug, and tier
│   ├── services/
│   │   ├── entitlementService.js  # Feature access checker (clients limit, notes, analytics)
│   │   ├── invoiceService.js      # PDFKit-powered GST tax invoice builder
│   │   └── notificationService.js # Booking & payment domain notification dispatcher
│   ├── sockets/
│   │   └── chatSocket.js          # Socket.io room join & live message broadcasting
│   └── utils/
│       └── generateSlug.js        # URL-friendly slug generator for therapist profiles
```

---

## 🗄 Database Schema & Data Models

### 1. `Therapist` Model
| Field | Type | Description |
| :--- | :--- | :--- |
| `name` | String (Required) | Full name of the therapist |
| `email` | String (Required, Unique) | Email address used for authentication |
| `password_hash` | String (Required) | Bcrypt salted hash |
| `slug` | String (Required, Unique) | Public vanity URL path (e.g. `ashmita-singh`) |
| `title` | String | Professional designation (e.g. `Senior Clinical Psychologist`) |
| `rciNumber` | String | RCI / Licensing board registration number |
| `experienceYears` | Number | Years of clinical practice |
| `gender` | Enum (`Female`, `Male`, `Other`) | Therapist gender |
| `bio` | String | Public biographical summary |
| `qualifications` | [String] | Academic degrees (e.g. `["M.Phil", "Ph.D."]`) |
| `specializations` | [String] | Areas of expertise (e.g. `["Anxiety", "CBT", "Trauma"]`) |
| `languages` | [String] | Spoken languages (e.g. `["English", "Hindi"]`) |
| `sessionPriceIndividual` | Number | Fee for individual session in INR (Default: 1500) |
| `sessionPriceCouple` | Number | Fee for couple session in INR (Default: 2500) |
| `subscriptionTier` | Enum (`free`, `starter`, `pro`, `enterprise`) | Account plan tier |
| `rating` | Number | Aggregate rating (Default: 4.9) |
| `reviewsCount` | Number | Number of verified patient reviews |

### 2. `Client` Model
| Field | Type | Description |
| :--- | :--- | :--- |
| `name`, `email`, `phone` | String (Required) | Client contact credentials |
| `therapist_id` | ObjectId (Ref: `Therapist`) | Assigned therapist |
| `status` | Enum (`active`, `inactive`, `discharged`) | Current clinical status |
| `tags` | [String] | Organizing tags (e.g. `["Anxiety", "Weekly"]`) |
| `intake` | Object | Presenting concern, age, gender, medical history, emergency contact |
| `consent` | Object | Consent flag, timestamp, and IP address log |

### 3. `Session` Model
| Field | Type | Description |
| :--- | :--- | :--- |
| `therapist_id` | ObjectId (Ref: `Therapist`) | Assigned therapist |
| `client_id` | ObjectId (Ref: `Client`) | Assigned client |
| `sessionType` | Enum (`individual`, `couple`, `child`, `discovery`) | Mode of therapy |
| `date` | String (`YYYY-MM-DD`) | Date of appointment |
| `startTime`, `endTime` | String (`HH:mm`) | 24-hour time slots (e.g. `14:00`, `14:50`) |
| `status` | Enum (`scheduled`, `completed`, `cancelled`, `no-show`) | Session fulfillment status |
| `meetingLink` | String | Video conferencing URL (e.g. Google Meet link) |
| `amount` | Number | Gross session fee paid |
| `paymentStatus` | Enum (`pending`, `paid`, `refunded`) | Transaction state |

### 4. `SessionNote` Model
| Field | Type | Description |
| :--- | :--- | :--- |
| `session_id` | ObjectId (Ref: `Session`) | Associated session |
| `therapist_id` | ObjectId (Ref: `Therapist`) | Authoring therapist |
| `client_id` | ObjectId (Ref: `Client`) | Target client |
| `type` | Enum (`private`, `shared`) | `private` = therapist-only, `shared` = client visible |
| `templateFormat` | Enum (`soap`, `dap`, `freeform`) | Structured clinical format |
| `soap` | Object | `{ subjective, objective, assessment, plan }` |
| `dap` | Object | `{ data, assessment, plan }` |
| `freeformContent` | String | Free text notes and takeaways |

### 5. `Payment` Model
| Field | Type | Description |
| :--- | :--- | :--- |
| `client_id`, `therapist_id`, `session_id` | ObjectId | Relational references |
| `gateway_transaction_id` | String | Razorpay Payment ID or reference ID |
| `order_id` | String | Razorpay Order ID |
| `gross_amount` | Number | Total amount collected in INR |
| `platform_fee` | Number | 10% platform fee |
| `gst_amount` | Number | 18% GST calculation |
| `net_amount` | Number | Net therapist payout amount |
| `status` | Enum (`created`, `captured`, `failed`, `refunded`) | Transaction state |

---

## 🛡 Resilient Database Strategy

The database configuration in `src/config/db.js` implements a zero-friction fallback mechanism:

1. It attempts to connect to the MongoDB instance specified in `MONGO_URI` (or `mongodb://127.0.0.1:27017/unfazed`).
2. If the local MongoDB daemon is not running, it automatically starts an **Embedded MongoDB Server** using `mongodb-memory-server`.
3. In addition, all primary controllers maintain in-memory fallbacks with sample therapists, clients, sessions, and notes so that the API remains functional during local testing without manual database provisioning.

---

## 🔒 Tier Entitlement System

The backend enforces feature entitlements through `entitlementService.js` and the `requireEntitlement` middleware:

| Feature Key | Free | Starter | Pro | Enterprise |
| :--- | :---: | :---: | :---: | :---: |
| **Max Active Clients** | 5 | 25 | 100 | Unlimited |
| **Allowed Note Templates** | Freeform | Freeform, SOAP | Freeform, SOAP, DAP | Freeform, SOAP, DAP |
| **Analytics Depth** | Basic | Basic | Advanced Revenue & No-Show | Custom Enterprise |
| **Custom Branded Slug** | ✅ | ✅ | ✅ | ✅ |
| **WhatsApp Alerts** | ❌ | ❌ | ✅ | ✅ |

### Middleware Usage:
```javascript
// Example: Restricting client creation by active client cap
router.post("/", authenticateToken, requireEntitlement("add_client"), createClientIntake);

// Example: Restricting advanced analytics
router.get("/dashboard", authenticateToken, requireEntitlement("view_advanced_analytics"), getAnalyticsDashboard);
```

When a therapist exceeds their tier limits, the endpoint returns a `403 Forbidden` response with `{ upgradeRequired: true, message: "..." }`.

---

## 📡 Complete REST API Reference

### Base URL: `/api`

### 1. Authentication (`/api/auth`)

#### `POST /api/auth/register`
Registers a new therapist.
- **Request Body**:
  ```json
  {
    "name": "Dr. Sarah Jenkins",
    "email": "sarah.j@example.com",
    "password": "SecurePassword123!",
    "title": "Clinical Psychologist",
    "specializations": ["Anxiety", "Depression", "CBT"],
    "languages": ["English"]
  }
  ```
- **Response (201 Created)**:
  ```json
  {
    "message": "Therapist registered successfully",
    "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
    "therapist": {
      "id": "66e01a9b...",
      "name": "Dr. Sarah Jenkins",
      "email": "sarah.j@example.com",
      "slug": "dr-sarah-jenkins",
      "subscriptionTier": "starter"
    }
  }
  ```

#### `POST /api/auth/login`
Authenticates an existing therapist.
- **Request Body**: `{ "email": "sarah.j@example.com", "password": "SecurePassword123!" }`
- **Response (200 OK)**: Returns JWT `token` and therapist profile summary.

#### `GET /api/auth/me`
Fetches current logged-in therapist profile.
- **Headers**: `Authorization: Bearer <token>`
- **Response (200 OK)**: Complete therapist document without password hash.

---

### 2. Therapist & Profile Management (`/api/therapists`)

#### `GET /api/therapists`
Lists all public therapists with optional filters.
- **Query Parameters**:
  - `concern`: (e.g. `Anxiety`, `Couple Therapy`)
  - `language`: (e.g. `English`, `Hindi`)
  - `gender`: (e.g. `Female`, `Male`)
- **Response (200 OK)**: Array of therapist profile objects.

#### `GET /api/therapists/slug/:slug`
Fetches a therapist's public profile by their unique URL slug (e.g. `ashmita-singh`).
- **Response (200 OK)**: Full profile details, pricing, qualifications, and specialties.

#### `PUT /api/therapists/profile`
Updates therapist profile attributes.
- **Headers**: `Authorization: Bearer <token>`
- **Request Body**: Fields to update (`bio`, `sessionPriceIndividual`, `languages`, etc.)
- **Response (200 OK)**: Updated therapist object.

#### `GET /api/therapists/:therapistId/reviews`
Retrieves all client reviews and testimonials for a specific therapist.

#### `POST /api/therapists/:therapistId/reviews`
Submits a new client review.
- **Request Body**:
  ```json
  {
    "clientName": "Priya Sharma",
    "rating": 5,
    "comment": "Exceptional support and evidence-based CBT exercises."
  }
  ```
- **Response (201 Created)**: Created review object and recalculated aggregate rating.

---

### 3. Client CRM (`/api/clients`)

#### `GET /api/clients`
Retrieves all active clients assigned to the authenticated therapist.
- **Headers**: `Authorization: Bearer <token>`

#### `POST /api/clients`
Registers a new client intake record (Subject to tier limit check).
- **Headers**: `Authorization: Bearer <token>`
- **Request Body**:
  ```json
  {
    "name": "Aditya Roy",
    "email": "aditya.roy@example.com",
    "phone": "+91 99887 76655",
    "intake": {
      "age": 29,
      "gender": "Male",
      "presentingConcern": "Work stress and generalized anxiety.",
      "medicalHistory": "None",
      "emergencyContact": "+91 99887 00000 (Parent)"
    }
  }
  ```

#### `GET /api/clients/:id`
Retrieves full intake and medical context for a single client.

---

### 4. Scheduling & Bookings (`/api/scheduling`)

#### `GET /api/scheduling/availability`
Fetches therapist's weekly availability schedule, buffer times, and date overrides.

#### `POST /api/scheduling/availability`
Saves or modifies therapist weekly working hours and session buffer times.
- **Headers**: `Authorization: Bearer <token>`
- **Request Body**: `{ timezone, sessionDuration, bufferTime, weeklySchedule, overrides }`

#### `GET /api/scheduling/slots`
Calculates available and booked time slots for a given date.
- **Query Parameters**: `?therapistId=<id>&date=2026-10-15`
- **Response (200 OK)**:
  ```json
  {
    "date": "2026-10-15",
    "slots": [
      { "time": "09:00", "available": true, "isBooked": false },
      { "time": "10:00", "available": true, "isBooked": false },
      { "time": "14:00", "available": false, "isBooked": true, "bookedByOther": true }
    ]
  }
  ```

#### `POST /api/scheduling/book`
Books a therapy session and generates a meeting link.
- **Request Body**:
  ```json
  {
    "therapistId": "66e01a9b4000000000000001",
    "clientName": "Rohan Verma",
    "clientEmail": "rohan.v@example.com",
    "clientPhone": "+91 98765 43210",
    "sessionType": "individual",
    "date": "2026-10-15",
    "startTime": "10:00",
    "amount": 1500
  }
  ```
- **Response (201 Created)**: Session object with generated `meetingLink`.

#### `GET /api/scheduling/sessions`
Retrieves list of upcoming and completed sessions for therapist dashboard.
- **Headers**: `Authorization: Bearer <token>`

---

### 5. Payments & Invoicing (`/api/payments`)

#### `POST /api/payments/create-order`
Creates a Razorpay order.
- **Request Body**: `{ "amount": 1500, "currency": "INR" }`
- **Response (200 OK)**: `{ "order_id": "order_...", "amount": 150000, "key_id": "rzp_..." }`

#### `POST /api/payments/verify`
Validates payment signatures and records captured payment details with GST breakdown.
- **Request Body**:
  ```json
  {
    "razorpay_order_id": "order_xyz",
    "razorpay_payment_id": "pay_xyz",
    "razorpay_signature": "signature_hash",
    "clientName": "Rohan Verma",
    "grossAmount": 1500
  }
  ```
- **Response (200 OK)**: `{ "paymentId": "...", "invoiceUrl": "/api/payments/invoice/..." }`

#### `GET /api/payments/invoice/:paymentId`
Generates and downloads a clean, printable **GST Tax Invoice PDF** built with PDFKit.

#### `GET /api/payments/packages`
Returns bundled multi-session packages (3, 6, and 12 sessions) with pre-calculated discount rates.

---

### 6. Clinical Session Notes (`/api/notes`)

#### `GET /api/notes/therapist`
Retrieves all notes (both private and shared) for the authenticated therapist.
- **Headers**: `Authorization: Bearer <token>`
- **Query Parameters**: Optional `?clientId=<id>&sessionId=<id>`

#### `GET /api/notes/shared/:clientId`
**Strict Client Protection Endpoint**: Returns only `type: "shared"` notes for client portal views, stripping private diagnostic notes.

#### `POST /api/notes`
Saves a new session note (SOAP, DAP, or Freeform).
- **Headers**: `Authorization: Bearer <token>`
- **Request Body**:
  ```json
  {
    "sessionId": "sess_123",
    "clientId": "client_456",
    "type": "private",
    "templateFormat": "soap",
    "soap": {
      "subjective": "Client reports reduced panic frequency.",
      "objective": "Calm affect, regular breathing pattern.",
      "assessment": "Progress shown in cognitive restructuring.",
      "plan": "Continue bi-weekly thought logs."
    }
  }
  ```

---

### 7. Analytics (`/api/analytics`)

#### `GET /api/analytics/dashboard`
Fetches practice analytics metrics (Restricted to `Pro` and `Enterprise` tiers).
- **Headers**: `Authorization: Bearer <token>`
- **Response (200 OK)**: Total gross revenue, net revenue, active client counts, no-show rates, monthly revenue trend, and appointment breakdown.

---

### 8. System Health (`/api/health`)

#### `GET /api/health`
Returns system status and timestamp for uptime monitoring.

---

## 💬 Socket.io Real-Time Chat Service

The Socket.io chat server is mounted in `src/sockets/chatSocket.js`:

### Event Protocol:
1. **`join_room`** (Client -> Server):
   - Payload: `roomId` (e.g. `session_66e01a9b4000000000000201`)
   - Action: Socket joins the specified room channel.
2. **`send_message`** (Client -> Server):
   - Payload:
     ```json
     {
       "roomId": "session_66e01a9b4000000000000201",
       "sender": "Dr. Ashmita Singh",
       "text": "Hello Rohan, let's begin our session.",
       "timestamp": "14:00"
     }
     ```
   - Action: Server broadcasts the message to all participants in `roomId` via `receive_message`.
3. **`receive_message`** (Server -> Clients in Room):
   - Delivers message payload instantly to the active chat window.

---

## 🧾 Payment Gateway & PDF Invoice Generation

### Automated Invoice Architecture (`src/services/invoiceService.js`)
- **Engine**: PDFKit stream writing directly into HTTP responses (`Content-Type: application/pdf`).
- **Invoice Structure**:
  - Unfazed Brand Header & Invoice Reference Number
  - Billed To (Client details) & Service Provider (Therapist details)
  - Itemized Service Description & 50-minute session duration
  - Subtotal calculation
  - **Platform Fee (10%)** and **GST (18%)** calculation
  - **Total Amount Paid** badge and receipt timestamp

---

## ⚙️ Environment Variables

Create a `.env` file in the `unfazed-backend/` root directory:

```env
# Server Port
PORT=5000

# Database Connection (Leave empty or use localhost for auto-fallback)
MONGO_URI=mongodb://127.0.0.1:27017/unfazed

# JWT Authentication
JWT_SECRET=your_jwt_secret_super_key_unfazed_2026

# Razorpay Credentials (Optional / Simulated in test mode)
RAZORPAY_KEY_ID=rzp_test_your_key_id
RAZORPAY_KEY_SECRET=your_razorpay_secret_key

# CORS Configuration
CLIENT_URL=http://localhost:5173
```

---

## 🚀 Installation & Local Setup

### Prerequisites:
- [Node.js](https://nodejs.org/) (v18.0.0 or higher)
- [npm](https://www.npmjs.com/) (v9.0.0 or higher)

### Steps:

1. **Navigate to the backend directory**:
   ```bash
   cd unfazed-backend
   ```

2. **Install all dependencies**:
   ```bash
   npm install
   ```

3. **Start the development server with hot-reloading**:
   ```bash
   npm run dev
   ```

4. **Verify server is running**:
   Open [http://localhost:5000/api/health](http://localhost:5000/api/health) in your browser. You should see:
   ```json
   {
     "status": "online",
     "platform": "Unfazed MERN SaaS API",
     "timestamp": "..."
   }
   ```

---

## 🌐 Deployment Guide

### Deploying to Render / Railway / Heroku:
- **Build Command**: `npm install`
- **Start Command**: `node server.js`
- **Environment Variables**: Configure `PORT`, `MONGO_URI`, `JWT_SECRET`, `RAZORPAY_KEY_ID`, and `RAZORPAY_KEY_SECRET` in your hosting dashboard.
