# Project Structure and Conventions

## Folders
| Path | Rule |
|---|---|
| `src/copilot/agents/` | LangGraph agents: planner, RAG, tools |
| `src/copilot/rag/` | Indexing, hybrid retrieval, reranking |
| `src/copilot/mcp_servers/` | One module per custom MCP server |
| `src/copilot/eval/` | Metrics, RAGAS, judges, regression runners |
| `src/copilot/api/` | FastAPI app and routes only |
| `src/copilot/core/` | Config, clients, shared types, logging |
| `data/raw`, `data/processed` | Datasets. Git-ignored. Never commit data |
| `tests/` | Mirrors `src/copilot/` layout |
| `notebooks/` | Exploration only. No code that production imports |
| `docs/` | Metrics, discussion, decisions |
| `infra/` | AWS and OpenSearch setup files |
| `scripts/` | One-off CLI helpers. Thin wrappers over `src/` |

## Naming
- Files, modules, functions, variables: `snake_case`.
- Classes: `PascalCase`. Constants: `UPPER_SNAKE`.
- Tests: `test_<module>.py`, functions `test_<behavior>`.
- Notebooks: `NN_topic.ipynb` (for example `01_esci_eda.ipynb`).
- Layer rule: `api` may import `agents`; `agents` may import `rag`, `mcp_servers`, `core`. `core` imports nothing from the other packages.

## Required rules
- **After every experiment, append a row to `docs/metrics.md`.**
- **After every task, append to `docs/discussion.md`:** what you built, open questions, and anything you were unsure about.
- **Record final design choices in `docs/decisions.md`.**
- Do not write application logic unless the task asks for it.
