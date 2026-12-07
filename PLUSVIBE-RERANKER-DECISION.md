# Decision record: separate PlusVibe reranker for Hindsight

**Date:** 2026-12-07  
**Status:** deployed and accepted — English smoke test, Russian↔English mixed-corpus test, live price and key usage recorded below.

Production contract and runtime evidence are recorded in the sibling projects:
- Knowledge Manager: docs/RERANKER-INTEGRATION.md
- Hermes Curator fork: docs/RERANKER-INTEGRATION.md

The separation is intentional:
- Hindsight API owns the reranker and is the only service holding PLUSVIBE_RERANKER_API_KEY.
- Knowledge Manager uses its own CURATOR_LLM_* settings and talks to Hindsight REST.
- Hermes Curator uses HINDSIGHT_BASE_URL / HINDSIGHT_API_KEY to call Hindsight; it does not call PlusVibe rerank directly.

## Configuration and its source of truth

Coolify service environment variables are the first source of truth for this service (Coolify UI → service `hindsight` → Environment Variables). The file `/data/coolify/services/iimetojv5mvhtoffvtuqirrr/.env` is a derived cache written by the platform (mode 0600), not the authoritative store.

Production settings:
~~~dotenv
HINDSIGHT_API_RERANKER_PROVIDER=cohere
HINDSIGHT_API_RERANKER_COHERE_MODEL=qwen3-reranker-8b-rus1
HINDSIGHT_API_RERANKER_COHERE_BASE_URL=https://plusvibeapi.ru/v1/rerank
HINDSIGHT_API_RERANKER_COHERE_API_KEY=${PLUSVIBE_RERANKER_API_KEY}
~~~

**Gap that must be closed:** as of 2026-12-07 14:00 UTC these four keys exist only in the `.env` cache. The Coolify env API for this service returns just `POSTGRES_PASSWORD`, `HINDSIGHT_API_TENANT_API_KEY`, `HINDSIGHT_CP_ACCESS_KEY` and `PLUSVIBE_API_KEY`, and the stored Compose source still carries `HINDSIGHT_API_RERANKER_PROVIDER: rrf`. A Coolify redeploy that regenerates `.env` from those four variables would silently drop the reranker back to `rrf`. Mirror the settings into Coolify env through the standard env-sync path.

The dedicated key is mode 0600 in the cache file and is not in Git. Key ID: cmxdabnyz26nuzy018odts8ka; label: Central Mem - VPS Hindsight - LLM Reranker; allowed model only: qwen3-reranker-8b-rus1.

## Why `cohere` as the provider

In Hindsight 1.3.1, `cohere` plus `HINDSIGHT_API_RERANKER_COHERE_BASE_URL` builds `CohereCompatibleRerankClient` with `rerank_url = base_url` verbatim and `include_top_n=False`, posting `{model, query, documents, return_documents: false}` and reading `results[].index` / `results[].relevance_score`. PlusVibe `/v1/rerank` speaks exactly that shape, so the base URL must be the full `/v1/rerank` path. Alternatives considered: `openrouter` builds its own fixed path (`/api/v1/rerank`) and `siliconflow` appends `/rerank` to `https://api.siliconflow.cn/v1`; neither accepts an arbitrary PlusVibe path without a proxy. `rrf` is rank fusion with no model and would discard cross-encoder quality.

## Acceptance evidence

### English smoke test (provider wiring)

HTTP 200, three documents, indices [0, 2, 1], scores [0.9934, 0.0302, 0.0] — the relevant English document ranked first.

### Russian↔English mixed corpus (2026-12-07)

Bank `rerank-mixed-test`, 8 documents (4 RU, 4 EN, interleaved across travel/food/infra), queried through Hindsight recall with tracing. `reranker` = cross-encoder score 0–1; `final` adds recency/temporal/proof boosts. Every case reports `reranker_type: "cross-encoder"`, proving the PlusVibe endpoint scored the results rather than RRF passing them through.

