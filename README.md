# 🔒 AI-Driven Real-Time Phishing Detection & Zero Trust Security Platform

## 🚀 Quick Start (2 Commands)

### Step 1: Start Backend
```bash
cd backend-fastapi
python -m uvicorn main:app --reload
```
✅ Backend runs on: **http://localhost:8000**

### Step 2: Start Frontend
```bash
cd frontend
npm run dev
```
✅ Frontend runs on: **http://localhost:5173**

### Step 3: Open Browser
Navigate to: **http://localhost:5173/login**

---

## 📋 Prerequisites

- **Node.js** 24.12+ (for frontend)
- **Python** 3.13+ (for backend)
- **MongoDB** running on localhost:27017

---

## 🎯 System Features

### ✅ Authentication System
- User registration
- JWT-based login/logout
- Password reset flow
- Role-based access (USER/ADMIN)

### ✅ Phishing Detection Engine
- Text analysis (scam keywords, urgency detection)
- URL analysis (HTTPS check, domain validation)
- Risk scoring (0-100 scale)
- 4 risk levels: SAFE, MEDIUM, HIGH, CRITICAL

### ✅ Alert Management
- Store detections in MongoDB
- View alerts in dashboard
- Acknowledge/delete alerts
- Real-time notifications

### ✅ Admin Panel
- View all users
- System statistics
- Monitor all alerts

### ✅ Cybersecurity UI
- Dark theme with neon effects
- Glass morphism cards
- Smooth animations
- Responsive design

---

## 🏗️ Architecture

```
Frontend (React + TypeScript + Vite)
    ↓ REST API
Backend (Python FastAPI)
    ↓ Database
MongoDB
```

---

## 📁 Project Structure

```
phishing-detection-system/
├── frontend/              # React + TypeScript + Vite
│   ├── src/
│   │   ├── components/   # UI components
│   │   ├── context/      # Auth, Notification
│   │   ├── services/     # API client
│   │   └── index.css     # Cybersecurity dark theme
│   └── package.json
│
├── backend-fastapi/       # Python FastAPI
│   ├── routes/           # API endpoints
│   ├── services/         # Business logic
│   ├── models/           # Data models
│   ├── db/               # MongoDB connection
│   └── main.py           # FastAPI app
│
└── README.md             # This file
```

---

## 🔌 API Endpoints

### Authentication
- `POST /api/auth/register` - Register user
- `POST /api/auth/login` - Login (returns JWT)
- `GET /api/auth/me` - Get current user

### Detection
- `POST /api/detect/text` - Analyze text
- `POST /api/detect/url` - Analyze URL

### Alerts
- `GET /api/alerts` - Get user alerts
- `POST /api/alerts/acknowledge` - Mark as read

### Admin
- `GET /api/admin/users` - Get all users
- `GET /api/admin/stats` - System statistics

---

## 🔧 Tech Stack

**Frontend**: React 18, TypeScript, Vite, Tailwind CSS, React Router, Axios
**Backend**: Python FastAPI, JWT, bcrypt, Motor (async MongoDB)
**Database**: MongoDB

---

## 🎨 UI Theme

- Dark cybersecurity theme
- Neon cyan/blue accents
- Glass morphism effects
- Animated backgrounds
- SOC-style dashboard

---

## 🔒 Security Features

- JWT authentication
- bcrypt password hashing
- Role-based access control
- Input validation
- CORS protection
- Zero Trust architecture

---

## 📝 Default Test User

After starting the system, you can create a user via registration or use the backend to create one manually.

---

## 🎉 You're Ready!

Your phishing detection system is now running. Open **http://localhost:5173/login** and start protecting against phishing attacks!
