# ADAPTATION MAP — hindsight-memory-router (verified 2026-12-06, read-only audit)

## Critical correction to the GOAL brief

**Router 0.1.28/0.1.29 is ALREADY compatible with Hindsight 1.3.1.** Do NOT rewrite the
REST client. Evidence: `docs/integrations/openclaw.md:7` ("Hindsight 1.3.1 compatibility"),
`memory_router/hindsight.py:42` `_HindsightFeaturesInfo` (all 12 flags of 1.3.1),
`models.py:22` `MemoryItem` already takes `document_id`/`update_mode`/`metadata`,
`PassthroughModel` is `extra="allow"`. Verified against upstream openapi.json (info.version 1.3.1).
Read-only clone for inspection: `/opt/data/cache/scratch/hmr` (HEAD 04856cb, 2026-12-05).

## What already exists — reuse, do not rebuild

| Curator need | Ready-made | Where |
|---|---|---|
| Quarantine of suspicious input | `RouterPolicy._quarantine_retain` + `QuarantineStore.put` | policy.py:815, quarantine_store.py:120 |
| Persistent decision journal (JSONL, append-only) | `quarantine_events` + `append_event_export` + `QUARANTINE_EVENT_EXPORT_PATH` | db.py:56, maintenance.py:168, repository.py:316 |
| Request dedup | `request_dedupe_key`, `request_family_identity` + UNIQUE INDEX | dedupe.py:19/66, db.py:61 |
| "Same single document replace" detection | `replacement_document_id(items)` | dedupe.py:32 |
| Per-(bank, document_id) serialization across replicas | `PostgresConcurrencyLimiter.run(bucket, maximum=1)` via pg_advisory_xact_lock | rate_limit.py:552,407 |
| Secret detection (REJECT) | `scan_request(body, operation="retain")` → findings with `matched`,`reason` (no excerpts) | scan_executor.py:367 |
| Request correlation | `RequestIdMiddleware`, `current_request_id()` → x-request-id | __main__.py:19, hindsight.py:375 |
| Write quotas | `HindsightLimits.consume_retain` | limits.py:51 |

**Missing (your job):** `resolve_target`, 7-outcome classifier, readback/verify, request-level
ingest idempotency, dry-run, `GET /decisions`.

## Phase order (each phase green on `make test`)

1. Pure functions: `curator/targets.py` — `slug()`, `resolve_target(entity)`, `alt_document_id(base, source_ref, text)`. Test: tests/test_curator_targets.py.
2. Read methods on gateway (after `invalidate_memory`, hindsight.py:362): `get_document`, `list_documents`, `list_operations`, `get_operation` — all via existing `_request()`. Test: tests/test_hindsight.py.
3. `curator/inventory.py` (`load_candidate`, `find_related` scoped recall) + `curator/classify.py` (`classify → Decision`). Rules: no doc → CREATE; same source_ref + new fact → UPDATE(replace); kind=log → APPEND always; mentions ≥2 existing ids → LINK; independent source_ref + conflicting value → CONTRADICTION (`alt_document_id`); normalized text equal or facts subset → DUPLICATE; secret/no entity → REJECT.
4. `curator/writer.py`: `execute()` calls `RouterPolicy.retain_bank` (scan→quarantine→quota→ack free). Handle quarantine return `{"queued": True}` → REJECT, upstream_calls=0.
5. `curator/verify.py` readback: get_document 200 + original_text contains input; revision/source_ref match; UPDATE: content_hash changed AND old literal absent from recall (retry ≤60s); async: wait `get_operation(id).status == "completed"`. Do NOT use `history` as proof (empty after sync-replace).
6. `curator/journal.py` (JSONL O_APPEND+fsync, seq index, replay by request_id) + `curator/service.py` `ingest()`: replay-check → protect-bank (403 bank_protected for `hermes`) → scan → resolve → inventory → classify → (dry_run? exit) → serialize → write → verify → journal.
7. Routes/config: `app.py` branch `/v1/curator/` in `dispatch:1002` (pattern `_dispatch_admin:944`); config: `curator_enabled`, `curator_journal_path`, `curator_protected_banks` (default `hermes`), `curator_readback_timeout_ms`; `paths.py:16` route class `curator`; `logging_contract.py` ROUTE_CLASSES/OPERATIONS/EVENTS/REASONS (+`bank_protected` — otherwise field is stripped); openapi/openapi.json 2 paths.

## Trip-wire tests that FAIL on any new route/behavior (update them)

1. `tests/test_openapi_contract.py:7` `EXPECTED_ROUTES` + openapi.json in sync.
2. `tests/integration_contract.py:463` behavior-hash of all `memory_router/**/*.{py,json}` — recompute and patch into `tests/integration/smoke.sh:558` (current marker `25079185e1ae...`).
3. `DIRECT_ROUTE_COVERAGE:48` / `DISPATCH_BRANCH_COVERAGE:60` / `REQUIRED_WORKFLOW_CHECKS:96`.

## Hindsight 1.3.1 gotchas (verified by live spike)

- `RetainRequest.operation_id` (UUID) = only server-side idempotency: same id → no-op, different → 409. Use for async; sync retain ignores it.
- `metadata` values are STRINGS ONLY — write `revision: "1"` not `1`.
- `update_mode=append` joins original_text with `\n`; `replace` is default and wipes old data.
- `GET /operations` has NO `document_id` filter — filter client-side or use operation_id from ack.
- Duplicate retain returns 200 and bumps `updated_at` — prove "zero write" by unchanged `updated_at`, not status code.
- `GET documents/{id}` facade scope = `memory.recall` — do internal readback via `HindsightGateway`, not your own HTTP facade.
- Async retain may return 200 while `GET documents/{id}` still 404s (indexing lag) → wait on operation status.

## Acceptance

Run `ACCEPTANCE-MATRIX.md` (18 scenarios, 133 assertions, library-tested, FAILS=0 on mocks).
Hard guard: `BANK=hermes` must exit 2 (production bank protection). Test bank: `curator-test`.
