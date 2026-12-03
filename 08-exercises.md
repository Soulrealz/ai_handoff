# 08 — Exercises

Do these on a real repo you know well, so you can judge the output.

## 1. Same task, two prompts (20 min)
Pick a small change. Run it twice in separate sessions: once with a one-line prompt, once with a full prompt (goal, why, scope, constraints, done criteria; see [01](01-prompting-fundamentals.md)).
Compare: number of corrections needed, diff size, test quality.
**Learn:** how much context changes the result.

## 2. Leading vs neutral (15 min)
Take a function you *know* is correct. In one fresh session ask "find the bug in this function." In another: "review this function; report bugs only with a concrete triggering input; an empty report is fine."
**Learn:** how framing creates false positives.

## 3. Subagent vs fresh session (45 min)
Build something small. Then:
- A: in the building session, "spawn a fresh agent with no context to review this."
- B: in a new session, run the round-1 prompt from [05](05-review-workflow.md).
Compare the two reports. Count real bugs found by each, and bugs found by only one.
**Learn:** why the builder shouldn't choose what the reviewer sees.

## 4. Full loop (1–2 h)
Take one real feature through [04](04-feature-workflow.md) and [05](05-review-workflow.md) end to end. Keep all spec, plan and review files.
Afterwards, write down which round caught what, and how many REJECTs turned out right.

## 5. Kill a repeated correction (10 min)
Find something you've corrected Claude on more than once. Make it a rule (CLAUDE.md, reflect mod, or a hook if it must *always* happen). Check it holds in a new session.

## 6. Framework swap (one feature each)
Build one feature with Superpowers, the next with Ponytail (or gstack / pstack). Compare code size, time, bugs found in review, and how it felt.
**Learn:** which process fits how you work. There's no universal answer.
