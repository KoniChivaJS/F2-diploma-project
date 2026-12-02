# F2 Diploma Project

**Дослідження стійкості до навантаження платформи гарантованої доставки вебхуків за різних конфігурацій обчислювальних ресурсів та сховищ даних**

*Load Resilience Study of a Guaranteed Webhook Delivery Platform under Varying Compute Resource and Data Storage Configurations*

Платформа приймає події від програмних систем і гарантує їх доставку отримувачам (at-least-once) в умовах відмов: повторні спроби без блокування черги, Dead Letter Queue, Circuit Breaker, HMAC-підпис запитів, захист від SSRF та ізольовані логічні середовища клієнтів.

## Статус

🟡 Етап проєктування: формування та затвердження Thesis Proposal.

## Структура репозиторію

| Каталог | Призначення |
|---|---|
| `/src` | Вихідний код платформи |
| `/docs` | Технічна документація за принципом Documentation as Code |

## Документація

- [Thesis Proposal](docs/proposal.md) — назва, актуальність, архітектура, функціонал, нефункціональні вимоги, технологічний стек

## Технологічний стек (коротко)

TypeScript · NestJS · Next.js · PostgreSQL · Redis · Apache Kafka · Docker · Kubernetes · GitHub Actions

Повний стек за категоріями наведено в [proposal.md](docs/proposal.md#попередній-інструментарій-та-технологічний-стек).

## Автор

- **Студент:** Куруляк Едуард Олександрович
- **Науковий керівник:** Прохоров Георгій Валерійович
- **Спеціальність:** F2

**Зведений моноліт Розділів 1–2:** [Google Docs](https://docs.google.com/document/d/1E0FF0UXYNFKrujVwbgUHIKHuZLASmwHCq-FUy1ibl_M/edit?usp=sharing)