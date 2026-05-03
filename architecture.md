# One Path (OP) — Architecture

## System Overview

```
┌─────────────────────────────────────────────────────────────┐
│                        CONSUMERS                             │
│                                                              │
│   Claude Code ◄──MCP──┐    Web UI ◄──HTTP/WS──┐   CLI      │
│   IDE Extensions       │                        │    │       │
│   Other AI tools       │                        │    │       │
├────────────────────────┴────────────────────────┴────┴──────┤
│                                                              │
│                     DAEMON (Node.js)                          │
│                                                              │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌────────────┐  │
│  │MCP Server│  │HTTP + WS │  │  IPC     │  │    CLI      │  │
│  │(stdio/SSE)│ │(Web UI)  │  │(Unix sock)│ │  Interface  │  │
│  └────┬─────┘  └────┬─────┘  └────┬─────┘  └─────┬──────┘  │
│       │              │             │               │          │
│  ┌────┴──────────────┴─────────────┴───────────────┴──────┐  │
│  │                    QUERY ROUTER                         │  │
│  │  NL query → classify → route to index(es) → rerank     │  │
│  └────┬──────────────┬─────────────┬──────────────────────┘  │
│       │              │             │                          │
│  ┌────┴────┐   ┌─────┴─────┐  ┌───┴─────┐  ┌────────────┐  │
│  │Structural│  │ Semantic  │  │Full-Text│  │  Pattern   │  │
│  │ Index   │  │  Index    │  │  Index  │  │  Detector  │  │
│  │         │  │           │  │         │  │            │  │
│  │tree-sitter│ │embeddings│  │  FTS5   │  │graph queries│ │
│  │symbols  │  │vectorlite │  │  BM25   │  │over struct │  │
│  │edges    │  │  HNSW     │  │         │  │  index     │  │
│  └────┬────┘  └─────┬─────┘  └───┬─────┘  └─────┬──────┘  │
│       │              │            │               │          │
│  ┌────┴──────────────┴────────────┴───────────────┴──────┐  │
│  │                   SQLite (single file)                  │  │
│  │          better-sqlite3 + vectorlite + FTS5             │  │
│  │                     WAL mode                            │  │
│  └────────────────────────┬───────────────────────────────┘  │
│                           │                                   │
│  ┌────────────────────────┴───────────────────────────────┐  │
│  │                  LIVE SYNC ENGINE                       │  │
│  │                                                         │  │
│  │  chokidar (file watch)  +  git hooks (bulk ops)         │  │
│  │           │                        │                     │  │
│  │     80ms debounce            git diff --name-only        │  │
│  │           │                        │                     │  │
│  │           └────────┬───────────────┘                     │  │
│  │                    ▼                                      │  │
│  │           Incremental Indexer                             │  │
│  │     1. tree-sitter re-parse changed file                 │  │
│  │     2. update symbols + edges                            │  │
│  │     3. hash interface → if unchanged, stop               │  │
│  │     4. walk reverse deps, mark stale                     │  │
│  │     5. re-embed changed chunks                           │  │
│  │     6. update FTS5                                       │  │
│  │     7. push WS event to UI                               │  │
│  └─────────────────────────────────────────────────────────┘  │
└──────────────────────────────────────────────────────────────┘
```

## Technology Stack

| Component | Technology | Role |
|-----------|-----------|------|
| Runtime | Node.js 20+ | Daemon process, all services |
| Parser | tree-sitter + language grammars | AST extraction, incremental parsing |
| Embeddings | Voyage Code 3 (API) or local model | Semantic code representation |
| Vector search | vectorlite (SQLite extension) | HNSW-based ANN, sub-10ms |
| Full-text search | SQLite FTS5 | Keyword/identifier matching, BM25 |
| Structured store | better-sqlite3 | Symbols, edges, metadata, graph |
| Graph queries | SQLite recursive CTEs | Call graph traversal, dependency chains |
| File watching | chokidar v4 | Real-time file change detection |
| MCP transport | @modelcontextprotocol/sdk | Claude Code + tool integration |
| Web UI | React (lightweight) | Dashboard, visualizations |
| Diagrams | Mermaid.js | Architecture, flow diagrams |
| Graph viz | Cytoscape.js | Interactive dependency graphs |
| IPC | Unix domain socket / named pipe | CLI ↔ daemon communication |

