# Project Architecture Blueprint

**Repository:** `openspec-customer-support-voice-agent-with-A2A-MCP-ADK`  
**Generated:** 2026-11-30  
**Methodology:** [`github/awesome-copilot/architecture-blueprint-generator`](https://www.skills.sh/github/awesome-copilot/architecture-blueprint-generator)  
**Configuration:** `PROJECT_TYPE=Auto-detect` (Python 3.12 + Node.js 22 + Vanilla HTML/CSS/JS), `ARCHITECTURE_PATTERN=Auto-detect` (Hybrid Modular Monolith + A2A/MCP Microservice Cascade), `DIAGRAM_TYPE=C4/Flow/ER/Component (Mermaid)`, `DETAIL_LEVEL=Comprehensive`

---

## 1. Architecture Detection and Analysis

### Detected Technology Stack

| Layer | Technology & Version Bounds | Source of Truth |
| :--- | :--- | :--- |
| **Runtime & Packaging** | Python `3.12`, deterministic lockfile (`constraints.txt`), `pytest>=9.0.0,<10`, `pytest-asyncio>=1.4.0,<2` | [Dockerfile](../Dockerfile), [requirements.txt](../requirements.txt), [constraints.txt](../constraints.txt) |
| **Web, Voice & RPC Servers** | FastAPI `>=0.115.0`, Uvicorn `>=0.32.0`, Pydantic `>=2.0.0`, `aiohttp>=3.9.0` | [web.py](../src/api/web.py), [router.py](../src/voice/router.py), [server.py](../src/a2a/server.py) |
| **Agent Orchestration & AI** | Google ADK (`google-adk>=2.15.0,<3`), Google GenAI SDK (`google-genai>=2.34.0,<3`) — Support/Judge LLM `gemini-3.8-flash`, Live STT `gemini-3.1-flash-live-preview`, TTS `gemini-3.8-flash-tts` (`Kore`) | [web.py](../src/api/web.py#L40), [judge_agent.py](../src/agents/judge_agent.py#L14), [stt.py](../src/voice/stt.py#L20), [tts.py](../src/voice/tts.py#L16-L18) |
| **Tooling Protocol (MCP)** | `@toolbox-sdk/server@1.5.0` on Node `22-bookworm-slim` + Python `toolbox-core>=1.4.0,<2` | [compose.yaml](../compose.yaml#L20-L37), [Dockerfile.toolbox](../Dockerfile.toolbox), [tools.yaml](../mcp_toolbox/tools.yaml) |
| **Agent-to-Agent (A2A)** | Custom FastAPI JSON-RPC 2.0 + SSE protocol (`/.well-known/agent.json`, `/rpc`) | [server.py](../src/a2a/server.py), [client.py](../src/a2a/client.py), [types.py](../src/a2a/types.py) |
| **Database & Memory** | PostgreSQL `16` (local Podman) / Neon Postgres (Railway) via `psycopg2-binary>=2.9.11` & MCP Toolbox; Hosted Mem0 (`mem0ai>=2.2.0,<3`) | [seed.sql](../mcp_toolbox/seed.sql), [greet.py](../src/core/greet.py), [memory.py](../src/core/memory.py) |
| **Observability** | OpenTelemetry SDK `1.42.1` + OTLP/HTTP exporter + `openinference-instrumentation-google-genai>=1.5.0,<2` → Arize Phoenix `version-22.0.1` | [telemetry.py](../src/core/telemetry.py), [compose.yaml](../compose.yaml#L154-L161) |
| **Frontend UI** | Zero-build static HTML/CSS/Vanilla JS (`index.html`, `architecture.html`, `architecture.svg`, `theme.css`, `src/voice/ui.js`) | [index.html](../src/static/index.html), [ui.js](../src/voice/ui.js) |
| **Orchestration & IaC** | Local Podman Compose (`compose.yaml`, `run.sh`); Cloud Railway (`railway-sdk` in `.railway/railway.py`); GitHub Actions CI | [compose.yaml](../compose.yaml), [run.sh](../run.sh), [railway.py](../.railway/railway.py), [ci.yml](../.github/workflows/ci.yml) |

### Detected Architectural Patterns

1. **Multi-Service Cascade (Microservices + Pipes-and-Filters):** Every customer turn flows through a strict ordered pipeline — `STT (optional) → Layer 1 Sanitizer & Blocker → Layer 2 A2A Security & Topic Judge → ADK Support Agent (MCP Toolbox + Mem0) → Layer 3 A2A Data Masker → TTS (optional)`.
2. **Modular Domain Packaging with Dependency Inversion:** `src/` separates transport/UI (`api`, `voice`), agentic orchestration (`agents`), protocol infrastructure (`a2a`), domain services (`core`), and deterministic security controls (`security`). Higher-level orchestrators inject callbacks into lower-level modules (`make_voice_router`, `create_judge_server`, `create_mask_server`).
3. **Read-Confirm-Audit (Command/Audit Separation):** Direct writes to core order tables (`update-order-status`) are hard-blocked at the ADK `before_tool_callback` boundary; all shopper mutations are recorded as immutable intent records in `actions_log`.
4. **Spec-Driven Architecture Governance (OpenSpec):** 8 canonical capability specs under `openspec/specs/` and archived change proposals enforce architectural contracts via automated pytest invariants.

---

## 2. Architectural Overview

The system implements a **security-hardened, voice-and-text customer support agent** built around Google ADK, MCP Toolbox, and custom A2A JSON-RPC guardrails without requiring GCP DLP or Model Armor dependencies.

### Guiding Principles Evident in Code
- **Defense-in-Depth & Zero-Trust Identity:** Shopper identity (`user_id` = authenticated email) is never trusted from LLM tool arguments. `make_memory_search_tool(user_id)` hides `user_id` from the model schema, `_enforce_tenant_tool_callback` overwrites identity arguments and fails closed if session identity is missing, and SQL queries bind `WHERE order_id = $1 AND customer_email = $2`.
- **No-Cloud-Vendor Lock-In for Security & Local Runs:** All three security layers run locally or via Gemini API only (`sanitizer.py`, `blocker.py`, `masker.py`, `judge_agent.py`), with forbidden-package tests preventing `google-cloud-dlp`, `google-cloud-secret-manager`, `google-auth`, `arize-phoenix`, and `requests` from creeping into `requirements.txt`.
- **Single-Image, Multi-Topology Portability:** One Python container image (`Dockerfile`) powers `web`, `cli`, and `a2a` locally (combined Judge + Masker threads in one container) and splits into `web-voice-app`, `a2a-judge` (`A2A_ONLY=judge`), and `a2a-masker` (`A2A_ONLY=masker`) on Railway.
- **Lazy Initialization & Graceful Degradation:** Database tools, Mem0 client, OTel tracer, and Phoenix project IDs initialize lazily on first call so module imports and unit tests never require live services or API keys; unreachable A2A Masker degrades to local regex masking (`mask_sensitive_data`), and unreachable Phoenix degrades to a `/projects` fallback link with a 30-second cooldown.

### Architectural Boundaries & Enforcement
- **Public vs. Private Service Boundary:** Only `web` (`:8000`) and optional Phoenix (`:6006`) are user-facing. MCP Toolbox, A2A Judge, A2A Masker, and Postgres remain internal on the Compose network or `*.railway.internal`.
- **LLM Tool Boundary:** Enforced deterministically by `_enforce_tenant_tool_callback` ([web.py](../src/api/web.py#L248-L294)) and closure-bound `make_memory_search_tool` ([memory.py](../src/core/memory.py#L59-L68)).
- **Untrusted Data Framing:** Judge inputs are wrapped in `<user_input>...</user_input>` ([judge_agent.py](../src/agents/judge_agent.py#L66-L68)) and Mem0 results in `<saved_preferences>...</saved_preferences>` with an `untrusted_note` ([memory.py](../src/core/memory.py#L48-L56)).

---

## 3. Architecture Visualization

### 3.1 Level 1 — System Context (C4 Context View)

```mermaid
flowchart LR
    Shopper["Shopper (Browser UI: Text & Voice)"]
    Operator["Support Operator (Terminal CLI)"]

    subgraph Platform["Customer Support Voice Agent Platform"]
        CoreSys["Web, Voice & CLI Cascade\n(FastAPI + Google ADK + A2A + MCP)"]
    end

    Gemini["Google Gemini API\n(Support LLM, Judge LLM, Live STT, TTS)"]
    Mem0["Mem0 Cloud API\n(Per-Shopper Long-Term Memory)"]
    PG["PostgreSQL\n(Local Podman PG 16 or Neon Cloud)"]
    Phoenix["Arize Phoenix v22.0.1\n(OTLP Traces & Observability UI)"]

    Shopper -- "HTTPS / NDJSON Stream / WebSocket PCM" --> CoreSys
    Operator -- "Interactive stdin/stdout" --> CoreSys
    CoreSys -- "GenAI SDK / Live WebSocket" --> Gemini
    CoreSys -- "REST (search / add by user_id)" --> Mem0
    CoreSys -- "MCP tools/call & psycopg2 Auth" --> PG
    CoreSys -- "OTLP/HTTP (/v1/traces) & /v1/projects" --> Phoenix
    Shopper -. "Deep-link Trace Inspection" .-> Phoenix
```

### 3.2 Level 2 — Container & Service Architecture (C4 Container View)

```mermaid
flowchart TB
    Browser["Browser Client\n(index.html, ui.js, architecture.html)"]
    CLI["CLI Container / Host\n(python -m src.api.cli)"]

    subgraph AppNet["Application & Private Service Network"]
        Web["web / web-voice-app\n(FastAPI + Uvicorn :8000)\nREST + NDJSON + /voice/ws"]
        Judge["A2A Security Judge\n(FastAPI :10002)\n/.well-known/agent.json & /rpc"]
        Masker["A2A Data Masker\n(FastAPI :10003)\n/.well-known/agent.json & /rpc"]
        Toolbox["mcp-toolbox\n(@toolbox-sdk/server@1.5.0 :5000)\nYAML SQL Tool Catalog"]
        DB["PostgreSQL\n(Local PG 16 :5432 / Neon Pooled TLS)"]
        Phoenix["phoenix\n(arizephoenix/phoenix:version-22.0.1 :6006)\nSQLite /mnt/data"]
    end

    Gemini["Google Gemini API\n(gemini-3.8-flash, 3.1-flash-live-preview, 3.8-flash-tts)"]
    Mem0["Mem0 Cloud API"]

    Browser -- "HTTP POST /api/* & WS /voice/ws" --> Web
    CLI -- "JSON-RPC 2.0" --> Judge
    CLI -- "JSON-RPC 2.0" --> Masker
    CLI -- "MCP HTTP" --> Toolbox
    CLI -- "psycopg2 Auth & History" --> DB

    Web -- "JSON-RPC 2.0 (/rpc tasks/send)" --> Judge
    Web -- "JSON-RPC 2.0 (/rpc tasks/send)" --> Masker
    Web -- "MCP HTTP (toolbox-core)" --> Toolbox
    Web -- "psycopg2 Auth (/api/login)" --> DB
    Web -- "ADK LLM, Live STT, TTS" --> Gemini
    Web -- "search_memory / save_memory" --> Mem0
    Web -- "OTLP/HTTP (/v1/traces)" --> Phoenix

    Judge -- "ADK Classifier LLM" --> Gemini
    Toolbox -- "Parameterized SQL" --> DB
```

### 3.3 Level 3 — Internal Component & Layer Dependencies (`src/` Import DAG)

```mermaid
flowchart TD
    subgraph Channels["Presentation & Channel Layer"]
        WebPy["src/api/web.py\n(FastAPI App, text_pipeline, Tenant Callback)"]
        CliPy["src/api/cli.py\n(Terminal Channel, run_turn)"]
        Static["src/static/* & src/voice/ui.js\n(Chat UI, PTT AudioWorklet, Architecture View)"]
    end

    subgraph VoiceLayer["Voice Engine Layer (DI-Decoupled)"]
        VRouter["src/voice/router.py\n(make_voice_router, /voice/ws)"]
        VSTT["src/voice/stt.py\n(LiveUtterance, VAD & Flush)"]
        VTTS["src/voice/tts.py\n(synthesize_stream, split_sentences)"]
        VCost["src/voice/cost.py\n(Token & USD Estimator)"]
    end

    subgraph A2ALayer["A2A Microservice & Agent Layer"]
        RunSrv["src/a2a/run_servers.py\n(Dual-thread or A2A_ONLY Bootstrap)"]
        Factories["src/a2a/factories.py\n(create_judge_server, create_mask_server)"]
        A2ASrv["src/a2a/server.py + task_manager.py\n(A2AServer, InMemoryTaskManager)"]
        A2ACli["src/a2a/client.py\n(call_a2a_agent, aiohttp Pool)"]
        A2ATypes["src/a2a/types.py + utils.py\n(JSON-RPC 2.0 Pydantic Models)"]
        JudgeAg["src/agents/judge_agent.py\n(ADK Classifier + Local Blocker)"]
        MaskAg["src/agents/mask_agent.py\n(Local Regex Wrapper)"]
    end

    subgraph CoreLayer["Core Domain & Infrastructure Layer"]
        Greet["src/core/greet.py\n(authenticate_user, greet_user, get_user_actions)"]
        Memory["src/core/memory.py\n(make_memory_search_tool, save_memory)"]
        Prompts["src/core/prompts.py\n(SQL_PROMPT_INSTRUCTION)"]
        Telemetry["src/core/telemetry.py\n(init_telemetry, get_tracer, ATTR)"]
    end

    subgraph SecLayer["Security Guardrails Layer (Zero Cloud SDK)"]
        Sanitizer["src/security/sanitizer.py\n(300-char Whitelist)"]
        Blocker["src/security/blocker.py\n(SecurityBlocker, parse_judge_verdict)"]
        Masker["src/security/masker.py\n(16-Category PII Redactor)"]
    end

    Static --> WebPy
    WebPy -- "DI: runners, pipeline, record, trace_url, mask" --> VRouter
    CliPy -. "Lateral Import (Channel Parity)" .-> WebPy
    WebPy --> A2ACli
    CliPy --> A2ACli
    WebPy --> CoreLayer
    CliPy --> CoreLayer
    WebPy --> SecLayer
    CliPy --> SecLayer

    VRouter --> VSTT
    VRouter --> VTTS
    VRouter --> VCost
    VRouter --> Telemetry
    VSTT --> Telemetry
    VTTS --> Telemetry

    RunSrv --> Factories
    RunSrv --> JudgeAg
    RunSrv --> MaskAg
    Factories --> A2ASrv
    Factories --> A2ATypes
    A2ASrv --> A2ATypes
    JudgeAg --> Blocker
    MaskAg --> Masker
```

### 3.4 Level 4 — End-to-End Turn Data Flow & Security Cascade

```mermaid
sequenceDiagram
    autonumber
    actor Shopper as Shopper (Browser)
    participant Voice as Voice Router (/voice/ws)
    participant STT as Gemini Live STT
    participant L1 as Layer 1: Sanitizer & Blocker
    participant L2 as Layer 2: A2A Judge (:10002)
    participant Agent as ADK LlmAgent + Tenant Callback
    participant MCP as MCP Toolbox (:5000) & PG
    participant Mem0 as Mem0 Cloud
    participant L3 as Layer 3: A2A Masker (:10003)
    participant TTS as Gemini TTS (24 kHz PCM)
    participant Phx as Arize Phoenix (:6006)

    alt Voice Channel
        Shopper->>Voice: 16 kHz PCM frames (PTT or VAD)
        Voice->>STT: Stream audio chunks
        STT-->>Voice: Transcript (after 0 ms PTT / 400 ms Quick / 1500 ms Explain)
    else Text Channel
        Shopper->>L1: POST /api/chat or /api/chat/stream
    end

    Voice->>Phx: Open root turn span + resolve_trace_url()
    L1->>L1: sanitize_input() (<=300 chars) + evaluate_prompt(raw & clean)

    alt L1 Rejects (Unsafe Pattern or Invalid Length)
        L1-->>Shopper: Blocked response (no LLM call)
    else L1 Passes
        L1->>L2: JSON-RPC tasks/send (raw input)
        L2-->>L1: ALLOW | OFF_TOPIC | BLOCKED
        alt BLOCKED or OFF_TOPIC
            L2-->>Shopper: Security block or OFF_TOPIC_REDIRECT
        else ALLOW
            L1->>Agent: runner.run_async(clean_text, session_id)
            opt Order Lookup or Action Intent
                Agent->>Agent: before_tool_callback: inject user_id, block update-order-status
                Agent->>MCP: get-order-status / find-customer-orders / action-log
                MCP-->>Agent: Tenant-scoped rows or audit log ID
            end
            opt Past Preferences Requested
                Agent->>Mem0: search_memory(query) [closure-bound user_id]
                Mem0-->>Agent: saved_preferences block + untrusted_note
            end
            Agent-->>L3: Assistant reply (or finished sentence in Voice Explain)
            L3->>L3: mask_sensitive_data() across 16 PII types (local fallback on error)
            L3-->>Shopper: Masked text response
            opt Voice Channel
                L3->>TTS: Synthesize masked sentence(s)
                TTS-->>Shopper: Stream 24 kHz PCM audio + cost telemetry
            end
            Voice->>Phx: BatchSpanProcessor exports spans (/v1/traces)
        end
    end

    Note over Shopper,Mem0: On /api/logout or /api/page-leave (after 3s grace), buffered transcript flushes once to Mem0.add()
```

---

## 4. Core Architectural Components

### 4.1 Web & CLI Channel Orchestrators (`src/api/`)
- **Purpose & Responsibility:** Authenticate shoppers, manage in-memory ADK `Runner` and transcript lifecycles, run the unified security-and-agent cascade, and stream structured inspector events (`stage`, `step`, `llm`, `tool_call`, `tool_result`, `delta`, `trace`, `final`).
- **Internal Structure:**
  - [web.py](../src/api/web.py): `ServiceSettings` dataclass, `resolve_service_settings()`, `demo_pipeline_kwargs()`, `get_database_tools()`, `_enforce_tenant_tool_callback()`, `text_pipeline()` async generator, session epoch/grace-period flush (`_flush_shopper`, `_flush_after_leave`), Phoenix project lookup (`resolve_trace_url`), and FastAPI routes (`/api/login`, `/api/session`, `/api/page-leave`, `/api/logout`, `/api/guardrails`, `/api/chat`, `/api/chat/stream`, `/`, `/theme.css`, `/architecture`, `/architecture.svg`).
  - [cli.py](../src/api/cli.py): Terminal channel enforcing the exact same L1→L2→ADK→L3 cascade (`validate_input`, `run_turn`, `_mask_response`) with FIFO per-tool-name argument tracing.
- **Interaction Patterns:** Calls A2A services via `call_a2a_agent()`, loads MCP tools lazily via `ToolboxSyncClient`, injects runtime callbacks into `make_voice_router()`, and flushes transcripts to `save_memory()` on session end.
- **Evolution Patterns:** New channels (e.g., Slack, Twilio) can wrap `text_pipeline()` without duplicating guardrails; new per-turn flags extend `demo_pipeline_kwargs()`.

### 4.2 Cascade Voice Engine (`src/voice/`)
- **Purpose & Responsibility:** Full-duplex browser voice channel over WebSocket (`/voice/ws`): 16 kHz PCM ingress → Gemini Live STT → injected `text_pipeline` → sentence-level A2A masking → Gemini TTS 24 kHz PCM egress, plus real-time barge-in and per-stage USD cost accounting.
- **Internal Structure:**
  - [router.py](../src/voice/router.py): `make_voice_router()` factory, `Quick` (`400 ms`) vs. `Explain` (`1500 ms`) settle timers, Push-to-Talk immediate commit (`0 ms`), clause/sentence splitter (`_take_complete`), and cached off-topic redirect PCM (`_REDIRECT_PCM_CACHE`).
  - [stt.py](../src/voice/stt.py): `LiveUtterance` managing persistent `gemini-3.1-flash-live-preview` sessions, peak-amplitude speech detection (`_SPEECH_PEAK_THRESHOLD = 200`), 1.0 s trailing silence padding for Live VAD, and VTT/timecode stripping.
  - [tts.py](../src/voice/tts.py): `synthesize_stream()` calling `gemini-3.8-flash-tts` (`Kore`, 24 kHz PCM) with `split_sentences()`.
  - [cost.py](../src/voice/cost.py): Env-overridable token pricing (`VOICE_PRICE_*`) and fallback audio token estimation (`25 tokens/sec`).
  - [ui.js](../src/voice/ui.js): Browser mic capture, PTT tail timer (`1000 ms`), Web Audio playback queue, and barge-in interruption.
- **Interaction Patterns:** Pure dependency injection — receives `runners`, `pipeline`, `record`, `trace_url`, `mask_enabled`, and `mask_text` from `web.py`.
- **Evolution Patterns:** Swap STT/TTS models via `VOICE_STT_LIVE_MODEL`, `VOICE_TTS_MODEL`, `VOICE_TTS_VOICE`, and `VOICE_PRICE_*` env vars without code changes.

### 4.3 A2A Microservices & Specialist Agents (`src/a2a/`, `src/agents/`)
- **Purpose & Responsibility:** Isolate security threat classification (`security-judge`) and PII redaction (`data-masker`) behind a standard Agent-to-Agent discovery + JSON-RPC 2.0 HTTP/SSE boundary.
- **Internal Structure:**
  - [types.py](../src/a2a/types.py) & [utils.py](../src/a2a/utils.py): Pydantic models (`AgentCard`, `Task`, `TaskState`, `SendTaskRequest`, `SendTaskStreamingRequest`, `JSONRPCResponse`).
  - [task_manager.py](../src/a2a/task_manager.py): `InMemoryTaskManager` (thread/async-safe with `asyncio.Lock` and bounded FIFO eviction at `max_tasks = 1000`), `_AgentTaskManager`, `JudgeTaskManager`, `MaskTaskManager`.
  - [server.py](../src/a2a/server.py): `A2AServer` serving `GET /.well-known/agent.json` and `POST /rpc` (`tasks/send`, `tasks/sendSubscribe`, `tasks/get`, `tasks/cancel`, `tasks/pushNotification/set|get`) with CORS (`allow_credentials=False`).
  - [factories.py](../src/a2a/factories.py) & [run_servers.py](../src/a2a/run_servers.py): Supports both combined dual-thread local startup and single-role `A2A_ONLY=judge|masker` Railway deployment.
  - [client.py](../src/a2a/client.py): Event-loop-aware `aiohttp.ClientSession` pool (`DEFAULT_A2A_TIMEOUT_SECONDS = 15.0`) supporting sync (`tasks/send`) and SSE (`tasks/sendSubscribe`).
  - [judge_agent.py](../src/agents/judge_agent.py): Short-circuits via `evaluate_prompt()`, otherwise runs an isolated per-request ADK `LlmAgent` session (deleted in `finally`) emitting a strict single token (`BLOCKED > OFF_TOPIC > ALLOW`).
  - [mask_agent.py](../src/agents/mask_agent.py): Pure deterministic wrapper around `mask_sensitive_data()` (zero LLM / zero cloud SDK).
- **Evolution Patterns:** Additional A2A specialist agents (e.g., Refund Policy Agent, Escalation Agent) can reuse `A2AServer` + `_AgentTaskManager` by adding a new factory function and `A2A_ONLY` role.

### 4.4 Security Guardrails (`src/security/`)
- **Purpose & Responsibility:** Deterministic, zero-cloud-dependency input validation, attack pattern detection, verdict parsing, and 16-category PII redaction.
- **Internal Structure:**
  - [sanitizer.py](../src/security/sanitizer.py): `MAX_INPUT_LENGTH = 300`, character whitelist (`[a-zA-Z0-9 .,!?'-]`).
  - [blocker.py](../src/security/blocker.py): `SecurityBlocker` inspecting both raw and URL-decoded queries for SQLi, XSS, NoSQL, command injection, and prompt injection while whitelisting natural English phrases (`_ENGLISH_SELECT`, `_ENGLISH_DROP`); also exports `parse_judge_verdict()` and `OFF_TOPIC_REDIRECT`.
  - [masker.py](../src/security/masker.py): Character-span redaction across 16 `PII_INFO_TYPES` (email, phone, credit card, SSN, person name with domain stop-word filtering, IP, DOB, street address, password, URL, age, VIN, IBAN, MAC, EIN, coordinates).

### 4.5 Core Domain & Infrastructure (`src/core/`)
- **Purpose & Responsibility:** Shopper authentication & action history ([greet.py](../src/core/greet.py)), scoped Mem0 memory recall/save ([memory.py](../src/core/memory.py)), agent policy prompt ([prompts.py](../src/core/prompts.py)), and opt-in OpenTelemetry/OpenInference tracing ([telemetry.py](../src/core/telemetry.py)).

### 4.6 MCP Toolbox & Database Catalog (`mcp_toolbox/`, `scripts/`)
- **Purpose & Responsibility:** Declarative SQL-to-MCP bridge exposing `cs_agent_tools` (`get-order-status`, `find-customer-orders`, `update-order-status`, `action-log`) over HTTP.
- **Internal Structure:** [tools.yaml](../mcp_toolbox/tools.yaml) (host defaults), `.run/tools.yaml` (generated by [run.sh](../run.sh#L90-L186) for Podman DNS `postgres`), and [start-toolbox.mjs](../scripts/start-toolbox.mjs) (parses Railway/Neon `DATABASE_URL` + SSL `queryParams` into `/tmp/tools.yaml`).

---

## 5. Architectural Layers and Dependencies

| Layer | Modules | Allowed Dependencies |
| :--- | :--- | :--- |
| **L4 — Entrypoints & UI** | `src/api/web.py`, `src/api/cli.py`, `src/static/*`, `src/voice/ui.js` | `voice`, `a2a.client`, `core`, `security` |
| **L3 — Protocol & Voice Adapters** | `src/voice/*`, `src/a2a/*`, `src/agents/*` | `core.telemetry`, `security` (agents only), `a2a.types/utils` |
| **L2 — Core Domain Services** | `src/core/*` (`greet`, `memory`, `prompts`, `telemetry`) | External SDKs (`psycopg2`, `mem0`, `opentelemetry`), stdlib only |
| **L1 — Pure Guardrails & Schemas** | `src/security/*`, `src/a2a/types.py` | Python stdlib + `pydantic` only |

### Dependency Analysis Findings
- **Circular Dependencies:** **None** (verified via AST import scan across all 22 Python modules in `src/`).
- **Clean Inversion Points:**
  - `src.voice.router` never imports `src.api.web`, `src.security`, or `src.a2a`; all dependencies are injected into `make_voice_router(...)`.
  - `src.a2a.factories` / `server` / `task_manager` never import `src.agents.*`; `src.a2a.run_servers` wires agent callables at startup.
- **Noted Layer Coupling (Technical Debt Candidate):**
  - `src/api/cli.py` ([cli.py](../src/api/cli.py#L23-L29)) imports `AGENT_MODEL`, `_enforce_tenant_tool_callback`, `get_database_tools`, `mask_enabled`, and `resolve_service_settings` directly from `src/api/web.py`. Extracting these shared runtime helpers into a `src/core/runtime.py` or `src/core/tools.py` module would decouple the CLI from instantiating the FastAPI `app` object on import.

---

## 6. Data Architecture

### 6.1 Relational Schema (PostgreSQL)

```mermaid
erDiagram
    USERS ||--o{ CUSTOMER_ORDERS : "places (email -> customer_email)"
    USERS ||--o{ ACTIONS_LOG : "requests (email -> user_email)"

    USERS {
        serial user_id PK
        varchar email UK "NOT NULL"
        varchar full_name
        boolean is_premium_customer "DEFAULT FALSE"
        integer total_items_purchased "DEFAULT 0"
        varchar password "NOT NULL (demo plaintext)"
    }

    CUSTOMER_ORDERS {
        serial order_id PK
        varchar customer_email FK "NOT NULL, INDEXED"
        varchar delivery_address
        varchar status "CHECK: PROCESSING|SHIPPED|DELIVERED|CANCELLED|RETURNED"
        jsonb items "NOT NULL ([{product,qty,price}])"
        timestamptz order_date "DEFAULT NOW()"
        decimal total_amount "NUMERIC(10,2) NOT NULL"
    }

    ACTIONS_LOG {
        serial id PK
        timestamptz timestamp "DEFAULT NOW()"
        varchar user_email FK "NOT NULL"
        varchar action_type "VARCHAR(50) NOT NULL"
        jsonb parameters "NOT NULL (structured JSON object)"
    }
```

### 6.2 Multi-Store Data Access & Caching Patterns

| Store | Access Path | Scope / Tenant Key | Caching & Retention |
| :--- | :--- | :--- | :--- |
| **PostgreSQL (`users`, `actions_log`)** | Direct `psycopg2` parameterized queries in [greet.py](../src/core/greet.py) | `email` / `user_id` | Per-call connect/close; no connection pool |
| **PostgreSQL (`customer_orders`, `actions_log`)** | Parameterized SQL via MCP Toolbox (`@toolbox-sdk/server@1.5.0`) + `toolbox-core` | `customer_email` / `email` / `user_email` (forced by `_enforce_tenant_tool_callback`) | Toolset metadata cached once in `_database_tools` global |
| **Mem0 Cloud** | Lazy singleton `MemoryClient` in [memory.py](../src/core/memory.py) | `filters={"user_id": user_id}` / `user_id=user_id` | Session turns buffered in `_transcripts[user_id]` and flushed once on logout/page-leave |
| **ADK Sessions & Runners** | Process-local `InMemorySessionService` + `_runners[user_id]` | `session_{user_id}` | Cleared on `/api/logout` or 3 s after `/api/page-leave` (cancelled by `/api/session` on reload) |
| **A2A Tasks** | `InMemoryTaskManager` (`asyncio.Lock`) | `task_id` | Bounded FIFO ring (`max_tasks = 1000`) |
| **Voice Redirect PCM** | `_REDIRECT_PCM_CACHE` in [router.py](../src/voice/router.py#L29) | `(sample_rate, model, voice, text)` | Process-lifetime memoized audio for instant off-topic replies |
| **Phoenix SQLite** | `/mnt/data/phoenix.db` inside Phoenix container | OTel `trace_id` under `default` (`UHJvamVjdDox`) | Project ID cached in `_phoenix_project`; failure cooldown `30 s` |

---

## 7. Cross-Cutting Concerns Implementation

### Authentication & Authorization
- **AuthN:** Email/password verification against `users` in [greet.py](../src/core/greet.py#L44-L76), failing closed (`None` + warning log) on DB error. Web login registers an in-memory `_runners[email]` entry; unauthenticated `/api/chat`, `/api/chat/stream`, `/api/session`, and `/voice/ws` requests fail with HTTP `401` / WS error.
- **AuthZ & Multi-Tenant Isolation:**
  - `before_tool_callback=_enforce_tenant_tool_callback` ([web.py](../src/api/web.py#L248-L294)) reads `session.user_id`, fails closed if absent, overwrites all identity keys (`user_id`, `email`, `customer_email`, `user_email`), blocks `update-order-status`, and enforces `_ALLOWED_ACTION_TYPES` + JSON-object `parameters` on `action-log`.
  - `make_memory_search_tool(user_id)` strips `user_id` from the LLM-visible function signature altogether.

### Error Handling & Resilience
- **A2A Masker Fallback:** If the Masker A2A server is unreachable or returns empty text, both [web.py](../src/api/web.py#L420-L435) and [cli.py](../src/api/cli.py#L134-L157) automatically fall back to in-process `mask_sensitive_data()` so PII never leaks unmasked.
- **A2A Judge Fail-Closed:** If the Security Judge is unreachable, `text_pipeline` aborts the turn with a `502`/error event rather than bypassing security ([web.py](../src/api/web.py#L594-L597)).
- **Phoenix Non-Blocking Lookup & Cooldown:** `resolve_trace_url()` runs `_fetch_phoenix_project_id` in `asyncio.to_thread` with a `2 s` timeout and a `30 s` `_phoenix_failed_until` circuit breaker so an unreachable Phoenix instance never stalls chat or voice turns ([web.py](../src/api/web.py#L438-L500)).
- **Telemetry Safety:** `get_tracer()` catches initialization failures and falls back to `_NoopTracer` ([telemetry.py](../src/core/telemetry.py#L115-L134)).

### Logging & Monitoring
- **OpenTelemetry + OpenInference:** `init_telemetry()` configures `TracerProvider`, `BatchSpanProcessor(OTLPSpanExporter(endpoint=f"{export_url}/v1/traces", headers=...))`, and `GoogleGenAIInstrumentor().instrument(tracer_provider=provider)` ([telemetry.py](../src/core/telemetry.py#L69-L101)).
- **Span Hierarchy:** Root `agent.turn` or `voice.turn` (`CHAIN`) → `security.sanitize`, `security.blocker`, `security.a2a_judge`, `security.a2a_mask` (`GUARDRAIL`), `stt` / `tts` (`VOICE`), `tool.<name>` (`TOOL`), plus auto-instrumented GenAI LLM spans (`call_llm`).
- **Live Inspector UI:** Every turn streams real-time step/tool/LLM/trace events to the chat drawer (`index.html`) and synchronized architecture diagram (`architecture.html` + `BroadcastChannel`).

### Validation (3-Layer Guardrail Pipeline)
1. **Layer 1 (In-Process):** `sanitize_input()` (`<= 300` chars + character whitelist) + `evaluate_prompt()` checked on **both** raw and sanitized input (so stripping `%`, `<`, `/` cannot hide URL-encoded or XSS payloads).
2. **Layer 2 (A2A Security & Topic Judge):** `call_judge_agent()` runs local blocker short-circuit, then wraps input in `<user_input>` for Gemini single-token classification (`BLOCKED > OFF_TOPIC > ALLOW`).
3. **Layer 3 (A2A Data Masker):** Redacts 16 PII categories from assistant replies (and per-sentence in voice Explain mode before TTS).

### Configuration Management
- Single source of defaults via `.env` (loaded via `python-dotenv`, never committed) and environment overrides read via `_env_text()` / `_env_port()` in [web.py](../src/api/web.py#L81-L128) and [run_servers.py](../src/a2a/run_servers.py#L17-L59).
- Feature flags: `TELEMETRY`, `MASK`, `AGENT_RESPONSE_STREAM` (forced off while `MASK=true`), `PHOENIX_ENABLE_AUTH`, `A2A_ONLY`, `CS_SHOW_TOOL_CALLS`, plus runtime per-session guardrail overrides (`POST /api/guardrails`) and demo modes (`explain` vs. `quick`).

---

## 8. Service Communication Patterns

| Caller → Callee | Protocol & Format | Sync / Async | Discovery & Resilience |
| :--- | :--- | :--- | :--- |
| Browser → `web` | HTTP/1.1 JSON (`/api/login`, `/api/chat`, `/api/logout`, `/api/session`, `/api/page-leave`, `/api/guardrails`), NDJSON (`/api/chat/stream`), WebSocket (`/voice/ws` text JSON + binary PCM16) | Async streaming & bidirectional WS | Same-origin browser routes; `ws_send_lock` serializes concurrent frames; epoch token prevents stale page-leave races |
| `web` / `cli` → `a2a-judge` / `a2a-masker` | HTTP JSON-RPC 2.0 (`POST /rpc` `tasks/send`, optional SSE `tasks/sendSubscribe`) + `GET /.well-known/agent.json` | Async `aiohttp` (`15 s` timeout) | Env host/port (`A2A_JUDGE_HOST/PORT`, `A2A_MASK_HOST/PORT`); loop-bound `ClientSession` reuse; Masker falls back locally |
| `web` / `cli` → `mcp-toolbox` | MCP HTTP (`tools/call`) via `toolbox-core` (`ToolboxSyncClient`) | Sync tool invocation inside ADK | `TOOLBOX_URL` (`http://mcp-toolbox:5000` in Compose, `*.railway.internal` on Railway) |
| `web` → Gemini Live STT / TTS / LLM | HTTPS GenAI SDK + Gemini Live bidirectional WebSocket (`audio/pcm;rate=16000` in; 24 kHz PCM out) | Async streaming | `GOOGLE_API_KEY`; `GOOGLE_GENAI_USE_VERTEXAI` explicitly popped at startup ([web.py](../src/api/web.py#L48)) |
| `web` / `cli` → Mem0 Cloud | HTTPS REST via `mem0.MemoryClient` | Sync | `MEM0_API_KEY`; normalized dict/list parsing; errors caught on save |
| `web` / `cli` → Phoenix | OTLP/HTTP protobuf (`POST /v1/traces`) + REST (`GET /v1/projects`) | Background batch thread + `asyncio.to_thread` | Split internal `PHOENIX_URL` vs. browser `PHOENIX_PUBLIC_URL`; optional `Bearer PHOENIX_API_KEY`; 30 s fail cooldown |

---

## 9. Technology-Specific Architectural Patterns

### Python Architectural Patterns
- **Module-Scoped Lazy Singletons:** `_client` ([memory.py](../src/core/memory.py#L8-L18)), `_database_tools` ([web.py](../src/api/web.py#L175-L188)), `_tracer` ([telemetry.py](../src/core/telemetry.py#L104-L134)), and `@lru_cache(maxsize=1)` GenAI clients ([stt.py](../src/voice/stt.py#L49-L51), [tts.py](../src/voice/tts.py#L44-L46)) keep import-time side effects at zero.
- **Async Generator Event Streaming:** `text_pipeline()` ([web.py](../src/api/web.py#L503-L746)) is a single async generator consumed in three distinct ways: buffered JSON (`/api/chat`), NDJSON stream (`/api/chat/stream`), and concurrent TTS sentence pipeline (`/voice/ws`).
- **Frozen Dataclass Settings + Pydantic Models:** Immutable `ServiceSettings` for env config; Pydantic v2 models for HTTP payloads and A2A JSON-RPC validation.
- **Deterministic Dependency Locking:** Direct bounds in `requirements.txt` paired with universal Python 3.12 lockfile `constraints.txt` (generated via `uv pip compile --universal`) so CI, `.venv`, Podman, and Railway resolve identical versions.

### Node.js & Frontend Patterns
- **Runtime Config Adapter (`scripts/start-toolbox.mjs`):** Parses `DATABASE_URL` via Node's `URL` API and injects Neon SSL `queryParams` into `/tmp/tools.yaml` before spawning `@toolbox-sdk/server` with `--no-install`.
- **Zero-Build Browser Architecture (`src/static/`, `src/voice/ui.js`):** Plain ES/DOM scripts with `sessionStorage` epoch tracking (omitting passwords), `pagehide` beacon/fetch flush coordination, Web Audio API PCM playback, and `BroadcastChannel` sync between `/` and `/architecture`.

---

## 10. Implementation Patterns

- **Interface & Callback Inversion:** `AgentCall = Callable[[str], Awaitable[str]]` in [task_manager.py](../src/a2a/task_manager.py#L34) decouples A2A transport from agent implementations; `make_voice_router(...)` decouples WebSocket voice plumbing from FastAPI/ADK internals.
- **Closure-Bound Security Tooling:** `make_memory_search_tool(user_id)` binds tenant identity inside a Python closure while preserving `__name__ = "search_memory"` for ADK tool registration and tracing.
- **Session Epoch State Machine:** `_active_epoch` + `_leave_tasks` + `PAGE_LEAVE_GRACE_MS = 3000` ([web.py](../src/api/web.py#L300-L348)) differentiates a browser reload (`/api/page-leave` followed quickly by `/api/session`, cancelling flush) from an actual tab close (flushing Mem0 and deleting the ADK session exactly once).
- **Sentence-Level Streaming Masking:** In voice Explain mode, `router.py` accumulates streaming LLM text deltas until `_take_complete()` detects a sentence/clause boundary, masks each completed chunk via A2A Masker, and dispatches it to TTS immediately — cutting time-to-first-audio without ever speaking unmasked PII.

---

## 11. Testing Architecture

Configured via [pytest.ini](../pytest.ini) (`asyncio_mode = auto`, `addopts = -p no:phoenix`) and executed on every push/PR in [ci.yml](../.github/workflows/ci.yml).

| Test Suite | Files | Scope & Patterns |
| :--- | :--- | :--- |
| **Unit Tests** (`tests/unit/`) | `test_core.py`, `test_security.py`, `test_db_and_mcp.py`, `test_demo_mode.py`, `test_design_system_ui.py`, `test_session_refresh.py`, `test_voice.py` | Pure offline tests with `monkeypatch`/`MagicMock` doubles, unmocked OTel/OpenInference import verification, Node subprocess harnesses testing browser JS (`index.html`, `ui.js`), and static architectural compliance assertions on `requirements.txt`, `compose.yaml`, `Dockerfile`, `.railway/railway.py`, and `README.md`. |
| **Integration Tests** (`tests/integration/`) | `test_a2a.py`, `test_api_and_tenant.py`, `test_local_cascade.py` | ASGI `httpx`/`TestClient` tests of A2A JSON-RPC + SSE streaming + FIFO eviction, FastAPI login/chat/logout/tenant-callback enforcement, and live Postgres/Gemini checks that skip cleanly when env/services are absent. |
| **Security Evals** (`tests/evals/`) | `evaluator.py`, `test_security_eval.py`, `test_scenarios.json` (`61` malicious + `39` legitimate = `100` scenarios) | Regression gate running the full 100-query corpus through `sanitize_input()` + `evaluate_prompt()` on both raw and sanitized payloads to prevent injection bypasses or false positives on legitimate shopper queries. |

---

## 12. Deployment Architecture

```mermaid
flowchart LR
    subgraph Local["Local Environment (Podman Compose / ./run.sh)"]
        LBrowser["Host Browser\n127.0.0.1:8000 & :6006"]
        LWeb["web (:8000)"]
        LA2A["a2a (Single Process)\nJudge :10002 & Masker :10003"]
        LMCP["mcp-toolbox (:5000)\n.run/tools.yaml"]
        LPG["postgres:16 (:5432)\nVolume: cs_postgres_data"]
        LPhx["phoenix:version-22.0.1\n127.0.0.1:6006 (Auth OFF)"]

        LBrowser --> LWeb
        LBrowser --> LPhx
        LWeb --> LA2A
        LWeb --> LMCP
        LWeb --> LPG
        LWeb --> LPhx
        LMCP --> LPG
    end

    subgraph Cloud["Production Environment (Railway + Neon)"]
        CUser["Public HTTPS\nweb-voice-app.up.railway.app"]
        CWeb["web-voice-app\n(Public :$PORT)"]
        CJudge["a2a-judge (Private)\nA2A_ONLY=judge :10002"]
        CMask["a2a-masker (Private)\nA2A_ONLY=masker :10003"]
        CMCP["mcp-toolbox (Private)\nDockerfile.toolbox + start-toolbox.mjs"]
        CPhx["phoenix:version-22.0.1\nPublic UI (Auth ON + PHOENIX_SECRET)"]
        Neon["Neon Managed Postgres\nPooled DATABASE_URL (sslmode=require)"]

        CUser --> CWeb
        CUser --> CPhx
        CWeb -- "*.railway.internal" --> CJudge
        CWeb -- "*.railway.internal" --> CMask
        CWeb -- "*.railway.internal" --> CMCP
        CWeb -- "Private OTLP + Bearer Key" --> CPhx
        CWeb -- "TLS Pooled" --> Neon
        CMCP -- "TLS Pooled + queryParams" --> Neon
    end
```

### Environment-Specific Adaptations
- **macOS Port 5000 Workaround ([run.sh](../run.sh#L57-L76)):** When macOS Control Center occupies host port `5000`, `./run.sh` generates `compose.runtime.yaml` omitting the host port publish so `mcp-toolbox` remains reachable on the Compose network at `http://mcp-toolbox:5000`.
- **Podman VM Memory Sizing:** Running all 5 local containers (including `mcp-toolbox` under QEMU x86_64 emulation and Phoenix `version-22.0.1` at ~500 MB RSS) requires a **>= 4 GiB** Podman machine VM (`podman machine set --memory 4096`) to avoid OOM kills (Exit 137) on `phoenix-1`.
- **Railway Service Isolation ([railway.py](../.railway/railway.py)):** Splits `a2a` into dedicated private services via `A2A_ONLY`, preserves secrets with `preserve()`, enables `PHOENIX_ENABLE_AUTH=true` with `PHOENIX_SECRET` + `PHOENIX_API_KEY`, and sets explicit healthchecks (`/` or `/.well-known/agent.json`) on all 5 services.

---

## 13. Extension and Evolution Patterns

- **Adding a New MCP Database Tool:**
  1. Add a parameterized SQL tool to [tools.yaml](../mcp_toolbox/tools.yaml) **and** mirror it in [run.sh](../run.sh#L90-L186) (`gen_config_files`) under `toolsets.cs_agent_tools`.
  2. Register its tenant identity parameter in `_TOOL_IDENTITY_ARG` ([web.py](../src/api/web.py#L60-L65)) so `_enforce_tenant_tool_callback` enforces session identity automatically.
  3. Document usage boundaries in [prompts.py](../src/core/prompts.py) and add tenant-isolation tests in `tests/integration/test_api_and_tenant.py`.
- **Adding a New A2A Specialist Agent:**
  1. Implement `async def call_<role>_agent(query: str) -> str` in `src/agents/<role>_agent.py`.
  2. Add a `create_<role>_server()` factory in `src/a2a/factories.py` and wire an optional `A2A_ONLY=<role>` branch in `src/a2a/run_servers.py`.
  3. Add host/port fields to `ServiceSettings` in `src/api/web.py` and declare the private service in `.railway/railway.py`.
- **Adding a New PII Category or Injection Pattern:**
  - Append patterns to `SecurityBlocker.dangerous_patterns` ([blocker.py](../src/security/blocker.py)) or `PII_INFO_TYPES` + regex rules ([masker.py](../src/security/masker.py)), and add positive + negative regression cases to `tests/evals/test_scenarios.json` / `tests/unit/test_security.py`.
- **Updating Dependencies Safely:**
  - Edit direct bounds in `requirements.txt`, regenerate `constraints.txt` via `uv pip compile --universal --python-version 3.12 requirements.txt -o constraints.txt`, verify `pip install --dry-run -r requirements.txt -c constraints.txt`, and run `pytest tests/unit/test_db_and_mcp.py` to enforce forbidden-package guards.

---

## 14. Architectural Pattern Examples

### 14.1 Tenant Isolation & Read-Confirm-Audit Gate ([web.py](../src/api/web.py#L248-L294))
```python
def _enforce_tenant_tool_callback(tool, args, tool_context):
    name = getattr(tool, "name", "") or ""
    if name == _BLOCKED_TOOL:  # "update-order-status"
        return {"error": "update-order-status is blocked. Record the intended change with action-log after the shopper confirms."}
    identity = _session_identity(tool_context).strip()
    if not identity:
        return {"error": "Missing authenticated session identity."}
    required_key = _TOOL_IDENTITY_ARG.get(name)
    if required_key:
        args[required_key] = identity
    for key in _IDENTITY_ARG_NAMES:
        if key in args:
            args[key] = identity
    # Validates action-log allowlist and JSON object parameters before returning None
    return None
```

### 14.2 Closure-Bound Memory Tool & Untrusted-Data Framing ([memory.py](../src/core/memory.py#L40-L68))
```python
def make_memory_search_tool(user_id: str):
    """Return a session-bound search_memory(query) tool hiding user_id from the model."""
    def _bound_search_memory(query: str) -> dict[str, Any]:
        return search_memory(query, user_id)
    _bound_search_memory.__name__ = "search_memory"
    _bound_search_memory.__qualname__ = "search_memory"
    return _bound_search_memory
```

### 14.3 Dependency-Injected A2A Factory Composition ([factories.py](../src/a2a/factories.py#L49-L75))
```python
def create_judge_server(host: str = "localhost", port: int = 10002, call_judge_agent: AgentCall | None = None) -> A2AServer:
    if call_judge_agent is None:
        raise ValueError("Judge agent callback function is required")
    return A2AServer(
        agent_card=_card(name="security-judge", description=..., host=host, port=port, skill=skill),
        task_manager=JudgeTaskManager(judge_agent_call=call_judge_agent),
        host=host,
        port=port,
    )
```

---

## 15. Architectural Decision Records (ADRs)

| ID | Decision | Context & Rationale | Trade-Offs / Consequences |
| :--- | :--- | :--- | :--- |
| **ADR-01** | **Local Regex Masker + Gemini Judge over GCP DLP / Model Armor** | Eliminate GCP cloud project/IAM/secret-manager prerequisites for local-first and Railway portability while preserving 16-category PII coverage and injection defense. | Zero cloud vendor lock-in and sub-millisecond deterministic masking; regex PII rules require explicit domain stop-word maintenance (`_NAME_STOP`). |
| **ADR-02** | **Read-Confirm-Audit (`action-log`) & Blocked Direct Writes** | Autonomous agents must not mutate transactional order tables without confirmation/review; `update-order-status` remains in `tools.yaml` for compliance testing but is rejected by `_enforce_tenant_tool_callback`. | Strong mutation safety and full JSONB audit trail; requires a downstream fulfillment worker to apply logged intents in production. |
| **ADR-03** | **Split Cascade Voice (Live STT → Text Guardrails/ADK → Streaming TTS)** | End-to-end audio-to-audio models bypass deterministic input sanitization, A2A Judge gating, tool audit callbacks, and output PII redaction. | Full parity between voice and text security/telemetry + sentence-level masked audio streaming; higher architectural complexity than a single realtime model. |
| **ADR-04** | **Standalone Pinned Phoenix `version-22.0.1` + Pure OTLP/HTTP Export** | Removed embedded `arize-phoenix` (`px.launch_app()`) from app images (Change `16`) to shrink containers, avoid OTel/FastAPI version collisions, and support authenticated Railway Phoenix v22. | Clean decoupling and deterministic `constraints.txt`; local Podman runs need `>= 4 GiB` VM RAM to host Phoenix alongside the stack, and local `compose.yaml` does not yet mount a persistent volume for `/mnt/data`. |
| **ADR-05** | **Single Python Image + `A2A_ONLY` Role Toggle** | Local development benefits from minimal container sprawl (`a2a` runs Judge + Masker in two threads), whereas Railway benefits from per-service isolation and independent healthchecks (`a2a-judge`, `a2a-masker`). | One build artifact across local, CI, and Railway; env matrix must stay synchronized between `compose.yaml` and `.railway/railway.py` (enforced by tests). |
| **ADR-06** | **Dual-Layer Mem0 Usage (Closure-Bound Read Tool + Session-End Batch Write)** | Prevents the LLM from fabricating memory writes or querying other shoppers' memories, while capturing both text and voice turns cleanly after unblocked replies. | Simple, injection-resistant memory boundary; browser reloads require the 3 s epoch/grace handshake (`/api/page-leave` + `/api/session`) to prevent premature flushes. |

---

## 16. Architecture Governance

- **OpenSpec Canonical Specs (`openspec/specs/`):** 8 living capability specs (`a2a-microservices`, `auth-memory-telemetry`, `cascade-voice-engine`, `database-and-mcp-tools`, `ops-and-deployment`, `railway-deploy`, `security-guardrails`, `web-and-cli-channels`) plus archived change records (`openspec/changes/archive/`) preserve design rationale and migration history.
- **Automated Architectural Fitness Tests:**
  - `tests/unit/test_db_and_mcp.py` enforces forbidden packages (`FORBIDDEN_PACKAGES`), dependency upper bounds, `constraints.txt` wiring in `Dockerfile` and CI, `compose.yaml` vs. `.railway/railway.py` Phoenix image parity (`version-22.0.1`, no `:latest`), Podman-only orchestration (no `docker` CLI), and `README.md` accuracy.
  - `tests/integration/test_api_and_tenant.py` verifies `before_tool_callback` wiring, tenant identity injection, blocked `update-order-status`, and `action-log` allowlist enforcement.
  - `tests/evals/test_security_eval.py` gates CI on the 100-scenario security corpus.
- **Knowledge Graph Governance:** `graphify-out/` maintains an AST + semantic knowledge graph (`5,556` nodes, `8,283` edges) kept current via `graphify update .`.

---

## 17. Blueprint for New Development

### Standard Feature Workflow
1. **Specify:** Draft/update the capability contract under `openspec/changes/<change>/` before editing code.
2. **Place Components by Layer:** Pure security/validation in `src/security/`, shared external adapters in `src/core/`, protocol wrappers in `src/a2a/` or `src/voice/`, specialist LLM agents in `src/agents/`, and HTTP/CLI orchestration in `src/api/`.
3. **Preserve Parity:** Any guardrail, tool, or telemetry change must cover all three channels — Web (`/api/chat`, `/api/chat/stream`), Voice (`/voice/ws`), and CLI (`src/api/cli.py`).
4. **Test Pyramid:** Add unit tests (`tests/unit/`), ASGI/tenant integration tests (`tests/integration/`), and eval scenarios (`tests/evals/test_scenarios.json` for security changes), then run `pytest tests/unit tests/integration tests/evals`.

### Common Pitfalls to Avoid
- **Never trust model-supplied identity arguments:** Always bind identity via closure (`make_memory_search_tool`) or enforce it inside `_enforce_tenant_tool_callback` + SQL `WHERE` clauses.
- **Never sanitize before checking `SecurityBlocker`:** Always pass both raw and sanitized text to `evaluate_prompt()` because the whitelist strips `%`, `<`, and `/` used in encoded/XSS payloads.
- **Never enable raw unmasked streaming while `MASK=true`:** `STREAM_ENABLED` stays off whenever `MASK=true`; voice Explain mode must mask finished sentences before TTS.
- **Never commit secrets or drift `tools.yaml` copies:** Keep `.env` untracked, keep `mcp_toolbox/tools.yaml` and `run.sh`'s `.run/tools.yaml` heredoc aligned, and keep `compose.yaml` + `.railway/railway.py` Phoenix tags pinned in lockstep.
- **Keep this blueprint current:** Update diagrams and ADRs whenever adding services, MCP tools, A2A agents, or OpenSpec changes.
