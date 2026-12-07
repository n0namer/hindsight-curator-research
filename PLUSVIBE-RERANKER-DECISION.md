# Decision record: separate PlusVibe reranker for Hindsight

**Date:** 2026-12-07  
**Status:** deployed; multilingual acceptance and live pricing evidence pending.

Production contract and runtime evidence are recorded in the sibling projects:
- Knowledge Manager: docs/RERANKER-INTEGRATION.md
- Hermes Curator fork: docs/RERANKER-INTEGRATION.md

The separation is intentional:
- Hindsight API owns the reranker and is the only service holding PLUSVIBE_RERANKER_API_KEY.
- Knowledge Manager uses its own CURATOR_LLM_* settings and talks to Hindsight REST.
- Hermes Curator uses HINDSIGHT_BASE_URL / HINDSIGHT_API_KEY to call Hindsight; it does not call PlusVibe rerank directly.

Production settings:
~~~dotenv
HINDSIGHT_API_RERANKER_PROVIDER=cohere
HINDSIGHT_API_RERANKER_COHERE_MODEL=qwen3-reranker-8b-rus1
HINDSIGHT_API_RERANKER_COHERE_BASE_URL=https://plusvibeapi.ru/v1/rerank
HINDSIGHT_API_RERANKER_COHERE_API_KEY=${PLUSVIBE_RERANKER_API_KEY}
~~~

The dedicated key is stored only in the live Hindsight .env on VPS, mode 0600. It is not stored in Git. Key ID: cmxdabnyz26nuzy018odts8ka; label: Central Mem - VPS Hindsight - LLM Reranker; allowed model only: qwen3-reranker-8b-rus1.

Initial functional smoke test: HTTP 200, indices [0,2,1], scores [0.9934,0.0302,0.0], relevant English document ranked first. This is only an English smoke test, not proof of Russian↔English cross-language quality.

Price is deliberately marked unverified until the account's live GET /v1/pricing result or billed usage is captured. Do not invent a rate based on another provider's Qwen pricing.

Main Hindsight LLM key remains unchanged and continues to serve the existing main LLM/embedding/VLM/failover roles. Its PlusVibe label change to Central Mem - VPS Hindsight - LLM Main is a separate dashboard-only follow-up because the key is manually managed and cannot be renamed through the Partner API.

### Language support

The selected PlusVibe model ID is qwen3-reranker-8b-rus1. The underlying Qwen3-Reranker-8B model card describes support for 100+ languages and cross-lingual retrieval/reranking; the rus1 suffix must not be interpreted as a Russian-language-only model. This model-family capability is not a substitute for validating the provider's deployed endpoint with Russian↔English examples. See https://huggingface.co/Qwen/Qwen3-Reranker-8B.
