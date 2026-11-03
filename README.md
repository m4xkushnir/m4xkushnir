<div align="center">

# Maxim Kushnir

**Backend and systems engineer.** Deterministic, event-sourced backends in async Python, and Rust when a benchmark says it's worth it.

[![Ventute](https://img.shields.io/badge/Ventute-sole%20engineer%20since%202022-0969da?style=flat-square)](https://ventute.com) [![LinkedIn](https://img.shields.io/badge/LinkedIn-Maxim%20Kushnir-0a66c2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/maxim-kushnir-7a78993a2/) ![Location](https://img.shields.io/badge/Varese%2C%20Italy%20%E2%86%92%20Birmingham%2C%20UK-Nov%202026-555?style=flat-square) ![Languages](https://img.shields.io/badge/speaks-English%20%C2%B7%20Italian%20%C2%B7%20Ukrainian-555?style=flat-square)

<br>
<img src="https://skillicons.dev/icons?i=python,rust,cpp,fastapi,postgres,redis,docker,kubernetes,terraform,prometheus,grafana,java&perline=12" alt="Python, Rust, C++, FastAPI, PostgreSQL, Redis, Docker, Kubernetes, Terraform, Prometheus, Grafana, Java">
<br><br>

</div>

Since December 2022 I've been the only engineer on [Ventute](https://ventute.com), an AI business-simulation platform in production with real users. I designed and wrote the whole backend, from the simulation kernel to deployment and monitoring. More recently I've been building security and evaluation tools for AI agents, starting with [honeyrun](https://github.com/m4xkushnir/honeyrun).

I like systems you can check. If something happened, you should be able to replay it and get the same result. If a rule matters, the code should make it impossible to break, so you aren't relying on a test to catch it. Most of my work on Ventute comes back to that.

I studied Business alongside Maths and Computer Science at A-level, and Ventute is really a financial and business model that has to stay consistent turn after turn. That's a big part of why I'm interested in fintech.

---

## Projects

| Project | What it does |
|---|---|
| **[honeyrun](https://github.com/m4xkushnir/honeyrun)** <br> [![stars](https://img.shields.io/github/stars/m4xkushnir/honeyrun?style=flat-square&label=%E2%98%85)](https://github.com/m4xkushnir/honeyrun/stargazers) | Runs an untrusted repo, npm or PyPI package, or MCP server in a sandbox full of fake keys and shows what it tried to take. Catches time bombs by replaying the run 45 days later, and answers LOOKS SAFE, UNCLEAR or NOT SAFE. |
| **[findings‑triage](https://github.com/m4xkushnir/findings-triage)** | Turns raw Semgrep, Trivy and Gitleaks output into a short list a developer can act on: stable fingerprints, cross-scanner dedup, audited suppressions and replayable reports. |
| **[cs‑agent‑regress](https://github.com/m4xkushnir/cs-agent-regress)** | A deterministic regression harness for LLM customer-service agents, with a failure analysis of 1,368 public τ-bench retail conversations. |
| **[run‑debugger‑evals](https://github.com/m4xkushnir/run-debugger-evals)** | Measures how well an agent skill diagnoses failed agent runs on Haiku, Sonnet and Opus, and which routing rule gets Sonnet-level answers at Haiku cost. |
| **[ventute‑labs](https://github.com/m4xkushnir/ventute-labs)** | Offline tooling for Ventute: scenario generation and output evaluation. |

## Open source

| Project | Change | Status |
|---|---|---|
| **[AnyIO](https://github.com/agronholm/anyio)** | `groupby()` no longer splits identical keys that don't compare equal to themselves ([#1447](https://github.com/agronholm/anyio/pull/1447)) | ![merged](https://img.shields.io/badge/merged-8957e5?style=flat-square) |
| | `lru_cache(None)` no longer silently caps the cache at 128 ([#1446](https://github.com/agronholm/anyio/pull/1446)) | ![in review](https://img.shields.io/badge/in%20review-1f6feb?style=flat-square) |
| **[QueryFlux](https://github.com/lakeops-org/queryflux)** | Access control denies `EXECUTE` and `PREPARE` ([#384](https://github.com/lakeops-org/queryflux/pull/384)), keeps sqlglot off async workers ([#385](https://github.com/lakeops-org/queryflux/pull/385)), ends an executing query exactly once ([#386](https://github.com/lakeops-org/queryflux/pull/386)) | ![merged](https://img.shields.io/badge/merged%20%C3%973-8957e5?style=flat-square) |
| | Keeps capacity leases of running queries on shutdown ([#387](https://github.com/lakeops-org/queryflux/pull/387)) | ![in review](https://img.shields.io/badge/in%20review-1f6feb?style=flat-square) |
| **[RESTHeart](https://github.com/SoftInstigate/restheart)** | Reported two access-control vulnerabilities in per-user read filters and change streams | ![fixed in 9.8.2](https://img.shields.io/badge/fixed%20in-9.8.2-2ea44f?style=flat-square) |
| | Python plugins on GraalPy prototype ([#779](https://github.com/SoftInstigate/restheart/pull/779)), design review on the Python SDK [RFC #759](https://github.com/SoftInstigate/restheart/issues/759) | ![draft](https://img.shields.io/badge/draft-6e7781?style=flat-square) |
| **[Claude Agent SDK (Python)](https://github.com/anthropics/claude-agent-sdk-python)** | Keeps stdin open after `ClaudeSDKClient.connect()` with a message stream ([#1444](https://github.com/anthropics/claude-agent-sdk-python/pull/1444)) | ![in review](https://img.shields.io/badge/in%20review-1f6feb?style=flat-square) |
| **[τ²-bench](https://github.com/sierra-research/tau2-bench)** | The text user simulator waits until an agreed action has actually been completed ([#702](https://github.com/sierra-research/tau2-bench/pull/702)) | ![in review](https://img.shields.io/badge/in%20review-1f6feb?style=flat-square) |
| **[Resend Python SDK](https://github.com/resend/resend-python)** | `HTTPXClient` can use a caller-owned `httpx.AsyncClient` ([#307](https://github.com/resend/resend-python/pull/307)); 401/403 validation errors map to `ValidationError` ([#305](https://github.com/resend/resend-python/pull/305)) | ![in review](https://img.shields.io/badge/in%20review-1f6feb?style=flat-square) |
| **[vLLM](https://github.com/vllm-project/vllm)** | Serves Inkling on SM12x GPUs through the Triton attention fallback ([#51560](https://github.com/vllm-project/vllm/pull/51560)) | ![in review](https://img.shields.io/badge/in%20review-1f6feb?style=flat-square) |

## What I've built at Ventute

**A deterministic simulation kernel.** One event-sourced kernel is the only thing allowed to change state, time and money. Anything unpredictable (random numbers, model output, clock reads) is resolved once and written to an append-only log. A pure reducer folds that log back into state, so any past turn replays bit for bit. Golden tests also check invariants after a snapshot is regenerated, so a bug can't slip in as the new baseline.

**Declarative engine orchestration.** The simulation used to run through a 1,000-line, hand-ordered sequence of engines. I replaced it with 21 engines that each declare their phase, the state they read, the state they own and what they depend on. The order is derived with Kahn's algorithm, and cycles or contradictions are rejected before anything runs. Engines only propose changes; a single writer applies them and checks ownership. It caught real bugs, including an alphabetical tie-break that let one engine overwrite revenue from closed enterprises.

**A native Rust extension (PyO3 + Rayon).** Monte-Carlo forecasting, optimisation and calibration run in Rust with the GIL released. Each rollout derives its random stream from its run index, so results are the same however the threads get scheduled. I also benchmarked porting the event fold to Rust and dropped it, because restructuring the Python version won.

**Release safety and operations.** Prometheus and Grafana across the service and simulation paths, secrets in AWS Secrets Manager, feature flags for engine rollouts, and tenant isolation at the data-access layer. My favourite fix was a canary gate that had been shipped and reviewed but never actually ran, because it treated missing data as a pass. I added a traffic metric, fixed a Prometheus label bug, handled the 0/0 case, and proved the gate worked by deploying a deliberately broken image.

## How I work

- I'd rather make a mistake impossible than detect it later: declared ownership, derived ordering, pure functions.
- I measure before I optimise, and I'll throw work away when the numbers say so.
- When I fix a bug, I look for the rest of its kind. Ventute has a CI-checked list of bug classes for exactly this.

## Standalone examples

Small, runnable versions of patterns from Ventute, with the domain logic taken out:

- [event-driven-replay-kernel](https://github.com/m4xkushnir/event-driven-replay-kernel): async event-sourcing kernel with hash-verified replay
- [deterministic-ai-guardrail](https://github.com/m4xkushnir/deterministic-ai-guardrail): parse, validate and clamp layer between an LLM and application state
- [pyo3-rust-py-bridge](https://github.com/m4xkushnir/pyo3-rust-py-bridge): minimal PyO3 + Rayon extension for parallel CPU-bound work

## Stack

| Area | Tools |
|---|---|
| **Languages** | Python 3.11 (async), Rust, C++, SQL, Java |
| **Backend** | FastAPI, Pydantic v2, async SQLAlchemy, asyncpg, Alembic, GraphQL |
| **Data** | PostgreSQL (Neon), Redis |
| **Infrastructure** | Docker, Kubernetes, Terraform, Prometheus, Grafana, feature flags |
| **Security** | gVisor sandboxing, supply-chain analysis, Semgrep, Trivy, Gitleaks, Sigstore |

## Background

- Cambridge International A-Levels in Mathematics, Computer Science and Business
- ITIS Informatico, technical informatics track (algorithms, data structures, low-level architecture, OOP)
- University of Helsinki: Full Stack Open (grade 5/5), DevOps with Kubernetes, Java Programming I & II
- Harvard CS50's Introduction to AI with Python
- Saylor Academy CS107: C++ Programming