## Database Schema

### Core Tables

```sql
-- Indexed files
CREATE TABLE files (
  id INTEGER PRIMARY KEY,
  path TEXT UNIQUE NOT NULL,
  language TEXT,
  content_hash TEXT,
  interface_hash TEXT,
  last_indexed INTEGER,
  size_bytes INTEGER,
  metadata JSON
);

-- Symbols (functions, classes, types, variables, exports)
CREATE TABLE symbols (
  id INTEGER PRIMARY KEY,
  file_id INTEGER REFERENCES files(id) ON DELETE CASCADE,
  name TEXT NOT NULL,
  kind TEXT NOT NULL,
  signature TEXT,
  start_line INTEGER,
  end_line INTEGER,
  start_col INTEGER,
  end_col INTEGER,
  is_exported BOOLEAN DEFAULT 0,
  parent_id INTEGER REFERENCES symbols(id),
  content_hash TEXT,
  metadata JSON
);

-- Relationships (calls, imports, extends, implements, uses)
CREATE TABLE edges (
  id INTEGER PRIMARY KEY,
  source_id INTEGER REFERENCES symbols(id) ON DELETE CASCADE,
  target_id INTEGER REFERENCES symbols(id) ON DELETE CASCADE,
  kind TEXT NOT NULL,
  metadata JSON
);

-- File-level dependencies (import/export graph)
CREATE TABLE file_deps (
  source_file_id INTEGER REFERENCES files(id) ON DELETE CASCADE,
  target_file_id INTEGER REFERENCES files(id) ON DELETE CASCADE,
  import_specifiers JSON,
  PRIMARY KEY (source_file_id, target_file_id)
);

-- Detected architecture patterns
CREATE TABLE patterns (
  id INTEGER PRIMARY KEY,
  kind TEXT NOT NULL,
  name TEXT,
  confidence REAL,
  file_ids JSON,
  symbol_ids JSON,
  description TEXT,
  metadata JSON,
  last_verified INTEGER
);

-- Business flows (traced paths)
CREATE TABLE flows (
  id INTEGER PRIMARY KEY,
  name TEXT,
  kind TEXT,
  entry_symbol_id INTEGER REFERENCES symbols(id),
  path JSON,
  description TEXT,
  metadata JSON
);

-- Index for performance
CREATE INDEX idx_symbols_file ON symbols(file_id);
CREATE INDEX idx_symbols_name ON symbols(name);
CREATE INDEX idx_symbols_kind ON symbols(kind);
CREATE INDEX idx_edges_source ON edges(source_id);
CREATE INDEX idx_edges_target ON edges(target_id);
CREATE INDEX idx_edges_kind ON edges(kind);
CREATE INDEX idx_files_path ON files(path);
CREATE INDEX idx_patterns_kind ON patterns(kind);
```

### Virtual Tables

```sql
-- Vector embeddings (vectorlite)
CREATE VIRTUAL TABLE embeddings USING vectorlite(
  vector FLOAT[1024],
  distance_type=cosine
);

-- Embedding metadata (links embedding rows to symbols/files)
CREATE TABLE embedding_meta (
  rowid INTEGER PRIMARY KEY,
  symbol_id INTEGER REFERENCES symbols(id) ON DELETE CASCADE,
  file_id INTEGER REFERENCES files(id) ON DELETE CASCADE,
  chunk_type TEXT,
  chunk_text TEXT,
  content_hash TEXT
);

-- Full-text search
CREATE VIRTUAL TABLE code_fts USING fts5(
  path, symbol_name, content,
  content='', content_rowid=''
);
```

## Daemon Architecture

