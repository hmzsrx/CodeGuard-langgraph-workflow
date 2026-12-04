# CodeGuard AI

A LangGraph workflow that reviews Python code, proposes a fix, validates the syntax, and writes changes only after you approve them.

**Author:** [hmzsrx](https://github.com/hmzsrx) · **Repository:** [CodeGuard-langgraph-workflow](https://github.com/hmzsrx/CodeGuard-langgraph-workflow)

## About this tool

### What is it?

CodeGuard AI is a local web application for reviewing Python files with an AI agent workflow. You give it a file, it reads the code, produces a review report, generates a corrected version, and checks that the corrected version still parses.

The important part is the approval gate. Nothing is written to your original file until you approve the proposed patch, and a backup is created before any write happens. If you reject the patch, you can leave feedback and the workflow runs another review and fix pass.

It uses a LangGraph supervisor graph to coordinate the steps, Groq-hosted models for the review and fix stages, and a React interface that shows progress as it happens.

### Who it's for

- Python developers who want a second review pass before committing a change.
- Learners who want to see what an AI reviewer would flag and how it would fix it.
- Reviewers who want a safe approve-or-reject checkpoint before code is modified.
- Developers who prefer a self-hosted tool with their own model provider key.

### What it can do today

| Capability | Example |
|---|---|
| Review a file by absolute path | Enter `C:\project\app.py`; the backend reads it directly. |
| Review an uploaded Python file | Select a `.py` file in the browser and run the review on its content. |
| Set a write-back target during upload | Upload a file and also provide its absolute path so an approved fix can be applied to it. |
| Generate a review report | Get findings on bugs, edge cases, security issues, and maintainability. |
| Generate a proposed patch | Receive corrected code plus a short explanation of the changes. |
| Inspect the patch as a diff | Switch between side-by-side and inline views in Monaco Editor. |
| Validate Python syntax | The backend compiles the proposed code without executing it. |
| Approve or reject with feedback | Approve the patch, or reject it and send feedback for another pass. |
| Keep a backup before writing | A `.codeguard-backup-<timestamp>.py` file is created next to the target. |
| Write approved changes back | Path-only runs are written by the graph; uploads with a target path use the write-original endpoint. |
| Download the fixed code | When no target path was given, download `fixed-<filename>` after approval. |
| Stream progress live | Reviewer and fixer text plus workflow stage updates arrive over SSE. |
| Track reviews locally | Dashboard metrics and a searchable history are stored in this browser. |
| Check backend connectivity | The Settings page calls the backend health endpoint. |

## How it works

1. You choose an uploaded Python file, an absolute path on the backend machine, or both.
2. The frontend calls `POST /api/run`. Uploaded content is written to a temporary file under the system temp directory; a path-only run is read directly.
3. `file_reader` verifies the path, reads the file as UTF-8, and rejects files larger than 1 GB.
4. `code_reviewer` asks a Groq model for a structured review report and streams the response back.
5. `code_fixer` asks the model for the complete corrected file inside a code fence, extracts the code, and keeps the explanation that follows it.
6. `test_agent` compiles the proposed code with Python's `compile()`. It checks syntax only and never executes the file.
7. If compilation passes, `final_approval` raises a LangGraph interrupt. The UI displays the findings, diff, and test result, then waits for your decision.
8. On approval, `backup` copies the original file and `file_writer` writes the fixed code. The workflow ends.
9. On rejection, the feedback is appended to the state and the graph returns to the review and fix stages for another pass.
10. For uploads that included a target path, the frontend makes a second call to `POST /api/write-original` after approval, which backs up and overwrites the original file.

```mermaid
flowchart TD
    U["User in the React UI"] -->|"Upload .py or enter absolute path"| R["POST /api/run"]
    R -->|"Path-only run"| G["LangGraph supervisor"]
    R -->|"Uploaded content"| T["Save to temporary file"]
    T --> G
    G --> FR["file_reader"]
    FR --> CR["code_reviewer<br/>Groq review"]
    CR --> CF["code_fixer<br/>Groq patch"]
    CF --> TA["test_agent<br/>Python compile check"]
    TA -->|"Syntax error"| X["End: original file unchanged"]
    TA -->|"Syntax OK"| HA{"Human approval<br/>interrupt"}
    HA -->|"Reject + feedback"| CR
    HA -->|"Approve"| BK["backup<br/>copy original file"]
    BK --> FW["file_writer<br/>write approved code"]
    FW --> DONE["Workflow complete"]
    DONE -->|"Path-only run"| P["Original file updated"]
    DONE -->|"Upload + target path"| WO["POST /api/write-original"]
    WO --> P
    DONE -->|"Upload without path"| DL["Download fixed code"]
    G -. "SSE tokens and stage events" .-> U
```

### Backend API

| Endpoint | Purpose |
|---|---|
| `GET /api/health` | Returns the service status used by the Settings page. |
| `POST /api/run` | Starts a review and streams Server-Sent Events. |
| `POST /api/resume` | Resumes an interrupted graph with an approval decision and feedback. |
| `POST /api/write-original` | Writes an approved upload back to its original path, with a backup. |
| `DELETE /api/thread/{thread_id}` | Removes a thread entry and its temporary file from memory. |

### Scope and limitations

- The UI and the syntax checker currently support Python files (`.py`) only.
- Validation is a syntax check; runtime behavior and tests are not executed.
- Thread state and the `threads` registry live in server memory, so restarting the backend clears them.
- Review history is stored in the browser's `localStorage`, not in a database, and is capped at 100 entries.
- The backend only accepts cross-origin requests from `http://localhost:5173`.

## Tools available

### Runtime components

| Tool / Component | What it does |
|---|---|
| LangGraph supervisor graph | Routes the workflow between file reading, review, fix, test, approval, backup, and write steps. |
| `langchain-groq` / Groq | Runs the review and fix prompts against the configured Groq model. |
| FastAPI and Uvicorn | Serve the HTTP API and the SSE streams. |
| Server-Sent Events | Push tokens, node updates, interrupts, and final state to the UI. |
| `MemorySaver` checkpointer | Keeps graph state per thread so an interrupted run can resume. |
| File tools | Read the source, create a timestamped backup, and write the approved fix. |
| `test_agent` | Compiles the proposed Python code to catch syntax errors. |
| React frontend | Provides the dashboard, review form, live output, diff, approval panel, history, and settings. |
| Monaco Editor `DiffEditor` | Renders the original and fixed code side by side or inline. |
| Browser `localStorage` | Stores review history metadata on the local machine. |

### Development and deployment

| Tool / Component | What it does |
|---|---|
| Vite | Runs the frontend dev server and creates the production bundle. |
| TypeScript | Type-checks the frontend during the build. |
| Tailwind CSS | Provides the styling foundation for the UI. |
| Docker | Builds a Python 3.11 backend image and a Node 22 + Nginx frontend image. |
| Nginx | Serves the built frontend and falls back to `index.html` for client-side routes. |
| GitHub Actions | Builds the backend image and publishes it to Docker Hub on `main`. |

## Try it

### Prerequisites

- Python 3.11 (the version used by the Dockerfile and CI).
- Node.js 22 and npm (the version used by the frontend Dockerfile and CI).
- A Groq API key.
- Docker, only if you want to run the container images.

### Clone the repository

```bash
git clone https://github.com/hmzsrx/CodeGuard-langgraph-workflow.git
cd CodeGuard-langgraph-workflow
```

### Configure the backend

Create a `.env` file in the repository root:

```dotenv
GROQ_API_KEY=your_groq_api_key
GROQ_MODEL=openai/gpt-oss-120b
```

`GROQ_API_KEY` is required. `GROQ_MODEL` is optional; the code falls back to `openai/gpt-oss-120b` when it is not set. The `.env` file is gitignored.

### Run the backend

Windows PowerShell:

```powershell
python -m venv .venv
.venv\Scripts\Activate.ps1
pip install -r requirements.txt
python server.py
```

macOS / Linux:

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
python server.py
```

The API listens on `http://localhost:8000`. Verify it with:

```bash
curl http://localhost:8000/api/health
```

### Run the frontend

```bash
cd frontend
npm install
npm run dev
```

Open `http://localhost:5173`. The frontend defaults to `http://localhost:8000` for API calls. If the backend runs elsewhere, set `VITE_API_URL` in `frontend/.env.local` before starting Vite:

```dotenv
VITE_API_URL=http://localhost:8000
```

### Run the CLI

The repository also includes an interactive terminal flow:

```bash
python main.py
```

Enter the full path of a Python file. The CLI streams the review and fix, prints the report, proposed code, and test result, then asks for approval. Rejecting lets you enter feedback for another pass.

### Run with Docker

Backend:

```bash
docker build -t codeguard .
docker run --rm -p 8000:8000 -e GROQ_API_KEY=your_groq_api_key codeguard
```

Frontend:

```bash
docker build --build-arg VITE_API_URL=http://localhost:8000 -t codeguard-frontend ./frontend
docker run --rm -p 5173:80 codeguard-frontend
```

Open `http://localhost:5173`. Mapping the container to port 5173 keeps the browser origin within the backend's CORS allowlist. If you serve the frontend from a different origin, update `allow_origins` in `server.py`.

### Notes for reviewing files

- A local path must be absolute and readable by the machine running the backend.
- Selecting a file in the browser sends its contents; the browser cannot reveal the file's absolute path.
- Without a target path, approval finishes the review and the fixed code can be downloaded.
- With a target path, the original file is changed only after approval, with a backup created first.

## Project layout

```text
CodeGuard-langgraph-workflow/
├── .github/
│   └── workflows/
│       ├── ci.yml
│       └── frontend-ci.yml
├── frontend/
│   ├── src/
│   │   ├── components/
│   │   ├── hooks/
│   │   ├── lib/
│   │   ├── pages/
│   │   ├── services/
│   │   └── types/
│   ├── Dockerfile
│   ├── nginx.conf
│   ├── package.json
│   ├── tailwind.config.js
│   └── vite.config.ts
├── nodes/
│   ├── main_node.py
│   ├── code_reviewer.py
│   ├── code_fix_agent.py
│   ├── test_node.py
│   └── human_in_loop.py
├── state/
│   └── agent_state.py
├── tools/
│   ├── file_reader.py
│   ├── backup_tool.py
│   └── file_write.py
├── Dockerfile
├── langgraph.json
├── main.py
├── server.py
├── test.py
├── requirements.txt
└── README.md
```

| Path | Responsibility |
|---|---|
| `nodes/main_node.py` | Builds and compiles the supervisor graph, including its routing conditions. |
| `nodes/code_reviewer.py` | Review subgraph that prompts the model and streams findings. |
| `nodes/code_fix_agent.py` | Fix subgraph that extracts the corrected code fence and explanation. |
| `nodes/test_node.py` | Test subgraph that compiles the proposed Python code. |
| `nodes/human_in_loop.py` | Raises the approval interrupt and records approval, rejection, and feedback. |
| `state/agent_state.py` | `AgentState` definition shared by every node. |
| `tools/file_reader.py` | Reads and validates the source file. |
| `tools/backup_tool.py` | Creates the timestamped backup copy. |
| `tools/file_write.py` | Writes the approved code after checking approval, test status, and backup existence. |
| `server.py` | FastAPI app, SSE streaming, thread registry, and write-original endpoint. |
| `main.py` | Interactive CLI entry point for the same graph. |
| `test.py` | Standalone hardened file-reader implementation; it is not imported by the running graph. |
| `langgraph.json` | Registers the compiled graph for LangGraph tooling. |
| `frontend/src/pages/` | Dashboard, new review, history, review details, and settings screens. |
| `frontend/src/hooks/` | Review state management and workflow event handling. |
| `frontend/src/services/` | API and SSE clients for the backend. |
| `frontend/src/components/` | Approval panel, diff view, live output, test results, workflow timeline, and layout. |

Generated folders such as `.venv/`, `__pycache__/`, `.langgraph_api/`, `frontend/node_modules/`, and `frontend/dist/` are intentionally omitted.

## Built with

Python 3.11 · FastAPI · Uvicorn · LangGraph · LangChain · langchain-groq · Groq · React 18 · TypeScript · Vite · Tailwind CSS · Monaco Editor · Framer Motion · Docker · Nginx · GitHub Actions
