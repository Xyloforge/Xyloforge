# Xyloforge

Backend engineer · Cambodia (UTC+7)

I work mostly in **Go and TypeScript** on payment systems. The interesting part is what happens when something fails halfway: a retry after the money already moved, a duplicate request, a callback that arrives late, a record that has to match at the end of the day.

I also build **test automation where AI agents drive real Android and iOS phones**, and the evaluation that decides whether their results can be trusted.

## What I work on

- **Payment workflows**: withdrawal and callback handling that tells a failed request apart from a failure *after* the payment was saved, so each one can be retried or escalated correctly.
- **Business rules under test**: reward and refund logic in Go with regression tests on the edge cases (time windows, tiers, cancellations), so behavior stays the same through a rewrite.
- **AI evaluation for QA**: scoring agent results against fixed expected answers, flagging results that change between repeat runs, and keeping paid runs inside a budget.
- **Device scheduling**: sharing a fleet of test phones between evaluation runs and everyday QA jobs without starving either.

## Public work

| Project | What it is |
| --- | --- |
| [go-dletter](https://github.com/Xyloforge/go-dletter) | Go library that records failed work to disk and replays it later with backoff and a progress checkpoint |
| [obsidian-gdrive-sync](https://github.com/Xyloforge/obsidian-gdrive-sync) | Note-vault sync with Google Drive: three-way merge, conflict copies, mass-delete guard, fake-Drive test suite |
| [claude-game-skills](https://github.com/Xyloforge/claude-game-skills) | Skills for AI coding agents that build browser games: game feel, playtest bots, phone performance checks |
| [termi](https://github.com/Xyloforge/termi) | Terminal setup (Alacritty, tmux, Zsh) with session checkpoints and recovery |
| [Poros](https://github.com/Xyloforge/Poros) | Go prototype for UDP rooms, peer discovery and message relay, with loopback tests |
| [postgres-visualizer](https://github.com/Xyloforge/postgres-visualizer) | Browser tool that turns PostgreSQL DDL into an interactive ER diagram |

## Tools I use day to day

Go · TypeScript · Vue · Python · PostgreSQL · Redis · Docker · Flutter
