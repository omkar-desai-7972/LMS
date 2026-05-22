# EduTrack — Training Institute Management System

A complete MERN-stack web app to manage a training institute's daily operations: enquiries, students, courses, batches, fees (with Razorpay), and certificates.

## ✨ Features

- **Three roles**: Admin (full access), Trainer (own batches + certificates), Student (own profile + pay fees + download certificates)
- **Enquiry Management**: capture, follow-up, and convert leads to students
- **Student Management**: full CRUD, auto-generated IDs (`STU-2026-0001`), auto-login creation
- **Course Management**: catalog with code, duration, fees
- **Batch Management**: cohorts with trainer + student assignment
- **Fees Management**: cash/UPI/card recording + **Razorpay online payment** + PDF receipts
- **Certificate Management**: issue with grade + downloadable PDF certificates (landscape, designed)
- **Reports & Dashboard**: students, revenue, pending fees, monthly revenue line chart, course-wise doughnut, batch-wise bar chart (Chart.js)
- **PDF Generation**: receipts and certificates via PDFKit
- **JWT Auth** with role-based authorization

## 🛠 Tech Stack

| Layer       | Tech                                                 |
| ----------- | ---------------------------------------------------- |
| Frontend    | React 18, Vite, Tailwind CSS, React Router, Chart.js |
| Backend     | Node.js, Express, Mongoose                           |
| Database    | MongoDB (local)                                      |
| Auth        | JWT + bcrypt                                         |
| Payments    | Razorpay (Orders API + signature verification)       |
| PDFs        | PDFKit                                               |
| UI Icons    | lucide-react                                         |
| Notifications | react-hot-toast                                    |

## 📁 Project Structure

```
edutrack/
├── backend/
│   ├── config/db.js
│   ├── controllers/   (auth, enquiry, student, course, batch, trainer, fee, certificate, report, payment)
│   ├── middleware/auth.js
│   ├── models/        (User, Trainer, Enquiry, Student, Course, Batch, Fee, Certificate)
│   ├── routes/
│   ├── utils/seed.js
│   ├── server.js
│   ├── package.json
│   └── .env.example
└── frontend/
    ├── public/favicon.svg
    ├── src/
    │   ├── components/  (Layout, Modal, PageHeader, EmptyState)
    │   ├── pages/       (Login, Dashboard, Enquiries, Students, Courses, Batches, Trainers, Fees, Certificates, StudentPortal, StudentFees, StudentCerts)
    │   ├── context/AuthContext.jsx
    │   ├── services/    (api.js, razorpay.js)
    │   ├── utils/format.js
    │   ├── App.jsx, main.jsx, index.css
    ├── index.html, package.json, vite.config.js, tailwind.config.js, postcss.config.js
```

## 🚀 Setup

### Prerequisites

- **Node.js** 18+
- **MongoDB** running locally on `mongodb://127.0.0.1:27017` (install MongoDB Community Edition or run via Docker: `docker run -d -p 27017:27017 mongo`)

### 1. Backend

```bash
cd backend
npm install
cp .env.example .env
# Edit .env — paste your Razorpay test keys
npm run seed   # creates admin + sample courses + a trainer
npm run dev    # starts on http://localhost:5000
```

The seeder creates:
- **Admin**: `admin@edutrack.com` / `Admin@123`
- **Trainer**: `trainer@edutrack.com` / `trainer@123`
- 4 sample courses (Java, Python, MERN, AWS)

### 2. Frontend

In a separate terminal:

```bash
cd frontend
npm install
npm run dev    # starts on http://localhost:5173
```

Open http://localhost:5173 — the Vite dev server proxies `/api/*` to the backend automatically.

### 3. Razorpay Setup

1. Sign up at https://dashboard.razorpay.com/
2. Go to **Settings → API Keys** → Generate Test Keys
3. Paste them into `backend/.env`:
   ```
   RAZORPAY_KEY_ID=rzp_test_xxxxxxxxxxxxx
   RAZORPAY_KEY_SECRET=your_secret
   ```
4. Restart the backend.
5. Use Razorpay's test cards (e.g. `4111 1111 1111 1111`, any CVV, future expiry) for payments.

## 🎭 User Flow Summary

### As Admin
- Sees full dashboard with charts, all modules.
- Captures enquiries → adds follow-ups → converts to students (auto-creates student login).
- Manages courses, batches (with trainer assignment), trainers.
- Records fee payments (cash/UPI/card/bank) **or** triggers Razorpay for any pending fee.
- Issues certificates with grade — student is auto-marked "Completed".

### As Trainer
- Sees dashboard limited to their batches.
- Manages students and certificates for their cohorts.

### As Student
- Sees their own profile, course, batch, fee status.
- Can pay pending fees online via Razorpay.
- Downloads receipts and completion certificates as PDF.

## 🔑 API Endpoints (Highlights)

All routes require `Authorization: Bearer <token>` except `/auth/login`.

| Method | Endpoint | Roles |
|---|---|---|
| POST | `/api/auth/login` | public |
| GET  | `/api/auth/me` | all |
| GET/POST | `/api/enquiries` | admin |
| POST | `/api/enquiries/:id/convert` | admin |
| GET/POST | `/api/students` | admin (write), trainer (read) |
| GET/POST | `/api/courses` | all read, admin write |
| GET/POST | `/api/batches` | admin (write), trainer (own list) |
| GET/POST | `/api/fees` | admin write; student reads own |
| GET | `/api/fees/:id/receipt` | all (PDF) |
| GET/POST | `/api/certificates` | admin/trainer write; student reads own |
| GET | `/api/certificates/:id/pdf` | all (PDF) |
| POST | `/api/payments/create-order` | all |
| POST | `/api/payments/verify` | all |
| GET | `/api/reports/dashboard` | admin, trainer |

## 🎨 Design

Editorial / academic-journal aesthetic:
- **Background**: cream paper `#f7f3ec` with subtle grain
- **Primary**: deep ink-navy `#1a2238`
- **Accent**: terracotta `#e76f51`
- **Display font**: Fraunces (serif)
- **Body font**: DM Sans
- **Mono**: JetBrains Mono (for codes / labels)

## 📦 For Production / Deployment Later

- Move MongoDB to Atlas, set `MONGO_URI` accordingly.
- Set `NODE_ENV=production`, strong `JWT_SECRET`.
- Build frontend: `cd frontend && npm run build` → serve `dist/` with nginx or as static via Express.
- Use Razorpay **live keys** instead of test keys.
- Add HTTPS + rate limiting (e.g. `express-rate-limit`).
- Set up a webhook endpoint for Razorpay to handle async payment events.

## 🐛 Common Issues

| Problem | Fix |
|---|---|
| `MongoDB connection error` | Ensure MongoDB is running locally: `sudo systemctl start mongod` or via Docker. |
| `Razorpay keys not configured` | Paste real test keys into `backend/.env` and restart the server. |
| CORS errors in production | The dev proxy handles it; for production, configure CORS origins explicitly. |
| Default passwords | Change `Admin@123` / `trainer@123` / `student@123` before deploying. |

---

Built for institutes like **Codexlabz Technologies** to stop juggling spreadsheets.
