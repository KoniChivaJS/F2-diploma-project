# API Review: контракт OpenAPI 3.1 контейнера «API прийому та керування»

| Атрибут | Значення |
| --- | --- |
| Об'єкт аудиту | `lab6/api/openapi_v1.yaml` (тотожний YAML-блоку в `prompt_task2_api_review.md`, рядки 7–106): 4 шляхи, 4 операції, 2 схеми |
| Стиль контракту | OpenAPI 3.1.0, YAML; REST/JSON; версія в шляху `/v1` |
| Споживачі | система-постачальник подій (API-ключ, роль `producer`); портал адміністрування Next.js у режимі BFF (Bearer JWT OIDC); оператор платформи (API-ключ, внутрішній Service) |
| Базис перевірки | SRS v1.0 (`lab5/pr_fix/docs/srs.md`); ERD v2 і специфікація таблиць (`lab6/2_design_24.md`); C4 L2 (`lab5/pr_fix/docs/2_design.md`) |
| Дата | 2026-12-02 |

## 0. Методика і умовні позначення

### 0.1. Шкала критичності

| Позначка | Критерій |
| --- | --- |
| **К** — критична | Документ невалідний за специфікацією OpenAPI 3.1; контракт суперечить вимозі рівня Must, яка явно фіксує код стану, заголовок або поле; відсутній захист за SRS-NFR-SEC-01 / SEC-11; операція Must відсутня |
| **В** — висока | Порушення вимоги Should або NFR; перевірка за SRS-NFR-MNT-02 (Schemathesis) дає невідповідність схемі; невідповідність типів ERD v2 |
| **С** — середня | Якість контракту, супроводжуваність, захисні обмеження (defense in depth) |
| **Н** — низька | Рекомендація без впливу на вимоги |

### 0.2. Нумерація рядків

Посилання «рядок N» — номер рядка у `openapi_v1.yaml` (рядок 1 = `openapi: 3.1.0`). У файлі промпту той самий рядок має номер N + 6.

### 0.3. Інструментальна перевірка вихідного контракту

Структурний розбір YAML (PyYAML, перевірка дублікатів ключів і кратності відступів 2): 0 дублікатів ключів, 0 рядків із непарним відступом, 0 символів табуляції. Синтаксичних помилок YAML немає; помилки — на рівні моделі OpenAPI.

**openapi-spec-validator 0.9.0** (`pip install openapi-spec-validator --break-system-packages`), повний перелік через `OpenAPIV31SpecValidator.iter_errors()`:

```text
$ openapi-spec-validator openapi_v1.yaml
openapi_v1.yaml: Validation Error: 'required' is a required property

Failed validating 'required' in schema['properties']['paths']['patternProperties']['^/']['else']['properties']['get']['properties']['parameters']['items']['else']['dependentSchemas']['schema']['allOf'][1]['then']:
    {'properties': {'name': {'pattern': '[^/#?]+$'},
                    'style': {'default': 'simple',
                              'enum': ['matrix', 'label', 'simple']},
                    'required': {'const': True}},
     'required': ['required']}

On instance['paths']['/v1/endpoints/{id}/attempts']['get']['parameters'][0]:
    {'name': 'id', 'in': 'path', 'schema': {'type': 'string'}}
exit=1

iter_errors(): errors: 1
- 'required' is a required property @ ['paths', '/v1/endpoints/{id}/attempts', 'get', 'parameters', 0]
```

**@redocly/cli 2.86.0** (`npx redocly lint openapi_v1.yaml --extends=recommended`):

```text
openapi_v1.yaml:
  1:1   error    no-empty-servers        Servers must be present.
  7:5   error    security-defined        Every operation should have security defined on it or on the root level.
  30:5  error    security-defined        Every operation should have security defined on it or on the root level.
  45:5  error    security-defined        Every operation should have security defined on it or on the root level.
  62:5  error    security-defined        Every operation should have security defined on it or on the root level.
  2:1   warning  info-license            Info object should contain `license` field.
  7:5   warning  operation-operationId   Operation object should contain `operationId` field.
  19:7  warning  operation-4xx-response  Operation must have at least one `4XX` response.
  30:5  warning  operation-operationId   Operation object should contain `operationId` field.
  37:7  warning  operation-4xx-response  Operation must have at least one `4XX` response.
  45:5  warning  operation-operationId   Operation object should contain `operationId` field.
  52:7  warning  operation-4xx-response  Operation must have at least one `4XX` response.
  62:5  warning  operation-operationId   Operation object should contain `operationId` field.
  70:7  warning  operation-4xx-response  Operation must have at least one `4XX` response.

❌ Validation failed with 5 errors and 9 warnings.
```

Набір правил `all` додатково: `operation-description` ×4, `operation-tag-defined` ×4, `parameter-description` ×2, `scalar-property-missing-example` ×12, `info-contact` ×1, `path-segment-plural` ×6 (`v1` ×4 — хибнопозитивне спрацювання для сегмента версії; `dlq` ×1; `replay` ×1).

**Розбіжність інструментів.** Redocly (`recommended`, `recommended-strict`, `all`) не виявляє відсутності `required: true` у параметрі шляху (рядки 48–51); openapi-spec-validator виявляє її за JSON Schema специфікації OAS 3.1. Redocly не виявляє розбіжностей із SRS і ERD v2. Обидва інструменти не замінюють розділів 1–4 звіту.

### 0.4. Перевірка виправлень

Виправлені фрагменти розділів 1–4 зібрано в робочий контракт (30 операцій, 1 вебхук, 45 схем; файл не включено до звіту). Результат:

```text
$ openapi-spec-validator openapi_v2.yaml
openapi_v2.yaml: OK

$ npx redocly lint openapi_v2.yaml --extends=recommended
  767:14  warning  no-server-example.com   Server `url` should not point to example.com or localhost.   # /v1/environments
  830:14  warning  no-server-example.com   Server `url` should not point to example.com or localhost.   # /v1/environments/{environment_id}
  921:7   warning  operation-4xx-response  Operation must have at least one `4XX` response.            # /healthz
  930:7   warning  operation-4xx-response  Operation must have at least one `4XX` response.            # /readyz
Woohoo! Your API description is valid.
You have 4 warnings.
```

Попередження прийнято як винятки: `localhost` — адреса `kubectl port-forward` для операцій оператора (A1-03, A4-05); для проб `/healthz`, `/readyz` відповіді 4xx не передбачено (SRS-NFR-REL-16).

Схеми перевірено на екземплярах (`jsonschema` 4.26.0, Draft 2020-12, `FORMAT_CHECKER`):

| Схема | Екземпляр | Очікування | Результат |
| --- | --- | --- | --- |
| `EventCreate` | `{"type":"invoice.paid","data":{"a":1}}` | приймається | OK |
| `EventCreate` | `type = "Invoice Paid"` | відхиляється (pattern ERD) | ERR pattern |
| `EventCreate` | додаткове поле `environment_id` | відхиляється (SEC-11) | ERR additionalProperties |
| `EndpointCreate` | `timeout_s = 31` | відхиляється (1–30) | ERR maximum |
| `EndpointCreate` | поле `id` у запиті | відхиляється (mass assignment) | ERR additionalProperties |
| `DeliveryAttempt` | `status_code = null`, `error_class = "timeout"` | приймається | OK |
| `DeliveryAttempt` | `status_code = "200"` (рядок, як у v1) | відхиляється | ERR type |
| `SigningSecretValue` | `whsec_` + base64(24 Б) / base64(64 Б) | приймається | OK / OK |
| `SigningSecretValue` | `whsec_` + base64(16 Б) | відхиляється (< 24 Б) | ERR pattern |
| `Idempotency-Key` (pattern) | `"8e03978e-…"` / без лапок / `"a\"b"` | так / ні / ні | True / False / False |

### 0.5. Верифікація фактів про специфікації

Факти про OpenAPI 3.1, RFC 9110, RFC 9457, RFC 6585, RFC 7396, IETF drafts Idempotency-Key і RateLimit, Standard Webhooks, OWASP API Security 2023, @nestjs/swagger і Schemathesis перевірено за джерелами розділу 7 ([S1]–[S15]). Позначка **[НП]** — твердження, не підтверджене джерелом під час аудиту.

### 0.6. Положення контракту без зауважень

| Положення | Підстава |
| --- | --- |
| Версія API в шляху `/v1` | SRS-NFR-MNT-02 |
| Іменники множини `events`, `endpoints`, `attempts`; відсутність дієслів у шляхах CRUD | REST resource naming |
| `POST` для `/v1/events`, `/v1/endpoints`, `/v1/dlq/{task_id}/replay`; `GET` для журналу спроб | неідемпотентні дії / читання; підміни GET/PUT на POST немає |
| Шляхи `/v1/events`, `/v1/endpoints/{id}/attempts`, `/v1/dlq/{task_id}/replay` | збігаються з SRS-FUN-01.1, 07.2, 03.6 |
| Іменування властивостей `snake_case` | узгоджено з ERD v2 |

---

## 1. Валідація синтаксису та структури (A1)

### A1-01 · К · Параметр шляху без `required: true`

**Фрагмент (рядки 47–51).**

```yaml
      parameters:
        - name: id
          in: path
          schema:
            type: string
```

**Проблема.** OpenAPI 3.1.1, Parameter Object: для `in: path` поле `required` «is REQUIRED and its value MUST be `true`» [S1]. Документ невалідний (openapi-spec-validator, розділ 0.3). Генератори коду і Schemathesis можуть відмовитися завантажувати документ або трактувати параметр як необов'язковий. Додатково: ім'я `id` неінформативне поруч із `task_id` (рядок 65) — непослідовне іменування параметрів шляху.

**Виправлення.** Параметр винесено в `components.parameters`; ім'я змінено на `endpoint_id` (на рівні HTTP шлях `/v1/endpoints/{…}/attempts` не змінюється, SRS-FUN-07.2 зберігається).

```yaml
paths:
  /v1/endpoints/{endpoint_id}/attempts:
    parameters:
      - $ref: '#/components/parameters/EndpointId'
components:
  parameters:
    EndpointId:
      name: endpoint_id
      in: path
      required: true
      description: Ідентифікатор endpoint-а
      schema:
        type: string
        format: uuid
```

### A1-02 · В · `requestBody` без `required: true`

**Фрагмент (рядки 9–10, 32–33).**

```yaml
      requestBody:
        content:
          application/json:
```

**Проблема.** Request Body Object, `required`: «Defaults to `false`» [S1]. Контракт дозволяє `POST /v1/events` і `POST /v1/endpoints` без тіла, що суперечить SRS-FUN-01.1 і SRS-FUN-06.1. Перевірка `positive_data_acceptance` / `negative_data_rejection` Schemathesis [S15] генерує запити без тіла як валідні.

**Виправлення.**

```yaml
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/EventCreate'
```

### A1-03 · В · Відсутній `servers`

**Фрагмент.** Ключ `servers` відсутній (Redocly `no-empty-servers`, рядок 1).

