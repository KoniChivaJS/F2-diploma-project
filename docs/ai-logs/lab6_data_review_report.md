# Data Review: логіко-фізична схема БД платформи гарантованої доставки вебхуків (ERD v1)

| Атрибут | Значення |
| --- | --- |
| Об'єкт аудиту | `lab6/data/erd_v1.mmd` — 13 сутностей, 13 зв'язків (Mermaid `erDiagram`) |
| Базис перевірки | SRS v1.0 (`lab5/srs.md`); ADR-001 (`lab5/adr/0001-choice-of-technology.md`), протокол P1–P7; C4 L3 Delivery Worker (`lab5/c4/l3_v2.mmd`), порти `TaskRepository`, `SubscriptionReader`, `AttemptLog`, `EndpointState` |
| Цільова СУБД | PostgreSQL 18 (базова конфігурація експерименту) |
| Відображення | MySQL 8.4 (Prisma ORM), MongoDB 8.0 replica set (нативний драйвер за L3) |
| Профіль навантаження | ПН-1: 500 подій/с, payload 1 КБ, 10 середовищ клієнтів, 1 підписка на подію; строк зберігання payload ≤ 30 діб (SRS-NFR-SEC-08) |
| Дата | 2026-12-02 |

## 0. Методика і умовні позначення

**Шкала критичності.**

| Позначка | Критерій |
| --- | --- |
| **К** — критична | Вимога рівня Must або обмеження SRS-DC-* нереалізовні на схемі; порушення ізоляції середовищ клієнтів (SRS-NFR-SEC-11); протокол ADR-001 не має носія даних |
| **В** — висока | Порушення вимоги Should або NFR; аномалія даних, що виявляється в експерименті; ризик продуктивності на обсягах ПН-1 |
| **С** — середня | Якість моделі, супроводжуваність, захисні обмеження (defense in depth) |
| **Н** — низька | Рекомендація без впливу на вимоги |

**Верифікація виправлень.**

- Цільовий DDL (розділ 7.2) виконано без помилок на PostgreSQL 16.15 у локальному кластері перевірки. PostgreSQL 18 у середовищі перевірки недоступний, тому `uuidv7()` замінено функцією-шимом (`gen_random_uuid()`); засоби, специфічні для версії 18, не виконувались.
- Поведінкові тести на тому самому кластері: відхилення міжсередовищних посилань складеними FK (T1, T4), ідемпотентність маршрутизації (T3), захоплення P4 з відсіканням партицій (T5), обмеження станів завдання (T6), RLS для ролі застосунку (T8), заборона UPDATE/DELETE журналу аудиту (T9), порядок вилучення партицій (T10), частка HOT-оновлень (T11), розмір рядків та індексів (T12), розмір індексу UUIDv4/UUIDv7 (T13), upsert ключа ідемпотентності та вибірка outbox зі `SKIP LOCKED` (T14), політики RLS ретранслятора outbox і автентифікації API-ключа (T15).
- Синтаксис Mermaid ERD v1 і ERD v2 перевірено парсером `mermaid` 11 (`mermaid.parse`, тип `er`).
- Факти про можливості версій СУБД і Prisma ORM підтверджено офіційною документацією (перелік джерел — розділ 8, посилання [S1]–[S28]). Позначка **[НП]** — твердження, не підтверджене джерелом під час аудиту.

**Результат перевірки на цикли.** Циклічних залежностей FK у ERD v1 немає. Граф містить ромб `ENVIRONMENTS → EVENTS → DELIVERY_TASKS ← ENDPOINTS ← ENVIRONMENTS`: два шляхи до середовища клієнта без обмеження їх збігу (E2-02).

---

## 1. Нормалізація та консистентність (E1)

### 1.1. Перевірка нормальних форм ERD v1

| Сутність | 1NF | 2NF | 3NF | Примітка |
| --- | --- | --- | --- | --- |
| ENVIRONMENTS | так | так | так | — |
| MEMBERSHIPS | так | так | так формально | змінюваний атрибут `user_email` як ідентифікатор користувача (E1-01) |
| API_KEYS | **ні** | так | так | `scopes varchar` — список значень (E1-02) |
| EVENT_TYPES | так | **ризик** | так | атрибути рівня типу (архівування за SRS-FUN-11) частково залежать від ключа `(environment_id, name, version)` (E1-03) |
| EVENTS | так | так | так | `event_type` — дубль назви без FK (E1-03, E2-04) |
| OUTBOX | так | так | так | похідний стан `published` (E1-05) |
| ENDPOINTS | так | так | так | — |
| SUBSCRIPTIONS | так | так | так | — |
| SIGNING_SECRETS | так | так | так | — |
| DELIVERY_TASKS | так | так | **ні** | `environment_id` транзитивно залежить від `event_id` і від `endpoint_id` (E1-04, E2-02) |
| DELIVERY_ATTEMPTS | так | так | так | — |
| AUDIT_LOG | так | так | так | `details text` — неструктурований (E4-09) |

### E1-01 · В · Відсутня сутність користувача; `user_email` як ідентифікатор

**Фрагмент.**

```text
MEMBERSHIPS { uuid id PK; uuid environment_id FK; varchar user_email; varchar role }
```

**Проблема.**

1. Зв'язок M:N «середовище клієнта — користувач» розв'язано асоціативною сутністю без другої сторони: сутності користувача немає.
2. Адреса e-mail повторюється в кожному членстві. Зміна адреси вимагає оновлення N рядків (аномалія оновлення). Вилучення останнього членства знищує відомості про користувача (аномалія вилучення).
3. Портал автентифікує користувачів через OIDC (SRS-NFR-SEC-12, Keycloak). Стабільний ідентифікатор суб'єкта — пара `(iss, sub)`, а не e-mail. Повторне призначення адреси в провайдері ідентичності надає новому власнику адреси права попереднього.
4. Сурогатний `id` без унікальності `(environment_id, user_email)` допускає дублікати членства з різними ролями.
5. SRS-FUN-06.4 вимагає адрес усіх адміністраторів середовища клієнта: адреса має належати користувачу, роль — членству.

**Виправлення.**

```sql
CREATE TABLE users (
  id uuid PRIMARY KEY DEFAULT uuidv7(),
  oidc_issuer text NOT NULL, oidc_subject text NOT NULL,
  email text NOT NULL CHECK (email = lower(email) AND char_length(email) <= 320),
  created_at timestamptz NOT NULL DEFAULT now(), updated_at timestamptz NOT NULL DEFAULT now(),
  deactivated_at timestamptz,
  UNIQUE (oidc_issuer, oidc_subject));
CREATE TABLE memberships (
  environment_id uuid NOT NULL REFERENCES environments(id) ON DELETE CASCADE,
  user_id uuid NOT NULL REFERENCES users(id) ON DELETE CASCADE,
  role membership_role NOT NULL,             -- 'env_admin' | 'env_viewer'
  version integer NOT NULL DEFAULT 1,
  created_at timestamptz NOT NULL DEFAULT now(), updated_at timestamptz NOT NULL DEFAULT now(),
  PRIMARY KEY (environment_id, user_id));
```

Роль `platform_operator` (SRS, розділ 2.3) членством не моделюється: вона належить API-ключу оператора (E2-06).

**Вимоги:** SRS-FUN-06.4, SRS-NFR-SEC-12, розділ 2.3.

### E1-02 · С · Неатомарне поле `API_KEYS.scopes`

**Фрагмент.** `API_KEYS { ... varchar scopes ... }`

**Проблема.** Список областей дії в одному рядковому полі порушує 1NF. Перевірка 403 за SRS-NFR-SEC-01 залежить від розбору рядка; СУБД не контролює допустимі значення.

**Виправлення.** PostgreSQL — масив перелічуваного типу з перевіркою:

```sql
CREATE TYPE api_key_scope AS ENUM ('events:write','mgmt:read','mgmt:write','platform:admin');
ALTER TABLE api_keys ADD COLUMN scopes api_key_scope[] NOT NULL CHECK (cardinality(scopes) >= 1);
```

MySQL 8.4 — колонка `JSON` або таблиця зв'язку `api_key_scopes(api_key_id, scope)`; MongoDB — масив рядків із перевіркою `$jsonSchema.enum`. Скалярні списки Prisma для MySQL недоступні [НП], тому для адаптера MySQL — таблиця зв'язку.

**Вимоги:** SRS-NFR-SEC-01.

### E1-03 · В · `EVENT_TYPES` поєднує тип і версію схеми; `EVENTS.event_type` дублює назву

**Фрагмент.**

```text
EVENT_TYPES { uuid id PK; uuid environment_id FK; varchar name; int version; text json_schema }
EVENTS      { ...; varchar event_type; ... }
EVENT_TYPES ||--o{ SUBSCRIPTIONS : "used by"
```

**Проблема.**

1. Один рядок `EVENT_TYPES` відповідає одній версії схеми. Підписка посилається на рядок конкретної версії. Реєстрація несумісної версії (SRS-FUN-11) створює новий рядок, а наявні підписки до нього не прив'язані: події нової версії не маршрутизуються без помилки. Наслідок — порушення інваріанта 8.2 без сигналу.
2. Атрибути рівня типу (стан архівування, опис) за ключа `(environment_id, name, version)` залежать лише від `(environment_id, name)` — часткова залежність (2NF).
3. `EVENTS.event_type` зберігає назву без FK і без версії. Неможливо встановити, за якою версією JSON Schema валідовано подію (SRS-FUN-01.2), і перевірити відповідність назви зареєстрованому типу (SRS-FUN-01.3).

**Виправлення.** Розділення на тип і версію; подія посилається на версію, підписка — на тип.

```sql
CREATE TABLE event_types (
  id uuid PRIMARY KEY DEFAULT uuidv7(),
  environment_id uuid NOT NULL REFERENCES environments(id) ON DELETE CASCADE,
  name text NOT NULL CHECK (name ~ '^[a-z0-9][a-z0-9_.-]{0,99}$'),
  archived_at timestamptz, version integer NOT NULL DEFAULT 1,
  created_at timestamptz NOT NULL DEFAULT now(), updated_at timestamptz NOT NULL DEFAULT now(),
  UNIQUE (environment_id, name), UNIQUE (id, environment_id));
CREATE TABLE event_type_versions (
  environment_id uuid NOT NULL, event_type_id uuid NOT NULL,
  schema_version integer NOT NULL CHECK (schema_version >= 1),
  json_schema jsonb NOT NULL CHECK (jsonb_typeof(json_schema) = 'object'),
  created_at timestamptz NOT NULL DEFAULT now(), deprecated_at timestamptz,
  PRIMARY KEY (event_type_id, schema_version),
  UNIQUE (environment_id, event_type_id, schema_version),
  FOREIGN KEY (event_type_id, environment_id) REFERENCES event_types (id, environment_id) ON DELETE CASCADE);
-- events: event_type_id + schema_version, FK (environment_id, event_type_id, schema_version) — E2-04
```

**Вимоги:** SRS-FUN-01.2, SRS-FUN-01.3, SRS-FUN-02.3, SRS-FUN-11, інваріант 8.2.

### E1-04 · С · Контрольована денормалізація не задекларована

**Фрагмент.** `DELIVERY_TASKS { ...; uuid environment_id; ... }` (без позначки FK).

**Проблема.** Атрибут `environment_id` у `DELIVERY_TASKS` визначається транзитивно (`id → event_id → environment_id`, `id → endpoint_id → environment_id`) — порушення 3NF. Денормалізація потрібна: предикат RLS без з'єднань (SRS-NFR-SEC-11), розподіл DRR (SRS-FUN-05.3), обхід за середовищами в P5/P6 (ADR-001). Без FK значення не узгоджене з джерелами (E2-02).

**Виправлення.** Реєстр допустимої денормалізації цільової схеми. Кожне скопійоване значення входить до складеного FK, тому розбіжність із джерелом неможлива.

| Атрибут-копія | Таблиці | Джерело | Призначення | Механізм узгодженості |
| --- | --- | --- | --- | --- |
| `environment_id` | subscriptions, signing_secrets, endpoint_state, event_type_versions, events, idempotency_keys, outbox, delivery_tasks, delivery_attempts | батьківська сутність | предикат RLS, DRR, обхід P5/P6 | складений FK `(…, environment_id)` |
| `event_created_at` | idempotency_keys, outbox, delivery_tasks, delivery_attempts | `events.created_at` | ключ партиції, відсікання партицій, вирівнювання строку зберігання | входить до FK на `events` / `delivery_tasks` |
| `endpoint_id`, `event_id` | delivery_attempts | `delivery_tasks` | індекс журналу спроб (SRS-FUN-07.2), поля запису за SRS-FUN-07.1 | FK за природним ключем завдання (E2-08) |

**Вимоги:** SRS-NFR-SEC-11, SRS-FUN-05.3, SRS-FUN-07.1–07.2, ADR-001 P5–P6.

### E1-05 · С · Похідний і дубльований стан у `DELIVERY_TASKS` та `OUTBOX`

**Фрагмент.**

```text
DELIVERY_TASKS { ...; int attempt; ...; text last_error }
OUTBOX         { uuid id PK; uuid event_id FK; boolean published; timestamp created_at }
```

**Проблема.**

1. `DELIVERY_TASKS.attempt` дорівнює максимальному номеру спроби в `DELIVERY_ATTEMPTS` (похідний атрибут). Атрибут потрібен як fencing-токен протоколу P1/P4, тому вилученню не підлягає. Інваріант не задекларовано.
2. `last_error text` дублює дані останньої спроби в неструктурованому вигляді й може містити персональні дані з тіла відповіді отримувача.
3. `OUTBOX.published` — прапорець, що змінюється одним UPDATE на кожну подію, після чого рядок вилучається (SRS-NFR-REL-12). Кожна подія створює дві зайві версії рядка (UPDATE і DELETE).

**Виправлення.**

1. Задекларувати інваріант: `delivery_tasks.attempt = max(delivery_attempts.attempt)` для завдання; запис спроби і зміна `attempt` — в одній транзакції (ADR-001 P1).
2. Замінити `last_error` на `last_status_code smallint` і `last_error_class error_class` (E3-03).
3. Вилучати запис outbox після підтвердження брокера без проміжного UPDATE (E3-13). Поле `published` вилучити. SRS-NFR-REL-12 («видаляються через ≤ 24 год») цим виконується.

**Вимоги:** ADR-001 P1, P4; SRS-FUN-02.2; SRS-NFR-REL-12; SRS-NFR-SEC-13.

### E1-06 · С · Стратегія вкладення/посилань для MongoDB 8.0 не визначена

**Фрагмент.** ERD v1 описує лише реляційну модель; SRS-DC-04 і SRS-EXP-01 включають MongoDB у домен експерименту.

**Проблема.** Для MongoDB вибір між вкладенням і посиланням визначає атомарність, розмір документа і кількість індексів. Ліміт документа — 16 MiB, глибина вкладеності — 100 рівнів [S18].

**Виправлення.** Рішення за агрегатами:

| Агрегат / зв'язок | Рішення | Обґрунтування |
| --- | --- | --- |
| `endpoints` ← `signing_secrets` | **вкладення** (масив ≤ 3 елементів) | обмежена кардинальність (активний + попередній у перехідний період SRS-FUN-06.2); читаються разом під час підпису |
| `endpoints` ← `endpoint_state` | **окрема колекція** (1:1) | частий запис стану паркування; запис конфігурації не повинен конкурувати з ним |
| `endpoints` ← `subscriptions` | **посилання** | ≤ 1 000 на середовище клієнта (SRS-NFR-SEC-18); маршрутизація вибирає за `(environment_id, event_type_id)` |
| `event_types` ← `event_type_versions` | **посилання** | кількість версій не обмежена; JSON Schema — до десятків КБ |
| `events` ← `outbox` | **вкладення** (поле `outbox: {pending, created_at, traceparent}`) | атомарність запису події й outbox однією операцією над одним документом без багатодокументної транзакції (E1-07) |
| `events` ← `delivery_tasks` | **посилання** | до 1 000 завдань на подію; завдання різних endpoint-ів оновлюють різні репліки воркера, тож вкладення створює конкуренцію за один документ |
| `delivery_tasks` ← `delivery_attempts` | **посилання** + вкладений підсумок останньої спроби в завданні (subset pattern) | після replay кількість спроб не обмежена; SRS-FUN-07.2 вибирає спроби за endpoint-ом і часом поза межами завдання |
| `events.payload` | **рядок**, не вкладений документ | ідентичність байтів тіла (E3-08); ліміт 100 рівнів вкладеності BSON [S18] інакше відхиляє допустимий за SRS-FUN-01.1 JSON |

**Вимоги:** SRS-DC-04, SRS-FUN-01.1, SRS-FUN-06.2, SRS-NFR-MNT-01.

### E1-07 · С · Атомарність «подія + outbox» у MongoDB

**Фрагмент.** `EVENTS ||--|| OUTBOX : "published via"`

**Проблема.** SRS-FUN-01.6 вимагає атомарного запису події та outbox. У MongoDB дві колекції потребують багатодокументної транзакції. Час життя транзакції за замовчуванням — 60 с [S18]. На шляху прийому (p95 ≤ 100 мс) транзакція додає накладні витрати, які потрапляють у порівняння СУБД (SRS-RQ-02).

**Виправлення.** У адаптері MongoDB стан outbox зберігається у вкладеному полі документа події. Запис одного документа атомарний без транзакції. Ретранслятор вибирає документи за частковим індексом:

```js
db.events.createIndex({ "outbox.created_at": 1 },
  { partialFilterExpression: { "outbox.pending": true } });
// після підтвердження брокера:
db.events.updateOne({ _id, "outbox.pending": true }, { $unset: { outbox: "" } });
```

Відмінність адаптера документується за SRS-NFR-MNT-01.

**Вимоги:** SRS-FUN-01.6, SRS-DC-03, SRS-NFR-PERF-01, SRS-NFR-MNT-01.

---

## 2. Цілісність і зв'язки (E2)

### E2-01 · К · Міжсередовищні посилання в `SUBSCRIPTIONS`

**Фрагмент.**

```text
ENDPOINTS ||--o{ SUBSCRIPTIONS : has
EVENT_TYPES ||--o{ SUBSCRIPTIONS : "used by"
SUBSCRIPTIONS { uuid id PK; uuid endpoint_id FK; uuid event_type_id FK; text filter }
```

**Проблема.** Простий FK не перевіряє, що endpoint і тип події належать одному середовищу клієнта. Підписка з endpoint-ом середовища B і типом середовища A допустима. RLS цього не виявляє: перевірки посилальної цілісності виконуються в обхід row security [S3]. Наслідок — доставка подій середовища A на endpoint середовища B (OWASP API1:2023), порушення SRS-NFR-SEC-11.

**Виправлення.** Атрибут `environment_id` у дочірній таблиці і складені FK на унікальні пари `(id, environment_id)` батьківських таблиць:

```sql
ALTER TABLE endpoints   ADD CONSTRAINT uq_endpoints_id_env   UNIQUE (id, environment_id);
ALTER TABLE event_types ADD CONSTRAINT uq_event_types_id_env UNIQUE (id, environment_id);
CREATE TABLE subscriptions (
  id uuid PRIMARY KEY DEFAULT uuidv7(),
  environment_id uuid NOT NULL,
  endpoint_id uuid NOT NULL,
  event_type_id uuid NOT NULL,
  filter jsonb CHECK (filter IS NULL OR jsonb_typeof(filter) = 'object'),
  enabled boolean NOT NULL DEFAULT true,
  version integer NOT NULL DEFAULT 1,
  created_at timestamptz NOT NULL DEFAULT now(), updated_at timestamptz NOT NULL DEFAULT now(),
  deleted_at timestamptz,
  FOREIGN KEY (endpoint_id, environment_id)   REFERENCES endpoints   (id, environment_id) ON DELETE CASCADE,
  FOREIGN KEY (event_type_id, environment_id) REFERENCES event_types (id, environment_id) ON DELETE RESTRICT);
```

Тест T1: вставка підписки з endpoint-ом середовища B і типом середовища A відхиляється (`violates foreign key constraint subscriptions_event_type_id_environment_id_fkey`). Той самий шаблон застосовано до `signing_secrets`, `endpoint_state`, `event_type_versions`.

**Вимоги:** SRS-NFR-SEC-11, SRS-FUN-02.3, SRS-FUN-06.1.

### E2-02 · К · `DELIVERY_TASKS.environment_id` без FK; ромб залежностей

**Фрагмент.**

```text
EVENTS ||--o{ DELIVERY_TASKS : "fans out to"
ENDPOINTS ||--o{ DELIVERY_TASKS : receives
DELIVERY_TASKS { uuid id PK; uuid event_id FK; uuid endpoint_id FK; uuid environment_id; ... }
```

**Проблема.** Три незалежні значення середовища (завдання, подія, endpoint) не узгоджені обмеженням. Можливі стани: завдання середовища A для події середовища B; ваги DRR застосовуються до чужого середовища (SRS-FUN-05.3); предикат RLS за `environment_id` завдання відкриває завдання іншому середовищу; ADR-001 P5 обходить завдання «за середовищами клієнтів» за неперевіреним атрибутом.

**Виправлення.** Два складені FK замикають ромб:

```sql
-- delivery_tasks (фрагмент, повний DDL — розділ 7.2)
  FOREIGN KEY (event_id, environment_id, event_created_at)
    REFERENCES events (id, environment_id, created_at),
  FOREIGN KEY (endpoint_id, environment_id)
    REFERENCES endpoints (id, environment_id)
```

