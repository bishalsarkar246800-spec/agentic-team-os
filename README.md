<div align="center">

# AI Operating System for Teams (OS Teams)

**Intelligent multi-tenant workspace that turns product briefs & team updates into live dependency graphs with real-time risk propagation and Human-in-the-Loop (HITL) agent actions.**

[![Next.js](https://img.shields.io/badge/Next.js-14-000000?style=flat&logo=nextdotjs&logoColor=white)](https://nextjs.org/)
[![FastAPI](https://img.shields.io/badge/FastAPI-0.110%2B-009688?style=flat&logo=fastapi&logoColor=white)](https://fastapi.tiangolo.com/)
[![React Flow](https://img.shields.io/badge/Canvas-React%20Flow%2012-FF0072?style=flat)](https://reactflow.dev/)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-16%20%2B%20pgvector-336791?style=flat&logo=postgresql&logoColor=white)](https://github.com/pgvector/pgvector)
[![Redis](https://img.shields.io/badge/Redis-7%20Alpine-DC382D?style=flat&logo=redis&logoColor=white)](https://redis.io/)
[![Docker](https://img.shields.io/badge/Docker-Compose-2496ED?style=flat&logo=docker&logoColor=white)](https://www.docker.com/)

</div>

---

## Overview & Key Features

**AI Operating System for Teams** converts unstructured product briefs and team chatter into an interactive Directed Acyclic Graph (DAG) of tasks, automatically detects downstream schedule delays, and drafts remedial agent interventions gated behind human approval.

- **Brief-to-DAG Decomposition (`/api/decompose`):** Parses product briefs into structured tasks and dependency edges (`backend/app/ai/decomposer.py`) laid out automatically on an interactive canvas.
- **Interactive React Flow DAG Canvas (`@xyflow/react`):** Neo-Brutalist workspace UI (`GraphCanvas`, `TaskNode`, `MetricsBanner`) displaying live task health, critical paths, and delay propagation.
- **NetworkX Risk Engine (`backend/app/graph/engine.py`):** Evaluates graph topology and propagates upstream schedule delays to all affected downstream descendants in real time.
- **Semantic Event Ingestion (`/api/events/ingest`):** Analyzes incoming team updates (`event_analyzer.py`, `embeddings.py`) and broadcasts state changes over WebSockets + Redis Pub/Sub.
- **Human-in-the-Loop (HITL) Action Approval (`/api/actions`):** Drafts remedial interventions surfaced in `ActionApprovalDrawer.tsx` so operators can explicitly approve or dismiss agent actions.

---

## Tech Stack & Architecture

```mermaid
flowchart TD
    subgraph Client ["Frontend (Next.js 14 + React Flow)"]
        Canvas["Interactive DAG Canvas (@xyflow/react)"]
        Metrics["Top Metrics & Health Banner"]
        Activity["Activity Feed & Team Chat"]
        Approval["HITL Action Approval Drawer"]
        WSClient["WebSocket Client Hook"]
    end

    subgraph API ["Backend (FastAPI)"]
        Decomp["/api/decompose (Brief Parser)"]
        Ingest["/api/events/ingest (Semantic Router)"]
        Actions["/api/actions (HITL Gateway)"]
        WSHub["WebSocket Hub & Redis Pub/Sub"]
        GraphEngine["NetworkX DAG & Risk Engine"]
    end

    subgraph Storage ["Persistence Layer"]
        PG[("PostgreSQL 16 + pgvector")]
        Redis[("Redis 7")]
    end

    Canvas <-->|REST & WS| WSHub
    Activity -->|Send Update| Ingest
    Approval -->|Approve/Dismiss| Actions
    Decomp -->|Tasks & Edges| GraphEngine
    Ingest -->|Vector Similarity| GraphEngine
    GraphEngine -->|Descendants & Delays| WSHub
    GraphEngine -->|Draft Actions| Actions
    Actions -->|Audit & State| PG
    WSHub <--> Redis
```

| Layer | Technologies |
| :--- | :--- |
| **Frontend** | Next.js 14, React 18, TypeScript, Tailwind CSS, `@xyflow/react`, `lucide-react` |
| **Backend** | Python 3, FastAPI, Uvicorn, SQLAlchemy (Async), NetworkX, WebSockets, `numpy` |
| **Data & Messaging** | PostgreSQL 16 (`pgvector/pgvector:pg16`), Redis 7 (`redis:7-alpine`), `asyncpg` / `aiosqlite` |

---

## Project Structure

```text
ai-operating-system-for-teams/
├── backend/
│   ├── app/
│   │   ├── ai/                 # decomposer.py, embeddings.py, event_analyzer.py
│   │   ├── graph/              # NetworkX DAG engine & auto-layout
│   │   ├── models/             # workspace, task, event, action ORM models
│   │   ├── routers/            # decompose, events, graph, actions, seed APIs
│   │   ├── schemas/            # Pydantic request/response models
│   │   ├── services/           # Business logic services
│   │   └── websockets/         # Real-time ConnectionManager
│   ├── tests/test_engine.py    # Graph engine tests
│   ├── Dockerfile
│   ├── main.py                 # FastAPI server entry point (port 8000)
│   └── requirements.txt
├── frontend/
│   ├── src/
│   │   ├── app/                # Next.js App Router pages & layout
│   │   ├── components/         # canvas/ (GraphCanvas, TaskNode) & panels/ (HITL drawer)
│   │   └── hooks/              # useWorkspaceSocket.ts
│   └── package.json            # Next.js dev/build scripts (port 3000)
├── docker-compose.yml          # PostgreSQL (pgvector) & Redis services
└── start.sh                    # Full-stack local startup script
```

---

## Getting Started / Local Setup

### Prerequisites
- **Docker** (for PostgreSQL + `pgvector` and Redis)
- **Python 3.10+** and **Node.js 20+**

### 1. Start Infrastructure (PostgreSQL + Redis)

```bash
git clone https://github.com/bishalsarkar246800-spec/ai-operating-system-for-teams.git
cd ai-operating-system-for-teams
docker compose up -d
```

### 2. Launch Backend & Frontend (One Command)

```bash
chmod +x start.sh
./start.sh
```

`start.sh` creates `backend/.venv`, installs `backend/requirements.txt` and `frontend/node_modules`, starts the FastAPI backend on **port 8000**, and starts the Next.js frontend on **port 3000**.

- **Web App:** [http://localhost:3000](http://localhost:3000)
- **API Docs:** [http://localhost:8000/docs](http://localhost:8000/docs)

---

## Author

**Bishal Sarkar**  
GitHub: [@bishalsarkar246800-spec](https://github.com/bishalsarkar246800-spec)
