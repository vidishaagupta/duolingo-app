# 🦉 Duolingo Clone — Fullstack Language Learning Platform

> A full-stack, gamified language-learning platform inspired by the core learning experience of Duolingo.

Built as a **graded full-stack application**, this project recreates the essential language-learning workflow: structured learning paths, interactive lessons, exercise validation, XP, streaks, hearts, gems, quests, achievements, profiles, and weekly leaderboards.

The application uses a modern **Next.js + React frontend** backed by a **FastAPI + SQLAlchemy REST API** and supports both local SQLite development and PostgreSQL deployments.

---

## ✨ Highlights

* 🗺️ **Interactive learning path** with units, skills, and lessons
* 📚 **Multiple language courses**
* 🎯 **Interactive lesson engine** with multiple exercise types
* ✅ **Real-time answer validation**
* ⭐ **XP and lesson rewards**
* 🔥 **Daily streak system**
* ❤️ **Hearts / lives system**
* 💎 **Gem-based heart refill**
* 🏆 **Weekly leaderboard**
* 🎖️ **Achievements and badges**
* 🎯 **Daily quests**
* 👤 **Learner profile and statistics**
* 🔊 **Text-to-Speech pronunciation**
* 🔄 **Course switching**
* 💾 **Persistent learner progress**
* 📱 **Responsive, gamified UI**
* 📖 **Swagger / OpenAPI API documentation**
* 🗄️ **SQLite for local development**
* 🐘 **PostgreSQL support for deployment**

---

# 🖥️ Application Architecture

The application follows a client → API → database architecture.

```text
┌─────────────────────────────────────────────────────────────┐
│                         Browser                             │
│                                                             │
│        Next.js 16 + React 19 + TypeScript                  │
│        Tailwind CSS 4 + Zustand + Framer Motion            │
└───────────────────────────┬─────────────────────────────────┘
                            │
                            │ HTTP / JSON REST API
                            │
                            ▼
┌─────────────────────────────────────────────────────────────┐
│                     FastAPI Backend                         │
│                                                             │
│  Routes → Business Logic → Learning Engine → SQLAlchemy    │
└───────────────────────────┬─────────────────────────────────┘
                            │
                            ▼
┌─────────────────────────────────────────────────────────────┐
│                        Database                             │
│                                                             │
│              SQLite              PostgreSQL                 │
│          Local Development       Production                 │
└─────────────────────────────────────────────────────────────┘
```

### Frontend

The frontend is built with **Next.js App Router** and uses:

* React 19
* TypeScript
* Tailwind CSS 4
* Zustand
* Framer Motion

The frontend communicates with the backend through REST APIs.

### Backend

The backend is a FastAPI monolith responsible for:

* Course management
* Learning-path generation
* Lesson sessions
* Exercise validation
* XP calculation
* Hearts and gems
* Streak management
* Quests
* Achievements
* Leaderboards
* Learner progress

### Database

The application uses **SQLAlchemy 2 with asynchronous database access**.

SQLite is used by default for local development, while PostgreSQL can be configured through `DATABASE_URL`.

---

# 🚀 Core Features

## 🗺️ Learning Path

Learners progress through a structured hierarchy:

```text
Course
   │
   ├── Unit
   │     ├── Skill
   │     │     ├── Lesson
   │     │     │     ├── Exercise
   │     │     └── Lesson
   │     └── Skill
   │
   └── Unit
```

Skills can have different states:

* 🔒 Locked
* 🔓 Unlocked
* ▶️ Available
* ✅ Completed

The learning path is generated dynamically from course and learner-progress data.

---

# 🎮 Lesson System

Lessons are interactive sessions consisting of multiple exercises.

A typical lesson flow is:

```text
Start Lesson
     │
     ▼
Create Lesson Attempt
     │
     ▼
Load Exercise
     │
     ▼
Submit Answer
     │
     ▼
Validate Answer
     │
     ├───────────────┐
     │               │
   Correct         Incorrect
     │               │
     ▼               ▼
  Earn XP        Lose Heart
     │               │
     └───────┬───────┘
             ▼
       Next Exercise
             │
             ▼
       Complete Lesson
             │
             ▼
     Update Progress
```

