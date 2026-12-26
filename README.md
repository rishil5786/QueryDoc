# QueryDoc

A full-stack Retrieval-Augmented Generation (RAG) web application for securely chatting with PDF documents using Google's Gemini API, FAISS vector search, FastAPI, and React.

## Key Results & Resume Highlights

- **4-Endpoint FastAPI + FAISS RAG Pipeline**: Implemented `POST /api/validate-key`, `POST /api/upload`, `POST /api/ask`, and `DELETE /api/clear` with session-isolated `faiss.IndexFlatL2` vector stores and React 19 + TypeScript + Vite UI.
- **PDF Parsing & Grounded Generation**: Extracts PDF text via **PyMuPDF (`fitz`)**, splits into **500-character** chunks (`100`-char overlap), embeds with **Gemini `models/text-embedding-004`**, retrieves **top-5** nearest chunks, and generates answers via **`gemini-2.5-flash`** with a strict `"Not found in the document"` fallback.
- **Automated CI Pipeline**: Configured **GitHub Actions** (`.github/workflows/ci.yml`) running `flake8` linting on `backend/` and `eslint` + `tsc -b && vite build` on `frontend/`.
- **Dockerized Multi-Service Setup**: Runs FastAPI (`8000`) and Nginx-served React (`5173`) via `docker-compose.yml`.

## Features

- **Private by Design**: Your Gemini API key stays in browser memory and is sent per-session without persistent server storage.
- **Session Isolation**: Each user session gets its own isolated FAISS vector store and document chunks.
- **PDF Ingestion & RAG**: Extracts and splits PDF text, generates embeddings with Gemini, and retrieves relevant context via FAISS similarity search.
- **Modern UI**: Responsive React + TypeScript + Vite single-page application with click-to-upload PDF selector and chat interface.
- **Containerized**: Ready to run with Docker and Docker Compose.

## Architecture

- **Frontend**: React, TypeScript, Vite, Vanilla CSS
- **Backend**: FastAPI (Python 3.11+), Pydantic, FAISS, Google Gemini API
- **Infrastructure**: Docker & Docker Compose (`nginx` serving the frontend build on port `5173`, FastAPI on port `8000`)

### System Diagram

```mermaid
graph TD
    User([User])
    subgraph "Frontend (React + Vite)"
        UI[Browser UI]
        State[Local State]
    end
    subgraph "Backend (FastAPI)"
        API[API Endpoints]
        subgraph "Ingestion"
            PDF[PDF Loader]
            Split[Text Splitter]
        end
        subgraph "Vector Store"
            VS[(FAISS Index)]
            JSON[(JSON Chunks)]
        end
        LLM[Gemini API]
    end

    User <--> UI
    UI <--> State
    State <--> API
    API --> PDF
    PDF --> Split
    Split --> LLM
    LLM --> VS
    API --> VS
    VS --> JSON
    JSON --> LLM
    LLM --> API
```

### RAG Workflow

```mermaid
sequenceDiagram
    participant User
    participant Frontend
    participant Backend
    participant FAISS
    participant Gemini

    Note over User, Gemini: Document Ingestion
    User->>Frontend: Upload PDF
    Frontend->>Backend: POST /api/upload
    Backend->>Backend: Extract & Split Text
    Backend->>Gemini: Generate Embeddings
    Gemini-->>Backend: Vector Data
    Backend->>FAISS: Save Index & Chunks
    Backend-->>Frontend: Ready (200 OK)

    Note over User, Gemini: Retrieval-Augmented Generation
    User->>Frontend: Ask Question
    Frontend->>Backend: POST /api/ask
    Backend->>Gemini: Embed Question
    Gemini-->>Backend: Query Vector
    Backend->>FAISS: Similarity Search
    FAISS-->>Backend: Context Chunks
    Backend->>Gemini: Context + Question
    Gemini-->>Backend: Generated Answer
    Backend-->>Frontend: Answer
    Frontend-->>User: Display Response
```

## Getting Started

### 1. Clone the Repository

```bash
git clone https://github.com/rishil5786/QueryDoc.git
cd QueryDoc
```

### 2. Quick Start (Docker)

Ensure Docker and Docker Compose are installed, then run:

```bash
docker-compose up --build
```

- **Frontend**: `http://localhost:5173`
- **Backend API**: `http://localhost:8000`
- **Interactive API Docs**: `http://localhost:8000/docs`

### 3. Manual Development Setup

#### Backend (Python 3.11+)

```bash
cd backend
python -m venv venv
# Linux/macOS:
source venv/bin/activate
# Windows (PowerShell):
# venv\Scripts\Activate.ps1

pip install -r requirements.txt
uvicorn app.main:app --reload
```

The backend runs at `http://localhost:8000` (Swagger docs at `http://localhost:8000/docs`).

#### Frontend (Node.js 18+)

```bash
cd frontend
npm install
npm run dev
```

The frontend runs at `http://localhost:5173`. Ensure the backend is running before using the frontend.

## API Endpoints

All `/api/*` endpoints require `x-session-id` and `x-gemini-key` HTTP headers (returning `400`, `401`, or `415` on missing headers, invalid keys, or non-PDF uploads).

| Method | Endpoint | Description |
| --- | --- | --- |
| `POST` | `/api/validate-key` | Validate a Gemini API key (`ping` embedding check) |
| `POST` | `/api/upload` | Upload (`.pdf` only), extract via PyMuPDF, chunk (`500`/`100`), and index in FAISS |
| `POST` | `/api/ask` | Retrieve top-5 FAISS chunks and generate a grounded answer (`gemini-2.5-flash`) |
| `DELETE` | `/api/clear` | Delete session uploads (`tmp/uploads/`) and FAISS vector store (`vectorstore/`) |

> **Note:** Automated unit/integration tests are not yet included; CI currently verifies `flake8` linting and `eslint` + TypeScript/Vite production builds.

## Project Structure

```text
QueryDoc/
├── backend/              # FastAPI service, PDF ingestion, FAISS vector store
│   ├── app/
│   │   ├── api/          # Route handlers (validate, upload, ask, clear)
│   │   ├── utils/        # PDF, chunking, embedding, and vector store helpers
│   │   └── main.py       # FastAPI app entrypoint
│   ├── Dockerfile
│   └── requirements.txt
├── frontend/             # React + TypeScript + Vite client
│   ├── src/
│   ├── Dockerfile
│   ├── nginx.conf
│   └── package.json
├── docker-compose.yml
└── README.md
```
