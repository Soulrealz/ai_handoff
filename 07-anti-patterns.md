# 07 — Anti-Patterns

| Anti-pattern | What happens | Do instead |
|--------------|--------------|------------|
| **Reviewing in the building session** | It reviews what it meant to write and defends its choices | A fresh session you brief yourself ([05](05-review-workflow.md)) |
| **Builder spawns the "unbiased" reviewer** | The brief carries the builder's framing and blind spots | Same as above |
| **Two process frameworks at once** (Superpowers + Ponytail…) | Conflicting instructions, inconsistent behavior | One framework per session ([03](03-toolkit.md)) |
| **"Find the bugs in this"** | It finds *something* every time, so you get false positives | "Report bugs if any, with a concrete trigger. Empty is fine." |
| **Accepting every review finding** | The fixes add complexity and new bugs | Builder triages: FIX / REJECT / NEEDS-INFO, with evidence |
| **"Are you sure?"** | Either false confidence or a random reversal | Ask for evidence: a test, output, file:line |
| **Mega-prompt with five tasks** | Each task gets less attention, and some get dropped | One job per prompt; sequence them |
| **Marathon session** | Compaction loses detail, anchoring builds up | New session per phase; hand off through files |
| **Correcting the same thing again and again** | Wasted time; it never sticks | CLAUDE.md / reflect rule / hook |
| **Vague done criteria** ("make it work") | It stops when the code *looks* done | Runnable criteria: tests, commands, observable behavior |
| **Skipping the spec on "small" features** | Hidden decisions get made silently by the model | At least a 5-line spec or a grill session |
| **Not reading the plan** | You approve a design you'd have rejected | Plans are cheap to fix; read them |
| **Letting it retry a failing approach** | Loops, workarounds, disabled tests | After 2 failures: stop, `systematic-debugging`, rethink |
| **Installing skills without reading them** | Unknown prompts or code running with your permissions | Read `SKILL.md` and scripts first |
| **Huge CLAUDE.md** | Costs tokens every session; important rules get buried | Short, specific, current |
| **Trusting summaries of subagent work** | Things get lost or softened in the summary | Have findings written to files and read them |
