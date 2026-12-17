# Product: Amazon Shopping Copilot

An agentic shopping assistant over the Amazon Reviews 2023 and ESCI datasets.

## Goals
- Answer shopping questions with grounded, review-backed evidence.
- Compare products, summarize reviews by aspect, and call tools for live-style lookups.
- Measure quality with repeatable evaluation, not impressions.

## Users
- Shoppers who want help choosing between products.
- Developers and evaluators who run and extend the system.

## Phases
1. **Phase 1: Agents and retrieval.** Multi-agent system (planner, RAG, tools agents) with hybrid retrieval (BM25 + vector + reranker) and custom MCP servers.
2. **Phase 2: Evaluation.** RAGAS, LLM-as-judge, regression tests.
3. **Phase 3: Specialization.** LoRA fine-tuned aspect extractor, plus GraphRAG.

## Principles
- No application logic is written until a task asks for it.
- Every answer must cite retrieved evidence.
- Every experiment is logged in `docs/metrics.md`.