Тест T4: завдання середовища B для події середовища A відхиляється (`delivery_tasks_event_id_environment_id_event_created_at_fkey`).

**Вимоги:** SRS-NFR-SEC-11, SRS-FUN-05.3, ADR-001 P5–P6, інваріант 8.2.

### E2-03 · К · Відсутні обмеження унікальності, на яких тримаються інваріанти Must

**Фрагмент.** У ERD v1 визначено лише сурогатні PK.

**Проблема.**

| Інваріант | Вимога | Наслідок відсутності |
| --- | --- | --- |
| одне завдання на пару (подія, endpoint) | SRS-FUN-02.4; `RouteEventUseCase` — «ідемпотентне створення за унікальним ключем `(event_id, endpoint_id)`» (L3) | повторна доставка повідомлення `events` брокером (at-least-once) створює дубль завдання з іншим `webhook-id`; отримувач не дедуплікує |
| один ключ ідемпотентності в середовищі клієнта за 24 год | SRS-FUN-01.4–01.5 | 50 паралельних запитів (RTM) створюють > 1 подію |
| унікальність типу події в середовищі клієнта | SRS-FUN-01.3, SRS-FUN-11 | неоднозначний вибір JSON Schema |
| унікальність хешу API-ключа | SRS-NFR-SEC-01 | неоднозначна автентифікація |
| одна підписка на пару (endpoint, тип) | SRS-FUN-02.4 | дубль підписки не дає дубля завдання, але подвоює обчислення фільтра; ліміт SRS-NFR-SEC-18 рахується некоректно |
| один запис спроби на номер спроби | SRS-FUN-07.1 | повторний запис спроби після рестарту воркера |

**Виправлення.**

```sql
ALTER TABLE delivery_tasks ADD CONSTRAINT uq_delivery_tasks_route
  UNIQUE (event_id, endpoint_id, environment_id, event_created_at);
-- idempotency_keys: PRIMARY KEY (environment_id, idempotency_key)          (E4-03)
-- event_types:      UNIQUE (environment_id, name)                          (E1-03)
-- event_type_versions: PRIMARY KEY (event_type_id, schema_version)
-- api_keys:         key_hash bytea NOT NULL UNIQUE                         (E3-05)
CREATE UNIQUE INDEX uq_subscriptions_pair ON subscriptions (endpoint_id, event_type_id)
  WHERE deleted_at IS NULL;
-- delivery_attempts: PRIMARY KEY (event_id, endpoint_id, event_created_at, attempt)
```

Маршрутизація: `INSERT … ON CONFLICT ON CONSTRAINT uq_delivery_tasks_route DO NOTHING`. Тест T3: повторна вставка повертає `INSERT 0 0`.

Обмеження: у партиціонованій таблиці унікальність можлива лише з ключем партиції [S2]. Глобальна унікальність `id` у партиціонованих таблицях (`events`, `delivery_tasks`, `audit_log`) забезпечується генерацією UUIDv7 (E3-01), а не обмеженням. Ключ `uq_delivery_tasks_route` залишається унікальним за парою (подія, endpoint), оскільки `event_created_at` і `environment_id` функціонально залежать від `event_id`.

**Вимоги:** SRS-FUN-01.4–01.5, SRS-FUN-02.4, SRS-FUN-10, SRS-NFR-SEC-01.

### E2-04 · В · Розірваний зв'язок `EVENTS` — `EVENT_TYPES`

**Фрагмент.** `EVENTS { ...; varchar event_type; ... }`. Зв'язку `EVENT_TYPES — EVENTS` у діаграмі немає.

**Проблема.** Подія не посилається на зареєстрований тип: SRS-FUN-01.3 («незареєстрований `type` → 422») не підкріплено цілісністю; архівування типу (SRS-FUN-11) не має зворотного зв'язку з подіями; маршрутизація порівнює рядки, тоді як підписка посилається на ідентифікатор.

**Виправлення.**

```sql
-- events (фрагмент)
  event_type_id  uuid    NOT NULL,
  schema_version integer NOT NULL,
  FOREIGN KEY (environment_id, event_type_id, schema_version)
    REFERENCES event_type_versions (environment_id, event_type_id, schema_version)
```

Один складений FK одночасно перевіряє реєстрацію типу, версію схеми і належність середовищу клієнта. Перевірка — одна індексна вибірка з таблиці розміром у кілька КБ, яка розміщується в `shared_buffers`.

Mermaid:

```text
EVENT_TYPES ||--|{ EVENT_TYPE_VERSIONS : "versioned by"
EVENT_TYPE_VERSIONS ||--o{ EVENTS : "validates"
```

**Вимоги:** SRS-FUN-01.2–01.3, SRS-FUN-02.3, SRS-FUN-11.

### E2-05 · С · Кардинальність `EVENTS ||--|| OUTBOX`

**Фрагмент.** `EVENTS ||--|| OUTBOX : "published via"`

**Проблема.** Нотація `||--||` означає «рівно один запис outbox на подію протягом усього життя». Записи outbox вилучаються ≤ 24 год після публікації (SRS-NFR-REL-12), а події зберігаються до 30 діб. Фізично 1:1 не гарантовано: без UNIQUE на `outbox.event_id` можливі два записи для однієї події.

**Виправлення.**

```text
EVENTS ||--o| OUTBOX : "pending publication"
```

```sql
ALTER TABLE outbox ADD CONSTRAINT uq_outbox_event UNIQUE (event_id, environment_id, event_created_at);
```

**Вимоги:** SRS-FUN-01.6, SRS-FUN-02.1–02.2, SRS-NFR-REL-12.

### E2-06 · В · `API_KEYS.environment_id` обов'язковий, а ключ оператора не належить середовищу

**Фрагмент.** `ENVIRONMENTS ||--o{ API_KEYS : has`; `API_KEYS { uuid environment_id FK; ... }`

**Проблема.**

1. Роль `platform_operator` автентифікується API-ключем (SRS, розділ 2.3) і керує всіма середовищами клієнтів. Обов'язковий FK не дає змоги зберегти такий ключ.
2. Пошук ключа за хешем виконується до того, як відоме середовище клієнта. Під RLS із предикатом за середовищем запит автентифікації не бачить жодного рядка (default deny).
3. Тип ключа (виробник / оператор) не зберігається; узгодженість ролі й областей дії не контролюється.

**Виправлення.**

```sql
CREATE TABLE api_keys (
  id uuid PRIMARY KEY DEFAULT uuidv7(),
  environment_id uuid REFERENCES environments(id) ON DELETE CASCADE,   -- NULL: ключ оператора
  kind api_key_kind NOT NULL,                                         -- 'producer' | 'platform_operator'
  name text NOT NULL, key_prefix text NOT NULL,
  key_hash bytea NOT NULL UNIQUE CHECK (octet_length(key_hash) = 32),
  scopes api_key_scope[] NOT NULL CHECK (cardinality(scopes) >= 1),
  expires_at timestamptz, revoked_at timestamptz,
  created_by uuid REFERENCES users(id) ON DELETE SET NULL,
  created_at timestamptz NOT NULL DEFAULT now(), last_used_at timestamptz,
  CHECK ((kind = 'platform_operator') = (environment_id IS NULL)),
  CHECK ((kind = 'platform_operator') = ('platform:admin' = ANY (scopes))));
-- автентифікація: функція SECURITY DEFINER, власник — роль-власник схеми; RLS на api_keys без FORCE
CREATE FUNCTION resolve_api_key(p_hash bytea)
RETURNS TABLE (key_id uuid, environment_id uuid, scopes api_key_scope[])
LANGUAGE sql STABLE SECURITY DEFINER SET search_path = public AS $$
  SELECT id, environment_id, scopes FROM api_keys
  WHERE key_hash = p_hash AND revoked_at IS NULL AND (expires_at IS NULL OR expires_at > now()) $$;
```

**Вимоги:** розділ 2.3, SRS-FUN-09, SRS-NFR-SEC-01, SRS-NFR-SEC-11.

### E2-07 · С · Політики вилучення (`ON DELETE`) не визначені

**Фрагмент.** Усі зв'язки ERD v1 — без політики вилучення; `ENVIRONMENTS ||--o{ AUDIT_LOG : records`.

**Проблема.**

1. SRS-FUN-12 передбачає вилучення середовища клієнта. Каскадне вилучення знищує журнал аудиту, строк зберігання якого ≥ 1 рік (SRS-NFR-SEC-10), і записи DLQ до закінчення 30 діб.
2. Фізичне вилучення endpoint-а за наявності завдань запускає перевірку FK у `delivery_tasks` (≈ 1,3·10⁹ рядків за 30 діб, E5). Повного індексу за `endpoint_id` у `delivery_tasks` немає (лише часткові, E3-09), тому перевірка — повне сканування партицій.

**Виправлення.**

| Зв'язок | Політика |
| --- | --- |
| environments → memberships, api_keys, event_types, endpoints | `ON DELETE CASCADE`; фізичне вилучення виконує фонове завдання після м'якого вилучення (`deleted_at`) і закінчення строку зберігання даних |
| endpoints → subscriptions, signing_secrets, endpoint_state | `ON DELETE CASCADE` |
| event_types → subscriptions | `ON DELETE RESTRICT` (архівування — `archived_at`) |
| events, endpoints → delivery_tasks; delivery_tasks → delivery_attempts | `NO ACTION`; вилучення — лише відокремленням партицій (E2-09) |
| environments → audit_log | **без FK**: логічне посилання, рядки журналу переживають середовище клієнта |

Фізичне вилучення endpoint-а дозволено лише після відокремлення всіх партицій, що містять його завдання (≥ 30 діб після `deleted_at`).

**Вимоги:** SRS-FUN-06.1, SRS-FUN-12, SRS-NFR-SEC-08, SRS-NFR-SEC-10.

### E2-08 · С · `DELIVERY_ATTEMPTS` не містить полів SRS-FUN-07.1 і посилається лише на `task_id`

**Фрагмент.** `DELIVERY_ATTEMPTS { uuid id PK; uuid task_id FK; int attempt; varchar status_code; int duration; text response_body; timestamp created_at }`

**Проблема.** SRS-FUN-07.1 вимагає полів `task_id`, `event_id`, `endpoint_id`, номер спроби, час початку, тривалість, HTTP-код або клас помилки, перші 1 КБ тіла. `GET /v1/endpoints/{id}/attempts` (SRS-FUN-07.2) фільтрує за endpoint-ом та інтервалом часу; без `endpoint_id` у таблиці спроб запит потребує з'єднання з `delivery_tasks` (1,3·10⁹ рядків). Копія `endpoint_id` без FK може розійтися з завданням.

**Виправлення.** FK за природним ключем завдання `(event_id, endpoint_id, environment_id, event_created_at)`, який збігається з `uq_delivery_tasks_route`. Поля `event_id` і `endpoint_id` входять до ключа і тому не створюють транзитивної залежності; `task_id` надається поданням.

```sql
CREATE TABLE delivery_attempts (
  event_id uuid NOT NULL, endpoint_id uuid NOT NULL, environment_id uuid NOT NULL,
  event_created_at timestamptz NOT NULL,
  attempt smallint NOT NULL CHECK (attempt >= 1), run smallint NOT NULL CHECK (run >= 0),
  started_at timestamptz NOT NULL,
  duration_ms integer NOT NULL CHECK (duration_ms BETWEEN 0 AND 60000),
  outcome attempt_outcome NOT NULL,                 -- 'success' | 'transient' | 'permanent'
  status_code smallint CHECK (status_code BETWEEN 100 AND 599),
  error_class error_class,
  response_excerpt bytea CHECK (octet_length(response_excerpt) <= 1024),
  PRIMARY KEY (event_id, endpoint_id, event_created_at, attempt),
  FOREIGN KEY (event_id, endpoint_id, environment_id, event_created_at)
    REFERENCES delivery_tasks (event_id, endpoint_id, environment_id, event_created_at),
  CHECK (status_code IS NOT NULL OR error_class IS NOT NULL),
  CHECK (started_at >= event_created_at)
) PARTITION BY RANGE (event_created_at);
CREATE VIEW v_delivery_attempts AS
SELECT t.id AS task_id, a.event_id, a.endpoint_id, a.environment_id, a.attempt, a.run,
       a.started_at, a.duration_ms, a.outcome, a.status_code, a.error_class, a.response_excerpt
FROM delivery_attempts a
JOIN delivery_tasks t ON t.event_id = a.event_id AND t.endpoint_id = a.endpoint_id
                     AND t.event_created_at = a.event_created_at;
```

Альтернатива з меншим індексом: PK `(task_id, event_created_at, attempt)` і копія `endpoint_id` без FK. Вимірювання (T12): PK із чотирьох атрибутів — 97 Б/рядок (UUIDv4), що на ≈ 2,2 ГБ/добу більше за PK із трьох атрибутів за ПН-1. Вибір — цілісність ціною обсягу індексу; рішення фіксується в описі схеми.

**Вимоги:** SRS-FUN-07.1–07.2.

### E2-09 · С · Партиціоновані таблиці з FK: порядок вилучення партицій

**Фрагмент.** У ERD v1 партиціонування не передбачено; цільова схема партиціонує `events`, `delivery_tasks`, `delivery_attempts` (E3-10).

**Проблема.** PostgreSQL допускає FK, що посилається на партиціоновану таблицю [S8]. Пряме `DROP TABLE` партиції, на яку посилаються FK, відхиляється навіть за відсутності рядків (тест T10: `cannot drop table events_p20261202 because other objects depend on it`).

**Виправлення.** Строк зберігання реалізується відокремленням партицій (`DETACH PARTITION`) у порядку «від дочірніх до батьківських», далі — `DROP`:

```sql
ALTER TABLE delivery_attempts DETACH PARTITION delivery_attempts_p20261102;  DROP TABLE delivery_attempts_p20261102;
ALTER TABLE delivery_tasks    DETACH PARTITION delivery_tasks_p20261102;     DROP TABLE delivery_tasks_p20261102;
ALTER TABLE events            DETACH PARTITION events_p20261102;             DROP TABLE events_p20261102;
```

`DETACH` партиції `events` перевіряє відсутність посилань у `outbox` та `idempotency_keys` і відхиляється за їх наявності (тест T10: `removing partition "events_p20261203" violates foreign key constraint`). Виконавець — наявний Kubernetes CronJob (SRS, розділ 2.1); він також створює партиції на 7 діб наперед.

**Вимоги:** SRS-NFR-SEC-08, SRS-NFR-SEC-09.

### E2-10 · С · `SIGNING_SECRETS`: кардинальність і єдиний основний секрет

**Фрагмент.** `ENDPOINTS ||--o{ SIGNING_SECRETS : has`; `SIGNING_SECRETS { uuid id PK; uuid endpoint_id FK; text secret; timestamp created_at }`

**Проблема.** Endpoint без секрету не може бути підписаний (SRS-FUN-03.2), тому мінімальна кардинальність — 1. Обмеження «не більше одного основного активного секрету» відсутнє; перехідний період ротації (SRS-FUN-06.2, 1–168 год) не має атрибутів.

**Виправлення.**

```text
ENDPOINTS ||--|{ SIGNING_SECRETS : "signs with"
```

```sql
CREATE UNIQUE INDEX uq_signing_secrets_primary ON signing_secrets (endpoint_id)
  WHERE valid_until IS NULL AND revoked_at IS NULL;
CREATE INDEX ix_signing_secrets_active ON signing_secrets (endpoint_id, valid_from)
  WHERE revoked_at IS NULL;
```

Мінімальна кардинальність 1 забезпечується створенням endpoint-а і першого секрету в одній транзакції API керування; декларативно в PostgreSQL не виражається.

**Вимоги:** SRS-FUN-03.2, SRS-FUN-06.2, SRS-NFR-SEC-03.

---

## 3. Типи даних, продуктивність та індексування (E3)

### E3-01 · В · Тип і спосіб генерації первинних ключів

**Фрагмент.** `uuid id PK` у всіх сутностях; спосіб генерації не визначено.

**Проблема.**

1. UUIDv4 (`gen_random_uuid()`, `crypto.randomUUID()`) розподіляє вставки рівномірно по всьому B-tree. На 500 вставок/с у 3 таблиці з 2–3 UUID-індексами кожна сторінка індексу стає «гарячою»; після контрольної точки зростає кількість повних образів сторінок у WAL.
2. Вимірювання (T13, 500 000 вставок у порядку надходження, 500 рядків/с модельного часу): PK UUIDv4 — 39,4 Б/рядок, PK UUIDv7 — 31,6 Б/рядок (−20%); вставки UUIDv7 локалізовані в правій гілці індексу.
3. MySQL 8.4: функція `UUID()` генерує UUID версії 1, функції UUIDv7 немає [S17]. В InnoDB первинний ключ є кластерним індексом [НП], тому випадковий PK визначає фізичний порядок рядків таблиці.

**Виправлення.**

- Формат ідентифікаторів — UUIDv7 (RFC 9562). PostgreSQL 18 надає `uuidv7()` [S1]; Prisma ORM підтримує `@default(uuid(7))` з версії 5.18 [S25].
- Для паритету адаптерів (PostgreSQL, MySQL, MongoDB) ідентифікатор генерує застосунок через порт `IdGenerator` поряд із наявними портами `Clock · Random` (L3); `DEFAULT uuidv7()` у PostgreSQL — запасний варіант для вставок поза застосунком.
- Відображення: PostgreSQL `uuid` (`@db.Uuid`); MySQL `BINARY(16)` (`Bytes @db.Binary(16)`) або `CHAR(36)` (`@db.Char(36)`), не тип за замовчуванням `varchar(191)` [S24]; MongoDB — `BinData` підтипу 4.
- `outbox.id` — `bigint GENERATED ALWAYS AS IDENTITY`: порядок вибірки ретранслятором і ключ 8 Б замість 16 Б.

**Вимоги:** SRS-NFR-PERF-01, SRS-NFR-PERF-04, SRS-NFR-MNT-01.

### E3-02 · В · `timestamp` без часового поясу

**Фрагмент.** `timestamp created_at`, `timestamp next_attempt_at`, `timestamp expires_at` тощо.

**Проблема.**

1. `timestamp without time zone` не фіксує зсув; значення залежить від параметра `TimeZone` сесії, що записала рядок. Обчислення `webhook_e2e_delivery_seconds` (SRS-NFR-PERF-02), `outbox_relay_lag_seconds` (SRS-NFR-PERF-04), відхилення відмітки часу ±5 хв (SRS-NFR-SEC-04) і вікна 24 год (SRS-FUN-01.4) стають залежними від конфігурації клієнтів.
2. Prisma ORM за замовчуванням відображає `DateTime` у PostgreSQL на `timestamp(3)` [S22], у MySQL — на `DATETIME(3)` [S24].
3. MySQL `TIMESTAMP` має діапазон до 2038-01-19 03:14:07 UTC і перетворюється за часовим поясом сесії; `DATETIME` не перетворюється і має діапазон до 9999 р. [S14].

