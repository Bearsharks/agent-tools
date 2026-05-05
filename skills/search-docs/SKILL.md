---
name: search-docs
description: Use this skill whenever the user asks how to index or search oh-my-lmt documents using lmt-index and the local memsearch CLI. Trigger for document search, docs indexing, lmt-index, memsearch search, memsearch stats, Milvus/Ollama search setup, 인덱스, 검색, 문서 검색, 재색인, or querying indexed docs in this repository.
---

# Search Docs

Use this skill to guide the user through the repository's document search workflow.

Core split:

- Use `lmt-index` to build or refresh the searchable document index.
- Use `memsearch search` to query documents that are already indexed.
- Use `memsearch stats` and `memsearch config list --resolved` to inspect search state.

## Directories

Repository root:

```bash
cd /Users/joseongbynn/Projects/oh-my-lmt
```

memsearch package directory:

```bash
cd /Users/joseongbynn/Projects/oh-my-lmt/mem
```

Run `memsearch` through `uv` from the package directory:

```bash
uv run --extra ollama memsearch ...
```

## Build The Search Index

Use `lmt-index` from the `mem` uv environment so the local memsearch package and Ollama dependency are available.

Smart index:

```bash
cd /Users/joseongbynn/Projects/oh-my-lmt/mem
uv run --extra ollama python ../scripts/lmt-index ../docs \
  --metadata-out ../.lmt/metadata.json \
  --hash-file ../.lmt/metadata.sha256
```

Full refresh:

```bash
cd /Users/joseongbynn/Projects/oh-my-lmt/mem
uv run --extra ollama python ../scripts/lmt-index ../docs \
  --metadata-out ../.lmt/metadata.json \
  --hash-file ../.lmt/metadata.sha256 \
  --force
```

What the command does:

- scans `../docs`
- writes generated metadata to `../.lmt/metadata.json`
- stores the metadata hash in `../.lmt/metadata.sha256`
- refreshes the Milvus collection through memsearch's Python API

Smart mode uses the metadata hash:

- metadata changed: full refresh
- metadata unchanged: incremental refresh
- `--force`: full refresh regardless of hash

## Inspect Search State

Show indexed chunk count:

```bash
cd /Users/joseongbynn/Projects/oh-my-lmt/mem
uv run --extra ollama memsearch stats
```

If the collection is missing or empty, run `lmt-index` first.

## Search Documents

Basic search:

```bash
cd /Users/joseongbynn/Projects/oh-my-lmt/mem
uv run --extra ollama memsearch search "metadata extension" --top-k 3
```

Choose result count:

```bash
uv run --extra ollama memsearch search "Milvus Ollama setup" --top-k 5
```

JSON output:

```bash
uv run --extra ollama memsearch search "metadata extension" \
  --top-k 3 \
  --json-output
```

Search within a source path:

```bash
uv run --extra ollama memsearch search "parallel CLI search" \
  --source-prefix ../docs \
  --top-k 5 \
  --json-output
```

Use JSON when another script or agent will consume the results. Human-readable output is better for quick terminal inspection.

## Search Result Handling

For quick answers, read the first result's `Source`, `Heading`, and snippet.

For structured use, prefer:

```bash
uv run --extra ollama memsearch search "query text" --top-k 3 --json-output
```

Common result fields:

- `content`: matched chunk text
- `source`: source markdown file
- `heading`: nearest markdown heading
- `chunk_hash`: chunk identifier
- `start_line` and `end_line`: line range in the source file
- `score`: higher is better

## Metadata Note

`.lmt/metadata.json` is generated while building the search index. Search commands do not need this file.

Current CLI search is text/search-state oriented:

- use `memsearch search` for queries
- use `memsearch stats` for count/status
- use `memsearch config list --resolved` for backend configuration
