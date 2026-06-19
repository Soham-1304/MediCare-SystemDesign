# 🏥 MediCare Connect — Healthcare Appointment System

### System Design Final Examination — Submission

A complete system design for a scalable, secure healthcare appointment platform (in the spirit of Practo / Zocdoc / Apollo 24|7), covering requirements analysis, architecture, database design, scheduling logic, scalability, and fault tolerance — backed by a fully working Python simulation.

> 🔗 **GitHub Repository:** [PASTE YOUR GITHUB REPO LINK HERE]

---

## 📌 Project Overview

**MediCare Connect** connects patients with doctors, hospitals, and clinics across multiple cities for appointment booking, prescription management, and telemedicine — at a scale of millions of users and hundreds of thousands of daily appointments.

This submission solves the six core problems stated in the case study:

| Problem | Solution Implemented |
|---|---|
| Double booking of doctor slots | Distributed locking (Redis SETNX pattern, simulated with `threading.Lock`) |
| Delayed notifications | Event-driven notification service (Kafka pattern simulation) |
| Sync issues between hospitals/clinics | Centralized slot generation + cache invalidation strategy |
| Insecure patient data | Multi-layer security architecture (JWT, RBAC, encryption at rest) |
| Scalability for millions of users | Microservices architecture + horizontal scaling design |
| Single points of failure | Circuit breaker pattern + saga compensation transactions |

### What's in this repository

| File | Description |
|---|---|
| `MediCare_Connect_SystemDesign.ipynb` | Full system design notebook — problem statement, architecture, database design, 11 live Python demonstrations, bottleneck analysis, tradeoff comparisons, and a scored evaluation |
| `architecture_diagram.png` | Detailed system architecture diagram |
| `documentation.pdf` | Consolidated project documentation (problem statement → future scope) |
| `README.md` | This file |

### Key things the notebook actually demonstrates (not just describes)

- Doctor search with multi-filter ranking (city, specialty, rating, fee)
- Atomic slot booking with a real **two-thread race condition test** proving double-booking is prevented
- A **live concurrent load test** — 25 real Python threads racing for 4 shared slots, with results that differ on every run, proving the lock holds under genuine pressure (not a 2-thread toy example)
- A **live interactive booking console** (clickable widget UI) where you pick a doctor/slot and book in real time
- Payment processing with automatic slot rollback (Saga compensation) on failure
- Redis-style cache-aside simulation with real TTL expiry and hit-rate tracking
- A circuit breaker state machine (CLOSED → OPEN → HALF-OPEN) protecting against cascading failures
- Digital prescription generation
- A self-scored evaluation across 7 system design dimensions

---

## ⚙️ Setup Instructions

You can run this notebook in any of the following environments — pick whichever is easiest for you.

### Option A — Jupyter Notebook / JupyterLab (local)

```bash
# 1. Clone this repository
git clone https://github.com/Soham-1304/MediCare-SystemDesign.git
cd MediCare-SystemDesign

# 2. (Recommended) Create a virtual environment
python3 -m venv venv
source venv/bin/activate        # On Windows: venv\Scripts\activate

# 3. Install dependencies
pip install -r requirements.txt
# If you don't have a requirements.txt, just run:
pip install notebook ipywidgets

# 4. Launch Jupyter
jupyter notebook
```

Then open `MediCare_Connect_SystemDesign.ipynb` from the Jupyter file browser.

### Option B — VS Code

1. Install the **Jupyter** extension in VS Code.
2. Open this folder in VS Code.
3. Open `MediCare_Connect_SystemDesign.ipynb`.
4. Select a Python 3 kernel (top-right of the notebook) and run cells.

### Option C — Google Colab (no local setup needed)

