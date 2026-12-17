# Amazon Shopping Copilot

An agentic shopping assistant over the Amazon Reviews 2023 and ESCI datasets.

**Stack:** Python 3.11, LangGraph, AWS Bedrock (Claude, Nova, Titan embeddings), OpenSearch, FastAPI, pytest, uv.

## Status
Scaffold only. No application logic yet.

## Roadmap
| Phase | Focus | Deliverables |
|---|---|---|
| 1 | Agents and retrieval | Planner, RAG and tools agents. Hybrid retrieval (BM25 + vector + reranker). Custom MCP servers |
| 2 | Evaluation | RAGAS, LLM-as-judge, regression tests |
| 3 | Specialization | LoRA fine-tuned aspect extractor. GraphRAG |

## Layout
- `src/copilot/` agents, rag, mcp_servers, eval, api, core
- `data/` raw and processed datasets (git-ignored)
- `tests/`, `notebooks/`, `scripts/`, `infra/`
- `docs/` metrics, discussion, decisions
- `.kiro/steering/` product, tech and structure rules

## Setup
```
uv sync
copy .env.example .env
uv run pytest
```

## Docs
- [docs/metrics.md](docs/metrics.md): experiment log
- [docs/discussion.md](docs/discussion.md): per-task notes and open questions
- [docs/decisions.md](docs/decisions.md): final design choices
