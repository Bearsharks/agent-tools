# Metadata Extension Plan

## Goal

Extend memsearch so external document-system metadata can be attached to indexed chunks without changing the existing retrieval algorithm.

The metadata extension should preserve current behavior by default:

- Dense retrieval still uses embeddings generated from chunk content.
- BM25 still uses the `content` field.
- RRF and optional cross-encoder reranking still score by retrieved content.
- External metadata is used for filtering, result display, provenance, and integration logic.

## Scope

This work is limited to memsearch core indexing and search APIs.

In scope:

- Add a Python API path for injecting external metadata during indexing.
- Store a small allowlisted set of external metadata fields with an `ext_` prefix.
- Preserve all existing internal memsearch fields.
- Allow searches to apply metadata filters.
- Allow search/query results to return selected external metadata fields.
- Add focused tests and API documentation.

Out of scope:

- Building an HTTP server.
- Handling concurrent client requests.
- Implementing external document-system sync.
- Implementing auth, ACL, tenant isolation, or rate limiting.
- Changing the ranking algorithm to boost or penalize based on metadata.

## Current Behavior

Relevant files:

- `src/memsearch/core.py`
- `src/memsearch/store.py`
- `src/memsearch/chunker.py`
- `src/memsearch/reranker.py`
- `src/memsearch/cli.py`

Current ranking inputs:

- Dense vector search uses embeddings from `clean_content_for_embedding(c.content)`.
- BM25 sparse search is generated from the Milvus `content` field.
- RRF combines dense and BM25 result ranks.
- Optional reranking uses `(query, result["content"])`.

Current metadata fields:

- `chunk_hash`
- `embedding`
- `content`
- `source`
- `heading`
- `heading_level`
- `start_line`
- `end_line`

The Milvus collection is created with `enable_dynamic_field=True`, so additional fields can be stored without adding explicit schema fields.

## Design

### External Field Policy

External metadata must be added as flat scalar fields with an `ext_` prefix.

Recommended fields:

```text
ext_doc_id
ext_doc_type
ext_space
ext_status
ext_owner
ext_source_url
ext_updated_at
```

Optional raw snapshot field:

```text
ext_metadata_json
```

Reserved internal fields must not be overwritten:

```text
chunk_hash
embedding
content
source
heading
heading_level
start_line
end_line
sparse_vector
score
```

If a metadata provider returns a reserved field, memsearch should reject it or ignore it with a warning. Rejecting is safer for early development.

### Python API

Add an optional metadata provider to `MemSearch`.

```python
from pathlib import Path
from typing import Any

def metadata_provider(path: Path) -> dict[str, Any]:
    return {
        "ext_doc_id": "wiki-12345",
        "ext_doc_type": "policy",
        "ext_status": "approved",
    }

mem = MemSearch(
    paths=["./exported-docs"],
    metadata_provider=metadata_provider,
)
```

Proposed constructor addition:

```python
metadata_provider: Callable[[Path], dict[str, Any]] | None = None
```

The provider is file-level. The same metadata is attached to every chunk from that source file.

### Record Construction

During `_embed_and_store`, merge sanitized external metadata into each record.

Internal fields remain authoritative.

```python
record = {
    "chunk_hash": chunk_id,
    "embedding": embeddings[i],
    "content": chunk.content,
    "source": chunk.source,
    "heading": chunk.heading,
    "heading_level": chunk.heading_level,
    "start_line": chunk.start_line,
    "end_line": chunk.end_line,
    **external_metadata,
}
```

The implementation should avoid calling the provider once per chunk. Compute metadata once per source file and pass it into storage.

### Filtering

Extend `MemSearch.search` to accept a filter expression:

```python
await mem.search(
    "permission policy",
    top_k=10,
    filter_expr='ext_doc_type == "policy" and ext_status == "approved"',
)
```

Existing `source_prefix` remains supported. If both are provided, combine them with `and`.

The core API can accept Milvus filter expressions directly. Public server APIs should not expose raw expressions; that belongs to the FastAPI server plan.

### Output Fields

Extend store methods to accept output fields:

```python
store.search(..., output_fields=[...])
store.query(..., output_fields=[...])
```

Default fields should stay unchanged to preserve compatibility.

For metadata-aware use, allow callers to request selected external fields:

```python
output_fields=[
    "content",
    "source",
    "heading",
    "chunk_hash",
    "heading_level",
    "start_line",
    "end_line",
    "ext_doc_id",
    "ext_doc_type",
    "ext_status",
]
```

Avoid defaulting to all dynamic fields until behavior is verified across Milvus Lite, Milvus Server, and Zilliz Cloud.

## Incremental Indexing Caveat

Current deduplication uses a chunk ID derived from:

```text
source + start_line + end_line + content_hash + embedding_model
```

Metadata changes alone do not change this ID. Therefore, unchanged content can be skipped and old metadata can remain in Milvus.

Initial policy:

- Document that metadata-only changes require `force=True`.
- Use `await mem.index(force=True)` when refreshing metadata snapshots.

Later enhancement:

- Add `metadata_hash`.
- Add `refresh_metadata()` to update metadata without re-embedding content.
- Track source-level metadata freshness.

## Implementation Steps

1. Add metadata provider types and constructor parameter in `core.py`.
2. Add metadata sanitization:
   - require `ext_` prefix
   - allow only scalar JSON-compatible values
   - reject reserved internal fields
3. Compute file-level metadata in `_index_file`.
4. Pass metadata into `_embed_and_store`.
5. Merge metadata into records after internal fields are set.
6. Add `filter_expr` to `MemSearch.search`.
7. Add `output_fields` to `MilvusStore.search` and `MilvusStore.query`.
8. Add optional `output_fields` to `MemSearch.search`.
9. Add tests for metadata storage, filtering, result output, and reserved field protection.
10. Update `docs/python-api.md` and `docs/architecture.md`.

## Tests

Add or update tests:

- `tests/test_store.py`
  - dynamic `ext_` metadata can be stored
  - metadata can be returned when requested
  - metadata can be filtered with `filter_expr`

- `tests/test_core.py`
  - metadata provider is called per file
  - metadata appears on indexed chunks
  - existing ranking result content remains unchanged

- New focused unit test if needed:
  - metadata sanitizer rejects reserved fields
  - metadata sanitizer rejects non-prefixed external keys

## Compatibility

Backward compatibility expectations:

- Existing `MemSearch(...)` calls continue to work.
- Existing `search(...)` calls continue to return the same default fields.
- Existing CLI commands continue to work.
- Existing collections remain usable because dynamic fields are optional.

Potential compatibility risk:

- Milvus behavior for returning dynamic fields may vary by version and backend. Prefer explicit output field lists and test across deployment modes.

## Open Questions

- Should non-`ext_` metadata keys be rejected or auto-prefixed?
- Should `ext_metadata_json` be allowed even though it is less filterable?
- Should CLI expose `--filter`, or should raw filters remain Python/server-only?
- Is metadata-only refresh needed in the first implementation, or is `force=True` acceptable?
