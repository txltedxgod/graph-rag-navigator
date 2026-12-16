# graph-rag-navigator

[English](README.md) · [Українська](README.uk.md)

In-memory граф знань та GraphRAG REST API на **FastAPI** (`graph_rag/api.py`) із підтримкою `multi_hop_search`, пошуку найкоротшого шляху BFS, ітеративного `pagerank_centrality` та `subgraph_query`.

---

## Швидкий старт

```bash
pip install -r requirements.txt
uvicorn graph_rag.api:app --host 0.0.0.0 --port 8000
```

### Docker Compose

```bash
docker compose up --build
```

## Тестування та лінтинг

```bash
pip install -r requirements.txt pytest ruff httpx
ruff check .
pytest -v tests/
```

## Ліцензія

[MIT](LICENSE)
