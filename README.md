# TEAM V SHOOT — Premium Booking Web Application 🎬

> **SHOOT • EDIT • CREATE**  
> *Capturing Moments, Creating Memories*

A modern, high-performance, mobile-first booking web application built for **TEAM V SHOOT**, specializing in reels, events, weddings, promotions, concerts, and instant-delivery content across Telangana & Andhra Pradesh (TG & AP).

---

## 🌟 Key Features

1. **Cinematic Brand Identity**:
   - Matches official Team V Shoot poster design (Pitch black `#050505`, vibrant cinematic orange `#FF5A00`, bold typography, bracket corners, ember particles).
   - Responsive across mobile devices, tablets, and desktops.

2. **Instant 4-Step Booking Wizard (< 2 mins)**:
   - `1. PACKAGE` &rarr; `2. DETAILS` &rarr; `3. DATE & TIME` &rarr; `4. CONFIRM`
   - Real-time client & server validation with bot spam honeypot.
   - Pre-selects package directly when clicked from pricing section.
   - Post-submission instant celebration with Confetti & Booking ID.

3. **Dual WhatsApp Integration**:
   - Automated generation of professionally formatted booking messages sent directly to **+91 8464075814** (Primary) & **+91 9908530438** (Secondary).
   - Floating WhatsApp button and sticky mobile CTA bar.

4. **Transactional Email Notification System**:
   - Sends rich HTML booking notification with client contact info, shoot specifications, and timestamp to `TEAMVSHOOT_BOOKING_EMAIL`.
   - Supports SMTP credentials via `.env` with fallback memory/disk logging.

5. **Secure Admin Dashboard Panel**:
   - Password-protected authentication (JWT + bcrypt).
   - Live metrics: Total Bookings, New Bookings, Confirmed Bookings, Monthly Counts, Revenue.
   - Live search and filter by Date, Status, and Package.
   - Full booking inspector with status workflow (`New` &rarr; `Contacted` &rarr; `Confirmed` &rarr; `Completed` &rarr; `Cancelled`).
   - One-click client WhatsApp reply link generator.
   - Complete CSV export.

6. **Cinematic Portfolio & Services**:
   - 6 Premium Service Cards: Events, Weddings, Promotions, Concerts, Reels, Instant Delivery.
   - Filterable portfolio gallery with simulated reel preview modals.
   - Official Instagram connection (`@teamvshoot`).

---

## 🚀 Quick Start Guide

### 1. Installation
```bash
npm install
```

### 2. Run the Full-Stack Application
```bash
npm start
# Server will run at http://localhost:5000
```

### 3. Run Frontend Development Server (Hot Reload)
```bash
npm run dev
# Vite dev server runs at http://localhost:5173
```

---

## 🔐 Default Admin Credentials

- **URL**: Click **"Admin"** in the top navigation or footer
- **Username**: `admin`
- **Password**: `admin@teamv2026`

*(Admin credentials and secrets can be configured inside `.env`)*

---

## ⚙️ Environment Configuration (`.env`)

```ini
PORT=5000

# Target email where booking notifications are delivered
TEAMVSHOOT_BOOKING_EMAIL=teamvshoot@gmail.com

# Admin Authentication
ADMIN_USERNAME=admin
ADMIN_PASSWORD=admin@teamv2026
JWT_SECRET=teamvshoot_super_secure_jwt_secret_2026_key!

# Optional SMTP Settings for Live Email Dispatch
SMTP_HOST=smtp.gmail.com
SMTP_PORT=587
SMTP_USER=
SMTP_PASS=
SMTP_FROM="Team V Shoot Bookings" <noreply@teamvshoot.com>
```

---

## 📁 Project Architecture

```
project 1/
├── data/                    # Persistent database storage & email logs
│   ├── teamvshoot.json      # JSON SQLite-compatible store
│   └── email_logs.json      # Outgoing email dispatch records
├── server/                  # Express REST API & services
│   ├── index.js             # API routes & static server
│   ├── db.js                # Database CRUD operations & indexing
│   ├── email.js             # HTML email dispatcher (Nodemailer)
│   ├── whatsapp.js          # WhatsApp message generator
│   └── auth.js              # JWT & bcrypt admin auth
├── src/                     # Modern React frontend
│   ├── components/          # Reusable UI components
│   │   ├── Navbar.jsx
│   │   ├── Hero.jsx
│   │   ├── Services.jsx
│   │   ├── Packages.jsx
│   │   ├── BookingModal.jsx
│   │   ├── Portfolio.jsx
│   │   ├── WhyUs.jsx
│   │   ├── HowItWorks.jsx
│   │   ├── InstagramSection.jsx
│   │   ├── ContactSection.jsx
│   │   ├── Footer.jsx
│   │   ├── MobileStickyCTA.jsx
│   │   ├── AdminPortal.jsx
│   │   ├── ParticlesBackground.jsx
│   │   └── Icons.jsx
│   ├── App.jsx              # Main App wrapper
│   ├── index.css            # Custom CSS design system
│   └── main.jsx             # React DOM root
├── scripts/                 # Verification & test scripts
│   └── test_api.js          # End-to-end API test suite
├── index.html               # SEO metadata & fonts
├── package.json             # Dependencies & scripts
└── vite.config.js           # Vite build configuration
```

---

## 📞 Official Brand Contacts

- **Primary Phone**: `+91 8464075814`
- **Secondary Phone**: `+91 9908530438`
- **Instagram**: [`@teamvshoot`](https://instagram.com/teamvshoot)
- **Coverage**: Telangana & Andhra Pradesh (TG & AP)
