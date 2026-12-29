### Gabriel Romme Reyes — Backend & Applied AI Engineer

Backend systems, real-time messaging infrastructure, and self-hosted LLM pipelines on GCP.

- **Portfolio:** [gabriel-romme-reyes.github.io](https://gabriel-romme-reyes.github.io/)
- **Contact (UTC+8 · daily US overlap):** `reyes.gabrielromme@gmail.com` · [LinkedIn](https://www.linkedin.com/in/gabriel-romme-reyes-8561a4354/)

#### Selected Production Numbers
- **213× query speedup (`9.1s → 42.7ms`)** — online partial covering index on a production PostgreSQL CQRS routing query
- **`$0 / token` external API fees (`100–140 req/min`)** — self-hosted fine-tuned `Qwen3-8B` LoRA served via `llama-server` on 4 GCP T4 GPUs
- **660K routing assignments / 30 days** — CQRS routing & recovery across 120K customers and 95 reps
- **≥229 unique messages / min (`0` dead letters)** — gateway, WebSocket ingestion, Pub/Sub normalization, Redis read models, and SSE delivery

#### Public Reference Code
- **[`chat-automation`](https://github.com/Gabriel-Romme-Reyes/transactional-ai-agent-outbox)** — Clean-room Python / FastAPI / PostgreSQL reference implementation of a split **Policy Brain + Voice Writer** 1-to-1 messaging engine with fail-closed human-takeover locks, `SKIP LOCKED` transactional outbox, and deterministic SHA-256 A/B holdouts.
