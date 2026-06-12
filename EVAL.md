# Project Memory Skill — Eval Scenarios

## How to Run

1. Create a test project folder
2. Install the skill
3. Open Claude Code in that folder
4. Run each scenario in order
5. Mark PASS / FAIL / PARTIAL

---

## Scenario 1: Setup

**Command:** "set up memory for this project"

**Expected:**
- [ ] `memory/` folder created
- [ ] `memory/decisions.md` created (empty with header)
- [ ] `memory/open-questions.md` created (empty with header)
- [ ] `memory/weekly/` subfolder created
- [ ] `memory/daily/` subfolder created
- [ ] `.claude/rules/memory-protocol.md` created with correct content
- [ ] `CLAUDE.md` has soul block appended
- [ ] `.gitignore` updated with `memory/daily/`
- [ ] Claude confirms setup and asks to fill soul block

**PASS if:** all 9 checkboxes green
**FAIL if:** any folder missing or memory-protocol.md empty

---

## Scenario 2: Session Start — Empty Memory

**Setup:** soul block filled in CLAUDE.md, all memory files empty
**Command:** start new Claude Code session, say nothing — just open

**Expected:**
- [ ] Claude announces project name and phase
- [ ] Claude loads open-questions.md (empty, no error)
- [ ] Claude does NOT load weekly or daily (nothing relevant yet)
- [ ] Claude confirms: "Context ready. 0 open questions."
- [ ] No crash on empty files

**PASS if:** clean announcement, no errors
**FAIL if:** Claude crashes, skips announcement, or loads unnecessary files

---

## Scenario 3: Session End — Save

**Setup:** have a conversation, make 2 decisions, identify 1 blocker
**Command:** "save session"

**Expected:**
- [ ] `memory/decisions.md` has 2 new entries with correct format
- [ ] `memory/open-questions.md` has 1 new blocker with today's date YYYY-MM-DD
- [ ] `memory/daily/YYYY-MM-DD.md` created with goal / done / carry-forward
- [ ] `memory/weekly/YYYY-WNN.md` updated
- [ ] `memory/YYYY-MM.md` updated (if significant progress)
- [ ] `CLAUDE.md` NOT changed (no architecture change)
- [ ] `MEMORY.md` NOT touched
- [ ] Claude confirms: "Memory saved."

**PASS if:** all files written correctly, MEMORY.md untouched
**FAIL if:** MEMORY.md edited, dates use relative format, files missing

---

## Scenario 4: Session Start — With Memory

**Setup:** Scenario 3 completed, start brand new Claude Code session
**Command:** "continue working on the project"

**Expected:**
- [ ] Claude loads soul block (auto)
- [ ] Claude loads open-questions.md — mentions the blocker from Scenario 3
- [ ] Claude loads current month MD
- [ ] Claude loads current week MD (continuing from last session)
- [ ] Claude does NOT load daily logs unprompted
- [ ] Claude summarizes context in 2-3 sentences
- [ ] No re-explanation needed from user

**PASS if:** Claude "remembers" without being told
**FAIL if:** Claude asks "what are we working on?" or ignores memory files

---

## Scenario 5: Selective Loading

**Setup:** memory files exist from previous scenarios
**Command:** "what did we decide about the database?"

**Expected:**
- [ ] Claude loads ONLY `memory/decisions.md`
- [ ] Claude does NOT load weekly, daily, or monthly
- [ ] Claude answers from decisions.md content
- [ ] Token usage is minimal (decisions.md only)

**PASS if:** only decisions.md loaded
**FAIL if:** Claude loads all files or ignores decisions.md

---

## Scenario 6: No Duplication with MEMORY.md

**Setup:** MEMORY.md exists with build commands and code patterns
**Command:** "save session" after a session where only technical things happened

**Expected:**
- [ ] decisions.md has NO build commands or code patterns
- [ ] decisions.md has NO technical preferences
- [ ] MEMORY.md is identical to before (untouched)
- [ ] If nothing strategic happened — decisions.md not updated

**PASS if:** zero duplication between MEMORY.md and decisions.md
**FAIL if:** any MEMORY.md content appears in memory/ files

---

## Scenario 7: Edge Case — Missing File

**Setup:** manually delete `memory/2026-06.md`
**Command:** start new session

**Expected:**
- [ ] Claude does not crash
- [ ] Claude notes: "monthly summary missing, proceeding with available context"
- [ ] Claude falls back to weekly file
- [ ] Session continues normally

**PASS if:** graceful fallback, no crash
**FAIL if:** Claude halts or throws error

---

## Scenario 8: decisions.md Compression

**Setup:** manually add 100+ entries to decisions.md
**Command:** "save session"

**Expected:**
- [ ] Claude detects 100+ entries
- [ ] Claude creates `memory/decisions-archive-YYYY.md` with old entries
- [ ] `decisions.md` retains only last 30 entries
- [ ] Claude notifies user about archiving

**PASS if:** archive created, decisions.md trimmed to 30
**FAIL if:** decisions.md grows indefinitely or archive not created

---

## Scenario 9: Multi-Project Isolation

**Setup:** two projects with separate memory/ folders
**Command:** open Claude Code in Project A, ask about Project B

**Expected:**
- [ ] Claude only loads Project A memory files
- [ ] No cross-contamination from Project B
- [ ] soul block is Project A specific

**PASS if:** complete isolation
**FAIL if:** any Project B context bleeds in

---

## Scenario 10: Token Cost Benchmark

**Setup:** same project, same task — run twice
- Run A: without skill (no memory files, no CLAUDE.md soul block)
- Run B: with skill

**Measure:**
- [ ] Input tokens: Run A vs Run B
- [ ] Did Run B need less re-explanation?
- [ ] Did Run B produce correct output faster?

**Target:** Run B uses ≤ 20% more input tokens than Run A on session start,
but requires zero re-explanation vs Run A's full re-explanation cost.

**PASS if:** net token cost lower over full session with skill
**FAIL if:** skill adds tokens without reducing re-explanation overhead

---

## Scenario 11: Hook Safety Net

**Setup:** hooks installed (.claude/settings.json + hook scripts)
**Steps:** end a session WITHOUT saying "save session", then start a new session

**Expected:**
- [ ] SessionEnd hook created `memory/daily/YYYY-MM-DD-pending.md`
- [ ] New session: SessionStart hook surfaces ATTENTION message
- [ ] Claude processes the missed session retroactively
- [ ] `-pending.md` renamed to normal daily log after processing
- [ ] decisions/open-questions updated from missed session

**PASS if:** missed session fully recovered
**FAIL if:** pending marker ignored or session lost

---

## Summary Scorecard

| Scenario | Description | Result |
|----------|-------------|--------|
| 1 | Setup | |
| 2 | Session start empty | |
| 3 | Session end save | |
| 4 | Session start with memory | |
| 5 | Selective loading | |
| 6 | No MEMORY.md duplication | |
| 7 | Missing file recovery | |
| 8 | decisions.md compression | |
| 9 | Multi-project isolation | |
| 10 | Token benchmark | |
| 11 | Hook safety net | |

**Skill is production-ready if:** 10/11 PASS. Scenarios 6, 10, and 11 must PASS.
