# CAD Detection Server — Backend API

> Node.js + TypeScript REST API for AI-powered Coronary Artery Disease (CAD) detection using ECG waveform analysis.

![Node.js](https://img.shields.io/badge/Node.js-22-green?logo=node.js)
![TypeScript](https://img.shields.io/badge/TypeScript-5-blue?logo=typescript)
![Express](https://img.shields.io/badge/Express-4-black?logo=express)
![Prisma](https://img.shields.io/badge/Prisma-5-purple?logo=prisma)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-17-blue?logo=postgresql)
![Python](https://img.shields.io/badge/Python-3.13-yellow?logo=python)
![TensorFlow](https://img.shields.io/badge/TensorFlow-2.20-orange?logo=tensorflow)

---

## 📋 Table of Contents

- [Overview](#overview)
- [Features](#features)
- [Tech Stack](#tech-stack)
- [Getting Started](#getting-started)
- [Environment Variables](#environment-variables)
- [API Endpoints](#api-endpoints)
- [Project Structure](#project-structure)
- [ML Model](#ml-model)
- [Database Schema](#database-schema)

---

## 🫀 Overview

CAD Detection Server is the backend API for the CAD.AI platform. It handles user authentication, ECG file uploads, AI-powered cardiac analysis using a trained PTB-XL neural network model, and medical report generation. The ML inference is performed via a Python script that runs the TensorFlow/Keras model.

---

## ✨ Features

- 🔐 JWT-based authentication (Patient & Doctor roles)
- 📁 ECG file upload (`.hea` + `.dat` WFDB format)
- 🧠 AI analysis via Python/TensorFlow ML model
- 📊 12-lead ECG signal processing
- 📄 Medical report generation
- 📧 Forgot/Reset password via Gmail (Nodemailer)
- 🕐 Diagnostic history with filters
- 👥 Doctor-Patient management
- 🗄️ PostgreSQL database with Prisma ORM

---

## 🛠️ Tech Stack

| Technology | Purpose |
|-----------|---------|
| Node.js 22 | Runtime |
| TypeScript | Type Safety |
| Express.js | Web Framework |
| Prisma ORM | Database ORM |
| PostgreSQL 17 | Database |
| JWT | Authentication |
| Multer | File Upload |
| Nodemailer | Email Service |
| Python 3.13 | ML Inference |
| TensorFlow 2.20 | Neural Network |
| WFDB | ECG Signal Processing |
| Nodemon + TSX | Development |

---

## 🚀 Getting Started

### Prerequisites

- Node.js v18 or higher
- PostgreSQL 17 installed and running
- Python 3.13 with packages: `tensorflow`, `numpy`, `wfdb`
- npm or yarn

### Installation

```bash
# 1. Clone the repository
git clone https://github.com/Narina-Yousuf/CAD_Backend.git
cd cad_detection_server

# 2. Install Node.js dependencies
npm install

# 3. Install Python packages
pip install tensorflow numpy wfdb

# 4. Setup environment variables
cp .env.example .env
# Edit .env with your values

# 5. Setup database
npx prisma db push

# 6. Start development server
npm run dev
```

Server runs on: `http://localhost:5000`

---

## ⚙️ Environment Variables

Create a `.env` file in the root directory:

```env
# Server
PORT=5000
NODE_ENV=development

# Database
DATABASE_URL="postgresql://postgres:YOUR_PASSWORD@localhost:5432/cad_detection?schema=public"

# JWT
JWT_SECRET=your_jwt_secret_key_here
JWT_EXPIRES_IN=7d

# Email (Gmail)
EMAIL_USER=your.email@gmail.com
EMAIL_PASS=your_app_password_here
FRONTEND_URL=http://localhost:5173
```

### Gmail App Password Setup
1. Enable 2-Step Verification on Google Account
2. Go to `myaccount.google.com/apppasswords`
3. Create app password for "CAD AI"
4. Use the 16-character password in `EMAIL_PASS` (no spaces)

---

## 📡 API Endpoints

### Authentication
| Method | Endpoint | Description | Auth |
|--------|----------|-------------|------|
| POST | `/api/auth/signup` | Register new user | ❌ |
| POST | `/api/auth/login` | Login | ❌ |
| GET | `/api/auth/me` | Get current user | ✅ |
| POST | `/api/auth/forgot-password` | Send reset email | ❌ |
| POST | `/api/auth/reset-password` | Reset password | ❌ |

### ECG
| Method | Endpoint | Description | Auth |
|--------|----------|-------------|------|
| POST | `/api/ecg/upload` | Upload .hea + .dat files | ✅ |
| POST | `/api/ecg/:id/analyze` | Run AI analysis | ✅ |
| GET | `/api/ecg/:id/result` | Get analysis result | ✅ |
| GET | `/api/ecg/:id/signal` | Get ECG metadata | ✅ |
| DELETE | `/api/ecg/:id` | Delete ECG upload | ✅ |

### Dashboard
| Method | Endpoint | Description | Auth |
|--------|----------|-------------|------|
| GET | `/api/dashboard/patient` | Patient dashboard data | ✅ |
| GET | `/api/dashboard/doctor` | Doctor dashboard data | ✅ |
| GET | `/api/dashboard/doctor/patients` | Get all patients | ✅ |

### Reports
| Method | Endpoint | Description | Auth |
|--------|----------|-------------|------|
| POST | `/api/reports/generate/:analysisId` | Generate report | ✅ |
| GET | `/api/reports/:id` | Get report by ID | ✅ |
| GET | `/api/reports/analysis/:analysisId` | Get report by analysis | ✅ |

### History
| Method | Endpoint | Description | Auth |
|--------|----------|-------------|------|
| GET | `/api/history` | Get history with filters | ✅ |
| GET | `/api/history/patient/:patientId` | Get patient history | ✅ |

### Patient
| Method | Endpoint | Description | Auth |
|--------|----------|-------------|------|
| PUT | `/api/patient/profile` | Update patient profile | ✅ |

---

## 📁 Project Structure

```
cad_detection_server/
├── prisma/
│   └── schema.prisma         # Database schema
├── src/
│   ├── config/
│   │   ├── database.ts       # Prisma client
│   │   └── multer.ts         # File upload config
│   ├── controllers/
│   │   ├── auth.controller.ts
│   │   ├── ecg.controller.ts
│   │   ├── dashboard.controller.ts
│   │   ├── history.controller.ts
│   │   ├── patient.controller.ts
│   │   └── report.controller.ts
│   ├── middleware/
│   │   └── auth.ts           # JWT middleware
│   ├── routes/
│   │   ├── auth.routes.ts
│   │   ├── ecg.routes.ts
│   │   ├── dashboard.routes.ts
│   │   ├── history.routes.ts
│   │   ├── patient.routes.ts
│   │   └── report.routes.ts
│   ├── utils/
│   │   └── helpers.ts        # sendSuccess, sendError
│   └── app.ts                # Express app
├── ml_engine/
│   ├── models/
│   │   ├── ptbxl_model_v2.h5 # Trained Keras model
│   │   ├── X_mean.npy        # Normalization mean
│   │   ├── X_std.npy         # Normalization std
│   │   └── le_classes.npy    # Label encoder
│   └── predict.py            # ML inference script
├── uploads/                  # Uploaded ECG files
├── server.ts                 # Entry point
├── nodemon.json
├── package.json
├── tsconfig.json
└── .env
```

---

## 🧠 ML Model

### Model Details
- **Dataset**: PTB-XL (Large publicly available ECG dataset)
- **Model**: Deep Neural Network (Keras/TensorFlow)
- **Input**: 12-lead ECG signal (1000 samples × 12 leads)
- **Output**: Multi-class classification

### Supported Classes
- `NORM` — Normal ECG
- `MI` — Myocardial Infarction
- `STTC` — ST/T Change
- `CD` — Conduction Disturbance
- `HYP` — Hypertrophy

### ECG File Format
- **Format**: WFDB (`.hea` + `.dat`)
- **Sampling Rate**: 500 Hz (high resolution)
- **Duration**: 10 seconds
- **Leads**: 12 standard leads

### Python Dependencies
```bash
pip install tensorflow>=2.20.0
pip install numpy>=2.2.0
pip install wfdb>=4.3.0
```

---

## 🗄️ Database Schema

### Models
- **User** — Authentication (Patient/Doctor roles)
- **Patient** — Patient profile (DOB, gender, blood group)
- **Doctor** — Doctor profile (license, specialization, hospital)
- **ECGUpload** — Uploaded ECG files
- **AnalysisResult** — ML model predictions
- **Report** — Generated medical reports
- **PasswordResetToken** — Password reset tokens

---

## 🔧 Available Scripts

```bash
npm run dev      # Start development server (nodemon + tsx)
npm run build    # Compile TypeScript
npm start        # Start production server
```

---

## 🏥 Health Check

```
GET http://localhost:5000/health
```

Response:
```json
{
  "status": "OK",
  "message": "CAD Detection API is running",
  "time": "2026-05-01T..."
}
```

---

## 🔗 Frontend Repository

This backend works with the **CAD.AI Frontend**:

```bash
git clone https://github.com/Narina-Yousuf/Cad_Frontend.git
cd cad-frontend
npm install
npm run dev
```

Frontend runs on: `http://localhost:5173`

---

## 📄 License

This project is developed for academic/research purposes.

---

> Built with ❤️ using Node.js + TypeScript + TensorFlow