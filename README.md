# project-memory — Strategic Memory Skill for Claude Code

A lightweight skill that gives Claude Code **persistent strategic memory** across sessions: architectural decisions, project vision, open blockers, and monthly progress — the things Claude Code's built-in auto-memory (`MEMORY.md`) does **not** capture.

## The Problem

Claude Code's built-in `MEMORY.md` remembers *technical* things: build commands, code patterns, your preferences. But it does not remember:

- **Why** you made an architectural decision
- What the project's vision and current focus are
- What questions are still unresolved
- What happened last month

So every new session starts with you re-explaining the project. That costs your time and your tokens.

## The Solution

A hierarchical memory structure with strict token budgets:

```
project-root/
├── CLAUDE.md                  ← project "soul" (auto-loaded, < 80 lines)
├── MEMORY.md                  ← Claude's auto-memory (untouched)
├── .claude/rules/
│   └── memory-protocol.md     ← session start/end rules
└── memory/
    ├── decisions.md           ← decisions + reasoning (append-only)
    ├── open-questions.md      ← unresolved blockers
    ├── YYYY-MM.md             ← monthly summaries (max 150 tokens)
    ├── weekly/                ← weekly details (on demand)
    └── daily/                 ← session logs (gitignored, on demand)
```

Claude loads **only what the current task needs** — never everything at once.

## Install

```bash
mkdir -p .claude/skills/project-memory
curl -o .claude/skills/project-memory/SKILL.md \
  https://raw.githubusercontent.com/ImpartialTruth/project-memory-skill/main/SKILL.md
```

Or just copy `SKILL.md` into `.claude/skills/project-memory/` in your project.

## Usage

**First time:**
```
> set up memory for this project
```
Claude creates the folder structure and asks you to fill in the soul block.

**End of every session:**
```
> save session
```
Claude updates decisions, blockers, and logs.

**Next session:** Claude loads context automatically. No re-explanation needed.

## Automation (Hooks)

The `hooks/` folder contains ready-to-use Claude Code hooks that solve the biggest weakness — forgetting to save:

- **SessionEnd hook** — if you forget "save session", creates a pending marker
- **SessionStart hook** — next session, Claude sees the marker and processes the missed session retroactively

Install: copy `hooks/*.sh` to `.claude/hooks/`, merge `hooks/settings.json` into `.claude/settings.json`. Or just say "set up memory for this project" — Claude offers to install them.

**No session is ever silently lost.**

## What It Does NOT Do

Honesty section — read before installing:

- ⚠️ Without hooks installed, you must say "save session" manually. With hooks — missed sessions are caught next time.
- ❌ It does not replace MEMORY.md — it complements it.
- ❌ Memory quality depends on Claude's summaries. Garbage in, garbage out.
- ❌ It is not a RAG system. For 100k+ line histories you need a real vector DB.

## Testing

See [EVAL.md](EVAL.md) — 10 scenarios to verify the skill works in your setup.
Production-ready bar: 9/10 PASS.

## License

MIT
