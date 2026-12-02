# Звіт наскрізного інтеграційного аудиту: ERD v2 (2.4) · OpenAPI 3.1.0 · алгоритми 2.6

Предмет аудиту — три артефакти з `prompt_task4_integration_review.md`. SRS і ADR-001 використано лише як довідку для тлумачення вимог.

## 0. Підсумок

| Категорія | К | В | С | Н | Разом |
| --- | --- | --- | --- | --- | --- |
| AD — API ↔ БД | 0 | 3 | 10 | 6 | 19 |
| LG — Алгоритми ↔ API/БД | 0 | 2 | 7 | 2 | 11 |
| X — Наскрізні / внутрішні дефекти, що впливають на інтеграцію | 1 | 2 | 0 | 4 | 7 |
| **Разом** | **1** | **7** | **17** | **12** | **37** |

**Вердикт: НЕ ГОТОВО** до передачі в розробку (розділ 3) у поточному вигляді. Showstopper — X-01. Сім зауважень рівня В блокують відповідні модулі. Майже всі виправлення стосуються лише тексту специфікацій (оцінка: 1–2 дні правок), після чого артефакти можна передавати з умовами (розділ 6).

Шкала: **К** — специфікацію неможливо реалізувати буквально, або реалізація ламає наскрізні потоки (showstopper); **В** — під час інтеграції гарантовано з'явиться баг або не виконається Must-вимога; **С** — неоднозначність чи прогалина, через яку різні розробники реалізують по-різному; **Н** — косметика або гігієна контракту.

---

## 1. API-to-Database Mismatch (AD)

### AD-01 · В · Клієнтський адміністратор може створити ключ з областю `platform:admin`

- **Місце:** OpenAPI `components/schemas/ApiKeyScope`, `ApiKeyCreate.scopes`, операція `createApiKey` ↔ ERD `API_KEYS.scopes`, `API_KEYS.environment_id`; 2.4.2 `api_keys`.
- **Доказ:** API: `ApiKeyScope: enum: ['events:write', 'management:read', 'management:write', 'platform:admin']`; `ApiKeyCreate.scopes.items: $ref ApiKeyScope`; `createApiKey` доступна з `PortalJwt: [env_admin]`. БД: «`platform:admin` (лише ключ оператора)» описано лише текстом. Немає `CHECK`, який пов'язує цю область з `environment_id IS NULL`.
- **Наслідок:** env_admin створює ключ свого середовища з `platform:admin`. Якщо guard перевіряє лише область, а не `environment_id IS NULL`, власник ключа отримує доступ до `createEnvironment` і `updateEnvironment` (OWASP API5:2023). Тоді наслідок досягає рівня К.
- **Виправлення:** OpenAPI — додати окрему схему `TenantApiKeyScope: enum [events:write, management:read, management:write]` і використати її в `ApiKeyCreate.scopes`; `ApiKeyScope` лишити для відповіді. 2.4 — додати `CHECK (environment_id IS NULL OR NOT ('platform:admin' = ANY(scopes)))` і `CHECK (environment_id IS NOT NULL OR scopes = '{platform:admin}')`. Guard операторських маршрутів має вимагати `environment_id IS NULL`.

### AD-02 · В · Стан `processing` ключа ідемпотентності не має механізму відновлення після 503

- **Місце:** OpenAPI `publishEvent` (`409 IdempotencyInProgress`, `503 ServiceUnavailable` з `Retry-After`) ↔ ERD `IDEMPOTENCY_KEYS.state "processing | completed"`, `expires_at "created_at + 24 h"`.
- **Доказ:** API: «Запит з цим `Idempotency-Key` ще обробляється» → 409. Також «СУБД недоступна; транзакцію не зафіксовано» → 503 з `Retry-After`. БД: `state idempotency_state "processing | completed"`, `expires_at = created_at + 24 год`. Колонки оренди (`locked_until`) немає.
- **Наслідок:** 409 можливий лише тоді, коли рядок `processing` зафіксовано окремою транзакцією до транзакції «подія + outbox». Якщо друга транзакція падає (503), рядок `processing` лишається на 24 год. Повтор, на який клієнта спонукає `Retry-After`, 24 год отримує 409, і подію фактично втрачено (суперечить FUN-01.6 і REL-01). Якщо ж рядок вставляти в ту саму транзакцію, стан `processing` ніколи не видно, і 409 (FUN-01.5) недосяжний.
- **Виправлення:** 2.4 — додати колонку `locked_until timestamptz NOT NULL` (= `created_at + 2·T_db`). 409 повертати лише при `state = 'processing' AND locked_until > now()`, а прострочений `processing` перехоплювати через `UPDATE … WHERE locked_until <= now()`. Фіксацію `state := 'completed', event_id := …` робити в одній транзакції з `events` і `outbox`. За відкату цієї транзакції компенсаційно видаляти рядок `processing`. Описати цей протокол у 2.4.2 і в `IdempotencyInProgress`.

### AD-03 · В · Вилучення середовища (FUN-12, Must) не має операції API, стан `deleting` недосяжний