**Проблема.** Без `servers` базова URL-адреса за OAS дорівнює `/`; клієнти, згенеровані з контракту, і Schemathesis не мають цільового хоста. Не зафіксовано обмеження SRS-NFR-SEC-02 (лише HTTPS на вході) і розділення маршрутів за C4 L2: прийом і керування — через вхідний контролер; операції `platform_operator` — лише через внутрішній Service (`kubectl port-forward`).

**Виправлення.**

```yaml
servers:
  - url: https://{ingestHost}
    description: Прийом подій і API керування (вхідний контролер, TLS 1.3)
    variables:
      ingestHost:
        default: api.example.com
paths:
  /v1/environments:
    servers:
      - url: http://localhost:{port}
        description: Лише через kubectl port-forward до Service (тунель kubectl — TLS); вхідний контролер маршрут не публікує
        variables:
          port:
            default: '8080'
```

### A1-04 · С · Відсутні `operationId`, `tags`, `description`

**Фрагмент (рядки 7–8, 30–31, 45–46, 62–63).**

```yaml
    post:
      summary: Publish event
```

**Проблема.** Без `operationId` генератори клієнтів (BFF порталу) утворюють імена з шляху; зміна шляху змінює API клієнта. Без `tags` операції не групуються за обмеженими контекстами (SRS-DC-02). Без `description` у контракті відсутні посилання на вимоги SRS.

**Виправлення.**

```yaml
  /v1/events:
    post:
      operationId: publishEvent
      summary: Опублікувати подію
      description: |
        Тіло ≤ 256 КБ (SRS-FUN-01.1). Повтор із тим самим Idempotency-Key і тим самим SHA-256 тіла
        протягом 24 год повертає код і event_id першої відповіді (SRS-FUN-01.4).
      tags: [events]
```

Конвенція `operationId`: `lowerCamelCase`, дієслово + іменник (`publishEvent`, `createEndpoint`, `listEndpointAttempts`, `replayDlqTask`).

### A1-05 · С · Вбудовані анонімні схеми; відсутні `required` і закритість об'єктів

**Фрагмент (рядки 12–18, 24–28, 75–100).**

```yaml
            schema:
              type: object
              properties:
                type:
                  type: string
                data:
                  type: object
```

**Проблема.**

1. Схеми запиту і відповіді `/v1/events` вбудовані в операцію; повторне використання і посилання з тестів неможливі.
2. Жодна схема не має `required`: порожній об'єкт `{}` валідний для всіх тіл запитів і відповідей.
3. У OAS 3.1 Schema Object — надмножина JSON Schema 2020-12, у якій додаткові властивості дозволені за замовчуванням. Будь-яке поле запиту (зокрема `environment_id`) проходить валідацію контракту; перевірка `negative_data_rejection` [S15] не має обмежень для генерації невалідних даних.

**Виправлення.**

```yaml
components:
  schemas:
    EventCreate:
      type: object
      required: [type, data]
      additionalProperties: false
      properties:
        type:
          type: string
          pattern: '^[a-z0-9_.]{1,128}$'
        data:
          type: object
    EventAccepted:
      type: object
      required: [event_id]
      properties:
        event_id:
          type: string
          format: uuid
```

### A1-06 · С · Узгодження з генерацією специфікації з коду (SRS-NFR-MNT-02)

**Фрагмент (рядок 1).**

```yaml
openapi: 3.1.0
```

**Проблема.** SRS-NFR-MNT-02: специфікація OpenAPI 3.1 генерується з коду. `DocumentBuilder` @nestjs/swagger має `setOpenAPIVersion()`; значення за замовчуванням — 3.0.0 (за вторинним джерелом [S13]). Реліз @nestjs/swagger 12.0.0 змінив подання nullable за версією документа: для 3.1.0 ключове слово `nullable` вилучається, типи подаються об'єднанням `type: ['string', 'null']` [S12]. Ручний контракт без процедури звірки з генерованим розходиться з кодом після першої зміни DTO.

