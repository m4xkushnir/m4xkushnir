# Maxim Kushnir

Backend and systems engineer. I build deterministic, event-sourced backends in async Python, and reach for Rust when a benchmark says it's worth it.

Since December 2022 I've been the sole engineer of [Ventute](https://ventute.com), an AI business-simulation platform in production with real users. I designed and wrote the whole backend, from the simulation kernel to deployment and monitoring. Lately I've also been building security and evaluation tooling for AI agents: what they install, how they fail, and how to tell. I'm based in Varese, Italy, and moving to Birmingham, UK in November 2026.

## About me

What I care about most is systems you can trust: if something happened, you should be able to replay it and get exactly the same result, and if a rule matters, the code should make breaking it impossible rather than hoping a test catches it. Most of my work on Ventute comes back to that idea.

I also like understanding the business side of what I build. I studied Business alongside Maths and Computer Science at A-level, and Ventute is at heart a financial and business model that has to stay consistent turn after turn. That's a big part of why I'm interested in fintech.

I speak English, Italian and Ukrainian.

## What I've built at Ventute

**A deterministic simulation kernel.** One event-sourced kernel is the only thing allowed to change state, time and money. Everything unpredictable, like random numbers, model output and clock reads, is resolved once and written to an append-only log. A pure reducer then folds that log back into state, so any past turn can be replayed bit-for-bit. Golden tests carry invariants that must still hold after a snapshot is regenerated, so a bug can't quietly become the new baseline.

**Declarative engine orchestration.** The simulation used to run through a 1,000-line, hand-ordered sequence of engines. I replaced it with 21 engines that each declare their phase, the state they read, the state they own and what they depend on. The execution order is derived with Kahn's algorithm, and cycles or contradictions are rejected before anything runs. Engines only propose changes; a single writer applies them and checks ownership. This caught real bugs, including an alphabetical tie-break that let one engine silently overwrite revenue from closed enterprises.

**A native Rust extension (PyO3 + Rayon).** Monte-Carlo forecasting, optimisation and calibration run in Rust with the GIL released. Each rollout derives its random stream from its run index, so results are identical however the threads get scheduled. I also benchmarked porting the event fold to Rust, and dropped it: restructuring the Python version was the better trade.

**Release safety and operations.** Prometheus and Grafana across the service and simulation paths, secrets in AWS Secrets Manager, feature flags for engine rollouts, and tenant isolation at the data-access layer. My favourite fix: a canary gate that had been shipped and reviewed but never actually ran, because it treated missing data as a pass. I added a traffic metric, fixed a Prometheus label bug, handled the 0/0 case, and proved the gate works by deploying a deliberately broken image.

## How I work

- I'd rather make a mistake impossible than detect it later: declared ownership, derived ordering, pure functions.
- I measure before I optimise, and I'm happy to throw away work when the numbers say so.
- When I fix a bug, I look for the whole class of bug. Ventute has a CI-checked taxonomy of bug classes for exactly this.

## Projects