- **Місце:** OpenAPI `/v1/environments/{environment_id}` (лише `patch`), `EnvironmentUpdate.status` ↔ ERD `ENVIRONMENTS.status`, `deleted_at`; 2.4.2 «`active` | `suspended` | `deleting`».
- **Доказ:** API: `EnvironmentUpdate.status: enum: [active, suspended]`; операції `delete` немає. БД: `environment_status` містить `deleting`, є `deleted_at` (м'яке вилучення). SRS-FUN-12: «створювати, призупиняти й **видаляти** середовище».
- **Наслідок:** Must-вимога не покрита контрактом. Стан `deleting` і `deleted_at` не має виробника. Каскад (вилучення endpoint-ів, завдань, секретів, відкликання ключів) ніде не описано.
- **Виправлення:** OpenAPI — додати `DELETE /v1/environments/{environment_id}` (`ApiKey: ['platform:admin']`, `If-Match`, відповідь `202`). Операція ставить `status := 'deleting'`, `deleted_at := now`. 2.4 — описати фонове завдання каскадного очищення з порядком `delivery_attempts → delivery_tasks → outbox → idempotency_keys → events → …`. Алгоритми 2 і 3 мають пропускати середовища зі `status <> 'active'` (див. LG-08).

### AD-04 · С · `ErrorClass` в API містить значення `http_status`, якого немає в ENUM БД

- **Місце:** OpenAPI `components/schemas/ErrorClass` (його використовують `Attempt.error_class` і `DlqTask.last_error_class`) ↔ ERD `DELIVERY_ATTEMPTS.error_class`, `DELIVERY_TASKS.last_error_class`; 2.4.2 `delivery_attempts`.
- **Доказ:** API: `enum: [timeout, connect, tls, dns, ssrf_blocked, response_too_large, http_status]`. БД: «`timeout` | `connect` | `tls` | `dns` | `ssrf_blocked` | `response_too_large`», причому `status_code` і `error_class` — «одне з двох NOT NULL».
- **Наслідок:** значення-фантом. Генератори клієнтів (orval, openapi-typescript) створять гілку, яка ніколи не виконається. Якщо ж розробник почне записувати `http_status` для не-2xx відповідей, `INSERT` впаде на ENUM.
- **Виправлення:** OpenAPI — прибрати `http_status`. Семантика «HTTP-код є, отже `error_class = null`» уже задана правилом «одне з двох NOT NULL». Можна задати її явно через `oneOf` у `Attempt`.

### AD-05 · С · `DlqTask.attempt minimum: 1`, але в БД завдання потрапляє в DLQ з `attempt = 0`

- **Місце:** OpenAPI `DlqTask.attempt` ↔ ERD `DELIVERY_TASKS.attempt "monotonic, fencing"` (2.4.2: «≥ 0»); алгоритм 2, кроки 5, 6, 9 (`MoveToDlq(Msg.task_id, Msg.n, …)` до `Claim`); опис `deleteEndpoint`.
- **Доказ:** API: `attempt: type: integer, minimum: 1`. БД: «`attempt` smallint ≥ 0». Алгоритм 2 переносить у DLQ до `Claim`, а `Claim` — єдине місце, де `attempt := n + 1`. Для першого повідомлення `n = 0`. `deleteEndpoint`: «Незавершені завдання … переходять у DLQ» — серед них і `pending` з `attempt = 0`.
- **Наслідок:** відповідь `listDlqTasks` не проходить валідацію схеми (NestJS response validation або zod-клієнт), і сторінка DLQ у порталі падає цілком.
- **Виправлення:** OpenAPI — `DlqTask.attempt: minimum: 0` з описом «0 — жодної HTTP-спроби (endpoint вимкнено, подію стерто, секрет відсутній)».

### AD-06 · С · Індекси не покривають фільтри та keyset-пагінацію API

- **Місце:** 2.4.3 ↔ OpenAPI `listDlqTasks` (фільтри `endpoint_id`, `dlq_reason`), `listEndpointAttempts` (keyset «`(started_at DESC, task_id, attempt)`»), `listSubscriptions` (`endpoint_id`); 2.4.5.
- **Доказ:**
  - DLQ: індекс `(environment_id, dlq_at DESC) WHERE state = 'dlq'` без `endpoint_id` і без ключа, що розрізняє рівні `dlq_at`. Keyset за неунікальним `dlq_at` пропускає або дублює рядки.
  - Спроби: індекс `(endpoint_id, started_at DESC)`, а API обіцяє порядок `(started_at DESC, task_id, attempt)` «(індекс розділу 2.4.3)».
  - Підписки: частинний індекс `WHERE enabled AND deleted_at IS NULL` не підходить для переліку, який має показувати й вимкнені підписки.
  - 2.4.5: для MySQL відображено лише `(state, next_attempt_at)`. Частинні індекси за `lease_until`, `ordering_seq`, `dlq_at` і `outbox.published_at` не перенесено.
- **Виправлення:** 2.4.3:
  - `delivery_tasks (environment_id, dlq_at DESC, id) WHERE state = 'dlq'`;
  - `delivery_tasks (endpoint_id, dlq_at DESC, id) WHERE state = 'dlq'`;
  - `delivery_attempts (endpoint_id, started_at DESC, task_id, attempt)`;
  - `subscriptions (environment_id, endpoint_id, id) WHERE deleted_at IS NULL`.

  Курсор DLQ — `(dlq_at, id)`. 2.4.5 — додати рядок відображення для кожного частинного індексу (MySQL: складений індекс з `state` на першій позиції).

### AD-07 · С · Точність часу: `timestamptz` (мкс) ↔ JS `Date` (мс) ламає keyset-курсори

- **Місце:** 2.4 «усі моменти часу — `timestamptz`» ↔ OpenAPI `Timestamp: format: date-time`, курсори `listEndpointAttempts` і `listDlqTasks` за `started_at` / `dlq_at`.
- **Доказ:** PostgreSQL `now()` зберігає мікросекунди. Prisma повертає `DateTime` як JS `Date` з точністю до мілісекунд. Курсор, побудований з `Date`, порівнюється з мікросекундним значенням: `started_at < '…123Z'` пропускає рядки з `…123456`.
- **Виправлення:** 2.4 — зафіксувати `@db.Timestamptz(3)` для всіх колонок, що потрапляють у курсори або API. Альтернатива — курсор кодує текстове значення з БД (`to_char(… 'US')`) разом з `id`. В OpenAPI вказати, що `date-time` має точність до мс.

### AD-08 · С · Стирання за GDPR не має шляху доступу в БД

- **Місце:** OpenAPI `eraseEvent` («payload вилучається з СУБД і DLQ ≤ 30 діб»), `ErasureAccepted.erase_before` ↔ ERD `EVENTS.erased_at`, `payload`; 2.4.3.
- **Доказ:** API обіцяє фонове вилучення payload. У 2.4.3 немає індексу, через який фонове завдання знайде рядки `erased_at IS NOT NULL AND payload IS NOT NULL`. Таблиця `events` за 30 діб містить ≈ 1,3·10⁹ рядків. Значення `erase_before` не зберігається, і правило його обчислення не задано.
- **Виправлення:** 2.4.3 — частинний індекс `events (erased_at) WHERE erased_at IS NOT NULL AND payload IS NOT NULL`. 2.4.2 — правило `erase_before = erased_at + 30 діб`, `erased_at` = момент запиту. Повторний `DELETE` ідемпотентний і повертає те саме `erase_before`.

### AD-09 · С · `createSubscription → 409 Conflict` не має унікального обмеження в БД

- **Місце:** OpenAPI `createSubscription` `'409': Conflict` ↔ ERD `SUBSCRIPTIONS`; 2.4.3 («`endpoints`, `subscriptions`, `event_types` — UNIQUE з `environment_id`»).
- **Доказ:** для підписок UNIQUE існує лише на `(id, environment_id)` для складених FK. Пара `(endpoint_id, event_type_id)` не унікальна. Опис `Conflict` — «дублікат назви, завдання не в DLQ» — до підписок не застосовний.
- **Виправлення:** вибрати один варіант. (а) 2.4 — `UNIQUE (endpoint_id, event_type_id) WHERE deleted_at IS NULL` і 409 «підписка вже існує». (б) Прибрати 409 і задокументувати, що кілька підписок пари поєднуються через OR. Дублювання завдань у будь-якому разі запобігає `UNIQUE (event_id, endpoint_id)`.

### AD-10 · С · Одночасне створення версії схеми дає 500 замість 409

- **Місце:** OpenAPI `createEventTypeVersion` (відповідей 409 немає) ↔ ERD `EVENT_TYPE_VERSIONS` PK `(event_type_id, schema_version)`.
- **Доказ:** номер версії обчислюється як `max + 1`. Два паралельні запити порушать PK, і за чинним контрактом це `default: InternalError`, який рахується в бюджет 5xx PERF-03.
- **Виправлення:** OpenAPI — додати `'409': Conflict`. 2.4 — обчислювати номер під `SELECT … FOR UPDATE` рядка `event_types` або через `ON CONFLICT` з повтором.

### AD-11 · С · Ротація секрету: API передбачає 409, БД не обмежує кількість активних секретів

- **Місце:** OpenAPI `rotateEndpointSecret` (`'409': Conflict`), `SecretRotated.previous_valid_until` ↔ ERD `SIGNING_SECRETS.valid_from`, `valid_until`; алгоритм 2: «Цикл 14–15 завершується за |Secrets| ≤ 2».
- **Доказ:** умова 409 не визначена. У БД немає правила, що одночасно активні не більше двох секретів. Повторна ротація впродовж перехідного періоду дає три активні секрети, і припущення алгоритму `|Secrets| ≤ 2` порушується.
- **Виправлення:** OpenAPI — описати, що 409 повертається, коли існує секрет з `valid_until > now()` (перехідний період ще триває). 2.4 — ротацію виконувати під `SELECT … FOR UPDATE` рядка `endpoints`, а інваріант «≤ 2 рядки з `valid_from ≤ now < coalesce(valid_until, ∞)`» перевіряти в застосунку або через exclusion constraint на `tstzrange(valid_from, valid_until)`.

### AD-12 · С · Для середовища немає `GET`, тому `If-Match` на `updateEnvironment` нічим заповнити

- **Місце:** OpenAPI `/v1/environments`, `/v1/environments/{environment_id}` ↔ ERD `ENVIRONMENTS.version`.
- **Доказ:** `updateEnvironment` вимагає `IfMatch` (`required: true`). ETag повертають лише `201` create і `200` patch. Операцій `GET /v1/environments` і `GET /v1/environments/{id}` немає.
- **Наслідок:** після будь-якої зміни іншим оператором поточну версію не дізнатися (412 її не повертає).
- **Виправлення:** OpenAPI — додати `getEnvironment` (з ETag) і `listEnvironments` (`platform:admin`).

### AD-13 · С · `EndpointUpdate.status` не визначає записи в `disabled_reason`, `disabled_at` і `endpoint_state`

- **Місце:** OpenAPI `updateEndpoint` («`status: active` повторно вмикає endpoint»), `EndpointUpdate.status` ↔ ERD `ENDPOINTS.disabled_reason`, `disabled_at`; `ENDPOINT_STATE.last_success_at`, `disable_notified_at`, `parked_at`.
- **Доказ:** не вказано:
  - що `status: disabled` має ставити `disabled_reason := 'manual'` і `disabled_at := now`;
  - що повторне ввімкнення має обнулити `disabled_reason`, `disabled_at` і `disable_notified_at`;
  - як рахувати 72-годинне вікно FUN-06.3 після ввімкнення. Старе `last_success_at` і ≥ 10 невдалих спроб у вікні призведуть до миттєвого повторного вимкнення.
- **Виправлення:** 2.4 — колонка `endpoint_state.reenabled_at`; вікно FUN-06.3 = `[max(now − 72 год, reenabled_at), now]`. OpenAPI — описати переходи `active ↔ disabled` і вказати, що `disabled_reason` встановлюється сервером.

### AD-14 · Н · `EndpointCreate.url` вимагає `https` у всіх профілях, БД і SEC-02 — лише в `prod`

- **Доказ:** API: `pattern: '^https://'` (порушення → 400). БД: «`https` у профілі `prod`». SRS-NFR-SEC-02: «у профілі `prod` … `http` повертає 422».
- **Виправлення:** прибрати `pattern` з OpenAPI. Перевірку схеми робити в застосунку з відповіддю 422 (`UnprocessableContent`) залежно від профілю.

### AD-15 · Н · `Attempt.event_id` (FUN-07.1) не зберігається в `delivery_attempts`

- **Доказ:** API `Attempt.required` містить `event_id` («поля — з `delivery_attempts` і `delivery_tasks`»). У 2.4.2 денормалізацію обґрунтовано як «журнал спроб … без JOIN», але `event_id` вимагає JOIN за PK для кожного рядка.
- **Виправлення:** додати `delivery_attempts.event_id uuid NOT NULL` до контрольованої денормалізації або прибрати фразу «без JOIN».

### AD-16 · Н · Обмеження API не відображені в БД

- **Доказ:**
  - `Endpoint/Subscription/Environment.version: minimum: 1`, а для `version integer NOT NULL` у БД не задано `DEFAULT 1 CHECK (version ≥ 1)`.
  - `ApiKeyCreate.name maxLength: 100`, а для `api_keys.name` довжина не обмежена.
  - `EnvironmentCreate.drr_weight default: 1`, а в БД значення за замовчуванням не задано.
  - `EnvironmentCreate.max_endpoints minimum: 1`, а в БД лише «≤ 100».
- **Виправлення:** доповнити 2.4.2 відповідними `DEFAULT` і `CHECK`.

### AD-17 · Н · «Остання неархівована версія» не відповідає моделі даних

- **Доказ:** API `EventCreate.schema_version`: «за відсутності — остання неархівована». У БД версії не архівуються, а мають `deprecated_at`. Архівується тип (`event_types.archived_at`). Жодна операція API не встановлює `deprecated_at`.
- **Виправлення:** OpenAPI — «остання версія з `deprecated_at IS NULL`». Додати операцію `POST /v1/event-types/{id}/versions/{v}/deprecate` або прибрати колонку.

### AD-18 · Н · Очищення опублікованих записів outbox (REL-12, ≤ 24 год) не має індексу

- **Доказ:** 2.4.3 містить лише `outbox (id) WHERE published_at IS NULL`. Записи з `published_at IS NOT NULL` вибирати нічим. `outbox` немає в переліку BRIN-індексів.
- **Виправлення:** `outbox (published_at) WHERE published_at IS NOT NULL` або BRIN за `created_at`.

### AD-19 · Н · Області `management:read` і `management:write` не використовує жодна операція

- **Доказ:** `ApiKey.description` і ENUM БД містять ці області, але всі операції керування мають `security: PortalJwt`. Ключ з такою областю не може викликати жодну операцію.
- **Виправлення:** додати до операцій керування альтернативу `- ApiKey: ['management:read']` / `['management:write']` або вилучити ці області з ENUM.

---

## 2. Logic-to-API/Data Mismatch (LG)

### LG-01 · В · `Classify` повертає `'permanent_disable'`, якого немає в `attempt_outcome`

- **Місце:** алгоритм 2, кроки 17, 18, 23, 26; `Classify`, `RecordAttempt` ↔ ERD `DELIVERY_ATTEMPTS.outcome attempt_outcome`; OpenAPI `AttemptOutcome`.
- **Доказ:** алгоритм: «якщо s = 410 — `'permanent_disable'`», «`Rows := RecordAttempt(Task, Resp, Kind, …)`», «`CircuitBreaker.Record(Msg.endpoint_id, Kind)`». БД і API: `success | transient | permanent`.
- **Наслідок:** якщо реалізувати буквально (`outcome := Kind`), то `INSERT` падає на ENUM. Далі Err → відкат → повідомлення не підтверджено → повторна копія не проходить `Claim`, бо `attempt` уже `n + 1`. Оренда спливає, P5 повертає завдання в `scheduled`, і цикл повторюється без кінця: HTTP-запит до отримувача надсилається знову, а endpoint так і не вимикається (FUN-03.3 і FUN-06.4 не виконано).
- **Виправлення:** алгоритм 2 — розділити результат на `Outcome ∈ {success, transient, permanent}` і прапорець `DisableEndpoint := (s = 410)`. У `RecordAttempt` писати `outcome := Outcome`. `CircuitBreaker.Record` приймає `Outcome`. Крок 26 перевіряє `DisableEndpoint`.

### LG-02 · В · Модель паркування: `park_reason` один на endpoint, `kms_unavailable` не має моменту відновлення, `ordering_blocked` не має тригера

- **Місце:** алгоритм 2, крок 9 і підалгоритм `Defer`; алгоритм 3, `AdmissionChain` кроки 1–3 і крок 17 (`EndpointParking.Park`) ↔ ERD `ENDPOINT_STATE.parked_at`, `park_reason`, `resume_at`; `DELIVERY_TASKS.state = 'parked'`.
- **Доказ:**
  - `Defer(Msg, R)`: «`delivery_tasks.state := 'parked'`, `endpoint_state.park_reason := R`, запис `ep:{endpoint_id}` в індексі». Не встановлено ні `parked_at`, ні `resume_at`, хоча за ADR P7 score індексу дорівнює «час переходу до Half-Open».
  - Причина `ordering_blocked` стосується окремого завдання: блокується конкретний `ordering_seq > MinOpenSeq[p]`. Проте зберігається вона в одному полі endpoint-а поряд з `circuit_open` і перезаписує його.
  - У `delivery_tasks` немає `park_reason`.
  - Подію, після якої паркування `ordering_blocked` знімається (перехід завдання з `MinOpenSeq` у термінальний стан), не описано в жодному алгоритмі.
- **Наслідок:** для `kms_unavailable` і `ordering_blocked` у стані `parked` немає виходу. Завдання ніколи не досягають термінального стану (FUN-10, FUN-02.5, REL-14). Перезапис `circuit_open` причиною `kms_unavailable` збиває Half-Open (FUN-04.3).
- **Виправлення:**
  - 2.4 — додати `delivery_tasks.park_reason park_reason` з CHECK «NOT NULL ⇔ `state = 'parked'`». `endpoint_state.park_reason` залишити лише для паркування рівня endpoint-а (`circuit_open`, `kms_unavailable`) і додати CHECK «`parked_at` NOT NULL ⇒ `resume_at` NOT NULL».
  - Алгоритм 2 `Defer` — встановлювати `parked_at := now`, `resume_at := now + T_kms` (наприклад, 30 с) і не перезаписувати `circuit_open`; порядок пріоритету причин задати явно.
  - Алгоритм 2 `RecordAttempt` і `MoveToDlq` — у тій самій транзакції, якщо `Endpoint.ordered` і завдання стало термінальним, переводити наступне за `ordering_seq` завдання `parked/ordering_blocked → scheduled` з `next_attempt_at := now`.

### LG-03 · С · `DrainDisabled` викликається лише для 410; API обіцяє негайний перенос у DLQ і за вилучення

- **Місце:** алгоритм 2, крок 26 ↔ OpenAPI `deleteEndpoint` («Незавершені завдання endpoint-а переходять у DLQ з причиною `endpoint_disabled`»), `updateEndpoint` (`status: disabled`); FUN-06.3 (`no_success_72h`).
- **Доказ:** для вилучення, ручного вимкнення і `no_success_72h` дренаж не викликається. Завдання переходять у DLQ ліниво: лише коли надходить їхнє повідомлення (крок 5). `scheduled` чекають до 3 840 с, а `parked` без `resume_at` (LG-02) не переходять ніколи.
- **Виправлення:** алгоритм 2 і 2.4 — описати `EndpointParking.DrainDisabled(p)` як спільну процедуру (пакетний `UPDATE … SET state := 'dlq', dlq_reason := 'endpoint_disabled' WHERE endpoint_id = p AND state IN ('pending','scheduled','parked')` порціями по 10³ за наявним індексом `(endpoint_id, ordering_seq)`). Викликати її з `deleteEndpoint`, з `updateEndpoint(status = disabled)` і з перевірки FUN-06.3. В OpenAPI написати, що перенос асинхронний.

### LG-04 · С · Колізія `Defer` і невизначений інтерфейс між алгоритмами 3 і 2

- **Місце:** алгоритм 2, `Defer(Msg, R)`; алгоритм 3, крок 17 `Defer(Task, Decision.until)` і крок 15 `DeliverTask(Task)`.
- **Доказ:**
  - Дві підпрограми з однаковою назвою мають різні сигнатури й семантику. В алгоритмі 2 це паркування в БД з `Ack`; в алгоритмі 3 — відкладення до моменту `until` без зміни БД. Для варіанта алгоритму 3 не визначено ні стан у `delivery_tasks`, ні подальшу долю повідомлення брокера.
  - Алгоритм 2 приймає `Msg = (task_id, event_id, endpoint_id, environment_id, n)`, а алгоритм 3 передає `Task` з буфера.
  - `AdmissionChain` читає `Task.ordering_seq`, якого в `Msg` немає.
  - ADR-001 (довідка) відносить переповнення Bulkhead і ліміт частоти до класу (б) «паркування», а алгоритм 3 повертає для них `'defer'`.
- **Виправлення:** алгоритм 3 — перейменувати свою підпрограму на `Postpone(Task, until)` і визначити її: повернення в локальний таймер-буфер репліки без `Ack` і без змін у БД (або `state := 'scheduled'`, `next_attempt_at := until` за ADR P1). Визначити тип елемента черги: `QItem = Msg ∪ {ordering_seq, environment_id}`, де `ordering_seq` заповнює фан-аут у повідомленні `tasks`. Додати `ordering_seq` до схеми повідомлення `tasks` у вхідних даних алгоритму 2.

### LG-05 · С · Воркер змінює `endpoints` без `version`, `disabled_at` і `routing_config_version`

- **Місце:** алгоритм 2, `RecordAttempt` («за `'permanent_disable'` — `endpoints.status := 'disabled'`, `disabled_reason := 'http_410'`») ↔ ERD `ENDPOINTS.version "optimistic lock"`, `disabled_at`; `ENVIRONMENTS.routing_config_version`; OpenAPI ETag і `If-Match`.
- **Доказ:** `version` не збільшується, тому `PATCH` порталу з учорашнім ETag пройде над системною зміною. `disabled_at` залишається NULL, хоча API повертає його поряд з `disabled_reason`. Кеш маршрутизації (PERF-07) не інвалідується. Запис аудиту `endpoint.disable` від `actor_type = 'system'` відсутній (SEC-10).
- **Виправлення:** алгоритм 2 — `UPDATE endpoints SET status := 'disabled', disabled_reason := 'http_410', disabled_at := now, version := version + 1 WHERE id = p AND status = 'active'`. Той самий запит робить `environments.routing_config_version += 1` і `INSERT audit_log`, і все це в транзакції `RecordAttempt`.

### LG-06 · С · `traceparent` губиться між outbox і запитом до отримувача (FUN-07.4)

- **Місце:** алгоритм 1, крок 12 (передає `Batch[i].traceparent`) ↔ вхід алгоритму 2 `Msg = (task_id, event_id, endpoint_id, environment_id, n)` і крок 16 `WebhookTransport.Post(Endpoint.url, Event.payload, Task.id, Ts, Sig, Endpoint.timeout_s)` ↔ OpenAPI `webhooks.deliveredEvent` заголовок `traceparent`; ERD — `traceparent` є лише в `OUTBOX`.
- **Доказ:** у `Msg`, `delivery_tasks` і параметрах `Post` трасування немає. Записи outbox видаляються протягом ≤ 24 год, повідомлення повторних спроб формує планувальник з індексу (`task_id:attempt`), а replay можливий через кілька діб. Критерій SRS: «один `trace_id` у спанах API, ретранслятора, воркера і заголовку `traceparent` запиту до заглушки».
- **Виправлення:** 2.4 — `delivery_tasks.traceparent text` (заповнює фан-аут із заголовка повідомлення `events`). Алгоритм 2 — додати `traceparent` до `Msg` і до параметрів `WebhookTransport.Post` (новий дочірній span-id).

### LG-07 · С · `ordered` змінюється «на льоту», а replay ламає порядок

- **Місце:** OpenAPI `EndpointUpdate.ordered`, `replayDlqTask` ↔ ERD `DELIVERY_TASKS.ordering_seq "NULL для ordered = false"`; алгоритм 3, `AdmissionChain` крок 1.
- **Доказ:**
  - Перемикання `false → true` залишає відкриті завдання з `ordering_seq = NULL`, і порівняння `Task.ordering_seq > MinOpenSeq[p]` з NULL не визначене.
  - Перемикання `true → false` залишає завдання в `parked/ordering_blocked`, і хто їх звільнить, не вказано.
  - Replay повертає завдання зі старим, найменшим `ordering_seq`. Воно стає `MinOpenSeq` і блокує всі новіші події, хоча вони вже могли бути доставлені раніше.
- **Виправлення:** OpenAPI — позначити `ordered` як незмінний після створення (прибрати з `EndpointUpdate`) або описати перехід: 409, поки є відкриті завдання. Для replay в упорядкований endpoint — присвоювати новий `ordering_seq := endpoint_state.next_ordering_seq++` (описати в 2.4 і в `replayDlqTask`). `AdmissionChain` крок 1 — умова `Task.ordering_seq IS NOT NULL AND …`.

### LG-08 · С · Алгоритм 3 не бачить змін `environments`

- **Місце:** алгоритм 3, кроки 2–3 («Ввід Q, Weight[1..E] …», «Deficit[e] := 0 для e := 1…E») ↔ OpenAPI `updateEnvironment` (`drr_weight`, `status`), `createEnvironment`; ERD `ENVIRONMENTS.status`, `routing_config_version`.
- **Доказ:** ваги й E читаються один раз на вході. Нове середовище не має `Deficit[e]`, змінений `drr_weight` не застосовується, а `suspended` / `deleting` продовжують отримувати слоти. Алгоритм 2 також не перевіряє `environments.status`.
- **Виправлення:** алгоритм 3 — на кроці 5 оновлювати `Weight[e]` з кешу конфігурації за `routing_config_version` і ініціалізувати `Deficit[e] := 0` для нових `e`. Виключати з `Active` середовища зі `status <> 'active'`. Поведінку `suspended` (паркування або відмова від прийому 403) задати в OpenAPI для `publishEvent`.

### LG-09 · С · `InFlight[p]`, `CbState[p]` і `ProbeInFlight[p]` зберігаються в пам'яті репліки, хоча ліміти БД глобальні для endpoint-а

- **Місце:** алгоритм 3, `AdmissionChain` кроки 2–6 ↔ ERD `ENDPOINTS.max_concurrency "1..100"`, `ENDPOINT_STATE.resume_at`; SRS-FUN-04.1–04.3, PERF-06 (1–12 реплік), DC-04 (Kafka і RabbitMQ).
- **Доказ:** ці змінні не мають відповідників ні в ERD, ні у Valkey. Для Kafka ключ `endpoint_id` дає репліку-власника, тому ліміт виконується. Для RabbitMQ (quorum queue без шардування за ключем) і під час rebalance Kafka фактична конкурентність досягає `replicas × max_concurrency`, а пробних запитів Half-Open стає кілька.
- **Виправлення:** алгоритм 3 і 2.4.5 — явно записати інваріант «один власник endpoint-а», для RabbitMQ — `x-consistent-hash` exchange або single-active-consumer на шард. Інакше перенести `InFlight` і стан CB у Valkey (атомарні `INCR` з TTL = оренді). Вказати, що `CbState` відновлюється з `endpoint_state.resume_at` після rebalance.

### LG-10 · Н · `AdmissionChain` крок 5 ділить на `rate_limit_per_s`, яке може бути NULL

- **Доказ:** «`now + 1 / Endpoint[p].rate_limit_per_s`», а в БД і API — `NULL = no limit`.
- **Виправлення:** «Якщо `rate_limit_per_s ≠ NULL AND RateLimiter.TryTake(p) = FALSE`, то …».

### LG-11 · Н · Replay не перевіряє передумов, які алгоритм 2 одразу поверне в DLQ

- **Доказ:** `replayDlqTask` повертає 202 для події з `erased_at ≠ NULL` або для endpoint-а `disabled` / `deleted_at ≠ NULL`. Алгоритм 2 (кроки 5–6) тут же повертає таке завдання в DLQ, причому `run` уже збільшено.
- **Виправлення:** OpenAPI — 409 (`Conflict`) з типом `endpoint-disabled` / `event-erased`, перевірка в тій самій транзакції, що й replay.

---

## 3. Наскрізні та внутрішні дефекти, що впливають на інтеграцію (X)

### X-01 · К · RLS з `FORCE` унеможливлює автентифікацію, роботу ретранслятора і фонових завдань

- **Місце:** 2.4 «Конвенції» ↔ ERD `API_KEYS.environment_id "NULL for platform_operator"`, `MEMBERSHIPS` ↔ OpenAPI `securitySchemes` («середовище визначається лише обліковими даними») ↔ алгоритм 1, крок 8 (`LockBatch`), фонові процеси 2.4.4 і P5/P6.
- **Доказ:** БД — для «кожна таблиця з даними середовища клієнта … політики RLS `environment_id = current_setting('app.environment_id')::uuid` з `FORCE ROW LEVEL SECURITY`». Звідси:
  1. Ключ API треба знайти за `key_hash`, коли `app.environment_id` ще не відомий: його визначає саме цей ключ. `current_setting` без `missing_ok` кидає помилку, а з `missing_ok` повертає NULL, і рядок невидимий.
  2. У ключа оператора `environment_id = NULL`, і предикат `NULL = …` ніколи не істинний, тож `platform:admin` не автентифікується ніколи.
  3. Для JWT роль береться «з таблиці memberships» — та сама проблема.
  4. Алгоритм 1 `LockBatch` вибирає `outbox` усіх середовищ однією орендою.
  5. Звірка P5/P6 і `DELETE` за строком зберігання (2.4.4) працюють поза контекстом середовища.
- **Наслідок:** якщо специфікувати буквально, жоден автентифікований запит і жодна публікація не працюють. Розробник змушений буде вимкнути RLS «тихо», і тоді SEC-11 не виконано.
- **Виправлення (2.4, новий підрозділ «Ролі СУБД»):**
  - `app_tenant` — RLS; обробники API після автентифікації виконують `SET LOCAL app.environment_id`.
  - `app_system` — `BYPASSRLS`; лише ретранслятор, фан-аут, звірка P5/P6, планувальник строку зберігання й операторські маршрути, з явним фільтром `environment_id` у кожному запиті, де він відомий.
  - Автентифікація — функції `SECURITY DEFINER auth_api_key(key_hash bytea)` і `auth_membership(iss, sub, environment_id)`, які повертають `(id, environment_id, scopes/role)`.
  - Політики — `current_setting('app.environment_id', true)::uuid`; `users` — без RLS.
  - Алгоритм 2 — `SET LOCAL app.environment_id := Msg.environment_id` у кожній транзакції.
  - Додати матрицю «компонент → роль СУБД → таблиці → права» і контрактний тест «запит без контексту → 0 рядків».

### X-02 · В · DRR після вичерпання слотів починає раунд з `Active[1]` і повторно додає йому квант

- **Місце:** алгоритм 3, кроки 8 і 10 (блок-схема `C11 -->|так| C12 --> C4`).
- **Доказ:** крок 10: «Якщо Slots = 0, то очікувати SlotReleased … і перейти до кроку 4». Кроки 4 → 5 → 7 ставлять `j := 1`, і на кроці 8 `Active[1]` отримує ще `Q · Weight[e]`. В умовах насичення (а саме за них перевіряються FUN-05.3, індекс Джейна ≥ 0,9, і REL-02) слоти вичерпуються в кожному раунді, тож середовища в кінці `Active` не обслуговуються, доки черги перших не спорожніють.
- **Наслідок:** `environments.drr_weight`, що задається через API, фактично не діє. Must-вимоги FUN-05.3 і REL-02 не виконуються.
- **Виправлення:** алгоритм 3 — після очікування слоту повертатися на крок 9 з тим самим `e` (`C12 --> C10`). Квант додавати лише при першому вході в `e` у раунді (прапорець `Granted[e]`, скидається на кроці 22). `StopRequested` перевіряти на кроці 10 після очікування.

### X-03 · В · Оренда лідера ретранслятора неповторно входима і коротша за ітерацію; транзакція тримається під час очікування брокера

- **Місце:** алгоритм 1, кроки 5, 7 і 15; текст «Граничні випадки».
- **Доказ:** «`IsLeader := Lease.Acquire('relay', 10 с)`» виконується на кожній ітерації, а оренда — це «`SET … NX PX` у Valkey». `NX` не спрацьовує, якщо ключ уже існує, навіть коли власник той самий. Тому вже на другій ітерації лідер отримує `FALSE` і чекає, доки ключ спливе (до 10 с). Крім того, «кожна ітерація обмежена … ≈ 14 с» > 10 с, тож оренда спливає посеред ітерації, і з'являються два лідери. Нарешті, «транзакція … з тайм-аутом T_db» (2 с) охоплює `AwaitAcks(T_pub)` (5 с).
- **Наслідок:** публікація призупиняється на секунди, що порушує PERF-04 (p95 лагу ≤ 500 мс). Подвійне лідерство порушує заявлений порядок за ключем `environment_id`. Якщо брокер повільніший за 2 с, транзакцію обриває тайм-аут, кожен пакет відкочується, а повідомлення вже опубліковано — нескінченні дублікати.
- **Виправлення:** алгоритм 1:
  - `Lease.Acquire` — `SET key token NX PX` або, якщо `GET = token`, `PEXPIRE` (Lua), з токеном екземпляра.
  - TTL ≥ 3 × максимальна ітерація (30 с).
  - Перед кроком 16 перевіряти, що оренда все ще належить екземпляру.
  - T_db визначити як `statement_timeout`, а `idle_in_transaction_session_timeout` встановити > T_pub + T_db.
  - Альтернатива: оскільки лідер один, вибирати пакет без блокування, публікувати поза транзакцією, а `published_at` фіксувати короткою транзакцією.

### X-04 · Н · «Гарячі» рядки на шляху кожного запиту

- **Доказ:** `RecordAttempt` за кожного успіху пише `endpoint_state.last_success_at := now`. `api_keys.last_used_at` оновлюється на кожен `publishEvent`. Обидва записи — у рядок, спільний для всього потоку endpoint-а чи ключа. За ПН-1 це ≈ 50 оновлень/с на рядок: блокування рядка в кожній транзакції і роздування MVCC.
- **Виправлення:** оновлювати умовно — `… WHERE last_success_at < now() - interval '1 minute'` (точність 72-годинного правила не страждає). `last_used_at` — так само, або агрегувати у Valkey.

### X-05 · Н · Елементи схеми без операцій API

- **Доказ:** `users` і `memberships` не мають операцій керування, тож адміністраторів середовища не додати. `audit_log` має індекс «Перегляд аудиту середовища», але операції читання немає. `event_type_versions.json_schema` не повертається жодною операцією: `EventTypeVersion` не містить схеми, `GET` відсутній. Стан `endpoint_state` (паркування, CB) не видно в `Endpoint`.
- **Виправлення:** або додати операції (`GET /v1/event-types/{id}/versions/{v}`, `GET /v1/audit-log`, `…/members`), або явно зазначити в 2.4, що ці дані заповнює seed або IdP і вони поза MVP.

### X-06 · Н · Тіло вебхука не несе `schema_version` і `event_id`

- **Доказ:** `webhooks.deliveredEvent.requestBody` = `EventCreate`, тобто точні байти вхідного запиту (`events.payload`). Якщо постачальник опустив `schema_version`, отримувач не знає, за якою версією валідовано `data`. `event_id` теж не передається (`webhook-id` = `task_id`).
- **Виправлення:** задокументувати це обмеження або додати заголовки `webhook-event-id` і `webhook-schema-version`. Тіло при цьому не змінюється, і підпис над вихідними байтами зберігається.

### X-07 · Н · Момент інкременту `attempt` в алгоритмі 2 відрізняється від ADR-001 P1, на який посилається 2.4

- **Доказ:** 2.4.2: «fencing-токен P1/P4». ADR P1: «`reschedule` … `attempt = n + 1`». Алгоритм 2: `Claim` встановлює `attempt := n + 1`, а `RecordAttempt` `attempt` не змінює. Значення в ключі індексу однакові (`task_id:n+1`), тож поведінка коректна, але посилання вводить в оману.
- **Виправлення:** у 2.4.2 написати «інкремент під час захоплення (алгоритм 2, `Claim`)» або оновити P1 в ADR.

---

## 4. Перевірені й узгоджені зв'язки

### 4.1. Матриця «сутність ↔ таблиця ↔ схема API ↔ алгоритм»

| Сутність | Таблиця | Схеми / операції API | Алгоритм | Узгоджено (перевірено поле за полем) | Зауваження |
| --- | --- | --- | --- | --- | --- |
| Середовище | `environments` | `Environment`, `EnvironmentCreate/Update`, `EnvironmentStatus` | А1: ключ `environment_id`; А3: `Weight[e] := drr_weight` | `id` uuid; `slug` `^[a-z0-9-]{3,63}$` = pattern; `name` 1–200; `ingest_rate_per_s`/`ingest_burst` > 0, 100/200 = `minimum: 1`, default 100/200; `drr_weight` smallint 1–1000 = 1–1000; `max_endpoints` ≤ 100, `max_subscriptions` ≤ 1000; `version` ↔ ETag; `status` ENUM = `EnvironmentStatus`; 409 ↔ UNIQUE `slug` | AD-03, AD-12, AD-16, LG-08 |
| Користувач, членство | `users`, `memberships` | `PortalJwt` (`env_admin`, `env_viewer`) | — | `membership_role` = області дії `PortalJwt`; UNIQUE (`oidc_issuer`, `oidc_subject`) ↔ `iss`/`sub`; e-mail адміністраторам (FUN-06.4) = JOIN `memberships(role = env_admin)` → `users.email` | X-01, X-05 |
| API-ключ | `api_keys` | `ApiKey`, `ApiKeyCreate/Created`, `ApiKeyScope`, `revokeApiKey` | — | `key_hash` 32 Б ↔ SHA-256; `key` `whk_` + 32 base62 (≈ 190 біт ≥ 128); `key_prefix` ↔ `^whk_[A-Za-z0-9]{4}$`; `expires_at`/`revoked_at`/`last_used_at` nullable = `[string, null]`; ENUM з 4 областей ідентичний | AD-01, AD-19, X-04 |
| Тип події та версія | `event_types`, `event_type_versions` | `EventType*`, `EventTypeVersion*`, `EventTypeName` | прийом | `name` `^[a-z0-9_.]{1,128}$` = `EventTypeName`; UNIQUE (`environment_id`, `name`) ↔ 409; `archived_at` ↔ `include_archived` і 422; `schema_version` integer ≥ 1; `latest_schema_version` обчислюється за PK; зв'язок `\|\|--\|{` ↔ `EventTypeCreate.json_schema` обов'язкове | AD-10, AD-17, X-05 |
| Endpoint | `endpoints` | `Endpoint*`, `EndpointStatus`, `DisableReason` | А2: `url`, `timeout_s`, `status`, `deleted_at`; А3: `ordered`, `max_concurrency`, `rate_limit_per_s` | `url` ≤ 2048; `timeout_s` 1–30 / 15 = 1–30 / 15; `max_concurrency` 1–100 / 10 = 1–100 / 10; `rate_limit_per_s` NULL або > 0 = `[integer, null] minimum 1`; `ordered` NOT NULL = boolean; ENUM `endpoint_status`, `disable_reason` ідентичні; `version` ↔ ETag/If-Match `^"[0-9]+"$`; м'яке вилучення ↔ `deleteEndpoint` 204 | AD-13, AD-14, LG-03, LG-05, LG-07 |
| Стан endpoint-а | `endpoint_state` | — (внутрішня) | А2: `last_success_at`, `park_reason`; А3: `ordering_seq` / `next_ordering_seq` | `park_reason` ENUM містить усі три значення алгоритмів (`circuit_open`, `ordering_blocked`, `kms_unavailable`); 1:1 (`\|\|--\|\|`) | LG-02, X-04 |
| Підписка | `subscriptions` | `Subscription*`, `SubscriptionFilter` | фан-аут (поза 2.6) | `filter` jsonb NULL / об'єкт ≤ 4 КБ, глибина ≤ 8 = `[object, null]` + опис; `event_type` (назва) ↔ `event_type_id` через UNIQUE (`environment_id`, `name`); `enabled` default true; `version` ↔ ETag; індекс маршрутизації | AD-06, AD-09 |
| Секрет підпису | `signing_secrets` | `SigningSecret`, `SecretRotationRequest`, `SecretRotated`, `EndpointCreated.signing_secret` | А2: `SecretResolver.Active(…, now)`, `KmsErr` | `transition_hours` (1–168 год) → `valid_until`; `valid_from` ↔ `SecretRotated.valid_from`; `previous_valid_until` ↔ `valid_until` старого; два активні секрети ↔ два підписи в `webhook-signature` (pattern з пробілом); envelope (ciphertext, nonce 12 Б, `wrapped_dek`, `kek_*`) ↔ показ один раз; `\|\|--\|{` ↔ секрет у відповіді `createEndpoint` | AD-11 |
| Подія | `events` | `EventCreate`, `EventAccepted`, `ErasureAccepted`, тіло вебхука | А1: `Envelope` (JOIN); А2: `payload`, `erased_at` | `id` UUIDv7 = `event_id`; `payload` ≤ 262 144 Б ↔ 413; text = точні байти ↔ підпис над `Event.payload` і тіло вебхука; `created_at` ↔ `EventAccepted.created_at`; `erased_at` ↔ `eraseEvent` і крок 6 А2 | AD-08, AD-17, X-06 |
| Ідемпотентність | `idempotency_keys` | заголовок `Idempotency-Key`, 409 / 422 / 202 | — | ключ ≤ 255 ↔ `maxLength: 257` з лапками SF-String (зберігати внутрішнє значення без лапок); `request_sha256` ↔ 422; PK (`environment_id`, ключ) ↔ «у межах середовища»; 24 год ↔ `expires_at` + індекс | AD-02 |
| Outbox | `outbox` | — | А1 | `id` bigint identity ↔ `ORDER BY id`; частинний індекс `(id) WHERE published_at IS NULL` ↔ `LockBatch`; `published_at` ↔ крок 16; `environment_id` ↔ ключ повідомлення; `traceparent` 55 символів ↔ `Traceparent` `^[0-9a-f]{2}-[0-9a-f]{32}-[0-9a-f]{16}-[0-9a-f]{2}$` (2 + 32 + 16 + 2 + 3 = 55); MongoDB — оренда Valkey = `Lease` А1 | AD-18, X-03 |
| Завдання доставки | `delivery_tasks` | `DlqTask`, `ReplayAccepted`, `webhook-id` | А2: `Claim`, `RecordAttempt`, `MoveToDlq`; А3: черги | `id` uuid = `webhook-id` (`format: uuid`), однаковий для спроб і replay; усі 6 значень `task_state` використано, інших немає; `dlq_reason` ENUM = `DlqReason` = значення А2; `run` ≥ 0 ↔ `run minimum 0`; replay: `run + 1` ↔ `ReplayAccepted.run minimum 1`, `state const scheduled` + `next_attempt_at` ↔ CHECK «NOT NULL ⇔ scheduled»; `run_attempt` 0–8 ↔ R_max = 8 (крок 20 `r < R_max`); fencing `attempt = n` ↔ `Claim`/`RecordAttempt`; UNIQUE (`event_id`, `endpoint_id`) ↔ FUN-02.4; `lease_until` ↔ `now + timeout_s + T_margin`; `last_status_code` / `last_error_class` ↔ поля `DlqTask` | AD-04, AD-05, AD-06, LG-01, LG-02, LG-06, LG-07 |
| Спроба доставки | `delivery_attempts` | `Attempt`, `AttemptOutcome`, `AttemptPage` | А2: `RecordAttempt` | PK (`task_id`, `attempt`) ↔ `attempt := Task.attempt` (≥ 1 після `Claim` = `minimum: 1`); `duration_ms` 0–60 000 = 0–60 000; `status_code` 100–599 nullable; `response_excerpt` ≤ 1024 Б ↔ base64 `maxLength: 1368` (4·⌈1024/3⌉ = 1368); `outcome` ENUM = `AttemptOutcome`; індекс `(endpoint_id, started_at DESC)` ↔ фільтр `from`/`to` | AD-04, AD-06, AD-07, AD-15, LG-01 |
| Аудит | `audit_log` | `Problem.trace_id` | — | `trace_id` 32 hex = `^[0-9a-f]{32}$` = trace-id з `traceparent`; `actor_type` (`user`/`api_key`/`system`) ↔ `PortalJwt`/`ApiKey`/воркер | LG-05, X-05 |

### 4.2. Узгоджені типи, формати й одиниці

| Перевірка | API | БД | Алгоритм | Результат |
| --- | --- | --- | --- | --- |
| Ідентифікатори | `format: uuid` (усі path-параметри, `*_id`) | `uuid` UUIDv7 | `Task.id`, `Msg.*_id` | ✓ |
| Моменти часу | `format: date-time` | `timestamptz` UTC | `now` (порт `Clock`, UTC) | ✓ (точність — AD-07) |
| Тайм-аут endpoint-а | `timeout_s` 1–30, с | smallint 1–30, с | `Post(…, timeout_s)`, оренда `now + timeout_s + T_margin(15 с)` | ✓ |
| Тривалість спроби | `duration_ms` 0–60000, мс | integer 0–60 000 мс | — | ✓ |
| `webhook-timestamp` | integer, Unix-секунди | — | `Ts := ⌊now⌋` | ✓ |
| `Retry-After` | integer ≥ 1, с | — | `NextDelay(r, RA)`: RA, cap = 21 600 с | ✓ |
| Ліміт частоти endpoint-а | `rate_limit_per_s`, 1/с | integer | `now + 1/rate_limit_per_s` (с) | ✓ (NULL — LG-10) |
| Ротація | `transition_hours` 1–168, год | `valid_until` timestamptz | `SecretResolver.Active` | ✓ |
| Квота прийому | `ingest_rate_per_s`, `ingest_burst` | integer > 0 | — (Token Bucket) | ✓ |
| Вікно ідемпотентності | 24 год (опис) | `expires_at = created_at + 24 год` | — | ✓ |
| Розклад повторів | — | `run_attempt` 0–8 | base = 60 с, межі 60…3 840 с для r = 1…7, DLQ при r = 8 | ✓ (FUN-03.4, 03.5) |
| Розмір тіла | 413 при > 256 КБ | `payload` ≤ 262 144 Б; MySQL `MEDIUMTEXT` | — | ✓ |

ENUM, що збігаються повністю: `environment_status` (API Update — підмножина без `deleting`, див. AD-03), `membership_role`, `api_key_scope`, `endpoint_status`, `disable_reason`, `task_state`, `dlq_reason`, `park_reason`, `attempt_outcome` (з боку API). Розбіжності є в `error_class` (AD-04) і в результаті `Classify` (LG-01).

---

## 5. Production Readiness — чек-ліст

| № | Критерій | Статус | Підстава |
| --- | --- | --- | --- |
| 1 | Ідентифікатори: UUID в API = uuid у БД | PASS | 4.2 |
| 2 | Формат і точність часу | WARN | AD-07 |
| 3 | Одиниці (с / мс / год / 1/с) | PASS | 4.2 |
| 4 | ENUM-домени API = БД = алгоритми | FAIL | AD-04, LG-01 |
| 5 | Nullable, мінімуми й обов'язковість полів | WARN | AD-05, AD-16 |
| 6 | Довжини й діапазони (url, тайм-аути, ліміти, excerpt, ключі, traceparent) | PASS | 4.1 |
| 7 | Оптимістичне блокування (ETag ↔ `version`) | WARN | AD-12, LG-05 |
| 8 | Ідемпотентність прийому (FUN-01.4–01.5) | FAIL | AD-02 |
| 9 | Повнота CRUD для Must-вимог | FAIL | AD-03 (FUN-12) |
| 10 | Ізоляція середовищ / RLS (SEC-11) | FAIL | X-01 |
| 11 | Авторизація й області дії | FAIL | AD-01; WARN AD-19 |
| 12 | Індекси під фільтри, keyset і фонові завдання | WARN | AD-06, AD-08, AD-18 |
| 13 | Покриття автомата `delivery_tasks` алгоритмами (вихід з кожного стану) | FAIL | LG-02 (`parked` без виходу) |
| 14 | Fencing і at-least-once (P1/P4, UNIQUE завдань, PK спроб) | PASS | 4.1 |
| 15 | Правило повторів / DLQ / replay (`run`, `run_attempt`, R_max, backoff) | PASS | 4.1, 4.2 (замітки LG-07, LG-11) |
| 16 | Підпис і ротація секретів (Standard Webhooks, два підписи) | PASS | 4.1 (WARN AD-11) |
| 17 | Трасування W3C наскрізно (FUN-07.4) | WARN | LG-06 |
| 18 | Справедливість DRR і ваги з API (FUN-05.3, REL-02) | FAIL | X-02, LG-08 |
| 19 | Ретранслятор: лідерство, тайм-аути, PERF-04 | FAIL | X-03 |
| 20 | Bulkhead / Circuit Breaker у кількох репліках і брокерах | WARN | LG-09 |
| 21 | Вимкнення, вилучення endpoint-а та DLQ | WARN | AD-13, LG-03 |
| 22 | Строк зберігання й GDPR-стирання | WARN | AD-08, AD-18 |
| 23 | Контракт помилок (409 / 412 / 422 / 428 / 503 відповідають умовам БД) | WARN | AD-09, AD-10, AD-14 |
| 24 | Переносність MySQL / MongoDB (2.4.5) | WARN | AD-06 (частинні індекси), LG-09 |
| 25 | Узгодженість назв підпрограм та інтерфейсів між алгоритмами | WARN | LG-04 |

Разом: PASS — 6, WARN — 11, FAIL — 8.

---

## 6. Вердикт

**НЕ ГОТОВО** до передачі в розробку (розділ 3 диплому).

**Showstopper (К):**

- **X-01** — модель RLS з `FORCE` блокує автентифікацію API-ключем і JWT, а також ретранслятор, звірку й очищення. Потрібна модель ролей СУБД і функції автентифікації `SECURITY DEFINER`.

**Блокери модулів (В), без яких відповідний модуль дасть баг інтеграції:**

- **AD-01** — env_admin може видати ключ з `platform:admin` (ескалація привілеїв).
- **AD-02** — `processing` після 503 блокує ключ ідемпотентності на 24 год.
- **AD-03** — вилучення середовища (FUN-12, Must) відсутнє в API.
- **LG-01** — `permanent_disable` поза ENUM `attempt_outcome` → нескінченний цикл повторів на 410.
- **LG-02** — паркування без моменту відновлення і з одним `park_reason` на endpoint → завдання застрягають у `parked`.
- **X-02** — DRR повторно нараховує квант `Active[1]` → голодування середовищ, ваги з API не діють.
- **X-03** — неповторно входима оренда і тайм-аут транзакції ретранслятора → паузи публікації та дублікати.

**Умови переходу до «готово з умовами»:** закрити X-01 і всі сім В-зауважень правками 2.4, OpenAPI та 2.6, як описано вище. С-зауваження (AD-04…AD-13, LG-03…LG-09) внести до беклогу розділу 3 як обов'язкові до кінця першої ітерації реалізації. Н-зауваження — на розсуд автора.

Сильні сторони, які слід зберегти: строгий fencing за `attempt`, розділення `attempt` і `run_attempt` для replay, точні байти `payload` для HMAC, складені FK з `environment_id`, відповідність ENUM станів завдань і причин DLQ між трьома артефактами, а також точні відповідності розмірностей (1024 Б ↔ base64 1368, traceparent 55, Idempotency-Key 255 ↔ 257).