**Виправлення.** Ручний контракт — еталон; генерований документ звіряється з ним тестом Jest (порівняння нормалізованих об'єктів `paths` і `components`) у PR.

```ts
const config = new DocumentBuilder()
  .setTitle('Webhook Delivery Platform API')
  .setVersion('1.0.0')
  .setOpenAPIVersion('3.1.0')          // за замовчуванням 3.0.0
  .addBearerAuth({ type: 'http', scheme: 'bearer', bearerFormat: 'JWT' }, 'PortalJwt')
  .addBearerAuth({ type: 'http', scheme: 'bearer', bearerFormat: 'opaque API key' }, 'ApiKey')
  .build();
```

Мінімальна версія `@nestjs/swagger` — 12.0.0 (коректне подання nullable для 3.1).

### A1-07 · Н · Неповний `info`

**Фрагмент (рядки 2–4).**

```yaml
info:
  title: Webhook Delivery Platform API
  version: 1.0.0
```

**Проблема.** Відсутні `summary`, `description`, `license` (Redocly `info-license`). OAS 3.1 додав `info.summary` і `license.identifier` (SPDX), взаємовиключний з `url` [S1]. Поточна редакція специфікації — 3.1.1 (24.10.2024), patch-версія з уточненнями без зміни набору можливостей [S1]; значення `openapi: 3.1.0` допустиме.

**Виправлення.**

```yaml
info:
  title: Webhook Delivery Platform API
  version: 1.0.0
  summary: API прийому подій і керування доставкою вебхуків
  description: |
    Середовище клієнта визначається з облікових даних і не передається в шляху чи тілі (SRS-NFR-SEC-11).
    Помилки — application/problem+json (RFC 9457).
  license:
    name: Proprietary
    identifier: LicenseRef-Proprietary
```

---

## 2. Відповідність RESTful Best Practices (A2)

### A2-01 · К · `POST /v1/events` повертає 200 замість 202

**Фрагмент (рядки 19–21).**

```yaml
      responses:
        '200':
          description: Event accepted
```

**Проблема.** SRS-FUN-01.7 (Must): «202 Accepted з полем `event_id`». RFC 9110 §15.3.3: 202 — «the request has been accepted for processing, but the processing has not been completed» [S3]; доставка виконується асинхронно (outbox → брокер → воркер). Код 200 означає завершену обробку. За SRS-FUN-01.4 повтор з тим самим `Idempotency-Key` також повертає 202.

**Виправлення.**

```yaml
      responses:
        '202':
          description: Подію й запис outbox зафіксовано в одній транзакції (SRS-FUN-01.6–01.7)
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/EventAccepted'
```

### A2-02 · В · `POST /v1/endpoints` повертає 200 без `Location`

**Фрагмент (рядки 37–43).**

```yaml
      responses:
        '200':
          description: Created
```

**Проблема.** Опис «Created» суперечить коду 200. RFC 9110 §15.3.2: створений ресурс ідентифікується заголовком `Location` [S3]. Відсутній `ETag` для подальших умовних змін (A2-06).

**Виправлення.**

```yaml
      responses:
        '201':
          description: Endpoint створено
          headers:
            Location:
              $ref: '#/components/headers/Location'
            ETag:
              $ref: '#/components/headers/ETag'
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/EndpointCreated'
```

### A2-03 · В · Replay: 200 без тіла; іменування дії

**Фрагмент (рядки 61–72).**

```yaml
  /v1/dlq/{task_id}/replay:
    post:
      ...
      responses:
        '200':
          description: Replayed
```

**Проблема.**

1. Replay не доставляє завдання синхронно: завдання переходить у стан `scheduled` (ERD v2 `task_state`), доставку виконує воркер. Код 200 «Replayed» декларує завершення, якого немає; клієнт не отримує ні стану, ні номера циклу `run`.
2. Сегмент `replay` — дієслово в шляху; `dlq` — абревіатура в однині (Redocly `path-segment-plural` для `dlq` і `replay`). Google AIP-136 для нестандартних дій визначає синтаксис `:verb` і `POST` для дій із побічним ефектом [S11]. Шлях зафіксовано SRS-FUN-03.6; зміна шляху вимагає зміни SRS. Рішення: шлях зберігається, дія документується як ресурс-контролер; той самий стиль застосовується до інших дій (`/archive`, `/revoke`) для однорідності.

**Виправлення.**

```yaml
  /v1/dlq/{task_id}/replay:
    parameters:
      - $ref: '#/components/parameters/TaskId'
    post:
      operationId: replayDlqTask
      description: |
        Шлях зафіксовано SRS-FUN-03.6. webhook-id (= task_id) зберігається; webhook-timestamp і підпис
        формуються заново. Завдання переходить у стан scheduled, run збільшується на 1.
      responses:
        '202':
          description: Завдання повернуто до розкладу
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/ReplayAccepted'
components:
  schemas:
    ReplayAccepted:
      type: object
      required: [task_id, state, run, next_attempt_at]
      properties:
        task_id: { type: string, format: uuid }
        state: { type: string, const: scheduled }
        run: { type: integer, minimum: 1 }
        next_attempt_at: { type: string, format: date-time }
```

### A2-04 · К · Неповна ресурсна модель: відсутні операції Must

**Фрагмент.** Шлях `/v1/endpoints` містить лише `post`; шляхи підписок, типів подій, API-ключів, середовищ клієнтів відсутні.

**Проблема.** SRS-FUN-06.1 (Must): створення, зміна і вилучення endpoint-ів **і підписок** через API керування; портал виконує ці дії лише через API. SRS-FUN-11, SRS-FUN-12 (Must), SRS-FUN-09 (Should) операцій не мають. Портал (BFF) не може відобразити перелік endpoint-ів: операції читання відсутні. Повний перелік прогалин — розділ 5.

**Виправлення (структура шляхів).**

```yaml
paths:
  /v1/endpoints:                                 { get: listEndpoints, post: createEndpoint }
  /v1/endpoints/{endpoint_id}:                   { get: getEndpoint, patch: updateEndpoint, delete: deleteEndpoint }
  /v1/endpoints/{endpoint_id}/secrets:           { post: rotateEndpointSecret }
  /v1/endpoints/{endpoint_id}/attempts:          { get: listEndpointAttempts }
  /v1/subscriptions:                             { get: listSubscriptions, post: createSubscription }
  /v1/subscriptions/{subscription_id}:           { get: getSubscription, patch: updateSubscription, delete: deleteSubscription }
  /v1/event-types:                               { get: listEventTypes, post: createEventType }
  /v1/event-types/{event_type_id}/versions:      { post: createEventTypeVersion }
  /v1/event-types/{event_type_id}/archive:       { post: archiveEventType }
  /v1/dlq:                                       { get: listDlqTasks }
  /v1/dlq/{task_id}/replay:                      { post: replayDlqTask }
  /v1/api-keys:                                  { get: listApiKeys, post: createApiKey }
  /v1/api-keys/{api_key_id}/revoke:              { post: revokeApiKey }
  /v1/events/{event_id}:                         { delete: eraseEvent }        # SEC-09, SEC-19
  /v1/environments:                              { get: listEnvironments, post: createEnvironment }
  /v1/environments/{environment_id}:             { get: getEnvironment, patch: updateEnvironment, delete: deleteEnvironment }
```

(Скорочений запис; у контракті кожен ключ — Operation Object.)

### A2-05 · В · Журнал спроб: необмежений масив без пагінації і фільтрів

**Фрагмент (рядки 52–60).**

```yaml
          content:
            application/json:
              schema:
                type: array
                items:
                  $ref: '#/components/schemas/Attempt'
```

**Проблема.**

1. SRS-FUN-07.2: фільтри «за інтервалом часу і результатом» відсутні.
2. За ПН-1 таблиця `delivery_attempts` отримує ≈ 4,3·10⁷ рядків/добу (ERD v2, 2.4.1); відповідь без ліміту — необмежене споживання ресурсів (OWASP API4:2023, на який посилається SRS-NFR-SEC-18).
3. Масив верхнього рівня не розширюється без несумісної зміни: додавання курсора вимагає обгортки, що за SRS-NFR-MNT-02 допустимо лише в новій мажорній версії.
4. Пагінація за зміщенням (`offset`) на таблиці, що зростає, дає пропуски і дублікати; індекс ERD v2 `delivery_attempts (endpoint_id, started_at DESC)` підтримує keyset-пагінацію.

**Виправлення.**

```yaml
  /v1/endpoints/{endpoint_id}/attempts:
    get:
      operationId: listEndpointAttempts
      parameters:
        - name: started_from
          in: query
          description: Початок інтервалу (включно)
          schema: { type: string, format: date-time }
        - name: started_to
          in: query
          description: Кінець інтервалу (виключно)
          schema: { type: string, format: date-time }
        - name: outcome
          in: query
          schema:
            $ref: '#/components/schemas/AttemptOutcome'
        - $ref: '#/components/parameters/Limit'
        - $ref: '#/components/parameters/Cursor'
      responses:
        '200':
          description: Сторінка спроб, started_at DESC
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/DeliveryAttemptPage'
components:
  parameters:
    Limit:
      name: limit
      in: query
      schema: { type: integer, minimum: 1, maximum: 100, default: 50 }
    Cursor:
      name: cursor
      in: query
      description: Непрозорий курсор keyset-пагінації (started_at, task_id, attempt)
      schema: { type: string, maxLength: 512 }
  schemas:
    DeliveryAttemptPage:
      type: object
      required: [items, next_cursor]
      properties:
        items:
          type: array
          maxItems: 100
          items:
            $ref: '#/components/schemas/DeliveryAttempt'
        next_cursor:
          type: [string, 'null']
```

### A2-06 · С · Семантика зміни ресурсів: PATCH + умовні запити

**Фрагмент.** Операції зміни відсутні; схема `Endpoint` (рядки 75–89) не має поля версії.

**Проблема.** ERD v2 містить `version integer` для оптимістичного блокування в `environments`, `endpoints`, `subscriptions` (SRS-FUN-06.1). Без `ETag`/`If-Match` дві паралельні зміни з порталу дають втрачене оновлення. `PUT` вимагає передачі повного подання, включно з полями, якими керує сервер (`status`, `disabled_reason`), тому для часткової зміни застосовується `PATCH` із `application/merge-patch+json` (RFC 7396; `null` вилучає значення [S8]) — це дозволяє зняти ліміт `rate_limit_per_s: null`. RFC 6585: 428 — сервер вимагає умовного запиту, типове застосування — запобігання втраченому оновленню [S4]; RFC 9110 §15.5.13: 412 — умова із заголовків запиту хибна [S3].

**Виправлення.**

```yaml
  /v1/endpoints/{endpoint_id}:
    patch:
      operationId: updateEndpoint
      parameters:
        - $ref: '#/components/parameters/IfMatch'
      requestBody:
        required: true
        content:
          application/merge-patch+json:
            schema:
              $ref: '#/components/schemas/EndpointUpdate'
      responses:
        '200':
          description: Endpoint змінено
          headers:
            ETag:
              $ref: '#/components/headers/ETag'
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/Endpoint'
        '412':
          $ref: '#/components/responses/PreconditionFailed'
        '428':
          $ref: '#/components/responses/PreconditionRequired'
components:
  parameters:
    IfMatch:
      name: If-Match
      in: header
      required: true
      description: ETag ресурсу (поле version); відсутність — 428, розбіжність — 412
      schema: { type: string }
  headers:
    ETag:
      description: Сильний ETag, похідний від поля version
      schema: { type: string }
      example: '"3"'
```

### A2-07 · С · Імена полів без одиниць виміру

**Фрагмент (рядки 82–83, 97–98).**

```yaml
        timeout:
          type: integer
        duration:
          type: integer
```

**Проблема.** Одиниці не визначені; ERD v2 використовує `timeout_s` (секунди, 1–30) і `duration_ms` (мілісекунди, 0–60 000). Розбіжність імен між контрактом і схемою даних вимагає ручного відображення в DTO і створює ризик помилки на три порядки.

**Виправлення.**

```yaml
        timeout_s:
          type: integer
          minimum: 1
          maximum: 30
          default: 15
        duration_ms:
          type: integer
          minimum: 0
          maximum: 60000
```

### A2-08 · С · Вихідний контракт доставки не описано

**Фрагмент.** Ключ `webhooks` відсутній.

**Проблема.** Критичний бізнес-сценарій — доставка підписаного запиту отримувачу (SRS-FUN-03.1–03.3, SRS-NFR-SEC-04; зовнішня сутність «Отримувач» у SRS 2.2). OAS 3.1 визначає поле верхнього рівня `webhooks` — «The incoming webhooks that MAY be received as part of this API» [S1]. Standard Webhooks: заголовки `webhook-id`, `webhook-timestamp` (ціле, секунди Unix), `webhook-signature` (список `v1,<base64>` через пробіл) [S9]. Без опису отримувачі не мають машинозчитуваного контракту заголовків і класифікації кодів відповіді.

**Виправлення.**

```yaml
webhooks:
  deliveredEvent:
    post:
      operationId: receiveWebhook
      security: []
      parameters:
        - name: webhook-id
          in: header
          required: true
          description: Ідентифікатор завдання доставки; однаковий для всіх спроб і replay (SRS-FUN-10)
          schema: { type: string, format: uuid }
        - name: webhook-timestamp
          in: header
          required: true
          description: Unix-час у секундах; допуск ±5 хв (SRS-NFR-SEC-04)
          schema: { type: integer }
        - name: webhook-signature
          in: header
          required: true
          description: Підписи через пробіл; два під час ротації (SRS-FUN-06.2)
          schema:
            type: string
            pattern: '^v1,[A-Za-z0-9+/=]+( v1,[A-Za-z0-9+/=]+)*$'
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/EventCreate'
      responses:
        '2XX':
          description: Успіх (SRS-FUN-03.3)
        '410':
          description: Постійна відмова з вимкненням endpoint-а
        default:
          description: 408, 429, 5xx — тимчасова відмова; 3xx та інші 4xx — постійна
```

### A2-09 · Н · Проби `/healthz`, `/readyz` не відображені

**Фрагмент.** Шляхи відсутні.

**Проблема.** SRS-NFR-SEC-01 виключає `/healthz` і `/readyz` з вимоги автентифікації; без явного `security: []` перевірка «100% маршрутів захищені» (RTM, перебір через `DiscoveryService`) і контракт розходяться. Проби не публікуються через вхідний контролер.

**Виправлення.**

```yaml
  /healthz:
    get:
      operationId: getLiveness
      tags: [probes]
      security: []
      responses:
        '200': { description: Процес живий }
  /readyz:
    get:
      operationId: getReadiness
      tags: [probes]
      security: []
      responses:
        '200': { description: Готовий }
        '503': { description: СУБД або брокер недоступні (≤ 1 с) }
```

---

## 3. Обробка помилок та Edge Cases (A3)

### A3-01 · К · Відсутні відповіді про помилки і схема Problem Details

**Фрагмент.** Кожна операція (рядки 19, 37, 52, 70) містить лише одну успішну відповідь; `components.responses` відсутній.

**Проблема.**

1. SRS-NFR-MNT-02: помилки — `application/problem+json`; SRS-FUN-01.2: 422 з тілом RFC 9457 і переліком порушень.
2. RFC 9457 заміщує RFC 7807; члени `type`, `title`, `status`, `detail`, `instance`; за відсутності `type` значення — `about:blank`; `status` — дорадчий, але генератор MUST використовувати той самий код у HTTP-відповіді; розширення дозволені, приклад валідаційних помилок — масив `errors` з `detail` і `pointer` [S2].
3. Перевірка `status_code_conformance` Schemathesis вважає код документованим, якщо він наведений в операції **або визначено `default`** [S15]. Лише `default` маскує недокументовані коди; потрібні явні коди + `default`.

**Виправлення.**

```yaml
components:
  schemas:
    Problem:
      type: object
      description: RFC 9457 Problem Details
      required: [type, title, status]
      properties:
        type: { type: string, format: uri-reference, default: about:blank }
        title: { type: string }
        status: { type: integer, minimum: 400, maximum: 599 }
        detail: { type: string }
        instance: { type: string, format: uri-reference }
        trace_id:
          type: string
          pattern: '^[0-9a-f]{32}$'          # зв'язок з логами (SRS-NFR-SEC-13)
    ValidationProblem:
      allOf:
        - $ref: '#/components/schemas/Problem'
        - type: object
          properties:
            errors:
              type: array
              maxItems: 100
              items:
                type: object
                required: [pointer, detail]
                properties:
                  pointer: { type: string, description: 'JSON Pointer у формі фрагмента, напр. "#/data/amount"' }
                  detail: { type: string }
  responses:
    Unauthorized:
      description: Облікові дані відсутні або недійсні (SRS-NFR-SEC-01)
      headers:
        WWW-Authenticate:
          $ref: '#/components/headers/WWWAuthenticate'
      content:
        application/problem+json:
          schema:
            $ref: '#/components/schemas/Problem'
    UnprocessableContent:
      description: Порушення схеми або бізнес-правила
      content:
        application/problem+json:
          schema:
            $ref: '#/components/schemas/ValidationProblem'
    TooManyRequests:
      description: Перевищено квоту (SRS-FUN-05.1, SRS-NFR-SEC-18)
      headers:
        Retry-After:
          $ref: '#/components/headers/RetryAfter'
      content:
        application/problem+json:
          schema:
            $ref: '#/components/schemas/Problem'
    Error:
      description: Непередбачена помилка
      content:
        application/problem+json:
          schema:
            $ref: '#/components/schemas/Problem'
    # аналогічно: BadRequest, Forbidden, NotFound, Conflict, PreconditionFailed, PreconditionRequired,
    # ContentTooLarge, UnsupportedMediaType, ServiceUnavailable (+ Retry-After)
  headers:
    RetryAfter:
      description: Затримка в секундах, ціле ≥ 1 (SRS-FUN-05.1)
      schema: { type: integer, minimum: 1 }
    WWWAuthenticate:
      description: Виклик автентифікації (RFC 9110, 15.5.2)
      schema: { type: string }
      example: Bearer realm="whp"
```

Каталог типів проблем (`type`, база URI — домен API; `example.com` — заповнювач):

| `type` (суфікс `/problems/…`) | Код | Умова | Вимога |
| --- | --- | --- | --- |
| `invalid-json` | 400 | тіло не є JSON | SRS-FUN-01.1 |
| `invalid-idempotency-key` | 400 | заголовок не є sf-string або > 255 | SRS-FUN-01.4, [S5] |
| `invalid-query` | 400 | `started_from ≥ started_to`, `limit` > 100, недійсний курсор | SRS-FUN-07.2 |
| `about:blank` | 401 | облікові дані відсутні або недійсні | SRS-NFR-SEC-01 |
| `insufficient-scope` | 403 | scope ключа / роль не дозволяє операцію | SRS-NFR-SEC-01 |
| `about:blank` | 404 | об'єкт відсутній або належить іншому середовищу клієнта | SRS-NFR-SEC-11 |
| `idempotency-key-in-progress` | 409 | обробку запиту з ключем не завершено | SRS-FUN-01.5, [S5] |
| `task-not-in-dlq` | 409 | replay завдання не в стані `dlq` | SRS-FUN-03.6 |
| `endpoint-disabled` | 409 | replay на endpoint у стані `disabled` | SRS-FUN-06.4 |
| `etag-mismatch` | 412 | `If-Match` ≠ поточний ETag | ERD v2 `version` |
| `content-too-large` | 413 | тіло > 256 КБ | SRS-FUN-01.1 |
| `unsupported-media-type` | 415 | `Content-Type` ≠ `application/json` | SRS-FUN-01.1 |
| `schema-violation` | 422 | payload не відповідає JSON Schema типу; `errors[]` | SRS-FUN-01.2 |
| `unknown-event-type` | 422 | тип не зареєстровано або архівовано | SRS-FUN-01.3, 11 |
| `idempotency-key-reused` | 422 | ключ використано з іншим SHA-256 тіла | SRS-FUN-01.5, [S5] |
| `endpoint-url-forbidden` | 422 | SSRF-фільтр або `http` у профілі `prod` | SRS-FUN-04.5, SRS-NFR-SEC-02, 05 |
| `limit-exceeded` | 422 | > 100 endpoint-ів / > 1000 підписок | SRS-NFR-SEC-18 |
| `if-match-required` | 428 | відсутній `If-Match` | RFC 6585 [S4] |
| `rate-limited` | 429 | Token Bucket прийому або > 10 запитів/с до API керування | SRS-FUN-05.1, SRS-NFR-SEC-18 |
| `unavailable` | 503 | транзакцію не зафіксовано, СУБД недоступна | SRS-FUN-01.6, SRS-NFR-REL-11 |

### A3-02 · К · `POST /v1/events`: матриця негативних сценаріїв Must

**Фрагмент (рядки 19–28).** Лише `'200'`.

**Проблема.** SRS явно фіксує коди для прийому (усі Must): 413 (FUN-01.1), 422 (FUN-01.2, 01.3, 01.5), 409 (FUN-01.5), 503 + `Retry-After` (FUN-01.6, REL-11), 429 + цілочисельний `Retry-After` ≥ 1 (FUN-05.1), 401/403 (SEC-01). RTM SRS-NFR-MNT-02: Schemathesis — «0 невідповідностей схемі»; кожен із цих кодів без документації — невідповідність. RFC 9110: 413 — «Content Too Large», 415 — формат не підтримується, 422 — «Unprocessable Content» (синтаксис коректний, інструкції не обробляються) [S3]. Відрізнення 400 (невалідний JSON) від 422 (валідний JSON, порушення схеми) відповідає цим визначенням.

**Виправлення.**

```yaml
  /v1/events:
    post:
      operationId: publishEvent
      security:
        - ApiKey: [events:write]
      parameters:
        - $ref: '#/components/parameters/IdempotencyKey'
        - $ref: '#/components/parameters/Traceparent'
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/EventCreate'
      responses:
        '202':
          description: Подію прийнято (SRS-FUN-01.7)
          content:
            application/json:
              schema: { $ref: '#/components/schemas/EventAccepted' }
        '400': { $ref: '#/components/responses/BadRequest' }
        '401': { $ref: '#/components/responses/Unauthorized' }
        '403': { $ref: '#/components/responses/Forbidden' }
        '409': { $ref: '#/components/responses/Conflict' }
        '413': { $ref: '#/components/responses/ContentTooLarge' }
        '415': { $ref: '#/components/responses/UnsupportedMediaType' }
        '422': { $ref: '#/components/responses/UnprocessableContent' }
        '429': { $ref: '#/components/responses/TooManyRequests' }
        '503': { $ref: '#/components/responses/ServiceUnavailable' }
        default: { $ref: '#/components/responses/Error' }
```

### A3-03 · К · Заголовок `Idempotency-Key` не задекларовано

**Фрагмент.** У `POST /v1/events` (рядки 7–28) параметри відсутні.

**Проблема.**

1. SRS-FUN-01.4–01.5 (Must) визначають поведінку за `Idempotency-Key`; контракт заголовка не містить, клієнти постачальника не знають про механізм.
2. draft-ietf-httpapi-idempotency-key-header-09 (21.11.2026, Standards Track, статус «I-D Exists», діє до 25.05.2027) [S5]: поле — Item Structured Header Field, значення «MUST be a String» (sf-string, у подвійних лапках); рекомендовано UUID або подібний випадковий ідентифікатор; ресурс SHOULD визначити і опублікувати політику строку дії ключа; коди: 400 — ключ відсутній для операції, що його вимагає; 409 — повтор під час обробки оригіналу; 422 — ключ повторно використано з іншим payload; тіла — `application/problem+json`. Коди 409/422 SRS-FUN-01.5 збігаються з draft.
3. ERD v2: `idempotency_keys.idempotency_key text ≤ 255`, PK `(environment_id, idempotency_key)`, `expires_at = created_at + 24 год` — обмеження довжини в контракті відсутнє.
4. SRS не фіксує, чи заголовок обов'язковий. Рішення в контракті: необов'язковий (SRS-FUN-01.4 описує поведінку «за наявності ключа»); у разі обов'язковості додається 400 `idempotency-key-missing`.

**Виправлення.**

```yaml
components:
  parameters:
    IdempotencyKey:
      name: Idempotency-Key
      in: header
      required: false
      description: |
        Structured Field String (draft-ietf-httpapi-idempotency-key-header), значення в лапках;
        ≤ 255 символів без лапок; рекомендовано UUID. Вікно 24 год у межах середовища клієнта;
        повтор з тим самим SHA-256 тіла → 202 з event_id першої відповіді (SRS-FUN-01.4);
        інше тіло → 422 idempotency-key-reused; обробка не завершена → 409 (SRS-FUN-01.5).
      schema:
        type: string
        pattern: '^"[ !#-\[\]-~]{1,255}"$'
      example: '"8e03978e-40d5-43e8-bc93-6894a57f9324"'
```

Примітка. Вимога sf-string (лапки) з draft несумісна з клієнтами, що надсилають значення без лапок **[НП]** щодо поширеності; вибір формату фіксується в описі контракту й у SRS-FUN-01.4.

### A3-04 · В · 429 і `Retry-After` в API керування

**Фрагмент.** Операції `/v1/endpoints`, `/v1/endpoints/{id}/attempts`, `/v1/dlq/{task_id}/replay` без 429.

**Проблема.** SRS-NFR-SEC-18 (Should): ≤ 10 запитів/с до API керування на середовище клієнта, перевищення — 429 (RTM: «11-й запит за секунду → 429»). RFC 6585: 429 MAY містити `Retry-After`; спосіб ідентифікації користувача і підрахунку запитів не визначено специфікацією [S4] — тобто ключ лімітування (середовище клієнта з облікових даних) фіксує контракт. SRS-FUN-05.1 обмежує `Retry-After` до цілого ≥ 1 с; RFC 9110 допускає також HTTP-date, тому обмеження формату вказується в схемі заголовка.

**Виправлення.** Відповідь `TooManyRequests` (A3-01) з `Retry-After` додається до всіх операцій API керування:

```yaml
        '429':
          $ref: '#/components/responses/TooManyRequests'
```

### A3-05 · В · Реєстрація і зміна endpoint-а: негативні сценарії

**Фрагмент (рядки 29–43).** Лише `'200'`.

**Проблема.**

1. SRS-FUN-04.5 (Must) / SRS-NFR-SEC-05: SSRF-фільтр під час реєстрації; SRS-NFR-SEC-02: `http` у профілі `prod` → 422. Код для SSRF SRS не фіксує; контракт має визначити 422 `endpoint-url-forbidden`.
2. SRS-NFR-SEC-18: 101-й endpoint → 422 (RTM).
3. Значення поза діапазонами ERD v2 (`timeout_s` 1–30, `max_concurrency` 1–100) → 422 з `errors[]`.
4. Зміна `url` через `PATCH` повторно проходить SSRF-фільтр (SRS-FUN-04.5: «під час реєстрації і перед кожним встановленням з'єднання»).
5. Секрет не повертається в помилці; тіло помилки не містить значення URL, якщо воно містить облікові дані **[НП]** щодо наявності облікових даних у URL отримувачів.

**Виправлення.**

```yaml
  /v1/endpoints:
    post:
      operationId: createEndpoint
      responses:
        '201':
          description: Endpoint створено (Location, ETag — A2-02)
          content:
            application/json:
              schema: { $ref: '#/components/schemas/EndpointCreated' }
        '400': { $ref: '#/components/responses/BadRequest' }
        '401': { $ref: '#/components/responses/Unauthorized' }
        '403': { $ref: '#/components/responses/Forbidden' }
        '415': { $ref: '#/components/responses/UnsupportedMediaType' }
        '422':
          description: endpoint-url-forbidden | limit-exceeded | schema-violation
          content:
            application/problem+json:
              schema:
                $ref: '#/components/schemas/ValidationProblem'
              examples:
                ssrf:
                  value:
                    type: https://api.example.com/problems/endpoint-url-forbidden
                    title: Endpoint URL is not allowed
                    status: 422
                    errors: [{ pointer: '#/url', detail: resolves to a non-globally-reachable address }]
        '429': { $ref: '#/components/responses/TooManyRequests' }
        default: { $ref: '#/components/responses/Error' }
```

### A3-06 · В · Replay: негативні сценарії і конкурентність

**Фрагмент (рядки 61–72).** Лише `'200'`.

**Проблема.**

1. `task_id` не існує або належить іншому середовищу → 404 (SRS-NFR-SEC-11).
2. Завдання не в стані `dlq` (ERD v2 `task_state`: `pending`, `scheduled`, `in_flight`, `parked`, `succeeded`) → 409 `task-not-in-dlq`. Подвійне натискання в порталі: перший запит переводить завдання в `scheduled`, другий отримує 409; повторної постановки немає.
3. Endpoint у стані `disabled`: за SRS-FUN-06.4 нові завдання такого endpoint-а переносяться до DLQ, отже replay повертає завдання до DLQ без спроби → 409 `endpoint-disabled`.
4. Endpoint вилучено (`deleted_at` не NULL) → 404 або 409 **[НП]**: SRS не визначає; рекомендовано 409 `endpoint-deleted`.
5. СУБД недоступна → 503 + `Retry-After` (SRS-NFR-REL-11 для API прийому; поширення на API керування не зафіксоване SRS).

**Виправлення.**

```yaml
      responses:
        '202':
          description: Завдання повернуто до розкладу
          content:
            application/json:
              schema: { $ref: '#/components/schemas/ReplayAccepted' }
        '401': { $ref: '#/components/responses/Unauthorized' }
        '403': { $ref: '#/components/responses/Forbidden' }
        '404': { $ref: '#/components/responses/NotFound' }
        '409':
          description: task-not-in-dlq | endpoint-disabled | endpoint-deleted
          content:
            application/problem+json:
              schema:
                $ref: '#/components/schemas/Problem'
        '429': { $ref: '#/components/responses/TooManyRequests' }
        '503': { $ref: '#/components/responses/ServiceUnavailable' }
        default: { $ref: '#/components/responses/Error' }
```

### A3-07 · В · Журнал спроб: негативні сценарії

**Фрагмент (рядки 44–60).** Лише `'200'`.

**Проблема.** Endpoint іншого середовища → 404 (SRS-NFR-SEC-11); `started_from ≥ started_to`, `limit` поза 1–100, недійсний або підроблений курсор → 400; роль без права перегляду → 403. Курсор кодує позицію keyset і не повинен приймати значення іншого endpoint-а (перевірка підпису або вбудованого `endpoint_id` у курсорі) **[НП]** щодо способу реалізації.

**Виправлення.**

```yaml
      responses:
        '200':
          description: Сторінка спроб
          content:
            application/json:
              schema: { $ref: '#/components/schemas/DeliveryAttemptPage' }
        '400': { $ref: '#/components/responses/BadRequest' }
        '401': { $ref: '#/components/responses/Unauthorized' }
        '403': { $ref: '#/components/responses/Forbidden' }
        '404': { $ref: '#/components/responses/NotFound' }
        '429': { $ref: '#/components/responses/TooManyRequests' }
        default: { $ref: '#/components/responses/Error' }
```

### A3-08 · С · Граничні випадки життєвого циклу, не визначені SRS

**Фрагмент.** Відсутні в контракті і в SRS.

**Проблема і рішення для контракту.**

| Випадок | Рішення | Код |
| --- | --- | --- |
| Подія з архівованим типом (SRS-FUN-11) | трактувати як незареєстрований тип | 422 `unknown-event-type` |
| Подія з `schema_version` у стані `deprecated_at` | приймати; повертати попередження в заголовку не передбачено | 202 |
| Несумісна нова версія схеми (SRS-FUN-11) і постачальник без явної версії | валідувати за версією з поля `schema_version`; за відсутності — остання не застаріла (A4-08) | 202 / 422 |
| `DELETE` endpoint-а з незавершеними завданнями | м'яке вилучення (`deleted_at`); незавершені завдання → DLQ з `dlq_reason = endpoint_disabled` | 204 |
| `PATCH` `ordered: false → true` за наявності незавершених завдань | заборонити зміну `ordered` через PATCH (поле лише під час створення) | 422 |
| Повторне ввімкнення endpoint-а після 410 (`disabled_reason = http_410`) | `PATCH {"status":"active"}` скидає `disabled_reason`, `disabled_at` | 200 |
| Ротація секрету під час незавершеної ротації | заборонити нову ротацію до завершення перехідного періоду | 409 |

### A3-09 · Н · Заголовки RateLimit (IETF draft) — не нормативні

**Фрагмент.** Відсутні.

**Проблема.** draft-ietf-httpapi-ratelimit-headers-12 (20.11.2026, Standards Track, діє до 24.05.2027) визначає поля `RateLimit-Policy`, `RateLimit`, `RateLimit-Partition`; за наявності `Retry-After` він має пріоритет [S6]. Параметри поля `RateLimit` змінено між редакціями: у -10 — `r` (remaining), `t` (reset), приклад `RateLimit: "default";r=50;t=30` [S7]; у -12 — `a` (available), `w`, `pk`, `c`, приклад `RateLimit: default;a=50;w=30` [S6]. Формат нестабільний; SRS вимагає лише `Retry-After`. Старі `X-RateLimit-*` — нестандартні поля [S6].

**Виправлення.** Не включати до контракту v1 як обов'язкові; за потреби — необов'язковий заголовок з посиланням на конкретну редакцію:

```yaml
      headers:
        RateLimit-Policy:
          description: Необов'язковий; draft-ietf-httpapi-ratelimit-headers-12, формат може змінитися
          schema: { type: string }
          example: '"ingest";q=200;w=1'
```

### A3-10 · С · `default`-відповідь і вміст помилок 5xx

**Фрагмент.** `default` відсутній.

**Проблема.** Непередбачені 500 не описані; без схеми помилки NestJS повертає власний формат `{statusCode, message, error}` **[НП]** щодо поточної версії ExceptionFilter за замовчуванням, що не відповідає SRS-NFR-MNT-02. Тіло 5xx не повинно містити стек, SQL і внутрішні ідентифікатори; ідентифікатор траси (`trace_id`) дозволяє зіставлення з логами без розкриття даних (SRS-NFR-SEC-13).

**Виправлення.** `default: { $ref: '#/components/responses/Error' }` у кожній операції (A3-01); глобальний `ExceptionFilter` NestJS формує `application/problem+json`.

---

## 4. Безпека та схеми даних (A4)

### A4-01 · К · Відсутні `securitySchemes` і `security`

**Фрагмент.** `components.securitySchemes` і `security` відсутні (Redocly `security-defined` ×4).

**Проблема.**

1. SRS-NFR-SEC-01 (Must): 100% маршрутів, крім `/healthz`, `/readyz`, повертають 401 без облікових даних і 403 за недостатньої області дії. Контракт декларує всі операції анонімними. Перевірка Schemathesis `ignored_auth` («Verifies authentication is properly enforced») [S15] не має опису механізму.
2. Два механізми за SRS 2.2–2.3 і C4 L2: API-ключ (постачальник, оператор, автоматизація керування) і Bearer JWT OIDC від BFF порталу (SRS-NFR-SEC-12).
3. OAS 3.1: допустимі типи `apiKey`, `http`, `mutualTLS`, `oauth2`, `openIdConnect`; `bearerFormat` — підказка про формат токена [S1]. Для схем, відмінних від `oauth2`/`openIdConnect`, масив у Security Requirement «MAY contain a list of role names which are required for the execution» [S1] — це дозволяє задокументувати RBAC (SRS 2.3) і scopes API-ключів.
4. RFC 9110 §15.5.2: 401 MUST містити `WWW-Authenticate` [S3].

**Виправлення.**

```yaml
security:                                  # за замовчуванням — операції керування
  - PortalJwt: [env_admin]
  - ApiKey: [management:write]
components:
  securitySchemes:
    ApiKey:
      type: http
      scheme: bearer
      bearerFormat: opaque API key
      description: |
        API-ключ середовища клієнта або оператора платформи; ентропія ≥ 128 біт; зберігається SHA-256;
        показується один раз (SRS-NFR-SEC-01). Ролі в Security Requirement — scopes (api_keys.scopes).
    PortalJwt:
      type: http
      scheme: bearer
      bearerFormat: JWT
      description: |
        Access token OIDC, отриманий BFF за Authorization Code + PKCE. Перевірка: iss, aud, exp, nbf;
        alg ∈ {RS256, ES256}; строк дії ≤ 15 хв; розходження годинників ≤ 60 с (SRS-NFR-SEC-12).
        Ролі в Security Requirement — membership_role у середовищі клієнта.
paths:
  /v1/events:
    post:
      security:
        - ApiKey: [events:write]
  /v1/endpoints/{endpoint_id}/attempts:
    get:
      security:
        - PortalJwt: [env_viewer]
        - ApiKey: [management:read]
  /v1/environments:
    post:
      security:
        - ApiKey: [platform_operator]
  /healthz:
    get:
      security: []
```

Обидві схеми використовують заголовок `Authorization: Bearer`; guard NestJS розрізняє їх за форматом (JWT — три сегменти base64url; API-ключ — фіксований префікс).

### A4-02 · К · Секрет підпису читається і записується через `Endpoint`

**Фрагмент (рядки 36, 43, 88–89).**

```yaml
              $ref: '#/components/schemas/Endpoint'   # запит і відповідь
        secret:
          type: string
```

**Проблема.**

1. Одна схема для запиту і відповіді: секрет повертається у відповіді створення і в будь-якій майбутній операції читання. OWASP API3:2023 (Broken Object Property Level Authorization) — розкриття чутливих властивостей і зміна захищених властивостей (mass assignment); запобігання — повертати лише вибрані властивості, дозволяти зміну лише призначених клієнту властивостей, валідувати відповіді за схемою [S10].
2. ERD v2 `signing_secrets`: `ciphertext` (AES-256-GCM), `wrapped_dek`, `kek_key_name`, `kek_version`; значення у відкритому вигляді не зберігається (SRS-NFR-SEC-03, SRS-DC-07). Повернення секрету в `GET` вимагає розшифрування в API, що суперечить розподілу прав C4 L2 (API — лише генерація DEK, воркер — розшифрування).
3. Секрет, заданий клієнтом, не гарантує ентропії. Standard Webhooks: симетричний секрет — випадкові 24–64 байти, base64 з префіксом `whsec_` [S9].
4. Ротація секрету (SRS-FUN-06.2, перехідний період 1–168 год, SRS 7.1) не має операції.

**Виправлення.**

```yaml
components:
  schemas:
    SigningSecretValue:
      type: string
      pattern: '^whsec_[A-Za-z0-9+/]{32,86}={0,2}$'
      description: Standard Webhooks, 24–64 випадкових байти в base64; генерується сервером
    EndpointCreated:                         # лише відповідь 201
      allOf:
        - $ref: '#/components/schemas/Endpoint'
        - type: object
          required: [signing_secret]
          properties:
            signing_secret:
              $ref: '#/components/schemas/SigningSecretValue'
    SecretRotation:
      type: object
      additionalProperties: false
      properties:
        transition_period_hours: { type: integer, minimum: 1, maximum: 168, default: 24 }
    SigningSecretCreated:
      type: object
      required: [id, secret, valid_from, previous_valid_until]
      properties:
        id: { type: string, format: uuid }
        secret: { $ref: '#/components/schemas/SigningSecretValue' }
        valid_from: { type: string, format: date-time }
        previous_valid_until: { type: string, format: date-time }
paths:
  /v1/endpoints/{endpoint_id}/secrets:
    post:
      operationId: rotateEndpointSecret
      requestBody:
        required: true
        content:
          application/json:
            schema: { $ref: '#/components/schemas/SecretRotation' }
      responses:
        '201':
          description: Новий секрет; значення повертається один раз
          content:
            application/json:
              schema: { $ref: '#/components/schemas/SigningSecretCreated' }
```

Схема `Endpoint` (відповідь `GET`) поля секрету не містить.

### A4-03 · В · Mass assignment: серверні поля в тілі запиту

**Фрагмент (рядки 36, 78–79).**

```yaml
              $ref: '#/components/schemas/Endpoint'
        id:
          type: string
```

**Проблема.** Клієнт може передати `id` (у ERD v2 — UUIDv7, генерується портом `IdGenerator`), а після розширення схеми — `status`, `disabled_reason`, `version`, `environment_id`. SRS-NFR-SEC-11: ідентифікатор середовища береться з облікових даних. OAS 3.1: `readOnly`/`writeOnly` — анотації; їх перевірка залежить від інструмента [S1], тому розділення на окремі схеми запиту з `additionalProperties: false` надійніше за `readOnly`.

**Виправлення.**

```yaml
    EndpointCreate:
      type: object
      required: [url]
      additionalProperties: false
      properties:
        url: { type: string, format: uri, maxLength: 2048 }
        timeout_s: { type: integer, minimum: 1, maximum: 30, default: 15 }
        max_concurrency: { type: integer, minimum: 1, maximum: 100, default: 10 }
        rate_limit_per_s: { type: [integer, 'null'], minimum: 1, default: null }
        ordered: { type: boolean, default: false }
    EndpointUpdate:
      type: object
      minProperties: 1
      additionalProperties: false
      properties:
        url: { type: string, format: uri, maxLength: 2048 }
        timeout_s: { type: integer, minimum: 1, maximum: 30 }
        max_concurrency: { type: integer, minimum: 1, maximum: 100 }
        rate_limit_per_s: { type: [integer, 'null'], minimum: 1 }
        status: { $ref: '#/components/schemas/EndpointStatus' }   # active | disabled (manual)
```

### A4-04 · К · Ізоляція середовищ клієнтів (SRS-NFR-SEC-11) не задокументована

**Фрагмент.** Відповіді 404 відсутні; спосіб визначення середовища клієнта не описано.

**Проблема.** SRS-NFR-SEC-11 (Must): звернення до об'єкта іншого середовища повертає 404 (OWASP API1:2023, API5:2023). Без явного 404 у кожній операції з ідентифікатором у шляху (`endpoint_id`, `task_id`, `subscription_id`, `event_type_id`, `api_key_id`, `event_id`) реалізація може повертати 403, що розкриває існування об'єкта. Ідентифікатори UUIDv7 містять 48-бітну мітку часу (ERD v2, конвенції) і не є секретом; захист — лише перевірка належності, а не непередбачуваність ідентифікатора.

**Виправлення.**

```yaml
info:
  description: |
    Середовище клієнта визначається з облікових даних (API-ключ — api_keys.environment_id;
    JWT — membership) і не передається в шляху чи тілі (SRS-NFR-SEC-11).
components:
  responses:
    NotFound:
      description: Об'єкт не існує або належить іншому середовищу клієнта (SRS-NFR-SEC-11)
      content:
        application/problem+json:
          schema: { $ref: '#/components/schemas/Problem' }
# у кожній операції з параметром шляху:
        '404': { $ref: '#/components/responses/NotFound' }
```

Схеми запитів не містять `environment_id` (A1-05, A4-03).

### A4-05 · С · Операції оператора платформи не відокремлені

**Фрагмент.** Операції SRS-FUN-12 відсутні.

**Проблема.** SRS 2.3: роль `platform_operator` — API-ключ, доступ лише через внутрішній Service; C4 L2: маршрути оператора не публікуються назовні. Контракт має відокремити ці операції роллю, тегом і `servers` (A1-03), щоб BFF порталу не генерував для них клієнт. ERD v2: ключ оператора — `api_keys.environment_id IS NULL`.

**Виправлення.**

```yaml
tags:
  - name: environments
    description: Операції оператора платформи; доступ лише через внутрішній Service (kubectl port-forward).
paths:
  /v1/environments/{environment_id}:
    patch:
      operationId: updateEnvironment
      tags: [environments]
      security:
        - ApiKey: [platform_operator]
      parameters:
        - $ref: '#/components/parameters/IfMatch'
      requestBody:
        required: true
        content:
          application/merge-patch+json:
            schema: { $ref: '#/components/schemas/EnvironmentUpdate' }
components:
  schemas:
    EnvironmentUpdate:
      type: object
      minProperties: 1
      additionalProperties: false
      properties:
        name: { type: string, minLength: 1, maxLength: 200 }
        status: { type: string, enum: [active, suspended] }   # deleting — лише через DELETE
        ingest_rate_per_s: { type: integer, minimum: 1 }
        ingest_burst: { type: integer, minimum: 1 }
        drr_weight: { type: integer, minimum: 1, maximum: 1000 }
        max_endpoints: { type: integer, minimum: 0, maximum: 100 }
        max_subscriptions: { type: integer, minimum: 0, maximum: 1000 }
```

### A4-06 · В · Схема `Attempt` не відповідає ERD v2 і SRS-FUN-07.1

**Фрагмент (рядки 90–100).**

```yaml
    Attempt:
      type: object
      properties:
        attempt:
          type: integer
        status_code:
          type: string
        duration:
          type: integer
        created_at:
          type: string
```

**Проблема.**

| Поле v1 | Тип v1 | ERD v2 `delivery_attempts` | SRS-FUN-07.1 | Розбіжність |
| --- | --- | --- | --- | --- |
| — | — | `task_id uuid` (PK) | `task_id` | відсутнє |
| — | — | — (через `delivery_tasks.event_id`) | `event_id` | відсутнє |
| — | — | `endpoint_id uuid` | `endpoint_id` | відсутнє |
| `attempt` | integer | `smallint`, PK | номер спроби | діапазон не задано |
| — | — | `run smallint ≥ 0` | — | відсутнє (replay) |
| `created_at` | string | `started_at timestamptz` | час початку | інше ім'я; немає `format: date-time` |
| `duration` | integer | `duration_ms integer 0–60 000` | тривалість | одиниця, діапазон |
| `status_code` | **string** | `smallint 100–599`, NULL | HTTP-код | тип; nullable |
| — | — | `error_class` ENUM, NULL | клас помилки | відсутнє |
| — | — | `outcome` ENUM `success \| transient \| permanent` | — (FUN-03.3) | відсутнє; потрібне для фільтра FUN-07.2 |
| — | — | `response_excerpt bytea ≤ 1024 Б` | перші 1 КБ тіла | відсутнє |

`bytea` може містити не-UTF-8 байти; у JSON подається base64 з анотацією `contentEncoding` (OAS 3.1: `contentMediaType`, `contentEncoding` — анотації без прямої валідації [S1]); довжина base64 для 1024 Б — 1368 символів. Тіло відповіді отримувача може містити персональні дані — доступ лише ролям `env_viewer`/`env_admin` свого середовища клієнта (A4-01).

**Виправлення.**

```yaml
    AttemptOutcome:
      type: string
      enum: [success, transient, permanent]
    ErrorClass:
      type: [string, 'null']
      enum: [timeout, connect, tls, dns, ssrf_blocked, response_too_large, null]
    DeliveryAttempt:
      type: object
      required: [task_id, event_id, endpoint_id, attempt, run, started_at, duration_ms, outcome, status_code, error_class, response_excerpt]
      properties:
        task_id: { type: string, format: uuid }
        event_id: { type: string, format: uuid }
        endpoint_id: { type: string, format: uuid }
        attempt: { type: integer, minimum: 1, maximum: 32767 }
        run: { type: integer, minimum: 0, maximum: 32767 }
        started_at: { type: string, format: date-time }
        duration_ms: { type: integer, minimum: 0, maximum: 60000 }
        outcome: { $ref: '#/components/schemas/AttemptOutcome' }
        status_code: { type: [integer, 'null'], minimum: 100, maximum: 599 }
        error_class: { $ref: '#/components/schemas/ErrorClass' }
        response_excerpt:
          type: [string, 'null']
          contentEncoding: base64
          maxLength: 1368
```

Обмеження «одне з `status_code`, `error_class` NOT NULL» (ERD v2) у JSON Schema виражається `anyOf`; у контракті не додано, бо `response_schema_conformance` перевіряє вже `required` і типи.

### A4-07 · В · Схема `Endpoint` не відповідає ERD v2

**Фрагмент (рядки 75–89).** Див. A4-02, A4-03.

**Проблема.**

| Поле v1 | ERD v2 `endpoints` | Розбіжність |
| --- | --- | --- |
| `id: string` | `uuid` PK | немає `format: uuid` |
| `url: string` | `text ≤ 2048`, `https` у `prod` | немає `format`, `maxLength` |
| `timeout: integer` | `timeout_s smallint 1–30, default 15` | ім'я, діапазон, значення за замовчуванням |
| `max_concurrency: integer` | `smallint 1–100, default 10` | діапазон, значення за замовчуванням |
| — | `rate_limit_per_s integer NULL / > 0` (FUN-05.2) | відсутнє |
| `ordered: boolean` | `boolean NOT NULL` | немає `default` |
| — | `status endpoint_status` `active \| disabled` | відсутнє (FUN-06.3) |
| — | `disabled_reason` `http_410 \| no_success_72h \| manual`, `disabled_at` | відсутнє |
| — | `version integer` | відсутнє (ETag, A2-06) |
| — | `created_at`, `updated_at` | відсутнє |
| `secret: string` | у `signing_secrets`, зашифровано | не повинно бути в `Endpoint` (A4-02) |

**Виправлення.**

```yaml
    EndpointStatus:
      type: string
      enum: [active, disabled]
    DisableReason:
      type: [string, 'null']
      enum: [http_410, no_success_72h, manual, null]
    Endpoint:
      type: object
      required: [id, url, timeout_s, max_concurrency, rate_limit_per_s, ordered, status, disabled_reason, disabled_at, version, created_at, updated_at]
      properties:
        id: { type: string, format: uuid }
        url: { type: string, format: uri, maxLength: 2048 }
        timeout_s: { type: integer, minimum: 1, maximum: 30, default: 15 }
        max_concurrency: { type: integer, minimum: 1, maximum: 100, default: 10 }
        rate_limit_per_s: { type: [integer, 'null'], minimum: 1 }
        ordered: { type: boolean, default: false }
        status: { $ref: '#/components/schemas/EndpointStatus' }
        disabled_reason: { $ref: '#/components/schemas/DisableReason' }
        disabled_at: { type: [string, 'null'], format: date-time }
        version: { type: integer, minimum: 1 }
        created_at: { type: string, format: date-time }
        updated_at: { type: string, format: date-time }
```

### A4-08 · В · Схема події: тип, версія схеми, ідентифікатор

**Фрагмент (рядки 12–18, 27–28).**

```yaml
                type:
                  type: string
                data:
                  type: object
                  ...
                  event_id:
                    type: string
```

**Проблема.**

1. `type` без обмежень; ERD v2 `event_types.name`: `^[a-z0-9_.]{1,128}$`. Standard Webhooks: `type` — ідентифікатор, розділений крапками [S9].
2. `event_id` без `format: uuid` (ERD v2: UUIDv7).
3. SRS-FUN-11: несумісна зміна схеми створює нову версію; SRS-FUN-01.2: валідація за схемою, «зареєстрованою для значення поля `type`». Без вказання версії в запиті публікація нової несумісної версії миттєво ламає постачальників, що надсилають payload за попередньою версією. ERD v2 `events.schema_version` (FK на `event_type_versions`) зберігає версію, за якою подію валідовано, але контракт не дає способу її вказати.
4. Неоднозначність SRS-FUN-01.2: JSON Schema застосовується до `data` чи до всього тіла. ERD v2 `events.payload` зберігає все тіло точно в отриманих байтах і доставляє його отримувачу без змін — контракт має зафіксувати, що схема типу валідує `data`, а обгортка (`type`, `schema_version`, `data`) валідується схемою контракту.

**Виправлення.**

```yaml
    EventCreate:
      type: object
      required: [type, data]
      additionalProperties: false
      properties:
        type:
          type: string
          pattern: '^[a-z0-9_.]{1,128}$'
          description: Назва зареєстрованого неархівованого типу події (event_types.name)
          examples: [invoice.paid]
        schema_version:
          type: integer
          minimum: 1
          description: Версія JSON Schema; за відсутності — остання версія без deprecated_at
        data:
          type: object
          description: Валідується JSON Schema draft 2020-12 зареєстрованої версії типу (SRS-FUN-01.2)
    EventAccepted:
      type: object
      required: [event_id]
      properties:
        event_id: { type: string, format: uuid }
```

Обмеження 256 КБ (SRS-FUN-01.1) засобами JSON Schema не виражається; фіксується в `description` операції і відповіді 413.

### A4-09 · С · Відсутні межі розмірів (OWASP API4:2023)

**Фрагмент.** Жодне поле не має `maxLength`, `maxItems`, `maximum`.

**Проблема.** SRS-NFR-SEC-18 посилається на OWASP API4:2023. Без меж: необмежені рядки в `url`, `type`, назвах; необмежені масиви; необмежений розмір сторінки. ERD v2 задає межі: `url ≤ 2048`, `name 1–200`, `slug ^[a-z0-9-]{3,63}$`, `filter ≤ 4 КБ, глибина ≤ 8`, `idempotency_key ≤ 255`.

**Виправлення.** Межі перенесено в схеми A4-03, A4-05–A4-08 і параметри `Limit`/`Cursor` (A2-05); для `filter`:

```yaml
    SubscriptionCreate:
      type: object
      required: [endpoint_id, event_type_id]
      additionalProperties: false
      properties:
        endpoint_id: { type: string, format: uuid }
        event_type_id: { type: string, format: uuid }
        filter:
          type: [object, 'null']
          default: null
          description: Декларативний предикат; ≤ 4 КБ серіалізованого JSON, глибина ≤ 8 (перевірка в коді → 422)
        enabled: { type: boolean, default: true }
```

### A4-10 · С · Параметри перевірки JWT і заголовок `traceparent` не задокументовані

**Фрагмент.** Відсутні.

**Проблема.** SRS-NFR-SEC-12 визначає алгоритми, обов'язкові claims, строк дії; RTM — відхилення `alg: none`, HS256, простроченого `exp`. Без опису в `securitySchemes` вимоги не видимі розробнику BFF. SRS-FUN-07.4 вимагає передачі W3C Trace Context; заголовок `traceparent` на вході не задекларовано, тому Schemathesis не перевіряє його обробку.

**Виправлення.** Опис `PortalJwt` — A4-01. Параметр:

```yaml
    Traceparent:
      name: traceparent
      in: header
      required: false
      description: W3C Trace Context (SRS-FUN-07.4)
      schema:
        type: string
        pattern: '^[0-9a-f]{2}-[0-9a-f]{32}-[0-9a-f]{16}-[0-9a-f]{2}$'
```

### A4-11 · С · API-ключі: одноразовий показ і домен scopes

**Фрагмент.** Операції SRS-FUN-09 відсутні.

**Проблема.** SRS-NFR-SEC-01: ключ показується одноразово під час створення; зберігається SHA-256. ERD v2 `api_keys.scopes api_key_scope[]` — «`events:write`, `management:*` тощо»: домен ENUM не перелічено повністю, тому ролі Security Requirement (A4-01) не мають джерела істини. Створення ключа API-ключем (а не користувачем порталу) дозволяє ескалацію прав ключа **[НП]** щодо наміру SRS; у виправленні операції ключів доступні лише `PortalJwt: [env_admin]`.

**Виправлення.**

```yaml
    ApiKeyScope:
      type: string
      enum: [events:write, management:read, management:write]
    ApiKeyCreated:
      allOf:
        - $ref: '#/components/schemas/ApiKey'      # name, key_prefix, scopes, expires_at, revoked_at, last_used_at
        - type: object
          required: [key]
          properties:
            key:
              type: string
              minLength: 32
              description: Значення ключа; повертається один раз
paths:
  /v1/api-keys/{api_key_id}/revoke:
    post:
      operationId: revokeApiKey
      description: Відкликаний ключ відхиляється ≤ 30 с (SRS-FUN-09).
      security:
        - PortalJwt: [env_admin]
```

Ключ ролі `platform_operator` у ENUM середовища клієнта не входить; видається поза API (початкове налаштування) — фіксується в ERD v2 і SRS.

### A4-12 · Н · `response_excerpt` і персональні дані отримувачів

**Фрагмент.** Поле відсутнє у v1 (додається A4-06).

**Проблема.** Перші 1 КБ тіла відповіді отримувача можуть містити персональні дані третіх осіб; SRS-NFR-SEC-08 (≤ 30 діб) і SEC-13 (не в логах) застосовні. Контракт не обмежує доступ до поля окремою роллю.

**Виправлення.** Поле доступне лише в `listEndpointAttempts` (ролі `env_viewer`, `env_admin`); у `description` поля — посилання на SRS-NFR-SEC-08:

```yaml
        response_excerpt:
          type: [string, 'null']
          contentEncoding: base64
          maxLength: 1368
          description: Перші 1024 Б тіла відповіді отримувача; строк зберігання ≤ 30 діб (SRS-NFR-SEC-08)
```

---

## 5. Покриття вимог SRS операціями API

Статус: **П** — покрито; **Ч** — частково; **Н** — не покрито.

| Вимога | П | Зміст (стисло) | Операція у v1 | Статус | Операція у виправленому контракті | Зауваження |
| --- | --- | --- | --- | --- | --- | --- |
| SRS-FUN-01.1 | Must | `POST /v1/events`, JSON, ≤ 256 КБ, 413 | `POST /v1/events` | Ч | `publishEvent` + 413, 415 | A1-02, A3-02 |
| SRS-FUN-01.2 | Must | валідація JSON Schema, 422 problem+json | — | Н | `publishEvent` 422 `schema-violation` | A3-01, A4-08 |
| SRS-FUN-01.3 | Must | незареєстрований `type` → 422 | — | Н | 422 `unknown-event-type` | A3-02 |
| SRS-FUN-01.4 | Must | `Idempotency-Key`, 24 год | — | Н | параметр `IdempotencyKey` | A3-03 |
| SRS-FUN-01.5 | Must | 422 / 409 для ключа | — | Н | 422 `idempotency-key-reused`, 409 | A3-03 |
| SRS-FUN-01.6 | Must | 503 + `Retry-After` | — | Н | 503 `ServiceUnavailable` | A3-02 |
| SRS-FUN-01.7 | Must | 202 з `event_id` | 200 | Ч | 202 `EventAccepted` | A2-01 |
| SRS-FUN-03.6 | Must | replay з DLQ | `POST /v1/dlq/{task_id}/replay` | Ч | `replayDlqTask` 202, 404, 409 | A2-03, A3-06 |
| — (SRS 2.3, ERD 2.4.3) | — | перегляд DLQ (`env_admin`: «керування DLQ») | — | Н | `GET /v1/dlq` | неявна вимога; без переліку `task_id` replay недоступний з порталу |
| SRS-FUN-04.5 | Must | SSRF під час реєстрації | — | Н | `createEndpoint`/`updateEndpoint` 422 `endpoint-url-forbidden` | A3-05 |
| SRS-FUN-05.1 | Must | 429 + `Retry-After` ≥ 1 на прийомі | — | Н | `publishEvent` 429 | A3-02 |
| SRS-FUN-05.2 | Must | ліміт частоти доставки на endpoint | — | Н | поле `rate_limit_per_s` | A4-07 |
| SRS-FUN-06.1 | Must | CRUD endpoint-ів | `POST /v1/endpoints` | Ч | `list/get/create/update/deleteEndpoint` | A2-04 |
| SRS-FUN-06.1 | Must | CRUD підписок | — | Н | `list/get/create/update/deleteSubscription` | A2-04 |
| SRS-FUN-06.2 | Must | ротація секрету, перехідний період | — | Н | `rotateEndpointSecret` | A4-02 |
| SRS-FUN-06.3–06.4 | Must / Should | стан `disabled`, причина | — | Н | поля `status`, `disabled_reason`, `disabled_at`; ручне ввімкнення через `updateEndpoint` | A4-07, A3-08 |
| SRS-FUN-07.1 | Must | поля запису спроби | `Attempt` (4 поля) | Ч | `DeliveryAttempt` (11 полів) | A4-06 |
| SRS-FUN-07.2 | Should | журнал спроб з фільтрами | `GET /v1/endpoints/{id}/attempts` | Ч | `listEndpointAttempts` + `started_from/to`, `outcome`, курсор | A2-05 |
| SRS-FUN-07.4 | Must | W3C Trace Context | — | Н | параметр `traceparent` | A4-10 |
| SRS-FUN-09 | Should | створення, відкликання, строк дії API-ключа | — | Н | `list/createApiKey`, `revokeApiKey`, `expires_at` | A4-11 |
| SRS-FUN-11 | Must | реєстрація, версіонування, архівування типу події | — | Н | `list/createEventType`, `createEventTypeVersion`, `archiveEventType` | A2-04, A4-08 |
| SRS-FUN-12 | Must | середовища клієнтів, квоти, вага DRR | — | Н | `list/get/create/update/deleteEnvironment` | A4-05 |
| SRS-NFR-SEC-01 | Must | 401/403 на всіх маршрутах | — | Н | `securitySchemes`, `security`, 401, 403 | A4-01 |
| SRS-NFR-SEC-02 | Should | `http` у `prod` → 422 | — | Н | 422 `endpoint-url-forbidden` | A3-05 |
| SRS-NFR-SEC-03 | Should | секрети не у відкритому вигляді | `secret` у `Endpoint` | суперечність | секрет лише в 201 | A4-02 |
| SRS-NFR-SEC-09, SEC-19 | Should | API стирання за `event_id` для адміністратора | — | Н | `DELETE /v1/events/{event_id}` → 202 | A2-04 |
| SRS-NFR-SEC-11 | Must | 404 для об'єкта іншого середовища | — | Н | `NotFound` у кожній операції з ідентифікатором | A4-04 |
| SRS-NFR-SEC-12 | Should | параметри JWT | — | Н | опис `PortalJwt` | A4-01, A4-10 |
| SRS-NFR-SEC-18 | Should | ліміти 100/1000, 10 запитів/с | — | Н | 422 `limit-exceeded`, 429 | A3-04, A3-05 |
| SRS-NFR-REL-11 | Must | 503 + `Retry-After` | — | Н | 503 | A3-02 |
| SRS-NFR-REL-16 | Must | `/healthz`, `/readyz` | — | Н | `getLiveness`, `getReadiness`, `security: []` | A2-09 |
| SRS-NFR-MNT-02 | Should | OAS 3.1, `/v1`, problem+json | OAS 3.1, `/v1` | Ч | Problem Details, A1-06 | A3-01 |
| SRS 2.3 (memberships) | — | призначення ролей `env_admin`/`env_viewer` | — | Н | не додано | SRS не містить функціональної вимоги; питання до SRS (розділ 6) |

Підсумок: 32 рядки; у v1 покрито частково — 6, не покрито — 25, суперечність — 1, повністю покритих — 0.

---

## 6. Зміни в суміжних артефактах

| Артефакт | Зміна | Причина |
| --- | --- | --- |
| SRS-FUN-01.2 | уточнити: JSON Schema типу валідує поле `data`; обгортка — схемою контракту | A4-08 |
| SRS-FUN-01.4 | зафіксувати: заголовок необов'язковий / обов'язковий; формат sf-string за draft | A3-03 |
| SRS-FUN-11, FUN-01.2 | вибір версії схеми постачальником (`schema_version`) | A4-08 |
| SRS 2.3 / розділ 3.4 | вимога на перегляд DLQ і на керування членством (`memberships`) | розділ 5 |
| SRS-NFR-SEC-18 | «429 або 422» → кількісні ліміти — 422, частота — 429 (як у RTM) | A3-04, A3-05 |
| SRS-NFR-REL-11 | поширити 503 + `Retry-After` на API керування | A3-06 |
| ERD v2 `api_key_scope` | перелічити домен: `events:write`, `management:read`, `management:write`; ключ оператора — окремий признак | A4-11 |
| ERD v2 `delivery_attempts` | `event_id` для SRS-FUN-07.1 — JOIN з `delivery_tasks` за PK або денормалізація | A4-06 |
| ERD v2 `delivery_attempts` | шлях доступу курсора: `(endpoint_id, started_at DESC, task_id, attempt)` | A2-05 |

---

## 7. Джерела

| ID | Джерело | Що підтверджено |
| --- | --- | --- |
| [S1] | [OpenAPI Specification v3.1.1](https://spec.openapis.org/oas/v3.1.1.html) | `required: true` для path-параметрів; `requestBody.required` = false за замовчуванням; ≥ 1 код у Responses; ігнорування header-параметрів `Accept`, `Content-Type`, `Authorization`; типи security schemes; role names у Security Requirement; `webhooks`; `jsonSchemaDialect`; `info.summary`, `license.identifier`; `readOnly`/`writeOnly`, `contentEncoding` як анотації; дата 3.1.1 |
| [S2] | [RFC 9457 Problem Details for HTTP APIs](https://www.rfc-editor.org/rfc/rfc9457.html) | заміщує RFC 7807; `application/problem+json`; члени; `about:blank`; розширення `errors` з `pointer` |
| [S3] | [RFC 9110 HTTP Semantics](https://www.rfc-editor.org/rfc/rfc9110.html) | 201 + `Location`; 202; 401 + `WWW-Authenticate`; 409; 412; 413 Content Too Large; 415; 422 Unprocessable Content; 503 + `Retry-After` |
| [S4] | [RFC 6585 Additional HTTP Status Codes](https://www.rfc-editor.org/rfc/rfc6585.html) | 428 (lost update), 429 (+ `Retry-After` MAY; спосіб підрахунку не визначено) |
| [S5] | [draft-ietf-httpapi-idempotency-key-header-09](https://datatracker.ietf.org/doc/html/draft-ietf-httpapi-idempotency-key-header) ([історія](https://datatracker.ietf.org/doc/draft-ietf-httpapi-idempotency-key-header/)) | редакція 09 від 21.11.2026, діє до 25.05.2027; sf-string; UUID рекомендовано; 400 / 409 / 422; fingerprint; публікація строку дії |
| [S6] | [draft-ietf-httpapi-ratelimit-headers-12](https://datatracker.ietf.org/doc/html/draft-ietf-httpapi-ratelimit-headers-12) | редакція 12 від 20.11.2026, діє до 24.05.2027; поля `RateLimit-Policy`, `RateLimit`, `RateLimit-Partition`; параметри `a`, `w`, `pk`, `c`; пріоритет `Retry-After` |
| [S7] | [draft-ietf-httpapi-ratelimit-headers-10](https://www.ietf.org/archive/id/draft-ietf-httpapi-ratelimit-headers-10.html) | параметри `r`, `t` у редакції 10 (27.09.2025) — нестабільність формату |
| [S8] | [RFC 7396 JSON Merge Patch](https://www.rfc-editor.org/rfc/rfc7396.html) | `application/merge-patch+json`; `null` вилучає значення |
| [S9] | [Standard Webhooks specification](https://github.com/standard-webhooks/standard-webhooks/blob/main/spec/standard-webhooks.md) | заголовки `webhook-*`; `v1,<base64>` через пробіл; секрет 24–64 Б, `whsec_`; структура payload `type`/`timestamp`/`data`; 410 |
| [S10] | [OWASP API3:2023 Broken Object Property Level Authorization](https://api-security.owasp.org/editions/2023/en/0xa3-broken-object-property-level-authorization/) | excessive data exposure, mass assignment, заходи запобігання |
| [S11] | [Google AIP-136 Custom methods](https://google.aip.dev/136) | синтаксис `:verb`, POST для дій із побічним ефектом, перевага стандартних методів |
| [S12] | [nestjs/swagger releases](https://github.com/nestjs/swagger/releases) | 12.0.0: nullable за версією документа, для 3.1 — `type: [T, 'null']` |
| [S13] | [@nestjs/swagger 11.2.0 DocumentBuilder (tessl registry, вторинне джерело)](https://tessl.io/registry/tessl/npm-nestjs--swagger/11.2.0/files/docs/document-builder.md) | `setOpenAPIVersion()`, за замовчуванням 3.0.0 |
| [S14] | [Schemathesis documentation](https://schemathesis.readthedocs.io/en/stable/) | підтримка OpenAPI 2.0, 3.0, 3.1, 3.2 |
| [S15] | [Schemathesis checks reference](https://schemathesis.readthedocs.io/en/stable/reference/checks/) | `status_code_conformance` (код або `default`), `response_schema_conformance`, `negative_data_rejection`, `ignored_auth`, `positive_data_acceptance`, `missing_required_header`; усі ввімкнені за замовчуванням |

Неперевірені твердження: A3-03 (поширеність клієнтів без лапок у `Idempotency-Key`), A3-05 п. 5, A3-06 п. 4, A3-07 (спосіб захисту курсора), A3-10 (формат помилок NestJS за замовчуванням), A4-11 (намір SRS щодо створення ключів ключем).

---

## 8. Зведення зауважень

### 8.1. Кількість за пунктами і критичністю

| Пункт | К | В | С | Н | Разом |
| --- | --- | --- | --- | --- | --- |
| A1 Синтаксис і структура | 1 | 2 | 3 | 1 | 7 |
| A2 RESTful Best Practices | 2 | 3 | 3 | 1 | 9 |
| A3 Помилки та Edge Cases | 3 | 4 | 2 | 1 | 10 |
| A4 Безпека та схеми даних | 3 | 4 | 4 | 1 | 12 |
| **Разом** | **9** | **13** | **12** | **4** | **38** |

### 8.2. Перелік

| ID | К | Зміст |
| --- | --- | --- |
| A1-01 | К | path-параметр без `required: true`; документ невалідний |
| A1-02 | В | `requestBody` необов'язковий |
| A1-03 | В | відсутній `servers`; маршрути оператора не відокремлені |
| A1-04 | С | відсутні `operationId`, `tags`, `description` |
| A1-05 | С | вбудовані схеми; без `required`; відкриті об'єкти |
| A1-06 | С | генерація з коду: @nestjs/swagger за замовчуванням 3.0.0 |
| A1-07 | Н | неповний `info` |
| A2-01 | К | `POST /v1/events` → 200 замість 202 |
| A2-02 | В | створення endpoint-а → 200 без `Location` |
| A2-03 | В | replay → 200 без тіла; іменування дії |
| A2-04 | К | відсутні операції Must (CRUD, типи подій, середовища) |
| A2-05 | В | журнал спроб без пагінації і фільтрів |
| A2-06 | С | немає PATCH + `If-Match`/`ETag` |
| A2-07 | С | поля без одиниць виміру |
| A2-08 | С | вихідний контракт доставки (`webhooks`) відсутній |
| A2-09 | Н | проби без `security: []` |
| A3-01 | К | немає відповідей про помилки і Problem Details |
| A3-02 | К | `POST /v1/events`: 400/409/413/415/422/429/503 відсутні |
| A3-03 | К | `Idempotency-Key` не задекларовано |
| A3-04 | В | 429 у API керування |
| A3-05 | В | реєстрація endpoint-а: SSRF, ліміти, діапазони |
| A3-06 | В | replay: 404, 409, конкурентність |
| A3-07 | В | журнал спроб: 400, 404 |
| A3-08 | С | граничні випадки життєвого циклу |
| A3-09 | Н | RateLimit-заголовки — draft, не нормативні |
| A3-10 | С | `default`-відповідь і вміст 5xx |
| A4-01 | К | відсутні `securitySchemes` і `security` |
| A4-02 | К | секрет підпису в `Endpoint` (BOPLA); немає ротації |
| A4-03 | В | mass assignment серверних полів |
| A4-04 | К | ізоляція середовищ клієнтів (404) не задокументована |
| A4-05 | С | операції оператора не відокремлені |
| A4-06 | В | `Attempt` ≠ ERD v2 / FUN-07.1 (`status_code` string) |
| A4-07 | В | `Endpoint` ≠ ERD v2 |
| A4-08 | В | схема події: pattern `type`, `schema_version`, `format: uuid` |
| A4-09 | С | межі розмірів відсутні |
| A4-10 | С | параметри JWT, `traceparent` |
| A4-11 | С | API-ключі: одноразовий показ, домен scopes |
| A4-12 | Н | `response_excerpt` і персональні дані |
