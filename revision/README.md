# Quick Revision

**Purpose:** Refresh important ideas in 5–10 minutes **after** learning them. These pages are not substitutes for full lessons, practice labs, or independent assessment.

## Where should I start?

| Goal | Read |
| --- | --- |
| Learn Pillar 1 from the beginning | [Beginner-friendly Pillar 1 study guide](../pillars/01-requirements-and-estimation/notes.md) |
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

**Example from an earlier worksheet (not the final assessed lab):** 80 average RPS × 3 peak factor = 240 peak RPS. At 100 safe RPS/server and an 80% target, three healthy servers are required; tolerating one failed server means provisioning four.

**Final assessed TaskSpace scenario:** 240 peak RPS, 60 CPU-safe RPS/server, so 4 healthy servers or **5 for one-server failure tolerance**. The database is limited to 200 operations/s, so the 240 RPS spike needs DB load reduction or increased DB capacity.

## How to use this folder

- **After a lesson:** Spend five minutes recalling formulas and decisions without looking.
- **Before a lab:** Check common mistakes; do not copy a worked answer into your independent submission.
- **Before an interview:** Explain one trade-off aloud and justify it with assumptions.
- **After completing a pillar:** Add only genuinely useful revision points. Avoid duplicating entire chapters.

**Progress:** Pillar 1 guided practice (16/16), TaskSpace design lab (50/50), and EventFlow independent assessment (94/100) have passed. **1/12 pillars has passed its learning/design assessment; TaskSpace implementation remains unverified.** Other cross-pillar entries are reference material, not claims of completed learning.

[View verified progress and evidence requirements](../PROGRESS.md).
