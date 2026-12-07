# MISSION: Knowledge Curator for Hindsight — north star build

## North star (definition of done)

A **reproducible Knowledge Curator** that sits between information sources and a Hindsight
server (v1.3.1), classifies every incoming item into one of 7 operations BEFORE writing,
and verifies the write afterward. The deliverable is a **GitHub repository under the
`n0namer` account** with a runnable quickstart — not a report.

## Hard rules

- **Evidence-based + Native first.** Build on a ready-made project (see Base), adapt it,
  do not write a curator from scratch. Verify every claim by running code/reading logs.
- **Pareto, no overengineering.** Shortest path to the north star. No abstractions, no
  features beyond the 7 operations + readback + journal + dry-run. Minimal diff over the base.
- **Professional practices.** Tests before merge, idempotency, readback, dry-run mode,
  decision journal, retries with backoff. Read-only verifier agents must never edit.
- **Reproducibility.** `docker compose up` or a single install script must bring it up;
  every decision recorded in a JSONL journal.

## Base project (evidence: checked 2026-12-05)

`mickey-kras/hindsight-memory-router` (MIT, active, Docker, v0.1.28). Already has:
REJECT policy at input level, bank routing, request-origin metadata, Hindsight REST client,
container delivery. Missing (your job): `resolve_target` (bank + stable document_id),
classification of the other 6 outcomes, readback/verify.

Fork it under `n0namer` (keep MIT + upstream attribution in README), then implement on top.

## Required behavior (7 outcomes BEFORE write)

1. Inspect content, origin, type, project, temporal context, reliability.
2. Inventory existing banks/documents/ids (Hindsight API).
3. Find semantically close documents and saved facts (scoped recall).
4. Decide: CREATE (new knowledge) / UPDATE (new version of existing) / APPEND (addition)
   / LINK (reference existing) / CONTRADICTION (keep BOTH versions with origin, never
   auto-merge) / DUPLICATE (repeat, do not store) / REJECT (irrelevant or unreliable).
5. Choose the right bank; compute a **stable document_id by convention from the entity**
   (e.g. `svc-<name>`, `project-<slug>`, `infra-registry`, `decisions-<area>`,
   `note-<topic>-<date>`, `log-<area>` with append mode) — NEVER random, NEVER via recall.
6. Store origin: source_ref, observed_at timestamp, revision.
7. Write via Hindsight API, then **readback**: document exists, fields match, and for
   UPDATE also verify the stale value no longer comes back as current from recall.

## Critical constraints

- Hindsight remains the authoritative store; no second knowledge DB.
- No destructive replace without identity check + history preservation.
- Never trust a successful HTTP response as proof of correct storage (readback is mandatory).
- Idempotency: re-submitting the same item → DUPLICATE, no new document.
- Dry-run: full decision path, zero writes.
- Serialize changes per (bank_id, document_id).
- Test against a SEPARATE bank (e.g. `curator-test`), never the production bank `hermes`.
- Never print or commit secrets. Hindsight key is at `/opt/data/.env` (read it, never echo).

## Environment (this VPS)

- Hindsight API: `https://memory.srv1904412.hstgr.cloud` (v1.3.1 — **check the API contract
  yourself** via `/docs` or `/openapi.json`; the base project targeted an older 0.10.x API).
- GitHub: `gh` CLI at `/opt/data/tools/bin/gh`, authed as `n0namer`. Push to a NEW repo
  `n0namer/hindsight-curator` (or a fork if gh can fork the base repo).
- Node 26 + Python 3.14 available. Workdir: `/opt/data/opencode-mission/` (this file's dir).
- Do NOT touch: Coolify services, Hermes config, other containers, production bank.

## Acceptance tests (all must pass, scripted)

1. Duplicate submission → DUPLICATE, no second document.
2. Updated fact, same document_id → UPDATE (replace), old version gone from recall.
3. Contradicting fact → CONTRADICTION: both versions stored, origins preserved.
4. New knowledge → CREATE with convention-derived id.
5. Addition to existing → APPEND.
6. Related knowledge → LINK (explicit reference + origin).
7. Garbage/secret-laden input → REJECT with reason in journal.
8. Every write followed by readback assertion; dry-run writes nothing.
9. Idempotent re-run of the whole suite → same results.

## Teamwork protocol (max parallelism)

Use the teamwork DAG: decompose into 5-6+ parallel subtasks (contract study, fork+setup,
resolve_target, classify, verify/readback, journal/dry-run, tests, README+quickstart).
Refill free slots with queued work immediately. Run the security audit
(`teamwork_security_audit`) before any push. Verify agents (edit:deny) review the diff.
Report: repo URL + commit SHA + test output as proof.
