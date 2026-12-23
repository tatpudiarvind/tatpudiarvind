# Arvind Tatpudi

Senior Software Engineer | Applied AI, RAG & MCP Agents | Agent Evals & Guardrails

6+ years building enterprise software in healthcare and regulated environments — C#/.NET, Go, TypeScript/React, Python/FastAPI. Currently at Siemens Healthineers, Bengaluru.

**Open to Senior Software Engineer, Applied AI Engineer, Forward Deployed Engineer and founding-engineer roles in the UK, Europe, Dubai and Singapore with visa sponsorship. 60-day notice period.**

## What I've shipped

- Enterprise RAG assistant: answer time 15 min → 10 sec for 1,500 users, RBAC-filtered retrieval
- Copilot PR review agent: −70% review time across 34 engineers
- MCP defect analyser: 3× faster defect analysis
- Device sync platform: 3,000+ medical devices at 99.5%+ sync reliability

## Open-source projects

### [Agent Evaluation & Guardrails Platform](https://github.com/tatpudiarvind/agent-eval-guardrails-platform)
Test AI agents like production software. Eval suites with deterministic scoring first and LLM judge second, guardrails as code, OWASP LLM red-team pack (10/10), model comparison on quality/cost/latency, run history and regression diffing. Large-sample run: 200 tasks × 5 repeats × 3 configs = 3,000 executions — 100% (n=200, $0/run) vs 91.0% for a large weak-prompt model ($0.48/run). Synthetic templates, deterministic stand-ins — limits stated in the repo.

### [MCP Tool Gateway](https://github.com/tatpudiarvind/mcp-tool-gateway)
Control plane between AI agents and tools: deny-by-default RBAC by tool risk class, human approval workflow, idempotency keys, SQLite audit log, rate limits, injection/traversal guardrails, PII redaction. 76/76 unit+integration tests, 17/17 system tests, large-sample n=11,500 with 0 false positives/negatives and 0 PII leaks.

### [Evidence-Backed Knowledge Assistant](https://github.com/tatpudiarvind/evidence-backed-knowledge-assistant)
Local-first RAG that answers only from your documents, cites document + page/section, and declines when evidence is insufficient. FastAPI, React/TypeScript, PostgreSQL/pgvector. 950+ collected test cases.

## Connect

- LinkedIn: https://www.linkedin.com/in/arvind-tatpudi-071137120
- Portfolio: https://tatpudiarvind.github.io/Portfolio
