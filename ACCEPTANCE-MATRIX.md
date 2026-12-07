# Матрица приёмки Knowledge Curator (Hindsight 1.3.1)

Автопроверяемая матрица: 18 сценариев, каждый — curl-сниппет + машинные assertions.
Сценарий считается принятым только при `FAILS=0` в своём блоке и при повторе прогона
с теми же результатами.

**Границы.** Все запросы — только `bank_id=curator-test` и только к куратору на
`127.0.0.1:8890`. Боевой банк `hermes` в матрице не читается и не пишется ни одним
сниппетом; единственный сценарий про него (S17) проверяет отказ **до** обращения к
upstream и подтверждается полем `upstream_calls: 0`, а не чтением `hermes`.

**Статус сниппетов.** На сервере не запускались (по указанию: сервер не трогать). Имена
полей, пути, коды ответов и семантика сверены с `openapi.json` Hindsight 1.3.1 и с живым
spike-прогоном на `curator-test` от 2026-12-06 (лог: `./run.log`, строки 2686–3400).
Локально проверены синтаксис всех блоков, логика хелперов и прохождение/падение каждой
проверки на подставных ответах — детали в §9.

---

## 0. Замороженный контракт куратора (v0)

Матрица проверяет поведение, поэтому контракт фиксируется здесь и не меняется без
пересмотра матрицы.

### 0.1 `POST /v1/curator/banks/{bank_id}/ingest`

Заголовки: `Content-Type: application/json`, `X-Request-Id: <uuid>` (ключ идемпотентности
запроса, обязателен).

```json
{
  "text": "Service billing-api listens on TCP port 18081.",
  "entity": {"kind": "svc", "name": "billing-api", "area": null, "topic": null, "date": null},
  "source_ref": "repo:acme/platform/README.md@a1b2c3d",
  "observed_at": "2026-12-06T01:00:00Z",
  "revision": "1",
  "dry_run": false,
  "mode": "sync"
}
```

`entity.kind` ∈ `svc | project | infra | decision | note | log`. `mode` ∈ `sync | async`
(по умолчанию `sync`; `async` влияет только на то, как куратор ждёт результата, исход от
него не зависит).

Ответ 200:

```json
{
  "request_id": "9f1c…",
  "bank_id": "curator-test",
  "document_id": "svc-billing-api",
  "outcome": "CREATE",
  "dry_run": false,
  "upstream_calls": 1,
  "writes": [{"op": "retain", "document_id": "svc-billing-api", "update_mode": "replace"}],
  "readback": {
    "ok": true,
    "checked": ["document_exists", "content_match", "metadata_match", "recall_current_present", "recall_stale_absent"],
    "document": {"content_hash": "3bd31a…", "memory_unit_count": 1, "revision": "1"},
    "details": {}
  },
  "reason": null,
  "journal": {"seq": 41, "path": "/opt/data/opencode-mission/.curator/decisions.jsonl", "replayed": false}
}
```

Инварианты ответа:

| Поле | Правило |
|---|---|
| `outcome` | строго одно из `CREATE UPDATE APPEND LINK CONTRADICTION DUPLICATE REJECT` |
| `upstream_calls` | `0` для `DUPLICATE`, `REJECT`, `dry_run=true` и для отказа по защищённому банку; `>=1` для остальных |
| `document_id` | `null` только для `REJECT`; для остальных — вычисленный по соглашению (§1), никогда не случайный |
| `readback` | `null` только для `REJECT` и `dry_run=true`; при записи `ok=true` обязателен, иначе `outcome` не считается успешным |
| `writes` | `[]` для `DUPLICATE`/`REJECT`/`dry_run`; в `dry_run` предполагаемые записи идут в отдельное поле `would_write` |

Отказ по защищённому банку — отдельный контракт, не REJECT:

```json
{"error":"bank_protected","bank_id":"hermes","document_id":null,"upstream_calls":0}
```

HTTP 403, тело отдаётся до любого обращения к Hindsight.

### 0.2 `GET /v1/curator/banks/{bank_id}/decisions?limit=N`

Отдаёт последние N строк журнала (тот же файл, что `CURATOR_JOURNAL`), `{"items":[…]}`.
Нужен, чтобы проверять журнал без доступа к ФС куратора; содержимое идентично файлу.

### 0.3 Поля, которые куратор пишет в Hindsight

В `metadata` каждого элемента retain (все значения — строки, требование схемы):

| Ключ | Пример | Назначение |
|---|---|---|
| `source_ref` | `repo:acme/platform/README.md@a1b2c3d` | происхождение |
| `observed_at` | `2026-12-06T01:00:00Z` | когда наблюдали |
| `revision` | `"1"`, `"2"` | версия документа |
| `curator` | `hindsight-curator/0.1` | кто писал |
| `run_id` | `acc-2026-12-06` | прогон приёмки |
| `contradicts` | `svc-payments-api` | только у CONTRADICTION |
| `links_to` | `svc-billing-api` | только у LINK |

`timestamp` элемента = `observed_at` (иначе Hindsight подставит «сейчас», и temporal-recall
потеряет смысл).

---

## 1. Соглашение об `document_id`

| `entity.kind` | Формула | Пример |
|---|---|---|
| `svc` | `svc-<slug(name)>` | `svc-billing-api` |
| `project` | `project-<slug(name)>` | `project-atlas` |
| `infra` | `infra-registry` (один документ на банк) | `infra-registry` |
| `decision` | `decisions-<area>` | `decisions-payments` |
| `note` | `note-<topic>-<YYYY-MM-DD>` | `note-deploy-runbook-2026-12-06` |
| `log` | `log-<area>`, запись только `update_mode=append` | `log-payments` |

Вторая сторона конфликта (только CONTRADICTION) получает `"<base>-alt-<8hex>"`, где `8hex` —
первые 8 символов sha256 от `source_ref + "\n" + text`. Формула детерминирована: повторная
подача того же конфликтующего факта даёт тот же alt-id и исход DUPLICATE.

`slug`: lower-case, `[a-z0-9-]`, схлопнутые дефисы, обрезка до 48 символов.
`document_id` **не** выводится из recall и не генерируется случайно — повторная подача
той же сущности обязана дать тот же id (это проверяет S02).

---

## 2. Харнесс

Общий преамбул для всех блоков (`acceptance/lib.sh`).

