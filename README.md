# 🌿 Unfazed - Mental Health SaaS & Practice Management Platform

[![Live App](https://img.shields.io/badge/Live%20App-Vercel-000000?style=for-the-badge&logo=vercel&logoColor=white)](https://unfazed-unlox.vercel.app/)
[![API Status](https://img.shields.io/badge/Backend%20API-Render-46E3B7?style=for-the-badge&logo=render&logoColor=white)](https://unfazed-unlox.onrender.com/api/health)
[![React 19](https://img.shields.io/badge/Frontend-React%2019%20%7C%20Vite-61DAFB?style=for-the-badge&logo=react&logoColor=black)](unfazed-frontend/)
[![Node Express](https://img.shields.io/badge/Backend-Node%20%7C%20Express%205-339933?style=for-the-badge&logo=node.js&logoColor=white)](unfazed-backend/)
[![Database](https://img.shields.io/badge/Database-MongoDB%20%2B%20Embedded%20Engine-47A248?style=for-the-badge&logo=mongodb&logoColor=white)](unfazed-backend/)

---

## 📖 Executive Summary

**Unfazed** is a full-stack, enterprise-grade mental health care ecosystem and practice management SaaS platform. It bridges the gap between individuals seeking psychological support and licensed therapists managing independent or clinic-based practices.

Unfazed combines a **consumer-facing discovery & booking portal** with a **therapist practice operating system** featuring appointment scheduling with double-booking prevention, clinical session documentation (**SOAP** and **DAP** note formats), client intake and CRM, real-time WebSocket communication, Razorpay payments with automated GST PDF invoice generation, and tier-based feature gating.

### 🌐 Live Deployment Links
- **Client Application (Vercel)**: [https://unfazed-unlox.vercel.app/](https://unfazed-unlox.vercel.app/)
- **Backend API Base (Render)**: [https://unfazed-unlox.onrender.com/api](https://unfazed-unlox.onrender.com/api)
- **API Health Check Endpoint**: [https://unfazed-unlox.onrender.com/api/health](https://unfazed-unlox.onrender.com/api/health)

---

## 🏛️ System Architecture

```mermaid
flowchart TB
    subgraph ClientLayer["Frontend Layer (React 19 + Vite)"]
        Landing["Public Portal & Directory (/therapists)"]
        PublicSlug["Branded Therapist Profile (/:slug)"]
        BookingEngine["Slot Picker & Razorpay Checkout"]
        TherapistPortal["Therapist Dashboard & CRM"]
        NoteEditorComp["Clinical Notes Suite (SOAP/DAP)"]
        AnalyticsComp["Practice Analytics (Recharts)"]
        ChatWindowComp["Live Session Chat (Socket.io)"]
    end

    subgraph APILayer["API & Business Logic (Express 5 + Node.js)"]
        Router["Express REST API Router (/api/*)"]
        AuthMW["JWT Auth & Interceptors"]
        EntitleMW["Entitlement Gatekeeper (canAccess)"]
        
        AuthCtrl["Auth Controller"]
        TherapistCtrl["Therapist Controller"]
        ScheduleCtrl["Scheduling Controller"]
        PaymentCtrl["Payment & Webhook Controller"]
        NoteCtrl["Clinical Notes Controller"]
        AnalyticsCtrl["Analytics Controller"]
        ClientCtrl["Client CRM Controller"]
        
        SocketServer["Socket.io Real-Time Chat Server"]
    end

    subgraph ServiceLayer["Shared Services & Engines"]
        PDFGen["PDFKit GST Invoice Generator"]
        NotifService["Notification & Alert Service"]
        EntitlementEngine["Tier Limit Engine"]
    end

    subgraph DataLayer["Persistence & Storage"]
        MongoPrimary[(Native MongoDB / Atlas)]
        MongoMemory[(In-Memory Embedded MongoDB)]
    end

    ClientLayer <-->|HTTPS / REST API| Router
    ClientLayer <-->|WebSockets (WSS)| SocketServer
    
    Router --> AuthMW --> EntitleMW
    EntitleMW --> AuthCtrl & TherapistCtrl & ScheduleCtrl & PaymentCtrl & NoteCtrl & AnalyticsCtrl & ClientCtrl
    
    PaymentCtrl --> PDFGen
    ScheduleCtrl & PaymentCtrl --> NotifService
    EntitleMW --> EntitlementEngine
    
    AuthCtrl & TherapistCtrl & ScheduleCtrl & PaymentCtrl & NoteCtrl & AnalyticsCtrl & ClientCtrl --> MongoPrimary
    MongoPrimary -.->|Auto-Fallback on Failure| MongoMemory
```

---

## ✨ Core Features & Platform Capabilities

### 👨‍⚕️ 1. Therapist Practice Management Suite
- **Practice Dashboard**: Real-time snapshot of weekly bookings, client caseload, monthly gross/net earnings, and no-show statistics.
- **Availability & Buffer Manager**: Granular weekly schedule configuration (start/end times, slot durations, buffer times, and specific date overrides).
- **Clinical Client CRM**: Comprehensive directory of client records, emergency contacts, medical histories, presenting concerns, and digital consent tracking.
- **Clinical Note Documentation (SOAP / DAP / Freeform)**:
  - **SOAP**: Subjective, Objective, Assessment, Plan.
  - **DAP**: Description, Assessment, Plan.
  - **Freeform**: Flexible session summaries.
  - **Strict Security Barrier**: Clear separation between therapist-private diagnostic notes and client-shared takeaways.
- **Revenue & Practice Analytics**: Visual charts powered by Recharts illustrating 5-month revenue trajectories, session completion vs. no-show ratios.
- **Subscription Tier Guard**: Dynamic enforcement for Free, Starter, Pro, and Enterprise tiers.

### 👤 2. Patient Discovery & Care Portal
- **Therapist Search & Filtering**: Multi-criteria search by clinical specialty (Anxiety, Depression, Trauma, Couples, Child), spoken language, and gender.
- **Personalized Therapist Vanity URLs (`/:slug`)**: Distinct public profiles (e.g. `/ashmita-singh`) highlighting qualifications, experience, session fees, verified reviews, and interactive booking widgets.
- **Interactive Slot Selector**: Conflict-free date and time slot selector that synchronizes directly with practitioner availability.
- **Secure Razorpay Payment Modal**: Fast online checkout supporting Cards, UPI, and Netbanking.
- **Automated Tax Invoice Generation**: Instant downloadable PDF invoices with calculated GST (18%) and itemized breakdown.
- **Client Self-Service Portal**: Secure hub to view scheduled sessions, Google Meet links, and therapist-shared takeaways.
- **Real-Time Live Chat**: In-session messaging window with instant WebSocket delivery.

### 🏢 3. Corporate Wellness & Specialties
- **Employee Experience Program (EEP)**: Enterprise mental wellness workshops, leadership coaching, and employee counseling inquiry forms.
- **Specialties Directory**: Specialized guides for Anxiety, Clinical Depression, OCD, ADHD, Grief, Trauma, and Relationship dynamics.

---

## 🛠️ Unified Technology Stack

| Layer | Technology | Key Libraries & Tooling |
| :--- | :--- | :--- |
| **Frontend** | React 19, Vite 8 | Tailwind CSS v4, React Router v7, Recharts, Lucide React, React Hook Form, React Toastify, Axios, Socket.io Client |
| **Backend** | Node.js, Express 5 | Mongoose 9, Socket.io 4, PDFKit 0.20, Razorpay SDK, BcryptJS, JSONWebToken, Express-Validator, Nodemailer |
| **Database** | MongoDB & Memory Engine | MongoDB Atlas, Local MongoDB Daemon, `mongodb-memory-server` for zero-configuration local fallbacks |
| **Deployment** | Vercel & Render | Vercel SPA rewrites, Render Web Service, Git continuous deployment |

---

## 📁 Repository Structure

```
Unfazed-Unlox/
├── README.md                      # Master project documentation (You are here)
├── vercel.json                    # Root deployment configuration
├── .gitignore                     # Monorepo git ignore rules
│
├── unfazed-backend/               # Node.js + Express REST API & Socket.io Server
│   ├── README.md                  # 📘 Detailed Backend Documentation
│   ├── server.js                  # HTTP and WebSocket server entry point
│   ├── package.json               # Backend dependencies & dev scripts
│   └── src/
│       ├── app.js                 # Express application bootstrap & route mounting
│       ├── config/                # Database (Native + In-Memory) & Razorpay config
│       ├── controllers/           # Business logic controllers (Auth, CRM, Notes, etc.)
│       ├── middleware/            # JWT Auth, Tier Entitlement, & Error middleware
│       ├── models/                # Mongoose schemas (Therapist, Client, Session, etc.)
│       ├── routes/                # Modular API route definitions
│       ├── services/              # PDFKit Invoice, Notification, & Entitlement services
│       ├── sockets/               # Socket.io chat handlers & room management
│       └── utils/                 # Slug generation & helper utilities
│
└── unfazed-frontend/              # React 19 + Vite Client Application
    ├── README.md                  # 📘 Detailed Frontend Documentation
    ├── index.html                 # HTML5 entry with Google Fonts
    ├── vite.config.js             # Vite configuration with Tailwind CSS v4 plugin
    ├── package.json               # Frontend dependencies & build scripts
    ├── vercel.json                # Single-Page Application routing rewrites
    └── src/
        ├── main.jsx               # React DOM hydration
        ├── App.jsx                # App wrapper with AuthProvider & Toast notifications
        ├── index.css              # Global styles & Tailwind CSS v4 imports
        ├── api/                   # Axios client instance with auth interceptors
        ├── components/            # Reusable components (Analytics, Chat, CRM, Notes, Scheduling)
        ├── context/               # Global AuthContext & state persistence
        ├── hooks/                 # Custom hooks (e.g. useEntitlement)
        ├── pages/                 # 21 Application pages & dashboards
        └── routes/                # React Router v7 routing definitions
```

---

## ⚡ Quickstart & Local Setup

### Prerequisites
- [Node.js](https://nodejs.org/) (v18.0.0 or higher)
- [npm](https://www.npmjs.com/) (v9.0.0 or higher)
- [Git](https://git-scm.com/)

---

### Step 1: Clone the Repository
```bash
git clone https://github.com/sampatakumar/Unfazed-Unlox.git
cd Unfazed-Unlox
```

---

### Step 2: Set Up and Run the Backend API
1. Open a terminal and navigate to `unfazed-backend/`:
   ```bash
   cd unfazed-backend
   ```
2. Install dependencies:
   ```bash
   npm install
   ```
3. Create a `.env` file (or use default zero-config auto-fallback):
   ```env
   PORT=5000
   MONGO_URI=mongodb://127.0.0.1:27017/unfazed
   JWT_SECRET=your_jwt_secret_key_unfazed
   RAZORPAY_KEY_ID=rzp_test_your_key_id
   RAZORPAY_KEY_SECRET=your_razorpay_secret_key
   ```
4. Start the backend development server:
   ```bash
   npm run dev
   ```
   *The backend will boot at `http://localhost:5000`. If native MongoDB is not running, it automatically switches to an embedded database.*

---

### Step 3: Set Up and Run the Frontend Client
1. Open a second terminal window and navigate to `unfazed-frontend/`:
   ```bash
   cd unfazed-frontend
   ```
2. Install dependencies:
   ```bash
   npm install
   ```
3. Create a `.env` file (optional if testing with default local API):
   ```env
   VITE_API_BASE_URL=http://localhost:5000/api
   ```
4. Start the Vite development server:
   ```bash
   npm run dev
   ```
5. Open your browser and navigate to:
   ```
   http://localhost:5173
   ```

---

## 🔐 Environment Variables Reference

### Backend (`unfazed-backend/.env`)
| Variable | Description | Example / Default |
| :--- | :--- | :--- |
| `PORT` | API server listening port | `5000` |
| `MONGO_URI` | MongoDB connection URI | `mongodb://127.0.0.1:27017/unfazed` |
| `JWT_SECRET` | Secret key used to sign and verify JWT tokens | `super_secret_jwt_key_2026` |
| `RAZORPAY_KEY_ID` | Razorpay Key ID | `rzp_test_...` |
| `RAZORPAY_KEY_SECRET` | Razorpay Secret Key | `your_secret` |
| `CLIENT_URL` | Allowed client origin for CORS | `http://localhost:5173` |

### Frontend (`unfazed-frontend/.env`)
| Variable | Description | Example / Default |
| :--- | :--- | :--- |
| `VITE_API_BASE_URL` | Base URL for REST API endpoints | `http://localhost:5000/api` |
| `VITE_SOCKET_URL` | WebSocket server URL | `http://localhost:5000` |

---

## 🔒 Subscription Tiers & Feature Matrix

The platform incorporates an entitlement engine enforcing feature caps:

| Capability | Free | Starter | Pro | Enterprise |
| :--- | :---: | :---: | :---: | :---: |
| **Active Client Limit** | 5 | 25 | 100 | Unlimited |
| **Clinical Notes Format** | Freeform | Freeform, SOAP | Freeform, SOAP, DAP | Freeform, SOAP, DAP |
| **Practice Analytics** | Basic | Basic | Advanced Revenue & No-Show | Custom Enterprise |
| **Custom Branded Slug (`/:slug`)** | ✅ | ✅ | ✅ | ✅ |
| **Automated GST Invoices** | ✅ | ✅ | ✅ | ✅ |
| **Real-Time Messaging** | ✅ | ✅ | ✅ | ✅ |
| **WhatsApp Session Alerts** | ❌ | ❌ | ✅ | ✅ |

---

## 📚 Detailed Sub-Package Documentation

For in-depth architectural breakdowns, endpoint schemas, data models, and component hierarchies, refer to the dedicated READMEs:

- 📘 **[Backend Documentation (`unfazed-backend/README.md`)](unfazed-backend/README.md)**: Detailed API specs, database schemas, Socket.io protocol, and PDF generation mechanics.
- 📘 **[Frontend Documentation (`unfazed-frontend/README.md`)](unfazed-frontend/README.md)**: Page-by-page walkthrough, component hierarchy, React 19 architecture, and state management.

---

## 📜 License & Credits

This project is built and maintained as part of the **Unlox Major Project**.
All rights reserved © 2026 **Unfazed Mental Health Platform**.