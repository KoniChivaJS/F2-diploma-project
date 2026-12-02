# РОЗДІЛ 2. ПРОЄКТУВАННЯ АРХІТЕКТУРИ ПРОГРАМНОЇ СИСТЕМИ

## 2.1. Контекстне та контейнерне моделювання системи (C4 Model)

Діаграми побудовано за моделлю C4 (Simon Brown) у нотації Mermaid `flowchart` з кольоровим кодуванням C4: темно-синій — особа (Person), синій — система або контейнер, сірий — зовнішня система. Кожен зв'язок має підпис «дія [протокол]». Вихідні вимоги — [SRS](./srs.md).

### 2.1.1. Рівень 1. System Context

<a id="diagram-level1"></a>

```mermaid
flowchart TB
  producer["<b>Система-постачальник подій</b><br/>[Person · producer]<br/>Публікує доменні події"]
  envAdmin["<b>Адміністратор середовища клієнта</b><br/>[Person · env_admin]<br/>Endpoint-и, підписки, секрети, DLQ"]
  envViewer["<b>Переглядач середовища клієнта</b><br/>[Person · env_viewer]<br/>Журнал спроб свого середовища"]
  operator["<b>Оператор платформи</b><br/>[Person · platform_operator]<br/>Середовища клієнтів, квоти, прогони"]

  platform["<b>Платформа гарантованої доставки вебхуків</b><br/>[Software System]<br/>Прийом, збереження, маршрутизація, доставка з повторами; експериментальний стенд"]

  receiver["<b>Endpoint отримувача</b><br/>[External System]<br/>Перевіряє підпис Standard Webhooks"]
  smtp["<b>SMTP-сервіс</b><br/>[External System]<br/>Сповіщення й алерти"]
  kms["<b>Провайдер ключів, сумісний із KMS</b><br/>[External System]<br/>KEK; на стенді — OpenBao Transit"]
  idp["<b>Провайдер ідентичності</b><br/>[External System]<br/>OIDC; на стенді — Keycloak"]
  s3[("<b>S3-сумісне сховище копій</b><br/>[External System]<br/>Поза кластером")]

  producer -- "Публікує події POST /v1/events<br/>[HTTPS, TLS 1.3, REST/JSON, API-ключ]" --> platform
  envAdmin -- "Керує конфігурацією<br/>[HTTPS, TLS 1.3, браузер]" --> platform
  envViewer -- "Переглядає журнал спроб<br/>[HTTPS, TLS 1.3, браузер]" --> platform
  operator -- "Керує середовищами, запускає прогони<br/>[HTTPS через kubectl port-forward; Terraform, Helm]" --> platform
  envAdmin -- "Проходить автентифікацію<br/>[HTTPS, OIDC Authorization Code + PKCE]" --> idp
  platform -- "Обмінює код на токени, отримує JWKS<br/>[HTTPS, OIDC]" --> idp
  platform -- "Надсилає підписані вебхуки<br/>[HTTPS POST, TLS ≥ 1.2, Standard Webhooks]" --> receiver
  platform -- "Надсилає сповіщення й алерти<br/>[SMTP + STARTTLS]" --> smtp
  platform -- "Генерує й розшифровує DEK<br/>[HTTPS, Transit API]" --> kms
  platform -- "Записує WAL-архів і копії<br/>[HTTPS, S3 API]" --> s3

  classDef person fill:#08427b,stroke:#052e56,color:#fff
  classDef system fill:#1168bd,stroke:#0b4884,color:#fff
  classDef container fill:#438dd5,stroke:#2e6295,color:#fff
  classDef db fill:#438dd5,stroke:#2e6295,color:#fff
  classDef ext fill:#999999,stroke:#6b6b6b,color:#fff
  classDef bench fill:#85bbf0,stroke:#5d82a8,color:#000
  class producer,envAdmin,envViewer,operator person
  class platform system
  class receiver,smtp,kms,idp,s3 ext
```

#### Актори і зовнішні системи