---

# 🧩 Interactive Exercises

The lesson engine supports varied exercise experiences.

Exercises can include interactions such as:

* Multiple choice
* Translation
* Word selection
* Sentence construction
* Matching
* Listening-based exercises
* Pronunciation / speaking-oriented exercises
* Text input

Each exercise can contain:

* Prompt
* Correct answer
* Answer options
* Hints
* Audio metadata
* Exercise type
* Ordering information

---

# 🔊 Text-to-Speech

The frontend uses the browser's **Web Speech API** for text-to-speech functionality.

This allows learners to listen to words and sentences directly inside lessons.

Example:

```text
"The cat is eating."
        │
        ▼
   🔊 Speech Synthesis
        │
        ▼
    Spoken Audio
```

This provides pronunciation support without requiring a separate audio-generation service.

---

# ❤️ Gamification System

The application implements several gamification mechanics designed to encourage consistent learning.

### ⭐ XP

Learners earn experience points by completing lessons and activities.

XP contributes to:

* Learner statistics
* Weekly leaderboard rankings
* Progress tracking

### 🔥 Streaks

The streak system tracks consecutive learning activity and rewards consistent usage.

### ❤️ Hearts

Learners have a limited number of hearts.

Incorrect answers can consume hearts, creating a resource-management mechanic.

### 💎 Gems

Gems function as an in-app currency.

They can be used for actions such as:

```text
10 Gems
   ↓
Refill Hearts
```

### 🏆 Leaderboard

Learners can compete in a weekly leaderboard based on XP.

### 🎖️ Achievements

Learners can unlock achievements based on progress and activity.

### 🎯 Daily Quests

Daily quests provide additional goals and progression incentives.

---

# 🌍 Available Courses

The seed system creates complete learning content for:

| Course          | Status         |
| --------------- | -------------- |
| 🇪🇸 Spanish    | ✅ Full Content |
| 🇫🇷 French     | ✅ Full Content |
| 🇩🇪 German     | ✅ Full Content |
| 🇯🇵 Japanese   | ✅ Full Content |
| 🇮🇹 Italian    | ⚠️ Shell       |
| 🇵🇹 Portuguese | ⚠️ Shell       |

The primary seeded courses contain units, skills, lessons, and exercises.

Italian and Portuguese currently exist as course shells without complete lesson content.

---

# 🛠️ Technology Stack

| Layer              | Technology          |
| ------------------ | ------------------- |
| Frontend Framework | Next.js 16          |
| UI Library         | React 19            |
| Language           | TypeScript          |
| Styling            | Tailwind CSS 4      |
| Animation          | Framer Motion       |
| State Management   | Zustand             |
| Backend Framework  | FastAPI             |
| Backend Language   | Python 3.11+        |
| ORM                | SQLAlchemy 2        |
| Validation         | Pydantic v2         |
| Migrations         | Alembic             |
| Database           | SQLite / PostgreSQL |
| API Style          | REST / JSON         |
| Testing            | pytest              |
| API Documentation  | Swagger / OpenAPI   |
| Version Control    | Git / GitHub        |

---

# 📁 Project Structure

```text
duolingo-clone/
│
├── frontend/
│   │
│   ├── src/
│   │   ├── app/
│   │   │   ├── page.tsx
│   │   │   ├── lesson/
│   │   │   │   └── [id]/
│   │   │   ├── profile/
│   │   │   ├── leaderboard/
│   │   │   └── ...
│   │   │
│   │   ├── components/
│   │   │   ├── exercises/
│   │   │   ├── modals/
│   │   │   └── ...
│   │   │
│   │   ├── lib/
│   │   │   ├── api.ts
│   │   │   ├── lessonEngine/
│   │   │   └── audio/
│   │   │
│   │   └── store/
│   │       └── ...
│   │
│   ├── package.json
│   └── ...
│
├── backend/
│   │
│   ├── main.py
│   ├── routes.py
│   ├── logic.py
│   ├── models.py
│   ├── path_builder.py
│   ├── seed.py
│   ├── reset_learner.py
│   ├── requirements.txt
│   │
│   ├── learning_engine/
│   │   ├── ...
│   │
│   └── test_logic.py
│
├── README.md
└── ...
```

