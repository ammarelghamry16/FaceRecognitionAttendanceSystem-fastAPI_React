# Face Recognition Attendance System

A full-stack system that takes class attendance automatically. A camera in the classroom recognizes students as they walk in and marks them present, with no roll call and no ID cards.

**[Live demo](https://face-detection-attendance-gilt.vercel.app)** · **[API docs (Swagger)](https://legendpanda-face-detection-attendance-system.hf.space/docs)**

> The API runs on a free Hugging Face Space, so the first request after a quiet period can take a few seconds while it wakes up.

---

## What it does

| For | Features |
|---|---|
| **Students** | Register their face once, log in with their face, see their schedule and attendance history |
| **Mentors** | Start an attendance session for a class, watch students get checked in live, review who was present or late |
| **Admins** | Manage users, courses, classes, enrollments and mentors, with conflict checks when scheduling |

## Screenshots

Screens from the React frontend, shown with sample data.

**Live attendance session.** Students are checked in automatically by face recognition, with the match confidence for each one.

![Live attendance session](docs/screenshots/attendance-live-session.jpg)

**Mentor dashboard.** Today's classes and quick actions.

![Mentor dashboard](docs/screenshots/mentor-dashboard.jpg)

**Course management (admin).** Courses with their assigned mentors.

![Admin course management](docs/screenshots/admin-courses.jpg)

## How it works

```
 Classroom camera
       │  frames (2 per second)
       ▼
 ┌─────────────┐   HTTP + API key   ┌──────────────────────────────┐
 │ Edge agent  │ ─────────────────► │ FastAPI backend              │
 │ (Python +   │                    │  • AI service: detect face → │
 │  OpenCV)    │                    │    embedding → match student │
 └─────────────┘                    │  • Attendance service: marks │
                                    │    student present / late    │
 ┌─────────────┐   REST + WebSocket │  • Notifications (WebSocket) │
 │ React app   │ ◄────────────────► │  • Auth, schedule, stats     │
 │ (dashboard) │                    └──────────────┬───────────────┘
 └─────────────┘                                   │
                                         PostgreSQL · Redis
```

1. **Enrollment:** a student uploads a few photos of their face from different angles. The AI service checks each photo's quality, turns each face into an **embedding** (a list of numbers that describes the face), and stores it.
2. **Recognition:** during a class, the edge agent sends camera frames to the API. Each detected face is converted to an embedding and compared with the enrolled students in that class.
3. **Attendance:** when a match is confident enough, the attendance service records the student as present (or late), and the mentor's dashboard updates in real time over WebSocket.

## Technical highlights

- **Face recognition** with InsightFace (ONNX Runtime), behind an adapter interface so the model can be swapped (a `face_recognition`/dlib adapter is also included)
- **Quality and safety checks:** image-quality analysis, head-pose classification, duplicate-face detection and optional liveness (anti-spoofing) detection
- **Adaptive learning (optional):** high-confidence matches can update a student's stored face profile over time
- **Service-based backend:** separate auth, schedule, attendance, AI, notification and stats services inside one FastAPI app
- **Design patterns:** Repository, Strategy (JWT / API-key auth), State (attendance session lifecycle), Factory, Observer (notifications), Adapter (AI models), Singleton
- **Security:** JWT access + refresh tokens, API keys for edge devices, role-based access (student / mentor / admin), Redis-backed rate limiting (token bucket) and caching
- **Testing:** 230+ pytest tests across services, the edge agent and end-to-end flows

## Tech stack

| Layer | Technologies |
|---|---|
| Frontend | React 19, TypeScript, Vite, Tailwind CSS, Radix UI |
| Backend | Python, FastAPI, SQLAlchemy / SQLModel, Pydantic |
| AI / Vision | InsightFace, ONNX Runtime, OpenCV, NumPy |
| Data | PostgreSQL (Supabase), Redis |
| Deployment | Vercel (frontend), Hugging Face Spaces with Docker (API) |

## Project structure

```
FastAPI/
  main.py               # app entry point, registers all routers
  services/
    auth_service/       # login, face login, JWT, API keys, users
    schedule_service/   # courses, classes, enrollments, mentors
    attendance_service/ # sessions (state machine), attendance records
    ai_service/         # adapters, recognition, quality/liveness checks
    notification_service/ # observers, WebSocket notifications
    stats_service/      # dashboard statistics
  edge_agent/           # camera client that runs in the classroom
frontend/my-app/        # React dashboard
Documentation/          # SRS and SDD (requirements, architecture, data design)
Others/tests/           # pytest suites
```

## Running it locally

**Requirements:** Python 3.10+, Node.js 18+, PostgreSQL, Redis

```bash
# 1. Backend
cd FastAPI
python -m venv venv
venv\Scripts\activate            # Windows  (macOS/Linux: source venv/bin/activate)
pip install -r requirements.txt
# create FastAPI/.env with DATABASE_URL, JWT_SECRET_KEY, REDIS_HOST, ...
uvicorn main:app --reload        # API on http://localhost:8000, docs at /docs

# 2. Frontend (new terminal)
cd frontend/my-app
npm install
echo VITE_API_URL=http://localhost:8000 > .env
npm run dev                      # app on http://localhost:5173

# 3. Edge agent (optional, needs a camera)
cd FastAPI
python -m edge_agent.main        # set API_BASE_URL and EDGE_AGENT_API_KEY first
```

## Documentation

Full requirements and design documents are in [`Documentation/`](Documentation/):
[SRS](Documentation/SRS) (requirements, use cases, scenarios) and [SDD](Documentation/SDD) (architecture diagrams, design patterns, data design, testing).

## Team

Built as a university software-engineering project by a team of five.
**Ammar Elghamry** designed the backend architecture: the FastAPI services, authentication (including face login), and the integration between the recognition models and the database.