| Вузол | Тип C4 | Відповідальність | Трасування SRS |
| --- | --- | --- | --- |
| Система-постачальник подій | Person | Публікує доменні події через API прийому, автентифікується API-ключем ролі `producer` | [FUN-01.1](./srs.md#srs-fun-01-1)–01.7, [SEC-01](./srs.md#srs-nfr-sec-01) |
| Адміністратор середовища клієнта | Person | Керує endpoint-ами, підписками, секретами, DLQ через портал (`env_admin`) | [FUN-06.1](./srs.md#srs-fun-06-1)–06.2, [FUN-03.6](./srs.md#srs-fun-03-6) |
| Переглядач середовища клієнта | Person | Переглядає журнал спроб свого середовища (`env_viewer`) | [FUN-07.2](./srs.md#srs-fun-07-2) |
| Оператор платформи | Person | Керує середовищами клієнтів і квотами, розгортає стенд, запускає прогони (`platform_operator`) | [FUN-12](./srs.md#srs-fun-12), [EXP-01](./srs.md#srs-exp-01)–04 |
| Платформа гарантованої доставки вебхуків | Software System | Прийом, збереження, маршрутизація, доставка з повторами; експериментальний стенд | розділ 1.2 |
| Endpoint отримувача | External System | Приймає підписані запити, перевіряє підпис | [FUN-03.1](./srs.md#srs-fun-03-1)–03.3, [SEC-04](./srs.md#srs-nfr-sec-04) |
| SMTP-сервіс | External System | Доставляє сповіщення адміністраторам і алерти оператору | [FUN-06.4](./srs.md#srs-fun-06-4), [OBS-01](./srs.md#srs-nfr-obs-01) |
| Провайдер ключів, сумісний із KMS | External System | Зберігає KEK, генерує і розшифровує DEK (на стенді — OpenBao Transit) | [SEC-03](./srs.md#srs-nfr-sec-03), [DC-07](./srs.md#srs-dc-07) |
| Провайдер ідентичності | External System | Автентифікація користувачів порталу за OIDC (на стенді — Keycloak) | [SEC-12](./srs.md#srs-nfr-sec-12) |
| S3-сумісне сховище копій | External System | Зберігає WAL-архів і повні копії поза кластером | [REL-04](./srs.md#srs-nfr-rel-04) (б), [REL-08](./srs.md#srs-nfr-rel-08) |

**Протоколи взаємодії:** вхідні з'єднання — HTTPS з TLS 1.3 ([SEC-02](./srs.md#srs-nfr-sec-02)); доставка вебхуків — HTTPS POST з TLS ≥ 1.2 за специфікацією Standard Webhooks ([SEC-04](./srs.md#srs-nfr-sec-04)); автентифікація порталу — OIDC Authorization Code + PKCE ([SEC-12](./srs.md#srs-nfr-sec-12)); сповіщення — SMTP + STARTTLS; провайдер ключів — HTTPS Transit API; резервні копії — HTTPS S3 API. Оператор звертається до API керування лише через `kubectl port-forward`: маршрути `platform_operator` не публікуються назовні.

### 2.1.2. Рівень 2. Container

<a id="diagram-level2"></a>

```mermaid
flowchart TB
  producer["<b>Система-постачальник подій</b><br/>[Person · producer]"]
  envUser["<b>Адміністратор / переглядач середовища клієнта</b><br/>[Person · env_admin, env_viewer]"]
  operator["<b>Оператор платформи</b><br/>[Person · platform_operator]"]

  subgraph platform["Платформа гарантованої доставки вебхуків [Software System]"]
    direction TB
    subgraph zEdge["Зона входу · NetworkPolicy"]
      ingress["<b>Вхідний контролер</b><br/>[Kubernetes Ingress controller]<br/>TLS 1.3; хост прийому — лише POST /v1/events;<br/>хост порталу; тіло ≤ 256 КБ"]
      portal["<b>Портал адміністрування</b><br/>[TypeScript, Next.js, BFF]<br/>Токени в серверному сеансі"]
    end
    subgraph zApp["Прикладна зона · NetworkPolicy"]
      api["<b>API прийому та керування</b><br/>[TypeScript, NestJS]<br/>Ingestion, Tenancy: валідація, ідемпотентність,<br/>outbox, Token Bucket, RBAC, replay DLQ"]
      relay["<b>Ретранслятор outbox</b><br/>[TypeScript, NestJS]<br/>Polling publisher, 2 репліки, одна активна (оренда)"]
      scheduler["<b>Планувальник фонових завдань</b><br/>[TypeScript, NestJS; CronJob]<br/>Вимкнення endpoint-ів, сповіщення, строк зберігання"]
      migrate["<b>Міграції схеми</b><br/>[Prisma Migrate; Job]<br/>DDL окремою роллю СУБД"]
    end
    subgraph zEgress["Зона вихідної доставки · egress-політика SEC-14"]
      worker["<b>Delivery Worker</b><br/>[TypeScript, NestJS; KEDA 1–12]<br/>Routing: events → tasks; Delivery: Bulkhead,<br/>Circuit Breaker, DRR, повтори, SSRF-фільтр"]
    end
    subgraph zData["Зона даних · ingress лише з прикладних зон"]
      db[("<b>СУБД</b><br/>[PostgreSQL базова · MySQL · MongoDB RS]<br/>Джерело істини: події, outbox, конфігурація,<br/>стан і розклад завдань, спроби, DLQ, аудит")]
      broker[["<b>Брокер повідомлень</b><br/>[Kafka KRaft, 3 брокери базова · RabbitMQ, 3 вузли]<br/>events, tasks (ключ endpoint_id), poison-DLQ"]]
      redis[("<b>Redis-сумісне сховище</b><br/>[Valkey 9, Lua]<br/>Token Bucket; похідний індекс розкладу;<br/>інвалідація кешу")]
      backup["<b>Резервне копіювання</b><br/>[pgBackRest]<br/>WAL-архів, PITR, 14 діб"]
    end
  end

  subgraph extSys["Зовнішні системи"]
    receiver["<b>Endpoint отримувача</b><br/>[External System]"]
    smtp["<b>SMTP-сервіс</b><br/>[External System]"]
    kms["<b>Провайдер ключів</b><br/>[OpenBao Transit]"]
    idp["<b>Провайдер ідентичності</b><br/>[Keycloak]"]
    s3[("<b>S3-сумісне сховище копій</b><br/>[External System]")]
  end

  producer -- "POST /v1/events<br/>[HTTPS, TLS 1.3, REST/JSON]" --> ingress
  envUser -- "Відкриває портал<br/>[HTTPS, TLS 1.3]" --> ingress
  ingress -- "Ingest (POST /v1/events)<br/>[HTTP/1.1, Service ClusterIP]" --> api
  ingress -- "Запити порталу<br/>[HTTP/1.1, Service ClusterIP]" --> portal
  portal -- "Обмінює код на токени<br/>[HTTPS, OIDC + PKCE]" --> idp
  portal -- "API керування<br/>[HTTP/1.1, REST/JSON, Bearer JWT]" --> api
  operator -- "Середовища клієнтів, квоти<br/>[kubectl port-forward → порт 8081, API-ключ]" --> api
  api -- "JWKS, кеш<br/>[HTTPS]" --> idp
  api -- "Подія + outbox; replay<br/>[SQL/TCP, TLS]" --> db
  api -- "Token Bucket<br/>[RESP, TLS, ACL]" --> redis
  api -- "Генерує DEK<br/>[HTTPS, Transit API]" --> kms
  relay -- "Пакет outbox<br/>[SQL/TCP, TLS]" --> db
  relay -- "Публікує events<br/>[Kafka SASL_SSL · AMQPS]" --> broker
  worker -- "events → tasks<br/>[Kafka SASL_SSL · AMQPS]" --> broker
  worker -- "Завдання, спроби, DLQ<br/>[SQL/TCP, TLS]" --> db
  worker -- "Індекс розкладу<br/>[RESP, TLS, ACL]" --> redis
  worker -- "Розшифровує DEK<br/>[HTTPS, Transit API]" --> kms
  worker -- "Доставляє вебхук<br/>[HTTPS POST, TLS ≥ 1.2, Standard Webhooks]" --> receiver
  scheduler -- "Строк зберігання<br/>[SQL/TCP, TLS]" --> db
  scheduler -- "Сповіщає адміністраторів<br/>[SMTP + STARTTLS]" --> smtp
  migrate -- "DDL<br/>[SQL/TCP, TLS]" --> db
  backup -- "WAL<br/>[PostgreSQL replication]" --> db
  backup -- "Записує архів<br/>[HTTPS, S3 API]" --> s3

  classDef person fill:#08427b,stroke:#052e56,color:#fff
  classDef system fill:#1168bd,stroke:#0b4884,color:#fff
  classDef container fill:#438dd5,stroke:#2e6295,color:#fff
  classDef db fill:#438dd5,stroke:#2e6295,color:#fff
  classDef ext fill:#999999,stroke:#6b6b6b,color:#fff
  classDef bench fill:#85bbf0,stroke:#5d82a8,color:#000
  class producer,envUser,operator person
  class ingress,portal,api,relay,worker,scheduler,migrate,backup container
  class db,broker,redis db
  class receiver,smtp,kms,idp,s3 ext
  style platform fill:transparent,stroke:#1168bd,stroke-dasharray:5 5
  style extSys fill:transparent,stroke:#999999,stroke-dasharray:5 5
```

#### Контейнери платформи

| Контейнер | Технологія | Відповідальність | Трасування SRS |
| --- | --- | --- | --- |
| Вхідний контролер | Kubernetes Ingress controller | Термінація TLS 1.3; хост прийому пропускає лише `POST /v1/events`, хост порталу — лише BFF; API керування назовні не публікується; ліміт тіла 256 КБ | [SEC-02](./srs.md#srs-nfr-sec-02), [FUN-01.1](./srs.md#srs-fun-01-1) |
| Портал адміністрування | TypeScript, Next.js (BFF) | Інтерфейс середовища клієнта; токени зберігаються в серверному сеансі; дії лише через API керування | [FUN-06.1](./srs.md#srs-fun-06-1), [SEC-12](./srs.md#srs-nfr-sec-12) |
| API прийому та керування | TypeScript, NestJS | Контексти Ingestion і Tenancy: валідація JSON Schema, ідемпотентність, транзакція подія + outbox, Token Bucket, RBAC, API ключів, replay DLQ | [FUN-01](./srs.md#srs-fun-01), 05.1, 06, 09, 11, 12, [SEC-01](./srs.md#srs-nfr-sec-01), 11 |
| Ретранслятор outbox | TypeScript, NestJS | Polling publisher; 2 репліки, активна одна за орендою лідера у Valkey (порядок публікації за ключем, алгоритм 2.6.1); вибірка `SELECT … FOR UPDATE SKIP LOCKED`; очищення outbox ≤ 24 год | [FUN-02.1](./srs.md#srs-fun-02-1)–02.2, [REL-12](./srs.md#srs-nfr-rel-12), [DC-03](./srs.md#srs-dc-03) |
| Delivery Worker | TypeScript, NestJS; KEDA 1–12 реплік | Модуль Routing (events → tasks) і модуль Delivery (HTTP-доставка, Bulkhead, Circuit Breaker, DRR, повтори full jitter, SSRF-фільтр); ключ партиції `endpoint_id` | [FUN-02.3](./srs.md#srs-fun-02-3)–02.5, 03, 04, 05.2–05.3, 10, 13, [PERF-06](./srs.md#srs-nfr-perf-06) |
| Планувальник фонових завдань | TypeScript, NestJS; Kubernetes CronJob | Автовимкнення endpoint-ів, e-mail сповіщення, повтори сповіщень, строк зберігання, стирання | [FUN-06.3](./srs.md#srs-fun-06-3)–06.4, [REL-15](./srs.md#srs-nfr-rel-15), [SEC-08](./srs.md#srs-nfr-sec-08)–09 |
| Міграції схеми | Prisma Migrate; Kubernetes Job | Застосовує DDL окремою роллю СУБД перед розгортанням | [SEC-10](./srs.md#srs-nfr-sec-10), [MNT-05](./srs.md#srs-nfr-mnt-05) |
| СУБД | PostgreSQL (базова) / MySQL / MongoDB replica set | Джерело істини: події, outbox, конфігурація, стан і розклад завдань, спроби, DLQ завдань, журнал аудиту | [DC-04](./srs.md#srs-dc-04), [REL-10](./srs.md#srs-nfr-rel-10), [SEC-10](./srs.md#srs-nfr-sec-10) |
| Брокер повідомлень | Kafka KRaft, 3 брокери (базова) / RabbitMQ, 3 вузли | Теми `events`, `tasks`, poison-DLQ; RF = 3, `min.insync.replicas` = 2 | [DC-04](./srs.md#srs-dc-04), [REL-05](./srs.md#srs-nfr-rel-05), [FUN-13](./srs.md#srs-fun-13) |
| Redis-сумісне сховище | Valkey 9, Lua ([ADR-001](./adr/0001-choice-of-technology.md)) | Token Bucket; похідний індекс розкладу повторів; канал інвалідації кешу маршрутизації | [DC-05](./srs.md#srs-dc-05), [REL-10](./srs.md#srs-nfr-rel-10), [PERF-07](./srs.md#srs-nfr-perf-07) |
| Резервне копіювання | pgBackRest | WAL-архів (`archive_timeout = 60`), PITR, зберігання 14 діб | [REL-04](./srs.md#srs-nfr-rel-04) (б), [REL-08](./srs.md#srs-nfr-rel-08) |

Сховище і брокер позначено за роллю, а не за продуктом: конкретна технологія — параметр експериментального прогону ([SRS-EXP-01](./srs.md#srs-exp-01)). Межі зон відповідають NetworkPolicy ([SEC-14](./srs.md#srs-nfr-sec-14)): Delivery Worker — єдиний контейнер з виходом до довільних адрес; зона даних приймає з'єднання лише з прикладних зон.

#### Протоколи взаємодії

| Зв'язок | Протокол | Призначення |
| --- | --- | --- |
| Постачальник, користувач → вхідний контролер | HTTPS, TLS 1.3 | Прийом подій, доступ до порталу |
| Вхідний контролер → API, портал | HTTP/1.1, Service ClusterIP | Проксіювання всередині кластера (прийнятий ризик, NetworkPolicy; 2.4.6) |
| Портал → провайдер ідентичності | HTTPS, OIDC + PKCE | Обмін коду авторизації на токени |
| Портал → API | HTTP/1.1, REST/JSON, Bearer JWT | Виклики API керування |
| Оператор → API | `kubectl port-forward` до службового порту 8081, API-ключ `whko_…` | Керування середовищами клієнтів і квотами |
| API → провайдер ідентичності | HTTPS | Отримання JWKS з кешуванням |
| API, ретранслятор, воркер, планувальник, міграції → СУБД | SQL/TCP (протокол СУБД), TLS | Транзакції, вибірка outbox, стан завдань, DDL |
| API, воркер → Redis | RESP over TLS 6379, окремі ACL-користувачі | Token Bucket (`EVALSHA`), індекс розкладу |
| Ретранслятор, воркер → брокер | Kafka SASL_SSL (SCRAM-SHA-512) 9093 / AMQPS 5671; ACL на теми й черги | Публікація і споживання `events`, `tasks` |
| API, воркер → провайдер ключів | HTTPS, Transit API, Kubernetes auth | API — лише генерація DEK; воркер — лише розшифрування |
| Воркер → endpoint отримувача | HTTPS POST, TLS ≥ 1.2, Standard Webhooks | Доставка вебхука |
| Планувальник → SMTP | SMTP + STARTTLS | Сповіщення адміністраторів |
| pgBackRest → СУБД / S3 | PostgreSQL replication / HTTPS S3 API | WAL-архів і копії |

### 2.1.3. Рівень 2. Container — спостережуваність і експериментальний стенд

<a id="diagram-level2-observability"></a>

```mermaid
flowchart LR
  operator["<b>Оператор платформи</b><br/>[Person · platform_operator]"]
  api["<b>API прийому та керування</b><br/>[TypeScript, NestJS]"]
  relay["<b>Ретранслятор outbox</b><br/>[TypeScript, NestJS]"]
  worker["<b>Delivery Worker</b><br/>[TypeScript, NestJS]"]
  smtp["<b>SMTP-сервіс</b><br/>[External System]"]

  subgraph obs["Стек спостережуваності"]
    otel["<b>OpenTelemetry Collector</b><br/>[OpenTelemetry]<br/>Приймає OTLP, експортує трасування"]
    jaeger[("<b>Jaeger</b><br/>[Jaeger]<br/>Трасування W3C Trace Context")]
    prom[("<b>Prometheus + Alertmanager</b><br/>[Prometheus]<br/>Метрики каталогу 7.2, правила OBS-01")]
    grafana["<b>Grafana</b><br/>[Grafana]<br/>Дашборди з JSON у репозиторії"]
  end

  subgraph bench["Експериментальний стенд"]
    k6["<b>Генератор навантаження</b><br/>[k6, окремий вузол]<br/>Профіль ПН-1"]
    toxi["<b>Ін'єктор мережевих відмов</b><br/>[Toxiproxy]<br/>Затримка, тайм-аут, розрив TCP"]
    stub["<b>Заглушка отримувача</b><br/>[WireMock]<br/>204 за 50 мс; 5xx, 410, 429"]
  end

  api -- "Трасування<br/>[OTLP/gRPC, TCP 4317]" --> otel
  relay -- "Трасування<br/>[OTLP/gRPC, TCP 4317]" --> otel
  worker -- "Трасування<br/>[OTLP/gRPC, TCP 4317]" --> otel
  otel -- "Експортує трасування<br/>[OTLP/gRPC]" --> jaeger
  prom -- "Збирає метрики<br/>[HTTP GET /metrics]" --> api
  prom -- "Збирає метрики<br/>[HTTP GET /metrics]" --> relay
  prom -- "Збирає метрики<br/>[HTTP GET /metrics]" --> worker
  prom -- "Алерти оператору<br/>[SMTP + STARTTLS]" --> smtp
  grafana -- "Запити<br/>[HTTP, PromQL]" --> prom
  grafana -- "Запити трасувань<br/>[HTTP]" --> jaeger
  operator -- "Переглядає дашборди<br/>[HTTPS, port-forward]" --> grafana
  k6 -- "Навантаження ПН-1<br/>[HTTP/1.1, Service ClusterIP]" --> api
  worker -- "Доставка в прогонах<br/>[HTTP через TCP-проксі]" --> toxi
  toxi -- "Проксіює з токсиками<br/>[TCP]" --> stub

  classDef person fill:#08427b,stroke:#052e56,color:#fff
  classDef system fill:#1168bd,stroke:#0b4884,color:#fff
  classDef container fill:#438dd5,stroke:#2e6295,color:#fff
  classDef db fill:#438dd5,stroke:#2e6295,color:#fff
  classDef ext fill:#999999,stroke:#6b6b6b,color:#fff
  classDef bench fill:#85bbf0,stroke:#5d82a8,color:#000
  class operator person
  class api,relay,worker container
  class otel,grafana container
  class jaeger,prom db
  class k6,toxi,stub bench
  class smtp ext
```

| Контейнер | Технологія | Відповідальність | Трасування SRS |
| --- | --- | --- | --- |
| OpenTelemetry Collector | OpenTelemetry | Приймає трасування за OTLP, експортує в Jaeger | [FUN-07.4](./srs.md#srs-fun-07-4), [DC-08](./srs.md#srs-dc-08) |
| Jaeger | Jaeger | Зберігає трасування W3C Trace Context | [FUN-07.4](./srs.md#srs-fun-07-4) |
| Prometheus + Alertmanager | Prometheus | Збирає метрики каталогу 7.2 за `/metrics`, виконує правила алертів | [FUN-07.3](./srs.md#srs-fun-07-3), [OBS-01](./srs.md#srs-nfr-obs-01), [EXP-03](./srs.md#srs-exp-03) |
| Grafana | Grafana | Дашборди з JSON у репозиторії; доступ лише оператору | [FUN-07.5](./srs.md#srs-fun-07-5) |
| Генератор навантаження | k6 на окремому вузлі | Профіль ПН-1, ступінчастий і пульсуючий профілі | PERF-01–07, [EXP-02](./srs.md#srs-exp-02) |
| Ін'єктор мережевих відмов | Toxiproxy | TCP-токсики: затримка, тайм-аут, розрив з'єднання | [EXP-04](./srs.md#srs-exp-04), [REL-02](./srs.md#srs-nfr-rel-02)–03 |
| Заглушка отримувача | WireMock | Відповідь 204 за 50 мс; сценарії 5xx, 410, 429 з `Retry-After` | ПН-1, [FUN-03.3](./srs.md#srs-fun-03-3) |

Протоколи: OTLP/gRPC (TCP 4317) — трасування; HTTP GET `/metrics` — збирання метрик Prometheus; HTTP (PromQL) — запити Grafana; SMTP + STARTTLS — алерти Alertmanager; HTTP/1.1 через Service ClusterIP — навантаження k6 в обхід вхідного контролера (PERF-01); TCP — проксіювання Toxiproxy. Логи — stdout контейнерів у форматі JSON із `trace_id` ([SEC-13](./srs.md#srs-nfr-sec-13)); окреме сховище логів не входить до стека [DC-08](./srs.md#srs-dc-08).

## 2.2. Компонентне моделювання критичного сервісу системи

<a id="diagram-level3"></a>

Критичним сервісом обрано **Delivery Worker**: він виконує основне обчислювальне навантаження платформи, реалізує всі механізми стійкості (Bulkhead, Circuit Breaker, DRR, повтори) і є єдиним контейнером з виходом до довільних адрес. Компоненти розміщено за шарами Ports & Adapters ([SRS-DC-02](./srs.md#srs-dc-02)): вхідні адаптери → прикладний шар → доменний шар; доменний шар не має I/O, прикладний шар звертається до інфраструктури лише через порти. Кольори: синій — компоненти адаптерів і прикладного шару, зелений — доменний шар, жовтий — порти з адаптерами.

```mermaid
flowchart LR
  broker[["<b>Брокер повідомлень</b><br/>[Kafka · RabbitMQ]"]]
  prom["<b>Prometheus / kubelet</b><br/>[Container]"]

  subgraph worker["Delivery Worker [Container: TypeScript, NestJS]"]
    direction LR
    subgraph inbound["Вхідні адаптери"]
      events["<b>EventsHandler</b><br/>[Inbound adapter]<br/>Конверт events → RouteEventUseCase"]
      tasks["<b>TasksHandler</b><br/>[Inbound adapter]<br/>Конверт tasks → DRR, буфер ≤ M"]
      guard["<b>ConsumerErrorBoundary + MessageValidator</b><br/>[Inbound middleware, zod]<br/>Схема конверта, таксономія помилок, poison-DLQ"]
      offsets["<b>OffsetTracker</b><br/>[Inbound adapter]<br/>Commit безперервного префікса · manual ack"]
      ops["<b>OpsHttpController</b><br/>[@nestjs/terminus, окремий порт]<br/>/healthz · /readyz · /metrics"]
    end

    subgraph app["Прикладний шар (use cases)"]
      route["<b>RouteEventUseCase</b><br/>Підписки → ідемпотентні завдання<br/>(event_id, endpoint_id) → publish після commit"]
      subs["<b>SubscriptionCache</b><br/>TTL 30 с, інвалідація Pub/Sub"]
      dispatch["<b>DrrDispatcher</b><br/>Квант Q, вибір допустимої голови черги"]
      deliver["<b>DeliverTaskUseCase</b><br/>claim → sign → send → classify →<br/>record → reschedule | DLQ | done"]
      poller["<b>DueTaskPoller</b><br/>≤ 1 с: claimDue з орендою 30 с →<br/>publish tasks → ackDue"]
      rebuild["<b>ScheduleIndexRebuilder + Reconciler</b><br/>Старт · втрата епохи · звірка кожні 60 с"]
      parking["<b>EndpointParking</b><br/>Паркування endpoint-а: стан parked,<br/>один запис ep:{id}, resume сторінками"]
      shutdown["<b>ShutdownCoordinator</b><br/>SIGTERM: NotReady → pause → drain ≤ 40 с → ack"]
    end

    subgraph domain["Доменний шар (без I/O)"]
      filter["<b>FilterEvaluator</b><br/>Декларативний предикат, ліміт глибини"]
      admission["<b>AdmissionChain</b><br/>[конвеєр допуску]<br/>OrderingGate → CircuitBreaker →<br/>Bulkhead → EndpointRateLimiter"]
      classifier["<b>ResponseClassifier</b><br/>Таблиця правил SRS-FUN-03.3"]
      retry["<b>RetryPolicy + DeadLetterPolicy</b><br/>[Strategy] full jitter, Retry-After, 8 спроб"]
      signer["<b>WebhookSigner</b><br/>HMAC-SHA256, кілька секретів"]
    end

    subgraph ports["Порти та вихідні адаптери"]
      repo["<b>TaskRepository · SubscriptionReader · AttemptLog · EndpointState</b><br/>[Ports] → Prisma (PostgreSQL, MySQL) · MongoDB driver<br/>environmentId обов'язковий, RLS"]
      pub["<b>MessagePublisher · InboundMessageSource</b><br/>[Ports] → KafkaAdapter · RabbitMqAdapter<br/>ключ endpoint_id"]
      idx["<b>ScheduleIndex · RateLimiterStore · ConfigInvalidation</b><br/>[Ports] → Valkey (ZSET, Lua Token Bucket, Pub/Sub)"]
      secrets["<b>SecretResolver</b><br/>[Port] → OpenBaoSecretResolver<br/>decrypt DEK, LRU ≤ 10 хв"]
      transport["<b>WebhookTransport</b><br/>[Port] → SafeHttpTransport (undici)<br/>SSRF-фільтр у lookup, IP pinning, 0 редиректів"]
      clock["<b>Clock · Random · IdGenerator</b><br/>[Ports] → system (UUIDv7) / test doubles"]
    end

    telemetry["<b>TelemetryModule</b><br/>[Cross-cutting: OpenTelemetry, pino redact, MetricsRegistry]<br/>W3C Trace Context з заголовків повідомлень"]
  end

  db[("<b>СУБД</b><br/>[PostgreSQL · MySQL · MongoDB]")]
  redis[("<b>Redis</b>")]
  kms["<b>Провайдер ключів</b><br/>[OpenBao Transit]"]
  receiver["<b>Endpoint отримувача</b>"]

  broker -- "events, tasks<br/>[Kafka SASL_SSL · AMQPS]" --> pub
  pub -- "Callback споживача<br/>[Observer]" --> guard
  guard -- "Валідований конверт<br/>[виклик методу]" --> events
  guard -- "Валідований конверт<br/>[виклик методу]" --> tasks
  events -- "route(event)<br/>[DI: виклик use case]" --> route
  tasks -- "enqueue(task)<br/>[DI]" --> dispatch
  tasks -- "markDone(offset)<br/>[DI]" --> offsets
  offsets -- "commit / ack<br/>[інтерфейс порту]" --> pub
  route -- "findMatching(env, type)<br/>[DI]" --> subs
  subs -- "[інтерфейс порту]" --> repo
  subs -- "subscribe<br/>[Observer]" --> idx
  route -- "evaluate<br/>[чиста функція]" --> filter
  route -- "createMany ідемпотентно<br/>[інтерфейс порту]" --> repo
  route -- "publish tasks<br/>[інтерфейс порту]" --> pub
  dispatch -- "admit(task)<br/>[чиста функція]" --> admission
  admission -- "Token Bucket<br/>[інтерфейс порту]" --> idx
  dispatch -- "допущено → execute<br/>[DI]" --> deliver
  dispatch -- "відмова → park · defer(t)<br/>[DI]" --> parking
  parking -- "state = parked, resume<br/>[інтерфейс порту]" --> repo
  parking -- "ep:{id} до Half-Open<br/>[інтерфейс порту]" --> idx
  deliver -- "activeSecrets<br/>[інтерфейс порту]" --> secrets
  deliver -- "sign<br/>[чиста функція]" --> signer
  deliver -- "send<br/>[інтерфейс порту]" --> transport
  deliver -- "classify<br/>[чиста функція]" --> classifier
  deliver -- "nextAttempt<br/>[Strategy]" --> retry
  deliver -- "claim, record, reschedule, DLQ<br/>[інтерфейс порту]" --> repo
  deliver -- "add(task_id, t)<br/>[інтерфейс порту]" --> idx
  retry -- "now, random<br/>[інтерфейс порту]" --> clock
  poller -- "claimDue (Lua, атомарно)<br/>[інтерфейс порту]" --> idx
  poller -- "publish tasks<br/>[інтерфейс порту]" --> pub
  rebuild -- "findDue посторінково<br/>[інтерфейс порту]" --> repo
  rebuild -- "add ідемпотентно<br/>[інтерфейс порту]" --> idx
  shutdown -- "pause, drain<br/>[NestJS OnApplicationShutdown]" --> tasks
  ops -- "accepting, ping<br/>[DI]" --> shutdown
  prom -- "GET /metrics, /readyz<br/>[HTTP]" --> ops

  repo -- "[SQL/TCP, TLS]" --> db
  idx -- "[RESP, TLS, ACL]" --> redis
  secrets -- "[HTTPS, Transit API]" --> kms
  transport -- "[HTTPS POST, TLS ≥ 1.2]" --> receiver
  telemetry -. "Interceptor / декоратори адаптерів" .-> deliver
  telemetry -. "propagation.extract / inject" .-> pub

  classDef container fill:#438dd5,stroke:#2e6295,color:#fff
  classDef comp fill:#85bbf0,stroke:#5d82a8,color:#000
  classDef domainC fill:#d5e8d4,stroke:#82b366,color:#000
  classDef port fill:#fff2cc,stroke:#d6b656,color:#000
  classDef ext fill:#999999,stroke:#6b6b6b,color:#fff
  class events,tasks,guard,offsets,ops,route,subs,dispatch,deliver,poller,rebuild,parking,shutdown,telemetry comp
  class filter,admission,classifier,retry,signer domainC
  class repo,pub,idx,secrets,transport,clock port
  class broker,db,redis container
  class prom,kms,receiver ext
  style worker fill:transparent,stroke:#438dd5,stroke-dasharray:5 5
```

### 2.2.1. Компоненти

| Компонент | Шар | Відповідальність | Трасування SRS |
| --- | --- | --- | --- |
| EventsHandler | Вхідний адаптер | Приймає конверт `events`, викликає `RouteEventUseCase` | [FUN-02.3](./srs.md#srs-fun-02-3) |
| TasksHandler | Вхідний адаптер | Приймає конверт `tasks`, ставить завдання в буфер DRR (≤ M), за заповнення — `pause()` партиції / зменшення `prefetch` | [FUN-04.1](./srs.md#srs-fun-04-1), [FUN-05.3](./srs.md#srs-fun-05-3) |
| ConsumerErrorBoundary + MessageValidator | Вхідний middleware | Валідація схеми конверта (zod); таксономія помилок: poison → poison-DLQ + ack; недоступність СУБД / брокера → без ack, `pause()`, `/readyz` 503; недоступність провайдера ключів → відкладення без збільшення лічильника спроб | [FUN-13](./srs.md#srs-fun-13), [REL-11](./srs.md#srs-nfr-rel-11), [REL-14](./srs.md#srs-nfr-rel-14) |
| OffsetTracker | Вхідний адаптер | Kafka: `enable.auto.commit=false`, commit безперервного префікса завершених offset-ів; RabbitMQ: manual ack | [FUN-10](./srs.md#srs-fun-10), REL-01, [REL-07](./srs.md#srs-nfr-rel-07) |
| OpsHttpController | Вхідний адаптер | Окремий службовий порт: `/healthz`, `/readyz` (СУБД, брокер ≤ 1 с, прапорець прийому), `/metrics`; інших HTTP-маршрутів воркер не має | [REL-16](./srs.md#srs-nfr-rel-16), [FUN-07.3](./srs.md#srs-fun-07-3) |
| RouteEventUseCase | Прикладний | Вибір підписок, ідемпотентне створення завдань за унікальним ключем `(event_id, endpoint_id)`, публікація в `tasks` з ключем `endpoint_id` після фіксації транзакції; ack `events` — після підтвердження брокером; завдання вимкненого endpoint-а — одразу в DLQ | [FUN-02.3](./srs.md#srs-fun-02-3)–02.4, [FUN-06.4](./srs.md#srs-fun-06-4) |
| SubscriptionCache | Прикладний | Кеш підписок і скомпільованих фільтрів: TTL 30 с, інвалідація через Redis Pub/Sub | [PERF-07](./srs.md#srs-nfr-perf-07) |
| DrrDispatcher | Прикладний | Deficit Round Robin між чергами середовищ клієнтів із квантом Q; обирає лише чергу з допустимою головою | [FUN-05.3](./srs.md#srs-fun-05-3) |
| DeliverTaskUseCase | Прикладний | Оркестрація однієї спроби: `claim` → секрети → підпис → надсилання → класифікація → запис спроби → повтор / DLQ / завершення | [FUN-03.1](./srs.md#srs-fun-03-1)–03.6, [FUN-07.1](./srs.md#srs-fun-07-1), [FUN-10](./srs.md#srs-fun-10) |
| DueTaskPoller | Прикладний | Щосекунди захоплює з індексу завдання з орендою 30 с, публікує в `tasks` з ключем `endpoint_id`, після підтвердження брокера знімає запис (P2–P3) | [FUN-03.4](./srs.md#srs-fun-03-4) |
| ScheduleIndexRebuilder + Reconciler | Прикладний | Відновлення індексу під час старту і за втрати ключа епохи; звірка з СУБД кожні 60 с (протокол P5–P6 [ADR-001](./adr/0001-choice-of-technology.md)) | [REL-10](./srs.md#srs-nfr-rel-10), REL-01 |
| EndpointParking | Прикладний | Паркування endpoint-а у стані Open, за блокування порядку або вимкнення: завдання `parked` у СУБД, один запис `ep:{id}` в індексі, відновлення сторінками (P7) | [REL-02](./srs.md#srs-nfr-rel-02), [FUN-04.4](./srs.md#srs-fun-04-4) |
| ShutdownCoordinator | Прикладний | SIGTERM: NotReady → `pause()` консюмерів → очікування спроб ≤ 40 с → commit / ack лише завершених → закриття з'єднань | [REL-07](./srs.md#srs-nfr-rel-07) |
| FilterEvaluator | Доменний | Декларативна мова фільтра (JSON Pointer, порівняння, `in`, `exists`, `and`/`or`/`not`) без `eval` і регулярних виразів; обмеження глибини | [FUN-02.3](./srs.md#srs-fun-02-3), [SEC-18](./srs.md#srs-nfr-sec-18) |
| AdmissionChain | Доменний | Конвеєр допуску (чиста функція над знімком стану endpoint-а): `OrderingGate` → `CircuitBreaker` → `Bulkhead` → `EndpointRateLimiter`; списання токена і зайняття слота виконує прикладний сервіс після рішення `admit`; відмова будь-якої ланки → відкладення без збільшення номера спроби | [FUN-02.5](./srs.md#srs-fun-02-5), [FUN-04.1](./srs.md#srs-fun-04-1)–04.4, [FUN-05.2](./srs.md#srs-fun-05-2) |
| ResponseClassifier | Доменний | Таблиця правил класифікації відповіді: успіх / тимчасова / постійна / постійна з вимкненням endpoint-а | [FUN-03.3](./srs.md#srs-fun-03-3) |
| RetryPolicy + DeadLetterPolicy | Доменний | Strategy: full jitter з урахуванням `Retry-After`; DLQ після 8-ї спроби або постійної відмови | [FUN-03.4](./srs.md#srs-fun-03-4)–03.5 |
| WebhookSigner | Доменний | HMAC-SHA256 за Standard Webhooks; кілька підписів у перехідний період ротації | [SEC-04](./srs.md#srs-nfr-sec-04), [FUN-06.2](./srs.md#srs-fun-06-2) |
| TaskRepository · SubscriptionReader · AttemptLog · EndpointState | Порт → адаптер | Адаптери Prisma (PostgreSQL, MySQL) і драйвера MongoDB; `environmentId` — обов'язковий параметр; RLS для PostgreSQL; СУБД — джерело істини стану і розкладу | [DC-04](./srs.md#srs-dc-04), [REL-10](./srs.md#srs-nfr-rel-10), [SEC-11](./srs.md#srs-nfr-sec-11), [MNT-01](./srs.md#srs-nfr-mnt-01) |
| MessagePublisher · InboundMessageSource | Порт → адаптер | KafkaAdapter (`@confluentinc/kafka-javascript`) і RabbitMqAdapter (`amqplib`, consistent-hash exchange + single active consumer); ключ `endpoint_id` | [DC-04](./srs.md#srs-dc-04), [REL-05](./srs.md#srs-nfr-rel-05), [MNT-01](./srs.md#srs-nfr-mnt-01) |
| ScheduleIndex · RateLimiterStore · ConfigInvalidation | Порт → адаптер | Valkey: ZSET розкладу, Lua Token Bucket, Pub/Sub інвалідації | [DC-05](./srs.md#srs-dc-05), [DC-06](./srs.md#srs-dc-06) |
| SecretResolver | Порт → адаптер | OpenBaoSecretResolver: розшифрування DEK (політика лише `decrypt`), LRU-кеш ≤ 10 хв | [SEC-03](./srs.md#srs-nfr-sec-03), [REL-14](./srs.md#srs-nfr-rel-14) |
| WebhookTransport | Порт → адаптер | SafeHttpTransport (undici): перевірка адреси в `lookup` на рівні з'єднання, фіксація IP, 0 редиректів, тіло ≤ 64 КБ, заголовки ≤ 16 КБ, TLS ≥ 1.2 без вимкнення перевірки | [FUN-04.5](./srs.md#srs-fun-04-5), [SEC-02](./srs.md#srs-nfr-sec-02), [SEC-05](./srs.md#srs-nfr-sec-05) |
| Clock · Random · IdGenerator | Порт → адаптер | Системний годинник, генератор випадкових чисел і генератор UUIDv7 (однаковий для трьох СУБД, розділ 2.4); у тестах — керовані дублери | [FUN-03.4](./srs.md#srs-fun-03-4) (тест KS), [FUN-01.4](./srs.md#srs-fun-01-4) |
| TelemetryModule | Наскрізний | OpenTelemetry (`propagation.extract/inject` з заголовків повідомлень, `traceparent` у вебхуку), pino з `redact`, MetricsRegistry каталогу 7.2 | [FUN-07.3](./srs.md#srs-fun-07-3)–07.4, [SEC-13](./srs.md#srs-nfr-sec-13) |

### 2.2.2. Взаємодія компонентів усередині процесу

- **Dependency Injection (NestJS).** Use cases отримують порти через токени ін'єкції (`@Inject(TASK_REPOSITORY)`); модуль адаптерів обирається динамічно (`DatabaseModule.forRoot(driver)`, `BrokerModule.forRoot(kind)`) за параметром прогону [SRS-EXP-01](./srs.md#srs-exp-01), тому заміна СУБД або брокера не змінює прикладного і доменного коду (Dependency Inversion).
- **Інтерфейси портів.** Кожна стрілка «[інтерфейс порту]» — виклик TypeScript-інтерфейсу; контрактні тести портів однакові для всіх адаптерів ([SRS-NFR-MNT-01](./srs.md#srs-nfr-mnt-01)).
- **Чисті функції доменного шару.** `FilterEvaluator`, `AdmissionChain`, `ResponseClassifier`, `RetryPolicy`, `WebhookSigner` не імпортують інфраструктурних пакетів, що забезпечує покриття `src/domain/**` ≥ 80% модульними тестами (SRS-NFR-MNT-03).
- **Observer.** Адаптер брокера викликає зареєстрований callback споживача; `SubscriptionCache` підписаний на канал інвалідації.
- **Конвеєр допуску.** Порядок перевірок фіксований у `AdmissionChain` (чиста функція, розділ 2.1.7); окремий патерн Strategy для політики повторів не вводиться — `RetryPolicy` має одну реалізацію з параметрами SRS 7.1.
- **Спорідненість стану.** Стан Circuit Breaker, Bulkhead і DRR зберігається в пам'яті репліки; коректність забезпечує інваріант «завдання одного endpoint-а обробляє одна репліка» (ключ `endpoint_id`: партиція Kafka або consistent-hash черга RabbitMQ з single active consumer).

### 2.2.3. Безпека на рівні коду сервісу

Delivery Worker не має користувацьких HTTP-маршрутів, тому JWT-guard і RBAC до нього не застосовуються: автентифікація і авторизація виконуються в API прийому та керування. Захист воркера забезпечують: перевірка відповідності `environmentId` події, endpoint-а і завдання з RLS ([SEC-11](./srs.md#srs-nfr-sec-11)); SSRF-фільтр у транспорті ([SEC-05](./srs.md#srs-nfr-sec-05)); безпечне виконання фільтра підписки; маскування payload і секретів у логах і спанах ([SEC-13](./srs.md#srs-nfr-sec-13)); окремі облікові записи воркера в брокері, Redis і СУБД з мінімальними правами (налаштовуються в Helm-чартах); службовий порт доступний лише з простору імен Prometheus за NetworkPolicy.

## 2.3. Документування архітектурних рішень (Architecture Decision Records)

| ADR | Рішення | Статус | Вимоги | Елементи C4 |
| --- | --- | --- | --- | --- |
| [ADR-001](./adr/0001-choice-of-technology.md) | Механізм планування відкладених спроб: індекс розкладу у Valkey + СУБД як джерело істини + звірка; паркування endpoint-а | Approved | [SRS-DC-06](./srs.md#srs-dc-06), [SRS-NFR-REL-10](./srs.md#srs-nfr-rel-10), [SRS-FUN-03.4](./srs.md#srs-fun-03-4), [SRS-NFR-REL-02](./srs.md#srs-nfr-rel-02) | [L2](#diagram-level2): Delivery Worker, Redis-сумісне сховище; [L3](#diagram-level3): DueTaskPoller, ScheduleIndexRebuilder + Reconciler, EndpointParking |

## 2.4. Проєктування та документування моделей даних

Схему побудовано для базової СУБД експерименту **PostgreSQL 18** (Prisma ORM; RLS, частинні індекси, обмеження `CHECK` і політики — у SQL-файлах міграцій). Та сама логічна модель відображається на MySQL 8.4 і MongoDB 8.0 через порти репозиторію (SRS-DC-04); відмінності наведено в 2.4.5.

Конвенції: первинні ключі — UUIDv7, що генеруються в застосунку портом `IdGenerator` (однаково для трьох СУБД, монотонні за часом для B-Tree); усі моменти часу — `timestamptz(3)` в UTC (мілісекунди: точність JS `Date` і курсорів keyset); перелічувані атрибути — типи `ENUM`; кожна таблиця з даними середовища клієнта містить `environment_id`, який входить до складених FK (`(endpoint_id, environment_id) → endpoints(id, environment_id)`), щоб підписка, завдання чи спроба не могли послатися на об'єкт іншого середовища (SRS-NFR-SEC-11); політики RLS `environment_id = current_setting('app.environment_id', true)::uuid` з `FORCE ROW LEVEL SECURITY`; ролі СУБД і доступ поза контекстом середовища — 2.4.6.

```mermaid
erDiagram
  ENVIRONMENTS ||--o{ MEMBERSHIPS : "has"
  USERS ||--o{ MEMBERSHIPS : "belongs"
  ENVIRONMENTS |o--o{ API_KEYS : "issues (NULL = operator)"
  ENVIRONMENTS ||--o{ EVENT_TYPES : "defines"
  EVENT_TYPES ||--|{ EVENT_TYPE_VERSIONS : "versioned by"
  ENVIRONMENTS ||--o{ ENDPOINTS : "owns"
  ENDPOINTS ||--|| ENDPOINT_STATE : "runtime state"
  ENDPOINTS ||--o{ SUBSCRIPTIONS : "has"
  EVENT_TYPES ||--o{ SUBSCRIPTIONS : "filtered by"
  ENDPOINTS ||--|{ SIGNING_SECRETS : "signs with"
  EVENT_TYPE_VERSIONS ||--o{ EVENTS : "validates"
  EVENTS ||--o| OUTBOX : "pending publication"
  EVENTS ||--o| IDEMPOTENCY_KEYS : "deduplicated by"
  EVENTS ||--o{ DELIVERY_TASKS : "fans out to"
  ENDPOINTS ||--o{ DELIVERY_TASKS : "receives"
  DELIVERY_TASKS ||--o{ DELIVERY_ATTEMPTS : "logs"
  ENVIRONMENTS |o..o{ AUDIT_LOG : "logical ref, no FK"

  ENVIRONMENTS {
    uuid id PK "UUIDv7"
    text slug UK
    text name
    environment_status status
    integer ingest_rate_per_s "R, default 100"
    integer ingest_burst "B, default 200"
    smallint drr_weight "1..1000, default 1"
    smallint max_endpoints "1..100"
    smallint max_subscriptions "1..1000"
    bigint routing_config_version
    integer version "optimistic lock"
    timestamptz created_at
    timestamptz updated_at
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
    timestamptz created_at
    timestamptz updated_at
  }
  API_KEYS {
    uuid id PK
    uuid environment_id FK "NULL for platform_operator"
    text name
    text key_prefix "visible part"
    bytea key_hash UK "SHA-256, 32 B"
    api_key_scope_array scopes "platform:admin only if env NULL"
    timestamptz expires_at
    timestamptz revoked_at
    timestamptz last_used_at
    timestamptz created_at
  }
  EVENT_TYPES {
    uuid id PK
    uuid environment_id FK "UK with name"
    text name
    timestamptz archived_at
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
    text url "<= 2048"
    smallint timeout_s "1..30, default 15"
    smallint max_concurrency "1..100, default 10"
    integer rate_limit_per_s "NULL = no limit"
    boolean ordered
    endpoint_status status "active | disabled"
    disable_reason disabled_reason
    timestamptz disabled_at
    integer version "optimistic lock"
    timestamptz created_at
    timestamptz updated_at
    timestamptz deleted_at
  }
  ENDPOINT_STATE {
    uuid endpoint_id PK, FK
    uuid environment_id FK
    timestamptz parked_at
    park_reason park_reason "circuit_open | kms_unavailable"
    timestamptz resume_at "Half-Open or retry time"
    timestamptz reenabled_at "start of 72 h window"
    timestamptz last_success_at
    bigint next_ordering_seq
    timestamptz disable_notified_at
    timestamptz updated_at
  }
  SUBSCRIPTIONS {
    uuid id PK
    uuid environment_id FK
    uuid endpoint_id FK
    uuid event_type_id FK
    jsonb filter "declarative predicate"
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
    bytea wrapped_dek "encrypted by KEK"
    text kek_key_name
    integer kek_version
    timestamptz valid_from
    timestamptz valid_until "rotation window"
    timestamptz created_at
  }
  EVENTS {
    uuid id PK "UUIDv7"
    uuid environment_id FK
    uuid event_type_id FK
    integer schema_version FK
    text payload "exact bytes, <= 256 KB"
    bytea body_sha256
    timestamptz created_at
    timestamptz erased_at
  }
  IDEMPOTENCY_KEYS {
    uuid environment_id PK, FK
    text idempotency_key PK "<= 255"
    bytea request_sha256
    idempotency_state state "processing | completed"
    timestamptz locked_until "processing lease"
    uuid event_id FK
    smallint response_status
    timestamptz created_at
    timestamptz expires_at "created_at + 24 h"
  }
  OUTBOX {
    bigint id PK "identity"
    uuid event_id FK, UK
    uuid environment_id FK
    text traceparent "W3C"
    timestamptz created_at
    timestamptz published_at
  }
  DELIVERY_TASKS {
    uuid id PK "webhook-id"
    uuid event_id FK "UK with endpoint_id"
    uuid endpoint_id FK
    uuid environment_id FK
    task_state state
    smallint attempt "claims, fencing"
    smallint run "replay number"
    smallint run_attempt "0..8"
    bigint ordering_seq
    park_reason park_reason "NOT NULL iff parked"
    text traceparent "W3C"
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
    uuid task_id PK, FK
    smallint attempt PK
    uuid event_id "denormalized"
    uuid environment_id FK
    uuid endpoint_id FK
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
    uuid environment_id "NULL = platform"
    actor_type actor_type
    text actor_id
    text action
    text object_type
    uuid object_id
    jsonb diff "no secrets"
    text trace_id
    timestamptz created_at
  }
```

### 2.4.1. Групи сутностей

| Група | Таблиці | Обсяг за ПН-1 |
| --- | --- | --- |
| Керування (конфігурація) | `environments`, `users`, `memberships`, `api_keys`, `event_types`, `event_type_versions`, `endpoints`, `endpoint_state`, `subscriptions`, `signing_secrets` | ≤ 10⁴ рядків; повністю в `shared_buffers` |
| Дані доставки | `events`, `idempotency_keys`, `outbox`, `delivery_tasks`, `delivery_attempts` | ≈ 4,3·10⁷ рядків/добу на таблицю; ≈ 0,6 ГБ на один вимірювальний прогін (11 хв) |
| Аудит | `audit_log` | ≤ 10⁴ рядків/добу; < 2 ГБ/рік |

### 2.4.2. Специфікація таблиць

**`environments` — ізольоване логічне середовище клієнта (tenant)** · SRS-FUN-05.1–05.3, SRS-FUN-12, SRS-NFR-SEC-18

| Поле | Тип | Обмеження | Опис |
| --- | --- | --- | --- |
| `id` | uuid | PK | Ідентифікатор середовища |
| `slug` | text | NOT NULL, UNIQUE, `^[a-z0-9-]{3,63}$` | Коротке ім'я для URL і журналів |
| `name` | text | NOT NULL, 1–200 | Назва в порталі |
| `status` | environment_status | `active` \| `suspended` \| `deleting` | Життєвий цикл (FUN-12); `deleting` встановлює `DELETE /v1/environments/{id}`, далі — каскадне очищення (2.4.4) |
| `ingest_rate_per_s`, `ingest_burst` | integer | > 0; 100 / 200 | Квота Token Bucket R, B (FUN-05.1) |
| `drr_weight` | smallint | 1–1000, за замовчуванням 1 | Вага DRR (FUN-05.3) |
| `max_endpoints`, `max_subscriptions` | smallint | 1–100, за замовчуванням 100; 1–1000, за замовчуванням 1000 | Ліміти (SEC-18) |
| `routing_config_version` | bigint | NOT NULL | Версія конфігурації для інвалідації кешу (PERF-07) |
| `version` | integer | NOT NULL, DEFAULT 1, ≥ 1 | Оптимістичне блокування |
| `created_at`, `updated_at`, `deleted_at` | timestamptz | — | Технічні часові атрибути; `deleted_at` — м'яке вилучення |

**`users` — користувач порталу** · SRS-NFR-SEC-12

| Поле | Тип | Обмеження | Опис |
| --- | --- | --- | --- |
| `id` | uuid | PK | Ідентифікатор |
| `oidc_issuer`, `oidc_subject` | text | UNIQUE разом | `iss` і `sub` токена OIDC — незмінна ідентичність |
| `email` | text | NOT NULL, ≤ 320 | Адреса для сповіщень (FUN-06.4) |
| `created_at`, `updated_at`, `deactivated_at` | timestamptz | — | Технічні атрибути |

**`memberships` — роль користувача в середовищі** · розділ 2.3 SRS

| Поле | Тип | Обмеження | Опис |
| --- | --- | --- | --- |
| `environment_id`, `user_id` | uuid | PK; FK | Зв'язок M:N користувач — середовище |
| `role` | membership_role | `env_admin` \| `env_viewer` | Роль RBAC |
| `created_at`, `updated_at` | timestamptz | — | Технічні атрибути |

**`api_keys` — API-ключ** · SRS-NFR-SEC-01, SRS-FUN-09

| Поле | Тип | Обмеження | Опис |
| --- | --- | --- | --- |
| `id` | uuid | PK | Ідентифікатор |
| `environment_id` | uuid | FK; NULL — ключ `platform_operator` | Власник ключа |
| `name`, `key_prefix` | text | NOT NULL; `name` ≤ 100 | Назва і видимий префікс для ідентифікації |
| `key_hash` | bytea | UNIQUE, 32 Б | SHA-256 ключа; значення ключа не зберігається |
| `scopes` | api_key_scope[] | непорожній; CHECK `(environment_id IS NULL AND scopes = '{platform:admin}') OR (environment_id IS NOT NULL AND NOT 'platform:admin' = ANY(scopes))` | `events:write` — ключ середовища; `platform:admin` — лише ключ оператора |
| `expires_at`, `revoked_at`, `last_used_at`, `created_at` | timestamptz | — | Строк дії, відкликання (FUN-09); `last_used_at` оновлюється не частіше 1 раз/хв |

**`event_types` і `event_type_versions` — тип події та версії його схеми** · SRS-FUN-01.2–01.3, SRS-FUN-11

| Таблиця.поле | Тип | Обмеження | Опис |
| --- | --- | --- | --- |
| `event_types.id` | uuid | PK | Ідентифікатор типу |
| `event_types.environment_id`, `.name` | uuid, text | UNIQUE разом; `^[a-z0-9_.]{1,128}$` | Значення поля `type` у запиті |
| `event_types.archived_at` | timestamptz | — | Архівування (FUN-11) |
| `event_type_versions.(event_type_id, schema_version)` | uuid, integer | PK | Версія схеми; номер `max + 1` обчислюється під `SELECT … FOR UPDATE` рядка `event_types` (паралельний запит — 409) |
| `event_type_versions.json_schema` | jsonb | NOT NULL | JSON Schema draft 2020-12 |
| `event_type_versions.deprecated_at` | timestamptz | — | Застаріла версія (у MVP — лише міграцією); версія за замовчуванням — остання з `deprecated_at IS NULL` |

**`endpoints` — endpoint отримувача** · SRS-FUN-03.1, SRS-FUN-04.1, SRS-FUN-05.2, SRS-FUN-06.1–06.4

| Поле | Тип | Обмеження | Опис |
| --- | --- | --- | --- |
| `id` | uuid | PK; UNIQUE `(id, environment_id)` для складених FK | Ідентифікатор |
| `environment_id` | uuid | FK | Середовище |
| `url` | text | NOT NULL, ≤ 2048, `https` у профілі `prod` (інакше 422) | Адреса доставки (SEC-02, SEC-05) |
| `timeout_s` | smallint | 1–30, за замовчуванням 15 | Тайм-аут (FUN-03.1) |
| `max_concurrency` | smallint | 1–100, за замовчуванням 10 | Ліміт Bulkhead (FUN-04.1) |
| `rate_limit_per_s` | integer | NULL або > 0 | Ліміт частоти доставки (FUN-05.2) |
| `ordered` | boolean | NOT NULL, незмінне після створення | Упорядкована доставка (FUN-02.5) |
| `status`, `disabled_reason`, `disabled_at` | endpoint_status, disable_reason, timestamptz | `active` \| `disabled`; `http_410` \| `no_success_72h` \| `manual`; `disabled_reason`, `disabled_at` NOT NULL ⇔ `status = 'disabled'` | Адміністративний стан (FUN-03.3, 06.3); вимкнення воркером чи порталом збільшує `version` і `environments.routing_config_version` та пише `audit_log` |
| `version` | integer | NOT NULL, DEFAULT 1, ≥ 1 | Оптимістичне блокування (FUN-06.1) |
| `created_at`, `updated_at`, `deleted_at` | timestamptz | — | Технічні атрибути |

**`endpoint_state` — стан endpoint-а часу виконання** · ADR-001 P7, SRS-FUN-02.5, SRS-FUN-06.3–06.4. Винесено в окрему таблицю 1:1, щоб часті оновлення воркером не змінювали версію конфігурації `endpoints`.

| Поле | Тип | Обмеження | Опис |
| --- | --- | --- | --- |
| `endpoint_id` | uuid | PK, FK | Endpoint |
| `environment_id` | uuid | FK | Середовище |
| `parked_at`, `park_reason`, `resume_at` | timestamptz, park_reason, timestamptz | рівня endpoint-а: `circuit_open` \| `kms_unavailable`; `parked_at` NOT NULL ⇒ `resume_at` NOT NULL; `circuit_open` має пріоритет і не перезаписується | Паркування endpoint-а і момент переходу до Half-Open або повтору |
| `last_success_at`, `reenabled_at` | timestamptz | — | Умова автовимкнення: немає успіху у вікні `[max(now − 72 год, reenabled_at), now]` (FUN-06.3); `last_success_at` оновлюється не частіше 1 раз/хв; повторне ввімкнення встановлює `reenabled_at := now` і обнуляє `disable_notified_at` |
| `next_ordering_seq` | bigint | ≥ 1 | Лічильник порядкових номерів для `ordered = true` |
| `disable_notified_at` | timestamptz | — | Факт надсилання e-mail (FUN-06.4) |
| `updated_at` | timestamptz | — | Технічний атрибут |

**`subscriptions` — підписка** · SRS-FUN-02.3, SRS-NFR-SEC-18

| Поле | Тип | Обмеження | Опис |
| --- | --- | --- | --- |
| `id` | uuid | PK | Ідентифікатор |
| `environment_id`, `endpoint_id`, `event_type_id` | uuid | складені FK з `environment_id` | Endpoint і тип того самого середовища |
| `filter` | jsonb | NULL або об'єкт ≤ 4 КБ, глибина ≤ 8 | Декларативний предикат `FilterEvaluator` |
| `enabled` | boolean | NOT NULL | Ввімкнення без вилучення; UNIQUE `(endpoint_id, event_type_id)` WHERE `deleted_at IS NULL` (409) |
| `version`, `created_at`, `updated_at`, `deleted_at` | integer, timestamptz | `version` NOT NULL, DEFAULT 1, ≥ 1 | Блокування і технічні атрибути |

**`signing_secrets` — секрет підпису** · SRS-FUN-06.2, SRS-NFR-SEC-03, SRS-DC-07

| Поле | Тип | Обмеження | Опис |
| --- | --- | --- | --- |
| `id` | uuid | PK | Ідентифікатор |
| `environment_id`, `endpoint_id` | uuid | складений FK | Endpoint |
| `ciphertext`, `nonce` | bytea | NOT NULL; nonce 12 Б | Секрет, зашифрований DEK (AES-256-GCM) |
| `wrapped_dek` | bytea | NOT NULL | DEK, зашифрований KEK провайдера ключів |
| `kek_key_name`, `kek_version` | text, integer | NOT NULL | Ключ і версія KEK для ротації без перешифрування |
| `valid_from`, `valid_until` | timestamptz | `valid_until` NULL — без обмеження; активних ≤ 2 | Перехідний період ротації (FUN-06.2: два підписи); ротація під `SELECT … FOR UPDATE` рядка `endpoints`, 409 під час перехідного періоду |
| `created_at` | timestamptz | — | Технічний атрибут |

**`events` — прийнята подія** · SRS-FUN-01.1–01.7, SRS-NFR-SEC-08–09

| Поле | Тип | Обмеження | Опис |
| --- | --- | --- | --- |
| `id` | uuid | PK, UUIDv7 | `event_id` у відповіді 202 |
| `environment_id` | uuid | FK | Середовище |
| `event_type_id`, `schema_version` | uuid, integer | FK → `event_type_versions` | Тип і версія схеми, за якою подію валідовано |
| `payload` | text | ≤ 262 144 Б; NULL після стирання | Тіло точно в отриманих байтах: `jsonb` змінює порядок ключів і пробіли, а підпис HMAC обчислюється над вихідними байтами |
| `body_sha256` | bytea | 32 Б | Хеш тіла для ідемпотентності й звірки |
| `created_at` | timestamptz | NOT NULL | Момент прийому |
| `erased_at` | timestamptz | — | Момент запиту на стирання (SEC-09); `erase_before = erased_at + 30 діб`; `payload := NULL` виконує фонове завдання |

**`idempotency_keys` — ключ ідемпотентності** · SRS-FUN-01.4–01.5

| Поле | Тип | Обмеження | Опис |
| --- | --- | --- | --- |
| `environment_id`, `idempotency_key` | uuid, text | PK; ключ ≤ 255 | Ключ унікальний у межах середовища |
| `request_sha256` | bytea | 32 Б | Хеш тіла першого запиту (422 за розбіжності) |
| `state`, `locked_until` | idempotency_state, timestamptz | `processing` \| `completed`; `locked_until = created_at + 10 с`; транзакція прийому обмежена `transaction_timeout = 5 с` | 409 лише за `processing AND locked_until > now`; прострочений рядок перехоплює повторний запит; `completed` фіксується в одній транзакції з `events` і `outbox` |
| `event_id`, `response_status` | uuid, smallint | FK; 202 | Відповідь, що повертається повторно |
| `created_at`, `expires_at` | timestamptz | `expires_at = created_at + 24 год` | Вікно ідемпотентності |

**`outbox` — запис Transactional Outbox** · SRS-FUN-02.1–02.2, SRS-NFR-REL-12, SRS-FUN-07.4

| Поле | Тип | Обмеження | Опис |
| --- | --- | --- | --- |
| `id` | bigint | PK, identity | Порядок вибірки ретранслятором |
| `event_id` | uuid | FK, UNIQUE | Подія (1:0..1) |
| `environment_id` | uuid | FK | Середовище |
| `traceparent` | text | W3C, 55 символів | Контекст трасування для заголовка повідомлення |
| `created_at`, `published_at` | timestamptz | `published_at` NULL — не опубліковано | Лаг ретранслятора (PERF-04); очищення ≤ 24 год (REL-12) |

**`delivery_tasks` — завдання доставки, включно з DLQ** · SRS-FUN-02.4–02.5, SRS-FUN-03.4–03.6, SRS-FUN-10, SRS-NFR-REL-10, ADR-001

| Поле | Тип | Обмеження | Опис |
| --- | --- | --- | --- |
| `id` | uuid | PK | Значення заголовка `webhook-id`, однакове для всіх спроб і replay |
| `event_id`, `endpoint_id`, `environment_id` | uuid | UNIQUE `(event_id, endpoint_id)`; складені FK | Пара (подія, endpoint) |
| `state` | task_state | `pending` \| `scheduled` \| `in_flight` \| `parked` \| `succeeded` \| `dlq` | Стан життєвого циклу (ADR-001) |
| `attempt` | smallint | ≥ 0, монотонний | Кількість захоплень; інкремент у `Claim` (алгоритм 2), fencing-токен P4 |
| `run`, `run_attempt` | smallint | `run_attempt` 0–8 | Номер replay і лічильник спроб поточного циклу для правила DLQ (FUN-03.5–03.6) |
| `ordering_seq` | bigint | NULL для `ordered = false` | Порядковий номер у межах endpoint-а (FUN-02.5); replay присвоює новий номер |
| `park_reason` | park_reason | NOT NULL ⇔ `state = 'parked'`; `ordering_blocked` \| `circuit_open` \| `kms_unavailable` | Причина паркування завдання (ADR-001 P7) |
| `traceparent` | text | W3C, 55 символів | Контекст трасування для спроб і replay (FUN-07.4) |
| `next_attempt_at` | timestamptz | NOT NULL ⇔ `state = 'scheduled'` | Джерело істини розкладу (REL-10) |
| `lease_until` | timestamptz | NOT NULL ⇔ `state = 'in_flight'` | Оренда захоплення (P2, P5) |
| `last_status_code`, `last_error_class` | smallint, error_class | 100–599 | Результат останньої спроби |
| `dlq_reason`, `dlq_at` | dlq_reason, timestamptz | NOT NULL ⇔ `state = 'dlq'`; `max_attempts` \| `permanent_failure` \| `endpoint_disabled` | DLQ завдань (FUN-03.5, 06.4) |
| `completed_at` | timestamptz | NOT NULL ⇔ `state = 'succeeded'` | Момент успішної доставки |
| `created_at`, `updated_at` | timestamptz | — | Технічні атрибути |

**`delivery_attempts` — спроба доставки** · SRS-FUN-07.1–07.2, SRS-FUN-03.3

| Поле | Тип | Обмеження | Опис |
| --- | --- | --- | --- |
| `task_id`, `attempt` | uuid, smallint | PK; FK → `delivery_tasks` | Незмінний запис однієї HTTP-спроби |
| `event_id`, `environment_id`, `endpoint_id` | uuid | NOT NULL | Контрольована денормалізація: журнал спроб за endpoint-ом і часом без JOIN (FUN-07.1–07.2) |
| `run` | smallint | ≥ 0 | Номер replay |
| `started_at`, `duration_ms` | timestamptz, integer | 0–60 000 мс | Час і тривалість |
| `outcome` | attempt_outcome | `success` \| `transient` \| `permanent` | Класифікація (FUN-03.3) |
| `status_code`, `error_class` | smallint, error_class | рівно одне з двох NOT NULL | HTTP-код або `timeout` \| `connect` \| `tls` \| `dns` \| `ssrf_blocked` \| `response_too_large` |
| `response_excerpt` | bytea | ≤ 1024 Б | Перші 1 КБ тіла відповіді |

**`audit_log` — журнал аудиту** · SRS-NFR-SEC-10, SRS-NFR-SEC-19. Права ролі застосунку — лише `INSERT`, `SELECT`.

| Поле | Тип | Обмеження | Опис |
| --- | --- | --- | --- |
| `id` | uuid | PK | Ідентифікатор запису |
| `environment_id` | uuid | без FK; NULL — дія рівня платформи | Запис переживає вилучення середовища |
| `actor_type`, `actor_id` | actor_type, text | `user` \| `api_key` \| `system` | Суб'єкт дії |
| `action`, `object_type`, `object_id` | text, text, uuid | `^[a-z_]+\.[a-z_]+$` | Дія (`endpoint.disable`, `dlq.replay`, `secret.rotate`) та об'єкт |
| `diff` | jsonb | без значень секретів | Різниця змін |
| `trace_id` | text | 32 hex | Зв'язок з трасуванням |
| `created_at` | timestamptz | NOT NULL | Момент дії |

### 2.4.3. План індексування

| Таблиця | Індекс | Тип | Шлях доступу / вимога |
| --- | --- | --- | --- |
| `delivery_tasks` | UNIQUE `(event_id, endpoint_id)` | B-Tree | Ідемпотентне створення завдань (FUN-02.4) |
| `delivery_tasks` | `(next_attempt_at)` WHERE `state = 'scheduled'` | B-Tree, частинний | Звірка P5 і відновлення індексу P6 (REL-10) |
| `delivery_tasks` | `(lease_until)` WHERE `state = 'in_flight'` | B-Tree, частинний | Повернення прострочених оренд (P5) |
| `delivery_tasks` | `(endpoint_id, ordering_seq)` WHERE `state IN ('pending','scheduled','in_flight','parked')` | B-Tree, частинний | Порядок для `ordered` і відновлення паркування (FUN-02.5, P7) |
| `delivery_tasks` | `(environment_id, dlq_at DESC, id)`, `(endpoint_id, dlq_at DESC, id)` WHERE `state = 'dlq'` | B-Tree, частинні | Перегляд DLQ з фільтром за endpoint-ом, курсор `(dlq_at, id)` (FUN-03.6, SRS-FUN-03.7) |
| `delivery_attempts` | `(endpoint_id, started_at DESC, task_id, attempt)` | B-Tree | Журнал спроб, курсор keyset (FUN-07.2) |
| `events`, `delivery_tasks`, `delivery_attempts` | `(created_at)` / `(started_at)` | BRIN | Пакетне вилучення за строком зберігання (SEC-08): дані вставляються в порядку часу, BRIN займає кілобайти |
| `outbox` | `(id)` WHERE `published_at IS NULL` | B-Tree, частинний | Вибірка ретранслятора з `FOR UPDATE SKIP LOCKED` (FUN-02.1) |
| `outbox` | `(published_at)` WHERE `published_at IS NOT NULL` | B-Tree, частинний | Очищення опублікованих записів ≤ 24 год (REL-12) |
| `events` | `(erased_at)` WHERE `erased_at IS NOT NULL AND payload IS NOT NULL` | B-Tree, частинний | Фонове стирання payload (SEC-09) |
| `idempotency_keys` | `(expires_at)` | B-Tree | Очищення після 24 год |
| `api_keys` | UNIQUE `(key_hash)` | B-Tree | Автентифікація за хешем (SEC-01) |
| `subscriptions` | `(environment_id, event_type_id)` WHERE `enabled AND deleted_at IS NULL` | B-Tree, частинний | Маршрутизація (FUN-02.3) |
| `subscriptions` | `(environment_id, endpoint_id, id)` WHERE `deleted_at IS NULL` | B-Tree, частинний | Перелік підписок з фільтром за endpoint-ом |
| `endpoints`, `subscriptions`, `event_types` | UNIQUE з `environment_id` | B-Tree | Складені FK і унікальність назв |
| `subscriptions` | UNIQUE `(endpoint_id, event_type_id)` WHERE `deleted_at IS NULL` | B-Tree, частинний | Одна невилучена підписка пари endpoint — тип (409) |
| `audit_log` | `(environment_id, created_at DESC)` | B-Tree | Перегляд аудиту середовища |

Частинні індекси за станом мають розмір, пропорційний кількості незавершених завдань (10³–10⁶), а не обсягу таблиці. GIN за `payload` не створюється: пошук усередині подій не є вимогою. Векторні індекси не застосовні.

### 2.4.4. Строк зберігання і очищення

Строк зберігання ≤ 30 діб (SRS-NFR-SEC-08) реалізує планувальник фонових завдань пакетним `DELETE … WHERE created_at < now() - interval '30 days'` порціями по 10⁴ рядків за BRIN-індексом. Те саме фонове завдання стирає `payload` подій з `erased_at` (SEC-09) і каскадно очищає середовище зі станом `deleting` у порядку `delivery_attempts → delivery_tasks → outbox → idempotency_keys → events → subscriptions → signing_secrets → endpoint_state → endpoints → event_type_versions → event_types → api_keys → memberships`, після чого рядок `environments` залишається з `deleted_at` для аудиту. Між прогонами експериментальної кампанії таблиці даних доставки очищаються `TRUNCATE` (SRS-EXP-05), щоб обсяг БД і час відновлення не залежали від порядку прогонів. Декларативне партиціонування за добами не застосовано: воно вимагає ключа партиції в PK, UNIQUE і FK, несумісне з FK у MySQL і не має аналога в MongoDB, а безперервне 30-денне навантаження ПН-1 (≈ 2,3 ТБ) не входить до сценаріїв дослідження. Перехід на партиціонування — умова перегляду за безперервної експлуатації.

### 2.4.5. Відображення на MySQL 8.4 і MongoDB 8.0

| Засіб PostgreSQL 18 | MySQL 8.4 | MongoDB 8.0 (replica set) |
| --- | --- | --- |
| RLS (SEC-11) | відсутня → обов'язковий `environmentId` у портах репозиторію + контрактні тести (MNT-01) | відсутня → фільтр `environment_id` в адаптері |
| Складені FK | підтримуються | відсутні → перевірка в адаптері та скрипт звірки 8.2 |
| Частинні індекси | відсутні → складені індекси з предикатною колонкою на першій позиції для кожного частинного індексу 2.4.3: `(state, next_attempt_at)`, `(state, lease_until)`, `(state, endpoint_id, ordering_seq)`, `(state, environment_id, dlq_at, id)`, `(state, endpoint_id, dlq_at, id)`, `(published_at, id)`, `(erased_at)`, `(deleted_at, endpoint_id, event_type_id)` | `partialFilterExpression` |
| `uuid`, `timestamptz(3)` | `BINARY(16)`, `DATETIME(3)` UTC | `BinData` підтип 4, `Date` |
| `payload text` ≤ 256 КБ | `MEDIUMTEXT` | рядок (ліміт документа 16 MiB не досягається) |
| Подія + outbox атомарно | транзакція InnoDB | багатодокументна транзакція |
| `FOR UPDATE SKIP LOCKED` | підтримується (`binlog_format = ROW`) | відсутній → один активний ретранслятор з орендою в Valkey |
| Строк зберігання | пакетний `DELETE` за індексом часу | TTL-індекс за `created_at` |
| ORM | Prisma ORM | нативний драйвер (Prisma ORM 7 не підтримує MongoDB) |

### 2.4.6. Ролі СУБД і доступ поза контекстом середовища

RLS з `FORCE ROW LEVEL SECURITY` діє для ролі застосунку; операції, які за природою охоплюють усі середовища або виконуються до того, як середовище відоме, виконуються окремою роллю з явним фільтром (SRS-NFR-SEC-11).

| Роль СУБД | RLS | Компоненти | Правило |
| --- | --- | --- | --- |
| `app_tenant` | так | обробники API після автентифікації, воркер доставки (алгоритм 2) | Кожна транзакція починається з `SET LOCAL app.environment_id`; без контексту політика повертає 0 рядків (`current_setting(…, true)` = NULL) |
| `app_system` | `BYPASSRLS` | ретранслятор (алгоритм 1), фан-аут, звірка P5/P6, планувальник строку зберігання, операторські маршрути `/v1/environments` | Явний фільтр `environment_id` у кожному запиті, де середовище відоме; права лише на `environments`, `outbox`, `events`, `delivery_tasks`, `delivery_attempts`, `endpoint_state`, `idempotency_keys` і таблиці каскадного очищення 2.4.4 |
| власник функцій | — | `auth_api_key(key_hash bytea)`, `auth_membership(iss text, sub text, environment_id uuid)` — `SECURITY DEFINER` | Повертають `(id, environment_id, scopes / role)`; викликаються до встановлення контексту, зокрема для ключа оператора з `environment_id = NULL` |

Таблиця `users` RLS не має (не містить даних середовища); `environments` має політику `id = current_setting('app.environment_id', true)::uuid`, роль `app_tenant` — `SELECT` і `UPDATE` лише колонки `routing_config_version`. Таблиці `users` і `memberships` заповнюють провайдер ідентичності (перший вхід) і seed-міграція; операцій API для них, як і для читання `audit_log` та `json_schema`, у MVP немає. Для `PortalJwt` середовище обирає заголовок `X-Environment-Id`, а `auth_membership` перевіряє членство користувача в ньому. Контрактний тест: запит ролі `app_tenant` без контексту повертає 0 рядків з кожної таблиці даних середовища. У MySQL і MongoDB ту саму межу забезпечують порти репозиторію (2.4.5).

## 2.5. Специфікація міжсервісних контрактів (API Contracts)

Контракт реалізує підхід API-First: специфікація OpenAPI 3.1.0 є джерелом істини для контролерів NestJS (`@nestjs/swagger` з `setOpenAPIVersion('3.1.0')`, перевірка збігу в CI) і для контрактних тестів Schemathesis (SRS-NFR-MNT-02). Деталізовану специфікацію ендпоінтів у форматі OpenAPI 3.1 зафіксовано у файлі [openapi.yaml](./api/openapi.yaml): 28 операцій, 1 вихідний вебхук, 48 схем, 14 типових відповідей.

### 2.5.1. Інтерфейси між контейнерами

| Інтерфейс (C4 L2) | Споживач → постачальник | Автентифікація | Операції |
| --- | --- | --- | --- |
| Прийом подій | Система-постачальник → вхідний контролер → API прийому та керування | `ApiKey`, область `events:write` | `POST /v1/events` |
| Керування середовищем клієнта | Портал (Next.js BFF) → API прийому та керування | `PortalJwt`, ролі `env_admin` / `env_viewer`, заголовок `X-Environment-Id` із серверного сеансу BFF | типи подій, endpoint-и, підписки, журнал спроб, DLQ, API-ключі, стирання payload `DELETE /v1/events/{event_id}` (лише `env_admin`) |
| Адміністрування платформи | Оператор (`kubectl port-forward` до порту 8081) → API прийому та керування | `ApiKey` `whko_…`, область `platform:admin` | `POST /v1/environments`, `GET`, `PATCH`, `DELETE /v1/environments/{environment_id}` |
| Доставка вебхука | Delivery Worker → endpoint отримувача | підпис Standard Webhooks | `webhooks.deliveredEvent` |

Внутрішній обмін ретранслятор → брокер → Delivery Worker не є REST-інтерфейсом і описується схемою конверта повідомлення в коді порту `MessagePublisher`.

### 2.5.2. Операції

| Метод і шлях | Успіх | Вимога SRS |
| --- | --- | --- |
| `POST /v1/events` | 202 `EventAccepted` | FUN-01.1–01.7, FUN-05.1 |
| `DELETE /v1/events/{event_id}` | 202 `ErasureAccepted` | NFR-SEC-09 |
| `GET`, `POST /v1/event-types` | 200 сторінка / 201 | FUN-11 |
| `POST /v1/event-types/{event_type_id}/versions` | 201 | FUN-11 |
| `POST /v1/event-types/{event_type_id}/archive` | 204 | FUN-11, FUN-01.3 |
| `GET`, `POST /v1/endpoints` | 200 сторінка / 201 `EndpointCreated` (секрет один раз) | FUN-06.1, FUN-04.5, NFR-SEC-18 |
| `GET`, `PATCH`, `DELETE /v1/endpoints/{endpoint_id}` | 200 / 200 / 204 | FUN-06.1, FUN-06.3 |
| `POST /v1/endpoints/{endpoint_id}/secret/rotate` | 201 `SecretRotated` | FUN-06.2 |
| `GET /v1/endpoints/{endpoint_id}/attempts` | 200 `AttemptPage` | FUN-07.1–07.2 |
| `GET`, `POST /v1/subscriptions`; `PATCH`, `DELETE /v1/subscriptions/{subscription_id}` | 200 / 201 / 200 / 204 | FUN-02.3, FUN-06.1 |
| `GET /v1/dlq` | 200 `DlqTaskPage` | FUN-03.7 |
| `POST /v1/dlq/{task_id}/replay` | 202 `ReplayAccepted` | FUN-03.6 |
| `GET`, `POST /v1/api-keys`; `POST /v1/api-keys/{key_id}/revoke` | 200 / 201 `ApiKeyCreated` / 204 | FUN-09, NFR-SEC-01 |
| `POST /v1/environments`; `GET`, `PATCH`, `DELETE /v1/environments/{environment_id}` | 201 / 200 / 202 | FUN-12 |
| `GET /healthz`, `GET /readyz` | 200 / 503 | NFR-REL-16 |

Правила: множинні іменники в шляхах; асинхронні операції (`events`, `replay`, стирання) повертають 202; зміна ресурсу — `PATCH` з `application/merge-patch+json` і оптимістичним блокуванням `ETag` / `If-Match` (412, 428); списки — keyset-пагінація `limit` (1–100) і непрозорий `cursor`; дії з побічним ефектом (`archive`, `revoke`, `rotate`, `replay`) — `POST` на підресурс.

### 2.5.3. Безпека

| Схема | Тип | Застосування |
| --- | --- | --- |
| `ApiKey` | HTTP Bearer, ключ `whk_…` або `whko_…` (оператор, лише порт 8081) (≥ 128 біт, у СУБД — SHA-256) | Прийом подій (`events:write`), оператор (`platform:admin`) |
| `PortalJwt` | HTTP Bearer JWT (OIDC, RS256/ES256, ≤ 15 хв) | Портал; ролі в Security Requirement (`env_admin`, `env_viewer`) |
| `security: []` | — | Лише `/healthz`, `/readyz` |

Ізоляція середовищ клієнтів (SRS-NFR-SEC-11): `environment_id` не передається в шляху чи тілі запиту: API-ключ визначає середовище однозначно, для `PortalJwt` BFF передає заголовок `X-Environment-Id`, а сервер перевіряє членство користувача в цьому середовищі (без членства — 404); звернення до об'єкта іншого середовища — 404. Серверні поля (`id`, `status` автовимкнення, `version`, `created_at`) відсутні у схемах запитів, а `additionalProperties: false` відхиляє зайві поля (OWASP API3:2023). Секрет підпису і значення API-ключа генерує сервер і повертає один раз у відповіді 201.

### 2.5.4. Обробка помилок

Усі помилки — `application/problem+json` (RFC 9457) з полями `type`, `title`, `status`, `detail`, `instance`, `trace_id`; помилки валідації додають масив `errors` з JSON Pointer на поле.

| Код | Коли | Вимога |
| --- | --- | --- |
| 400 | Некоректний JSON, параметр, курсор, формат `Idempotency-Key` | FUN-01.2 |
| 401 / 403 | Немає або недійсні облікові дані / недостатня область дії чи роль | NFR-SEC-01 |
| 404 | Ресурс не існує або належить іншому середовищу | NFR-SEC-11 |
| 409 | `Idempotency-Key` ще обробляється (з `Retry-After`); дублікат назви; завдання не в DLQ | FUN-01.5, FUN-03.6 |
| 412 / 428 | `If-Match` не збігається / відсутній | FUN-06.1 |
| 413 | Тіло > 256 КБ | FUN-01.1 |
| 415 | Непідтримуваний `Content-Type` | — |
| 422 | Порушення JSON Schema; незареєстрований чи архівований тип; ключ з іншим тілом; SSRF-блокування URL; кількісний ліміт | FUN-01.2–01.5, FUN-04.5, NFR-SEC-18 |
| 429 | Квота прийому або частота API керування; `Retry-After` ≥ 1 с | FUN-05.1, NFR-SEC-18 |
| 503 | СУБД недоступна, транзакцію не зафіксовано; `Retry-After` | FUN-01.6, NFR-REL-11 |

### 2.5.5. Узгодження зі схемою даних

Типи контракту відповідають ERD v2 (розділ 2.4): ідентифікатори — `string/uuid` (UUIDv7); моменти часу — `string/date-time` (UTC); `timeout_s` 1–30, `max_concurrency` 1–100, `duration_ms` 0–60 000, `status_code` 100–599 — `integer`; ENUM-и `EndpointStatus`, `DisableReason`, `AttemptOutcome`, `ErrorClass`, `DlqReason`, `ApiKeyScope`, `EnvironmentStatus` повторюють домени типів СУБД; `Idempotency-Key` — Structured Field String ≤ 255 символів; `response_excerpt` — base64 від ≤ 1 КБ. Поле `event_id` у записі спроби зберігається в `delivery_attempts` (контрольована денормалізація, FUN-07.1).

### 2.5.6. Перевірка контракту

`openapi-spec-validator` 0.9.0 — без помилок. Redocly CLI (набір `recommended`) — 0 помилок, 5 попереджень, усі прийнято свідомо: 3 — `localhost` в `servers` (доступ оператора лише через `kubectl port-forward`, SRS 2.3), 2 — проби `/healthz`, `/readyz` без відповідей 4xx.

## 2.6. Моделювання логіки критичних вузлів системи

Алгоритми записано за правилами нормоконтролю: присвоювання — `:=`, порівняння — `=`; складені умови — `AND`, `OR`, `NOT`; елементи колекцій — `Batch[i]`, `Sig[k]`, `Queue[e]`, `Active[j]`. Блок-схеми побудовано в Mermaid `flowchart TD`: термінатор — овал, процес — прямокутник, рішення — ромб, ввід/вивід — паралелограм, підпрограма — прямокутник з подвійними боковими лініями. Ідентифікатори полів і станів відповідають схемі даних (2.4). Обрано три вузли, від яких залежать вимоги збереженості SRS-NFR-REL-01 і ізоляції SRS-NFR-REL-02.

Спільні позначення: `now` — поточний момент UTC (порт `Clock`); `Err := TRUE` ⇔ помилка або тайм-аут СУБД на попередньому зверненні; N = 100, T_poll = 100 мс, T_db = 2 с, T_pub = 5 с, B_0 = 100 мс, B_max = 5 с, base = 60 с, cap = 21 600 с, R_max = 8, T_margin = 15 с, Q = 10, T_idle = 1 с (розділ 7.1 SRS); T_lease = 30 с, T_kms = 30 с. Алгоритм 1 працює з роллю СУБД `app_system`, алгоритм 2 — з `app_tenant` і `SET LOCAL app.environment_id := Msg.environment_id` у кожній транзакції (2.4.6).

### 2.6.1. Алгоритм 1. Ретранслятор Transactional Outbox (OutboxRelay)

**Вхід:** N, T_poll, T_db, T_pub, B_0, B_max. **Вихід:** повідомлення теми `events` з ключем `environment_id`; `outbox.published_at` підтверджених записів. **Вимоги:** SRS-FUN-02.1–02.2, SRS-FUN-07.4, SRS-NFR-REL-12, SRS-NFR-PERF-04.

1. Початок.
2. Ввід N, T_poll, T_db, T_pub, B_0, B_max.
3. k := 0.
4. Якщо StopRequested = TRUE, то перейти до кроку 25.
5. IsLeader := Lease.AcquireOrRenew('relay', Token, T_lease).
6. Якщо IsLeader = FALSE, то перейти до кроку 21.
7. Почати транзакцію СУБД з тайм-аутом T_db.
8. Batch := LockBatch(N); M := |Batch|; A := ∅.
9. Якщо Err = TRUE, то перейти до кроку 22.
10. Якщо M = 0, то перейти до кроку 17.
11. i := 1.
12. PublishAsync('events', Batch[i].environment_id, Envelope(Batch[i]), Batch[i].traceparent).
13. i := i + 1.
14. Якщо i ≤ M, то перейти до кроку 12.
15. Ack := AwaitAcks(T_pub); A := { Batch[i].id : Ack[i] = TRUE, 1 ≤ i ≤ M }.
16. Якщо Lease.Holds('relay', Token) = FALSE, то перейти до кроку 22, інакше UPDATE outbox SET published_at := now WHERE id ∈ A.
17. Зафіксувати транзакцію.
18. Якщо Err = TRUE, то перейти до кроку 22; якщо |A| < M, то перейти до кроку 23.
19. k := 0.
20. Якщо M = N, то перейти до кроку 4.
21. Очікувати T_poll; перейти до кроку 4.
22. Відкотити транзакцію.
23. k := min(k + 1, 7); W := min(B_max, B_0 · 2^(k − 1)).
24. Очікувати W; перейти до кроку 4.
25. Lease.Release('relay', Token).
26. Кінець.

`LockBatch(N)` — вибірка `outbox JOIN events WHERE published_at IS NULL ORDER BY id LIMIT N FOR UPDATE SKIP LOCKED`. `AwaitAcks(T_pub)` — `Ack[i] := TRUE` ⇔ підтвердження брокера (`acks=all` / publisher confirm) отримано до спливання T_pub. `Lease.AcquireOrRenew` — атомарний скрипт Lua у Valkey: `SET key Token NX PX T_lease` або, якщо `GET key = Token`, `PEXPIRE key T_lease`; `Token` — ідентифікатор екземпляра. Оренда залишає активним один екземпляр із двох реплік: так зберігається порядок публікації за ключем `environment_id`. T_lease = 30 с перевищує найдовшу ітерацію (≈ 14 с), а крок 16 перевіряє, що оренда не перейшла до іншого екземпляра. T_db — `statement_timeout` окремого запиту; `idle_in_transaction_session_timeout` = 10 с > T_pub + T_db.

**Граничні випадки.** Порожній пакет (M = 0) — фіксація без публікації й очікування T_poll. Відмова СУБД — відкат і експоненційна затримка W ≤ 5 с. Брокер недоступний (жодного підтвердження, |A| = 0) — записи залишаються непублікованими, прийом подій триває (SRS-NFR-REL-12), повтор із затримкою W. Цикл 12–14 завершується за M ≤ N ітерацій; службовий цикл 4–24 — лише за `StopRequested = TRUE` (SIGTERM, SRS-NFR-REL-07), кожна ітерація обмежена в часі ≤ T_db + T_pub + T_db + B_max ≈ 14 с.

```mermaid
flowchart TD
  A1(["Початок"])
  A2[/"Ввід N, T_poll, T_db, T_pub, B_0, B_max"/]
  A3["k := 0"]
  A4{"StopRequested = TRUE"}
  A5["IsLeader := Lease.AcquireOrRenew('relay', Token, T_lease)"]
  A6{"IsLeader = FALSE"}
  A7["Почати транзакцію, тайм-аут T_db"]
  A8[/"Batch := LockBatch(N);<br/>M := |Batch|; A := ∅"/]
  A9{"Err = TRUE"}
  A10{"M = 0"}
  A11["i := 1"]
  A12[/"PublishAsync('events', Batch[i].environment_id,<br/>Envelope(Batch[i]), Batch[i].traceparent)"/]
  A13["i := i + 1"]
  A14{"i ≤ M"}
  A15[/"Ack := AwaitAcks(T_pub);<br/>A := { Batch[i].id : Ack[i] = TRUE }"/]
  A15b{"Lease.Holds('relay', Token) = FALSE"}
  A16[/"UPDATE outbox SET published_at := now<br/>WHERE id ∈ A"/]
  A17["Зафіксувати транзакцію"]
  A18{"Err = TRUE"}
  A18b{"|A| #lt; M"}
  A19["k := 0"]
  A20{"M = N"}
  A21["Очікувати T_poll"]
  A22["Відкотити транзакцію"]
  A22b["k := min(k + 1, 7);<br/>W := min(B_max, B_0 · 2^(k − 1))"]
  A23["Очікувати W"]
  A24["Lease.Release('relay', Token)"]
  A25(["Кінець"])

  A1 --> A2 --> A3 --> A4
  A4 -->|так| A24
  A4 -->|ні| A5 --> A6
  A6 -->|так| A21
  A6 -->|ні| A7 --> A8 --> A9
  A9 -->|так| A22
  A9 -->|ні| A10
  A10 -->|так| A17
  A10 -->|ні| A11 --> A12 --> A13 --> A14
  A14 -->|так| A12
  A14 -->|ні| A15 --> A15b
  A15b -->|так| A22
  A15b -->|ні| A16 --> A17 --> A18
  A18 -->|так| A22
  A18 -->|ні| A18b
  A18b -->|так| A22b
  A18b -->|ні| A19 --> A20
  A20 -->|так| A4
  A20 -->|ні| A21 --> A4
  A22 --> A22b --> A23 --> A4
  A24 --> A25
```

### 2.6.2. Алгоритм 2. Спроба доставки завдання (DeliverTask)

**Вхід:** повідомлення Msg теми `tasks` = (task_id, event_id, endpoint_id, environment_id, n, ordering_seq, traceparent), де n — значення `delivery_tasks.attempt` на момент публікації (fencing-токен); p := Msg.endpoint_id. **Вихід:** новий стан `delivery_tasks`, запис `delivery_attempts`, підтвердження Msg. **Вимоги:** SRS-FUN-10, SRS-FUN-03.1–03.6, SRS-FUN-04.2, SRS-FUN-06.3–06.4, SRS-FUN-07.1, SRS-NFR-REL-10, SRS-NFR-REL-14, SRS-NFR-SEC-04; ADR-001 P1, P4.

1. Початок.
2. Ввід Msg.
3. Env := EnvironmentRepository.Get(Msg.environment_id); Endpoint := EndpointRepository.Get(Msg.endpoint_id); Event := EventRepository.Get(Msg.event_id).
4. Якщо Err = TRUE, то перейти до кроку 30.
5. Якщо Endpoint.status = 'disabled' OR Endpoint.deleted_at ≠ NULL OR Env.status = 'deleting', то MoveToDlq(Msg.task_id, Msg.n, 'endpoint_disabled') і перейти до кроку 7.
6. Якщо Event.erased_at ≠ NULL, то MoveToDlq(Msg.task_id, Msg.n, 'permanent_failure'), інакше перейти до кроку 8.
7. Якщо Err = TRUE, то перейти до кроку 30, інакше — до кроку 28.
8. Secrets := SecretResolver.Active(Msg.endpoint_id, now).
9. Якщо KmsErr = TRUE, то Defer(Msg, 'kms_unavailable') і перейти до кроку 29; якщо |Secrets| = 0, то MoveToDlq(Msg.task_id, Msg.n, 'permanent_failure') і перейти до кроку 7.
10. Task := Claim(Msg.task_id, Msg.n, now + Endpoint.timeout_s + T_margin).
11. Якщо Err = TRUE, то перейти до кроку 30.
12. Якщо Task = NULL, то перейти до кроку 28.
13. Ts := ⌊now⌋; k := 1.
14. Sig[k] := 'v1,' ‖ Base64(HMAC_SHA256(Secrets[k].key, `Task.id` ‖ '.' ‖ Ts ‖ '.' ‖ Event.payload)); k := k + 1.
15. Якщо k ≤ |Secrets|, то перейти до кроку 14.
16. Resp := `WebhookTransport.Post`(Endpoint.url, Event.payload, `Task.id`, Ts, Sig, Endpoint.timeout_s, Msg.traceparent).
17. (Outcome, Disable) := Classify(Resp.status_code, Resp.error_class).
18. CircuitBreaker.Record(Msg.endpoint_id, Outcome); r := `Task.run_attempt` + 1.
19. Якщо Outcome = 'success', то NewState := 'succeeded' і перейти до кроку 23.
20. Якщо Outcome = 'transient' AND r < R_max, то D := NextDelay(r, Resp.retry_after); NewState := 'scheduled'; NextAt := now + D; перейти до кроку 23.
21. NewState := 'dlq'.
22. Якщо Outcome = 'transient', то Reason := 'max_attempts', інакше Reason := 'permanent_failure'.
23. Rows := RecordAttempt(Task, Resp, Outcome, Disable, r, NewState, NextAt, Reason).
24. Якщо Err = TRUE, то перейти до кроку 30.
25. Якщо Rows = 1 AND NewState = 'scheduled', то ScheduleIndex.Add(`Task.id` ‖ ':' ‖ Task.attempt, NextAt); помилка індексу лише збільшує `schedule_index_errors_total`.
26. Якщо Rows = 1 AND Disable = TRUE, то EndpointParking.DrainDisabled(Msg.endpoint_id).
27. Перейти до кроку 28.
28. Ack(Msg).
29. ReleaseSlot(Msg.endpoint_id); перейти до кроку 31.
30. Відкотити транзакцію; ConsumerErrorBoundary.Signal('db_unavailable'); перейти до кроку 29.
31. Кінець.

**Підалгоритми.**

- `Claim(id, n, L)`: `UPDATE delivery_tasks SET state := 'in_flight', attempt := n + 1, lease_until := L, next_attempt_at := NULL WHERE id = id AND attempt = n AND (state = 'pending' OR (state = 'scheduled' AND next_attempt_at ≤ now))`; 0 рядків → `Task := NULL` (копія повідомлення або застарілий запис індексу, ADR-001 P4).
- `Classify(s, c)` повертає пару (Outcome, Disable), Outcome ∈ `attempt_outcome`: якщо 200 ≤ s AND s ≤ 299 — (`'success'`, FALSE); якщо s = 410 — (`'permanent'`, TRUE); якщо s = 408 OR s = 429 OR (500 ≤ s AND s ≤ 599) — (`'transient'`, FALSE); якщо s ≠ NULL — (`'permanent'`, FALSE); якщо s = NULL AND c = 'ssrf_blocked' — (`'permanent'`, FALSE); інакше (`timeout`, `connect`, `tls`, `dns`, `response_too_large`) — (`'transient'`, FALSE) (SRS-FUN-03.3).
- `NextDelay(r, RA)`: U := Random.Uniform(0, 1); D := U · min(cap, base · 2^(r − 1)); якщо RA ≠ NULL AND RA ≤ cap, то D := max(D, RA); якщо RA > cap, то D := cap. Для r = 1…7 верхня межа — 60, 120, …, 3 840 с (SRS-FUN-03.4).
- `RecordAttempt(…)`: одна транзакція — `INSERT delivery_attempts (task_id := Task.id, attempt := Task.attempt, event_id := Task.event_id, outcome := Outcome, …)`; `Rows := UPDATE delivery_tasks SET state := NewState, run_attempt := r, next_attempt_at := NextAt, lease_until := NULL, dlq_reason := Reason, … WHERE id = Task.id AND attempt = Task.attempt AND state = 'in_flight'`; за `'success'` — `endpoint_state.last_success_at := now WHERE last_success_at IS NULL OR last_success_at < now − 1 хв`; за Disable = TRUE — `UPDATE endpoints SET status := 'disabled', disabled_reason := 'http_410', disabled_at := now, version := version + 1 WHERE id = p AND status = 'active'`, `environments.routing_config_version := routing_config_version + 1`, `INSERT audit_log (action := 'endpoint.disable', actor_type := 'system')`; якщо Endpoint.ordered = TRUE AND NewState ∈ {`'succeeded'`, `'dlq'`} — `ReleaseNextOrdered(p)`.
- `MoveToDlq(id, n, R)`: `UPDATE delivery_tasks SET state := 'dlq', dlq_reason := R, dlq_at := now, next_attempt_at := NULL WHERE id = id AND attempt = n AND state IN ('pending', 'scheduled')`; для упорядкованого endpoint-а — `ReleaseNextOrdered(p)` у тій самій транзакції.
- `ReleaseNextOrdered(p)`: завдання endpoint-а p з найменшим `ordering_seq` серед `state = 'parked' AND park_reason = 'ordering_blocked'` → `state := 'scheduled'`, `park_reason := NULL`, `next_attempt_at := now`; після фіксації — `ScheduleIndex.Add`.
- `EndpointParking.DrainDisabled(p)`: `UPDATE delivery_tasks SET state := 'dlq', dlq_reason := 'endpoint_disabled', dlq_at := now, next_attempt_at := NULL, park_reason := NULL WHERE endpoint_id = p AND state IN ('pending', 'scheduled', 'parked')` порціями по 10³; викликається також з `deleteEndpoint`, `updateEndpoint(status = disabled)`, перевірки FUN-06.3 і `deleteEnvironment`.
- `Defer(Msg, R)`: `UPDATE delivery_tasks SET state := 'parked', park_reason := R, next_attempt_at := NULL WHERE id = Msg.task_id AND attempt = Msg.n AND state IN ('pending', 'scheduled')`; якщо `endpoint_state.park_reason IS DISTINCT FROM 'circuit_open'`, то `endpoint_state.park_reason := R`, `parked_at := now`, `resume_at := now + T_kms`; запис `ep:{endpoint_id}` в індексі зі score `resume_at`; `Ack(Msg)`; `attempt` і `run_attempt` не змінюються (ADR-001 P7).

**Граничні випадки.** Подвійна доставка повідомлення — друга копія не проходить `Claim` (fencing за `attempt`), HTTP-запит надсилається щонайбільше один раз на захоплення. Відмова СУБД на будь-якому кроці — повідомлення не підтверджується, завдання повертає звірка P5. Стерта подія і відсутність секретів — постійна відмова; відповідь 410 записується як `outcome = 'permanent'` з вимкненням endpoint-а. Паркування `kms_unavailable` завершується в момент `resume_at`, `ordering_blocked` — після переходу попереднього завдання в термінальний стан (`ReleaseNextOrdered`). Цикл 14–15 завершується за |Secrets| ≤ 2 ітерації; інших циклів немає; кожне звернення має тайм-аут (СУБД 2 с, провайдер ключів 2 с, Valkey 200 мс, HTTP `timeout_s` ≤ 30 с). Правило восьми спроб застосовується до `run_attempt`, тож після replay завдання отримує повні 8 спроб.

```mermaid
flowchart TD
  B1(["Початок"])
  B2[/"Ввід Msg = (task_id, event_id, endpoint_id, environment_id,<br/>n, ordering_seq, traceparent)"/]
  B3[/"Env := EnvironmentRepository.Get(Msg.environment_id);<br/>Endpoint := EndpointRepository.Get(Msg.endpoint_id);<br/>Event := EventRepository.Get(Msg.event_id)"/]
  B4{"Err = TRUE"}
  B5{"Endpoint.status = 'disabled'<br/>OR Endpoint.deleted_at ≠ NULL<br/>OR Env.status = 'deleting'"}
  B6[/"MoveToDlq(Msg.task_id, Msg.n, 'endpoint_disabled')"/]
  B7{"Event.erased_at ≠ NULL"}
  B8[/"MoveToDlq(Msg.task_id, Msg.n, 'permanent_failure')"/]
  B8e{"Err = TRUE"}
  B9[/"Secrets := SecretResolver.Active(Msg.endpoint_id, now)"/]
  B10{"KmsErr = TRUE"}
  B10b{"|Secrets| = 0"}
  B10c[/"MoveToDlq(Msg.task_id, Msg.n, 'permanent_failure')"/]
  B11[["Defer(Msg, 'kms_unavailable')"]]
  B12[/"Task := Claim(Msg.task_id, Msg.n,<br/>now + Endpoint.timeout_s + T_margin)"/]
  B13{"Err = TRUE"}
  B14{"Task = NULL"}
  B15["Ts := ⌊now⌋; k := 1"]
  B16["Sig[k] := 'v1,' ‖ Base64(HMAC_SHA256(Secrets[k].key,<br/>Task.id ‖ '.' ‖ Ts ‖ '.' ‖ Event.payload));<br/>k := k + 1"]
  B17{"k ≤ |Secrets|"}
  B18[/"Resp := WebhookTransport.Post(Endpoint.url, Event.payload,<br/>Task.id, Ts, Sig, Endpoint.timeout_s, Msg.traceparent)"/]
  B19[["(Outcome, Disable) := Classify(Resp.status_code, Resp.error_class)"]]
  B20["CircuitBreaker.Record(Msg.endpoint_id, Outcome);<br/>r := Task.run_attempt + 1"]
  B21{"Outcome = 'success'"}
  B22["NewState := 'succeeded'"]
  B23{"Outcome = 'transient' AND r #lt; R_max"}
  B24[["D := NextDelay(r, Resp.retry_after)"]]
  B25["NewState := 'scheduled'; NextAt := now + D"]
  B26{"Outcome = 'transient'"}
  B27["NewState := 'dlq'; Reason := 'max_attempts'"]
  B28["NewState := 'dlq'; Reason := 'permanent_failure'"]
  B29[/"Rows := RecordAttempt(Task, Resp, Outcome, Disable, r,<br/>NewState, NextAt, Reason)"/]
  B30{"Err = TRUE"}
  B31{"Rows = 1 AND NewState = 'scheduled'"}
  B32[/"ScheduleIndex.Add(Task.id ‖ ':' ‖ Task.attempt, NextAt)"/]
  B33{"Rows = 1 AND Disable = TRUE"}
  B34[["EndpointParking.DrainDisabled(Msg.endpoint_id)"]]
  B35[/"Ack(Msg)"/]
  B36["ReleaseSlot(Msg.endpoint_id)"]
  B37["Відкотити транзакцію;<br/>ConsumerErrorBoundary.Signal('db_unavailable')"]
  B38(["Кінець"])

  B1 --> B2 --> B3 --> B4
  B4 -->|так| B37
  B4 -->|ні| B5
  B5 -->|так| B6 --> B8e
  B5 -->|ні| B7
  B7 -->|так| B8 --> B8e
  B8e -->|так| B37
  B8e -->|ні| B35
  B7 -->|ні| B9 --> B10
  B10 -->|так| B11 --> B36
  B10 -->|ні| B10b
  B10b -->|так| B10c --> B8e
  B10b -->|ні| B12 --> B13
  B13 -->|так| B37
  B13 -->|ні| B14
  B14 -->|так| B35
  B14 -->|ні| B15 --> B16 --> B17
  B17 -->|так| B16
  B17 -->|ні| B18 --> B19 --> B20 --> B21
  B21 -->|так| B22 --> B29
  B21 -->|ні| B23
  B23 -->|так| B24 --> B25 --> B29
  B23 -->|ні| B26
  B26 -->|так| B27 --> B29
  B26 -->|ні| B28 --> B29
  B29 --> B30
  B30 -->|так| B37
  B30 -->|ні| B31
  B31 -->|так| B32 --> B33
  B31 -->|ні| B33
  B33 -->|так| B34 --> B35
  B33 -->|ні| B35
  B35 --> B36 --> B38
  B37 --> B36
```

### 2.6.3. Алгоритм 3. Диспетчер Deficit Round Robin з ланцюгом допуску (DrrDispatcher)

**Вхід:** черги `Queue[e]` завдань середовищ клієнтів у буфері репліки (≤ M_buf; елемент `Task` — повідомлення `Msg` алгоритму 2), кеш конфігурації середовищ (`drr_weight`, `status`, `routing_config_version`), квант Q, кількість слотів обробки S_max. **Вихід:** запущені доставки, припарковані або відкладені завдання. **Вимоги:** SRS-FUN-05.3, SRS-FUN-02.5, SRS-FUN-04.1–04.4, SRS-FUN-05.2, SRS-NFR-REL-02.

1. Початок.
2. Ввід Q, S_max, T_idle.
3. Deficit := ∅; Slots := S_max.
4. Якщо StopRequested = TRUE, то перейти до кроку 23.
5. Оновити Weight[e] := drr_weight з кешу за `routing_config_version`; Deficit[e] := 0 для нових e; Active := { e : |Queue[e]| > 0 }.
6. Якщо |Active| = 0, то очікувати TaskEnqueued з тайм-аутом T_idle і перейти до кроку 4.
7. j := 1.
8. e := Active[j]; Deficit[e] := Deficit[e] + Q · Weight[e].
9. Якщо NOT (|Queue[e]| > 0 AND Deficit[e] ≥ 1), то перейти до кроку 19.
10. Якщо Slots = 0, то очікувати SlotReleased з тайм-аутом T_idle; якщо StopRequested = TRUE, то перейти до кроку 23, інакше — до кроку 9.
11. Task := Dequeue(Queue[e]).
12. Decision := AdmissionChain(Task).
13. Якщо Decision = 'admit', то перейти до кроку 14, інакше — до кроку 17.
14. Slots := Slots − 1; Deficit[e] := Deficit[e] − 1.
15. Запустити DeliverTask(Task) без очікування результату (алгоритм 2; по завершенні — `ReleaseSlot`).
16. Перейти до кроку 9.
17. Якщо Decision = 'park', то EndpointParking.Park(Task, Decision.reason), інакше Postpone(Task, Decision.until).
18. Перейти до кроку 9.
19. Якщо |Queue[e]| = 0, то Deficit[e] := 0.
20. j := j + 1.
21. Якщо j ≤ |Active|, то перейти до кроку 8.
22. Перейти до кроку 4.
23. Кінець.

**Підалгоритм `AdmissionChain(Task)`** (конвеєр допуску, p := Task.endpoint_id):

1. Якщо Endpoint[p].ordered = TRUE AND Task.ordering_seq > MinOpenSeq[p], то повернути ('park', 'ordering_blocked').
2. Якщо CbState[p] = 'open', то повернути ('park', 'circuit_open').
3. Якщо CbState[p] = 'half_open' AND ProbeInFlight[p] = TRUE, то повернути ('park', 'circuit_open').
4. Якщо InFlight[p] ≥ Endpoint[p].max_concurrency, то повернути ('defer', now + T_idle).
5. Якщо Endpoint[p].rate_limit_per_s ≠ NULL AND RateLimiter.TryTake(p) = FALSE, то повернути ('defer', now + 1 / Endpoint[p].rate_limit_per_s).
6. InFlight[p] := InFlight[p] + 1; якщо CbState[p] = 'half_open', то ProbeInFlight[p] := TRUE.
7. Повернути 'admit'.

**Граничні випадки.** Кожне звернення до черги вилучає завдання (крок 11), тому цикл 9–18 завершується не пізніше ніж за |Queue[e]| ітерацій; паркування і відкладення не зменшують `Deficit[e]` і не займають слот, отже недоступний endpoint одного середовища не зменшує частку слотів інших середовищ (SRS-NFR-REL-02). Очікування слоту обмежене T_idle; слот звільняється по завершенні алгоритму 2, тривалість якого обмежена HTTP-тайм-аутом ≤ 30 с. Скидання `Deficit[e] := 0` для порожньої черги не дає середовищу накопичити кредит під час простою. Відмова сховища лімітів частоти — `TryTake` повертає `TRUE` (fail-open, SRS-FUN-05.4). Після очікування слоту обробка продовжується з того самого e (крок 9) без повторного нарахування кванта, тому середовища наприкінці `Active` не голодують. `Postpone(Task, until)` повертає завдання в таймер-буфер репліки без `Ack` і без змін у СУБД; `EndpointParking.Park` записує `delivery_tasks.park_reason`. `InFlight[p]`, `CbState[p]`, `ProbeInFlight[p]` діють у межах репліки-власника endpoint-а: Kafka — ключ `endpoint_id` теми `tasks`, RabbitMQ — `x-consistent-hash` exchange за `endpoint_id` і single-active-consumer на кожну чергу шарда. Перехід Circuit Breaker в `open` записує `endpoint_state.park_reason := 'circuit_open'`, `parked_at := now`, `resume_at := now + 60 с`; після перерозподілу `CbState[p]` відновлюється з цих полів. Завдання середовища в стані `deleting` обробляє алгоритм 2 (крок 5: DLQ і `Ack`); стан `suspended` зупиняє лише прийом подій (403), доставку прийнятих подій продовжено.

```mermaid
flowchart TD
  C1(["Початок"])
  C2[/"Ввід Q, S_max, T_idle"/]
  C3["Deficit := ∅; Slots := S_max"]
  C4{"StopRequested = TRUE"}
  C5["Оновити Weight[e] з кешу;<br/>Active := { e : |Queue[e]| > 0 }"]
  C6{"|Active| = 0"}
  C7["Очікувати TaskEnqueued, тайм-аут T_idle"]
  C8["j := 1"]
  C9["e := Active[j];<br/>Deficit[e] := Deficit[e] + Q · Weight[e]"]
  C10{"|Queue[e]| > 0 AND Deficit[e] ≥ 1"}
  C11{"Slots = 0"}
  C12["Очікувати SlotReleased, тайм-аут T_idle"]
  C12b{"StopRequested = TRUE"}
  C13["Task := Dequeue(Queue[e])"]
  C14[["Decision := AdmissionChain(Task)"]]
  C15{"Decision = 'admit'"}
  C16["Slots := Slots − 1;<br/>Deficit[e] := Deficit[e] − 1"]
  C17[["Запуск DeliverTask(Task) без очікування"]]
  C18{"Decision = 'park'"}
  C19[["EndpointParking.Park(Task, Decision.reason)"]]
  C20[["Postpone(Task, Decision.until)"]]
  C21{"|Queue[e]| = 0"}
  C22["Deficit[e] := 0"]
  C23["j := j + 1"]
  C24{"j ≤ |Active|"}
  C25(["Кінець"])

  C1 --> C2 --> C3 --> C4
  C4 -->|так| C25
  C4 -->|ні| C5 --> C6
  C6 -->|так| C7 --> C4
  C6 -->|ні| C8 --> C9 --> C10
  C10 -->|так| C11
  C10 -->|ні| C21
  C11 -->|так| C12 --> C12b
  C12b -->|так| C25
  C12b -->|ні| C10
  C11 -->|ні| C13 --> C14 --> C15
  C15 -->|так| C16 --> C17 --> C10
  C15 -->|ні| C18
  C18 -->|так| C19 --> C10
  C18 -->|ні| C20 --> C10
  C21 -->|так| C22 --> C23
  C21 -->|ні| C23
  C23 --> C24
  C24 -->|так| C9
  C24 -->|ні| C4
```

## 2.7. Інтеграційний аудит та верифікація цілісності доменів

Перехресно звірено три артефакти нижнього рівня: схему даних (2.4, ERD v2), API-контракт ([openapi.yaml](./api/openapi.yaml), 2.5) і алгоритми критичних вузлів (2.6). Звірку виконано у два етапи: первинна самостійна перевірка типів і ENUM, потім незалежний аудит окремою сесією Claude за промптом «Data & Logic Gatekeeper» (повний звіт — [lab6_integration_review_report.md](./ai-logs/lab6_integration_review_report.md)). Після першого раунду виправлень окрема сесія виконала повторну перевірку ([lab6_integration_recheck_report.md](./ai-logs/lab6_integration_recheck_report.md)): 28 зауважень закрито, 8 — частково, X-05 не закрито, і виявлено 11 нових розбіжностей (N-01…N-11), внесених самими виправленнями. Другий раунд закрив часткові й нові розбіжності (2.7.4).

### 2.7.1. Виявлені розбіжності

| Категорія | Критичні | Високі | Середні | Низькі | Разом |
| --- | --- | --- | --- | --- | --- |
| API ↔ БД (AD) | 0 | 3 | 10 | 6 | 19 |
| Алгоритми ↔ API / БД (LG) | 0 | 2 | 7 | 2 | 11 |
| Наскрізні (X) | 1 | 2 | 0 | 4 | 7 |
| **Разом** | **1** | **7** | **17** | **12** | **37** |

Первинна самостійна звірка виявила 2 з них (AD-04 — значення `http_status` лише в API; LG-01 — результат `permanent_disable` поза ENUM `attempt_outcome`).

### 2.7.2. Критичні та високі розбіжності і їх усунення

| ID | Розбіжність | Усунення | Артефакт |
| --- | --- | --- | --- |
| X-01 | RLS з `FORCE` блокує автентифікацію ключем (середовище ще не відоме), ключ оператора з `environment_id = NULL`, ретранслятор і фонові завдання | Ролі СУБД `app_tenant` (RLS) і `app_system` (`BYPASSRLS`), функції `SECURITY DEFINER` для автентифікації, `current_setting(…, true)` | 2.4.6, 2.6 |
| AD-01 | env_admin може видати ключу середовища область `platform:admin` | `TenantApiKeyScope = [events:write]` у `ApiKeyCreate`; `CHECK` зв'язує `platform:admin` з `environment_id IS NULL`; області `management:*` без операцій вилучено (AD-19) | 2.4.2, OpenAPI |
| AD-02 | `processing` після 503 блокує ключ ідемпотентності на 24 год | `idempotency_keys.locked_until`; 409 лише за `locked_until > now`; `completed` у транзакції з `events` і `outbox` | 2.4.2, OpenAPI |
| AD-03 | Вилучення середовища (FUN-12, Must) відсутнє в API | `DELETE /v1/environments/{id}` → 202, `status = deleting`, каскадне очищення; `GET` для ETag (AD-12) | OpenAPI, 2.4.4 |
| LG-01 | Відповідь 410 дає результат `permanent_disable`, якого немає в ENUM → INSERT падає, цикл повторів | `Classify` повертає пару (Outcome, Disable), Outcome ∈ `attempt_outcome` | 2.6 (алгоритм 2) |
| LG-02 | Паркування без моменту відновлення; один `park_reason` на endpoint перезаписує `circuit_open` | `delivery_tasks.park_reason`; `resume_at := now + T_kms`; пріоритет `circuit_open`; `ReleaseNextOrdered` для `ordering_blocked` | 2.4.2, 2.6 |
| X-02 | DRR після очікування слоту повторно нараховує квант першому середовищу | Повернення на крок 9 з тим самим e, без повторного нарахування | 2.6 (алгоритм 3) |
| X-03 | Оренда `SET NX` неповторно входима, TTL 10 с < ітерації ≈ 14 с | `AcquireOrRenew` з токеном (Lua), T_lease = 30 с, перевірка `Lease.Holds` перед фіксацією; `statement_timeout` замість тайм-ауту транзакції | 2.6 (алгоритм 1) |

### 2.7.3. Середні та низькі розбіжності

| ID | Усунення |
| --- | --- |
| AD-04 | `http_status` вилучено з `ErrorClass` |
| AD-05 | `DlqTask.attempt` — `minimum: 0` |
| AD-06 | Індекси DLQ з `id` і `endpoint_id`, журнал спроб `(endpoint_id, started_at DESC, task_id, attempt)`, перелік підписок; MySQL — складені індекси зі `state` |
| AD-07 | `timestamptz(3)` — точність мілісекунд для курсорів keyset |
| AD-08 | Індекс стирання `events (erased_at)`; правило `erase_before = erased_at + 30 діб` |
| AD-09 | UNIQUE `(endpoint_id, event_type_id)` для активних підписок (409) |
| AD-10 | 409 для паралельного створення версії схеми; номер під `SELECT … FOR UPDATE` |
| AD-11 | Активних секретів ≤ 2; 409 під час перехідного періоду |
| AD-12 | `GET /v1/environments/{id}` повертає ETag |
| AD-13 | Переходи `active ↔ disabled`; `endpoint_state.reenabled_at` для 72-годинного вікна |
| AD-14 | `https` перевіряється профілем `prod` з відповіддю 422 |
| AD-15 | `delivery_attempts.event_id` (FUN-07.1) |
| AD-16 | `DEFAULT 1`, `≥ 1` для `version`; межі `max_endpoints`, `name ≤ 100`, `drr_weight` за замовчуванням 1 |
| AD-17 | Версія за замовчуванням — остання з `deprecated_at IS NULL` |
| AD-18 | Індекс очищення `outbox (published_at)` |
| AD-19 | Області `management:*` вилучено |
| LG-03 | `DrainDisabled` викликається з вилучення, ручного вимкнення, FUN-06.3 і вилучення середовища |
| LG-04 | `Postpone` в алгоритмі 3 замість однойменного `Defer`; `Msg` містить `ordering_seq` |
| LG-05 | Вимкнення endpoint-а воркером збільшує `version`, `routing_config_version`, пише `audit_log` |
| LG-06 | `delivery_tasks.traceparent`; `Msg.traceparent` передається в `WebhookTransport.Post` |
| LG-07 | `ordered` незмінне після створення; replay присвоює новий `ordering_seq` |
| LG-08 | Ваги середовищ оновлюються з кешу за `routing_config_version`; `suspended` і `deleting` — 403 на прийомі |
| LG-09 | Інваріант «одна репліка-власник endpoint-а» (Kafka — ключ, RabbitMQ — `x-consistent-hash`) |
| LG-10 | Перевірка `rate_limit_per_s ≠ NULL` |
| LG-11 | `replayDlqTask` — 409 для вимкненого endpoint-а і стертої події |
| X-04 | `last_success_at` оновлюється не частіше 1 раз/хв |
| X-06 | Обмеження тіла вебхука задокументовано в `receiveWebhook` |
| X-07 | `attempt` — кількість захоплень, інкремент у `Claim` |
| X-05 | Не виправлено свідомо: операції для `users`, `memberships`, `audit_log` і читання `json_schema` поза MVP; користувачів і членства заповнює провайдер ідентичності та seed-міграція (зафіксовано в 2.4.6) |

### 2.7.4. Повторна перевірка і другий раунд виправлень

| ID | Розбіжність, внесена першим раундом або залишена | Усунення |
| --- | --- | --- |
| N-01 (В) | `Claim`, `MoveToDlq`, `DrainDisabled`, `Defer` порушували CHECK «`next_attempt_at` ⇔ `scheduled`», «`park_reason` ⇔ `parked`»; `Defer` без fencing | Обнулення `next_attempt_at` і `park_reason` у кожному переході; `Defer` з умовою `attempt = Msg.n` |
| N-02 | Умови з NULL: `last_success_at < now − 1 хв`, `park_reason ≠ 'circuit_open'` | `IS NULL OR …`, `IS DISTINCT FROM` |
| N-03 | Оренда `locked_until = created_at + 2·T_db` не обмежує транзакцію з кількох запитів | `locked_until = created_at + 10 с`, `transaction_timeout = 5 с` |
| N-04 | Завдання середовищ `suspended` / `deleting` залишалися в буфері алгоритму 3 | Фільтр за статусом вилучено: `deleting` обробляє алгоритм 2 (DLQ і `Ack`), `suspended` зупиняє лише прийом (403) |
| N-05 | `PATCH` міг «оживити» середовище в стані `deleting` | 409 для `deleting`; повторний `DELETE` — 202 без змін |
| N-06 | `auth_membership` потребує середовище, а JWT його не несе | Заголовок `X-Environment-Id` з перевіркою членства |
| N-07 | Права `app_system` і RLS `environments` не визначено | Перелік таблиць `app_system`; політика й права `app_tenant` на `environments` |
| N-08 | MySQL `DATETIME(6)` проти `timestamptz(3)` | `DATETIME(3)` |
| N-09 | Невизначене `p`, `Reason` у вузлі C19, тип `Task` | `p := Msg.endpoint_id`; `Decision.reason`; `Task` — `Msg` алгоритму 2 |
| N-10 | `ReleaseNextOrdered` не додавав завдання до індексу розкладу | `ScheduleIndex.Add` після фіксації |
| N-11 | UNIQUE підписок відсутній у плані індексів | Рядок у 2.4.3 і відображення для MySQL |
| AD-06, AD-07, AD-13, AD-16, LG-08, LG-09, X-04, X-06 (часткові) | Неповне відображення індексів MySQL, точність `Timestamp`, `disable_notified_at`, `DEFAULT` підписок і лімітів, `suspended`, збереження стану CB, `last_used_at`, `event_id` у вебхуку | Доповнено 2.4.2, 2.4.5, OpenAPI (`Timestamp`, `publishEvent`, `updateEndpoint`, `receiveWebhook`) і 2.6 (запис `circuit_open` у `endpoint_state`, single-active-consumer) |

### 2.7.5. Production Readiness Report

| № | Критерій | До | Після |
| --- | --- | --- | --- |
| 1 | Ідентифікатори: `uuid` в API = `uuid` у БД | PASS | PASS |
| 2 | Формат і точність часу | WARN | PASS |
| 3 | Одиниці (с / мс / год / 1/с) | PASS | PASS |
| 4 | ENUM-домени API = БД = алгоритми | FAIL | PASS |
| 5 | Nullable, мінімуми, обов'язковість | WARN | PASS |
| 6 | Довжини й діапазони | PASS | PASS |
| 7 | Оптимістичне блокування (ETag ↔ `version`) | WARN | PASS |
| 8 | Ідемпотентність прийому | FAIL | PASS |
| 9 | Повнота CRUD для Must-вимог | FAIL | PASS |
| 10 | Ізоляція середовищ / RLS | FAIL | PASS |
| 11 | Авторизація й області дії | FAIL | PASS |
| 12 | Індекси під фільтри, keyset і фонові завдання | WARN | PASS |
| 13 | Вихід з кожного стану `delivery_tasks` | FAIL | PASS |
| 14 | Fencing і at-least-once | PASS | PASS |
| 15 | Повтори, DLQ, replay | PASS | PASS |
| 16 | Підпис і ротація секретів | PASS | PASS |
| 17 | Наскрізне трасування W3C | WARN | PASS |
| 18 | Справедливість DRR і ваги з API | FAIL | PASS |
| 19 | Ретранслятор: лідерство, тайм-аути | FAIL | PASS |
| 20 | Bulkhead / Circuit Breaker у кількох репліках | WARN | PASS |
| 21 | Вимкнення, вилучення endpoint-а і DLQ | WARN | PASS |
| 22 | Строк зберігання і GDPR-стирання | WARN | PASS |
| 23 | Контракт помилок 409 / 412 / 422 / 428 / 503 | WARN | PASS |
| 24 | Переносність MySQL / MongoDB | WARN | PASS |
| 25 | Узгодженість підпрограм між алгоритмами | WARN | PASS |
| 26 | API для допоміжних сутностей (`users`, `memberships`, `audit_log`) | — | WARN (поза MVP) |

**Висновок.** Після двох раундів виправлень конфліктів між схемою даних, API-контрактом і алгоритмами, які блокують реалізацію, не залишилося: усі ENUM, типи, одиниці й стани `delivery_tasks` узгоджені, кожна операція API має шлях доступу в БД, кожен атрибут алгоритмів — колонку або поле контракту. Специфікації готові до передачі в розробку (розділ 3). Умови реалізації: контрактний тест RLS «без контексту — 0 рядків», Schemathesis за `openapi.yaml` у CI, інтеграційні тести переходів стану `delivery_tasks` (P1–P7).