- **[honeyrun](https://github.com/m4xkushnir/honeyrun)** ![stars](https://img.shields.io/github/stars/m4xkushnir/honeyrun?style=flat&label=%E2%98%85): run an untrusted repo, npm or PyPI package, or MCP server in a gVisor sandbox full of fake keys, and see what it truly reaches for. It calls every MCP tool, replays the run 45 days in the future to catch time bombs, intercepts HTTPS inside the sandbox, and ends in one line: LOOKS SAFE, UNCLEAR or NOT SAFE. Works with Claude Code, Codex, Cursor and Gemini CLI.
- **[findings-triage](https://github.com/m4xkushnir/findings-triage)**: a triage layer for Semgrep, Trivy and Gitleaks output, with stable fingerprints, cross-scanner dedup, audited suppressions, bounded LLM enrichment and replayable reports.
- **[cs-agent-regress](https://github.com/m4xkushnir/cs-agent-regress)**: a deterministic regression harness for LLM customer-service agents, with a failure analysis of 1,368 public τ-bench retail conversations.
- **[run-debugger-evals](https://github.com/m4xkushnir/run-debugger-evals)**: an eval harness for an agent skill that diagnoses failed agent runs, measuring accuracy, variance, cost and routing across Haiku, Sonnet and Opus on synthetic data.
- **[ventute-labs](https://github.com/m4xkushnir/ventute-labs)**: standalone, offline tooling for Ventute: scenario generation and output evaluation.

## Open source

- **QueryFlux** (multi-engine SQL query router in Rust): access control now denies `EXECUTE` and `PREPARE` ([#384](https://github.com/lakeops-org/queryflux/pull/384)), keeps sqlglot off async workers ([#385](https://github.com/lakeops-org/queryflux/pull/385)) and ends an executing query exactly once ([#386](https://github.com/lakeops-org/queryflux/pull/386)), all merged. Keeping capacity leases of running queries on shutdown is in review ([#387](https://github.com/lakeops-org/queryflux/pull/387)).
- **AnyIO**: fixed `groupby()` splitting identical keys that don't compare equal to themselves ([#1447](https://github.com/agronholm/anyio/pull/1447), merged); `lru_cache(None)` silently capping the cache at 128 is in review ([#1446](https://github.com/agronholm/anyio/pull/1446)).
- **RESTHeart** (SoftInstigate's open-source MongoDB backend): reported two access-control vulnerabilities in per-user read filters and change streams, fixed in the [9.8.2 security release](https://github.com/SoftInstigate/restheart/releases/tag/9.8.2). I also prototyped Python plugins on GraalPy ([#779](https://github.com/SoftInstigate/restheart/pull/779)) and contributed design review to the Python SDK [RFC #759](https://github.com/SoftInstigate/restheart/issues/759).
- **Claude Agent SDK for Python**: keep stdin open after `ClaudeSDKClient.connect()` with a message stream ([#1444](https://github.com/anthropics/claude-agent-sdk-python/pull/1444), in review).
- **τ²-bench**: the text user simulator now waits until an agreed action has actually been completed ([#702](https://github.com/sierra-research/tau2-bench/pull/702), in review).
- **Resend Python SDK**: `HTTPXClient` can use a caller-owned `httpx.AsyncClient` ([#307](https://github.com/resend/resend-python/pull/307)), and 401/403 validation errors map to `ValidationError` ([#305](https://github.com/resend/resend-python/pull/305)), both in review.
- **vLLM**: serve Inkling on SM12x GPUs through the Triton attention fallback ([#51560](https://github.com/vllm-project/vllm/pull/51560), in review).

## Standalone examples

Small, runnable versions of patterns from Ventute, with the domain logic removed:

- [event-driven-replay-kernel](https://github.com/m4xkushnir/event-driven-replay-kernel): async event-sourcing kernel with hash-verified replay
- [deterministic-ai-guardrail](https://github.com/m4xkushnir/deterministic-ai-guardrail): parse, validate and clamp layer between an LLM and application state
- [pyo3-rust-py-bridge](https://github.com/m4xkushnir/pyo3-rust-py-bridge): minimal PyO3 + Rayon extension for parallel CPU-bound work

## Stack

**Languages:** Python 3.11 (async), Rust, C++, SQL, Java
**Backend:** FastAPI, Pydantic v2, async SQLAlchemy, asyncpg, Alembic, GraphQL
**Data:** PostgreSQL (Neon), Redis
**Infrastructure:** Docker, Kubernetes, Terraform, Prometheus, Grafana, feature flags
**Security:** gVisor sandboxing, supply-chain analysis, Semgrep, Trivy, Gitleaks, Sigstore

## Background

- Cambridge International A-Levels in Mathematics, Computer Science and Business
- ITIS Informatico, technical informatics track (algorithms, data structures, low-level architecture, OOP)
- University of Helsinki: Full Stack Open (grade 5/5), DevOps with Kubernetes, Java Programming I & II
- Harvard CS50's Introduction to AI with Python
- Saylor Academy CS107: C++ Programming

[LinkedIn](https://www.linkedin.com/in/maxim-kushnir-7a78993a2/)
