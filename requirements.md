# One Path (OP) — Requirements

## Overview

One Path is a local-first AI code intelligence engine that indexes codebases into a lightweight, fast, queryable database with live sync. It provides deep structural, semantic, and full-text search across business logic, architecture patterns, workflows, and dependencies — with an AI query interface via MCP and a web UI for visualization.

Primary competitor benchmark: [Augment Code](https://www.augmentcode.com/) (cloud-based Context Engine).

## Core Principles

- **Local-first**: all data stays on the developer's machine, single SQLite file
- **Fast**: sub-100ms queries, sub-second index freshness
- **Lightweight**: embeddable, no heavy server infrastructure
- **Live**: real-time sync as files change, always up-to-date
- **AI-native**: designed to feed context to LLMs, not just humans

---

## R1 — Core Indexing Engine

### R1.1 Structural Indexing (tree-sitter)
- Parse source files using tree-sitter (incremental, 1-5ms/file)
- Extract symbols: functions, classes, interfaces, types, variables, exports
- Build call graph: resolve call expressions to target symbols
- Build dependency graph: import/export chains between files
- Build type hierarchies: extends/implements relationships
- Support languages: TypeScript, JavaScript, Python, Go, Java, Rust (extensible)

### R1.2 Semantic Indexing (embeddings)
- Generate embeddings for code chunks using Voyage Code 3 (or equivalent)
- Chunking strategy:
  - Function-level chunks (200-600 tokens) for precision
  - Class-level chunks with method signatures for broader context
  - File-level LLM-generated summaries (2-3 sentences) for high-level search
- Store embeddings in vectorlite (HNSW index, sub-10ms ANN search)
- Support hybrid queries: vector similarity + metadata filters in one query

### R1.3 Full-Text Search
- Index all code content via SQLite FTS5
- Support exact identifier matching, keyword search
- Trigram/BM25 ranking for relevance

### R1.4 Query Layer
- Route natural language queries to appropriate index (structural, semantic, FTS)
- Reranker fuses results from all three indices (Reciprocal Rank Fusion)
- Return ranked results with file paths, line numbers, symbol context, and relevance scores

---

## R2 — Live Sync

### R2.1 File Watching
- Watch codebase for file changes using chokidar v4
- Debounce at 80ms, batch events, deduplicate by path
- Ignore: node_modules, .git, dist, build, __pycache__
- Handle WSL2 limitation: polling fallback for /mnt/ paths

### R2.2 Git Hook Integration
- post-checkout, post-merge, post-rewrite hooks trigger macro re-index
- On bulk operations (branch switch, rebase): pause file watcher, compute git diff, re-index changed set, resume watcher

### R2.3 Incremental Indexing
- Re-parse only changed files (tree-sitter incremental parsing)
- Hash public interface (exported symbols/types) per file
- If interface hash unchanged: stop propagation, dependents not re-checked
- If interface hash changed: walk reverse dependency graph, mark direct dependents stale
- Re-embed only chunks whose content hash changed
- Typical blast radius: 5-20 files for a single file edit in a 5000-file project

### R2.4 Background Daemon
- Persistent Node.js daemon process
- Starts on first use, stays resident
- Unix domain socket for IPC (named pipe on Windows)
- SQLite in WAL mode: concurrent reads during writes
- If daemon dies, next query restarts it + triggers full re-index (2-5s for 5K files)

---

## R3 — Pattern Detection

### R3.1 Architecture Pattern Recognition
- Detect patterns via graph queries over the structural index
- Supported patterns:
  - **CQRS**: separate Command/Query handler hierarchies, segregated read/write models
  - **Repository pattern**: interface + CRUD methods + service injection
  - **Event sourcing**: event classes + apply methods + event store interactions
  - **Microservice boundaries**: separate package roots, HTTP/gRPC clients, message broker imports
  - **Layered architecture**: import direction enforcement (controllers → services, never reverse)
  - **Middleware chains**: express/koa/fastify middleware pipelines
  - **Dependency injection**: constructor injection patterns, DI container registrations
- Each pattern has a confidence score and list of participating files

### R3.2 Business Flow Extraction
- Trace call chains across services/handlers from entry points (routes, event handlers)
- Identify user-facing workflows: route → controller → service → DB
- Map event propagation paths through the system
- Extract from structural index, no manual annotation required

---

## R4 — AI Integration (MCP Server)

### R4.1 MCP Tools
- `search_code` — hybrid query (semantic + structural + FTS), returns ranked file/symbol locations
- `get_symbol` — look up a function/class with signature, callers, dependents
- `trace_dependency` — walk the graph from a symbol to see blast radius
- `find_pattern` — query detected architecture patterns
- `get_context_for_task` — given a task description, return relevant files, symbols, and patterns
- `get_business_flow` — trace a business workflow end-to-end

### R4.2 Transport
- MCP over stdio (for Claude Code CLI integration)
- MCP over SSE (for IDE extensions, remote tools)
- Same daemon process serves MCP, IPC, and HTTP

---

## R5 — Web UI

### R5.1 Dashboard Views
- **Architecture diagrams**: module boundaries, layer structure, service dependencies (Mermaid auto-generated)
- **Business flows**: call chains, event propagation, user workflows (Mermaid sequence/flowchart)
- **Dependency graph**: interactive import/export graph (Cytoscape.js, zoomable, filterable)
- **Module overview**: symbols per module, public API surface, dashboard cards + tree view
- **Symbol explorer**: browse and search all indexed symbols with cross-references

### R5.2 Live Sync
- WebSocket connection to daemon
- UI re-renders automatically when index updates
- No manual refresh required

### R5.3 Rendering
- Mermaid.js for architecture and flow diagrams
- Cytoscape.js for interactive dependency graphs
- Lightweight React frontend served by the daemon's HTTP server

---

## R6 — Pattern Library & Component Catalog (Future)

### R6.1 Pattern Library
- Catalog of detected architecture patterns with example code from the codebase
- "How auth works here" — shows relevant files, flow diagram, code snippets
- Reusable pattern templates extracted from the index

### R6.2 UI/UX Reusable Components
- Component catalog: forms, modals, tables, navigation patterns found in the frontend code
- Props/API surface per component extracted from structural index
- Usage examples pulled from the codebase

### R6.3 Implementation Recipes
- Common implementation patterns (auth, CRUD, API endpoints, error handling)
- Traced from actual codebase usage, not documentation

---

## R7 — Security & Optimization (Future)

### R7.1 Security Vulnerability Assessment
- Static analysis rules run during indexing:
  - SQL injection: string concatenation in query construction
  - XSS: unsanitized user input flowing to render functions
  - Taint analysis: trace user input through call graph to dangerous sinks
  - Hardcoded secrets: regex patterns for API keys, passwords, tokens
  - Dependency vulnerabilities: cross-reference package versions against CVE databases
  - OWASP Top 10 mapped to code patterns
- Results stored in index, surfaced in UI with severity and remediation guidance

### R7.2 Code Optimization
- Cyclomatic complexity metrics per function (from AST)
- Dead code detection: unreachable symbols in the dependency graph
- Duplication detection: embedding similarity between function chunks
- Hot paths: most-depended-on symbols (highest blast radius)
- Bundle size impact: dependency tree weight analysis

---

## Non-Functional Requirements

### Performance
- Index a 5,000-file project in under 30 seconds (full initial index)
- Incremental re-index of a single file change in under 500ms
- All queries return in under 100ms
- Daemon memory footprint under 200MB for typical projects

### Compatibility
- Linux (native + WSL2), macOS, Windows
- Node.js 20+
- Git repositories (required for hook integration)

### Data
- Single SQLite file for the entire index
- WAL mode for concurrent read/write
- No external services required (fully offline-capable)
- Index file portable between machines (same project)
