# PropAssist

PropAssist is an AI sales and support assistant for **Skyline Living**, a fictional Dubai property developer. It answers buyer questions from brochures and policies with citations, checks unit availability, calculates payment plans and books property viewings with human approval.

> All company names, documents and data in this repo are synthetic.

## Approach

PropAssist is built the way an enterprise AI product is delivered: in milestones, each with a defined scope and a measurable finish line. It starts from direct LLM calls and grows into a production multi-agent system on Azure, with tracing, evaluations and guardrails built in. Each milestone ships as its own branch, pull request and tag, so the history shows every design decision as it was made.

## What it will cover

| Area | Milestone |
| --- | --- |
| LLM fundamentals: tokens, sampling, embeddings | 1 |
| Tool calling from scratch | 2 |
| RAG with hybrid search and citations (Azure AI Search) | 3 |
| LangChain and LangGraph multi-agent system | 4–5 |
| Observability with Langfuse | 6 |
| Evals and a CI quality gate | 7 |
| Guardrails and red-teaming | 8 |
| Production on Azure + Microsoft Foundry | 9 |
| Document extraction, access control, audit logs | 10 |

See [docs/ROADMAP.md](docs/ROADMAP.md) for each milestone's scope and finish line, and [LEARNINGS.md](LEARNINGS.md) for the engineering log: issues found, root causes and fixes.

## Status

| Milestone | Status |
| --- | --- |
| 1. LLM basics | In progress |
| 2–10 | Planned |

## Run it

Coming in Step 3.

## License

MIT