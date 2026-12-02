# Повторна перевірка інтеграційної цілісності після виправлень (2.4 · OpenAPI · 2.6)

Предмет: `2_design_24.md` (разом з ERD; вбудований Mermaid ідентичний `data/erd_v2.mmd`), `api/openapi.yaml` (усі 76 `$ref` розв'язуються, невикористаних компонентів немає), `2_design_26.md` (вбудовані схеми ідентичні `algo/mmd/a1–a3.mmd`). Базою для порівняння були `integration_review_report.md` і попередні версії `data/desc_24.md` та `algo/desc_26.md`.

Критерій оцінки: чи усунуто саму розбіжність, навіть якщо автор виправив її інакше, ніж пропонував аудитор.

## 0. Підсумок

| | ЗАКРИТО | ЧАСТКОВО | НЕ ЗАКРИТО |
| --- | --- | --- | --- |
| AD (19) | 15 | 4 | 0 |
| LG (11) | 9 | 2 | 0 |
| X (7) | 4 | 2 | 1 |
| **Разом (37)** | **28** | **8** | **1** |

Закрито К-зауваження X-01 і всі сім В-зауважень (AD-01, AD-02, AD-03, LG-01, LG-02, X-02, X-03). Виправлення внесли або виявили **11 нових розбіжностей**: 1 рівня В, 5 рівня С, 5 рівня Н (розділ 2).

**Вердикт: ГОТОВО З УМОВАМИ** (розділ 4).

## 1. Статус 37 зауважень

| ID | Рів. | Статус | Доказ (де виправлено) / що лишилося |
| --- | --- | --- | --- |
| AD-01 | В | ЗАКРИТО | OpenAPI `TenantApiKeyScope: [events:write]` у `ApiKeyCreate.scopes`; 2.4.2 `api_keys.scopes` CHECK `(env IS NULL AND scopes='{platform:admin}') OR (env IS NOT NULL AND NOT 'platform:admin'=ANY(scopes))`. |
| AD-02 | В | ЗАКРИТО | ERD/2.4.2 `idempotency_keys.locked_until`; 409 лише за `processing AND locked_until > now`; прострочений рядок перехоплюється; `completed` фіксується в одній транзакції з `events` і `outbox`; синхронізовано з `IdempotencyInProgress`. Тривалість оренди див. N-03. |
| AD-03 | В | ЗАКРИТО | `DELETE /v1/environments/{id}` (`deleteEnvironment`, 202, `If-Match`, `platform:admin`); 2.4.2 `status` → `deleting`; 2.4.4 описує порядок каскаду; А2 крок 5 `Env.status='deleting'`; А3 крок 5 виключає неактивні середовища. Переходи станів див. N-05. |
| AD-04 | С | ЗАКРИТО | `ErrorClass` містить 6 значень без `http_status`, як і 2.4.2; «рівно одне з двох NOT NULL». |
| AD-05 | С | ЗАКРИТО | `DlqTask.attempt: minimum: 0` з описом «0 — жодної HTTP-спроби». |
| AD-06 | С | ЧАСТКОВО | 2.4.3: DLQ `(environment_id\|endpoint_id, dlq_at DESC, id)`, спроби `(endpoint_id, started_at DESC, task_id, attempt)`, підписки `(environment_id, endpoint_id, id)`. Лишилося: у 2.4.5 для MySQL відображено 4 частинні індекси з 9. Бракує `(state, endpoint_id, dlq_at, id)`, `outbox(published_at)`, `events(erased_at)`, двох індексів `subscriptions` і часткового UNIQUE підписок. |
| AD-07 | С | ЧАСТКОВО | Конвенції 2.4 задають `timestamptz(3)`. Лишилося: схема OpenAPI `Timestamp` не вказує точність до мс; у 2.4.5 MySQL — `DATETIME(6)` (N-08). |
| AD-08 | С | ЗАКРИТО | 2.4.3 `events(erased_at) WHERE erased_at IS NOT NULL AND payload IS NOT NULL`; 2.4.2 `erase_before = erased_at + 30 діб`; 2.4.4 описує фонове стирання. Ідемпотентність повторного `DELETE` не записано (Н). |
| AD-09 | С | ЗАКРИТО | 2.4.2 `UNIQUE (endpoint_id, event_type_id) WHERE deleted_at IS NULL`; `createSubscription` описує 409. Неточності формулювання й розміщення — N-11. |
| AD-10 | С | ЗАКРИТО | `createEventTypeVersion` має `'409'`; 2.4.2 обчислює `max + 1` під `SELECT … FOR UPDATE` рядка `event_types`. |
| AD-11 | С | ЗАКРИТО | `rotateEndpointSecret`: 409, поки триває перехідний період; 2.4.2 «активних ≤ 2», ротація під `FOR UPDATE` рядка `endpoints`. |
| AD-12 | С | ЗАКРИТО | Додано `getEnvironment` з ETag. Без `listEnvironments` розбіжність теж усунуто: id відомий з `Location` після створення. |
| AD-13 | С | ЧАСТКОВО | `endpoint_state.reenabled_at`, вікно `[max(now−72 год, reenabled_at), now]`; `updateEndpoint` описує `manual`/`disabled_at` і їх обнулення; CHECK «`disabled_reason`, `disabled_at` NOT NULL ⇔ `disabled`». Лишилося: ніде не сказано, що `disable_notified_at` обнуляється під час повторного ввімкнення. Тоді після повторного автовимкнення e-mail FUN-06.4 не надійде. |
| AD-14 | Н | ЗАКРИТО | `pattern: '^https://'` прибрано; в описі `url`: «у профілі `prod` лише `https` (інакше 422)». Те саме в 2.4.2. |
| AD-15 | Н | ЗАКРИТО | `delivery_attempts.event_id` NOT NULL (ERD «denormalized», 2.4.2); `RecordAttempt` пише `event_id := Task.event_id`. |
| AD-16 | Н | ЧАСТКОВО | `DEFAULT 1, ≥ 1` для `environments.version` і `endpoints.version`, `name ≤ 100`, `drr_weight` default 1, діапазони 1–100 і 1–1000. Лишилося: для `subscriptions.version` обмежень немає; значення за замовчуванням `max_endpoints = 100` і `max_subscriptions = 1000` (OpenAPI) у БД не задано. |
| AD-17 | Н | ЗАКРИТО | `EventCreate.schema_version` описано як «остання версія з `deprecated_at IS NULL`»; 2.4.2 «`deprecated_at` у MVP — лише міграцією». |
| AD-18 | Н | ЗАКРИТО | 2.4.3 `outbox(published_at) WHERE published_at IS NOT NULL`. |
| AD-19 | Н | ЗАКРИТО (інакше) | `management:*` вилучено: `ApiKeyScope: [events:write, platform:admin]`; 2.4.2 називає лише ці дві області; `securitySchemes.ApiKey` уточнює: «операції керування — лише `PortalJwt`». Перелік значень ENUM `api_key_scope` у 2.4.2 краще записати явно (Н). |
| LG-01 | В | ЗАКРИТО | `Classify` повертає `(Outcome, Disable)`, де `Outcome ∈ attempt_outcome`; 410 → (`permanent`, TRUE); `RecordAttempt` пише `outcome := Outcome`; крок 26 і вузол B33 перевіряють `Disable`. |
| LG-02 | В | ЗАКРИТО | `delivery_tasks.park_reason` з CHECK «NOT NULL ⇔ `parked`»; `endpoint_state.park_reason` має лише `circuit_open` і `kms_unavailable`, `parked_at ⇒ resume_at`; `Defer` встановлює `parked_at` і `resume_at := now + T_kms` і не перезаписує `circuit_open`; `ReleaseNextOrdered` викликається з `RecordAttempt` і `MoveToDlq`. Як це реалізувати буквально, див. N-01 і N-02. |
| LG-03 | С | ЗАКРИТО | `EndpointParking.DrainDisabled(p)` визначено (пакети по 10³) і викликається з `deleteEndpoint`, `updateEndpoint(disabled)`, FUN-06.3 і `deleteEnvironment`; OpenAPI: «асинхронно». Конфлікт з CHECK — N-01. |
| LG-04 | С | ЗАКРИТО | А3 використовує `Postpone(Task, until)`: таймер-буфер, без `Ack` і без змін у СУБД. `Msg` доповнено полями `ordering_seq` і `traceparent`. Тип `Task` ↔ `Msg` не названо явно (N-09). |
| LG-05 | С | ЗАКРИТО | `RecordAttempt`: `disabled_at := now`, `version := version + 1`, `WHERE status = 'active'`, `routing_config_version + 1`, `INSERT audit_log (system)`; 2.4.2 `endpoints.status` описує те саме. |
| LG-06 | С | ЗАКРИТО | `delivery_tasks.traceparent` (ERD, 2.4.2); `traceparent` додано до `Msg` і до параметрів `WebhookTransport.Post` (крок 16, B18). |
| LG-07 | С | ЗАКРИТО | `ordered` незмінне: його немає в `EndpointUpdate`, обмеження є в описі `updateEndpoint` і в 2.4.2; replay присвоює новий `ordering_seq` (`replayDlqTask`, 2.4.2). |
| LG-08 | С | ЧАСТКОВО | А3 крок 5 і вузол C5 оновлюють `Weight` і `EnvStatus` з кешу за `routing_config_version`, задають `Deficit[e] := 0` для нових середовищ і фільтр `status = 'active'`. Лишилося: поведінку `publishEvent` для `suspended` не описано в OpenAPI; доля завдань неактивних середовищ у буфері — N-04. |
| LG-09 | С | ЧАСТКОВО | А3 записує інваріант «один власник endpoint-а»: Kafka — ключ `endpoint_id`, RabbitMQ — `x-consistent-hash`; `CbState` відновлюється з `endpoint_state.resume_at`. Лишилося: (1) жоден алгоритм не записує `endpoint_state.park_reason = 'circuit_open'` і `resume_at` у момент відкриття CB, бо `EndpointParking.Park` пише лише `delivery_tasks.park_reason`; відновлювати нема з чого. (2) `x-consistent-hash` без single-active-consumer на чергу не гарантує одного власника. (3) 2.4.5 інваріант не згадує. |
| LG-10 | Н | ЗАКРИТО | `AdmissionChain` крок 5: `rate_limit_per_s ≠ NULL AND TryTake = FALSE`. |
| LG-11 | Н | ЗАКРИТО | `replayDlqTask` повертає 409, якщо endpoint вимкнено чи вилучено або подію стерто. |
| X-01 | К | ЗАКРИТО | 2.4.6: ролі `app_tenant` (RLS) і `app_system` (BYPASSRLS); функції `auth_api_key` і `auth_membership` з `SECURITY DEFINER`; `current_setting(…, true)`; `users` без RLS; контрактний тест. 2.6: А1 працює з `app_system`, А2 — з `app_tenant` і `SET LOCAL`. Блокер знято; залишки — N-06, N-07. |
| X-02 | В | ЗАКРИТО | А3 крок 10: «… інакше — до кроку 9» (вузол `C12b -->\|ні\| C10`). Квант нараховується лише на кроці 8; `StopRequested` перевіряється після очікування. |
| X-03 | В | ЗАКРИТО | `Lease.AcquireOrRenew(…, Token, T_lease)` реалізовано Lua-скриптом `NX` / `PEXPIRE`; T_lease = 30 с > 14 с; перед `UPDATE` крок 16 і вузол A15b перевіряють `Lease.Holds`; T_db = `statement_timeout`, `idle_in_transaction_session_timeout` = 10 с > T_pub + T_db. Побічний ефект — N-03. |
| X-04 | Н | ЧАСТКОВО | `last_success_at` оновлюється не частіше 1 раз/хв (`RecordAttempt`, 2.4.2). Лишилося: `api_keys.last_used_at` не змінено. Нова умова не спрацьовує для NULL — N-02. |
| X-05 | Н | НЕ ЗАКРИТО | Як і заявляв автор: немає операцій для `users`/`memberships`, `audit_log`, `json_schema` версії і `endpoint_state`, а 2.4 не містить застереження «seed/IdP, поза MVP». |
| X-06 | Н | ЧАСТКОВО | `webhooks.deliveredEvent` документує, що тіло може не містити `schema_version`. Те, що `event_id` отримувачу не передається (`webhook-id` = `task_id`), не задокументовано. |
| X-07 | Н | ЗАКРИТО | 2.4.2 `delivery_tasks.attempt`: «інкремент у `Claim` (алгоритм 2), fencing-токен P4». |

## 2. Нові розбіжності

### N-01 · В · Переходи станів в А2 порушують CHECK «⇔ state» таблиці `delivery_tasks`

- **Доказ.** 2.4.2: `next_attempt_at` NOT NULL ⇔ `scheduled`; `park_reason` NOT NULL ⇔ `parked` (CHECK новий, з LG-02). 2.6:
  - `DrainDisabled` (новий, з LG-03) робить `SET state := 'dlq', dlq_reason, dlq_at … WHERE state IN ('pending','scheduled','parked')` і не обнуляє `next_attempt_at` та `park_reason`. Для `scheduled` і `parked` рядків це порушення CHECK.
  - `Defer` (переписаний) робить `state := 'parked'` без `next_attempt_at := NULL` і без fencing `attempt = n AND state IN ('pending','scheduled')`. Застаріла копія повідомлення може «паркувати» завдання в `in_flight`, `succeeded` або `dlq`.
  - Ті самі прогалини, які існували раніше й не потрапили до 37 зауважень: `Claim` (`scheduled → in_flight` без `next_attempt_at := NULL`) і `MoveToDlq` (`scheduled → dlq`).
- **Наслідок.** Якщо реалізувати буквально, кожне повторне захоплення `scheduled` завдання падає на CHECK, і повтори (FUN-03.4) не виконуються. `DrainDisabled` падає для `deleteEndpoint` і `deleteEnvironment`.
- **Виправлення.** У `Claim`, `MoveToDlq`, `DrainDisabled` і `Defer` явно обнуляти поля, прив'язані до стану, що його залишає завдання (`next_attempt_at`, `park_reason`), а в `Defer` додати fencing `WHERE id = … AND attempt = n AND state IN ('pending','scheduled')`.

### N-02 · С · Нові умови не враховують NULL

- **Доказ.** `RecordAttempt`: `endpoint_state.last_success_at := now WHERE last_success_at < now − 1 хв`. Для нового endpoint-а `last_success_at` = NULL, умова не виконується ніколи, а значення за замовчуванням у 2.4.2 не задано. `Defer`: «якщо `endpoint_state.park_reason ≠ 'circuit_open'`» — для NULL у SQL це не TRUE, тому `parked_at` і `resume_at` не встановлюються.
- **Наслідок.** Здоровий новий endpoint вимикається за FUN-06.3 через 72 год. Паркування `kms_unavailable` не має `resume_at`, тобто повертається дефект LG-02.
- **Виправлення.** `WHERE last_success_at IS NULL OR last_success_at < now − 1 хв`; `park_reason IS DISTINCT FROM 'circuit_open'` (або `IS NULL OR …`). Альтернатива — ініціалізувати `endpoint_state` під час створення endpoint-а (`last_success_at := created_at`).

### N-03 · С · Оренда ідемпотентності `2·T_db` не обмежує тривалість транзакції після нового визначення T_db

- **Доказ.** 2.4.2: `locked_until = created_at + 2·T_db`. 2.6 (виправлення X-03): «T_db — `statement_timeout` окремого запиту». Транзакція прийому містить кілька запитів (`events`, `outbox`, `idempotency_keys`), тож може тривати довше за 2·T_db = 4 с. Перехоплення `WHERE locked_until <= now()` дає другу активну обробку того самого ключа. Фіксація `completed` не має предиката власника.
- **Наслідок.** Дві події на один `Idempotency-Key` (FUN-01.4).
- **Виправлення.** Окремий T_tx (PostgreSQL 18: `transaction_timeout`) і `locked_until = created_at + T_tx + запас`. Фіксувати `UPDATE … SET state = 'completed' WHERE state = 'processing' AND locked_until = :own_lock`; якщо змінено 0 рядків, виконувати відкат.

### N-04 · С · Завдання неактивних середовищ назавжди лишаються в буфері репліки

- **Доказ.** А3 крок 5 виключає з `Active` середовища зі статусом, відмінним від `active`, але `Queue[e]` таких середовищ ніхто не дренує, не підтверджує (`Ack`) і не переносить у СУБД. Через це перевірка `Env.status = 'deleting'` на кроці 5 А2 досяжна лише за гонки. OpenAPI не описує поведінку `suspended` (LG-08).
- **Наслідок.** Буфер `M_buf` заповнюється повідомленнями `suspended`/`deleting` середовищ. Для Kafka непідтверджені зсуви тримають розділ, спільний з іншими середовищами, що порушує REL-02.
- **Виправлення.** Для `deleting` — передавати завдання в А2 (крок 5 перенесе їх у DLQ) або робити `Ack` і відкидати. Для `suspended` — `Ack` + паркування в СУБД (нова причина або `next_attempt_at` після відновлення), а в `publishEvent` описати 403 чи прийом без доставки.

### N-05 · С · Не визначено переходів стану середовища після `deleteEnvironment`

- **Доказ.** `EnvironmentUpdate.status: [active, suspended]` не забороняє `PATCH status: active` для середовища в стані `deleting`, тобто «воскресіння» посеред каскаду 2.4.4. Відповіді на повторний `DELETE` (409 чи ідемпотентне 202) теж не описано.
- **Виправлення.** OpenAPI: для `updateEnvironment` і повторного `deleteEnvironment` над `deleting` повертати 409 (або 404). 2.4.2: автомат `active ⇄ suspended → deleting`, де `deleting` — термінальний стан.

### N-06 · С · `auth_membership(iss, sub, environment_id)` потребує `environment_id`, якого запит не несе

- **Доказ.** 2.4.6 визначає сигнатуру з параметром `environment_id`. OpenAPI (`info.description`, `PortalJwt`): «`environment_id` не передається в запитах; середовище визначається лише обліковими даними». Для користувача з членством у кількох середовищах джерело `environment_id` (claim JWT, сесія BFF, заголовок) не визначено.
- **Виправлення.** Описати джерело середовища для `PortalJwt` в OpenAPI (наприклад, claim `env` у токені BFF) і в 2.4.6.

### N-07 · Н · Матриця 2.4.6 неповна

- **Доказ.** Для `app_system` написано «лише перелічені таблиці», але жодного переліку немає. А2 виконується роллю `app_tenant`, але `RecordAttempt` змінює `environments.routing_config_version`. Таблиця `environments` не має колонки `environment_id`, тож політику RLS і права для неї не задано. Перевірку FUN-06.3, яка охоплює всі середовища, і `DrainDisabled` з неї не віднесено до жодної ролі.
- **Виправлення.** Додати матрицю «роль → таблиці → права». Для `environments` — політику `id = current_setting(…)` і право `UPDATE (routing_config_version)` для `app_tenant`. Перевірку FUN-06.3 віднести до `app_system`.

### N-08 · Н · MySQL `DATETIME(6)` суперечить новій конвенції `timestamptz(3)`

- **Доказ.** Конвенції 2.4 задають `timestamptz(3)` (мс), а 2.4.5 — `DATETIME(6)` UTC. Проблема курсорів AD-07 відтворюється на MySQL.
- **Виправлення.** `DATETIME(3)` (так само за замовчуванням робить Prisma для MySQL).

### N-09 · Н · Ідентифікатори в 2.6

- **Доказ.** В А2 `p` використано в `RecordAttempt` (`WHERE id = p`), `MoveToDlq` і `ReleaseNextOrdered(p)`, але не визначено (у А3 це `Task.endpoint_id`). А3 крок 17 має `Park(Task, Decision.reason)`, а вузол C19 — `Park(Task, Reason)`. А3 передає `Task` в `DeliverTask`, вхід якого — `Msg`, і тотожність не задано.
- **Виправлення.** В А2 додати «p := Msg.endpoint_id»; у C19 написати `Decision.reason`; у вході А3 записати «елемент `Queue[e]` — повідомлення `Msg` (2.6.2)».

### N-10 · Н · `ReleaseNextOrdered` переводить завдання в `scheduled` без запису в `ScheduleIndex`

- **Доказ.** На відміну від кроку 25 А2, `next_attempt_at := now` не супроводжується `ScheduleIndex.Add`. Наступне впорядковане завдання чекає звірки P6, і FUN-02.5 отримує затримку, що дорівнює періоду звірки.
- **Виправлення.** Після фіксації виконувати `ScheduleIndex.Add(task_id ‖ ':' ‖ attempt, now)`, як на кроці 25.

### N-11 · Н · UNIQUE підписок

- **Доказ.** Обмеження записано в рядку `enabled` у 2.4.2, але його немає ні в 2.4.3, ні у відображенні 2.4.5: MySQL частинних UNIQUE не має, потрібна згенерована колонка. OpenAPI формулює умову як «активна підписка … уже існує», а БД — як `deleted_at IS NULL`, тобто разом з `enabled = false`.
- **Виправлення.** Додати рядок у 2.4.3 і 2.4.5; в OpenAPI написати «невилучена підписка (зокрема вимкнена)».

**Поза предметом перевірки:** у `2_design_25.md`, 2.5.5, лишилося «`event_id` у записі спроби береться з `delivery_tasks`», що суперечить AD-15. У таблиці 409 розділу 2.5.4 та в загальному описі відповіді `Conflict` в OpenAPI («дублікат назви, завдання не в DLQ») не відображено нових умов 409 (підписки, версії схем, ротація, replay).

## 3. Перевірено й узгоджено після виправлень

- ENUM-домени `attempt_outcome`, `error_class`, `dlq_reason`, `park_reason`, `environment_status`, `endpoint_status`, `disable_reason`, `api_key_scope` (2 значення) і `task_state` однакові в 2.4, OpenAPI і 2.6.
- Нові поля ERD (`locked_until`, `reenabled_at`, `delivery_tasks.park_reason`, `delivery_tasks.traceparent`, `delivery_attempts.event_id`) присутні в Mermaid, у таблицях 2.4.2 і в `erd_v2.mmd` (файли ідентичні).
- Посилання на номери кроків А1 (4→25, 6→21, 9→22, 16→22, 18→22/23, 20→4) і А2 (4→30, 5→7, 6→8, 7→30/28, 9→29/7, 11→30, 12→28, 24→30, 30→29) відповідають тексту і ребрам Mermaid A*/B*. А3 (10→9/23, 21→8) відповідає ребрам `C12b→C10` і `C24→C9`. Вбудовані схеми ідентичні `algo/mmd/a1–a3.mmd`.

## 4. Вердикт

**ГОТОВО З УМОВАМИ.** Блокер X-01 і всі сім В-зауважень першого аудиту усунуто. Нова В-розбіжність N-01 — текстова: потрібно доповнити SET-списки чотирьох підалгоритмів.

Умови:

1. **До початку реалізації модуля доставки (А2, А3)** закрити N-01, N-02 і N-04.
2. **До реалізації модуля прийому** закрити N-03, а для автентифікації порталу — N-06.
3. **До кінця першої ітерації розділу 3** закрити N-05, N-07, а також часткові AD-13, LG-08 і LG-09 (запис `circuit_open`/`resume_at` у `endpoint_state` і single-active-consumer для RabbitMQ).
4. **У беклог (Н)** внести AD-06 і AD-07 (відображення на MySQL, точність `Timestamp`), AD-16, X-04 (`last_used_at`), X-06, N-08…N-11 і застереження X-05 («seed/IdP, поза MVP») у 2.4.