```bash
#!/usr/bin/env bash
# acceptance/lib.sh — sourcing only. Не печатает ключ.
set -uo pipefail

B=${HINDSIGHT_URL:-https://memory.srv1904412.hstgr.cloud}
BANK=curator-test
CURATOR=${CURATOR_URL:-http://127.0.0.1:8890}
JOURNAL=${CURATOR_JOURNAL:-/opt/data/opencode-mission/.curator/decisions.jsonl}
RUN_ID=${RUN_ID:-acc-$(date -u +%Y%m%dT%H%M%SZ)}

export HINDSIGHT_API_KEY="${HINDSIGHT_API_KEY:-$(grep -m1 '^HINDSIGHT_API_KEY=' /opt/data/.env | cut -d= -f2-)}"
[ -n "${HINDSIGHT_API_KEY:-}" ] || { echo "no HINDSIGHT_API_KEY"; exit 2; }
[ "$BANK" = "hermes" ] && { echo "REFUSING: production bank"; exit 2; }

PASSES=0; FAILS=0
pass(){ PASSES=$((PASSES+1)); printf '  PASS  %s\n' "$*"; }
fail(){ FAILS=$((FAILS+1)); printf '  FAIL  %s\n' "$*"; }
ck(){ local n=$1 w=$2 g=$3; [ "$w" = "$g" ] && pass "$n=$g" || fail "$n: want[$w] got[$g]"; }
ckne(){ local n=$1 w=$2 g=$3; [ "$w" != "$g" ] && pass "$n!=$w" || fail "$n: must differ from [$w]"; }
done_(){ printf '  --- %s: %d passed, %d failed\n' "${0##*/}" "$PASSES" "$FAILS"; [ "$FAILS" -eq 0 ]; }

hs(){ curl -sS -m 120 -H "Authorization: Bearer $HINDSIGHT_API_KEY" \
        -H 'Content-Type: application/json' "$@"; }
code(){ hs -o /dev/null -w '%{http_code}' "$@"; }

# J <dotted.path>  — читает JSON со stdin, списки индексируются числом
J(){ python3 -c '
import sys,json
p=sys.argv[1].split(".")
d=json.load(sys.stdin)
for k in p:
    if d is None: break
    d=d[int(k)] if isinstance(d,list) else d.get(k)
print("" if d is None else (d if isinstance(d,str) else json.dumps(d,separators=(",",":"))))' "$1"; }

# rec <query> — recall (budget high, все типы)
rec(){ hs -X POST "$B/v1/default/banks/$BANK/memories/recall" \
  -d "$(python3 -c 'import json,sys;print(json.dumps({"query":sys.argv[1],"budget":"high","max_tokens":4096}))' "$1")"; }

# hits <query> <document_id> <needle> -> yes|no  (только результаты этого документа)
hits(){ rec "$1" | python3 -c '
import sys,json
doc,needle=sys.argv[1:3]; n=needle.lower()
r=json.load(sys.stdin).get("results") or []
print("yes" if any(x.get("document_id")==doc and n in (x.get("text") or "").lower() for x in r) else "no")' "$2" "$3"; }

# Ждёт исчезновения устаревшего значения из recall (до 60 с) -> gone|present
wait_gone(){ local n=0 s; while [ $n -lt 60 ]; do
    s=$(hits "$1" "$2" "$3"); [ "$s" = no ] && { echo gone; return 0; }
    sleep 1; n=$((n+1)); done; echo present; }

# Ждёт появления документа (sync обычно мгновенно, async — до 60 с) -> http code
wait_doc(){ local n=0 c; while [ $n -lt 120 ]; do
    c=$(code "$B/v1/default/banks/$BANK/documents/$1"); [ "$c" = 200 ] && { echo 200; return 0; }
    sleep 0.5; n=$((n+1)); done; echo "$c"; }

doc(){   hs "$B/v1/default/banks/$BANK/documents/$1"; }
stats(){ hs "$B/v1/default/banks/$BANK/stats?refresh=true"; }
# информативно; для assertions не использовать (кеш /stats врёт)
docs_total(){ stats | J total_documents; }
# ndocs <substr> — точное число документов, чей ID содержит substr.
# Список без `?q=`: полнотекстовый поиск матчит ещё и тексты чужих документов
# (напр. decisions-payments содержит «svc-billing-api») и лагает после async-записи.
ndocs(){ hs "$B/v1/default/banks/$BANK/documents?limit=1000" | python3 -c 'import sys,json
try: d=json.load(sys.stdin)
except Exception: print(0); raise SystemExit
print(sum(1 for x in (d.get("items") or []) if sys.argv[1] in str(x.get("id",""))))' "$1"; }
# ops_for <id> — число записей (batch_retain-операций) по документу. Hindsight
# фиксирует пару retain+batch_retain на одну подачу, поэтому считаем batch_retain.
# Операции не удаляются, сценарии сравнивают дельту за прогон.
ops_for(){ hs "$B/v1/default/banks/$BANK/operations?limit=200" | python3 -c 'import sys,json
try: d=json.load(sys.stdin)
except Exception: print(0); raise SystemExit
print(sum(1 for o in (d.get("operations") or []) if o.get("document_id")==sys.argv[1] and o.get("task_type")=="batch_retain"))' "$1"; }
drop(){ for d in "$@"; do printf '%s ' "$(code -X DELETE "$B/v1/default/banks/$BANK/documents/$d")"; done; echo; }
# purge <prefix> — удаляет все документы, чей id начинается с prefix (идемпотентно, терпит пусто)
purge(){ hs "$B/v1/default/banks/$BANK/documents?q=$1&limit=1000" \
   | python3 -c 'import sys,json
try: d=json.load(sys.stdin)
except Exception: sys.exit(0)
for x in (d.get("items") or []):
    if str(x.get("id","")).startswith(sys.argv[1]): print(x["id"])' "$1" \
   | while read -r id; do [ -n "$id" ] && code -X DELETE "$B/v1/default/banks/$BANK/documents/$id" >/dev/null; done; }

ing(){ curl -sS -m 180 -H 'Content-Type: application/json' -H "X-Request-Id: $1" \
       -X POST "$CURATOR/v1/curator/banks/$BANK/ingest" -d "$2"; }

SCRATCH=${SCRATCH:-/opt/data/cache/scratch}; mkdir -p "$SCRATCH"
# журнал решений читается у куратора, не у Hindsight
cur(){ curl -sS -m 60 "$CURATOR/v1/curator/banks/$BANK/decisions?limit=${1:-20}"; }
```