1. Go to [colab.research.google.com](https://colab.research.google.com)
2. File → Upload Notebook → select `MediCare_Connect_SystemDesign.ipynb`
3. Run the first cell — Colab already has `ipywidgets` pre-installed, so the live interactive console (Section 5.13) works out of the box.

---

## 📦 Dependencies

This project intentionally uses **almost entirely Python standard library** — no heavy external frameworks are required to understand or run the core simulation logic.

| Package | Purpose | Required? |
|---|---|---|
| Python ≥ 3.9 | Runtime | ✅ Required |
| `jupyter` / `notebook` | To open and run the `.ipynb` file | ✅ Required |
| `ipywidgets` | Powers the live interactive booking console (Section 5.13) | ⚠️ Optional — notebook degrades gracefully without it |

Everything else (`uuid`, `threading`, `time`, `random`, `json`, `datetime`, `dataclasses`, `typing`, `enum`) is part of the Python standard library — no installation needed.

Install everything with one command:

```bash
pip install notebook ipywidgets
```

> **Note:** The notebook *simulates* production technologies (PostgreSQL, Redis, Kafka, Elasticsearch, AWS S3, Razorpay) using pure Python data structures and `threading` so that the entire system can be run, inspected, and graded without needing to spin up any external infrastructure, databases, or cloud accounts. Every place this happens is explicitly labeled in the markdown ("In production: ...") so the mapping to real technology is clear.

---

## ▶️ Execution Steps

1. Open `MediCare_Connect_SystemDesign.ipynb` in Jupyter/VS Code/Colab.
2. Run cells **in order, from top to bottom** — later cells (e.g., the booking demo in 5.9) depend on objects created in earlier cells (doctors, slot manager, etc.), so use **"Run All"** rather than running cells out of sequence.
3. Sections 1–4 are pure documentation/markdown (problem statement, ideation, HLD, features) — nothing to execute, just read.
4. Section 5 (Demonstrations) is where all the code lives:
   - 5.1–5.11 run instantly and produce deterministic output.
   - **5.12 (Live Load Test)** is non-deterministic — re-run this cell as many times as you like; the exact winners/losers of the slot race will differ each time, which is the point.
   - **5.13 (Interactive Booking Console)** renders a clickable widget — pick a doctor, pick a slot, type a patient name, and click **Book Appointment** to see a real booking happen live. Requires `ipywidgets`; if missing, this cell prints an install instruction instead of crashing.
5. Sections 6–8 (Bottlenecks, Tradeoffs, Scorecard) also contain runnable demo cells (e.g., the unsafe race-condition bug demo, the circuit breaker simulation) — run them in order along with everything above.
6. Total runtime for the entire notebook end-to-end: **under 15 seconds** (a couple of cells include short `time.sleep()` calls to make cache TTL expiry and timing visible).

---

## 🧰 Technology Stack (Designed For Production)

```
Backend          : Python + FastAPI
Primary Database : PostgreSQL (ACID transactions for bookings/payments)
Search Engine     : Elasticsearch (doctor discovery)
Cache + Locking   : Redis (slot availability cache + distributed SETNX locks)
Message Queue     : Apache Kafka (event-driven notifications)
File Storage      : AWS S3 (medical records, prescriptions)
Authentication    : JWT + OAuth2
Infrastructure    : Docker + Kubernetes
Monitoring        : Prometheus + Grafana
Payment Gateway   : Razorpay / Stripe
Telemedicine      : WebRTC + Twilio Video
```

Every one of these is explained and justified (with alternatives considered) inside the notebook's Ideation and Tradeoffs sections.

---

## 📋 Additional Project Details

| Field | Detail |
|---|---|
| **Project Title** | MediCare Connect — Healthcare Appointment System |
| **Submission Type** | System Design Final Examination |
| **Student Name** | [Your Name] |
| **Roll Number** | [Your Roll Number] |
| **Submission Date** | [Submission Date] |

### Notebook Structure at a Glance

1. 🔍 Problem Statement — scale requirements, six core challenges, stakeholder analysis
2. 💡 Ideation & Design Thinking — user journeys, monolith vs microservices, CAP theorem, tech stack justification
3. 🏗️ High Level Design — full architecture diagram, microservice breakdown, end-to-end data flow, security layers
4. ✅ Features & Implementation Plan — 17-feature priority matrix, module map, full database schema
5. 🖥️ Demonstrations — 11 runnable simulations including live concurrency tests and an interactive console
6. ⚠️ Bottlenecks & Failure Points — 8 identified risks with mitigations, including a live "broken" race-condition demo for contrast
7. ⚖️ Tradeoffs & Competitive Design — 5 head-to-head technology comparisons with justified decisions
8. 📊 System Design Scorecard — self-assessed rating across 7 dimensions with an overall grade

### Known Limitations of the Simulation

- All "databases" are in-memory Python objects (dictionaries/dataclasses), not real PostgreSQL/Redis instances — this is intentional so the entire system runs without external infrastructure, but it means data does not persist between notebook restarts.
- `threading.Lock` is used to simulate Redis's `SETNX` distributed lock. The locking *behavior* (atomicity, mutual exclusion, contention handling) is identical; a real deployment would use Redis (or the Redlock algorithm) so the lock works across multiple servers, not just multiple threads in one process.
- Payment and notification integrations (Razorpay, Twilio, SendGrid) are mocked with random success/failure rates rather than calling real APIs.

### Future Scope

- Replace in-memory models with real PostgreSQL + SQLAlchemy ORM and a live Redis instance.
- Containerize each microservice independently with Docker and deploy via Kubernetes with horizontal pod autoscaling.
- Add a real Kafka cluster for the notification pipeline with actual SendGrid/Twilio/FCM integration.
- Build out the Telemedicine service with real WebRTC signaling and Twilio Video rooms.
- Add an analytics/admin dashboard service for occupancy, revenue, and no-show tracking.
- Implement multi-region active-active deployment for true geographic high availability.

---

*Built for the System Design Final Examination — MediCare Connect Case Study.*
