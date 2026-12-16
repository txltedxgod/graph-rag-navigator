# graph-rag-navigator

[English](README.md) · [Українська](README.uk.md)

In-memory property Knowledge Graph and GraphRAG REST API (**FastAPI**, `graph_rag/api.py`) supporting cycle-safe `multi_hop_search`, BFS `shortest_path`, iterative `pagerank_centrality`, and `subgraph_query`.

---

## Quick Start

```bash
pip install -r requirements.txt
uvicorn graph_rag.api:app --host 0.0.0.0 --port 8000
```

### Docker Compose

```bash
docker compose up --build
```

## Testing & Linting

```bash
pip install -r requirements.txt pytest ruff httpx
ruff check .
pytest -v tests/
```

## License

[MIT](LICENSE)
