# Gene / griffithee

I build personal AI agent systems and use them daily. Not demos: tools that
run on a schedule, message me first, and do real work while I'm doing
something else.

## The system

Four agents share one git repo as working memory, hand work to each other
through structured handoff files, and get dispatched automatically by a
watcher:

- **Hermes** — Telegram gateway. Delivers prompts, captures replies, runs cron.
- **Grok** — strategy and architecture sessions.
- **Claude Code** — implementation, orchestration, git.
- **Codex** — bounded code-generation subtasks.

How it fits together, with a live delegation-chain visualizer:
**[griffithee.github.io](https://griffithee.github.io)**

## Built with it

- **SaveWisdom** — daily reflection coach over Telegram. Running in production.
- ***No Longer Average*** — published short book (working title was
  "The Discipline of Enough"). Writing loop closed.
- **A quant trading system** — Wheel primary; trend stacks shelved after
  post-cost backtests. Paper sim and journaling.
- **tax-autofill** — fills a 1040 workbook from tax document scans, human
  review gates included. Seasonal prototype.
- **[Evolution Arena](https://griffithee.github.io/game.html)** — 40 neural-net
  agents learning via genetic algorithm in vanilla JS. Prior Galaga build archived
  at [galaga.html](https://griffithee.github.io/galaga.html).

The common thread: agents handle logistics, I handle judgment.

Public GitHub is intentionally thin. The live systems are private by design.