---

# 🗄️ Database Architecture

The database is divided into two major areas.

### Content Hierarchy

```text
Course
  ↓
Unit
  ↓
Skill
  ↓
Lesson
  ↓
Exercise
  ↓
ExerciseOption
```

### Learner State

```text
User
 ├── UserStats
 ├── UserCourses
 ├── UserSkillProgress
 ├── UserLessonAttempts
 ├── UserQuestProgress
 └── UserAchievements

LeaderboardEntry
Quest
Achievement
```

---

# 📊 Database Tables

| Table                  | Purpose                                 |
| ---------------------- | --------------------------------------- |
| `users`                | Learner profile                         |
| `user_stats`           | XP, streak, hearts, gems and daily goal |
| `courses`              | Available language courses              |
| `units`                | Course units                            |
| `skills`               | Individual learning skills              |
| `lessons`              | Lessons belonging to skills             |
| `exercises`            | Lesson exercises                        |
| `exercise_options`     | Options for interactive exercises       |
| `user_courses`         | Course enrollment and course state      |
| `user_skill_progress`  | Skill lock, unlock and completion state |
| `user_lesson_attempts` | Lesson session records                  |
| `leaderboard_entries`  | Weekly XP rankings                      |
| `quests`               | Daily quest definitions                 |
| `user_quest_progress`  | Learner quest progress                  |
| `achievements`         | Achievement definitions                 |
| `user_achievements`    | Learner achievement progress            |

---

# 🔌 REST API

Base API URL:

```text
http://localhost:8000/api/v1
```

## Health

| Method | Endpoint  | Description          |
| ------ | --------- | -------------------- |
| `GET`  | `/health` | Check backend health |

## Courses & Learning Path

| Method | Endpoint             | Description                        |
| ------ | -------------------- | ---------------------------------- |
| `GET`  | `/courses`           | List available courses             |
| `GET`  | `/courses/{id}/path` | Get learning path and skill states |

## Lessons

| Method | Endpoint                                 | Description               |
| ------ | ---------------------------------------- | ------------------------- |
| `POST` | `/courses/{id}/lessons/{lessonId}/start` | Start a lesson            |
| `POST` | `/lessons/attempts/{id}/answer`          | Submit an exercise answer |
| `POST` | `/lessons/attempts/{id}/complete`        | Complete a lesson         |

## Learner

| Method | Endpoint                  | Description                     |
| ------ | ------------------------- | ------------------------------- |
| `GET`  | `/users/me/stats`         | Get XP, streak, hearts and gems |
| `GET`  | `/users/me/profile`       | Get profile and achievements    |
| `GET`  | `/users/me/quests`        | Get daily quest progress        |
| `POST` | `/users/me/hearts/refill` | Refill hearts using gems        |
| `POST` | `/users/me/switch-course` | Change active course            |

## Leaderboard

| Method | Endpoint       | Description            |
| ------ | -------------- | ---------------------- |
| `GET`  | `/leaderboard` | Get weekly leaderboard |

---

# 📖 API Documentation

When the backend is running, interactive Swagger documentation is available at:

```text
http://localhost:8000/docs
```

FastAPI also provides the OpenAPI specification at:

```text
http://localhost:8000/openapi.json
```

---

# ⚙️ Local Development Setup

## Prerequisites

Make sure you have:

* Node.js 20+
* npm
* Python 3.11+
* Git

Check versions:

```bash
node --version
npm --version
python --version
```

---

# 🐍 Backend Setup

Navigate to the backend:

```bash
cd backend
```

Create a virtual environment:

```bash
python -m venv .venv
```

### Windows

```powershell
.\.venv\Scripts\activate
```

### macOS / Linux

```bash
source .venv/bin/activate
```

Install dependencies:

```bash
pip install -r requirements.txt
```

Create environment configuration if required.

### Windows

```powershell
copy .env.example .env
```

### macOS / Linux

```bash
cp .env.example .env
```

SQLite is used by default if `DATABASE_URL` is not configured.

---

# 🌱 Seed the Database

Run:

```bash
python seed.py
```

The seed process creates:

* 4 fully populated language courses
* Units
* Skills
* Lessons
* Exercises
* Default learner
* Initial learner statistics
* 500 gems
* 5 hearts
* Course enrollments
* Leaderboard entries
* Daily quests
* Achievements

---

# ▶️ Start the Backend

```bash
python -m uvicorn main:app --reload --port 8000
```

Backend:

```text
http://localhost:8000
```

Swagger:

```text
http://localhost:8000/docs
```

---

# ⚛️ Frontend Setup

Open another terminal:

```bash
cd frontend
```

Install dependencies:

```bash
npm install
```

Create the local environment file.

### Windows

```powershell
copy .env.local.example .env.local
```

### macOS / Linux

```bash
cp .env.local.example .env.local
```

Configure:

```env
NEXT_PUBLIC_API_URL=http://localhost:8000/api/v1
```

Start the development server:

```bash
npm run dev
```

Open:

```text
http://localhost:3000
```

---

# 🔄 Complete Development Flow

### Terminal 1 — Backend

```bash
cd backend
```

```powershell
.\.venv\Scripts\activate
```

```bash
python seed.py
```

```bash
python -m uvicorn main:app --reload --port 8000
```

### Terminal 2 — Frontend

```bash
cd frontend
npm install
npm run dev
```

Application URLs:

```text
Frontend → http://localhost:3000
Backend  → http://localhost:8000
Swagger  → http://localhost:8000/docs
```

---

# 🧪 Testing & Validation

## Frontend Build

```bash
cd frontend
npm run build
```

## Lint

```bash
npm run lint
```

## Type Checking

```bash
npm run type-check
```

## Backend Tests

```bash
cd backend
pytest test_logic.py -q
```

---

# 🔄 Reset Learner Progress

To reset the default learner's progress:

```bash
cd backend
python reset_learner.py
```

This is useful when repeatedly testing:

* Lesson completion
* XP
* Hearts
* Streaks
* Quests
* Achievements
* Course progress

---

# 🌐 Deployment

## Frontend — Vercel

The Next.js frontend can be deployed to Vercel.

Recommended configuration:

```text
Root Directory:
frontend
```

Environment variable:

```env
NEXT_PUBLIC_API_URL=https://your-api.example.com/api/v1
```

The frontend can then communicate with the deployed FastAPI backend.

---

## Backend

The FastAPI backend can be deployed using platforms such as:

* Railway
* Render
* Fly.io
* Any Python-compatible hosting provider

Configure:

```env
DATABASE_URL=postgresql+asyncpg://...
```

For production deployments, PostgreSQL is recommended over SQLite.

Run the seed script once against the target database:

```bash
python seed.py
```

---

# 🔐 Authentication Model

This project intentionally uses a simplified authentication model to match the assignment specification.

There is one default learner:

```text
default_learner
```

The API exposes the learner through:

```text
/me
```

There is currently:

* No registration
* No login screen
* No password authentication
* No JWT authentication
* No multi-user authentication flow

This keeps the focus on the learning and gamification workflows required by the assignment.

---

# 🎨 UI & UX

The interface is inspired by the gamified learning experience of language-learning platforms while implementing an independent application architecture.

The UI focuses on:

* Clear learning progression
* Large interactive controls
* Immediate feedback
* Animated transitions
* Progress indicators
* Gamification elements
* Responsive layouts
* Consistent visual hierarchy

