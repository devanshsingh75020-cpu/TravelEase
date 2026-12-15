# TravelEase — Multi-Agent Travel Concierge

An AI-powered multi-agent travel planning platform built with **LangGraph**, **Gemini**, **Flask**, **Express.js**, **PostgreSQL**, and **React**.

---

## Architecture Overview

```mermaid
flowchart TB
    User["User (Browser :3001)"] --> Frontend["React + Vite Frontend"]
    Frontend --> Gateway["Express Auth & Gateway (:5002)"]
    Gateway -->|"Auth & Thread Ownership"| Postgres[("PostgreSQL (:5433)")]
    Gateway -->|"SSE Stream & API Proxy"| Backend["Flask + LangGraph Backend (:5001)"]
    Backend --> Orchestrator["Master Orchestrator Agent"]
    Orchestrator --> Phase1["Phase 1: Transport"]
    Orchestrator --> Phase2["Phase 2: Stay & Info"]
    Orchestrator --> Phase3["Phase 3: Experiences"]
    Orchestrator --> Phase4["Phase 4: Itinerary"]
```

---

## Multi-Agent Workflow

```mermaid
sequenceDiagram
    participant U as User
    participant O as Orchestrator
    participant T as Transport (Flight / Train)
    participant S as Stay & Info (Hotel / Weather / News)
    participant E as Experiences (Restaurants / Sightseeing)
    participant I as Itinerary Agent

    U->>O: Submit Trip Details (Origin, Destination, Dates, Budget)
    O->>U: Propose Execution Plan (HITL Approval)
    U->>O: Approve Plan
    O->>T: Dispatch Flight & Train Agents
    T-->>U: Present Transport Options (HITL Approval)
    U->>S: Approve Transport
    S-->>U: Hotels, Weather Forecast & Local Tips (HITL Approval)
    U->>E: Approve Stay & Info
    E->>I: Pass Restaurants & Sightseeing
    I-->>U: Synthesize Complete Day-by-Day Itinerary
```

---

## Features

- **Master Orchestrator**: Plans and routes tasks across specialized agents with Human-in-the-Loop (HITL) checkpoints.
- **Transport Agents**: Flight and train search with automatic fallback support.
- **Stay & Info Agents**: Hotel recommendations, day-by-day weather forecasts, and local travel advisories.
- **Experience Agents**: Local restaurant and sightseeing discovery.
- **Itinerary Agent**: Synthesizes all collected data into a structured day-by-day travel dossier.
- **Guest Mode & Auth**: Instant Guest Mode alongside OTP-based account signup/login.
- **Real-Time Telemetry**: Live SSE streaming of agent states and execution logs.

---

## Tech Stack

| Layer | Technology |
| :--- | :--- |
| **Frontend** | React, Vite |
| **Auth & Gateway** | Node.js, Express.js, JWT |
| **AI Backend** | Python, Flask, LangGraph, `langchain-google-genai` (Gemini) |
| **Database** | PostgreSQL (Docker) |
| **Tools / MCP** | `travel_mcp` (Flights, Trains, Hotels, Weather, News, Maps) |

---

## Quick Start

### 1. Start PostgreSQL
```bash
docker-compose up -d
```

### 2. Configure Environment (`.env`)
```env
GOOGLE_API_KEY=your_gemini_api_key
DATABASE_URL=postgresql://postgres:postgres@localhost:5433/travel_agent
SERPAPI_API_KEY=your_serpapi_key_optional
```

### 3. Start Python Backend (`:5001`)
```bash
python -m venv myenv
.\myenv\Scripts\activate
pip install -r requirements.txt
python server.py
```

### 4. Start Express Auth Gateway (`:5002`)
```bash
cd express-auth
npm install
npm run start
```

### 5. Start React Frontend (`:3001`)
```bash
cd frontend
npm install
npm run dev -- --port 3001
```

Open **http://localhost:3001** in your browser and click **Continue as Guest** or create an account to start planning.
