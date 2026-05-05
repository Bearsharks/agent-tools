# CLI Milvus Ollama Service Plan

## Goal

Provide concurrent agent search through the existing `memsearch` CLI while moving heavy runtime state out of per-call Python processes.

Target architecture:

```text
Agent
  -> memsearch CLI
      -> MemSearch
          -> Ollama Server
          -> Milvus Server
```

The initial implementation should avoid a FastAPI server, MCP server, daemon, or memsearch core changes unless a concrete limitation is found during setup.

## Decision

Use:

- Milvus Server running locally, preferably through Docker Compose.
- Ollama running locally as the embedding server.
- `memsearch` CLI as the only service interface for agents.
- Existing `MemSearch` library behavior.

Do not use:

- Milvus Lite for concurrent agent usage.
- Direct in-process ONNX/local embedding for the initial CLI service path.
- FastAPI, MCP, or a long-running custom daemon in the first phase.

## Rationale

Milvus Lite is file based and can hit lock/contention problems when multiple CLI processes access the same local database.

Milvus Server is a separate database server and is designed for multiple clients/processes to connect concurrently.

Direct ONNX/local embedding in memsearch loads the embedding model inside each Python process. With CLI-only usage, that can repeat model/tokenizer/runtime initialization per command.

Ollama keeps the embedding model in a separate long-running local server. Each CLI invocation only creates a lightweight Ollama client and sends embedding requests to the Ollama server.

This gives the desired first-order behavior:

```text
multiple CLI processes
  -> same Ollama embedding server
  -> same Milvus vector database server
```

## Components

### Agent

Calls the CLI command to search indexed memory.

Responsibilities:

- Pass query text.
- Pass `top_k` or other supported CLI options.
- Consume JSON output when structured results are needed.

### CLI Service Layer

The existing `memsearch` CLI is the service boundary.

Responsibilities:

- Load memsearch config.
- Construct `MemSearch`.
- Call search/index/stats commands.
- Return output to the agent or user.

### MemSearch Core

Existing Python library under `mem/src/memsearch`.

Responsibilities:

- Build embedding provider.
- Build Milvus client/store.
- Embed queries through Ollama.
- Search Milvus.
- Shape search results.

Initial plan: no core changes.

### Ollama Server

Local embedding server.

Responsibilities:

- Hold embedding model in memory.
- Serve embedding requests from multiple CLI processes.

Default model:

```text
nomic-embed-text
```

Default endpoint:

```text
http://localhost:11434
```

### Milvus Server

Local vector database server.

Responsibilities:

- Store chunk records.
- Store dense and sparse indexes.
- Execute hybrid search.
- Apply scalar filters.
- Serve multiple client/process requests.

Default endpoint:

```text
http://localhost:19530
```

### Markdown Source Files

Source of truth for memory content.

Milvus is a derived index. Existing Milvus Lite data is not migrated automatically; re-index from markdown after switching backends.

## Required Setup

### 1. Start Milvus Server

Add or use a local Docker Compose configuration for Milvus Standalone.

Expected outcome:

```text
Milvus is reachable at http://localhost:19530
```

Recommended plan artifact:

```text
infra/milvus/docker-compose.yml
```

or, if project convention prefers root-level infrastructure:

```text
docker-compose.yml
```

### 2. Start Ollama

Install Ollama if needed, then pull the embedding model:

```bash
ollama pull nomic-embed-text
```

Start the server:

```bash
ollama serve
```

If not using the default host, set:

```bash
export OLLAMA_HOST=http://localhost:11434
```

### 3. Configure memsearch

Set Milvus Server as the backend:

```bash
memsearch config set milvus.uri http://localhost:19530
```

Set Ollama as the embedding provider:

```bash
memsearch config set embedding.provider ollama
memsearch config set embedding.model nomic-embed-text
```

Optional explicit collection:

```bash
memsearch config set milvus.collection memsearch_chunks
```

### 4. Re-index

After changing Milvus backend or embedding model, re-index from markdown source files.

Example:

```bash
memsearch index <memory-dir> --force
```

If an agent plugin derives per-project collection names, ensure the same collection is used for manual indexing and agent searches.

## Verification

Check effective config:

```bash
memsearch config get milvus.uri
memsearch config get embedding.provider
memsearch config get embedding.model
```

Expected values:

```text
http://localhost:19530
ollama
nomic-embed-text
```

Check index status:

```bash
memsearch stats
```

Run a search:

```bash
memsearch search "test" --json-output
```

Run a parallel smoke test:

```bash
memsearch search "query one" --json-output &
memsearch search "query two" --json-output &
memsearch search "query three" --json-output &
wait
```

Success criteria:

- No Milvus Lite file-lock errors.
- All parallel searches complete.
- Results come from the Milvus Server collection.
- Ollama remains running and serves all embedding requests.

## Risks

- Ollama embedding throughput may become the main local bottleneck.
- Each CLI invocation currently performs a small Ollama trial embed during provider initialization to detect dimension.
- Multiple agents share local CPU/GPU/RAM through Ollama and Milvus.
- Changing embedding model can cause Milvus collection dimension mismatch.
- Existing Milvus Lite database content must be rebuilt from markdown sources.

## Deferred Options

Add only if the CLI-only path proves insufficient:

- CLI-compatible daemon with shared `MemSearch`.
- FastAPI HTTP server.
- MCP server.
- OpenAI-compatible local embedding server instead of Ollama.
- External embedding API provider.

## Implementation Steps

1. Add local Milvus Server Docker Compose configuration.
2. Document Ollama installation and model pull.
3. Document memsearch config changes.
4. Re-index memory sources into Milvus Server.
5. Verify search and parallel CLI calls.
6. Record observed latency and bottlenecks.
7. Decide later whether a daemon/server is justified by measured performance.
