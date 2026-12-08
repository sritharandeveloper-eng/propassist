# Roadmap

PropAssist is delivered in ten milestones. Each has a **scope** (what ships), the **key concepts** the design relies on, and a **done when** (the measurable finish line). A milestone is merged to `main` and tagged only when its "done when" is met and its entry in `LEARNINGS.md` is written.

| Milestone | Focus | Tag |
| --- | --- | --- |
| 1 | LLM basics lab | `m1` |
| 2 | Tool calling from scratch | `m2` |
| 3 | RAG, basic to advanced | `m3` |
| 4 | LangChain agent | `m4` |
| 5 | LangGraph multi-agent system | `m5` |
| 6 | Observability with Langfuse | `m6` |
| 7 | Evals and CI quality gate | `m7` |
| 8 | Guardrails and red-teaming | `m8` |
| 9 | Production on Azure + Microsoft Foundry | `m9` |
| 10 | Enterprise features | `m10` |

## Milestone 1: LLM basics lab

- **Scope:** Azure OpenAI client and settings; token counting and cost estimation; a temperature experiment; a large vs small model comparison on quality, latency and cost; an embeddings similarity lab.
- **Key concepts:** tokens and cost, embeddings and cosine similarity, attention, context windows, temperature and top-p, pre-training vs fine-tuning vs RLHF, hallucination.
- **Done when:** every lab runs against Azure OpenAI, results are recorded, and each finding is written up in `LEARNINGS.md`.

## Milestone 2: Tool calling from scratch

- **Scope:** `check_availability` and `calculate_payment_plan` tools over synthetic unit data; Pydantic schemas for tool arguments and the final answer; a hand-written agent loop with a step limit. No frameworks.
- **Key concepts:** message roles, tool calling (the model requests, the code executes), JSON schema, structured output, the ReAct pattern.
- **Done when:** "Show me 2-bedroom units under AED 2M and a 5-year plan with 20% down" calls both tools correctly and returns validated JSON.

## Milestone 3: RAG, basic to advanced

- **Scope:** seven versions, each scored on a golden question set: naive chunks; structure-aware chunking with metadata; metadata filters; hybrid search (keyword + vector) on Azure AI Search; semantic ranking; query rewriting; citations with an "I don't know" fallback.
- **Key concepts:** the RAG pipeline, chunking trade-offs, embedding models, Reciprocal Rank Fusion, semantic ranking, RAG vs fine-tuning vs long context, debugging retrieval vs generation.
- **Done when:** the README shows a score per version and why each change helped or didn't.

## Milestone 4: LangChain agent

- **Scope:** rebuild the Milestone 2 agent with LangChain, adding the RAG retriever as a tool, side by side with the hand-written loop.
- **Key concepts:** model wrappers, message types, tool decorators, structured output, streaming, and what a framework hides.
- **Done when:** both versions pass the same test questions.

## Milestone 5: LangGraph multi-agent system

- **Scope:** typed state; a supervisor routing to a knowledge agent and a sales agent; checkpointed short-term memory; long-term buyer preferences; human approval before `book_viewing`; the RAG pipeline as a subgraph; streaming.
- **Key concepts:** workflows vs agents, state, nodes and conditional edges, supervisor and swarm patterns, checkpoints and threads, interrupts, recursion limits, MCP.
- **Done when:** a 10-turn conversation works end to end, including a booking that pauses for approval and resumes.

## Milestone 6: Observability with Langfuse

- **Scope:** traces for every node, model call, tool call and retrieval; session and user tags; versioned prompts; dashboards for cost per conversation, p95 latency and tool errors.
- **Key concepts:** traces, spans and generations, OpenTelemetry, prompt versioning, root-cause analysis from traces.
- **Done when:** any bad answer can be traced to the failing step in under two minutes.

## Milestone 7: Evals and CI quality gate

- **Scope:** a golden dataset of about 60 cases; retrieval, generation, calculation, agent-path and safety metrics; an LLM judge calibrated against human labels; experiments before and after each change; an eval stage in CI; online evaluation of live traces.
- **Key concepts:** offline vs online evals, golden datasets, LLM-as-judge and its biases, RAG metrics, agent trajectory evaluation, evals as regression tests.
- **Done when:** eval results are in the README, and one pull request was blocked by the eval gate and then fixed.

## Milestone 8: Guardrails and red-teaming

- **Scope:** prompt injection and jailbreak detection, PII masking, topic scope, indirect-injection tests with a poisoned document, tool allow-lists and argument validation, human approval for write actions, groundedness and schema checks, rate limits and cost caps; a red-team set of about 30 attacks in the eval suite.
- **Key concepts:** direct vs indirect injection, defence in depth, least privilege for tools, the OWASP Top 10 for LLM Applications, safety vs false refusals, responsible AI.
- **Done when:** the red-team block rate and false-refusal rate are published, and the poisoned document is ignored.

## Milestone 9: Production on Azure + Microsoft Foundry

- **Scope:** FastAPI with streaming, caching, retries and model fallback; Docker; Azure Container Apps; Key Vault and managed identity; monitoring. A second version of the knowledge agent on Microsoft Foundry Agent Service with Azure AI Search, Content Safety and Foundry evaluations, compared with the LangGraph build.
- **Key concepts:** streaming, exact vs semantic caching, fallbacks, containers and scaling, managed identity, build vs platform trade-offs.
- **Done when:** a public demo is live with real cost and latency figures, and both versions answer the same golden set.

## Milestone 10: Enterprise features

- **Scope:** vendor invoice and delivery note extraction with Azure AI Document Intelligence and Azure OpenAI, with human review below a confidence threshold; Entra ID roles with security trimming in search; tool permissions in code; an append-only audit log; incremental indexing and load testing; SAST, SCA and DAST in the pipeline.
- **Key concepts:** prebuilt vs custom extraction models, confidence thresholds, role-based access control, audit and compliance, scaling search, application security testing.
- **Done when:** extraction accuracy, access-control tests and load-test results are in the README, and every security check passes.