**Виправлення.** PostgreSQL — `timestamptz` (`@db.Timestamptz(6)`); MySQL — `DATETIME(6)` з інваріантом «лише UTC» (`time_zone = '+00:00'` у пулі з'єднань); MongoDB — BSON `Date` (мс, UTC). Точність 1 мс достатня для кошиків гістограм розділу 7.2 (мінімальна межа 50 мс).

**Вимоги:** SRS-NFR-PERF-02, SRS-NFR-PERF-04, SRS-NFR-SEC-04, SRS-FUN-01.4.

### E3-03 · В · Типи полів журналу спроб

**Фрагмент.** `DELIVERY_ATTEMPTS { varchar status_code; int duration; text response_body; ... }`; `DELIVERY_TASKS { text last_error }`

**Проблема.**

1. `status_code varchar` допускає довільні рядки; фільтр за результатом (SRS-FUN-07.2) і класифікація (SRS-FUN-03.3) потребують числового коду або класу помилки. Для тайм-ауту і помилки з'єднання HTTP-коду немає: поле має бути NULL, а клас помилки — окремим атрибутом.
2. `duration int` без одиниці виміру.
3. `response_body text` не обмежене. SRS-FUN-07.1 вимагає зберігати перші 1 КБ; SRS-NFR-SEC-05 обмежує тіло відповіді 64 КБ. Тіло відповіді отримувача може містити байти, що не є коректним UTF-8; вставка в `text` завершується помилкою кодування, і запис спроби втрачається.

**Виправлення.**

```sql
CREATE TYPE attempt_outcome AS ENUM ('success','transient','permanent');
CREATE TYPE error_class AS ENUM ('timeout','connect','tls','dns','ssrf_blocked','response_too_large','http_status');
-- delivery_attempts (фрагмент)
  outcome          attempt_outcome NOT NULL,
  status_code      smallint CHECK (status_code BETWEEN 100 AND 599),
  error_class      error_class,
  duration_ms      integer NOT NULL CHECK (duration_ms BETWEEN 0 AND 60000),
  response_excerpt bytea CHECK (octet_length(response_excerpt) <= 1024),
  CHECK (status_code IS NOT NULL OR error_class IS NOT NULL)
```

**Вимоги:** SRS-FUN-03.3, SRS-FUN-07.1–07.2, SRS-NFR-SEC-05.

### E3-04 · К · Секрет підпису у відкритому вигляді

**Фрагмент.** `SIGNING_SECRETS { ...; text secret; ... }`

**Проблема.** Обмеження проєктування SRS-DC-07 (envelope encryption) і вимога SRS-NFR-SEC-03 («у СУБД відсутні значення секретів у відкритому вигляді») не мають носія в схемі. Поле `secret text` не містить ні зашифрованого DEK, ні версії KEK, необхідної для ротації KEK кожні 90 діб без повторного шифрування даних. Перевірка RTM («0 збігів відкритого значення секрету під час сканування таблиць») для поточної схеми не проходить.

**Виправлення.**

```sql
CREATE TABLE signing_secrets (
  id uuid PRIMARY KEY DEFAULT uuidv7(),
  environment_id uuid NOT NULL, endpoint_id uuid NOT NULL,
  ciphertext   bytea NOT NULL CHECK (octet_length(ciphertext) BETWEEN 32 AND 256), -- AES-256-GCM, тег у кінці
  nonce        bytea NOT NULL CHECK (octet_length(nonce) = 12),
  wrapped_dek  bytea NOT NULL CHECK (octet_length(wrapped_dek) <= 1024),            -- DEK, зашифрований KEK провайдера ключів
  kek_key_name text  NOT NULL,
  kek_version  integer NOT NULL CHECK (kek_version >= 1),
  fingerprint  bytea NOT NULL CHECK (octet_length(fingerprint) = 8),                 -- ідентифікація секрету без розкриття
  valid_from   timestamptz NOT NULL DEFAULT now(),
  valid_until  timestamptz,                                                         -- кінець перехідного періоду ротації
  revoked_at   timestamptz,
  created_at   timestamptz NOT NULL DEFAULT now(),
  FOREIGN KEY (endpoint_id, environment_id) REFERENCES endpoints (id, environment_id) ON DELETE CASCADE,
  CHECK (valid_until IS NULL OR valid_until > valid_from));
```

Роль СУБД воркера має лише `SELECT` на `signing_secrets`; розшифрування DEK — у порту `SecretResolver` (L3).

**Вимоги:** SRS-DC-07, SRS-NFR-SEC-03, SRS-NFR-REL-14, SRS-FUN-06.2.

### E3-05 · С · `API_KEYS.key_hash varchar`

**Фрагмент.** `API_KEYS { varchar key_hash; ... }`

**Проблема.** SHA-256 має фіксовану довжину 32 Б. Шістнадцяткове подання в `varchar` займає 64 Б і допускає різний регістр одного значення; унікальність не задана. Hash-індекс тут не застосовний: унікальним може бути лише B-tree-індекс [S7].

**Виправлення.** `key_hash bytea NOT NULL UNIQUE CHECK (octet_length(key_hash) = 32)`; `key_prefix text` (перші 8–16 символів ключа) — для відображення в порталі. `last_used_at` оновлюється не частіше одного разу на хвилину на ключ, інакше кожен запит прийому (500/с) створює UPDATE.

**Вимоги:** SRS-NFR-SEC-01, SRS-FUN-09.

### E3-06 · С · Перелічувані атрибути як `varchar` без домену

**Фрагмент.** `ENVIRONMENTS.status`, `MEMBERSHIPS.role`, `ENDPOINTS.status`, `DELIVERY_TASKS.state`, `AUDIT_LOG.action` — `varchar`.

**Проблема.** Множина допустимих значень не контролюється; помилка в рядку стану (`'inflight'` замість `'in_flight'`) виводить завдання з-під звірки P5. У PostgreSQL `varchar` без довжини і `text` не відрізняються продуктивністю [S6]; проблема — у відсутності домену, а не в типі. Prisma `String` у MySQL за замовчуванням — `varchar(191)` [S24].

**Виправлення.** Перелічувані типи (Prisma `enum` → PostgreSQL `ENUM`, MySQL `ENUM`, MongoDB `$jsonSchema.enum`):

```sql
CREATE TYPE environment_status AS ENUM ('active','suspended','deleting');
CREATE TYPE membership_role    AS ENUM ('env_admin','env_viewer');
CREATE TYPE endpoint_status    AS ENUM ('active','disabled');
CREATE TYPE task_state         AS ENUM ('pending','scheduled','in_flight','parked','succeeded','dlq');
```

`ENUM` займає 4 Б у PostgreSQL; для `delivery_tasks` (1,3·10⁹ рядків за 30 діб) це менше за рядкове подання `'in_flight'`.

**Вимоги:** ADR-001 P1–P7, SRS-FUN-12.

### E3-07 · С · Числові параметри без діапазонів і одиниць

**Фрагмент.** `ENDPOINTS { int timeout; int max_concurrency; int rate_limit; ... }`, `ENVIRONMENTS { int ingest_rate; int ingest_burst; int drr_weight; ... }`

**Проблема.** Діапазони, задані SRS (тайм-аут 1–30 с — SRS-FUN-03.1; Bulkhead 1–100 — SRS-FUN-04.1; R > 0, B ≥ 1 — SRS-FUN-05.1; вага DRR > 0 — SRS-FUN-05.3), перевіряються лише валідацією API. Одиниці (`timeout` — с чи мс; `rate_limit` — за секунду чи хвилину) не визначені.

**Виправлення.**

```sql
  timeout_s        smallint NOT NULL DEFAULT 15 CHECK (timeout_s BETWEEN 1 AND 30),
  max_concurrency  smallint NOT NULL DEFAULT 10 CHECK (max_concurrency BETWEEN 1 AND 100),
  rate_limit_per_s integer CHECK (rate_limit_per_s IS NULL OR rate_limit_per_s > 0),  -- NULL: без обмеження
  ingest_rate_per_s integer  NOT NULL DEFAULT 100 CHECK (ingest_rate_per_s > 0),
  ingest_burst      integer  NOT NULL DEFAULT 200 CHECK (ingest_burst >= 1),
  drr_weight        smallint NOT NULL DEFAULT 1   CHECK (drr_weight BETWEEN 1 AND 1000)
```

Prisma Migrate не генерує `CHECK` [S27]; обмеження додаються в SQL міграції.

**Вимоги:** SRS-FUN-03.1, SRS-FUN-04.1, SRS-FUN-05.1–05.3, розділ 7.1.

### E3-08 · С · JSON-атрибути: `payload`, `json_schema`, `filter`, `details`

**Фрагмент.** `EVENTS.payload text`, `EVENT_TYPES.json_schema text`, `SUBSCRIPTIONS.filter text`, `AUDIT_LOG.details text`.

**Проблема і рішення за атрибутами.**

| Атрибут | Рішення | Обґрунтування |
| --- | --- | --- |
| `events.payload` | **`text`** + `CHECK (octet_length(payload) <= 262144)` | `jsonb` не зберігає пробілів, порядку ключів і дублікатів ключів [S5]; тіло, що надсилається отримувачу, відрізнялося б від прийнятого. Фільтр підписки обчислюється у воркері (`FilterEvaluator`, L3), запитів до вмісту payload у СУБД немає. Однакове непрозоре подання в трьох СУБД усуває вплив розбору JSON на порівняння СУБД (SRS-RQ-02). Синтаксис JSON перевіряє API (SRS-FUN-01.2) |
| `event_type_versions.json_schema` | `jsonb` + `CHECK (jsonb_typeof(json_schema) = 'object')` | структурована перевірка документа схеми; таблиця керування |
| `subscriptions.filter` | `jsonb` + `CHECK (jsonb_typeof(filter) = 'object')` | декларативний предикат (L3, «ліміт глибини»); читається кешем `SubscriptionCache` |
| `audit_log.diff` | `jsonb` | різниця змін за SRS-NFR-SEC-10 |

Payload 1 КБ (ПН-1) зберігається в рядку без TOAST: виміряний розмір рядка `events` — 1 171 Б (T12). MySQL `TEXT` обмежений 65 535 Б і не вміщує 256 КБ (SRS-FUN-01.1); потрібен `MEDIUMTEXT` [S16].

**Вимоги:** SRS-FUN-01.1–01.2, SRS-FUN-02.3, SRS-NFR-SEC-10, SRS-RQ-02.

### E3-09 · К · Набір індексів не визначено

**Фрагмент.** У ERD v1 визначено лише первинні ключі.

**Проблема.** Без часткових індексів звірка P5 і відновлення P6 (ADR-001) читають `delivery_tasks` повністю: ≈ 1,3·10⁹ рядків за 30 діб за ПН-1 (розділ 5). Вимога відновлення розкладу ≤ 60 с (SRS-NFR-REL-10) за таких умов не виконується. Вибірка ретранслятора кожні ≤ 100 мс (SRS-FUN-02.1) за `published = false` без індексу — повне сканування таблиці outbox.

**Виправлення.** Індекси за шляхами доступу:

| № | Шлях доступу | Вимога / компонент | Індекс | Тип |
| --- | --- | --- | --- | --- |
| 1 | Автентифікація за хешем API-ключа | SRS-NFR-SEC-01 | `api_keys UNIQUE (key_hash)` | B-tree, унікальний |
| 2 | Перевірка ключа ідемпотентності | SRS-FUN-01.4 | `idempotency_keys PK (environment_id, idempotency_key)` | B-tree |
| 3 | Очищення прострочених ключів | SRS-FUN-01.4 | `idempotency_keys (expires_at)` | B-tree |
| 4 | Вибір JSON Schema | SRS-FUN-01.2–01.3 | `event_types UNIQUE (environment_id, name)`; `event_type_versions PK` | B-tree |
| 5 | Вибірка ретранслятора | SRS-FUN-02.1 | `outbox PK (id)` — `ORDER BY id LIMIT N FOR UPDATE SKIP LOCKED` | B-tree |
| 6 | Підписки за типом (промах кешу) | SRS-FUN-02.3, SRS-NFR-PERF-07 | `subscriptions (environment_id, event_type_id) INCLUDE (endpoint_id) WHERE deleted_at IS NULL AND enabled` | B-tree, частковий, покривний |
| 7 | Ідемпотентне створення завдань; звірка інваріанта 8.2 | SRS-FUN-02.4 | `delivery_tasks uq_delivery_tasks_route` | B-tree, унікальний |
| 8 | Захоплення P4 | ADR-001 P4 | `delivery_tasks PK (id, event_created_at)` | B-tree |
| 9 | Звірка P5 (прострочені `scheduled`), відновлення P6 посторінково | ADR-001 P5–P6, SRS-NFR-REL-10 | `delivery_tasks (environment_id, next_attempt_at, id) WHERE state = 'scheduled'` | B-tree, частковий |
| 10 | Звірка P5 (прострочені оренди) | ADR-001 P5 | `delivery_tasks (environment_id, lease_until) WHERE state = 'in_flight'` | B-tree, частковий |
| 11 | Відновлення паркованих завдань сторінками | ADR-001 P7 | `delivery_tasks (endpoint_id, ordering_seq, event_created_at) WHERE state = 'parked'` | B-tree, частковий |
| 12 | Перевірка попередника для `ordered = true` | SRS-FUN-02.5 | `delivery_tasks (endpoint_id, ordering_seq) WHERE ordering_seq IS NOT NULL AND state NOT IN ('succeeded','dlq')` | B-tree, частковий |
| 13 | Перегляд DLQ, `dlq_depth`, replay | SRS-FUN-03.6, розділ 7.2 | `delivery_tasks (environment_id, endpoint_id, dlq_at) WHERE state = 'dlq'` | B-tree, частковий |
| 14 | Журнал спроб endpoint-а; правило 72 год | SRS-FUN-07.2, SRS-FUN-06.3 | `delivery_attempts (endpoint_id, started_at DESC)` | B-tree |
| 15 | Паркування endpoint-ів до Half-Open | ADR-001 P7 | `endpoint_state (resume_at) WHERE parked_at IS NOT NULL` | B-tree, частковий |
| 16 | Журнал аудиту середовища клієнта / об'єкта | SRS-NFR-SEC-10, SEC-19 | `audit_log (environment_id, created_at DESC)`; `audit_log (object_type, object_id)` | B-tree |

Розмір часткових індексів 9–13 пропорційний кількості незавершених завдань, а не обсягу таблиці: за ПН-1 — ≈ λ·(e2e) ≈ 10³ рядків; у сценарії SRS-NFR-REL-02 — ≤ 2,4·10⁵ паркованих завдань за 10 хв (400 завдань/с); у стаціонарному стані масових відмов (ADR-001, O(λ·W)) — до ≈ 3,8·10⁶ рядків (≈ 150 МБ індексу 9). Тест T12: на 5 000 завершених завданнях кожен частковий індекс займає одну сторінку (8 КБ).

PostgreSQL 18 виконує skip scan у багатоатрибутних B-tree-індексах для запитів без умови `=` на префіксних атрибутах [S1]: індекс 13 обслуговує запит DLQ середовища клієнта без умови на `endpoint_id`.

**Вимоги:** SRS-FUN-01.4, SRS-FUN-02.1–02.5, SRS-FUN-03.6, SRS-FUN-07.2, SRS-NFR-REL-10, ADR-001 P4–P7.

### E3-10 · В · Партиціонування і строк зберігання

**Фрагмент.** У ERD v1 партиціонування і механізм строку зберігання відсутні.

**Проблема.** SRS-NFR-SEC-08 обмежує строк зберігання payload і спроб 30 добами. За ПН-1 це ≈ 4,3·10⁷ рядків на добу в кожній із таблиць `events`, `delivery_tasks`, `delivery_attempts` (розділ 5). Вилучення `DELETE … WHERE created_at < now() − 30 d` створює 1,3·10⁸ мертвих версій рядків на добу, відповідний обсяг WAL і роздування індексів.

**Виправлення.**

- `events` — `PARTITION BY RANGE (created_at)`; `delivery_tasks`, `delivery_attempts` — `PARTITION BY RANGE (event_created_at)`; партиція — 1 доба. Однакові межі партицій трьох таблиць дають змогу відокремлювати день D однією послідовністю `DETACH` + `DROP` (E2-09).
- Кількість партицій: 30 + 1 поточна + 7 наперед ≈ 38 на таблицю; планувальник обробляє ієрархії до кількох тисяч партицій за умови відсікання [S2].
- PK і UNIQUE містять ключ партиції [S2].
- `audit_log` — `PARTITION BY RANGE (created_at)` з місячними партиціями, строк ≥ 13 місяців (SRS-NFR-SEC-10).
- `idempotency_keys`, `outbox` не партиціонуються: унікальність `(environment_id, idempotency_key)` має бути глобальною в межах 24 год, а вона несумісна з ключем партиції за часом; обидві таблиці очищаються вилученням.
- Створення і відокремлення партицій виконує наявний CronJob SQL-функцією. Матриця можливостей Prisma ORM не містить партиціонування [S27]; DDL партицій — у SQL міграції, поза моделлю Prisma.
- Стирання за SRS-NFR-SEC-09 (за `event_id`, без `created_at`) перебирає PK усіх ≈ 31 партицій — допустимо для рідкісної операції.

**Вимоги:** SRS-NFR-SEC-08–09, SRS-NFR-SEC-10, SRS-NFR-REL-04.

### E3-11 · В · Ключ партиції відсутній у точкових шляхах доступу ADR-001

**Фрагмент.** ADR-001 P1: `ZADD sched t "{task_id}:{n+1}"`; P4: захоплення за `task_id` і `attempt`.

**Проблема.** Після партиціонування `delivery_tasks` за `event_created_at` захоплення P4 лише за `id` не відсікає партиції: запит перевіряє PK у кожній із ≈ 31 партицій. ADR-001 оцінює потік повторів до 2·10³ операцій/с, тобто до 6·10⁴ індексних перевірок/с замість 2·10³. Той самий ефект — для `POST /v1/dlq/{task_id}/replay`.

**Виправлення.** Елемент індексу розкладу містить ключ партиції: `"{task_id}:{n}:{event_created_at_ms}"`. Повідомлення `tasks` містить `event_created_at`. Захоплення:

```sql
UPDATE delivery_tasks
   SET state = 'in_flight', lease_until = now() + interval '30 seconds', updated_at = now()
 WHERE id = $1 AND event_created_at = $2
   AND state = 'scheduled' AND attempt = $3 AND next_attempt_at <= now();
```

Тест T5: план містить одну партицію і `Index Scan using delivery_tasks_p20261202_pkey`. Зміна формату елемента індексу розкладу — поправка до ADR-001 (P1, P2, P6).

**Вимоги:** ADR-001 P1–P6, SRS-FUN-03.6.

### E3-12 · С · Посилення запису в `delivery_tasks` (HOT-оновлення)

**Фрагмент.** `DELIVERY_TASKS { varchar state; int attempt; timestamp next_attempt_at; ... }` — таблиця з найбільшою кількістю оновлень.

**Проблема.** HOT-оновлення можливе, лише якщо оновлення не змінює атрибутів, на які посилаються індекси (крім підсумовуючих, BRIN) [S4]. Атрибут `state` входить до предикатів часткових індексів 9–13. Документація прямо не зазначає, чи враховуються атрибути предикатів; вимірювання T11: 5 000 оновлень `state` → 0 HOT-оновлень; 5 000 оновлень лише `updated_at` → 1 308 HOT-оновлень (fillfactor 80). Кожен перехід стану створює нові записи в обох повних індексах (PK і `uq_delivery_tasks_route`). За ПН-1 завдання проходить 2 оновлення (`pending → in_flight → succeeded`): ≈ 10³ UPDATE/с і ≈ 2·10³ нових записів індексів/с понад вставки.

**Виправлення.**

- Не додавати індексів на `delivery_tasks` понад перелік E3-09.
- `fillfactor = 90` для партицій `delivery_tasks` (HOT для оновлень, що не змінюють стан, — оренда, `updated_at`).
- Контроль у кампанії: `pg_stat_user_tables.n_tup_hot_upd / n_tup_upd`, розмір індексів партицій.
- Умова перегляду: якщо частка часу СУБД на `delivery_tasks` перевищує частку на `events`, — виділення активних завдань в окрему невелику таблицю черги (вставка під час планування, вилучення в термінальному стані), а `delivery_tasks` — лише вставка і фінальний UPDATE.

**Вимоги:** SRS-NFR-PERF-01–02, SRS-RQ-01–02.

### E3-13 · С · Таблиця outbox як черга

**Фрагмент.** `OUTBOX { uuid id PK; uuid event_id FK; boolean published; timestamp created_at }`

**Проблема.** Вибірка непублікованих записів за `boolean` без індексу; UUID не задає порядку; кожна подія — INSERT, UPDATE і DELETE. Мертві версії на початку індексу сповільнюють вибірку `ORDER BY … LIMIT N` до проходу автоочищення.

**Виправлення.**

```sql
CREATE TABLE outbox (
  id bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  event_id uuid NOT NULL, environment_id uuid NOT NULL, event_created_at timestamptz NOT NULL,
  traceparent text CHECK (traceparent ~ '^[0-9a-f]{2}-[0-9a-f]{32}-[0-9a-f]{16}-[0-9a-f]{2}$'),
  created_at timestamptz NOT NULL DEFAULT now(),
  UNIQUE (event_id, environment_id, event_created_at),
  FOREIGN KEY (event_id, environment_id, event_created_at) REFERENCES events (id, environment_id, created_at)
) WITH (autovacuum_vacuum_scale_factor = 0.0, autovacuum_vacuum_threshold = 5000);
-- ретранслятор (PostgreSQL, MySQL):
BEGIN;
SELECT id, event_id, environment_id, event_created_at, traceparent
  FROM outbox ORDER BY id LIMIT 100 FOR UPDATE SKIP LOCKED;
-- публікація пакета з підтвердженням брокера (SRS-FUN-02.2), далі:
DELETE FROM outbox WHERE id = ANY ($1);
COMMIT;
```

Тест T14: вибірка зі `SKIP LOCKED` і вилучення пакета виконуються. `outbox_backlog` (розділ 7.2) — кількість рядків таблиці. Транзакція утримується на час публікації пакета; тайм-аут брокера 5 с (розділ 7.1) обмежує її тривалість. Порядок `id` збігається з порядком фіксації лише наближено; порядок доставки для `ordered = true` забезпечується `ordering_seq` (E4-05), а не порядком outbox.

**Вимоги:** SRS-FUN-02.1–02.2, SRS-NFR-REL-12, SRS-NFR-PERF-04, SRS-NFR-OBS-01.

### E3-14 · Н · Типи індексів, не застосовні до моделі

| Тип | Висновок |
| --- | --- |
| Hash | Не застосовується: усі рівності з вимогою унікальності, а унікальним може бути лише B-tree [S7] |
| GIN (`jsonb_ops`, `jsonb_path_ops` [S5]) | Не застосовується: запитів за вмістом `payload`, `filter`, `diff` у СУБД немає; GIN на таблиці з 500 вставками/с збільшує вартість запису |
| BRIN | Допустимий лише для `audit_log.created_at` у межах місячної партиції (вставки в порядку часу); для `events` відсікання партицій уже обмежує діапазон |
| Векторні HNSW / IVF | Не застосовуються: у моделі немає векторних атрибутів |

---

## 4. Аналіз прогалин (E4)

### E4-01 · К · `environment_id` відсутній у чотирьох таблицях; політики RLS не визначені

**Фрагмент.** `SUBSCRIPTIONS`, `SIGNING_SECRETS`, `OUTBOX`, `DELIVERY_ATTEMPTS` — без `environment_id`.

**Проблема.** SRS-NFR-SEC-11 вимагає для PostgreSQL Row-Level Security. Політика за атрибутом іншої таблиці потребує підзапиту в предикаті кожного рядка; для `delivery_attempts` (4,3·10⁷ рядків/добу) це з'єднання з `delivery_tasks` у кожному запиті. Власник таблиці за замовчуванням обходить RLS, якщо не задано `FORCE ROW LEVEL SECURITY`; ролі з `BYPASSRLS` обходять RLS завжди; без політики діє заборона за замовчуванням [S3].

**Виправлення.**

```sql
CREATE FUNCTION app_env() RETURNS uuid LANGUAGE sql STABLE
  AS $$ SELECT NULLIF(current_setting('app.environment_id', true), '')::uuid $$;
-- для кожної таблиці з environment_id:
ALTER TABLE delivery_attempts ENABLE ROW LEVEL SECURITY;
ALTER TABLE delivery_attempts FORCE  ROW LEVEL SECURITY;
CREATE POLICY env_isolation ON delivery_attempts
  USING (environment_id = app_env()) WITH CHECK (environment_id = app_env());
-- environments: USING (id = app_env())
```

Умови застосування:

- контекст задається в кожній транзакції `SELECT set_config('app.environment_id', $1, true)` (дія до кінця транзакції; сумісно з пулом з'єднань). У Prisma — перший оператор інтерактивної транзакції або розширення клієнта;
- `NULLIF(…, '')`: після завершення транзакції з `set_config(…, true)` параметр сесії може залишитися визначеним із порожнім значенням [НП]; без `NULLIF` приведення `''::uuid` завершується помилкою замість заборони;
- роль застосунку без `BYPASSRLS` і без прав власника; DDL виконує окрема роль міграцій;
- привілеї ролі застосунку — лише на батьківські партиціоновані таблиці, не на партиції;
- воркер і CronJob обходять дані за середовищами клієнтів (ADR-001 P5), встановлюючи контекст для кожного середовища;
- ретранслятор outbox вибирає записи всіх середовищ клієнтів у порядку `id`: окрема роль `outbox_relay` без `BYPASSRLS` з політиками `FOR ALL TO outbox_relay USING (true)` на `outbox` і `FOR SELECT TO outbox_relay USING (true)` на `events` (тест T15: роль ретранслятора бачить записи двох середовищ, роль застосунку з контекстом A — один);
- автентифікація API-ключа і вибір членств користувача порталу до вибору середовища — функції `SECURITY DEFINER` (E2-06).

Тест T8: роль застосунку з контекстом середовища B бачить 1 endpoint (свій) і 0 завдань середовища A. Тест T15: за порожнього значення `app.environment_id` запит повертає 0 рядків без помилки приведення; `resolve_api_key` повертає ключ виробника і ключ оператора без контексту середовища.

**Вимоги:** SRS-NFR-SEC-11, OWASP API1:2023.

### E4-02 · К · Атрибути життєвого циклу завдання доставки за ADR-001

**Фрагмент.** `DELIVERY_TASKS { varchar state; int attempt; timestamp next_attempt_at; text last_error }`

**Проблема.**

1. ADR-001 P5: «прострочені оренди `in_flight` — повернення в `scheduled`». Атрибута строку оренди немає; P5 нереалізовний; завдання, захоплене воркером, що відмовив, залишається в `in_flight` без терміну. Інваріант 8.2 (SRS-NFR-REL-01) порушується.
2. Множина станів не визначена (ADR-001: `scheduled`, `in_flight`, `parked`; SRS: термінальні стани «успіх» і «DLQ»).
3. DLQ зберігається в СУБД (SRS, розділ 2.1), але атрибутів DLQ (момент, причина) немає: метрика `dlq_depth`, правило Alertmanager «зростання DLQ» (SRS-NFR-OBS-01), replay (SRS-FUN-03.6) і строк зберігання DLQ (SRS-NFR-SEC-08) не мають носія.
4. Узгодженість стану та атрибутів не контролюється (`scheduled` без `next_attempt_at`).

**Виправлення.**

```sql
CREATE TYPE task_state AS ENUM ('pending','scheduled','in_flight','parked','succeeded','dlq');
CREATE TYPE dlq_reason AS ENUM ('max_attempts','permanent_failure','endpoint_disabled');
-- delivery_tasks (фрагмент)
  state        task_state NOT NULL DEFAULT 'pending',
  lease_until  timestamptz,
  dlq_reason   dlq_reason,
  dlq_at       timestamptz,
  completed_at timestamptz,
  CHECK (state <> 'scheduled' OR next_attempt_at IS NOT NULL),
  CHECK (state <> 'in_flight' OR lease_until IS NOT NULL),
  CHECK ((state = 'dlq') = (dlq_at IS NOT NULL AND dlq_reason IS NOT NULL)),
  CHECK ((state = 'succeeded') = (completed_at IS NOT NULL))
```

Діаграма станів: `pending → in_flight → {succeeded | scheduled | parked | dlq}`; `scheduled → in_flight`; `parked → scheduled`; `dlq → pending` (replay). Тест T6: перехід у `dlq` без причини відхиляється.

**Вимоги:** ADR-001 P1–P7, SRS-FUN-03.5–03.6, SRS-FUN-06.4, SRS-NFR-REL-01, SRS-NFR-REL-10, SRS-NFR-OBS-01.

### E4-03 · К · Сховище ключів ідемпотентності

**Фрагмент.** `EVENTS { ...; varchar idempotency_key; ... }`

**Проблема.**

1. SRS-FUN-01.4–01.5 вимагають порівняння SHA-256 тіла (повтор → та сама відповідь; інший хеш → 422; незавершена обробка → 409). Хешу тіла в схемі немає.
2. Вікно 24 год: після нього ключ використовується повторно (RTM, SRS-FUN-01.4–01.5). Унікальне обмеження в `events` блокувало б ключ на весь строк зберігання (30 діб); у партиціонованій `events` глобальна унікальність ключа без `created_at` неможлива [S2].
3. Унікальність `(environment_id, idempotency_key)` не задана (E2-03).

**Виправлення.** Окрема таблиця з вікном дії; запис ключа — у тій самій транзакції, що й подія та outbox (SRS-FUN-01.6):

```sql
CREATE TABLE idempotency_keys (
  environment_id   uuid NOT NULL,
  idempotency_key  text NOT NULL CHECK (char_length(idempotency_key) BETWEEN 1 AND 255),
  request_sha256   bytea NOT NULL CHECK (octet_length(request_sha256) = 32),
  event_id         uuid NOT NULL,
  event_created_at timestamptz NOT NULL,
  response_status  smallint NOT NULL DEFAULT 202 CHECK (response_status BETWEEN 200 AND 299),
  created_at       timestamptz NOT NULL DEFAULT now(),
  expires_at       timestamptz NOT NULL,
  PRIMARY KEY (environment_id, idempotency_key),
  FOREIGN KEY (event_id, environment_id, event_created_at)
    REFERENCES events (id, environment_id, created_at) DEFERRABLE INITIALLY DEFERRED,
  CHECK (expires_at > created_at));
-- перший оператор транзакції прийому:
INSERT INTO idempotency_keys AS k (environment_id, idempotency_key, request_sha256, event_id, event_created_at, expires_at)
VALUES ($env, $key, $sha, $event_id, $ts, $ts + interval '24 hours')
ON CONFLICT (environment_id, idempotency_key) DO UPDATE
   SET request_sha256 = EXCLUDED.request_sha256, event_id = EXCLUDED.event_id,
       event_created_at = EXCLUDED.event_created_at, created_at = now(), expires_at = EXCLUDED.expires_at
 WHERE k.expires_at <= now()
RETURNING event_id;
```

Семантика: повернуто рядок — ключ захоплено, далі вставка події й outbox; 0 рядків — ключ активний: читання наявного рядка, порівняння `request_sha256` (збіг — відповідь 202 з наявним `event_id`; розбіжність — 422). Паралельний запит із тим самим ключем очікує на блокуванні унікального індексу до фіксації першої транзакції; перевищення `lock_timeout` — відповідь 409. Відкладений FK дає змогу вставити ключ до події. Тест T14: перша вставка повертає `event_id`, повторна в межах 24 год — 0 рядків.

**Вимоги:** SRS-FUN-01.4–01.6.

### E4-04 · В · Контекст трасування в записі outbox

**Фрагмент.** `OUTBOX { uuid id PK; uuid event_id FK; boolean published; timestamp created_at }`

**Проблема.** SRS-FUN-07.4 (Must) вимагає передавати W3C Trace Context «через … поле запису outbox». Поля немає; трасування переривається між API прийому і ретранслятором.

**Виправлення.** `traceparent text CHECK (traceparent ~ '^[0-9a-f]{2}-[0-9a-f]{32}-[0-9a-f]{16}-[0-9a-f]{2}$')` (E3-13); за потреби — `tracestate text`.

**Вимоги:** SRS-FUN-07.4, SRS-DC-08.

### E4-05 · В · Порядковий номер для упорядкованої доставки

**Фрагмент.** `ENDPOINTS { boolean ordered }`; порядкового номера в `EVENTS` і `DELIVERY_TASKS` немає.

**Проблема.** SRS-FUN-02.5 оперує «порядковим номером» події для endpoint-а з `ordered = true`. Атрибута немає. Глобальна послідовність (`IDENTITY`) не відповідає порядку фіксації транзакцій: номер N+1 може стати видимим раніше за N, тому перевірка «попереднє завдання термінальне» пропускає ще не створене завдання.

**Виправлення.** Номер призначається в транзакції маршрутизації з лічильника endpoint-а; блокування рядка лічильника серіалізує призначення для одного endpoint-а, і порядок номерів збігається з порядком фіксації:

```sql
UPDATE endpoint_state SET next_ordering_seq = next_ordering_seq + 1
 WHERE endpoint_id = $1 RETURNING next_ordering_seq - 1 AS ordering_seq;   -- лише для ordered = true
-- delivery_tasks.ordering_seq bigint; індекс 12 (E3-09)
```

Блокування стосується лише endpoint-ів з `ordered = true`; маршрутизацію одного endpoint-а виконує одна репліка (ключ `endpoint_id`, L3).

**Вимоги:** SRS-FUN-02.5.

### E4-06 · В · Семантика лічильника спроб після replay

**Фрагмент.** `DELIVERY_TASKS { int attempt }`; `DELIVERY_ATTEMPTS { int attempt }`

**Проблема.** SRS-FUN-03.5 обмежує 8 спроб, SRS-FUN-03.6 повертає завдання з DLQ з тим самим `webhook-id`. Скидання `attempt` у 0 під час replay: (а) спричиняє конфлікт номерів спроб у журналі; (б) номер спроби перестає однозначно ідентифікувати заплановану спробу: застарілі елементи індексу розкладу `{task_id}:{n}` знову відповідають умові P4 (`attempt = n`), і від передчасного захоплення захищає лише умова `next_attempt_at <= now()`.

**Виправлення.**

- `attempt` — монотонний за весь життєвий цикл завдання (fencing-токен P1/P4, номер у PK журналу спроб), не скидається;
- `run smallint` — номер replay (0 — первинна доставка);
- `run_attempt smallint CHECK (run_attempt BETWEEN 0 AND 8)` — лічильник для правила DLQ, скидається під час replay;
- `CHECK (run_attempt <= attempt)`.

**Вимоги:** SRS-FUN-03.5–03.6, SRS-FUN-10, ADR-001 P1, P4.

### E4-07 · В · Стан endpoint-а часу виконання

**Фрагмент.** L3 містить порт `EndpointState`; у ERD v1 відповідної сутності немає. `ENDPOINTS.status varchar`.

**Проблема.** Без носія даних залишаються: паркування endpoint-а і час переходу в Half-Open (ADR-001 P7); правило вимкнення «72 год без успіху за ≥ 10 спроб» (SRS-FUN-06.3); сповіщення протягом 5 хв (SRS-FUN-06.4) і його повтор до 24 год (SRS-NFR-REL-15); причина і момент вимкнення (`disabled`, у т. ч. за кодом 410 — SRS-FUN-03.3). Розміщення часто змінюваного стану в `endpoints` змінює рядок конфігурації і примушує інвалідацію кешу маршрутизації (SRS-NFR-PERF-07).

**Виправлення.**

```sql
-- endpoints: стан конфігурації
  status endpoint_status NOT NULL DEFAULT 'active', disabled_at timestamptz,
  disabled_reason endpoint_disable_reason,         -- 'gone_410' | 'no_success_72h' | 'manual'
  CHECK ((status = 'disabled') = (disabled_at IS NOT NULL AND disabled_reason IS NOT NULL))
-- endpoint_state: стан часу виконання, 1:1
CREATE TABLE endpoint_state (
  endpoint_id uuid PRIMARY KEY, environment_id uuid NOT NULL,
  parked_at timestamptz, park_reason park_reason, resume_at timestamptz,
  last_attempt_at timestamptz, last_success_at timestamptz,
  next_ordering_seq bigint NOT NULL DEFAULT 1 CHECK (next_ordering_seq >= 1),
  disable_notified_at timestamptz,
  updated_at timestamptz NOT NULL DEFAULT now(),
  FOREIGN KEY (endpoint_id, environment_id) REFERENCES endpoints (id, environment_id) ON DELETE CASCADE,
  CHECK ((parked_at IS NULL) = (park_reason IS NULL)),
  CHECK (resume_at IS NULL OR parked_at IS NOT NULL));
```

Правило 72 год: CronJob вибирає endpoint-и з `last_success_at < now() − 72 h` і для них рахує спроби індексом 14 (E3-09). Стан Circuit Breaker, Bulkhead і DRR залишається в пам'яті репліки (L3, «Спорідненість стану»).

**Вимоги:** SRS-FUN-03.3, SRS-FUN-04.3–04.4, SRS-FUN-06.3–06.4, SRS-NFR-REL-15, ADR-001 P7.

### E4-08 · В · Квоти та ліміти середовища клієнта; версія конфігурації маршрутизації

**Фрагмент.** `ENVIRONMENTS { varchar name; varchar status; int ingest_rate; int ingest_burst; int drr_weight; timestamp created_at }`

**Проблема.** SRS-FUN-12 вимагає задавати для середовища клієнта ліміти SRS-NFR-SEC-18 (endpoint-и ≤ 100, підписки ≤ 1 000, API керування ≤ 10 запитів/с); атрибутів немає. SRS-NFR-PERF-07 оперує «новою версією конфігурації» маршрутизації; лічильника версії немає. Призупинення (SRS-FUN-12) не має моменту; стабільного ідентифікатора для URL і логів (окрім UUID) немає.

**Виправлення.**

```sql
  slug text NOT NULL UNIQUE CHECK (slug ~ '^[a-z0-9][a-z0-9-]{2,62}$'),
  max_endpoints     smallint NOT NULL DEFAULT 100  CHECK (max_endpoints BETWEEN 1 AND 100),
  max_subscriptions smallint NOT NULL DEFAULT 1000 CHECK (max_subscriptions BETWEEN 1 AND 1000),
  mgmt_rate_per_s   smallint NOT NULL DEFAULT 10   CHECK (mgmt_rate_per_s BETWEEN 1 AND 10),
  routing_config_version bigint NOT NULL DEFAULT 1,  -- збільшується в транзакції зміни endpoint-ів і підписок
  suspended_at timestamptz,
  CHECK ((status = 'suspended') = (suspended_at IS NOT NULL))
```

`routing_config_version` передається в повідомленні каналу інвалідації; `SubscriptionCache` порівнює версію замість безумовного скидання.

**Вимоги:** SRS-FUN-12, SRS-NFR-SEC-18, SRS-NFR-PERF-07.

### E4-09 · В · Журнал аудиту не відповідає SRS-NFR-SEC-10

**Фрагмент.** `AUDIT_LOG { uuid id PK; uuid environment_id FK; varchar actor; varchar action; text details; timestamp created_at }`; `ENVIRONMENTS ||--o{ AUDIT_LOG : records`

**Проблема.**

1. SRS-NFR-SEC-10 вимагає ідентифікатора об'єкта і різниці змін; атрибутів `object_type`, `object_id`, `diff` немає.
2. `actor varchar` не розрізняє користувача, API-ключ і систему (CronJob, воркер).
3. Обов'язковий FK на середовище клієнта: дії оператора платформи без середовища (створення середовища) не записуються; вилучення середовища вилучає записи (E2-07).
4. Права ролі застосунку не обмежені (заборона UPDATE/DELETE); строк ≥ 1 рік і партиціонування не визначені.
5. SRS-NFR-SEC-19 вимагає реєстрації інцидентів з часовими мітками; зв'язку з трасою немає.
6. Зміни стану, що потребують аудиту: вимкнення endpoint-а системою (SRS-FUN-06.3), результат сповіщення (SRS-NFR-REL-15), replay (SRS-FUN-03.6), ротація секрету, відкликання ключа.

**Виправлення.**

```sql
CREATE TYPE actor_type AS ENUM ('user','api_key','system');
CREATE TABLE audit_log (
  id uuid NOT NULL DEFAULT uuidv7(), created_at timestamptz NOT NULL DEFAULT now(),
  environment_id uuid,                                   -- без FK; NULL — дія рівня платформи
  actor_type actor_type NOT NULL, actor_id text NOT NULL,
  action text NOT NULL CHECK (action ~ '^[a-z_]+\.[a-z_]+$'),   -- напр. 'endpoint.disable', 'dlq.replay'
  object_type text NOT NULL, object_id uuid,
  diff jsonb CHECK (diff IS NULL OR jsonb_typeof(diff) = 'object'),   -- без значень секретів
  trace_id text CHECK (trace_id ~ '^[0-9a-f]{32}$'),
  PRIMARY KEY (id, created_at)
) PARTITION BY RANGE (created_at);
GRANT SELECT, INSERT ON audit_log TO webhook_app;   -- без UPDATE, DELETE
```

Тест T9: `UPDATE` і `DELETE` від ролі застосунку → `permission denied for table audit_log`. Переходи станів завдань доставки в журнал аудиту не записуються: за ПН-1 це ≥ 10³ записів/с; їх фіксують `delivery_attempts` і атрибути `dlq_at`, `dlq_reason`, `completed_at`.

**Вимоги:** SRS-NFR-SEC-10, SRS-NFR-SEC-19, SRS-NFR-REL-15, SRS-FUN-03.6, SRS-FUN-06.3.

### E4-10 · С · Технічні часові атрибути

**Фрагмент.** `created_at` відсутній у MEMBERSHIPS, API_KEYS, EVENT_TYPES, ENDPOINTS, SUBSCRIPTIONS, DELIVERY_TASKS; `updated_at` — у жодній сутності; `DELIVERY_ATTEMPTS.created_at` замість часу початку спроби.

**Проблема.** SRS-FUN-07.1 вимагає «час початку» спроби; момент запису (`created_at`) пізніший на тривалість спроби (до 30 с). Без `updated_at` неможливі звірка змін конфігурації і діагностика завислих завдань. `now()` у PostgreSQL повертає час початку транзакції [НП]; для `events.created_at` це прийнятно (зсув на тривалість транзакції прийому однаковий для всіх СУБД), для `started_at` значення задає застосунок через порт `Clock`.

**Виправлення.** `created_at timestamptz NOT NULL DEFAULT now()` і `updated_at timestamptz NOT NULL DEFAULT now()` у всіх таблицях керування і в `delivery_tasks`; `started_at` у `delivery_attempts`; `completed_at`, `dlq_at` у `delivery_tasks`; `last_used_at` в `api_keys`. `updated_at` встановлює адаптер репозиторію (Prisma `@updatedAt`), без тригерів.

**Вимоги:** SRS-FUN-07.1, SRS-NFR-PERF-02, SRS-NFR-SEC-19.

### E4-11 · С · М'яке вилучення, архівування, стирання за GDPR

**Фрагмент.** Атрибутів м'якого вилучення і стирання немає; `API_KEYS.revoked boolean`.

**Проблема.**

1. Endpoint, вилучений фізично, залишає завдання і записи спроб без батьківського рядка або блокує вилучення (E2-07); журнал спроб за 30 діб посилається на endpoint.
2. SRS-FUN-11 вимагає архівування типу події; SRS-FUN-12 — вилучення середовища клієнта; SRS-FUN-09 — відкликання ключа з відхиленням ≤ 30 с; момент відкликання для аудиту не зберігається.
3. SRS-NFR-SEC-09 вимагає стирання за `event_id` ≤ 30 діб. Фізичне вилучення події порушує звірку інваріанта 8.2 (подія з відповіддю 202 без завдання).

**Виправлення.**

| Сутність | Атрибут | Семантика |
| --- | --- | --- |
| environments | `deleted_at`, `status = 'deleting'` | м'яке вилучення; фізичне — фоновим завданням після строку зберігання |
| endpoints, subscriptions | `deleted_at` | м'яке вилучення; часткові унікальні індекси `WHERE deleted_at IS NULL` |
| event_types | `archived_at`; event_type_versions: `deprecated_at` | архівування за SRS-FUN-11 |
| api_keys | `revoked_at` замість `revoked boolean` | момент відкликання; перевірка `revoked_at IS NULL` |
| users | `deactivated_at` | блокування доступу без втрати історії аудиту |
| events | `erased_at`, `payload` → NULL | стирання payload зі збереженням рядка; `CHECK ((payload IS NULL) = (erased_at IS NOT NULL))`; звірка 8.2 виключає стерті події; завдання стертої події в DLQ переводяться в термінальний стан без replay |
| events, delivery_tasks, delivery_attempts | — | м'яке вилучення не застосовується; строк зберігання — відокремлення партицій (E3-10) |

Фільтр `deleted_at IS NULL` у запитах застосовує адаптер репозиторію (розширення клієнта Prisma), а не RLS: політика RLS визначає належність середовищу, а не життєвий цикл.

**Вимоги:** SRS-FUN-06.1, SRS-FUN-09, SRS-FUN-11, SRS-FUN-12, SRS-NFR-SEC-09.

### E4-12 · С · Оптимістичне блокування

**Фрагмент.** Атрибутів версії рядка немає.

**Проблема.** Портал і REST API керування змінюють ті самі endpoint-и й підписки (SRS-FUN-06.1); одночасні зміни перезаписують одна одну без виявлення.

**Виправлення.**

- `version integer NOT NULL DEFAULT 1` в `environments`, `memberships`, `event_types`, `endpoints`, `subscriptions`; оновлення `UPDATE … SET …, version = version + 1 WHERE id = $1 AND version = $2`; 0 змінених рядків — відповідь 409 (або 412 за `If-Match`);
- для `delivery_tasks` окремий атрибут версії не вводиться: роль fencing-токена виконує пара `(state, attempt)` в умові захоплення P4 (ADR-001). Переходи без збільшення `attempt` (паркування, відкладення за лімітом частоти) захищені умовою `next_attempt_at <= now()` і станом `scheduled`: повторне захоплення того самого `(task_id, n)` неможливе, доки завдання в `in_flight`.

**Вимоги:** SRS-FUN-06.1, ADR-001 P4.

### E4-13 · С · Атрибути ротації секрету і KEK

**Фрагмент.** `SIGNING_SECRETS { uuid id PK; uuid endpoint_id FK; text secret; timestamp created_at }`

**Проблема.** SRS-FUN-06.2 вимагає включати підписи старим і новим секретами протягом перехідного періоду (1–168 год, розділ 7.1). Межі перехідного періоду не зберігаються. SRS-NFR-SEC-03 вимагає ротації KEK кожні 90 діб без повторного шифрування даних: потрібна версія KEK, якою зашифровано DEK.

**Виправлення.** `valid_from`, `valid_until`, `revoked_at`, `kek_key_name`, `kek_version` (E3-04). Активні секрети для підпису: `revoked_at IS NULL AND valid_from <= now() AND (valid_until IS NULL OR valid_until > now())`.

**Вимоги:** SRS-FUN-06.2, SRS-NFR-SEC-03.

### E4-14 · Н · Допоміжні атрибути

- `api_keys.last_used_at` — з оновленням не частіше 1 раз/хв на ключ (E3-05);
- `endpoint_state.disable_notified_at` і запис `audit_log` з `action = 'notification.sent' | 'notification.failed'` достатні для повтору сповіщення до 24 год (SRS-NFR-REL-15) без окремої таблиці черги сповіщень;
- `delivery_tasks.lease_owner text` (ім'я pod-а) — діагностика оренди P5; не обов'язковий.

---

## 5. Оцінка обсягів за ПН-1 і вплив на індекси та партиціонування

**Вихідні дані.** λ = 500 подій/с; 1 підписка на подію → 500 завдань/с; частка повторів за ПН-1 — 0 (ADR-001) → 500 спроб/с. N_доба = 500 × 86 400 = 4,32·10⁷ рядків на добу на таблицю; за 30 діб — 1,296·10⁹. Розміри рядків і індексів виміряно на PostgreSQL 16.15 (T12; 5 000 рядків, payload 1 000 символів, ідентифікатори — UUIDv4 через шим); для індексу `(endpoint_id, started_at)` значення розраховане (у тестових даних усі `started_at` однакові, що спотворює дедуплікацію). ГБ — десяткові.

| Таблиця | Рядків/добу | Б/рядок heap | Heap, ГБ/добу | Індекси, Б/рядок | Індекси, ГБ/добу | 30 діб, ГБ | Наслідок для індексів і партиціонування |
| --- | --- | --- | --- | --- | --- | --- | --- |
| events | 4,32·10⁷ | 1 171 (вимір) | 50,6 | PK 62 (вимір) | 2,7 | ≈ 1 600 | Добові партиції за `created_at`; єдиний індекс — PK; GIN за payload не створюється (E3-14) |
| delivery_tasks | 4,32·10⁷ | 187 (вимір, fillfactor 80) | 8,1 | PK 44; `uq_route` 80; часткові ≈ 0 (вимір) | 5,4 | ≈ 400 + роздування від не-HOT оновлень | Добові партиції за `event_created_at`; два повні індекси; решта — часткові за станом (E3-09, E3-12) |
| delivery_attempts | 4,32·10⁷ | 126 (вимір, без тіла відповіді) | 5,4 | PK 97 (вимір); `(endpoint_id, started_at)` ≈ 40 (розрах.) | 5,9 | ≈ 340 | Добові партиції за `event_created_at`; лише вставки → fillfactor 100. За тіла відповіді 1 КБ heap — ≈ 50 ГБ/добу |
| outbox | 0 (рядки вилучаються) | ≈ 140 | — | PK bigint | — | залишок ≤ 250 рядків (λ × 0,5 с); за недоступності брокера 60 с (SRS-NFR-REL-03) — 3·10⁴ рядків ≈ 4–5 МБ; поріг тривоги 10⁵ (SRS-NFR-OBS-01) | Без партиціонування; агресивне автоочищення (E3-13) |
| idempotency_keys | ≤ 4,32·10⁷ (якщо ключ має кожен запит) | ≈ 160 | — | PK ≈ 70; `expires_at` ≈ 40 | — | стаціонарно ≤ 4,32·10⁷ рядків у вікні 24 год ≈ 12 ГБ | Без партиціонування (глобальна унікальність ключа); пакетне вилучення за `expires_at` |
| audit_log | ≤ 10⁴ (операції керування) | ≈ 300 | < 0,01 | ≈ 100 | < 0,01 | < 2 ГБ за рік | Місячні партиції, строк ≥ 13 міс.; BRIN за `created_at` — допустимий |
| Таблиці керування (environments, users, memberships, api_keys, event_types, event_type_versions, endpoints, endpoint_state, subscriptions, signing_secrets) | одиниці | — | — | — | — | ≤ 10⁴ рядків (≤ 100 endpoint-ів і ≤ 1 000 підписок на середовище, SRS-NFR-SEC-18) | Без партиціонування; лише унікальні індекси та індекси маршрутизації; повністю в `shared_buffers` |

**Підсумок.**

- Сумарно для трьох таблиць даних: ≈ 78 ГБ/добу (heap + індекси), ≈ 3,25 ГБ/год, ≈ 2,3 ТБ за 30 діб безперервного ПН-1. Ідентифікатори UUIDv7 зменшують UUID-індекси на ≈ 20% (T13).
- Один вимірювальний прогін (прогрів 60 с + 10 хв = 3,3·10⁵ подій) — ≈ 0,6 ГБ.
- SRS-NFR-REL-04(б) задає RTO ≤ 30 хв «для БД ≤ 10 ГБ». За безперервного ПН-1 межу 10 ГБ досягнуто за ≈ 3,1 год. Обмеження SRS-NFR-SEC-08 («≤ 30 діб») — верхня межа строку зберігання, а не робочий обсяг стенда: протокол кампанії має очищати таблиці даних між прогонами (`DETACH` / `DROP` партицій або `TRUNCATE`), інакше обсяг БД і час відновлення залежать від порядку прогонів.
- WAL (оцінка, не вимір): ≈ 0,9 МБ/с вставок + ≈ 0,3 МБ/с не-HOT оновлень `delivery_tasks` + ≈ 0,1 МБ/с outbox, без повних образів сторінок — ≥ 1,3 МБ/с, ≥ 110 ГБ/добу. Для SRS-NFR-REL-08 (PITR 14 діб) за безперервного навантаження архів WAL — ≥ 1,5 ТБ до стиснення.
- Вплив на індекси: на таблицях з 4,32·10⁷ вставок/добу кожен повний індекс коштує 1,7–4,2 ГБ/добу і запис у кожній вставці та кожному не-HOT оновленні. Тому стани завдань індексуються лише частковими індексами, розмір яких визначається кількістю незавершених завдань (10³–10⁶), а не обсягом таблиці.
- Вплив на партиціонування: строк зберігання реалізується `DETACH` + `DROP` добових партицій (O(1) щодо кількості рядків), а не `DELETE`; ключ партиції входить до PK, UNIQUE, FK і точкових запитів (E2-03, E3-10, E3-11).

---

## 6. Відображення на MySQL 8.4 і MongoDB 8.0

### 6.1. Засоби, що не переносяться 1:1

| Засіб PostgreSQL 18 | MySQL 8.4 (InnoDB, Prisma ORM 7) | MongoDB 8.0 replica set (нативний драйвер) |
| --- | --- | --- |
| **Row-Level Security** (SRS-NFR-SEC-11) | Відсутня. Подання не можуть посилатися на системні та користувацькі змінні [S15], тому фільтрувальне подання за змінною сесії неможливе. Ізоляція — обов'язковий параметр `environmentId` у портах репозиторію і контрактні тести SRS-NFR-MNT-01 | Відсутня [НП]. Ізоляція — фільтр `environment_id` в адаптері; складені індекси з префіксом `environment_id` |
| **Складені FK** (E2-01, E2-02) | Підтримуються для непартиціонованих таблиць. Партиціоновані InnoDB-таблиці не підтримують FK ні як дочірні, ні як батьківські [S11] | FK відсутні [НП]; цілісність — в адаптері та SQL/aggregation-скрипті звірки інваріанта 8.2 |
| **Частинні індекси** (E3-09) | Відсутні: синтаксис `CREATE INDEX` не має `WHERE` [S9]; Prisma `where` для MySQL не підтримується [S26]. Заміна — складений індекс `(state, environment_id, next_attempt_at)` або функціональний індекс `((CASE WHEN state = 'scheduled' THEN next_attempt_at END))` [S9]; розмір індексу при цьому не зменшується, оскільки InnoDB індексує NULL [НП]. Частковий UNIQUE (`WHERE deleted_at IS NULL`) — згенерований стовпець `IF(deleted_at IS NULL, 1, NULL)` у складі UNIQUE (кілька NULL допускаються [НП]) | Підтримуються: `partialFilterExpression` з `$eq`, `$exists: true`, `$gt/$gte/$lt/$lte`, `$type`, `$and`, `$or`, `$in` [S19]; частковий унікальний індекс діє лише для документів, що відповідають фільтру [S19]. Запит має містити вираз фільтра, інакше індекс не використовується [S19] |
| **JSONB / GIN** | Тип `JSON` (двійкове подання, нормалізація) [НП]; GIN відсутній; для масивів — multi-valued index із `MEMBER OF()`, `JSON_CONTAINS()`, `JSON_OVERLAPS()` [S9]. У цільовій схемі GIN не використовується (E3-14), тож розбіжності немає | Документи BSON; індекси за полями. `payload` зберігається рядком (E1-06): ліміт вкладеності BSON — 100 рівнів [S18] |
| **`FOR UPDATE SKIP LOCKED`** (outbox; варіант А3 ADR-001) | Підтримується; результат — неузгоджене подання, придатне для таблиць-черг; оператори небезпечні для statement-based реплікації [S13] → `binlog_format = ROW` [НП] | Аналога немає (ADR-001, А3). Ретранслятор: один активний екземпляр з орендою `SET … NX PX` у Valkey (команда вже входить до порту `ScheduleIndex`) або захоплення `findOneAndUpdate` по одному документу |
| **CHECK** | Підтримуються й виконуються [S10]; заборонені недетерміновані функції (`NOW()`), підзапити, збережені функції; стовпці з FK-діями `ON UPDATE/ON DELETE` не можуть входити до CHECK [S10] → `CHECK` на `environment_id` у таблицях з `ON DELETE CASCADE` недопустимий | Валідатор `$jsonSchema` і `$expr` для міжполевих умов; заборонені `$where`, `$text`, `$near`, `$nearSphere`, `$expr` із `$function` [S21] |
| **Партиціонування** | Кожен унікальний ключ, включно з PK, містить усі стовпці виразу партиціонування [S12]; FK несумісні з партиціонуванням [S11]. Рекомендація для експерименту: без партиціонування, з FK; строк зберігання — пакетне вилучення за індексом часу; відмінність задокументувати | Немає. Строк зберігання — TTL-індекс за полем дати: фонове вилучення раз на 60 с, лише на primary, з можливою затримкою [S20]; TTL-індекс — лише однопольовий [S20]. Для `idempotency_keys` перевірка `expires_at > now` у запиті обов'язкова |
| **UUID** | Немає типу `uuid`; `UUID()` — версія 1 [S17] → `BINARY(16)` із застосунковим UUIDv7 | `BinData` підтипу 4; `uuid()` Prisma не дає валідного `ObjectId` [S24] |
| **`timestamptz`** | `DATETIME(6)` в UTC; `TIMESTAMP` обмежений 2038 р. [S14] | BSON `Date` (мс) |
| **Масив перелічуваного типу** (`api_keys.scopes`) | Таблиця зв'язку або `JSON` | Масив рядків + `$jsonSchema.enum` |
| **`text` для payload ≤ 256 КБ** | `MEDIUMTEXT` (`TEXT` ≤ 65 535 Б) [S16] | рядок; ліміт документа 16 MiB [S18] не досягається |
| **Атомарність «подія + outbox»** | Одна транзакція InnoDB | Вкладене поле `outbox` у документі події (E1-07) або багатодокументна транзакція (час життя за замовчуванням 60 с [S18]) |
| **Відкладений FK** (`DEFERRABLE`) для `idempotency_keys` | Відсутній [НП] → порядок вставки «подія → ключ»; конфлікт ключа — відкат транзакції | — |

### 6.2. Prisma ORM

- Prisma ORM 7 не підтримує MongoDB; Prisma ORM 8 має статус release candidate, MongoDB у ньому — Early Access [S28]. Адаптер MongoDB за L3 використовує нативний драйвер; перехід на Prisma 8 у межах кваліфікаційної роботи підвищує ризик зміни API до фінального релізу.
- Частинні індекси в Prisma 7 — аргумент `where` у `@@index`, `@@unique`, `@unique` за preview-функції `partialIndexes`; підтримуються PostgreSQL, SQLite, SQL Server, CockroachDB, не MySQL [S26].
- `CHECK`, RLS-політики, `FORCE ROW LEVEL SECURITY`, функції `SECURITY DEFINER`, партиції, `DEFERRABLE` — поза моделлю Prisma Migrate [S27]; додаються в SQL-файли міграцій.
- `SKIP LOCKED` — через `$queryRaw` (ADR-001, А3).
- Типи атрибутів: `@db.Uuid`, `@db.Timestamptz(6)` [S24]; `Json` відображається в PostgreSQL на `jsonb` [S23].

---

## 7. Цільова схема v2

### 7.1. ERD v2 (Mermaid)

Синтаксис перевірено `mermaid.parse` (mermaid 11): тип `er`. Пунктирний зв'язок `ENVIRONMENTS |o..o{ AUDIT_LOG` позначає логічне посилання без FK (E2-07). Атрибут `environment_id` у таблицях даних входить до складених FK (E1-04); на діаграмі зв'язки з `ENVIRONMENTS` для цих таблиць не показано, щоб не дублювати шляхи через батьківські сутності.

```mermaid
erDiagram
  ENVIRONMENTS ||--o{ MEMBERSHIPS : "has"
  USERS ||--o{ MEMBERSHIPS : "belongs"
  ENVIRONMENTS |o--o{ API_KEYS : "issues (NULL = operator key)"
  ENVIRONMENTS ||--o{ EVENT_TYPES : "defines"
  EVENT_TYPES ||--|{ EVENT_TYPE_VERSIONS : "versioned by"
  ENVIRONMENTS ||--o{ ENDPOINTS : "owns"
  ENDPOINTS ||--|| ENDPOINT_STATE : "runtime state"
  ENDPOINTS ||--o{ SUBSCRIPTIONS : "has"
  EVENT_TYPES ||--o{ SUBSCRIPTIONS : "used by"
  ENDPOINTS ||--|{ SIGNING_SECRETS : "signs with"
  EVENT_TYPE_VERSIONS ||--o{ EVENTS : "validates"
  EVENTS ||--o| OUTBOX : "pending publication"
  EVENTS ||--o| IDEMPOTENCY_KEYS : "deduplicated by"
  EVENTS ||--o{ DELIVERY_TASKS : "fans out to"
  ENDPOINTS ||--o{ DELIVERY_TASKS : "receives"
  DELIVERY_TASKS ||--o{ DELIVERY_ATTEMPTS : "logs"
  ENVIRONMENTS |o..o{ AUDIT_LOG : "logical ref, no FK"

  ENVIRONMENTS {
    uuid id PK "uuidv7"
    text slug UK
    text name
    environment_status status
    integer ingest_rate_per_s "R > 0"
    integer ingest_burst "B >= 1"
    smallint drr_weight "1..1000"
    smallint max_endpoints "<= 100"
    smallint max_subscriptions "<= 1000"
    smallint mgmt_rate_per_s "<= 10"
    bigint routing_config_version
    integer version "optimistic lock"
    timestamptz created_at
    timestamptz updated_at
    timestamptz suspended_at
    timestamptz deleted_at
  }
  USERS {
    uuid id PK
    text oidc_issuer UK "UK with oidc_subject"
    text oidc_subject UK
    text email
    timestamptz created_at
    timestamptz updated_at
    timestamptz deactivated_at
  }
  MEMBERSHIPS {
    uuid environment_id PK, FK
    uuid user_id PK, FK
    membership_role role "env_admin | env_viewer"
    integer version
    timestamptz created_at
    timestamptz updated_at
  }
  API_KEYS {
    uuid id PK
    uuid environment_id FK "NULL for platform_operator"
    api_key_kind kind
    text name
    text key_prefix
    bytea key_hash UK "SHA-256, 32 B"
    api_key_scope_array scopes
    timestamptz expires_at
    timestamptz revoked_at
    uuid created_by FK
    timestamptz created_at
    timestamptz last_used_at
  }
  EVENT_TYPES {
    uuid id PK
    uuid environment_id FK "UK with name"
    text name
    text description
    timestamptz archived_at
    integer version
    timestamptz created_at
    timestamptz updated_at
  }
  EVENT_TYPE_VERSIONS {
    uuid event_type_id PK, FK
    integer schema_version PK
    uuid environment_id FK
    jsonb json_schema "draft 2020-12"
    timestamptz created_at
    timestamptz deprecated_at
  }
  ENDPOINTS {
    uuid id PK
    uuid environment_id FK
    text url "<= 2048, https in prod"
    smallint timeout_s "1..30"
    smallint max_concurrency "1..100"
    integer rate_limit_per_s "NULL = no limit"
    boolean ordered
    endpoint_status status
    timestamptz disabled_at
    endpoint_disable_reason disabled_reason
    integer version
    timestamptz created_at
    timestamptz updated_at
    timestamptz deleted_at
  }
  ENDPOINT_STATE {
    uuid endpoint_id PK, FK
    uuid environment_id FK
    timestamptz parked_at
    park_reason park_reason
    timestamptz resume_at "Half-Open time"
    timestamptz last_attempt_at
    timestamptz last_success_at "FUN-06.3"
    bigint next_ordering_seq "FUN-02.5"
    timestamptz disable_notified_at "FUN-06.4"
    timestamptz updated_at
  }
  SUBSCRIPTIONS {
    uuid id PK
    uuid environment_id FK
    uuid endpoint_id FK
    uuid event_type_id FK
    jsonb filter
    boolean enabled
    integer version
    timestamptz created_at
    timestamptz updated_at
    timestamptz deleted_at
  }
  SIGNING_SECRETS {
    uuid id PK
    uuid environment_id FK
    uuid endpoint_id FK
    bytea ciphertext "AES-256-GCM"
    bytea nonce "12 B"
    bytea wrapped_dek "KEK in OpenBao"
    text kek_key_name
    integer kek_version
    bytea fingerprint
    timestamptz valid_from
    timestamptz valid_until "rotation window"
    timestamptz revoked_at
    timestamptz created_at
  }
  EVENTS {
    uuid id PK "uuidv7"
    uuid environment_id PK, FK
    timestamptz created_at PK "partition key"
    uuid event_type_id FK
    integer schema_version FK
    bytea body_sha256
    text payload "<= 256 KB, NULL after erasure"
    timestamptz erased_at
  }
  IDEMPOTENCY_KEYS {
    uuid environment_id PK
    text idempotency_key PK
    bytea request_sha256
    uuid event_id FK
    timestamptz event_created_at FK
    smallint response_status
    timestamptz created_at
    timestamptz expires_at "created_at + 24 h"
  }
  OUTBOX {
    bigint id PK "identity"
    uuid event_id FK
    uuid environment_id FK
    timestamptz event_created_at FK
    text traceparent "W3C"
    timestamptz created_at
  }
  DELIVERY_TASKS {
    uuid id PK "webhook-id source"
    timestamptz event_created_at PK "partition key"
    uuid event_id FK
    uuid endpoint_id FK
    uuid environment_id FK
    task_state state
    smallint attempt "fencing token, monotonic"
    smallint run "replay number"
    smallint run_attempt "0..8"
    bigint ordering_seq
    timestamptz next_attempt_at
    timestamptz lease_until
    smallint last_status_code
    error_class last_error_class
    dlq_reason dlq_reason
    timestamptz dlq_at
    timestamptz completed_at
    timestamptz created_at
    timestamptz updated_at
  }
  DELIVERY_ATTEMPTS {
    uuid event_id PK, FK
    uuid endpoint_id PK, FK
    timestamptz event_created_at PK, FK "partition key"
    smallint attempt PK
    uuid environment_id FK
    smallint run
    timestamptz started_at
    integer duration_ms
    attempt_outcome outcome
    smallint status_code
    error_class error_class
    bytea response_excerpt "<= 1 KB"
  }
  AUDIT_LOG {
    uuid id PK
    timestamptz created_at PK "partition key"
    uuid environment_id "NULL = platform"
    actor_type actor_type
    text actor_id
    text action
    text object_type
    uuid object_id
    jsonb diff "no secrets"
    text trace_id
  }
```

### 7.2. DDL PostgreSQL 18

Виконано без помилок на PostgreSQL 16.15 із шимом `uuidv7()`. Приклад партицій наведено для однієї доби (місяця для `audit_log`); робочі партиції створює CronJob.

```sql
-- Цільова схема v2 (PostgreSQL 18). Перевірено на PostgreSQL 16.15 із шимом uuidv7().
BEGIN;

-- ===== Types =====
CREATE TYPE environment_status AS ENUM ('active','suspended','deleting');
CREATE TYPE membership_role    AS ENUM ('env_admin','env_viewer');
CREATE TYPE api_key_kind       AS ENUM ('producer','platform_operator');
CREATE TYPE api_key_scope      AS ENUM ('events:write','mgmt:read','mgmt:write','platform:admin');
CREATE TYPE endpoint_status    AS ENUM ('active','disabled');
CREATE TYPE endpoint_disable_reason AS ENUM ('gone_410','no_success_72h','manual');
CREATE TYPE park_reason        AS ENUM ('circuit_open','ordering','kms_unavailable','rate_limit','bulkhead');
CREATE TYPE task_state         AS ENUM ('pending','scheduled','in_flight','parked','succeeded','dlq');
CREATE TYPE dlq_reason         AS ENUM ('max_attempts','permanent_failure','endpoint_disabled');
CREATE TYPE attempt_outcome    AS ENUM ('success','transient','permanent');
CREATE TYPE error_class        AS ENUM ('timeout','connect','tls','dns','ssrf_blocked','response_too_large','http_status');
CREATE TYPE actor_type         AS ENUM ('user','api_key','system');

-- ===== Control plane =====
CREATE TABLE environments (
  id                     uuid PRIMARY KEY DEFAULT uuidv7(),
  slug                   text NOT NULL UNIQUE CHECK (slug ~ '^[a-z0-9][a-z0-9-]{2,62}$'),
  name                   text NOT NULL CHECK (char_length(name) BETWEEN 1 AND 200),
  status                 environment_status NOT NULL DEFAULT 'active',
  ingest_rate_per_s      integer  NOT NULL DEFAULT 100  CHECK (ingest_rate_per_s > 0),
  ingest_burst           integer  NOT NULL DEFAULT 200  CHECK (ingest_burst >= 1),
  drr_weight             smallint NOT NULL DEFAULT 1    CHECK (drr_weight BETWEEN 1 AND 1000),
  max_endpoints          smallint NOT NULL DEFAULT 100  CHECK (max_endpoints BETWEEN 1 AND 100),
  max_subscriptions      smallint NOT NULL DEFAULT 1000 CHECK (max_subscriptions BETWEEN 1 AND 1000),
  mgmt_rate_per_s        smallint NOT NULL DEFAULT 10   CHECK (mgmt_rate_per_s BETWEEN 1 AND 10),
  routing_config_version bigint   NOT NULL DEFAULT 1,
  version                integer  NOT NULL DEFAULT 1,
  created_at             timestamptz NOT NULL DEFAULT now(),
  updated_at             timestamptz NOT NULL DEFAULT now(),
  suspended_at           timestamptz,
  deleted_at             timestamptz,
  CHECK ((status = 'suspended') = (suspended_at IS NOT NULL))
);

CREATE TABLE users (
  id            uuid PRIMARY KEY DEFAULT uuidv7(),
  oidc_issuer   text NOT NULL,
  oidc_subject  text NOT NULL,
  email         text NOT NULL CHECK (email = lower(email) AND char_length(email) <= 320),
  display_name  text,
  created_at    timestamptz NOT NULL DEFAULT now(),
  updated_at    timestamptz NOT NULL DEFAULT now(),
  deactivated_at timestamptz,
  UNIQUE (oidc_issuer, oidc_subject)
);

CREATE TABLE memberships (
  environment_id uuid NOT NULL REFERENCES environments(id) ON DELETE CASCADE,
  user_id        uuid NOT NULL REFERENCES users(id) ON DELETE CASCADE,
  role           membership_role NOT NULL,
  version        integer NOT NULL DEFAULT 1,
  created_at     timestamptz NOT NULL DEFAULT now(),
  updated_at     timestamptz NOT NULL DEFAULT now(),
  PRIMARY KEY (environment_id, user_id)
);
CREATE INDEX ix_memberships_user ON memberships (user_id);

CREATE TABLE api_keys (
  id             uuid PRIMARY KEY DEFAULT uuidv7(),
  environment_id uuid REFERENCES environments(id) ON DELETE CASCADE,
  kind           api_key_kind NOT NULL,
  name           text NOT NULL CHECK (char_length(name) BETWEEN 1 AND 100),
  key_prefix     text NOT NULL CHECK (char_length(key_prefix) BETWEEN 8 AND 16),
  key_hash       bytea NOT NULL UNIQUE CHECK (octet_length(key_hash) = 32),
  scopes         api_key_scope[] NOT NULL CHECK (cardinality(scopes) >= 1),
  expires_at     timestamptz,
  revoked_at     timestamptz,
  created_by     uuid REFERENCES users(id) ON DELETE SET NULL,
  created_at     timestamptz NOT NULL DEFAULT now(),
  last_used_at   timestamptz,
  CHECK ((kind = 'platform_operator') = (environment_id IS NULL)),
  CHECK ((kind = 'platform_operator') = ('platform:admin' = ANY (scopes))),
  CHECK (expires_at IS NULL OR expires_at > created_at)
);
CREATE INDEX ix_api_keys_env ON api_keys (environment_id) WHERE revoked_at IS NULL;

CREATE TABLE event_types (
  id             uuid PRIMARY KEY DEFAULT uuidv7(),
  environment_id uuid NOT NULL REFERENCES environments(id) ON DELETE CASCADE,
  name           text NOT NULL CHECK (name ~ '^[a-z0-9][a-z0-9_.-]{0,99}$'),
  description    text CHECK (char_length(description) <= 1000),
  archived_at    timestamptz,
  version        integer NOT NULL DEFAULT 1,
  created_at     timestamptz NOT NULL DEFAULT now(),
  updated_at     timestamptz NOT NULL DEFAULT now(),
  UNIQUE (environment_id, name),
  UNIQUE (id, environment_id)
);

CREATE TABLE event_type_versions (
  environment_id uuid NOT NULL,
  event_type_id  uuid NOT NULL,
  schema_version integer NOT NULL CHECK (schema_version >= 1),
  json_schema    jsonb NOT NULL CHECK (jsonb_typeof(json_schema) = 'object'),
  created_by     uuid REFERENCES users(id) ON DELETE SET NULL,
  created_at     timestamptz NOT NULL DEFAULT now(),
  deprecated_at  timestamptz,
  PRIMARY KEY (event_type_id, schema_version),
  UNIQUE (environment_id, event_type_id, schema_version),
  FOREIGN KEY (event_type_id, environment_id)
    REFERENCES event_types (id, environment_id) ON DELETE CASCADE
);

CREATE TABLE endpoints (
  id               uuid PRIMARY KEY DEFAULT uuidv7(),
  environment_id   uuid NOT NULL REFERENCES environments(id) ON DELETE CASCADE,
  url              text NOT NULL CHECK (char_length(url) <= 2048 AND url ~ '^https?://'),
  description      text CHECK (char_length(description) <= 1000),
  timeout_s        smallint NOT NULL DEFAULT 15 CHECK (timeout_s BETWEEN 1 AND 30),
  max_concurrency  smallint NOT NULL DEFAULT 10 CHECK (max_concurrency BETWEEN 1 AND 100),
  rate_limit_per_s integer CHECK (rate_limit_per_s IS NULL OR rate_limit_per_s > 0),
  ordered          boolean NOT NULL DEFAULT false,
  status           endpoint_status NOT NULL DEFAULT 'active',
  disabled_at      timestamptz,
  disabled_reason  endpoint_disable_reason,
  version          integer NOT NULL DEFAULT 1,
  created_at       timestamptz NOT NULL DEFAULT now(),
  updated_at       timestamptz NOT NULL DEFAULT now(),
  deleted_at       timestamptz,
  UNIQUE (id, environment_id),
  CHECK ((status = 'disabled') = (disabled_at IS NOT NULL AND disabled_reason IS NOT NULL))
);
CREATE INDEX ix_endpoints_env ON endpoints (environment_id) WHERE deleted_at IS NULL;

CREATE TABLE endpoint_state (
  endpoint_id         uuid PRIMARY KEY,
  environment_id      uuid NOT NULL,
  parked_at           timestamptz,
  park_reason         park_reason,
  resume_at           timestamptz,
  last_attempt_at     timestamptz,
  last_success_at     timestamptz,
  next_ordering_seq   bigint NOT NULL DEFAULT 1 CHECK (next_ordering_seq >= 1),
  disable_notified_at timestamptz,
  updated_at          timestamptz NOT NULL DEFAULT now(),
  FOREIGN KEY (endpoint_id, environment_id)
    REFERENCES endpoints (id, environment_id) ON DELETE CASCADE,
  CHECK ((parked_at IS NULL) = (park_reason IS NULL)),
  CHECK (resume_at IS NULL OR parked_at IS NOT NULL)
);
CREATE INDEX ix_endpoint_state_parked ON endpoint_state (resume_at) WHERE parked_at IS NOT NULL;

CREATE TABLE subscriptions (
  id             uuid PRIMARY KEY DEFAULT uuidv7(),
  environment_id uuid NOT NULL,
  endpoint_id    uuid NOT NULL,
  event_type_id  uuid NOT NULL,
  filter         jsonb CHECK (filter IS NULL OR jsonb_typeof(filter) = 'object'),
  enabled        boolean NOT NULL DEFAULT true,
  version        integer NOT NULL DEFAULT 1,
  created_at     timestamptz NOT NULL DEFAULT now(),
  updated_at     timestamptz NOT NULL DEFAULT now(),
  deleted_at     timestamptz,
  FOREIGN KEY (endpoint_id, environment_id)
    REFERENCES endpoints (id, environment_id) ON DELETE CASCADE,
  FOREIGN KEY (event_type_id, environment_id)
    REFERENCES event_types (id, environment_id) ON DELETE RESTRICT
);
CREATE UNIQUE INDEX uq_subscriptions_pair ON subscriptions (endpoint_id, event_type_id)
  WHERE deleted_at IS NULL;
CREATE INDEX ix_subscriptions_routing ON subscriptions (environment_id, event_type_id)
  INCLUDE (endpoint_id) WHERE deleted_at IS NULL AND enabled;
CREATE INDEX ix_subscriptions_event_type ON subscriptions (event_type_id);

CREATE TABLE signing_secrets (
  id             uuid PRIMARY KEY DEFAULT uuidv7(),
  environment_id uuid NOT NULL,
  endpoint_id    uuid NOT NULL,
  ciphertext     bytea NOT NULL CHECK (octet_length(ciphertext) BETWEEN 32 AND 256),
  nonce          bytea NOT NULL CHECK (octet_length(nonce) = 12),
  wrapped_dek    bytea NOT NULL CHECK (octet_length(wrapped_dek) <= 1024),
  kek_key_name   text  NOT NULL,
  kek_version    integer NOT NULL CHECK (kek_version >= 1),
  fingerprint    bytea NOT NULL CHECK (octet_length(fingerprint) = 8),
  valid_from     timestamptz NOT NULL DEFAULT now(),
  valid_until    timestamptz,
  revoked_at     timestamptz,
  created_at     timestamptz NOT NULL DEFAULT now(),
  FOREIGN KEY (endpoint_id, environment_id)
    REFERENCES endpoints (id, environment_id) ON DELETE CASCADE,
  CHECK (valid_until IS NULL OR valid_until > valid_from)
);
CREATE UNIQUE INDEX uq_signing_secrets_primary ON signing_secrets (endpoint_id)
  WHERE valid_until IS NULL AND revoked_at IS NULL;
CREATE INDEX ix_signing_secrets_active ON signing_secrets (endpoint_id, valid_from)
  WHERE revoked_at IS NULL;

-- ===== Data plane (partitioned by day) =====
CREATE TABLE events (
  id             uuid NOT NULL DEFAULT uuidv7(),
  environment_id uuid NOT NULL,
  created_at     timestamptz NOT NULL DEFAULT now(),
  event_type_id  uuid NOT NULL,
  schema_version integer NOT NULL,
  body_sha256    bytea NOT NULL CHECK (octet_length(body_sha256) = 32),
  payload        text CHECK (octet_length(payload) <= 262144),
  erased_at      timestamptz,
  PRIMARY KEY (id, environment_id, created_at),
  FOREIGN KEY (environment_id, event_type_id, schema_version)
    REFERENCES event_type_versions (environment_id, event_type_id, schema_version),
  CHECK ((payload IS NULL) = (erased_at IS NOT NULL))
) PARTITION BY RANGE (created_at);

CREATE TABLE idempotency_keys (
  environment_id   uuid NOT NULL,
  idempotency_key  text NOT NULL CHECK (char_length(idempotency_key) BETWEEN 1 AND 255),
  request_sha256   bytea NOT NULL CHECK (octet_length(request_sha256) = 32),
  event_id         uuid NOT NULL,
  event_created_at timestamptz NOT NULL,
  response_status  smallint NOT NULL DEFAULT 202 CHECK (response_status BETWEEN 200 AND 299),
  created_at       timestamptz NOT NULL DEFAULT now(),
  expires_at       timestamptz NOT NULL,
  PRIMARY KEY (environment_id, idempotency_key),
  FOREIGN KEY (event_id, environment_id, event_created_at)
    REFERENCES events (id, environment_id, created_at) DEFERRABLE INITIALLY DEFERRED,
  CHECK (expires_at > created_at)
);
CREATE INDEX ix_idempotency_keys_expires ON idempotency_keys (expires_at);

CREATE TABLE outbox (
  id               bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  event_id         uuid NOT NULL,
  environment_id   uuid NOT NULL,
  event_created_at timestamptz NOT NULL,
  traceparent      text CHECK (traceparent ~ '^[0-9a-f]{2}-[0-9a-f]{32}-[0-9a-f]{16}-[0-9a-f]{2}$'),
  created_at       timestamptz NOT NULL DEFAULT now(),
  UNIQUE (event_id, environment_id, event_created_at),
  FOREIGN KEY (event_id, environment_id, event_created_at)
    REFERENCES events (id, environment_id, created_at)
) WITH (autovacuum_vacuum_scale_factor = 0.0, autovacuum_vacuum_threshold = 5000);

CREATE TABLE delivery_tasks (
  id               uuid NOT NULL DEFAULT uuidv7(),
  event_created_at timestamptz NOT NULL,
  event_id         uuid NOT NULL,
  endpoint_id      uuid NOT NULL,
  environment_id   uuid NOT NULL,
  state            task_state NOT NULL DEFAULT 'pending',
  attempt          smallint NOT NULL DEFAULT 0 CHECK (attempt >= 0),
  run              smallint NOT NULL DEFAULT 0 CHECK (run >= 0),
  run_attempt      smallint NOT NULL DEFAULT 0 CHECK (run_attempt BETWEEN 0 AND 8),
  ordering_seq     bigint CHECK (ordering_seq >= 1),
  next_attempt_at  timestamptz,
  lease_until      timestamptz,
  last_status_code smallint CHECK (last_status_code BETWEEN 100 AND 599),
  last_error_class error_class,
  dlq_reason       dlq_reason,
  dlq_at           timestamptz,
  completed_at     timestamptz,
  created_at       timestamptz NOT NULL DEFAULT now(),
  updated_at       timestamptz NOT NULL DEFAULT now(),
  PRIMARY KEY (id, event_created_at),
  CONSTRAINT uq_delivery_tasks_route UNIQUE (event_id, endpoint_id, environment_id, event_created_at),
  FOREIGN KEY (event_id, environment_id, event_created_at)
    REFERENCES events (id, environment_id, created_at),
  FOREIGN KEY (endpoint_id, environment_id)
    REFERENCES endpoints (id, environment_id),
  CHECK (run_attempt <= attempt),
  CHECK (state <> 'scheduled' OR next_attempt_at IS NOT NULL),
  CHECK (state <> 'in_flight' OR lease_until IS NOT NULL),
  CHECK ((state = 'dlq') = (dlq_at IS NOT NULL AND dlq_reason IS NOT NULL)),
  CHECK ((state = 'succeeded') = (completed_at IS NOT NULL))
) PARTITION BY RANGE (event_created_at);

CREATE INDEX ix_tasks_due      ON delivery_tasks (environment_id, next_attempt_at, id) WHERE state = 'scheduled';
CREATE INDEX ix_tasks_lease    ON delivery_tasks (environment_id, lease_until)     WHERE state = 'in_flight';
CREATE INDEX ix_tasks_parked   ON delivery_tasks (endpoint_id, ordering_seq, event_created_at) WHERE state = 'parked';
CREATE INDEX ix_tasks_ordered  ON delivery_tasks (endpoint_id, ordering_seq)
  WHERE ordering_seq IS NOT NULL AND state NOT IN ('succeeded','dlq');
CREATE INDEX ix_tasks_dlq      ON delivery_tasks (environment_id, endpoint_id, dlq_at) WHERE state = 'dlq';

CREATE TABLE delivery_attempts (
  event_id         uuid NOT NULL,
  endpoint_id      uuid NOT NULL,
  environment_id   uuid NOT NULL,
  event_created_at timestamptz NOT NULL,
  attempt          smallint NOT NULL CHECK (attempt >= 1),
  run              smallint NOT NULL CHECK (run >= 0),
  started_at       timestamptz NOT NULL,
  duration_ms      integer NOT NULL CHECK (duration_ms BETWEEN 0 AND 60000),
  outcome          attempt_outcome NOT NULL,
  status_code      smallint CHECK (status_code BETWEEN 100 AND 599),
  error_class      error_class,
  response_excerpt bytea CHECK (octet_length(response_excerpt) <= 1024),
  PRIMARY KEY (event_id, endpoint_id, event_created_at, attempt),
  FOREIGN KEY (event_id, endpoint_id, environment_id, event_created_at)
    REFERENCES delivery_tasks (event_id, endpoint_id, environment_id, event_created_at),
  CHECK (status_code IS NOT NULL OR error_class IS NOT NULL),
  CHECK (started_at >= event_created_at)
) PARTITION BY RANGE (event_created_at);
CREATE INDEX ix_attempts_endpoint_time ON delivery_attempts (endpoint_id, started_at DESC);

CREATE TABLE audit_log (
  id             uuid NOT NULL DEFAULT uuidv7(),
  created_at     timestamptz NOT NULL DEFAULT now(),
  environment_id uuid,
  actor_type     actor_type NOT NULL,
  actor_id       text NOT NULL CHECK (char_length(actor_id) <= 255),
  action         text NOT NULL CHECK (action ~ '^[a-z_]+\.[a-z_]+$'),
  object_type    text NOT NULL CHECK (char_length(object_type) <= 64),
  object_id      uuid,
  diff           jsonb CHECK (diff IS NULL OR jsonb_typeof(diff) = 'object'),
  trace_id       text CHECK (trace_id ~ '^[0-9a-f]{32}$'),
  PRIMARY KEY (id, created_at)
) PARTITION BY RANGE (created_at);
CREATE INDEX ix_audit_env_time ON audit_log (environment_id, created_at DESC);
CREATE INDEX ix_audit_object   ON audit_log (object_type, object_id);

-- ===== Partitions (example: one day / one month) =====
CREATE TABLE events_p20261202            PARTITION OF events            FOR VALUES FROM ('2026-12-02') TO ('2026-12-03');
CREATE TABLE delivery_tasks_p20261202    PARTITION OF delivery_tasks    FOR VALUES FROM ('2026-12-02') TO ('2026-12-03') WITH (fillfactor = 90);
CREATE TABLE delivery_attempts_p20261202 PARTITION OF delivery_attempts FOR VALUES FROM ('2026-12-02') TO ('2026-12-03');
CREATE TABLE audit_log_p202612           PARTITION OF audit_log         FOR VALUES FROM ('2026-12-01') TO ('2027-01-01');

-- ===== Views =====
CREATE VIEW v_delivery_attempts AS
SELECT t.id AS task_id, a.event_id, a.endpoint_id, a.environment_id, a.attempt, a.run,
       a.started_at, a.duration_ms, a.outcome, a.status_code, a.error_class, a.response_excerpt
FROM delivery_attempts a
JOIN delivery_tasks t
  ON t.event_id = a.event_id AND t.endpoint_id = a.endpoint_id
 AND t.event_created_at = a.event_created_at;

-- ===== RLS =====
CREATE FUNCTION app_env() RETURNS uuid LANGUAGE sql STABLE
  AS $$ SELECT NULLIF(current_setting('app.environment_id', true), '')::uuid $$;

DO $$
DECLARE t text;
BEGIN
  FOREACH t IN ARRAY ARRAY['memberships','event_types','event_type_versions','endpoints','endpoint_state',
                           'subscriptions','signing_secrets','events','idempotency_keys','outbox',
                           'delivery_tasks','delivery_attempts']
  LOOP
    EXECUTE format('ALTER TABLE %I ENABLE ROW LEVEL SECURITY', t);
    EXECUTE format('ALTER TABLE %I FORCE ROW LEVEL SECURITY', t);
    EXECUTE format('CREATE POLICY env_isolation ON %I USING (environment_id = app_env()) WITH CHECK (environment_id = app_env())', t);
  END LOOP;
END $$;

-- api_keys: RLS без FORCE; автентифікація до вибору середовища — функцією власника схеми
ALTER TABLE api_keys ENABLE ROW LEVEL SECURITY;
CREATE POLICY env_isolation ON api_keys USING (environment_id = app_env()) WITH CHECK (environment_id = app_env());
CREATE FUNCTION resolve_api_key(p_hash bytea)
RETURNS TABLE (key_id uuid, environment_id uuid, scopes api_key_scope[])
LANGUAGE sql STABLE SECURITY DEFINER SET search_path = public AS $$
  SELECT k.id, k.environment_id, k.scopes FROM api_keys k
  WHERE k.key_hash = p_hash AND k.revoked_at IS NULL AND (k.expires_at IS NULL OR k.expires_at > now()) $$;

ALTER TABLE environments ENABLE ROW LEVEL SECURITY;
ALTER TABLE environments FORCE ROW LEVEL SECURITY;
CREATE POLICY env_self ON environments USING (id = app_env());

-- ===== Roles =====
CREATE ROLE webhook_app NOLOGIN;
GRANT SELECT, INSERT, UPDATE, DELETE ON environments, users, memberships, api_keys, event_types,
  event_type_versions, endpoints, endpoint_state, subscriptions, signing_secrets, events,
  idempotency_keys, outbox, delivery_tasks, delivery_attempts TO webhook_app;
GRANT SELECT, INSERT ON audit_log TO webhook_app;
GRANT SELECT ON v_delivery_attempts TO webhook_app;
GRANT EXECUTE ON FUNCTION resolve_api_key(bytea) TO webhook_app;

-- ретранслятор outbox: вибірка за всіма середовищами клієнтів без BYPASSRLS
CREATE ROLE outbox_relay NOLOGIN;
GRANT SELECT, DELETE ON outbox TO outbox_relay;
GRANT SELECT ON events TO outbox_relay;
CREATE POLICY relay_all  ON outbox FOR ALL    TO outbox_relay USING (true);
CREATE POLICY relay_read ON events FOR SELECT TO outbox_relay USING (true);

COMMIT;
```

---

## 8. Джерела

| ID | Джерело | Використано для |
| --- | --- | --- |
| S1 | [PostgreSQL 18 Released (2025-09-25)](https://www.postgresql.org/about/news/postgresql-18-released-3142/) | `uuidv7()`, skip scan у B-tree, віртуальні згенеровані стовпці |
| S2 | [PostgreSQL 18: Table Partitioning](https://www.postgresql.org/docs/18/ddl-partitioning.html) | ключ партиції в PK/UNIQUE, `DETACH PARTITION`, відсікання, кількість партицій |
| S3 | [PostgreSQL 18: Row Security Policies](https://www.postgresql.org/docs/18/ddl-rowsecurity.html) | `FORCE ROW LEVEL SECURITY`, `BYPASSRLS`, default deny, обхід RLS перевірками цілісності |
| S4 | [PostgreSQL 18: Heap-Only Tuples](https://www.postgresql.org/docs/18/storage-hot.html) | умови HOT-оновлення |
| S5 | [PostgreSQL 18: JSON Types](https://www.postgresql.org/docs/18/datatype-json.html) | `json` vs `jsonb`, класи операторів GIN |
| S6 | [PostgreSQL 18: Character Types](https://www.postgresql.org/docs/18/datatype-character.html) | відсутність різниці продуктивності `varchar`/`text` |
| S7 | [PostgreSQL 18: Unique Indexes](https://www.postgresql.org/docs/18/indexes-unique.html) | унікальним може бути лише B-tree |
| S8 | [PostgreSQL Feature Matrix: Foreign key references for partitioned tables](https://www.postgresql.org/about/featurematrix/detail/foreign-key-references-for-partitioned-tables) | FK на партиціоновану таблицю |
| S9 | [MySQL 8.4: CREATE INDEX](https://dev.mysql.com/doc/refman/8.4/en/create-index.html) | функціональні індекси, multi-valued індекси, відсутність `WHERE` в індексі |
| S10 | [MySQL 8.4: CHECK Constraints](https://dev.mysql.com/doc/refman/8.4/en/create-table-check-constraints.html) | виконання CHECK і обмеження виразів |
| S11 | [MySQL 8.4: Restrictions and Limitations on Partitioning](https://dev.mysql.com/doc/refman/8.4/en/partitioning-limitations.html) | несумісність FK і партиціонування InnoDB |
| S12 | [MySQL 8.4: Partitioning Keys, Primary Keys, and Unique Keys](https://dev.mysql.com/doc/refman/8.4/en/partitioning-limitations-partitioning-keys-unique-keys.html) | ключ партиції в кожному унікальному ключі |
| S13 | [MySQL 8.4: Locking Reads](https://dev.mysql.com/doc/refman/8.4/en/innodb-locking-reads.html) | `SKIP LOCKED`, `NOWAIT` |
| S14 | [MySQL 8.4: DATE, DATETIME, and TIMESTAMP Types](https://dev.mysql.com/doc/refman/8.4/en/datetime.html) | діапазон `TIMESTAMP`, перетворення часових поясів |
| S15 | [MySQL 8.4: CREATE VIEW](https://dev.mysql.com/doc/refman/8.4/en/create-view.html) | заборона змінних у поданнях |
| S16 | [MySQL 8.4: String Data Type Syntax](https://dev.mysql.com/doc/refman/8.4/en/string-type-syntax.html) | межі `TEXT`, `MEDIUMTEXT` |
| S17 | [MySQL 8.4: Miscellaneous Functions](https://dev.mysql.com/doc/refman/8.4/en/miscellaneous-functions.html) | `UUID()` версії 1, `UUID_TO_BIN` |
| S18 | [MongoDB 8.0: Limits and Thresholds](https://www.mongodb.com/docs/v8.0/reference/limits/) | 16 MiB, 100 рівнів вкладеності, час життя транзакції 60 с |
| S19 | [MongoDB 8.0: Partial Indexes](https://www.mongodb.com/docs/v8.0/core/index-partial/) | оператори `partialFilterExpression`, частковий унікальний індекс |
| S20 | [MongoDB 8.0: TTL Indexes](https://www.mongodb.com/docs/v8.0/core/index-ttl/) | період 60 с, робота лише на primary, однопольовий індекс |
| S21 | [MongoDB 8.0: Specify Validation With Query Operators](https://www.mongodb.com/docs/v8.0/core/schema-validation/specify-query-expression-rules/) | `$expr` у валідаторі, заборонені оператори |
| S22 | [Prisma ORM 7: Type system](https://www.prisma.io/docs/orm/v7/prisma-client/type-safety/prisma-type-system) | `DateTime` → `timestamp(3)` |
| S23 | [Prisma ORM 7: PostgreSQL connector](https://www.prisma.io/docs/orm/v7/core-concepts/supported-databases/postgresql) | відображення `Json` → `jsonb`, `Bytes` → `bytea` |
| S24 | [Prisma ORM 7: Schema API reference](https://www.prisma.io/docs/orm/v7/reference/prisma-schema-reference) | `@db.Uuid`, `@db.Timestamptz`, MySQL `DATETIME(3)`, `varchar(191)`, `uuid()` у MongoDB |
| S25 | [Prisma ORM 5.18.0: native UUIDv7 support](https://www.prisma.io/changelog/2024-08-08) | `uuid(7)` |
| S26 | [Prisma ORM 7: Indexes](https://www.prisma.io/docs/orm/v7/prisma-schema/data-model/indexes) | частинні індекси (`partialIndexes`, preview), відсутність у MySQL, GIN |
| S27 | [Prisma ORM 7: Database features matrix](https://www.prisma.io/docs/orm/v7/reference/database-features) | CHECK і партиціонування поза Prisma Migrate |
| S28 | [Prisma ORM: Release status](https://prisma.io/docs/orm/release-status) | Prisma 7 без MongoDB; Prisma 8 — release candidate, MongoDB — Early Access |

**Неперевірені твердження [НП]:** кластерний PK InnoDB; індексування NULL в InnoDB і допустимість кількох NULL в UNIQUE MySQL; нормалізація типу `JSON` MySQL; відсутність RLS і FK у MongoDB; збереження порожнього значення параметра сесії після `set_config(…, true)`; семантика `now()` як часу початку транзакції; недоступність скалярних списків Prisma для MySQL; відсутність відкладених FK у MySQL; `binlog_format = ROW` як умова для `SKIP LOCKED`.

---

## 9. Зведення зауважень

### 9.1. Кількість за пунктами і критичністю

| Пункт | К | В | С | Н | Усього |
| --- | --- | --- | --- | --- | --- |
| E1. Нормалізація та консистентність | 0 | 2 | 5 | 0 | 7 |
| E2. Цілісність і зв'язки | 3 | 2 | 5 | 0 | 10 |
| E3. Типи, продуктивність, індекси | 2 | 5 | 6 | 1 | 14 |
| E4. Прогалини | 3 | 6 | 4 | 1 | 14 |
| **Усього** | **8** | **15** | **20** | **2** | **45** |

### 9.2. Перелік зауважень

| ID | К-ть | Зауваження | Основні вимоги |
| --- | --- | --- | --- |
| E1-01 | В | Відсутня сутність користувача; `user_email` як ідентифікатор | SRS-FUN-06.4, SRS-NFR-SEC-12 |
| E1-02 | С | Неатомарне поле `scopes` (1NF) | SRS-NFR-SEC-01 |
| E1-03 | В | Тип і версія схеми в одній сутності; подія без версії | SRS-FUN-01.2–01.3, SRS-FUN-11 |
| E1-04 | С | Реєстр контрольованої денормалізації | SRS-NFR-SEC-11 |
| E1-05 | С | Похідний стан `attempt`, `last_error`, `published` | ADR-001 P1, SRS-NFR-REL-12 |
| E1-06 | С | Стратегія вкладення/посилань для MongoDB | SRS-DC-04 |
| E1-07 | С | Атомарність «подія + outbox» у MongoDB | SRS-FUN-01.6 |
| E2-01 | К | Міжсередовищні посилання в підписках | SRS-NFR-SEC-11 |
| E2-02 | К | `environment_id` завдання без FK | SRS-NFR-SEC-11, SRS-FUN-05.3 |
| E2-03 | К | Відсутні UNIQUE для інваріантів Must | SRS-FUN-01.4, SRS-FUN-02.4 |
| E2-04 | В | Розірваний зв'язок подія — тип | SRS-FUN-01.3, SRS-FUN-11 |
| E2-05 | С | Кардинальність подія — outbox | SRS-NFR-REL-12 |
| E2-06 | В | Ключ оператора; автентифікація під RLS | розділ 2.3, SRS-NFR-SEC-01 |
| E2-07 | С | Політики `ON DELETE` | SRS-FUN-12, SRS-NFR-SEC-10 |
| E2-08 | С | Поля і FK журналу спроб | SRS-FUN-07.1–07.2 |
| E2-09 | С | Порядок вилучення партицій з FK | SRS-NFR-SEC-08 |
| E2-10 | С | Кардинальність і основний секрет | SRS-FUN-06.2 |
| E3-01 | В | UUIDv7 і генерація в застосунку | SRS-NFR-PERF-01, SRS-NFR-MNT-01 |
| E3-02 | В | `timestamptz` | SRS-NFR-PERF-02, SRS-NFR-SEC-04 |
| E3-03 | В | Типи полів спроби | SRS-FUN-07.1, SRS-NFR-SEC-05 |
| E3-04 | К | Секрет у відкритому вигляді | SRS-DC-07, SRS-NFR-SEC-03 |
| E3-05 | С | Тип `key_hash` | SRS-NFR-SEC-01 |
| E3-06 | С | Перелічувані атрибути без домену | ADR-001 |
| E3-07 | С | Числові параметри без діапазонів | SRS-FUN-03.1, SRS-FUN-04.1 |
| E3-08 | С | JSON-атрибути | SRS-FUN-01.1, SRS-RQ-02 |
| E3-09 | К | Набір індексів | SRS-NFR-REL-10, ADR-001 P5–P6 |
| E3-10 | В | Партиціонування і строк зберігання | SRS-NFR-SEC-08 |
| E3-11 | В | Ключ партиції в точкових шляхах ADR-001 | ADR-001 P1–P6 |
| E3-12 | С | HOT-оновлення `delivery_tasks` | SRS-RQ-01–02 |
| E3-13 | С | Outbox як черга | SRS-FUN-02.1, SRS-NFR-PERF-04 |
| E3-14 | Н | Незастосовні типи індексів | — |
| E4-01 | К | `environment_id` і політики RLS | SRS-NFR-SEC-11 |
| E4-02 | К | Атрибути життєвого циклу завдання | ADR-001 P5, SRS-NFR-REL-01 |
| E4-03 | К | Сховище ключів ідемпотентності | SRS-FUN-01.4–01.5 |
| E4-04 | В | `traceparent` в outbox | SRS-FUN-07.4 |
| E4-05 | В | Порядковий номер для `ordered` | SRS-FUN-02.5 |
| E4-06 | В | Лічильник спроб після replay | SRS-FUN-03.5–03.6 |
| E4-07 | В | Стан endpoint-а часу виконання | ADR-001 P7, SRS-FUN-06.3–06.4 |
| E4-08 | В | Ліміти середовища; версія конфігурації | SRS-FUN-12, SRS-NFR-SEC-18, SRS-NFR-PERF-07 |
| E4-09 | В | Журнал аудиту | SRS-NFR-SEC-10, SRS-NFR-SEC-19 |
| E4-10 | С | Часові атрибути | SRS-FUN-07.1 |
| E4-11 | С | М'яке вилучення, архівування, стирання | SRS-FUN-11, SRS-NFR-SEC-09 |
| E4-12 | С | Оптимістичне блокування | SRS-FUN-06.1 |
| E4-13 | С | Ротація секрету і KEK | SRS-FUN-06.2, SRS-NFR-SEC-03 |
| E4-14 | Н | Допоміжні атрибути | SRS-NFR-REL-15 |

### 9.3. Зміни в суміжних артефактах

| Артефакт | Зміна | Підстава |
| --- | --- | --- |
| ADR-001 | Формат елемента індексу розкладу `{task_id}:{n}:{event_created_at_ms}` (P1, P2, P6) | E3-11 |
| ADR-001 | `attempt` монотонний; replay — `run`, `run_attempt` | E4-06 |
| C4 L3 | Порт `IdGenerator` поряд із `Clock · Random` | E3-01 |
| SRS, розділ 4 (SRS-EXP-*) | Протокол кампанії: очищення таблиць даних між прогонами (межа 10 ГБ SRS-NFR-REL-04(б)) | розділ 5 |

---

## 10. Опис сутностей і полів цільової схеми (для розділу 2 кваліфікаційної роботи)

Загальні положення:

- СУБД базової конфігурації — PostgreSQL 18; типи наведено для PostgreSQL, відображення на MySQL 8.4 і MongoDB 8.0 — розділ 6.
- Ідентифікатори — UUIDv7 (RFC 9562), генеруються застосунком через порт `IdGenerator`; `DEFAULT uuidv7()` — для вставок поза застосунком.
- Часові атрибути — `timestamptz`, значення в UTC.
- Атрибут `environment_id` у таблицях, що належать середовищу клієнта, входить до складених FK і предиката RLS `environment_id = app_env()` (SRS-NFR-SEC-11).
- Таблиці поділено на дві групи: таблиці керування (≤ 10⁴ рядків, зміни через API керування) і таблиці даних (≈ 4,32·10⁷ рядків на добу за ПН-1, добові партиції, строк зберігання 30 діб).

### 10.1. `environments` — середовище клієнта

Логічний розділ платформи з власними endpoint-ами, підписками, секретами, типами подій і квотами. Група: керування. Первинний ключ: `id`. RLS: `id = app_env()`. Вимоги: SRS-FUN-05.1–05.3, SRS-FUN-12, SRS-NFR-SEC-18, SRS-NFR-PERF-07.

| Поле | Тип | Обмеження | Опис |
| --- | --- | --- | --- |
| `id` | uuid | PK | Ідентифікатор середовища клієнта |
| `slug` | text | NOT NULL, UNIQUE, `^[a-z0-9][a-z0-9-]{2,62}$` | Стабільне коротке ім'я для URL і журналів |
| `name` | text | NOT NULL, 1–200 символів | Назва для порталу |
| `status` | environment_status | NOT NULL, `active` \| `suspended` \| `deleting` | Стан життєвого циклу (SRS-FUN-12) |
| `ingest_rate_per_s` | integer | NOT NULL, > 0, за замовчуванням 100 | Квота прийому R, подій/с (SRS-FUN-05.1) |
| `ingest_burst` | integer | NOT NULL, ≥ 1, за замовчуванням 200 | Розмір сплеску B (SRS-FUN-05.1) |
| `drr_weight` | smallint | NOT NULL, 1–1000 | Вага DRR (SRS-FUN-05.3) |
| `max_endpoints` | smallint | NOT NULL, 1–100 | Ліміт endpoint-ів (SRS-NFR-SEC-18) |
| `max_subscriptions` | smallint | NOT NULL, 1–1000 | Ліміт підписок (SRS-NFR-SEC-18) |
| `mgmt_rate_per_s` | smallint | NOT NULL, 1–10 | Ліміт частоти API керування (SRS-NFR-SEC-18) |
| `routing_config_version` | bigint | NOT NULL | Версія конфігурації маршрутизації для інвалідації кешу (SRS-NFR-PERF-07) |
| `version` | integer | NOT NULL | Версія рядка для оптимістичного блокування |
| `created_at`, `updated_at` | timestamptz | NOT NULL | Моменти створення і останньої зміни |
| `suspended_at` | timestamptz | NOT NULL ⇔ `status = 'suspended'` | Момент призупинення |
| `deleted_at` | timestamptz | — | Момент м'якого вилучення |

### 10.2. `users` — користувач порталу

Суб'єкт, автентифікований провайдером ідентичності OIDC. Група: керування. PK: `id`; альтернативний ключ: `(oidc_issuer, oidc_subject)`. RLS: не застосовується (глобальна сутність; доступ — через членство). Вимоги: SRS-NFR-SEC-12, SRS-FUN-06.4.

| Поле | Тип | Обмеження | Опис |
| --- | --- | --- | --- |
| `id` | uuid | PK | Ідентифікатор користувача |
| `oidc_issuer` | text | NOT NULL, UNIQUE разом з `oidc_subject` | Значення `iss` токена |
| `oidc_subject` | text | NOT NULL | Значення `sub` токена — незмінний ідентифікатор суб'єкта |
| `email` | text | NOT NULL, нижній регістр, ≤ 320 символів | Адреса для сповіщень (SRS-FUN-06.4) |
| `display_name` | text | — | Ім'я для відображення |
| `created_at`, `updated_at` | timestamptz | NOT NULL | Моменти створення і зміни |
| `deactivated_at` | timestamptz | — | Момент блокування доступу |

### 10.3. `memberships` — членство користувача в середовищі клієнта

Асоціативна сутність зв'язку M:N між `users` і `environments` з роллю RBAC. Група: керування. PK: `(environment_id, user_id)`. RLS: за `environment_id`. Вимоги: розділ 2.3, SRS-FUN-06.4.

| Поле | Тип | Обмеження | Опис |
| --- | --- | --- | --- |
| `environment_id` | uuid | PK, FK → environments, ON DELETE CASCADE | Середовище клієнта |
| `user_id` | uuid | PK, FK → users, ON DELETE CASCADE | Користувач |
| `role` | membership_role | NOT NULL, `env_admin` \| `env_viewer` | Роль у середовищі клієнта |
| `version` | integer | NOT NULL | Версія рядка |
| `created_at`, `updated_at` | timestamptz | NOT NULL | Моменти створення і зміни |

### 10.4. `api_keys` — API-ключ

Облікові дані машинного доступу: ключ виробника подій (належить середовищу клієнта) або ключ оператора платформи (без середовища). Значення ключа не зберігається. Група: керування. PK: `id`; альтернативний ключ: `key_hash`. RLS: за `environment_id` без `FORCE`; автентифікація — функцією `resolve_api_key(bytea)` (`SECURITY DEFINER`). Вимоги: розділ 2.3, SRS-FUN-09, SRS-NFR-SEC-01.

| Поле | Тип | Обмеження | Опис |
| --- | --- | --- | --- |
| `id` | uuid | PK | Ідентифікатор ключа |
| `environment_id` | uuid | FK → environments; NULL ⇔ `kind = 'platform_operator'` | Середовище клієнта ключа виробника |
| `kind` | api_key_kind | NOT NULL, `producer` \| `platform_operator` | Тип ключа |
| `name` | text | NOT NULL, 1–100 символів | Назва ключа |
| `key_prefix` | text | NOT NULL, 8–16 символів | Початок ключа для ідентифікації в порталі |
| `key_hash` | bytea | NOT NULL, UNIQUE, 32 Б | SHA-256 значення ключа (SRS-NFR-SEC-01) |
| `scopes` | api_key_scope[] | NOT NULL, ≥ 1 елемент; `platform:admin` ⇔ ключ оператора | Області дії: `events:write`, `mgmt:read`, `mgmt:write`, `platform:admin` |
| `expires_at` | timestamptz | > `created_at` | Строк дії (SRS-FUN-09) |
| `revoked_at` | timestamptz | — | Момент відкликання; ключ відхиляється ≤ 30 с (SRS-FUN-09) |
| `created_by` | uuid | FK → users, ON DELETE SET NULL | Автор ключа |
| `created_at` | timestamptz | NOT NULL | Момент створення |
| `last_used_at` | timestamptz | — | Останнє використання; оновлюється не частіше 1 раз/хв |

### 10.5. `event_types` — тип події

Зареєстроване значення поля `type` події в межах середовища клієнта. Група: керування. PK: `id`; альтернативні ключі: `(environment_id, name)`, `(id, environment_id)` — ціль складених FK. RLS: за `environment_id`. Вимоги: SRS-FUN-01.3, SRS-FUN-02.3, SRS-FUN-11.

| Поле | Тип | Обмеження | Опис |
| --- | --- | --- | --- |
| `id` | uuid | PK | Ідентифікатор типу |
| `environment_id` | uuid | NOT NULL, FK → environments, ON DELETE CASCADE | Середовище клієнта |
| `name` | text | NOT NULL, `^[a-z0-9][a-z0-9_.-]{0,99}$`; UNIQUE з `environment_id` | Назва типу (наприклад, `invoice.paid`) |
| `description` | text | ≤ 1000 символів | Опис |
| `archived_at` | timestamptz | — | Момент архівування (SRS-FUN-11); нові події архівованого типу відхиляються |
| `version` | integer | NOT NULL | Версія рядка |
| `created_at`, `updated_at` | timestamptz | NOT NULL | Моменти створення і зміни |

### 10.6. `event_type_versions` — версія JSON Schema типу події

Незмінна версія JSON Schema (draft 2020-12), за якою валідується payload. Несумісна зміна створює нову версію. Група: керування. PK: `(event_type_id, schema_version)`; альтернативний ключ: `(environment_id, event_type_id, schema_version)` — ціль FK з `events`. RLS: за `environment_id`. Вимоги: SRS-FUN-01.2, SRS-FUN-11.

| Поле | Тип | Обмеження | Опис |
| --- | --- | --- | --- |
| `environment_id` | uuid | NOT NULL; FK `(event_type_id, environment_id)` → event_types | Середовище клієнта |
| `event_type_id` | uuid | PK, FK → event_types, ON DELETE CASCADE | Тип події |
| `schema_version` | integer | PK, ≥ 1 | Номер версії |
| `json_schema` | jsonb | NOT NULL, JSON-об'єкт | Документ JSON Schema |
| `created_by` | uuid | FK → users, ON DELETE SET NULL | Автор версії |
| `created_at` | timestamptz | NOT NULL | Момент реєстрації |
| `deprecated_at` | timestamptz | — | Момент виведення версії з використання |

### 10.7. `endpoints` — endpoint отримувача

Зареєстрована URL-адреса отримувача з параметрами доставки. Група: керування. PK: `id`; альтернативний ключ: `(id, environment_id)`. RLS: за `environment_id`. Вимоги: SRS-FUN-03.1, SRS-FUN-04.1, SRS-FUN-04.5, SRS-FUN-05.2, SRS-FUN-02.5, SRS-FUN-06.1, SRS-FUN-06.3, SRS-NFR-SEC-02, SRS-NFR-SEC-05.

| Поле | Тип | Обмеження | Опис |
| --- | --- | --- | --- |
| `id` | uuid | PK | Ідентифікатор endpoint-а |
| `environment_id` | uuid | NOT NULL, FK → environments, ON DELETE CASCADE | Середовище клієнта |
| `url` | text | NOT NULL, ≤ 2048 символів, схема `http(s)` | Адреса отримувача; схема `http` у профілі `prod` відхиляється API (SRS-NFR-SEC-02); SSRF-перевірка — під час реєстрації і перед з'єднанням (SRS-NFR-SEC-05) |
| `description` | text | ≤ 1000 символів | Опис |
| `timeout_s` | smallint | NOT NULL, 1–30, за замовчуванням 15 | Тайм-аут HTTP-доставки, с (SRS-FUN-03.1) |
| `max_concurrency` | smallint | NOT NULL, 1–100, за замовчуванням 10 | Ліміт Bulkhead (SRS-FUN-04.1) |
| `rate_limit_per_s` | integer | NULL або > 0 | Ліміт частоти доставки, запитів/с; NULL — без обмеження (SRS-FUN-05.2) |
| `ordered` | boolean | NOT NULL, за замовчуванням false | Ознака упорядкованої доставки (SRS-FUN-02.5) |
| `status` | endpoint_status | NOT NULL, `active` \| `disabled` | Стан конфігурації |
| `disabled_at` | timestamptz | NOT NULL ⇔ `status = 'disabled'` | Момент вимкнення |
| `disabled_reason` | endpoint_disable_reason | NOT NULL ⇔ `status = 'disabled'`; `gone_410` \| `no_success_72h` \| `manual` | Причина вимкнення (SRS-FUN-03.3, SRS-FUN-06.3) |
| `version` | integer | NOT NULL | Версія рядка |
| `created_at`, `updated_at` | timestamptz | NOT NULL | Моменти створення і зміни |
| `deleted_at` | timestamptz | — | Момент м'якого вилучення |

### 10.8. `endpoint_state` — стан endpoint-а часу виконання

Часто змінюваний стан endpoint-а, відокремлений від конфігурації (зв'язок 1:1). Носій даних порту `EndpointState` (L3). Група: керування. PK: `endpoint_id`. RLS: за `environment_id`. Вимоги: ADR-001 P7, SRS-FUN-02.5, SRS-FUN-04.3–04.4, SRS-FUN-06.3–06.4, SRS-NFR-REL-15.

| Поле | Тип | Обмеження | Опис |
| --- | --- | --- | --- |
| `endpoint_id` | uuid | PK; FK `(endpoint_id, environment_id)` → endpoints, ON DELETE CASCADE | Endpoint |
| `environment_id` | uuid | NOT NULL | Середовище клієнта |
| `parked_at` | timestamptz | NULL ⇔ `park_reason` NULL | Момент паркування endpoint-а (P7) |
| `park_reason` | park_reason | `circuit_open` \| `ordering` \| `kms_unavailable` \| `rate_limit` \| `bulkhead` | Причина відкладення класу (б) за ADR-001 |
| `resume_at` | timestamptz | лише за `parked_at` NOT NULL | Плановий момент відновлення (перехід у Half-Open) |
| `last_attempt_at` | timestamptz | — | Момент останньої спроби |
| `last_success_at` | timestamptz | — | Момент останньої успішної спроби (правило 72 год, SRS-FUN-06.3) |
| `next_ordering_seq` | bigint | NOT NULL, ≥ 1 | Наступний порядковий номер завдання для `ordered = true` (SRS-FUN-02.5) |
| `disable_notified_at` | timestamptz | — | Момент надсилання сповіщення про вимкнення (SRS-FUN-06.4) |
| `updated_at` | timestamptz | NOT NULL | Момент останньої зміни |

### 10.9. `subscriptions` — підписка

Правило, що зв'язує тип події та вираз фільтра з endpoint-ом. Група: керування. PK: `id`; частковий унікальний ключ: `(endpoint_id, event_type_id) WHERE deleted_at IS NULL`. RLS: за `environment_id`. Вимоги: SRS-FUN-02.3–02.4, SRS-FUN-06.1, SRS-NFR-SEC-18, SRS-NFR-PERF-07.

| Поле | Тип | Обмеження | Опис |
| --- | --- | --- | --- |
| `id` | uuid | PK | Ідентифікатор підписки |
| `environment_id` | uuid | NOT NULL | Середовище клієнта |
| `endpoint_id` | uuid | NOT NULL; FK `(endpoint_id, environment_id)` → endpoints, ON DELETE CASCADE | Endpoint-одержувач |
| `event_type_id` | uuid | NOT NULL; FK `(event_type_id, environment_id)` → event_types, ON DELETE RESTRICT | Тип події |
| `filter` | jsonb | NULL або JSON-об'єкт | Декларативний предикат фільтра; NULL — без фільтра |
| `enabled` | boolean | NOT NULL | Ознака активності |
| `version` | integer | NOT NULL | Версія рядка |
| `created_at`, `updated_at` | timestamptz | NOT NULL | Моменти створення і зміни |
| `deleted_at` | timestamptz | — | Момент м'якого вилучення |

### 10.10. `signing_secrets` — секрет підпису endpoint-а

Секрет HMAC-SHA256 за Standard Webhooks, збережений за схемою envelope encryption. Група: керування. PK: `id`; частковий унікальний ключ: один основний активний секрет на endpoint. RLS: за `environment_id`. Вимоги: SRS-DC-07, SRS-NFR-SEC-03, SRS-NFR-SEC-04, SRS-FUN-03.2, SRS-FUN-06.2, SRS-NFR-REL-14.

| Поле | Тип | Обмеження | Опис |
| --- | --- | --- | --- |
| `id` | uuid | PK | Ідентифікатор секрету |
| `environment_id` | uuid | NOT NULL | Середовище клієнта |
| `endpoint_id` | uuid | NOT NULL; FK `(endpoint_id, environment_id)` → endpoints, ON DELETE CASCADE | Endpoint |
| `ciphertext` | bytea | NOT NULL, 32–256 Б | Секрет, зашифрований DEK (AES-256-GCM, тег автентифікації в кінці) |
| `nonce` | bytea | NOT NULL, 12 Б | Вектор ініціалізації GCM |
| `wrapped_dek` | bytea | NOT NULL, ≤ 1024 Б | DEK, зашифрований KEK провайдера ключів |
| `kek_key_name` | text | NOT NULL | Ім'я KEK у провайдері ключів |
| `kek_version` | integer | NOT NULL, ≥ 1 | Версія KEK (ротація кожні 90 діб без повторного шифрування) |
| `fingerprint` | bytea | NOT NULL, 8 Б | Відбиток секрету для ідентифікації без розкриття |
| `valid_from` | timestamptz | NOT NULL | Початок дії |
| `valid_until` | timestamptz | > `valid_from`; NULL — основний секрет | Кінець перехідного періоду ротації (SRS-FUN-06.2) |
| `revoked_at` | timestamptz | — | Момент відкликання |
| `created_at` | timestamptz | NOT NULL | Момент створення |

### 10.11. `events` — подія

Прийнята подія системи-постачальника. Група: дані. PK: `(id, environment_id, created_at)`. Партиціонування: `RANGE (created_at)`, 1 доба. RLS: за `environment_id`. Обсяг: 4,32·10⁷ рядків/добу, ≈ 1 171 Б/рядок. Вимоги: SRS-FUN-01.1–01.7, SRS-NFR-PERF-02, SRS-NFR-SEC-08–09, інваріант 8.2.

| Поле | Тип | Обмеження | Опис |
| --- | --- | --- | --- |
| `id` | uuid | PK | Ідентифікатор події (`event_id` відповіді 202) |
| `environment_id` | uuid | PK; FK `(environment_id, event_type_id, schema_version)` → event_type_versions | Середовище клієнта (з облікових даних API-ключа) |
| `created_at` | timestamptz | PK, ключ партиції | Момент прийому; основа `webhook_e2e_delivery_seconds` (SRS-NFR-PERF-02) |
| `event_type_id` | uuid | NOT NULL | Тип події |
| `schema_version` | integer | NOT NULL | Версія JSON Schema, за якою валідовано payload |
| `body_sha256` | bytea | NOT NULL, 32 Б | SHA-256 тіла запиту прийому |
| `payload` | text | ≤ 262 144 Б; NULL ⇔ `erased_at` NOT NULL | Тіло події в незмінному вигляді |
| `erased_at` | timestamptz | — | Момент стирання payload за запитом (SRS-NFR-SEC-09) |

### 10.12. `idempotency_keys` — ключ ідемпотентності

Відображення `(середовище клієнта, Idempotency-Key)` на першу відповідь протягом 24 год. Група: дані (без партиціонування). PK: `(environment_id, idempotency_key)`. RLS: за `environment_id`. Обсяг: до 4,32·10⁷ рядків у вікні. Вимоги: SRS-FUN-01.4–01.6.

| Поле | Тип | Обмеження | Опис |
| --- | --- | --- | --- |
| `environment_id` | uuid | PK | Середовище клієнта |
| `idempotency_key` | text | PK, 1–255 символів | Значення заголовка `Idempotency-Key` |
| `request_sha256` | bytea | NOT NULL, 32 Б | SHA-256 тіла першого запиту (SRS-FUN-01.5) |
| `event_id` | uuid | NOT NULL; FK `(event_id, environment_id, event_created_at)` → events, DEFERRABLE | Подія першої відповіді |
| `event_created_at` | timestamptz | NOT NULL | Ключ партиції події |
| `response_status` | smallint | NOT NULL, 200–299 | Код першої відповіді |
| `created_at` | timestamptz | NOT NULL | Момент захоплення ключа |
| `expires_at` | timestamptz | NOT NULL, > `created_at` | Кінець вікна ідемпотентності (`created_at` + 24 год) |

### 10.13. `outbox` — запис transactional outbox

Запис про подію, що очікує публікації в брокер. Створюється в транзакції прийому, вилучається після підтвердження брокера. Група: дані (без партиціонування). PK: `id`. RLS: за `environment_id`; ретранслятор — роль `outbox_relay` з політикою `USING (true)` і правами `SELECT, DELETE` на `outbox`, `SELECT` на `events`. Обсяг: сотні рядків у стаціонарному режимі. Вимоги: SRS-DC-03, SRS-FUN-01.6, SRS-FUN-02.1–02.2, SRS-FUN-07.4, SRS-NFR-PERF-04, SRS-NFR-REL-12, SRS-NFR-OBS-01.

| Поле | Тип | Обмеження | Опис |
| --- | --- | --- | --- |
| `id` | bigint | PK, IDENTITY | Порядок вибірки ретранслятором |
| `event_id` | uuid | NOT NULL; UNIQUE і FK `(event_id, environment_id, event_created_at)` → events | Подія |
| `environment_id` | uuid | NOT NULL | Середовище клієнта |
| `event_created_at` | timestamptz | NOT NULL | Ключ партиції події |
| `traceparent` | text | формат W3C `traceparent` | Контекст трасування (SRS-FUN-07.4) |
| `created_at` | timestamptz | NOT NULL | Момент створення; основа `outbox_relay_lag_seconds` (SRS-NFR-PERF-04) |

### 10.14. `delivery_tasks` — завдання доставки (включно з DLQ)

Пара (подія, endpoint), що доставляється незалежно від інших пар; джерело істини стану й часу наступної спроби (SRS-NFR-REL-10, ADR-001). Записи в стані `dlq` утворюють DLQ завдань доставки. Група: дані. PK: `(id, event_created_at)`; альтернативний ключ: `(event_id, endpoint_id, environment_id, event_created_at)`. Партиціонування: `RANGE (event_created_at)`, 1 доба, fillfactor 90. RLS: за `environment_id`. Обсяг: 4,32·10⁷ рядків/добу, ≈ 187 Б/рядок. Вимоги: SRS-FUN-02.4–02.5, SRS-FUN-03.4–03.6, SRS-FUN-04.4, SRS-FUN-05.2, SRS-FUN-06.4, SRS-FUN-10, SRS-NFR-REL-01, SRS-NFR-REL-10, ADR-001 P1–P7.

| Поле | Тип | Обмеження | Опис |
| --- | --- | --- | --- |
| `id` | uuid | PK | Ідентифікатор завдання; основа заголовка `webhook-id`, однакового для всіх спроб і replay (SRS-FUN-10, 03.6) |
| `event_created_at` | timestamptz | PK, ключ партиції | Копія `events.created_at` |
| `event_id` | uuid | NOT NULL; FK `(event_id, environment_id, event_created_at)` → events | Подія |
| `endpoint_id` | uuid | NOT NULL; FK `(endpoint_id, environment_id)` → endpoints | Endpoint |
| `environment_id` | uuid | NOT NULL | Середовище клієнта (предикат RLS, DRR) |
| `state` | task_state | NOT NULL; `pending` \| `scheduled` \| `in_flight` \| `parked` \| `succeeded` \| `dlq` | Стан завдання |
| `attempt` | smallint | NOT NULL, ≥ 0 | Кількість виконаних спроб за весь життєвий цикл; fencing-токен P1/P4; не скидається |
| `run` | smallint | NOT NULL, ≥ 0 | Номер replay (0 — первинна доставка) |
| `run_attempt` | smallint | NOT NULL, 0–8, ≤ `attempt` | Кількість спроб у поточному циклі для правила DLQ (SRS-FUN-03.5) |
| `ordering_seq` | bigint | ≥ 1; NULL для `ordered = false` | Порядковий номер у межах endpoint-а (SRS-FUN-02.5) |
| `next_attempt_at` | timestamptz | NOT NULL у стані `scheduled` | Плановий момент наступної спроби (SRS-FUN-03.4) |
| `lease_until` | timestamptz | NOT NULL у стані `in_flight` | Кінець оренди захопленого завдання (P2, P5) |
| `last_status_code` | smallint | 100–599 | HTTP-код останньої спроби |
| `last_error_class` | error_class | — | Клас помилки останньої спроби |
| `dlq_reason` | dlq_reason | NOT NULL ⇔ `state = 'dlq'`; `max_attempts` \| `permanent_failure` \| `endpoint_disabled` | Причина переходу в DLQ |
| `dlq_at` | timestamptz | NOT NULL ⇔ `state = 'dlq'` | Момент переходу в DLQ |
| `completed_at` | timestamptz | NOT NULL ⇔ `state = 'succeeded'` | Момент успішної доставки |
| `created_at`, `updated_at` | timestamptz | NOT NULL | Моменти створення і останнього переходу |

### 10.15. `delivery_attempts` — спроба доставки

Незмінний запис про одну HTTP-спробу доставки завдання. Група: дані. PK: `(event_id, endpoint_id, event_created_at, attempt)`. Партиціонування: `RANGE (event_created_at)`, 1 доба. RLS: за `environment_id`. Обсяг: ≥ 4,32·10⁷ рядків/добу, ≈ 126 Б/рядок (без тіла відповіді). Подання `v_delivery_attempts` додає `task_id`. Вимоги: SRS-FUN-07.1–07.2, SRS-FUN-03.3, SRS-FUN-06.3, SRS-NFR-SEC-05, SRS-NFR-SEC-08.

| Поле | Тип | Обмеження | Опис |
| --- | --- | --- | --- |
| `event_id` | uuid | PK; FK `(event_id, endpoint_id, environment_id, event_created_at)` → delivery_tasks | Подія |
| `endpoint_id` | uuid | PK | Endpoint |
| `environment_id` | uuid | NOT NULL | Середовище клієнта |
| `event_created_at` | timestamptz | PK, ключ партиції | Копія `events.created_at` |
| `attempt` | smallint | PK, ≥ 1 | Номер спроби (наскрізний за весь життєвий цикл завдання) |
| `run` | smallint | NOT NULL, ≥ 0 | Номер replay |
| `started_at` | timestamptz | NOT NULL, ≥ `event_created_at` | Час початку спроби |
| `duration_ms` | integer | NOT NULL, 0–60 000 | Тривалість, мс |
| `outcome` | attempt_outcome | NOT NULL; `success` \| `transient` \| `permanent` | Результат класифікації (SRS-FUN-03.3) |
| `status_code` | smallint | 100–599 | HTTP-код відповіді |
| `error_class` | error_class | `status_code` або `error_class` NOT NULL | Клас помилки: `timeout`, `connect`, `tls`, `dns`, `ssrf_blocked`, `response_too_large`, `http_status` |
| `response_excerpt` | bytea | ≤ 1024 Б | Перші 1 КБ тіла відповіді (SRS-FUN-07.1) |

### 10.16. `audit_log` — журнал аудиту

Незмінний журнал дій користувачів, API-ключів і системних процесів. Група: аудит. PK: `(id, created_at)`. Партиціонування: `RANGE (created_at)`, 1 місяць, строк ≥ 13 місяців. RLS: не застосовується; права ролі застосунку — лише `SELECT`, `INSERT`. Вимоги: SRS-NFR-SEC-10, SRS-NFR-SEC-19, SRS-NFR-REL-15.

| Поле | Тип | Обмеження | Опис |
| --- | --- | --- | --- |
| `id` | uuid | PK | Ідентифікатор запису |
| `created_at` | timestamptz | PK, ключ партиції | Момент дії |
| `environment_id` | uuid | без FK; NULL — дія рівня платформи | Середовище клієнта |
| `actor_type` | actor_type | NOT NULL; `user` \| `api_key` \| `system` | Тип суб'єкта дії |
| `actor_id` | text | NOT NULL, ≤ 255 символів | Ідентифікатор суб'єкта (користувач, ключ, ім'я процесу) |
| `action` | text | NOT NULL, `^[a-z_]+\.[a-z_]+$` | Дія (`endpoint.disable`, `dlq.replay`, `secret.rotate`) |
| `object_type` | text | NOT NULL, ≤ 64 символів | Тип об'єкта дії |
| `object_id` | uuid | — | Ідентифікатор об'єкта дії |
| `diff` | jsonb | JSON-об'єкт; без значень секретів | Різниця змін |
| `trace_id` | text | 32 шістнадцяткові символи | Ідентифікатор траси W3C для розслідування інцидентів |

### 10.17. Подання `v_delivery_attempts`

Подання над `delivery_attempts` і `delivery_tasks`, що надає повний набір полів запису спроби за SRS-FUN-07.1 (`task_id`, `event_id`, `endpoint_id`, номер спроби, час початку, тривалість, HTTP-код або клас помилки, перші 1 КБ тіла відповіді). Використовується маршрутом `GET /v1/endpoints/{id}/attempts` (SRS-FUN-07.2).