```
Daemon Process (single Node.js process)
│
├── IndexManager
│   ├── TreeSitterParser (per-language grammar loading)
│   ├── EmbeddingPipeline (batched API calls to Voyage/local model)
│   ├── FTSIndexer (FTS5 insert/update)
│   └── PatternDetector (graph query engine)
│
├── SyncEngine
│   ├── FileWatcher (chokidar v4)
│   ├── GitHookHandler (post-checkout, post-merge, post-rewrite)
│   ├── IncrementalIndexer (diff → re-index pipeline)
│   └── InterfaceHasher (change propagation limiter)
│
├── QueryRouter
│   ├── StructuralQuery (SQL over symbols/edges)
│   ├── SemanticQuery (vectorlite ANN search)
│   ├── TextQuery (FTS5 search)
│   └── Reranker (RRF fusion)
│
├── Servers
│   ├── MCPServer (stdio + SSE transport)
│   ├── HTTPServer (Web UI static files + REST API)
│   ├── WebSocketServer (live sync push to UI)
│   └── IPCServer (Unix domain socket for CLI)
│
└── Database
    └── SQLite (better-sqlite3 + vectorlite + FTS5, WAL mode)
```

## Data Flow

### Initial Indexing
```
Project directory
  │
  ▼
Glob all source files (respecting .gitignore)
  │
  ▼
For each file (parallelized):
  ├── tree-sitter parse → AST → symbols + edges → INSERT into SQLite
  ├── chunk by function/class → embed via Voyage Code 3 → INSERT into vectorlite
  └── extract content → INSERT into FTS5
  │
  ▼
Run pattern detection (graph queries over completed index)
  │
  ▼
Trace business flows (entry points → call chains)
  │
  ▼
Index ready, daemon listening
```

### Incremental Update (file change)
```
chokidar event (or git hook)
  │
  ▼
Debounce (80ms) → batch changed paths
  │
  ▼
For each changed file:
  ├── tree-sitter incremental re-parse
  ├── diff old vs new symbols → UPDATE/INSERT/DELETE
  ├── compute new interface_hash
  │   ├── unchanged → STOP (no propagation)
  │   └── changed → find reverse deps → mark stale → re-check
  ├── re-embed only chunks with changed content_hash
  └── update FTS5
  │
  ▼
Push WebSocket event → UI re-renders
```

### Query Flow
```
User query (via MCP / CLI / UI)
  │
  ▼
Query Router classifies intent:
  ├── exact identifier → FTS5
  ├── conceptual/NL → vectorlite semantic search
  ├── structural (callers, deps) → recursive CTE over edges
  └── pattern → pattern table lookup
  │
  ▼
Results from each index
  │
  ▼
Reranker (Reciprocal Rank Fusion)
  │
  ▼
Ranked results with file paths, line numbers, context
```

## MCP Server Interface

```typescript
// Tools exposed to Claude Code and other MCP clients

interface MCPTools {
  // Hybrid search across all indices
  search_code(params: {
    query: string;
    scope?: 'all' | 'backend' | 'frontend';
    kind?: 'function' | 'class' | 'interface' | 'type';
    limit?: number;
  }): SearchResult[];

  // Symbol lookup with relationships
  get_symbol(params: {
    name: string;
    file?: string;
  }): SymbolDetail;

  // Dependency/impact tracing
  trace_dependency(params: {
    symbol: string;
    direction: 'callers' | 'callees' | 'both';
    depth?: number;
  }): DependencyTree;

  // Architecture pattern search
  find_pattern(params: {
    pattern: string;
  }): PatternResult[];

  // Task-oriented context retrieval
  get_context_for_task(params: {
    description: string;
    max_files?: number;
  }): TaskContext;

  // Business flow tracing
  get_business_flow(params: {
    entry_point?: string;
    name?: string;
  }): FlowResult;

  // Project overview
  get_architecture(): ArchitectureOverview;
}
```

## Web UI Architecture

```
Web UI (React, served by daemon HTTP server)
│
├── /dashboard          — Project overview, health metrics, module cards
├── /architecture       — Mermaid diagrams: modules, layers, services
├── /flows              — Business flows and user workflows (Mermaid)
├── /dependencies       — Interactive Cytoscape.js dependency graph
├── /symbols            — Symbol explorer with search and cross-refs
├── /patterns           — Detected patterns catalog with code examples
├── /security           — Vulnerability assessments (future)
├── /optimization       — Code metrics and optimization suggestions (future)
│
└── WebSocket connection to daemon for live updates
```

## Implementation Phases