Animations are implemented using **Framer Motion**, while styling is handled through **Tailwind CSS**.

---

# 🧠 Engineering Decisions

## Why Next.js?

Next.js provides:

* Modern React architecture
* App Router
* File-based routing
* Production-ready build tooling
* Strong TypeScript support

## Why FastAPI?

FastAPI provides:

* High-performance API development
* Automatic OpenAPI documentation
* Pydantic validation
* Clean route definitions
* Native async support

## Why SQLAlchemy?

SQLAlchemy provides:

* Structured ORM models
* Database abstraction
* Async database support
* PostgreSQL compatibility
* Maintainable data-access patterns

## Why Zustand?

Zustand is used for short-lived client-side lesson state while durable learner progress is persisted through backend APIs.

This keeps the frontend state lightweight without making the client the source of truth for learner progression.

---

# ⚠️ Known Limitations

The current implementation has a few intentional limitations:

1. **Single learner**

   * No authentication or multi-user system.

2. **Italian and Portuguese**

   * These courses currently exist as shells without complete lesson content.

3. **Hearts**

   * Heart state is currently stored globally in `user_stats` rather than being completely course-specific.

4. **Leaderboard**

   * Leaderboard data is global rather than course-specific.

5. **Quests**

   * Daily quests are currently global rather than course-specific.

6. **Audio**

   * Text-to-Speech uses the browser Web Speech API.
   * `prompt_audio_url` metadata exists, but external file playback is not currently wired.

7. **Shop / Super**

   * These areas are represented as static UI mocks rather than full payment or subscription systems.

8. **Authentication**

   * No real authentication flow is implemented.

9. **Testing**

   * Backend unit tests are included, but there is currently no complete end-to-end test suite.

10. **Production hardening**

* The application is primarily designed as an educational/full-stack assignment and would require additional security, monitoring, authentication, and infrastructure work for production-scale deployment.

---

# 🚧 Future Improvements

Potential future enhancements include:

* 🔐 JWT authentication
* 👥 Multi-user support
* 📧 Email-based authentication
* 🏆 Course-specific leaderboards
* 🎯 Course-specific quests
* 🔊 Dedicated audio files and pronunciation services
* 🎙️ Speech recognition
* 🧠 Adaptive difficulty
* 📈 Advanced learning analytics
* 🔔 Notifications and reminders
* 🛒 Fully functional shop
* ⭐ Subscription / Super features
* 🧪 End-to-end testing with Playwright
* 📊 Admin dashboard
* 🌍 Complete Italian and Portuguese courses
* ☁️ Production PostgreSQL deployment
* 🚀 CI/CD pipeline
* 📦 Dockerized deployment

---

# 🛡️ Project Scope

This project is an **educational implementation inspired by the general concepts of a gamified language-learning application**.

It is not affiliated with or endorsed by Duolingo.

The goal is to demonstrate:

* Full-stack application architecture
* REST API design
* Database modeling
* State management
* Interactive UI development
* Gamification logic
* Asynchronous backend development
* Frontend/backend integration
* Testing and deployment workflows

---

# 📚 Learning Outcomes

This project demonstrates practical experience with:

### Frontend Engineering

* Next.js
* React
* TypeScript
* Zustand
* Tailwind CSS
* Framer Motion
* REST API integration
* Client-side state management

### Backend Engineering

* FastAPI
* Python
* SQLAlchemy
* Pydantic
* Async programming
* REST API design
* Business logic separation

### Database Engineering

* Relational data modeling
* ORM relationships
* SQLite
* PostgreSQL compatibility
* Database migrations with Alembic

### Software Engineering

* Modular project structure
* API contracts
* Environment configuration
* Testing
* Git/GitHub workflow
* Deployment architecture

---

# 👩‍💻 Author

**Vidisha Gupta**

B.Tech Computer Science Engineering — Data Science

GitHub:
https://github.com/vidishaagupta

---

# 📄 License

Educational assignment project.

The application is intended for educational and demonstration purposes.

