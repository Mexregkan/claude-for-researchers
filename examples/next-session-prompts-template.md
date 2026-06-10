# next-session-prompts.md

<!--
PURPOSE: Session continuity across Claude Code conversations.

HOW TO USE:
- TOP SECTION: Keep the 1-3 most important upcoming tasks here, written as
  self-contained prompts you can paste into a new Claude session.
  Good prompts include: the goal, why it matters, what's already known,
  what success looks like, and which file/section to edit.

- DONE LOG: Move completed tasks here with a date and a one-line result.
  This is the durable project record. CLAUDE.md is the current-state snapshot.

DISCIPLINE: Before ending each session, update the top section. Five minutes
of writing now saves 30 minutes of re-orientation next session.
-->

---

## Prompt A — [SHORT DESCRIPTIVE NAME] ← NEXT

**Context:**
[One paragraph. What is the mathematical/scientific situation? What was the
last result? Why is this the next thing to do?]

**What to do:**
[Precise instruction. Name the file, the section, the equation. Don't say
"work on the period series" — say "compute the third coefficient of the period series
using eq (defK) in sec:period of manuscript.tex, then update brief.tex §4 to match."]

**Success criterion:**
[What does done look like? A number, a passing test, a compiled document,
a specific sentence written?]

**Files involved:** `manuscript.tex`, `brief.tex`, `numerics/script.py`

---

## Prompt B — [NEXT AFTER A]

[Same structure as Prompt A]

---

## Tooling reminders
<!-- Anything Claude should check at session start: venv path, model to use, etc. -->

- Run scripts as: `numerics/venv/bin/python numerics/<script>.py`
- Compile: `pdflatex -interaction=nonstopmode manuscript.tex` (twice for TOC)
- Check run log: `tail -f numerics/run.log`

---
---

# DONE

<!-- Completed tasks, most recent first. -->

### [DATE] — [Task name]
**Result:** [One-line summary of what was found/built/proved]
**Files changed:** [list]
**Notes:** [Anything surprising, any caveat, any correction to earlier results]

---

### [DATE] — [Task name]
...
