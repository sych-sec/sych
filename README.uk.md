# sych

[English](README.md) · **Українська**

**Розумний fail2ban для вебзастосунків. Віртуальний співробітник безпеки.**

> **У розробці.** sych на ранньому етапі. Релізу ще немає, конфіг і команди
> ще змінюються.

`sych` (від «сич», маленька сова, яка не спить уночі) кожні кілька хвилин
читає логи ваших вебзастосунків і дані з CDN. Серед сканерів і справжніх
користувачів із проблемами він знаходить рідкісну цілеспрямовану атаку,
групує знахідки в кейси й повідомляє команду. LLM пояснює кожен кейс, а
рішення ухвалюють правила. Діє sych лише в межах політик, які ви написали.

Сайт і демо: <https://sych-sec.github.io/sych/uk.html> · Ліцензія: Apache-2.0

Документація, специфікація й повідомлення інструмента — англійською.

<p align="center"><img src="site/img/slack-case.png" width="460" alt="Кейс sych у Slack: головне повідомлення, нотатка LLM і зміна статусу в треді"></p>

## Що він робить

- **Перевірки логів і CDN.** Декларативні checks для Victoria Logs і
  Cloudflare, з готовими packs для ingress-nginx, Rails і lograge.
- **Кейси, а не алерти.** Знахідки про одного актора стають одним кейсом.
  Нові знахідки йдуть у його тред, дрібниці — у щогодинний digest, а щоденне
  зведення показує, що sych працює.
- **Сліпота — це не тиша.** Джерело, яке не відповідає або дає замало рядків,
  — це health-алерт, і його час перевіряється ще раз. Жодне вікно не губиться.
- **LLM, який пояснює.** Коротка нотатка до кожного кейсу (цілеспрямована
  атака, сканер чи баг у справжнього користувача) з доказами й пропозиціями.
  LLM ніколи не змінює рівень, не приглушує кейс і нічого не робить сам.
  Його пропозиції приймає або відхиляє людина.
- **Маскування до відправки.** Токени, паролі, cookies і локальні частини
  e-mail маскуються, перш ніж текст логів потрапить до LLM. Його інструменти
  лише читають і працюють тільки з суб'єктами цього кейсу.
- **Дії в межах правил** (в роботі). Правило Cloudflare з обмеженим часом,
  лише через політику: за замовчуванням dry-run, ніколи на ваших адресах, і
  кожна дія має кінець.

## Статус

| | |
|---|---|
| **Зроблено** | checks, packs, списки, replay; кейси й рівні; сповіщення в Slack і webhook з тредами, digest і щоденним зведенням; health-стани; збагачення; фіди індикаторів; нотатка LLM з інструментами розслідування; маскування; зашифровані секрети |
| **В роботі** | дії й політики, запобіжники, модуль правил доступу Cloudflare ([специфікація](docs/specs/core/actions.md)) |
| **Заплановано** | REST API з користувачами, токенами й аудитом ([специфікація](docs/specs/core/api.md)); web UI ([специфікація](docs/specs/core/web.md), [клікабельний макет](https://sych-sec.github.io/sych/web/)); чат-бот у треді кейсу; рівні автономії; реліз з образом і файлами для розгортання ([backlog](docs/backlog/README.md)) |

## Швидкий старт

Потрібен Go 1.26. Релізу ще немає, тож збирайте з коду.

    go install github.com/sych-sec/sych/cmd/sych@latest
    cp examples/config.yaml config.yaml          # змініть джерела, checks і notifiers
    sych packs list                               # вбудовані packs: параметри й checks
    sych checks test --config config.yaml --check rails-5xx-per-ip --window 60m   # один check, нічого не зберігає
    sych replay --config config.yaml --from 2026-11-25T18:00:00Z --to 2026-11-25T20:00:00Z   # усі checks, нічого не надсилає
    sych notify test --config config.yaml --notifier slack-main --samples         # усі види повідомлень на прикладах
    sych serve --config config.yaml --db sych.db

`sych run` і `sych replay` виходять з кодом 3, коли вивели хоч один рядок
`health` (сліпе джерело чи джерело з помилкою, check з помилкою).

## Як це працює

Один бінарник на Go і один файл SQLite. `sych serve` запускає tick кожен
`interval`; інші підкоманди роблять одну роботу й завершуються.

```
scheduler ─► runner ─► enrich ─► case engine ─► outbox ─► dispatcher ─┬─► investigator (LLM)
  (tick)     (checks)            (group, level)  (one tx)   (retry)    └─► notifier
store: SQLite (findings, marks, cases, outbox, health, secrets)
```

Tick записує знахідки, кейси й роботу, яку треба зробити, в одній
транзакції. Повільна робота (LLM, Slack) іде після коміту. Див.
[docs/specs/overview.md](docs/specs/overview.md).

## Модулі

| Вид | Модулі |
|---|---|
| Джерела | `victorialogs`, `cloudflare` |
| Packs | `ingress-nginx`, `rails`, `lograge`, `cloudflare` |
| Notifiers | `slack`, `webhook` |
| LLM | `anthropic` (Anthropic API, Vertex AI, Amazon Bedrock) |
| Інструменти розслідування | `case-history`, `ioc-match`, `subject-activity`, `ip-owner`, `rdap`, `exec` і дані Cloudflare |
| Фіди | `ioc-feed` |
| Дії | `cloudflare-access-rule` (в роботі) |

Модуль нічого не знає про кейси, рівні чи запобіжники. Інтерфейси в
`module/` і фейки в `sychtest/` — це публічний контракт
([module API](docs/specs/core/module-api.md)).

## Документація (англійською)

- [Посібник користувача](docs/guide/README.md): конфіг, packs, секрети,
  кейси, фіди, нотатка LLM, сповіщення.
- [Специфікація](docs/specs/README.md): що sych робить і що мусить робити.
  Почніть з [огляду](docs/specs/overview.md) і
  [конституції](docs/specs/CONSTITUTION.md).
- [Backlog](docs/backlog/README.md): відома робота, яку ще не зроблено.
- [Як долучитися](CONTRIBUTING.md): зміна починається з рядків специфікації.
- [Сайт і демо](https://sych-sec.github.io/sych/uk.html): повідомлення Slack,
  вивід CLI і запланований web UI. Код сайту — у [`site/`](site/README.md).
