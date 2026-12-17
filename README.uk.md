# graph-rag-navigator

[English](README.md) · [Українська](README.uk.md)

[![CI](https://github.com/txltedxgod/graph-rag-navigator/actions/workflows/ci.yml/badge.svg)](https://github.com/txltedxgod/graph-rag-navigator/actions/workflows/ci.yml)
![License: MIT](https://img.shields.io/badge/License-MIT-3DA639.svg)

In-memory граф знань та GraphRAG REST API на **FastAPI** (`graph_rag/api.py`) із підтримкою `multi_hop_search`, пошуку найкоротшого шляху BFS, ітеративного `pagerank_centrality` та `subgraph_query`.

## Ключові особливості

- **Чітка структура на Python** — основні компоненти зосереджені в `.ruff_cache/ (0.17.5, CACHEDIR.TAG)`.
- **Автоматична перевірка** — локальні тести та GitHub Actions CI.
- **HTTP API** — надає `6` маршрутів, зокрема `GET /health`.

---

## Архітектура

```mermaid
flowchart LR
    CLI[Клієнт / HTTP] --> API[FastAPI / Точка входу]
    API --> SVC[Основна логіка та сховище]
```

## Структура проєкту

```text
.ruff_cache/ (0.17.5, CACHEDIR.TAG)
Dockerfile
docker-compose.yml
graph_rag/ (__init__.py, api.py, graph.py)
pyproject.toml
requirements.txt
tests/ (test_graph_rag.py)
```

## Швидкий старт

```bash
pip install -r requirements.txt
uvicorn graph_rag.api:app --host 0.0.0.0 --port 8000
```

### Docker Compose

```bash
docker compose up --build
```

## Ендпоїнти API

- `GET /health`
- `POST /api/v1/triples`
- `POST /api/v1/traverse`
- `POST /api/v1/query`
- `GET /api/v1/path`
- `GET /api/v1/stats`

## Тестування

```bash
ruff check .
pytest -v tests/
```

## Ліцензія

[MIT](LICENSE)