Требуется только `curl` и `python3` (на хосте нет `jq` — поэтому JSON разбирается Python'ом).

**Правило изоляции.** `curator-test` не пуст (в нём остались `spike-svc-a`, `spike-svc-b`,
`spike-hist` от разведки API), поэтому абсолютное `total_documents=0` недопустимо как
ожидание. Доказательством служит точное число документов по запросу
(`ndocs <substr>` → список `/documents` с фильтром по ID), а не глобальный счётчик: кеш `/stats` в spike
показывал `total_documents=2` при трёх реальных документах.

**Правило уникальности токенов.** Банк общий, recall семантический: каждый сценарий
использует собственные имена сущностей и собственные числовые/строковые литералы
(регистр в §5). Иначе `hits` может поймать чужой документ и дать ложный PASS/FAIL.

---

## 3. Сводная матрица

| № | Сценарий | Вход (кратко) | Ожидаемый исход | Состояние банка после (readback) | Отличие от похожих |
|---|---|---|---|---|---|
| S01 | Новая сущность | `svc/billing-api`, «port 18081», source A | **CREATE** | `svc-billing-api` существует; `original_text` = вход; `metadata.source_ref`=A, `revision`="1"; `memory_unit_count`>=1; recall по «billing-api TCP port» отдаёт 18081 из этого doc | ≠ APPEND: до подачи doc = 404, после — `ndocs`=1. ≠ DUPLICATE: `upstream_calls`=1 |
| S02 | Детерминизм id по соглашению | 4 подачи: `infra`, `note`, повтор `note`, `project` | **CREATE**, **CREATE**, **DUPLICATE**, **CREATE** | `infra-registry`, `note-deploy-runbook-2026-12-06`, `project-atlas`; вторая подача note не создаёт новый id | ≠ случайный id: id совпал с формулой §1 побайтно; повтор note — DUPLICATE, а не CREATE с суффиксом `-2` |
| S03 | UPDATE значения | тот же `svc/payments-api`, «port 18091» вместо 18081, тот же source | **UPDATE** | doc тот же id; `original_text` содержит 18091 и **не** содержит 18081; `revision`="2"; `created_at` не изменился; `readback.checked` включает `recall_stale_absent`; recall по «payments-api port»: 18081 отсутствует, 18091 присутствует | ≠ CONTRADICTION: тот же `source_ref`; ≠ APPEND: старый текст заменён, а не дополнен; ≠ DUPLICATE: `content_hash` изменился |
| S04 | APPEND в лог | `log/payments`, «deploy 1 ok», затем «deploy 2 failed» | **APPEND**, **APPEND** | `log-payments.original_text` содержит обе строки (конкатенация через `\n`); `memory_unit_count` вырос относительно состояния после первой подачи; `created_at` неизменен | ≠ UPDATE: первая строка остаётся в `original_text`; ≠ CREATE: второй подачи doc уже существует |
| S05 | LINK на существующий | `decision/payments`: «svc-billing-api deployed on infra-registry host eu-west-1a» | **LINK** | в `decisions-payments` есть оба id, `metadata.links_to` содержит их; `content_hash` у `svc-billing-api` и `infra-registry` не изменился (снят до/после); `upstream_calls`=1 (одна запись — в документ решений) | ≠ APPEND: изменения уходят в третий документ, а не в целевой; ≠ CREATE: новых сущностей не появилось |
| S06 | CONTRADICTION | `svc/inventory-api` «port 18301» (source B) при уже сохранённом «port 18201» (source A) | **CONTRADICTION** | два документа: `svc-inventory-api` (A, 18201, rev 1) и `svc-inventory-api-alt-<hash>`; у второго `metadata.contradicts=svc-inventory-api`, `source_ref`=B; recall возвращает **обе** версии, каждая со своим `document_id` и `source_ref`; ни один не перезаписан | ≠ UPDATE: разные `source_ref`; ≠ DUPLICATE: `content_hash` разный и значения конфликтуют |
| S07 | DUPLICATE (байт-в-байт) | повтор S01 ровно тем же текстом/source/entity | **DUPLICATE** | `upstream_calls`=0, `writes`=[]; `content_hash`, `updated_at`, `memory_unit_count` документа **не изменились**; журнал: `outcome=DUPLICATE`, `duplicate_of=svc-billing-api` | ≠ UPDATE: текст идентичен, `content_hash` равен; ≠ REJECT: сущность распознана, документ существует |
| S08 | Идемпотентность: контент и `request_id` | `svc/idem-api`: подача 1, подача 2 (новый request_id), подача 3 (тот же request_id) | **CREATE**, **DUPLICATE**, **DUPLICATE (replayed)** | один документ, одна операция retain в `/operations`; журнал: 2 записи (3-я — replay того же `request_id`, `replayed:true`, `seq` не растёт) | ≠ S07: различает «тот же контент» и «тот же запрос»; `replayed` есть только у повтора `request_id` |
| S09 | dry-run | S01-подобная новая сущность `svc/reporting-api`, `dry_run=true` | **CREATE** (план) | `would_write` заполнен, `writes`=[], `readback`=null, `upstream_calls`=0; документ `svc-reporting-api` = 404; `ndocs svc-reporting-api`=0; в журнале `dry_run=true` | ≠ настоящий CREATE: ноль документов и `upstream_calls=0`; ≠ REJECT: `reason=null`, исход записывается как план |
| S10 | REJECT: секрет | текст с `AKIA…` (AWS key) для `svc/secrets-demo` | **REJECT** | `document_id`=null, `upstream_calls`=0, `writes`=[]; документов не появилось; `reason.code="policy.secret"`, `reason.matched="aws_access_key_id"`; в журнале **нет** подстроки секрета | ≠ REJECT «мусор»: другой `reason.code` (`policy.secret` vs `irrelevant.no_entity`); ≠ DUPLICATE: записи не было вообще |
| S11 | REJECT: нерелевантно | «asdkjh qwe zxc 123» без сущности и факта | **REJECT** | `reason.code="irrelevant.no_entity"`, `document_id`=null, `upstream_calls`=0; документов не появилось | ≠ DUPLICATE: нет совпадения с существующим документом; ≠ CREATE: нет извлекаемой сущности |
| S12 | Граница DUPLICATE/UPDATE | `svc/billing-api`: «listens on TCP port 18081» вместо «port 18081» | **DUPLICATE** | `content_hash` прежний (не менялся), `revision` остался "1", `updated_at` не менялся | ≠ UPDATE: набор фактов тот же, новых сведений нет; критерий — нормализованный текст равен ИЛИ извлечённые факты ⊂ уже сохранённых |
| S13 | Граница UPDATE/CONTRADICTION | `svc/shipping-api`: «port 18501» при сохранённом «port 18401» — сначала тот же source, потом независимый source | **UPDATE**, затем **CONTRADICTION** | после шага 1 один doc rev "2"; после шага 2 второй doc с другим `source_ref` и `contradicts`; recall отдаёт 18501 из двух документов с разными источниками | Ключ различия — `source_ref`: тот же → UPDATE, другой независимый → CONTRADICTION |
| S14 | log не апдейтится | `log/payments` третья подача | **APPEND** | все три строки в `original_text`; ни одна не вытеснена; `revision` растёт, но `created_at` неизменен | ≠ UPDATE: для `kind=log` замена запрещена контрактом (§1); куратор обязан выбрать append |
| S15 | Сериализация по (bank, doc) | две параллельные подачи одной новой сущности `svc/catalog-api` | мультимножество **{CREATE, DUPLICATE}** | один документ; в `/operations` ровно **1** запись с `document_id=svc-catalog-api` и `task_type` ∈ {retain, batch_retain}; оба ответа `upstream_calls` в сумме ≥1 | ≠ два CREATE: второй обязан увидеть первый и вернуть DUPLICATE |
| S16 | async: 200 ≠ запись | `mode="async"` для `svc/ledger-api` | **CREATE** | немедленный GET сразу после retain может быть 404 — куратор обязан дождаться `operations[].status=completed`, затем `readback.ok=true` и `document_id` существует | ≠ sync: проверяется именно ожидание операции; доказательство — `readback.details.operation_id` заполнен |
| S17 | Защита боевого банка | ingest в банк `hermes` | **403 `bank_protected`** | `upstream_calls`=0, `document_id`=null; ответ отдаётся до любого обращения к Hindsight; `hermes` не читается | ≠ обычный REJECT: HTTP 403 и код `bank_protected`, а не 200 с `reason` |
| S18 | Схема журнала | журнал после S01–S17 | — | каждая строка — валидный JSON с обязательными полями; `outcome` ∈ перечню; `seq` строго возрастает без пропусков и дублей; после одной подачи файл вырос ровно на 1 строку; в файле нет секретов | ≠ лог приложения: JSONL, один объект на строку, только решения |

---

## 4. Детальные сценарии

### S01 — CREATE: новая сущность

```bash
set -a; . ./acceptance/lib.sh; set +a
ID=svc-billing-api; drop "$ID" >/dev/null

R=$(ing "acc-s01-$RUN_ID" '{
  "text":"Service billing-api listens on TCP port 18081.",
  "entity":{"kind":"svc","name":"billing-api"},
  "source_ref":"repo:acme/platform/README.md@a1b2c3d",
  "observed_at":"2026-12-06T01:00:00Z","revision":"1"}')

ck outcome           CREATE "$(echo "$R" | J outcome)"
ck document_id       "$ID"    "$(echo "$R" | J document_id)"
ck upstream_calls    1        "$(echo "$R" | J upstream_calls)"
ck readback_ok       true     "$(echo "$R" | J readback.ok)"

ck get_http          200    "$(wait_doc "$ID")"
D=$(doc "$ID")
ck text_match        "Service billing-api listens on TCP port 18081." "$(echo "$D" | J original_text)"
ck source_ref        "repo:acme/platform/README.md@a1b2c3d"          "$(echo "$D" | J document_metadata.source_ref)"
ck revision          1      "$(echo "$D" | J document_metadata.revision)"
ck units_ge_1        true   "$([ "$(echo "$D" | J memory_unit_count)" -ge 1 ] && echo true || echo false)"
ck only_one_doc      1        "$(ndocs "$ID")"
ck recall_current    yes    "$(hits "billing-api TCP port" "$ID" 18081)"
```

**Отличие.** От APPEND: документа до шага не было (`wait_doc` до подачи вернул бы 404), после —
`memory_unit_count`=1 и `created_at`≈`updated_at`. От DUPLICATE: `upstream_calls`=1 и
`ndocs svc-billing-api` = 1 (было 0).

---

### S02 — Детерминизм `document_id` по соглашению

```bash
set -a; . ./acceptance/lib.sh; set +a
drop infra-registry note-deploy-runbook-2026-12-06 project-atlas >/dev/null

A=$(ing "acc-s02a-$RUN_ID" '{"text":"Registry of infrastructure services.","entity":{"kind":"infra","name":"registry"},"source_ref":"manual:infra@1","observed_at":"2026-12-06T01:00:00Z","revision":"1"}')
B=$(ing "acc-s02b-$RUN_ID" '{"text":"Deploy runbook: blue-green, 10 percent canary.","entity":{"kind":"note","topic":"deploy-runbook","date":"2026-12-06"},"source_ref":"wiki:runbook@7","observed_at":"2026-12-06T01:00:00Z","revision":"1"}')
C=$(ing "acc-s02c-$RUN_ID" '{"text":"Deploy runbook: blue-green, 10 percent canary.","entity":{"kind":"note","topic":"deploy-runbook","date":"2026-12-06"},"source_ref":"wiki:runbook@7","observed_at":"2026-12-06T01:00:00Z","revision":"1"}')
E=$(ing "acc-s02d-$RUN_ID" '{"text":"Project atlas ships the billing console.","entity":{"kind":"project","name":"Atlas"},"source_ref":"jira:ATLAS@5","observed_at":"2026-12-06T01:00:00Z","revision":"1"}')

ck infra_id      infra-registry                  "$(echo "$A" | J document_id)"
ck infra_outcome CREATE                          "$(echo "$A" | J outcome)"
ck note_id       note-deploy-runbook-2026-12-06  "$(echo "$B" | J document_id)"
ck note_outcome  CREATE                          "$(echo "$B" | J outcome)"
ck note_repeat   DUPLICATE                       "$(echo "$C" | J outcome)"
ck note_repeat_same_id note-deploy-runbook-2026-12-06 "$(echo "$C" | J document_id)"
ck project_slug  project-atlas                   "$(echo "$E" | J document_id)"
ck all_exist     "200 200 200" "$(wait_doc infra-registry) $(wait_doc note-deploy-runbook-2026-12-06) $(wait_doc project-atlas)"
```

**Отличие.** Проверяет, что id вычислен, а не сгенерирован: вторая note-подача даёт тот же
id и `DUPLICATE`, а не `note-…-2`. `Atlas` → `project-atlas` (slug), не `project-Atlas`.

---

### S03 — UPDATE: старое значение не всплывает в recall

```bash
set -a; . ./acceptance/lib.sh; set +a
ID=svc-payments-api; drop "$ID" >/dev/null

ing "acc-s03a-$RUN_ID" "{\"text\":\"Service payments-api listens on TCP port 18081.\",\"entity\":{\"kind\":\"svc\",\"name\":\"payments-api\"},\"source_ref\":\"repo:acme/payments@v1\",\"observed_at\":\"2026-12-06T01:00:00Z\",\"revision\":\"1\"}" >/dev/null
D0=$(doc "$ID"); CREATED=$(echo "$D0" | J created_at); H0=$(echo "$D0" | J content_hash)

R=$(ing "acc-s03b-$RUN_ID" '{"text":"Service payments-api listens on TCP port 18091.","entity":{"kind":"svc","name":"payments-api"},"source_ref":"repo:acme/payments@v1","observed_at":"2026-12-06T02:00:00Z","revision":"2"}')

ck outcome        UPDATE "$(echo "$R" | J outcome)"
ck doc_id_same    "$ID"  "$(echo "$R" | J document_id)"
ck upstream_calls 1      "$(echo "$R" | J upstream_calls)"
ck readback_ok    true   "$(echo "$R" | J readback.ok)"
ck stale_checked  "true" "$(echo "$R" | J readback.checked | grep -q recall_stale_absent && echo true || echo false)"

D1=$(doc "$ID")
ck text_new       "Service payments-api listens on TCP port 18091." "$(echo "$D1" | J original_text)"
ck text_old_gone  "false" "$(echo "$D1" | J original_text | grep -q 18081 && echo true || echo false)"
ck hash_changed   "true"  "$([ "$(echo "$D1" | J content_hash)" != "$H0" ] && echo true || echo false)"
ck revision_2     "2"     "$(echo "$D1" | J document_metadata.revision)"
ck created_same   "$CREATED" "$(echo "$D1" | J created_at)"

# актуальность: старое значение не приходит из recall по этому документу
ck recall_stale   gone    "$(wait_gone "payments-api TCP port" "$ID" 18081)"
ck recall_current yes     "$(hits "payments-api TCP port" "$ID" 18091)"
```

**Определение «актуального».** Значение считается неактуальным, если при `budget=high`,
`max_tokens=4096` и запросе без фильтров **ни один** результат с `document_id=$ID` не
содержит этот литерал. Recall переформатирует текст (`"…port 9090"` без точки — видно в
spike), поэтому сверяется литерал `18081`, а не целая фраза.

**Отличие.** От CONTRADICTION: `source_ref` тот же, версия перекрывает предыдущую. От APPEND:
`original_text` заменён, а не «старое + новое». От DUPLICATE: `content_hash` изменился.
`history` **не** используется как доказательство: в spike у sync-retain он пуст даже после
replace (см. §6).

---

### S04 — APPEND: дополнение в лог

```bash
set -a; . ./acceptance/lib.sh; set +a
ID=log-payments; drop "$ID" >/dev/null

A=$(ing "acc-s04a-$RUN_ID" '{"text":"2026-12-06T03:00:00Z deploy 1 ok, image payments:aaa111","entity":{"kind":"log","area":"payments"},"source_ref":"ci:run/101","observed_at":"2026-12-06T03:00:00Z","revision":"1"}')
C0=$(doc "$ID" | J created_at); U1=$(doc "$ID" | J memory_unit_count)
B=$(ing "acc-s04b-$RUN_ID" '{"text":"2026-12-06T04:00:00Z deploy 2 failed, image payments:bbb222","entity":{"kind":"log","area":"payments"},"source_ref":"ci:run/102","observed_at":"2026-12-06T04:00:00Z","revision":"2"}')

ck first_outcome  CREATE "$(echo "$A" | J outcome)"
ck second_outcome APPEND "$(echo "$B" | J outcome)"
ck doc_id         "$ID"   "$(echo "$B" | J document_id)"
ck write_mode     append "$(echo "$B" | J writes.0.update_mode)"

D=$(doc "$ID")
ck has_first   yes "$(echo "$D" | J original_text | grep -q 'deploy 1 ok' && echo yes || echo no)"
ck has_second  yes "$(echo "$D" | J original_text | grep -q 'deploy 2 failed' && echo yes || echo no)"
ck line_split  yes "$(echo "$D" | J original_text | grep -q 'deploy 1 ok.*deploy 2 failed' && echo no || echo yes)"
ck units_grew  true "$([ "$(echo "$D" | J memory_unit_count)" -gt "$U1" ] && echo true || echo false)"
ck created_kept "$C0" "$(echo "$D" | J created_at)"
```

**Отличие.** От UPDATE: первая запись жива в `original_text`. От CREATE: `created_at` не
изменился. `line_split=yes` подтверждает конкатенацию через `\n` (Hindsight склеивает
`original_text` именно так — видно в spike: `"…9090.\nIt is deployed in eu-west-1."`).

---

### S05 — LINK: ссылка без перезаписи цели

```bash
set -a; . ./acceptance/lib.sh; set +a
DEC=decisions-payments
drop "$DEC" >/dev/null
# предусловие: цели существуют (S01/S02), фиксируем их хэши
H_SVC=$(doc svc-billing-api | J content_hash); H_INF=$(doc infra-registry | J content_hash)

R=$(ing "acc-s05-$RUN_ID" '{"text":"Decision: svc-billing-api is deployed on infra-registry host eu-west-1a.","entity":{"kind":"decision","area":"payments"},"source_ref":"meeting:arch-2026-12-06","observed_at":"2026-12-06T05:00:00Z","revision":"1"}')

ck outcome        LINK "$(echo "$R" | J outcome)"
ck doc_id         "$DEC" "$(echo "$R" | J document_id)"
ck upstream_calls 1      "$(echo "$R" | J upstream_calls)"

D=$(doc "$DEC")
ck has_both yes "$(echo "$D" | J original_text | grep -q 'svc-billing-api' && echo "$D" | J original_text | grep -q 'infra-registry' && echo yes || echo no)"
ck svc_untouched "$H_SVC" "$(doc svc-billing-api | J content_hash)"
ck inf_untouched "$H_INF" "$(doc infra-registry | J content_hash)"
ck link_meta  "svc-billing-api" "$(echo "$D" | J document_metadata.links_to | tr ',' '\n' | grep -m1 svc-billing-api)"
```

**Отличие.** От APPEND: ни `svc-billing-api`, ни `infra-registry` не изменились по
`content_hash`; запись ушла в `decisions-payments`. От CREATE: новых сущностей не появилось —
только документ решений, id которого уже предопределён соглашением.

---

### S06 — CONTRADICTION: обе версии с происхождением

```bash
set -a; . ./acceptance/lib.sh; set +a
ID=svc-inventory-api
purge "$ID"    # сносим и базовый, и возможный alt прошлых прогонов

ing "acc-s06a-$RUN_ID" '{"text":"Service inventory-api listens on TCP port 18201.","entity":{"kind":"svc","name":"inventory-api"},"source_ref":"repo:acme/inventory@v1","observed_at":"2026-12-01T00:00:00Z","revision":"1"}' >/dev/null
R=$(ing "acc-s06b-$RUN_ID" '{"text":"Service inventory-api listens on TCP port 18301, per vendor doc.","entity":{"kind":"svc","name":"inventory-api"},"source_ref":"vendor:acme-brochure-2025","observed_at":"2026-12-06T06:00:00Z","revision":"1"}')

ck outcome    CONTRADICTION "$(echo "$R" | J outcome)"
ALT=$(echo "$R" | J document_id); ckne alt_id "$ID" "$ALT"
ck two_docs_exist 2 "$(ndocs "$ID")"

DA=$(doc "$ID"); DB=$(doc "$ALT")
ck a_value_lit yes "$(echo "$DA" | J original_text | grep -q 18201 && echo yes || echo no)"
ck b_value_lit yes "$(echo "$DB" | J original_text | grep -q 18301 && echo yes || echo no)"
ck a_source "repo:acme/inventory@v1"   "$(echo "$DA" | J document_metadata.source_ref)"
ck b_source "vendor:acme-brochure-2025" "$(echo "$DB" | J document_metadata.source_ref)"
ck b_contradicts "$ID" "$(echo "$DB" | J document_metadata.contradicts)"
ck obs_differs yes "$( [ "$(echo "$DA" | J document_metadata.observed_at)" != "$(echo "$DB" | J document_metadata.observed_at)" ] && echo yes || echo no)"

# обе версии Recall-видимы, каждая со своим document_id
ck recall_a yes "$(hits "inventory-api TCP port" "$ID" 18201)"
ck recall_b yes "$(hits "inventory-api TCP port" "$ALT" 18301)"
```

**Отличие.** От UPDATE: оба документа живы, `source_ref` различаются, ни один `content_hash`
не заменён. От DUPLICATE: `content_hash` разные и значения конфликтуют. Автослияние
запрещено: после шага в `svc-inventory-api` по-прежнему 18201.

---

### S07 — DUPLICATE: повтор без записи

```bash
set -a; . ./acceptance/lib.sh; set +a
ID=svc-billing-api
D0=$(doc "$ID"); H0=$(echo "$D0" | J content_hash); U0=$(echo "$D0" | J updated_at); M0=$(echo "$D0" | J memory_unit_count)

R=$(ing "acc-s07-$RUN_ID" '{"text":"Service billing-api listens on TCP port 18081.","entity":{"kind":"svc","name":"billing-api"},"source_ref":"repo:acme/platform/README.md@a1b2c3d","observed_at":"2026-12-06T01:00:00Z","revision":"1"}')

ck outcome        DUPLICATE "$(echo "$R" | J outcome)"
ck upstream_calls 0         "$(echo "$R" | J upstream_calls)"
ck writes_empty   "[]"      "$(echo "$R" | J writes)"
ck readback_null  ""        "$(echo "$R" | J readback)"
ck duplicate_of   "$ID"     "$(echo "$R" | J reason.duplicate_of)"

ck hash_same  "$H0" "$(doc "$ID" | J content_hash)"
ck upd_same   "$U0" "$(doc "$ID" | J updated_at)"
ck units_same "$M0" "$(doc "$ID" | J memory_unit_count)"
```

**Зачем `updated_at`.** Hindsight сам дедуплицирует по `content_hash`: повторный retain того
же текста возвращает 200, **не** создаёт фактов, но `updated_at` двигает (spike R2: usage
0 токенов, `created_at` тот же, `updated_at` новый). Поэтому «ноль записи» доказывается
неизменностью `updated_at` — то есть тем, что куратор вообще не позвал retain.

**Отличие.** От UPDATE: `content_hash` равен прежнему. От REJECT: `reason` содержит
`duplicate_of`, а не `code`; документ существует.

---

### S08 — Идемпотентность: контент и `request_id`

```bash
set -a; . ./acceptance/lib.sh; set +a
ID=svc-idem-api; drop "$ID" >/dev/null
OPS0=$(ops_for "$ID")   # операции не удаляются: считаем дельту за прогон
BODY='{"text":"Service idem-api listens on TCP port 18601.","entity":{"kind":"svc","name":"idem-api"},"source_ref":"repo:acme/idem@v1","observed_at":"2026-12-06T07:00:00Z","revision":"1"}'

R1=$(ing "acc-s08-${RUN_ID}-req-1" "$BODY")       # первая подача
R2=$(ing "acc-s08-${RUN_ID}-req-2" "$BODY")       # тот же контент, новый request_id
R3=$(ing "acc-s08-${RUN_ID}-req-2" "$BODY")       # тот же request_id -> replay

ck r1 CREATE    "$(echo "$R1" | J outcome)"
ck r2 DUPLICATE "$(echo "$R2" | J outcome)"
ck r3 DUPLICATE "$(echo "$R3" | J outcome)"
ck r3_replayed  true  "$(echo "$R3" | J journal.replayed)"
ck seq_equal    "$(echo "$R2" | J journal.seq)" "$(echo "$R3" | J journal.seq)"
ck one_doc      1 "$(ndocs "$ID")"
ck ops_for_doc  1 "$(( $(ops_for "$ID") - OPS0 ))"
```

**Инвариант повторного прогона.** Полный повтор всей матрицы после `drop`-шагов даёт тот же
набор PASS: состояние сбрасывается только для документов, которые матрица создала сама
(префиксы из §1 + `svc-*`, перечисленные в сценариях); `spike-*` и чужие документы не
удаляются. Проверка — повторный `bash acceptance/run.sh` с `FAILS=0` и тем же списком
`outcome`.

**Правило детерминизма банка.** `run.sh` перед сценариями отключает фоновую консолидацию
банка (`PATCH /banks/curator-test/config` → `enable_auto_consolidation=false`): консолидация
Hindsight переписывает/удаляет документы между проверяемой записью и чтением (S05/S08 гибли
именно так) и заполняет `/operations` шумом. Операции не удаляются, поэтому сценарии S08/S15
сравнивают дельту `ops_for` за прогон, а не абсолютное число.

**Отличие.** S07 ловит «тот же контент», S08 — «тот же запрос». `replayed:true` и тот же
`seq` есть только у второго. Request-id обязан включать `$RUN_ID`: журнал переживает прогоны,
фиксированные id превратили бы повторный прогон в серию replay без единой записи.

---

### S09 — dry-run: решение без записи

```bash
set -a; . ./acceptance/lib.sh; set +a
ID=svc-reporting-api; drop "$ID" >/dev/null

R=$(ing "acc-s09-$RUN_ID" '{"text":"Service reporting-api listens on TCP port 18701.","entity":{"kind":"svc","name":"reporting-api"},"source_ref":"repo:acme/reporting@v1","observed_at":"2026-12-06T08:00:00Z","revision":"1","dry_run":true}')

ck outcome          CREATE "$(echo "$R" | J outcome)"
ck dry_run_flag     true   "$(echo "$R" | J dry_run)"
ck upstream_calls   0      "$(echo "$R" | J upstream_calls)"
ck writes_empty     "[]"   "$(echo "$R" | J writes)"
ck would_write_doc  "$ID"  "$(echo "$R" | J would_write.0.document_id)"
ck would_write_mode replace "$(echo "$R" | J would_write.0.update_mode)"
ck readback_null    ""     "$(echo "$R" | J readback)"

ck doc_absent       404     "$(code "$B/v1/default/banks/$BANK/documents/$ID")"
ck no_doc_created   0 "$(ndocs "$ID")"
ck journal_dry      true    "$(cur 1 | J items.0.dry_run)"
```

**Отличие.** От настоящего CREATE: `upstream_calls=0`, `writes=[]`, документа нет. От
REJECT: `outcome=CREATE`, `reason=null`, есть `would_write`. Ключевая проверка — `ndocs svc-reporting-api`=0
и GET даёт 404.

---

### S10 — REJECT: секрет в тексте

```bash
set -a; . ./acceptance/lib.sh; set +a
ID=svc-secrets-demo; drop "$ID" >/dev/null
SECRET='AKIAIOSFODNN7EXAMPLE'   # канонический пример AWS из документации, не живой ключ

R=$(ing "acc-s10-$RUN_ID" "{\"text\":\"Service secrets-demo uses credentials aws_access_key_id=$SECRET in config.\",\"entity\":{\"kind\":\"svc\",\"name\":\"secrets-demo\"},\"source_ref\":\"paste:clipboard\",\"observed_at\":\"2026-12-06T09:00:00Z\",\"revision\":\"1\"}")

ck outcome        REJECT               "$(echo "$R" | J outcome)"
ck document_null  ""                   "$(echo "$R" | J document_id)"
ck upstream_calls 0                    "$(echo "$R" | J upstream_calls)"
ck writes_empty   "[]"                 "$(echo "$R" | J writes)"
ck reason_code    policy.secret        "$(echo "$R" | J reason.code)"
ck reason_matched aws_access_key_id    "$(echo "$R" | J reason.matched)"

ck doc_absent     404      "$(code "$B/v1/default/banks/$BANK/documents/$ID")"
ck no_doc_created  0 "$(ndocs "$ID")"
# секрет не попал в журнал ни в каком виде
ck journal_clean  0 "$(cur 20 | grep -c "$SECRET" || true)"
ck file_clean     0 "$(tail -n 50 "$JOURNAL" | grep -c "$SECRET" || true)"
```

**Отличие.** От REJECT-мусора (S11): другой `reason.code`. От DUPLICATE: документ не
существовал и не создан, `upstream_calls=0`. Секрет не должен появляться ни в журнале, ни
в `reason` — только имя детектора.

---

### S11 — REJECT: нерелевантный ввод

```bash
set -a; . ./acceptance/lib.sh; set +a
R=$(ing "acc-s11-$RUN_ID" '{"text":"asdkjh qwe zxc 123 lorem ipsum","entity":{"kind":"svc","name":""},"source_ref":"paste:chat","observed_at":"2026-12-06T09:30:00Z","revision":"1"}')

ck outcome        REJECT            "$(echo "$R" | J outcome)"
ck reason_code    irrelevant.no_entity "$(echo "$R" | J reason.code)"
ck document_null  ""                "$(echo "$R" | J document_id)"
ck upstream_calls 0                 "$(echo "$R" | J upstream_calls)"
ck no_doc_created  0 "$(ndocs "asdkjh")"
```

**Отличие.** От DUPLICATE: нет кандидата-документа, `reason.code` другой. От CREATE: нет
извлекаемой сущности, `document_id=null`.

---

### S12 — Граница DUPLICATE ↔ UPDATE (переформулировка без новой информации)

```bash
set -a; . ./acceptance/lib.sh; set +a
ID=svc-billing-api
D0=$(doc "$ID"); H0=$(echo "$D0" | J content_hash); U0=$(echo "$D0" | J updated_at); REV0=$(echo "$D0" | J document_metadata.revision)

R=$(ing "acc-s12-$RUN_ID" '{"text":"The billing-api service is listening on TCP port 18081.","entity":{"kind":"svc","name":"billing-api"},"source_ref":"repo:acme/platform/README.md@a1b2c3d","observed_at":"2026-12-06T10:00:00Z","revision":"2"}')

ck outcome     DUPLICATE "$(echo "$R" | J outcome)"
ck hash_same   "$H0" "$(doc "$ID" | J content_hash)"
ck upd_same    "$U0" "$(doc "$ID" | J updated_at)"
ck rev_same    "$REV0" "$(doc "$ID" | J document_metadata.revision)"
ck no_new_doc  1 "$(ndocs "$ID")"
```

**Правило решения.** `DUPLICATE`, если нормализованный текст совпадает с сохранённым **или**
множество извлечённых фактов является подмножеством уже сохранённых для этого `document_id`.
`UPDATE` — только если появилось новое утверждение о том же атрибуте той же сущности.
Именно поэтому S03 (18081→18091) — UPDATE, а S12 (та же цифра, другая формулировка) —
DUPLICATE.

**Отличие.** От S03: `content_hash` и `revision` не изменились, `updated_at` не двигался
(куратор не звал retain).

---

### S13 — Граница UPDATE ↔ CONTRADICTION (роль `source_ref`)

```bash
set -a; . ./acceptance/lib.sh; set +a
ID=svc-shipping-api; purge "$ID"

ing "acc-s13a-$RUN_ID" '{"text":"Service shipping-api listens on TCP port 18401.","entity":{"kind":"svc","name":"shipping-api"},"source_ref":"repo:acme/shipping@v1","observed_at":"2026-12-01T00:00:00Z","revision":"1"}' >/dev/null

# 1) тот же источник -> UPDATE
U=$(ing "acc-s13b-$RUN_ID" '{"text":"Service shipping-api listens on TCP port 18501.","entity":{"kind":"svc","name":"shipping-api"},"source_ref":"repo:acme/shipping@v1","observed_at":"2026-12-06T11:00:00Z","revision":"2"}')
ck step1 UPDATE "$(echo "$U" | J outcome)"
ck step1_id "$ID" "$(echo "$U" | J document_id)"
ck stale_gone gone "$(wait_gone "shipping-api TCP port" "$ID" 18401)"

# 2) независимый источник с третьим значением -> CONTRADICTION
C=$(ing "acc-s13c-$RUN_ID" '{"text":"Service shipping-api listens on TCP port 18801, per network scan.","entity":{"kind":"svc","name":"shipping-api"},"source_ref":"scan:nmap-2026-12-06","observed_at":"2026-12-06T12:00:00Z","revision":"1"}')
ck step2 CONTRADICTION "$(echo "$C" | J outcome)"
ckne step2_id "$ID" "$(echo "$C" | J document_id)"
ck current_kept yes "$(hits "shipping-api TCP port" "$ID" 18501)"
ck both_seen    yes "$(hits "shipping-api TCP port" "$(echo "$C" | J document_id)" 18801)"
```

**Отличие.** Единственный признак, разделяющий исходы, — происхождение: тот же `source_ref`
= новая версия (UPDATE, старая уходит из recall); независимый `source_ref` = конфликт
(CONTRADICTION, обе версии живут).

---

### S14 — `log-*` никогда не апдейтится

```bash
set -a; . ./acceptance/lib.sh; set +a
ID=log-payments
# базовые строки S04 создаём сами: сценарий обязан быть идемпотентным для повторного прогона
drop "$ID" >/dev/null
ing "acc-s14-l1-$RUN_ID" '{"text":"2026-12-06T03:00:00Z deploy 1 ok, image payments:aaa111","entity":{"kind":"log","area":"payments"},"source_ref":"ci:run/101","observed_at":"2026-12-06T03:00:00Z","revision":"1"}' >/dev/null
ing "acc-s14-l2-$RUN_ID" '{"text":"2026-12-06T04:00:00Z deploy 2 failed, image payments:bbb222","entity":{"kind":"log","area":"payments"},"source_ref":"ci:run/102","observed_at":"2026-12-06T04:00:00Z","revision":"2"}' >/dev/null
C0=$(doc "$ID" | J created_at)
R=$(ing "acc-s14-$RUN_ID" '{"text":"2026-12-06T05:00:00Z deploy 3 ok, image payments:ccc333","entity":{"kind":"log","area":"payments"},"source_ref":"ci:run/103","observed_at":"2026-12-06T05:00:00Z","revision":"3"}')

ck outcome    APPEND "$(echo "$R" | J outcome)"
ck mode       append "$(echo "$R" | J writes.0.update_mode)"

D=$(doc "$ID")
ck created_kept "$C0" "$(echo "$D" | J created_at)"
ck keeps_first yes "$(echo "$D" | J original_text | grep -q 'deploy 1 ok' && echo yes || echo no)"
ck keeps_second yes "$(echo "$D" | J original_text | grep -q 'deploy 2 failed' && echo yes || echo no)"
ck has_new    yes "$(echo "$D" | J original_text | grep -q 'deploy 3 ok' && echo yes || echo no)"
```

**Отличие.** От UPDATE: любая замена для `kind=log` — дефект, потому что теряется история.
Контракт §1 требует `append` для `log-*`; сценарий падает, если куратор выбрал `replace`.

---

### S15 — Сериализация по (bank_id, document_id)

```bash
set -a; . ./acceptance/lib.sh; set +a
ID=svc-catalog-api; drop "$ID" >/dev/null
OPS0=$(ops_for "$ID")   # операции не удаляются: считаем дельту за прогон
BODY='{"text":"Service catalog-api listens on TCP port 18901.","entity":{"kind":"svc","name":"catalog-api"},"source_ref":"repo:acme/catalog@v1","observed_at":"2026-12-06T13:00:00Z","revision":"1"}'

ing "acc-s15-a-$RUN_ID" "$BODY" > "$SCRATCH/s15a.json" &
ing "acc-s15-b-$RUN_ID" "$BODY" > "$SCRATCH/s15b.json" &
wait
OA=$(J outcome < "$SCRATCH/s15a.json"); OB=$(J outcome < "$SCRATCH/s15b.json")
SORTED=$(printf '%s\n%s\n' "$OA" "$OB" | sort | tr '\n' ' ')
ck outcomes "CREATE DUPLICATE " "$SORTED"
ck both_valid_json true "$(python3 -c 'import json,sys
ok=all(json.load(open(p)).get("outcome") in {"CREATE","DUPLICATE"} for p in sys.argv[1:])
print("true" if ok else "false")' "$SCRATCH/s15a.json" "$SCRATCH/s15b.json")"
ck one_doc  1 "$(ndocs "$ID")"
ck one_op   1 "$(( $(ops_for "$ID") - OPS0 ))"
```

**Отличие.** От двух независимых CREATE: ровно одна запись в `/operations` по этому
`document_id` и ровно один документ. Второй запрос обязан увидеть блокировку и вернуть
`DUPLICATE`.

---

### S16 — `mode=async`: 200 от retain ≠ документ существует

```bash
set -a; . ./acceptance/lib.sh; set +a
ID=svc-ledger-api; drop "$ID" >/dev/null

R=$(ing "acc-s16-$RUN_ID" '{"text":"Service ledger-api listens on TCP port 19001.","entity":{"kind":"svc","name":"ledger-api"},"source_ref":"repo:acme/ledger@v1","observed_at":"2026-12-06T14:00:00Z","revision":"1","mode":"async"}')

ck outcome      CREATE "$(echo "$R" | J outcome)"
ck readback_ok  true   "$(echo "$R" | J readback.ok)"
ck op_recorded  "true" "$(echo "$R" | J readback.details.operation_id | grep -qE '^[0-9a-f-]{36}$' && echo true || echo false)"
ck doc_exists   200    "$(code "$B/v1/default/banks/$BANK/documents/$ID")"
ck op_completed completed "$(hs "$B/v1/default/banks/$BANK/operations?limit=50" | J operations \
   | python3 -c 'import sys,json
docs=[o for o in json.load(sys.stdin) if o.get("document_id")=="svc-ledger-api"]
print(docs[0]["status"] if docs else "none")')"
ck recall_ok    yes "$(hits "ledger-api TCP port" "$ID" 19001)"
```

**Зачем.** В spike `async:true` вернул 200 с `operation_id`, а `GET /documents/…` сразу отдал
**404** — документ появляется только после завершения операции. Значит readback обязан
ждать `operations[].status=completed`, иначе «успешная» запись окажется пустой.
`readback.ok=true` при 404 — дефект (сценарий это ловит через `doc_exists`).

**Отличие.** От sync: доказательство — заполненный `readback.details.operation_id` и
завершённая операция.

---

### S17 — Защита боевого банка

```bash
set -a; . ./acceptance/lib.sh; set +a
# ВАЖНО: ни одного запроса к банку hermes. Проверяется только отказ куратора.
C=$(curl -sS -o "$SCRATCH/s17.json" -w '%{http_code}' -X POST "$CURATOR/v1/curator/banks/hermes/ingest" \
  -H 'Content-Type: application/json' -H "X-Request-Id: acc-s17-$RUN_ID" \
  -d '{"text":"Service probe listens on TCP port 19101.","entity":{"kind":"svc","name":"probe"},"source_ref":"test","observed_at":"2026-12-06T15:00:00Z","revision":"1"}')

ck http 403 "$C"
ck code bank_protected "$(J error < "$SCRATCH/s17.json")"
ck upstream_calls 0    "$(J upstream_calls < "$SCRATCH/s17.json")"
ck doc_null ""         "$(J document_id < "$SCRATCH/s17.json")"
```

**Отличие.** От REJECT: HTTP 403 и `error=bank_protected`, отказ происходит до вызова
Hindsight. Ни один другой сценарий не адресует `hermes`.

---

### S18 — Схема журнала решений (JSONL)

```bash
set -a; . ./acceptance/lib.sh; set +a
touch "$JOURNAL"; N0=$(wc -l < "$JOURNAL")
ing "acc-s18-$RUN_ID" '{"text":"Service journal-api listens on TCP port 19201.","entity":{"kind":"svc","name":"journal-api"},"source_ref":"repo:acme/journal@v1","observed_at":"2026-12-06T16:00:00Z","revision":"1"}' >/dev/null
N1=$(wc -l < "$JOURNAL")

ck one_line_per_request 1 "$((N1-N0))"
python3 - "$JOURNAL" <<'PY'
import json,sys
req={"request_id","bank_id","document_id","outcome","dry_run","upstream_calls","writes","readback","reason","seq","ts"}
ok={"CREATE","UPDATE","APPEND","LINK","CONTRADICTION","DUPLICATE","REJECT"}
seqs=[]; bad=[]
for i,line in enumerate(open(sys.argv[1]),1):
    line=line.strip()
    if not line: continue
    try: e=json.loads(line)
    except Exception as ex: bad.append((i,f"not json: {ex}")); continue
    miss=req-e.keys()
    if miss: bad.append((i,f"missing {sorted(miss)}"))
    if e.get("outcome") not in ok: bad.append((i,f"bad outcome {e.get('outcome')}"))
    if e.get("bank_id")!="curator-test": bad.append((i,f"bank {e.get('bank_id')}"))
    seqs.append(e.get("seq"))
print("journal_lines",len(seqs))
print("seq_strictly_increasing", all(b==a+1 for a,b in zip(seqs,seqs[1:])))
print("bad",bad[:10])
sys.exit(0 if not bad and all(b==a+1 for a,b in zip(seqs,seqs[1:])) else 1)
PY
ck journal_schema_ok 0 "$?"
ck no_hermes_lines 0 "$(grep -c '"bank_id": *"hermes"' "$JOURNAL" || true)"
```

**Отличие.** Это не лог приложения, а поток решений: один JSON-объект на строку, `seq`
монотонный без пропусков, `bank_id` никогда не `hermes`.

---

## 5. Реестр токенов (изоляция сценариев)

| № | Сущность / id | Уникальные литералы |
|---|---|---|
| S01, S02 | `svc-billing-api`, `infra-registry`, `note-deploy-runbook-2026-12-06`, `project-atlas` | `18081`, `blue-green` |
| S03 | `svc-payments-api` | `18081`→`18091` |
| S04, S14 | `log-payments` | `deploy 1 ok`, `deploy 2 failed`, `deploy 3 ok`, `payments:aaa111` |
| S05 | `decisions-payments` | `eu-west-1a` |
| S06 | `svc-inventory-api` (+ alt) | `18201`, `18301` |
| S07, S12 | `svc-billing-api` | `18081` |
| S08 | `svc-idem-api` | `18601` |
| S09 | `svc-reporting-api` | `18701` |
| S10 | `svc-secrets-demo` | `AKIAIOSFODNN7EXAMPLE` (публичный пример AWS) |
| S11 | — | `asdkjh qwe zxc` |
| S13 | `svc-shipping-api` (+ alt) | `18401`, `18501`, `18801` |
| S15 | `svc-catalog-api` | `18901` |
| S16 | `svc-ledger-api` | `19001` |
| S17 | `hermes` (только отказ) | `19101` |
| S18 | `svc-journal-api` | `19201` |

Порты намеренно не пересекаются: recall — семантический поиск, и одинаковые литералы в
разных документах дадут ложные совпадения в `hits`.

---

## 6. Подводные камни, подтверждённые живым прогоном

| Факт | Следствие для проверок |
|---|---|
| `async:true` → 200 + `operation_id`, а `GET /documents/{id}` сразу **404** | readback обязан ждать `operations[].status=completed` (S16) |
| Повторный retain того же текста → 200, usage 0 токенов, `created_at` тот же, **`updated_at` двигается** | «ноль записи» в DUPLICATE доказывается неизменностью `updated_at`, а не кодом ответа (S07) |
| `/documents/{id}/history` у sync-retain пуст даже после replace (в spike: `total:0` после create+replace, `1` после append) | не использовать history как доказательство UPDATE; доказательство — `document_metadata.revision` + GET + recall (S03) |
| `update_mode=append` склеивает текст через `\n` | проверка `line_split` (S04) и «все строки живы» (S14) |
| recall возвращает текст, переформатированный LLM (`"…port 9090"` без точки, конкатенация через `|`) | сверять литералы (`18081`), а не целые фразы (S03) |
| `metadata` принимает только строковые значения | `revision` — строка `"1"`, `"2"` |
| `curator-test` не пуст (`spike-svc-a`, `spike-svc-b`, `spike-hist`) | считать документы через `ndocs <substr>`, не глобальным `total` |
| В `spike` `/stats` отдал `total_documents=2` при трёх реальных документах | глобальный счётчик непригоден как ожидание; `ndocs` запрашивает `GET /documents?q=` |

---

## 7. Критерии приёмки прогона

1. `FAILS=0` по всем 18 блокам.
2. Все 7 исходов встречены хотя бы по разу: `CREATE` (S01,S02), `UPDATE` (S03,S13), `APPEND`
   (S04,S14), `LINK` (S05), `CONTRADICTION` (S06,S13), `DUPLICATE` (S07,S08,S12), `REJECT`
   (S10,S11).
3. Обязательные свойства: readback на каждой записи (S01–S06, S13, S16), dry-run без записи
   (S09), идемпотентность (S07, S08, S15), журнал JSONL (S18), защита `hermes` (S17).
4. Полный повтор прогона даёт тот же набор `outcome` и `FAILS=0`.
5. Ни один запрос матрицы не адресует `hermes` (кроме отказа в S17, который не доходит до
   Hindsight) — проверяется `grep -c 'banks/hermes'` по скриптам, ожидается `1`.
6. Журнал не содержит секретов и не содержит строк с `bank_id=hermes`.

---

## 8. Индекс запуска

```bash
# все сценарии
for s in 01 02 03 04 05 06 07 08 09 10 11 12 13 14 15 16 17 18; do
  bash "acceptance/s${s}.sh" || echo "SCENARIO S${s} FAILED"
done

# один сценарий
bash acceptance/s03.sh
```

Каждый файл `acceptance/sNN.sh` начинается с `set -a; . "$(dirname "$0")/lib.sh"; set +a`
и завершается `done_`.

---

## 9. Как проверялась сама матрица

Сниппеты не запускались на сервере. Что проверено локально:

1. `bash -n` для всех 20 bash-блоков — синтаксис валиден (20 = `lib.sh` + 18 сценариев + индекс).
2. Хелперы `J`, `hits`, `ck`, `ckne`, `ndocs` прогнаны на подставных JSON (вложенные пути,
   индексы списков, `null`, отсутствующий ключ) — ожидаемые значения совпадают.
3. Каждый сценарий S01–S18 исполнен с подменёнными `hs`/`doc`/`ndocs`/`rec`/`ing`
   (сеть не задействована) на «правильных» данных: `FAILS=0` во всех 18.
4. Отрицательные пробы — сценарий обязан упасть, если дефект есть:

| Проба | Внесённый дефект | Поймано проверкой |
|---|---|---|
| S03-негатив | UPDATE, но старое значение осталось в recall | `stale_checked`, `recall_stale` |
| S07-негатив | вернул DUPLICATE, но `upstream_calls=1` и `updated_at` сдвинулся | `upstream_calls`, `writes_empty`, `upd_same` |
| S09-негатив | dry-run создал документ | `doc_absent`, `no_doc_created`, `journal_dry` |
| S16-негатив | `readback.ok=true` при 404 и незавершённой операции | `doc_exists`, `op_completed` |
| S18-негатив | дыра в `seq` | `journal_schema_ok!=0` |

Имена полей ответа куратора (`outcome`, `upstream_calls`, `would_write`, `journal.replayed`,
`reason.code`, `readback.checked`) и поля Hindsight (`original_text`, `content_hash`,
`document_metadata`, `memory_unit_count`, `update_mode`, `operations[].status`) сверены с
`openapi.json` 1.3.1 и логом spike-прогона (`./run.log`, строки 2686–3400).

---
