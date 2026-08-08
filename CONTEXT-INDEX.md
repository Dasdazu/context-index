# Context Index

Master routing file for John's active threads. Read this first; pull the linked
thread file only when the current task touches that thread. Keep this file thin —
detail belongs in the thread files, not here.

Last updated: 2026-08-09

---

## Active threads

| Thread | File | Status | One-line state |
|---|---|---|---|
| Takso SaaS build | [threads/TAKSO.md](threads/TAKSO.md) | Active | PIPE concept + 22-outcome schema in development; see file for build state |
| University Capstone (cyber security) | [threads/CAPSTONE.md](threads/CAPSTONE.md) | Active | Two groups briefed on PIPE — identity/data architecture (Grp 1), crypto integrity/access control (Grp 2); ~6 weeks remaining |
| Industry Training Course | [threads/INDUSTRY-TRAINING.md](threads/INDUSTRY-TRAINING.md) | Placeholder | Not yet populated |
| Research | [threads/RESEARCH.md](threads/RESEARCH.md) | Active | Draft 4 of "Takso as a Structured Knowledge Base for Understanding Human Values" complete (.md + .docx); circulating to colleagues next |

---

## How to use this file (for Claude)

1. On a new task, check which thread(s) it belongs to.
2. Open only the relevant thread file(s) — don't load all of them by default.
3. If the task spans threads (e.g. capstone brief draws on Takso's PIPE concept),
   pull both, but note in the response which parts came from which thread.
4. If genuinely uncertain which thread applies, or the detail isn't in the thread
   file, ask John rather than guessing — and consider searching past conversations.
5. This index and the thread files are a *summary layer*. For exact prior wording,
   decisions, or code, prefer searching past chats or the relevant project repo
   (e.g. Takso's own HANDOFF.md for session-level dev state).

## Relationship to other context tools

- **HANDOFF.md** (in the Takso repo) — device-to-device sync for live Claude Code
  sessions on that specific codebase. Session-level, not summary-level.
- **This repo** — durable, cross-thread summary. Survives across projects and
  outlives any single coding session.
- **Claude's memory / past-chat search** — background summary + full-text search
  over actual conversation history. Complements but doesn't replace this repo,
  since this repo is human-curated and versioned.
