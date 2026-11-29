# sych

**English** · [Українська](README.uk.md)

**A smart fail2ban for web apps. A virtual security employee.**

> **Work in progress.** sych is in early development. There is no release yet,
> and config and commands still change.

`sych` (Ukrainian "сич", a small owl that is awake at night) reads the logs of
your web applications and your CDN edge every few minutes. It finds the rare
targeted attack among scanners and real users with problems, groups what it
finds into cases and tells your team. An LLM explains each case; the rules
decide. It acts only within the policies you write.

Site and demo: <https://sych-sec.github.io/sych/> · Licence: Apache-2.0

<p align="center"><img src="site/img/slack-case.png" width="460" alt="A sych case in Slack: the head message, the LLM note and a status change in the thread"></p>

## What it does

- **Checks on logs and the edge.** Declarative checks over Victoria Logs and
  Cloudflare, with built-in packs for ingress-nginx, Rails and lograge.
- **Cases, not alerts.** Findings about the same actor become one case. New
  findings go to its thread, small things to an hourly digest, and a daily
  summary says that sych runs.
- **Blind is not quiet.** A source that fails or has too few lines is a health
  alert, and its time is checked again. No window is lost.
- **An LLM that explains.** A short note per case (targeted, scanner, or a real
  user's bug) with evidence and proposals. The LLM never changes a level, never
  silences a case and never acts. A person accepts or rejects its proposals.
- **Masked before it leaves.** Tokens, passwords, cookies and e-mail local
  parts are masked before log text reaches an LLM. Its tools are read-only and
  work only on the subjects of the case.
- **Actions within rules** (being built). A time-limited Cloudflare rule, only
  through a policy: dry-run by default, never on your own addresses, and every
  action ends.

## Status

| | |
|---|---|
| **Built** | checks, packs, lists, replay; cases and levels; Slack and webhook notifications with threads, digest and daily summary; health conditions; enrichment; indicator feeds; LLM note with investigator tools; masking; encrypted secrets |
| **Being built** | actions and policies, guardrails, the Cloudflare access rule module ([spec](docs/specs/core/actions.md)) |
| **Planned** | REST API with users, tokens and audit ([spec](docs/specs/core/api.md)); web UI ([spec](docs/specs/core/web.md), [clickable mockup](https://sych-sec.github.io/sych/web/)); a chat bot in the case thread; autonomy levels; a release with an image and deploy files ([backlog](docs/backlog/README.md)) |

## Quick start

Needs Go 1.26. There is no release yet, so you build from source.

    go install github.com/sych-sec/sych/cmd/sych@latest
    cp examples/config.yaml config.yaml          # edit sources, checks and notifiers
    sych packs list                               # built-in packs: params and checks
    sych checks test --config config.yaml --check rails-5xx-per-ip --window 60m   # one check, nothing stored
    sych replay --config config.yaml --from 2026-11-25T18:00:00Z --to 2026-11-25T20:00:00Z   # all checks, nothing sent
    sych notify test --config config.yaml --notifier slack-main --samples         # every message kind, sample data
    sych serve --config config.yaml --db sych.db

`sych run` and `sych replay` exit 3 when they printed any `health` line (a
blind or failing source, a failing check).

## How it works

One Go binary and one SQLite file. `sych serve` runs a tick every `interval`;
the other sub-commands run one job and exit.

```
scheduler ─► runner ─► enrich ─► case engine ─► outbox ─► dispatcher ─┬─► investigator (LLM)
  (tick)     (checks)            (group, level)  (one tx)   (retry)    └─► notifier
store: SQLite (findings, marks, cases, outbox, health, secrets)
```

The tick writes findings, cases and the work to do in one transaction. Slow
work (the LLM, Slack) runs after the commit. See
[docs/specs/overview.md](docs/specs/overview.md).

## Modules

| Kind | Modules |
|---|---|
| Sources | `victorialogs`, `cloudflare` |
| Packs | `ingress-nginx`, `rails`, `lograge`, `cloudflare` |
| Notifiers | `slack`, `webhook` |
| LLM | `anthropic` (Anthropic API, Vertex AI, Amazon Bedrock) |
| Investigators | `case-history`, `ioc-match`, `subject-activity`, `ip-owner`, `rdap`, `exec`, and the Cloudflare edge |
| Feeds | `ioc-feed` |
| Actions | `cloudflare-access-rule` (being built) |

A module knows nothing about cases, levels or guardrails. The interfaces in
`module/` and the fakes in `sychtest/` are a public contract
([module API](docs/specs/core/module-api.md)).

## Documentation

- [User guide](docs/guide/README.md): config, packs, secrets, cases, feeds,
  the LLM note, notifications.
- [Specification](docs/specs/README.md): what sych does and must do. Start
  with the [overview](docs/specs/overview.md) and the
  [constitution](docs/specs/CONSTITUTION.md).
- [Backlog](docs/backlog/README.md): known work that is not done.
- [Contributing](CONTRIBUTING.md): a change starts with spec rows.
- [Site and demo](https://sych-sec.github.io/sych/): Slack messages, CLI output
  and the planned web UI. Source in [`site/`](site/README.md).
