# Quick Revision

**Purpose:** Refresh important ideas in 5–10 minutes **after** learning them. These pages are not substitutes for full lessons, practice labs, or independent assessment.

## Where should I start?

| Goal | Read |
| --- | --- |
| Learn Pillar 1 from the beginning | [Beginner-friendly Pillar 1 study guide](../pillars/01-requirements-and-estimation/guided-capacity-notes.md) |
| Recall capacity calculations | [Formula cheat sheet](formulas.md) |
| Make a design decision | [Architecture decision guide](architecture-cheatsheet.md) |
| Avoid recurring errors | [Common mistakes](common-mistakes.md) |
| Prepare for interviews | [Interview questions](interview-questions.md) |
| Practice a full design | [Case studies](../case-studies/README.md) |

## Pillar 1: five-minute recall

1. **FR** = what users can do; **NFR** = how well the system works; **constraint** = a limit; **assumption** = an unverified planning input.
2. **Average RPS** describes typical demand; **peak RPS** describes a busy period. Do not size only for averages.
3. **Planned load/server** = safe capacity × target utilization. Round the required server count **up**.
4. **Failure planning** means recalculating capacity with failed instances removed.
5. **Trade-offs** require explaining why the chosen design meets requirements without unnecessary cost.

**TaskSpace recall:** 80 average RPS × 3 peak factor = 240 peak RPS. At 100 safe RPS/server and an 80% target, three healthy servers are required; tolerating one failed server means provisioning four.

## How to use this folder

- **After a lesson:** Spend five minutes recalling formulas and decisions without looking.
- **Before a lab:** Check common mistakes; do not copy a worked answer into your independent submission.
- **Before an interview:** Explain one trade-off aloud and justify it with assumptions.
- **After completing a pillar:** Add only genuinely useful revision points. Avoid duplicating entire chapters.

**Progress:** Pillar 1 guided practice is complete (16/16), but the TaskSpace lab and independent assessment are pending. **0/12 pillars are independently verified.** Other cross-pillar entries are reference material, not claims of completed learning.

[View verified progress and evidence requirements](../PROGRESS.md).
