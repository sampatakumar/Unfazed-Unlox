# Unfazed Frontend - Modern React 19 Client & Therapist Practice Management Portal

The **Unfazed Frontend** is a Single-Page Application (SPA) built with **React 19**, **Vite**, **Tailwind CSS v4**, and **React Router v7**. It delivers an intuitive, empathetic patient discovery and booking experience alongside a suite of SaaS practice management tools for licensed therapists, including interactive scheduling, a client CRM, clinical note editors (SOAP & DAP), revenue analytics visualizations, and real-time session messaging.

---

## 📑 Table of Contents

- [Overview & User Experience](#-overview--user-experience)
- [Key Features](#-key-features)
- [Technology Stack](#-technology-stack)
- [Project Directory Structure](#-project-directory-structure)
- [Page & Routing Map](#-page--routing-map)
- [Component Hierarchy & Architecture](#-component-hierarchy--architecture)
  - [1. Scheduling (`src/components/scheduling`)](#1-scheduling-srccomponentsscheduling)
  - [2. Clinical Notes (`src/components/notes`)](#2-clinical-notes-srccomponentsnotes)
  - [3. Client CRM (`src/components/crm`)](#3-client-crm-srccomponentscrm)
  - [4. Analytics & Visualization (`src/components/analytics`)](#4-analytics--visualization-srccomponentsanalytics)
  - [5. Payments & Invoicing (`src/components/payments`)](#5-payments--invoicing-srccomponentspayments)
  - [6. Real-Time Chat (`src/components/chat`)](#6-real-time-chat-srccomponentschat)
  - [7. Common & Modals (`src/components/common`)](#7-common--modals-srccomponentscommon)
- [Global State & Authentication Architecture](#-global-state--authentication-architecture)
- [Feature Entitlements & Subscription Tiers](#-feature-entitlements--subscription-tiers)
- [API Integration & Axios Interceptors](#-api-integration--axios-interceptors)
- [Environment Variables](#-environment-variables)
- [Installation & Local Setup](#-installation--local-setup)
- [Production Build & Vercel Deployment](#-production-build--vercel-deployment)

---

## 🎨 Overview & User Experience

Unfazed is designed with a mental health-first aesthetic:
- **Calming Color Palette**: Tailored emerald greens, soothing teals, slate grays, and warm neutral accents.
- **Glassmorphism & Micro-Animations**: Smooth transitions, backdrop-blur modals, and interactive hover states.
- **Dual-Perspective Navigation**: Seamless navigation between public discovery (clients finding care) and authenticated practice management (therapists administering care).

---

## ⚡ Key Features

### 👤 For Patients & Clients:
1. **Therapist Directory & Filter Engine**: Filter verified psychologists by clinical concern (Anxiety, Depression, Trauma, Relationships), language, and gender.
2. **Branded Public Profiles (`/:slug`)**: Personalized profile pages displaying bio, qualifications, pricing, reviews, and interactive booking widgets.
3. **Interactive Slot Picker**: Real-time calendar slot selector with automatic conflict prevention and double-booking detection.
4. **Razorpay Checkout Modal**: Seamless online payment modal with instant PDF GST tax invoice generation and download.
5. **Client Self-Service Portal**: Secure view for upcoming appointments, meeting links, and therapist-shared session takeaways.
6. **Live In-Session Chat**: Real-time WebSocket messaging window for instant text communication.

### 👨‍⚕️ For Mental Health Practitioners:
1. **Unified Therapist Dashboard**: Quick KPI summaries, upcoming session queues, active client count, and revenue highlights.
2. **Weekly Availability & Buffer Manager**: Configure weekly working days, slot intervals, session durations, and custom date overrides.
3. **Clinical Client CRM**: Track client intake profiles, presenting concerns, contact info, and consent logs.
4. **Structured Note Editor (SOAP / DAP / Freeform)**: Clinical documentation tools with clear segregation between therapist-private notes and client-shared takeaways.
5. **Revenue & Practice Analytics (Recharts)**: Interactive bar and area charts displaying monthly gross/net earnings and session attendance breakdowns.
6. **Tier-Gated Feature Modals**: Built-in `UpgradeModal` triggers when attempting to access tier-restricted features (e.g. adding clients beyond quota or accessing advanced DAP templates).

---

## 🛠 Technology Stack

| Technology | Version | Purpose |
| :--- | :--- | :--- |
| **React** | `^19.2.8` | Core UI library & declarative component model |
| **Vite** | `^8.2.0` | Lightning-fast development server and optimized bundler |
| **React Router** | `^7.18.2` | Declarative client-side routing & dynamic slug matching |
| **Tailwind CSS** | `^4.3.3` | Modern utility-first styling with `@tailwindcss/vite` |
| **Recharts** | `^3.10.1` | Interactive SVG-based data visualization charts |
| **Lucide React** | `^1.43.0` | Consistent, accessible iconography |
| **Socket.io Client** | `^4.8.3` | Real-time WebSocket communication client |
| **Axios** | `^1.19.0` | HTTP client with request/response interceptors |
| **React Hook Form** | `^7.87.0` | Performant form state handling and validation |
| **React Toastify** | `^11.1.0` | Non-blocking toast notifications for system alerts |
| **date-fns** | `^4.4.0` | Modern date manipulation and formatting library |

---

## 📁 Project Directory Structure

```
unfazed-frontend/
├── public/                        # Static assets, logos, and favicon
├── index.html                     # HTML5 entry page with Google Fonts
├── vite.config.js                 # Vite bundler configuration & plugins
├── package.json                   # Dependencies and npm scripts
├── vercel.json                    # Single-Page Application (SPA) routing configuration
└── src/
    ├── main.jsx                   # React root hydration
    ├── App.jsx                    # Root component with ToastContainer & AuthProvider
    ├── index.css                  # Global styles, Tailwind imports, CSS variables
    ├── api/
    │   └── axiosInstance.js       # Configured Axios instance with auto-token injection
    ├── context/
    │   └── AuthContext.jsx        # Therapist authentication state & session persistence
    ├── hooks/
    │   └── useEntitlement.js      # Feature gating hook based on subscription tier
    ├── routes/
    │   └── AppRoutes.jsx          # Route declarations for all 21+ pages
    ├── components/
    │   ├── analytics/
    │   │   └── RevenueChart.jsx   # Recharts monthly revenue and session breakdown graphs
    │   ├── chat/
    │   │   └── ChatWindow.jsx     # Socket.io live chat box component
    │   ├── common/
    │   │   ├── Navbar.jsx         # Responsive global navigation with auth triggers
    │   │   ├── Footer.jsx         # Global footer with quick links & corporate info
    │   │   └── UpgradeModal.jsx   # Modal prompting upgrade when tier limits are reached
    │   ├── crm/
    │   │   └── ClientTable.jsx    # Therapist client table with intake drawer & search
    │   ├── notes/
    │   │   └── NoteEditor.jsx     # SOAP, DAP, & Freeform clinical note editor
    │   ├── payments/
    │   │   └── CheckoutModal.jsx  # Razorpay checkout & invoice download modal
    │   └── scheduling/
    │       └── SlotPicker.jsx     # Date picker & interactive time-slot grid
    └── pages/
        ├── HomePage.jsx           # Landing page with hero, service highlights, reviews & FAQ
        ├── TherapistsPage.jsx     # Directory of therapists with multi-criteria filtering
        ├── TherapistPublicProfile.jsx # Vanity profile page (e.g. /:slug) with booking widget
        ├── BookingPage.jsx        # Dedicated multi-step session booking workflow
        ├── ServiceIndividualPage.jsx # Individual therapy marketing & details
        ├── ServiceCouplePage.jsx  # Couples counseling marketing & details
        ├── ServiceChildPage.jsx   # Child & adolescent therapy marketing & details
        ├── SpecialtiesPage.jsx    # Comprehensive mental health concerns directory
        ├── CorporatePage.jsx      # Employee Experience Program (EEP) corporate solutions
        ├── BlogListPage.jsx       # Mental health articles & educational blog list
        ├── BlogDetailPage.jsx     # In-depth clinical article reader
        ├── AboutPage.jsx          # Mission, philosophy, terms, privacy, & refund policies
        ├── ContactPage.jsx        # Contact & support inquiry form
        ├── LoginPage.jsx          # Therapist portal authentication form
        ├── RegisterPage.jsx       # Therapist onboarding & registration form
        ├── TherapistDashboardPage.jsx # Main practice control center
        ├── TherapistSchedulePage.jsx  # Weekly hours & slot configuration
        ├── TherapistClientsPage.jsx   # Client CRM & intake review page
        ├── TherapistNotesPage.jsx     # Session documentation & clinical notes management
        ├── TherapistAnalyticsPage.jsx # Practice revenue & no-show statistics
        └── ClientPortalPage.jsx   # Patient portal for appointments & shared takeaways
```

---

## 🗺 Page & Routing Map

| Route Path | Component | Description | Access |
| :--- | :--- | :--- | :--- |
| `/` | `HomePage` | Hero section, services, testimonials, FAQs, and CTA | Public |
| `/therapists` | `TherapistsPage` | Therapist search with filters (concern, language, gender) | Public |
| `/:slug` or `/therapist/:slug` | `TherapistPublicProfile` | Public branded therapist page with pricing, reviews, and booking | Public |
| `/therapist/:type/:therapistId`| `BookingPage` | Dedicated direct booking page | Public |
| `/services/individual-therapy` | `ServiceIndividualPage` | Specialized page for 1-on-1 psychotherapy | Public |
| `/services/couple-therapy` | `ServiceCouplePage` | Relationship & couples counseling | Public |
| `/services/children-therapy` | `ServiceChildPage` | Child & teen behavioral therapy | Public |
| `/specialties` | `SpecialtiesPage` | Anxiety, Depression, OCD, ADHD, Trauma directory | Public |
| `/employee-experience-program` | `CorporatePage` | Corporate mental wellness packages & lead capture | Public |
| `/blog` | `BlogListPage` | Mental health articles & evidence-based guides | Public |
| `/blog/Article/:slug` | `BlogDetailPage` | Full article view with author metadata | Public |
| `/about`, `/privacy-policy`, etc. | `AboutPage` | Platform mission, privacy policy, terms, and refunds | Public |
| `/contact-us` | `ContactPage` | Support contact and feedback form | Public |
| `/auth/login` | `LoginPage` | Therapist login with JWT token generation | Public |
| `/auth/register` | `RegisterPage` | Therapist onboarding & profile initialization | Public |
| `/therapist/dashboard` | `TherapistDashboardPage`| Overview of appointments, client count, and revenue | Therapist |
| `/therapist/schedule` | `TherapistSchedulePage` | Working hours, buffer intervals, and day availability | Therapist |
| `/therapist/clients` | `TherapistClientsPage` | Client CRM, intake records, and consent statuses | Therapist |
| `/therapist/notes` | `TherapistNotesPage` | Clinical documentation with SOAP/DAP templates | Therapist |
| `/therapist/analytics` | `TherapistAnalyticsPage`| Practice revenue charts & attendance metrics | Therapist |
| `/client/portal` | `ClientPortalPage` | Patient portal for meeting links & shared notes | Client |

---

## 🧩 Component Hierarchy & Architecture

### 1. Scheduling (`src/components/scheduling`)
- **`SlotPicker.jsx`**:
  - Displays dynamic dates with active selection states.
  - Fetches real-time slot availability from `/api/scheduling/slots`.
  - Visual indicators for **Available**, **Booked / Unavailable**, and **Selected** slots.
  - Automatically handles double-booking protection and provides fallback slots during offline mode.

### 2. Clinical Notes (`src/components/notes`)
- **`NoteEditor.jsx`**:
  - Supports template switching: **SOAP** (Subjective, Objective, Assessment, Plan), **DAP** (Description, Assessment, Plan), and **Freeform**.
  - Toggle between **Private Clinical Notes** (only visible to therapist) and **Shared Patient Takeaways** (visible in Client Portal).
  - Integrates with `useEntitlement` to trigger upgrade modals if a therapist on a lower tier attempts to use advanced DAP templates.

### 3. Client CRM (`src/components/crm`)
- **`ClientTable.jsx`**:
  - Filterable table displaying client name, contact details, assigned tags, last session date, and clinical status (`active`, `discharged`).
  - Slide-out intake inspection drawer showing age, presenting concerns, medical history, and emergency contact details.

### 4. Analytics & Visualization (`src/components/analytics`)
- **`RevenueChart.jsx`**:
  - Recharts **AreaChart** visualizing 5-month Gross vs. Net Revenue trends.
  - Recharts **BarChart** / **PieChart** breaking down session statuses (Completed, Scheduled, No-Show, Cancelled).
  - Quick summary cards for **Active Clients**, **Gross Earnings**, **Net Earnings**, and **No-Show Rate**.

### 5. Payments & Invoicing (`src/components/payments`)
- **`CheckoutModal.jsx`**:
  - Displays service summary, duration, and price in INR.
  - Integrates with Razorpay checkout script with simulated fallback for testing environments.
  - On successful transaction, triggers a direct download of the generated PDF Tax Invoice.

### 6. Real-Time Chat (`src/components/chat`)
- **`ChatWindow.jsx`**:
  - Connects to backend Socket.io server.
  - Joins session-specific room channels (`join_room`).
  - Sends and receives real-time messages with optimistic UI updates.

### 7. Common & Modals (`src/components/common`)
- **`Navbar.jsx`**: Responsive navbar with mobile drawer, quick links, active page indicators, and login/dashboard toggle.
- **`Footer.jsx`**: Comprehensive footer with emergency helpline numbers (e.g. Tele-MANAS, Vandrevala Foundation), legal links, and platform badges.
- **`UpgradeModal.jsx`**: Modern glassmorphic dialog showcasing Free vs. Starter vs. Pro vs. Enterprise feature tiers with one-click upgrade actions.

---

## 🔐 Global State & Authentication Architecture

Authentication is managed globally through `src/context/AuthContext.jsx`:

```jsx
// Accessing user & auth actions anywhere in the application:
import { useAuth } from "../context/AuthContext";

const { user, token, login, logout, isAuthenticated, updateProfile } = useAuth();
```

- **Persistence**: Auth tokens and active therapist metadata are automatically stored and retrieved from `localStorage` (`unfazed_token`, `unfazed_user`, `unfazed_therapist_id`).
- **Demo Fallback**: If no user is logged in, a fallback therapist profile (`Dr. Ashmita Singh`) is available for zero-friction evaluation of all authenticated features.

---

## 🛡 Feature Entitlements & Subscription Tiers

The `useEntitlement(featureKey)` custom hook provides simple, declarative feature gating across frontend components:

```jsx
import useEntitlement from "../hooks/useEntitlement";

const { allowed, reason, tier, openUpgradeModal, UpgradeModalComponent } = useEntitlement("use_dap_notes");

const handleSelectTemplate = (template) => {
  if (template === "dap" && !allowed) {
    openUpgradeModal();
    return;
  }
  setTemplateFormat(template);
};
```

---

## 🌐 API Integration & Axios Interceptors

All backend communication is centralized in `src/api/axiosInstance.js`:
- Automatically prefixes base URL (`VITE_API_BASE_URL` or fallback `https://unfazed-unlox.onrender.com/api`).
- Injects `Authorization: Bearer <token>` on every request.
- Injects `x-therapist-id` header to ensure consistent data scoping across requests.

---

## ⚙️ Environment Variables

Create a `.env` file in `unfazed-frontend/` to point to a local backend API:

```env
# Backend API Base URL
VITE_API_BASE_URL=http://localhost:5000/api

# Backend Socket.io URL (defaults to host of VITE_API_BASE_URL)
VITE_SOCKET_URL=http://localhost:5000
```

---

## 🚀 Installation & Local Setup

### Prerequisites:
- [Node.js](https://nodejs.org/) (v18.0.0 or higher)
- [npm](https://www.npmjs.com/) (v9.0.0 or higher)

### Steps:

1. **Navigate to the frontend directory**:
   ```bash
   cd unfazed-frontend
   ```

2. **Install all dependencies**:
   ```bash
   npm install
   ```

3. **Start the Vite development server**:
   ```bash
   npm run dev
   ```

4. **Open in Browser**:
   Navigate to [http://localhost:5173](http://localhost:5173).

---

## 📦 Production Build & Vercel Deployment

### Build for Production:
```bash
npm run build
```
This produces an optimized production bundle in the `dist/` directory.

### Preview Production Build Locally:
```bash
npm run preview
```

### Vercel Deployment:
The project includes `vercel.json` configured for client-side routing rewrites:
```json
{
  "rewrites": [
    {
      "source": "/(.*)",
      "destination": "/index.html"
    }
  ]
}
```
Deploy instantly by linking your GitHub repository to Vercel with framework preset set to **Vite**.
