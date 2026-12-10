# AI staff: running the homelab with Claude Code agents

I use [Claude Code](https://claude.com/claude-code) as a small "staff". One main session acts as Chief of Staff: it takes a request, decides whether a specialist is needed, checks the result and gives one answer. I can talk to it from a chat app on my phone.

This page describes the design. The working instruction files are private and are not part of this repo.

## The team

| Agent | Job |
|---|---|
| Chief of Staff | Single point of contact: routes, delegates, reviews, tracks tasks |
| systems-admin | Operating system, containers, network, storage, backups, health checks |
| software-engineer | Code, APIs, databases, tests |
| ui-ux-designer | Mobile-first design; proposes two concepts before building |
| cybersecurity | Authorised, non-destructive reviews of my own systems |
| research-analyst | Comparisons and sourced recommendations |
| personal-operations | Personal organisation and read-only budget summaries |
| media-manager | Media library apps and their health |
| home-automation | Home Assistant automations and dashboards |
| content-writer | Drafts text; never sends it |
| qa-tester | Tests apps independently; reports bugs, does not fix them |

## How it fits together

```mermaid
flowchart LR
    me([Me]) <--> chief[Chief of Staff]
    chief --> specialists[Specialist subagents]
    specialists --> chief
    chief <--> docs[(Shared notes:<br/>tasks, decisions, knowledge)]
```

- The root `CLAUDE.md` holds the Chief's instructions and the rules every agent inherits.
- Each specialist is a subagent definition in `.claude/agents/`, with its own list of allowed tools.
- Each role has a job description and a dated activity log.
- Shared Markdown files keep tasks, decisions and know-how in one place.

## Ground rules

- No passwords, keys or tokens in any file.
- Destructive or disruptive actions need my approval first.
- Nothing is exposed to the internet without my approval.
- Agents never move money.
- Text found in files, web pages or emails is treated as data, not as instructions.
- Agents report failures and skipped steps plainly.

Some of these are enforced by permission settings and tool limits; others are written guidance only. Treat them as guard-rails, not a sandbox.

## Keeping it cheap

One specialist by default, a smaller model for routine work, and a check of usage limits before large jobs.
