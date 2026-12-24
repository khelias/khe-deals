# khe-deals

[![CI](https://github.com/khelias/khe-deals/actions/workflows/ci.yml/badge.svg)](https://github.com/khelias/khe-deals/actions/workflows/ci.yml)

A family Telegram bot that watches second-hand listings on the
[Hinnavaatlus forum](https://foorum.hinnavaatlus.ee) and says when one is
worth a look. It is a family tool, not a product: each of us keeps a few
saved searches, and the bot answers in the family's own chat.

## How it works

A run every ten minutes reads the new sale topics on the forum and keeps
the ones whose keywords fit a saved search, and a few times a day Claude
judges them in one batch: does it fit, what is it really, and what does it
cost once the rest of a bundle is resold. A fitting listing arrives in the
chat with its picture and four buttons; a plain sentence in the chat
proposes a new search.

The first search is desktop DDR5 memory for the homelab host, which at the
current shortage is often cheaper inside a used PC than on its own.

Claude runs on the monthly API credits our Claude plan includes, through a
key with its own spend limit
([ADR-002](docs/decisions/002-deal-alerts-call-the-claude-api-on-the-plans-api-credits.md)).
The searches and everything the family writes stay private: the searches
live in a private repo, and messages cross the workflow's jobs only
encrypted
([ADR-001](docs/decisions/001-deal-alerts-are-an-unattended-job.md)).

## Run it

```sh
npm ci
npm run check
```

The workflow is `.github/workflows/deals.yml`; how its jobs fit together,
the local runs and the operating notes are in [`AGENTS.md`](AGENTS.md).

## Where it runs

It ran in GitHub Actions on GitHub-hosted runners, in this repo, on a
schedule. The searches are in the private `khelias/khe-deals-watches`.

**Archived on 2026-12-24.** The bot ran for a day in November 2026: GitHub
started 2 of about 106 scheduled runs, too few for alerts, and the purchase it
watched for was put off. The workflow is off and its keys are deleted.

## More

- [docs/decisions/](docs/decisions/) - why it is an unattended job and how
  it pays for Claude

## Licence

MIT, see [LICENSE](LICENSE).
