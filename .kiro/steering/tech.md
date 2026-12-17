# Tech Stack and Coding Standards

## Stack
- Python 3.11, managed with `uv`.
- LangGraph for agent orchestration.
- AWS Bedrock: Claude, Nova, Titan embeddings.
- OpenSearch for BM25 and vector search.
- FastAPI for the API.
- pytest for tests.
- MCP servers for custom tools.

## Coding standards
- Type hints on every function signature, argument and return.
- Docstrings on every public module, class and function (Google style: summary, Args, Returns, Raises).
- Format and lint with ruff. Line length 100.
- Prefer small pure functions. Keep I/O at the edges.
- Use `pathlib`, not string paths. Use `logging`, not `print`.
- Config comes from environment variables (see `.env.example`). Never hardcode secrets or regions.
- Add dependencies only when a task needs them: `uv add <pkg>`. Heavy libraries go in optional groups.
- Every new module gets a test in `tests/` mirroring its path.
- AWS calls go through one client wrapper in `src/copilot/core/` so they can be mocked.
