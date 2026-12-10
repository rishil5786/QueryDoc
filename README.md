# QueryDoc

A full-stack Retrieval-Augmented Generation (RAG) web application for securely chatting with PDF documents using Google's Gemini API, FAISS vector search, FastAPI, and React.

## Features

- **Private by Design**: Your Gemini API key stays in browser memory and is sent per-session without persistent server storage.
- **Session Isolation**: Each user session gets its own isolated FAISS vector store and document chunks.
- **PDF Ingestion & RAG**: Extracts and splits PDF text, generates embeddings with Gemini, and retrieves relevant context via FAISS similarity search.
- **Modern UI**: Responsive React + TypeScript + Vite single-page application with drag-and-drop PDF upload and chat interface.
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

| Method | Endpoint | Description |
| --- | --- | --- |
| `POST` | `/api/validate-key` | Validate a Gemini API key |
| `POST` | `/api/upload` | Upload and index a PDF document |
| `POST` | `/api/ask` | Ask a question against the indexed document |
| `DELETE` | `/api/clear` | Clear session data and vector store |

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