| # | Query (lang) | Correct doc rank | Correct doc score | Runner-up score | Rerank phase |
| --- | --- | --- | --- | --- | --- |
| 1 | RU: «Куда пользователь планирует поехать в отпуск весной?» | 1 of 4 | 0.99821 (EN: Japan, April) | 0.30319 (RU: SPb, summer) | 2.014 s |
| 2 | RU: «Какой кофе пользователь пьёт каждое утро?» | 1 of 4 | 0.99898 (EN: flat white) | 0.00040 | 0.318 s |
| 3 | EN: "Where is the user planning to travel for vacation in spring?" | 1 of 6 | 0.99636 (EN: Japan, April) | 0.86208 (RU: SPb, summer) | 0.814 s |
| 4 | EN: "How much latency does the reranker add per recall?" | 1 of 6 | 0.99878 (EN: 120 ms) | 0.13752 (RU: reranker cost) | 0.773 s |

What this establishes: cross-lingual retrieval works in the RU→EN direction (cases 1–2, Russian query → English document ranked first); an English query scores the correct Russian document highly (0.862) without letting it displace the correct English document (case 3); scoring separates near-neighbours, e.g. a Russian travel document in the wrong season at 0.303 against 0.998 for the right one (case 1). Caveat: 8 documents and 4 queries — direction and separation, not a ranking-quality benchmark.

Production confirms reranking is live: `GET /metrics` shows `hindsight_recall_phase_duration_seconds{phase="reranking"}` with `_count 22`, `_sum 31.158 s`, and `/health` returns 200 with the database connected while `/version` reports `1.3.1`.

## Cost

Reranker models do not appear in this account's `GET /v1/pricing` at all — 114 entries, re-checked live at 14:20 and 14:37 UTC, no `qwen3-reranker-8b-rus1`, no `bge-reranker`, under every query variant tried (`?kind=rerank`, `?type=rerank`, `?include=all`, `?scope=all`). Reranker price cannot be sourced from `/v1/pricing`; state it as absent rather than quoting it from there.

Two account-scoped sources agree on **6.54 ₽ per 1M input tokens, output 0**:

| Source | Value |
| --- | --- |
| `GET /v1/model-capabilities` → `models[kind=rerank].pricing` | `inputRubPer1M: 6.54`, `outputRubPer1M: 0`, RUB |
| `GET /v1/generations` → `cost_detail.lines[0].ratePerMillion` | `6.54`, `rateBasis: "list"` |

Measured over 34 real recalls: 28,421 rerank input tokens per production-scale recall (~300 candidates + query) → 0.1859 RUB per recall. Minimal 2-document probe: ~356 tokens → 0.0023 RUB. Reference: `bge-reranker` is 3.93 ₽/1M input.

## Key usage

`GET /v1/keys` for cmxdabnyz26nuzy018odts8ka at 2026-12-07 14:37 UTC: `spent` = `spent_total` = 6.16 RUB, `last_used_at` 2026-12-07T14:36:40.466Z, `active: true`, `managed: true`, `allowed_models: ["qwen3-reranker-8b-rus1"]`.

`GET /v1/generations` paginated back to key creation (deduplicated by event id; snapshot 14:37 UTC): **41 billed events, 968,794 tokens, 6.335913 RUB** — all `status: completed`, all `qwen3-reranker-8b-rus1`, none free. Of these, 34 are real Hindsight recalls (966,299 tokens, 6.319595 RUB, 28,421 tokens / 0.185874 RUB on average) and 7 are minimal endpoint probes (2,495 tokens, 0.016317 RUB). Implied rate 6.54 ₽/1M, matching every `cost_detail` line. Roughly half the total was spent by this verification run, not by production.

## Main Hindsight LLM key

The main key remains unchanged and continues to serve the existing main LLM/embedding/VLM/failover roles. Its PlusVibe label change to Central Mem - VPS Hindsight - LLM Main is a dashboard-only follow-up: the key is manually managed (managed=false), so the Partner API cannot rename it, and it must not be rotated as part of this change.

### Language support

The selected PlusVibe model ID is qwen3-reranker-8b-rus1. The underlying Qwen3-Reranker-8B model card describes support for 100+ languages and cross-lingual retrieval/reranking; the rus1 suffix must not be interpreted as a Russian-language-only model. The mixed-corpus test above validates the deployed endpoint in both directions. See https://huggingface.co/Qwen/Qwen3-Reranker-8B.
