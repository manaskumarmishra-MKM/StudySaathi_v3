# StudySaathi v3 — Your Personalized Learning Companion
> © Manas Kumar Mishra. All rights reserved.

AI-powered EdTech platform for GATE, JEE, NEET, UPSC, CAT, and B.Tech students.

---

## 📁 Project Structure

```
StudySaathi_v3/
│
├── frontend/
│   ├── index.html          ← Landing page + Login/Signup + Onboarding
│   ├── dashboard.html      ← Smart dynamic dashboard
│   ├── subjects.html       ← Subject + topic manager with priority engine
│   ├── syllabus.html       ← Syllabus importer (preloaded / PDF / manual)
│   ├── planner.html        ← 5-mode study planner + tasks + exam dates
│   ├── pyq.html            ← PYQ bank with frequency + importance scoring
│   ├── mocktest.html       ← Full MCQ test platform
│   ├── analytics.html      ← Study analytics + charts + achievements
│   ├── resources.html      ← Resource hub (notes, videos, books, formulas)
│   ├── chatbot.html        ← AI study assistant full page
│   ├── profile.html        ← Profile, course settings, achievements
│   │
│   └── assets/
│       ├── css/
│       │   ├── main.css        ← Complete design system (dark/light mode)
│       │   └── features.css    ← Page-specific component styles
│       └── js/
│           ├── core.js         ← Auth, Mock API, chatbot, achievements, helpers
│           └── sidebar.js      ← Shared sidebar/topbar injection
│
├── backend/
│   ├── app.py              ← Flask backend (all routes in one file)
│   ├── database.py         ← SQLite schema + init
│   └── models.py           ← Password hashing + JWT auth
│
├── database/
│   └── studysaathi.db      ← Auto-created on first run
│
└── README.md
```

---

## 🚀 Quick Start — Frontend Only (No Backend Required)

The entire platform works **offline** using a localStorage Mock API.

```
1. Open frontend/index.html in any modern browser
2. Click "Get Started Free" → Sign up
3. Complete the 3-step onboarding (course, semester, exam target)
4. All data is stored in browser localStorage
```

No server, no dependencies, no installation.

---

## ⚙️ Full Stack Setup (Flask Backend)

### 1. Install Python dependencies
```bash
pip install flask flask-cors
```

### 2. Run the backend
```bash
cd backend
python app.py
```
Backend runs at `http://localhost:5000`

### 3. Switch frontend to real backend
In `frontend/assets/js/core.js`, change line 8:
```js
const USE_MOCK = false;   // ← was true
```

### 4. Open frontend
Open `frontend/index.html` in your browser (or use Live Server).

---

## ✨ Features

| Feature | Description |
|---|---|
| 🎓 Onboarding | 3-step course/semester/exam setup with auto subject seeding |
| 📊 Smart Dashboard | Dynamic stats, tasks, exams, chart, streak, AI recommendations |
| 📚 Subject Manager | Topics with High/Medium/Low AI priority tagging |
| 📋 Syllabus Importer | 3 methods: preloaded templates / PDF upload / manual entry |
| 📅 5-Mode Planner | Balanced, Topper, Crash, Weekend, Working Student plans |
| 📝 PYQ Bank | Frequency + importance scoring, filter by exam/subject/year/unit |
| 🧪 Mock Test Platform | Timer, navigator, score ring, grade, weak topic analysis |
| 🤖 AI Chatbot | GATE/JEE/NEET/UPSC strategies + quick-action chips |
| 📈 Analytics | 30-day calendar, weekly chart, topic completion, achievements |
| 📦 Resource Hub | Notes, formula sheets, videos, books, practice sets |
| 🏆 Achievements | 8 unlockable badges (streak, mastery, tests, consistency) |
| 🔔 Notifications | Exam alerts, study reminders, incomplete task nudges |
| 🔍 Global Search | Search subjects, topics, PYQs, tests from topbar |
| 🌙 Dark / Light Mode | Toggleable, persisted across sessions |

---

## 🎯 Supported Exams

- **GATE CS** — Full syllabus with PYQ bank
- **JEE Advanced** — Physics, Chemistry, Mathematics
- **NEET** — Biology, Chemistry, Physics
- **UPSC CSE** — GS1/2/3/4 + Optional
- **CAT** — QA, VARC, LRDI
- **B.Tech** — CSE/ECE Sem 1–8

---

## 🔌 API Reference

| Method | Endpoint | Description |
|---|---|---|
| POST | `/api/auth/register` | Create account |
| POST | `/api/auth/login` | Login |
| GET | `/api/dashboard` | Dashboard stats + recommendations |
| GET/POST | `/api/subjects` | List / add subjects |
| POST | `/api/subjects/:id/topics` | Add topic with priority |
| PATCH | `/api/subjects/topics/:id` | Update topic status |
| GET/POST | `/api/pyqs` | PYQ bank with filters |
| GET | `/api/mocktests` | List mock tests |
| POST | `/api/mocktests/submit` | Submit test + get analysis |
| POST | `/api/chat` | AI chatbot |
| GET/POST | `/api/progress` | Log + get study hours |
| GET | `/api/analytics` | Full analytics data |
| POST | `/api/planner/generate` | Generate 5-mode study plan |
| GET | `/api/achievements` | Unlock status for all badges |
| GET | `/api/search` | Global search |
| GET | `/api/notifications` | Smart notifications |

---

## 🗄️ Database Tables

`users` · `subjects` · `topics` · `tasks` · `exams` · `progress` · `pyqs` · `scores` · `study_plans` · `resources` · `notifications`

---

## 🎨 Tech Stack

| Layer | Tech |
|---|---|
| Frontend | HTML5 · CSS3 (dark/light system) · Vanilla JS (no frameworks) |
| Backend | Python 3.10+ · Flask · Flask-CORS · SQLite |
| Auth | PBKDF2-SHA256 (310,000 iterations) · HMAC-SHA256 JWT (14-day) |
| Offline | Complete localStorage Mock API |

---

Copyright © Manas Kumar Mishra. All rights reserved.
