# graph-rag-navigator

[English](README.md) · [Українська](README.uk.md)

[![CI](https://github.com/txltedxgod/graph-rag-navigator/actions/workflows/ci.yml/badge.svg)](https://github.com/txltedxgod/graph-rag-navigator/actions/workflows/ci.yml)
![License: MIT](https://img.shields.io/badge/License-MIT-3DA639.svg)

In-memory property Knowledge Graph and GraphRAG REST API (**FastAPI**, `graph_rag/api.py`) supporting cycle-safe `multi_hop_search`, BFS `shortest_path`, iterative `pagerank_centrality`, and `subgraph_query`.

## Highlights

- **Focused Python codebase** — structured around `.ruff_cache/ (0.17.5, CACHEDIR.TAG)`.
- **Automated verification** — includes local checks and GitHub Actions CI.
- **HTTP API** — exposes `6` documented route(s) including `GET /health`.

---

## Architecture

```mermaid
flowchart LR
    CLI[Client / HTTP] --> API[FastAPI / App Entrypoint]
    API --> SVC[Core Logic & Storage]
```

## Project layout

```text
.ruff_cache/ (0.17.5, CACHEDIR.TAG)
Dockerfile
docker-compose.yml
graph_rag/ (__init__.py, api.py, graph.py)
pyproject.toml
requirements.txt
tests/ (test_graph_rag.py)
```

## Quick start

```bash
pip install -r requirements.txt
uvicorn graph_rag.api:app --host 0.0.0.0 --port 8000
```

### Docker Compose

```bash
docker compose up --build
```

## API endpoints

- `GET /health`
- `POST /api/v1/triples`
- `POST /api/v1/traverse`
- `POST /api/v1/query`
- `GET /api/v1/path`
- `GET /api/v1/stats`

## Testing

```bash
ruff check .
pytest -v tests/
```

## License

[MIT](LICENSE)
