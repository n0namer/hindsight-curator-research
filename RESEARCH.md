# Knowledge Curator для Hindsight — исследование и решение

**Дата исследования:** 2026-12-05/06 · **Заказчик:** Никита Гамолин · **Исполнитель:** Hermes Agent (оркестратор) + OpenCode teamwork v2 (разработка)

## Задача

Найти готовый слой интеллектуального управления знаниями (Knowledge Curator) поверх
Hindsight, который перед записью принимает решение о судьбе поступившей информации:
**CREATE / UPDATE / APPEND / LINK / CONTRADICTION / DUPLICATE / REJECT**, выбирает банк
и стабильный `document_id`, сохраняет происхождение и делает readback после записи.
Готовый коннектор, RAG или второе хранилище — не подходит. Формулировка (9 шагов,
6 ограничений, критерии) — в [GOAL.md](GOAL.md).

## Что проверено — 8 кандидатов

| Кандидат | Лицензия | Активность | Hindsight-адаптер | Покрытие 7 операций |
|---|---|---|---|---|
| [hindsight-memory-router](https://github.com/mickey-kras/hindsight-memory-router) | MIT | 05.12.2026, v0.1.28-29 | **прямой REST** | REJECT + bank routing; нет id/классификации/readback |
| [ghyghoo8/memory-curator](https://github.com/ghyghoo8/memory-curator) | MIT | 13.11.2026 | через Hindsight MCP | CREATE/DUPLICATE/CONTRADICTION инструкциями агенту; статус PARTIAL |
| [gke-labs/kube-agents](https://github.com/gke-labs/kube-agents) | Apache-2.0 | 05.12.2026 | прямой REST | CREATE/UPDATE/DUPLICATE + Supersedes; привязан к Kubernetes |
| [trenthalden/hindsight-curator](https://github.com/trenthalden/hindsight-curator) | **нет** | 09.11.2026 | прямой REST | только ручной CREATE; scan/plan/apply поверх сохранённого |
| [hindsight-memorial-plugin](https://github.com/Fectivnfy112357/hindsight-memorial-plugin) | **нет** | 09.09.2026 | REST + webhook | вытеснение фактов ПОСЛЕ записи |
| [aldoborrero/mnemosyne](https://github.com/aldoborrero/mnemosyne) | Apache-2.0 | 30.09.2026 | официальный Python SDK | CREATE по вычисленному ID, точный DUPLICATE; конфликты эвристикой |
| [arnaudlopez/SuperMemory](https://github.com/arnaudlopez/SuperMemory) | UNLICENSED | 10.08.2026 | прямой REST | проверки до публикации; 7 решений не подтверждены |
| [alanzoppa/takeout-hindsight-sync](https://github.com/alanzoppa/takeout-hindsight-sync) | **нет** | 06.09.2026 | прямой REST | CREATE/UPDATE/DUPLICATE по ID+content_hash; только Takeout |

Проверка — по коду (ссылки на конкретные функции в трейсе сабагента), не по названиям.
Часть широких запросов GitHub Code Search вернула 429 — выводы по найденным и проверенным проектам.

Дополнительно проверен **fpl-hsmem** (Claude Code плагин, 28 MCP-инструментов к Hindsight, v3.7.0):
лицензии нет — код копировать нельзя; поддерживает API `>=0.10.2, <0.11.0` — с текущим
Hindsight 1.3.1 несовместим. Идеи перенесены легально ([TRANSFERABLE-IDEAS.md](TRANSFERABLE-IDEAS.md)).

## Выводы

1. **Готового куратора с 7 решениями до записи + readback не существует** (8 проверенных проектов).
2. **База адаптации — hindsight-memory-router** (MIT, активен, Docker, релизы): уже есть
   REJECT-политика, bank routing, происхождение, карантин, JSONL-журнал, дедуп запросов,
   per-(bank, document_id) advisory lock, секрет-детект.
   Критично: **0.1.28 уже совместим с Hindsight 1.3.1** — REST-клиент не требует правок.
3. Дописать: `resolve_target` (bank + стабильный document_id по соглашению),
   классификацию остальных 6 исходов, readback/verify, dry-run, идемпотентность ingest.
4. Для сложных конфликтов — перенос логики Graphiti (`decide_edge_against_candidates`,
   `resolve_edge_contradictions`) с кандидатами из Hindsight recall; сам Graphiti не подключается.
5. Что нельзя заливать в память: логи, стектрейсы, промежуточные рассуждения, секреты,
   дубли формулировок — §5 TRANSFERABLE-IDEAS.md.

## Реализация

Ведётся в [n0namer/hindsight-curator](https://github.com/n0namer/hindsight-curator)
(fork mickey-kras/hindsight-memory-router, MIT + attribution):
- [ADAPTATION-MAP.md](ADAPTATION-MAP.md) — карта адаптации: файлы/функции/строки, 7 фаз, сторожевые тесты, подводные камни Hindsight 1.3.1
- [ACCEPTANCE-MATRIX.md](ACCEPTANCE-MATRIX.md) — 18 сценариев / 133 проверки приёмки
- 9 модулей `memory_router/curator/` — по фазам 1-7 карты (targets, classify, inventory, journal, service, verify, writer, types)

## Свежесть источников (даты сверки)

| Источник | Сверено | HEAD на дату сверки |
|---|---|---|
| mickey-kras/hindsight-memory-router | 2026-12-05 | `04856cb` |
| upstream main | 2026-12-06 | `9b1c97b` — fork подлежит sync |
| ForgePlan/marketplace (fpl-hsmem) | 2026-12-05 | push 01.11.2026 |
| OpenCode (anomalyco/opencode) | 2026-12-06 | v2.4.5 |
| opencode-teamwork-v2 (sorcnr) | 2026-12-06 | npm 0.5.6 |

## Инструменты исследования

- octocode 19.1.0 (GitHub-анализ, MIT) + gh 2.106.1
- веб-поиск: brave-free (штатный), Tavily, Firecrawl, Parallel — все живы (проверено 2026-12-06)
- исполнение: OpenCode v2.4.5 + teamwork v2 (distributed-coding) + сабагенты Hermes (deepseek-v4.1-flash-1017)


## PlusVibe reranker follow-up

Production deployment and the separation between Hindsight, Knowledge Manager, and Hermes Curator are documented in [PLUSVIBE-RERANKER-DECISION.md](PLUSVIBE-RERANKER-DECISION.md).