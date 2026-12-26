# LogPulse: LLM-Assisted Log Intelligence Platform

[![CI](https://github.com/samhita18/logpulse/actions/workflows/ci.yml/badge.svg)](https://github.com/samhita18/logpulse/actions/workflows/ci.yml)

**Bosch hackathon · team project**

Logs from real systems come in dozens of formats, and the useful signal (a service starting to fail, an error spreading across components) is buried in millions of lines. LogPulse takes **any log file**, learns how to parse it, finds anomalies, groups them into incidents, forecasts what is about to go wrong, and recommends what an engineer should check, with every claim tied back to evidence in the log.

```
raw log ──► format detection ──► parser (built-in or LLM-learned) ──► Day 1: anomaly detection ──► Day 2: incident intelligence ──► dashboard + advisor
                                                                       (multi-agent, verified)      (correlate · predict · recommend · review)
```

## How it works

### Ingestion: the LLM writes the parser, not the parse
- Built-in parsers for OpenStack, HDFS, BGL, Apache/Nginx, Syslog, Kubernetes, Docker, Java and Python logs.
- For an **unseen format**, an LLM (Mistral, NVIDIA Nemotron or a local Ollama model) is called **once** to propose parsing rules. The rules are validated on held-out lines (≥ 95% by default) and checked for security (bounded regex, ReDoS protection, no executable code). Once they pass, they're stored and reused deterministically, so later uploads of that format make **zero LLM calls**.
- Format drift is detected automatically, and uploading the same format twice reuses the existing parser.

### Day 1: anomaly detection (multi-agent)
A supervisor coordinates ingestion, log-analysis, metric-intelligence and evidence agents (LangGraph):
- event template mining, embeddings and novelty detection on log messages
- windowed metrics per service with baselines from a chronological split
- statistical detectors (robust z-scores) and Isolation Forest
- every anomaly verified against the raw log lines that support it

### Day 2: incident intelligence (multi-agent)
| Agent | Job |
|---|---|
| **Correlation** | Groups anomalies into incidents using shared request IDs and resources (strong evidence), same event type or semantic similarity in a time window, and time proximity (weak). Gives timelines, the possible initiating event and alternative explanations. Causality is always "suggests", never "proves". |
| **Prediction** | Per-service forecasts (naive / EWMA / Holt, **chosen by backtest error**) with uncertainty bands at 1–15 minutes. XGBoost is used **only if it beats a persistence baseline**; otherwise the agent abstains. Risk score 0–100. |
| **Recommendation** | Diagnostics first, then mitigations that need human approval, each with impact, preconditions, risks and a verification step. Actions come only from a 14-playbook knowledge base; the LLM may explain but never invent actions. |
| **Evidence review** | Deterministic checks on every claim: IDs really shared, chronology, no future data, risk recomputed, actions exist in the KB. |
| **Advisor** | Chat Q&A over the results, with citations that are checked against real IDs. Log text is treated as untrusted input. |

A **leakage-free replay mode** (`--as-of <time>`) hides everything after a cutoff, makes predictions, and then scores them against what actually happened.

## Example run: OpenStack logs from Loghub

On `openstack_normal1.log` from the public [Loghub](https://github.com/logpai/loghub) dataset (52,311 records). Full reports are in [`examples/`](examples/).

| Stage | Result |
|---|---|
| Day 1 | **13 verified anomalies** across nova-api, nova-compute and nova-scheduler |
| Day 2 | **8 incidents** (1 multi-service). Top: HTTP 5xx spike in nova-api, critical, high confidence, linked by shared request IDs |
| Recommendations | 8 action plans, 47 actions |
| Evidence review | **56 of 56** findings verified |
| End to end | about 4.5 minutes, with LLM |

## My role

Built as a team for the Bosch hackathon. We designed the architecture together and worked across the platform as a team. My main focus was the **Day 2 incident-intelligence layer**: the correlation, prediction, recommendation, evidence-review and advisor agents, the forecasting module, the LangGraph workflow, and the Day 2 API, dashboard and tests.

## Run it

```bash
cp .env.example .env          # add an LLM key, or leave it empty to run without an LLM
docker compose up --build     # frontend :3000 · API :8000/docs · PostgreSQL · Redis
```

Without Docker: `./scripts/run_local.sh` (SQLite and local background tasks).
Command line: `python scripts/demo_day2_analysis.py --input <log file>`, which runs raw log → Day 1 → Day 2.
Tests: `cd backend && python -m pytest -q`. They run on real Loghub samples included in the repo, so no download is needed: 43 pass and 1 is skipped. The skipped one checks the parser on the complete 52,312-line OpenStack file; put `openstack_normal1.log` from Loghub in `data/raw/` to run it too.

More detail is in [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md) and [`docs/DAY2.md`](docs/DAY2.md).

## Stack

Python · FastAPI · LangGraph · SQLAlchemy · PostgreSQL / SQLite · Redis + RQ · scikit-learn (Isolation Forest) · XGBoost · pytest · Next.js · TypeScript · Tailwind · Docker · Mistral / NVIDIA Nemotron / Ollama

## Contact

[LinkedIn](https://linkedin.com/in/harisamhita) · hari.samhita18@gmail.com
