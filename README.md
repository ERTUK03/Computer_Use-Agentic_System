# Computer Use – Agentic System

A multi-agent, tool-using system for autonomous **computer-use** automation. A planner/executor/grounder pipeline drives a remote environment (via MCP tools) to complete natural-language tasks — either by looking at **screenshots** (vision-based control) or by reading a live **UI state tree** (accessibility-based control) — while an evaluator agent scores each run and feeds reusable lessons back into a vector-backed memory store for future tasks.

## How it works

The system is split into three independently-run components that talk to each other over WebSockets and MCP:

- **MainServer** — the orchestration brain. An `aiohttp` WebSocket server routes each connected client to one of two execution "engines":
  - **Image engine** — a `Planner` drafts a step-by-step plan from a screenshot, a `Grounder` locates UI elements as bounding boxes, and an `Executor` agent loops over screenshots and tool calls (move, click, scroll, type, wait, etc.) to carry out the task.
  - **State engine** — a `State Executor` agent instead reads a structured, diffable UI tree (launch app, click/scroll/type by element, capture element images) rather than relying on vision.
  
  After each run, an **Evaluator** agent scores the trajectory (success, confidence, efficiency, etc.), and a **Memories/Trajectories manager** stores distilled tips (image mode) or full successful trajectories (state mode) in a [Weaviate](https://weaviate.io/) vector database — keyed per-client via multi-tenancy — so future runs on similar tasks are retrieved and reused.

- **Env** — the environments being controlled, each exposed as an MCP server:
  - **ImageServer** — a `pyautogui`-based server exposing `move`, `click`, `doubleClick`, `scroll`, `write`, `press_key`, screenshot capture (with cursor overlay), and a simple secrets store, for vision-driven control of any desktop.
  - **StateServer** — a Windows-UI-Automation-based server (`pywinauto`) exposing `launch_app`, `take_action` (click/double-click/scroll/input text/capture element image), and `check_state`/`check_partial_state` (full or diffed UI tree) for accessibility-driven control.

- **Client** — a WebSocket client library (`Client`) plus a [Gradio](https://www.gradio.dev/) UI (`gradio_if.py`) for connecting to the MainServer, identifying a client/session, pointing it at an MCP environment server, submitting tasks, and viewing live agent events, results, stats, and history (optionally logged to a local SQLite DB).

## Architecture

```
┌────────────┐   WebSocket    ┌───────────────────────────────┐
│   Client   │ ─────────────► │           MainServer            │
│ (Gradio UI)│ ◄───────────── │  ┌───────────┐  ┌────────────┐  │
└────────────┘   events/      │  │  Image /  │  │ Evaluator  │  │
                 results      │  │  State    │  │  Agent     │  │
                               │  │  Engine   │  └────────────┘  │
                               │  └─────┬─────┘        ▲          │
                               │        │              │          │
                               │  Planner / Grounder /  │          │
                               │  Executor agents       │          │
                               │        │        Weaviate (tips /  │
                               └────────┼───────  trajectories) ───┘
                                        │ MCP (streamable HTTP)
                                        ▼
                          ┌─────────────────────────────┐
                          │   Env: ImageServer /         │
                          │        StateServer (MCP)     │
                          │   pyautogui / pywinauto       │
                          └─────────────────────────────┘
```

## Repository layout

```
Client/
  client.py         WebSocket client for talking to MainServer
  gradio_if.py       Gradio dashboard on top of the client

Env/
  ImageServer/       MCP server: pyautogui screen/mouse/keyboard control + screenshots
  StateServer/       MCP server: pywinauto app launch, UI actions, live UI-tree state

MainServer/
  Agents/
    Executor/        Executor agent (+ Planner and Grounder sub-agents) — image mode
    State_Executor/  Executor agent that acts on UI state trees — state mode
    Evaluator/        Scores completed runs and extracts reusable tips
    utils/           Model loading and prompt loading helpers
  Engines/            Image/State engine implementations wiring agents together (engine_base.py is the shared abstract engine)
  Prompts/            System prompts for planner, executor, state_executor, evaluator
  utils/              Weaviate-backed tip/trajectory memory managers, embeddings, message parsing
  sock_server.py      WebSocket entry point / router
  docker-compose.yml Weaviate + Ollama (+ optional local llama.cpp vision server)
  Dockerfile.llama    Builds a CUDA llama.cpp server for local vision models
```

## Key technologies

- [pydantic-ai](https://ai.pydantic.dev/) for agent definitions, tool calling, and MCP integration
- [MCP](https://modelcontextprotocol.io/) (streamable HTTP) to expose computer-control tools to agents
- [Weaviate](https://weaviate.io/) (with `text2vec-ollama`) for per-client, tenant-isolated long-term memory of tips/trajectories
- [aiohttp](https://docs.aiohttp.org/) WebSockets for client ↔ MainServer communication
- [Gradio](https://www.gradio.dev/) for the client-side control dashboard
- [pyautogui](https://pyautogui.readthedocs.io/) and [pywinauto](https://pywinauto.readthedocs.io/) for the two environment backends
- [Logfire](https://logfire.pydantic.dev/) for agent/run observability
- Optional local vision model serving via a custom [llama.cpp](https://github.com/ggerganov/llama.cpp) build (`Dockerfile.llama`), or hosted models via [OpenRouter](https://openrouter.ai/)

## Setup

### 1. Prerequisites

- Python 3.10+
- Docker (for Weaviate, Ollama, and optionally the local vision model server)
- On Windows, for state-based control: the target apps must be automatable via `pywinauto`

### 2. Start the infrastructure

```bash
cd MainServer
docker compose up -d weaviate ollama
# optionally, for a local vision/grounding model:
docker compose --profile local-vision up -d llama-server
```

### 3. Configure environment variables

Each component loads its own `.env` (or `config.env`, for `MainServer`). Based on the code, the following variables are used:

**MainServer (`config.env`)**
| Variable | Description |
|---|---|
| `SERVER_TYPE` | `image` or `state` — selects which engine (and MCP environment) to use |
| `PORT` | Port for the MainServer WebSocket app |
| `ROUTING_DB` | Path to the SQLite DB used to route clients to their configured MCP server |
| `API_ENDPOINT` | Ollama endpoint used for Weaviate's `text2vec-ollama` embeddings |
| `EMBEDDING_MODEL` | Embedding model name served by Ollama |
| `TIP_NUM`, `TIP_THRESHOLD`, `CONSOLIDATE_THRESHOLD` | Image-engine memory tuning (how many tips to retrieve, similarity thresholds) |
| `TRAJECTORY_NUM`, `TRAJECTORY_THRESHOLD` | State-engine memory tuning for past trajectories |
| `GROUNDER_SOURCE` | `local` or remote — controls grounder output parsing/order |
| `PROVIDER_KEY` | API key for OpenRouter-hosted models |
| `REASONING` | Reasoning effort passed to OpenRouter-compatible models when enabled |

**Per-agent model config** (`{AGENT}_SOURCE`, `{AGENT}_MODEL`, `{AGENT}_SETTINGS`, for `AGENT` in `PLANNER`, `GROUNDER`, `EXECUTOR`, `STATE_EXECUTOR`, `EVALUATOR`):
| Variable | Description |
|---|---|
| `{AGENT}_SOURCE` | `local` (OpenAI-compatible local endpoint) or `openrouter` |
| `{AGENT}_MODEL` | Model name/URL/slug for that agent |
| `{AGENT}_SETTINGS` | `"True"` to enable OpenRouter reasoning-effort settings |

**Env servers (`.env` in `Env/ImageServer` / `Env/StateServer`)**
- Any secrets you want available to `write_secret` / `add_secret` in `ImageServer`.

### 4. Run an environment server

```bash
# Vision-based control
cd Env/ImageServer
python server.py     # serves MCP over streamable-http

# OR accessibility/state-based control (Windows only)
cd Env/StateServer
python server.py
```

### 5. Run the MainServer

```bash
cd MainServer
python -m sock_server
```

### 6. Run the client

```bash
cd Client
python -m gradio_if
```

Then, in the Gradio UI:
1. **Connect** to the MainServer WebSocket URL (e.g. `http://localhost:8090/ws`).
2. **Identify Client** with a client ID (used for per-client memory tenancy).
3. **Set Server** to the MCP environment server URL (e.g. `http://localhost:8000/mcp`).
4. Enter a natural-language **Task** and click **Run Task** to watch live agent events and see the final result, stats, and execution history.

## Notes

- The project has no license or package manifest at the time of writing — dependencies must be installed manually based on the imports (`pydantic-ai`, `aiohttp`, `aiosqlite`, `weaviate-client`, `python-dotenv`, `mcp`, `pyautogui`, `pywinauto`, `dictdiffer`, `gradio`, `logfire`, `Pillow`, and, on Windows, `pywin32`).
- `StateServer` relies on Windows UI Automation (`pywinauto`) and is Windows-specific; `ImageServer` is cross-platform (with OS-specific cursor rendering for screenshots).
