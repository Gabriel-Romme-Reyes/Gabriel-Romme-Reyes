### Gabriel Romme Reyes — Founding Backend & Applied AI Engineer

Building **production self-hosted GPU LLM inference**, **real-time messaging infrastructure**, and **event-driven revenue systems** on GCP.

- **Portfolio & Architecture Case Studies:** [gabriel-romme-reyes.github.io](https://gabriel-romme-reyes.github.io/)
- **Contact (US Overlap · UTC+8):** `reyes.gabrielromme@gmail.com` · [LinkedIn](https://www.linkedin.com/in/gabriel-romme-reyes-8561a4354/)

#### Measured Production Highlights
| Metric | System |
|---|---|
| **`213×` speedup (`9.1s → 42.7ms`)** | Online partial covering index on a production PostgreSQL CQRS routing query |
| **`$0 / token` external API fees (`100–140 req/min`)** | Fine-tuned `Qwen3-8B` LoRA serving on 4 dedicated GCP T4 GPUs via `llama-server` + blinded 3-judge holdout eval |
| **`660K` assignments / 30 days** | CQRS customer-to-sales routing engine across `120K` customers and `95` reps |
| **`≥229` unique messages / min (`0` dead letters)** | Upstream API gateway, WebSocket ingestion, Pub/Sub normalization, Redis read models & SSE delivery |
| **`STW r = +0.83` / `AVD% r = +0.67`** | Personal R&D multi-agent FFmpeg + Whisper + Vision LLM short-form video & retention forensics pipeline |

#### Featured Clean-Room Reference Architecture
- **[`transactional-ai-agent-outbox`](https://github.com/Gabriel-Romme-Reyes/transactional-ai-agent-outbox)** — Production FastAPI + PostgreSQL `SKIP LOCKED` transactional outbox, fail-closed human-takeover locks, deterministic SHA-256 A/B holdouts, and fail-closed LLM safety/abstention gates.

> *Available for direct US startup contracts, founding AI-systems builds, and scoped 2-week production sprints (happy to start on a scoped 1-week paid trial).*