| Phase | Scope | Dependencies |
|-------|-------|-------------|
| **Phase 1** | Core index: tree-sitter parsing, SQLite schema, symbol/edge extraction, FTS5, CLI query interface | None |
| **Phase 2** | Semantic layer: embedding pipeline (Voyage Code 3), vectorlite integration, hybrid search with RRF reranking | Phase 1 |
| **Phase 3** | Live sync: daemon process, chokidar file watcher, git hooks, incremental indexing, interface hashing, IPC | Phase 1 |
| **Phase 4** | Intelligence: pattern detection engine, business flow extraction, architecture analysis | Phase 1 |
| **Phase 5** | MCP server: stdio + SSE transport, all query tools exposed, Claude Code integration | Phase 2, 3 |
| **Phase 6** | Web UI: React app, Mermaid diagrams, Cytoscape.js graphs, WebSocket live sync, dashboard | Phase 3, 4 |
| **Phase 7** | Pattern library: reusable patterns catalog, component library, implementation recipes | Phase 4, 6 |
| **Phase 8** | Security & optimization: vulnerability assessment, complexity metrics, dead code, duplication | Phase 4, 6 |

## Competitive Positioning vs Augment Code

| Dimension | Augment Code | One Path |
|-----------|-------------|----------|
| Hosting | Cloud-only (Google Cloud) | Local-first, single SQLite file |
| Privacy | Code sent to their servers | Code never leaves your machine |
| Latency | Network round-trip | Sub-10ms (all local) |
| Cost | Enterprise pricing | Free (self-hosted) |
| Extensibility | Closed Context Engine API | Open SQL + MCP + HTTP API |
| Editor lock-in | Their IDE extensions | Any tool via MCP / CLI / HTTP |
| Offline | No | Full offline support |
| Visualization | Minimal (in-IDE only) | Full web UI with diagrams |
| Live sync | Per-branch cloud index | Local file watch + git hooks |

## Directory Structure

```
one-path/
├── package.json
├── bin/
│   └── op.js                    # CLI entry point
├── src/
│   ├── daemon/
│   │   ├── index.js             # Daemon lifecycle (start, stop, health)
│   │   ├── ipc.js               # Unix domain socket server
│   │   └── http.js              # HTTP + WebSocket server
│   ├── index/
│   │   ├── manager.js           # IndexManager orchestrator
│   │   ├── tree-sitter.js       # AST parsing + symbol extraction
│   │   ├── embeddings.js        # Embedding pipeline
│   │   ├── fts.js               # FTS5 indexing
│   │   └── schema.js            # SQLite schema + migrations
│   ├── sync/
│   │   ├── watcher.js           # chokidar file watcher
│   │   ├── git-hooks.js         # Git hook handlers
│   │   ├── incremental.js       # Incremental indexing pipeline
│   │   └── hasher.js            # Interface hash computation
│   ├── query/
│   │   ├── router.js            # Query classification + routing
│   │   ├── structural.js        # SQL queries over symbols/edges
│   │   ├── semantic.js          # Vector similarity search
│   │   ├── text.js              # FTS5 queries
│   │   └── reranker.js          # RRF result fusion
│   ├── intelligence/
│   │   ├── patterns.js          # Architecture pattern detector
│   │   ├── flows.js             # Business flow tracer
│   │   └── definitions.js       # Pattern definitions (CQRS, repo, etc.)
│   ├── mcp/
│   │   └── server.js            # MCP server (stdio + SSE)
│   ├── security/
│   │   ├── analyzer.js          # Vulnerability detection
│   │   └── rules.js             # OWASP-mapped detection rules
│   └── optimization/
│       ├── metrics.js           # Complexity, dead code, duplication
│       └── reporter.js          # Optimization suggestions
├── ui/
│   ├── package.json
│   ├── src/
│   │   ├── App.jsx
│   │   ├── pages/
│   │   │   ├── Dashboard.jsx
│   │   │   ├── Architecture.jsx
│   │   │   ├── Flows.jsx
│   │   │   ├── Dependencies.jsx
│   │   │   ├── Symbols.jsx
│   │   │   ├── Patterns.jsx
│   │   │   ├── Security.jsx
│   │   │   └── Optimization.jsx
│   │   └── components/
│   │       ├── MermaidDiagram.jsx
│   │       ├── CytoscapeGraph.jsx
│   │       └── SymbolTree.jsx
│   └── vite.config.js
└── test/
    ├── index/
    ├── sync/
    ├── query/
    └── fixtures/
```
