# 06 — Prompt Library

Copy these, then adapt them. `<angle brackets>` are placeholders. The review prompts are in [05](05-review-workflow.md).

## Starting work

**New feature**
```
I want to build <feature> so that <user outcome>.
Relevant code: @<paths>. Constraints: <stack, no new deps, perf, compat>.
Out of scope: <list>.
Use <Superpowers brainstorming>. Ask me questions one at a time before proposing a design.
```

**Understand unfamiliar code before changing it**
```
Explain how <flow, e.g. "a checkout request"> moves through this codebase, from entry
point to DB. Cite file:line for each step. Note anything that surprised you or looks
inconsistent. Don't change anything.
```

**Bug**
```
Use systematic-debugging.
Symptom: <what happens>. Expected: <what should happen>.
Repro: <steps / command>. Error: <paste>.
Started after: <commit/date/change, if known>.
Find the root cause before proposing a fix, and show the evidence for it.
```

## Steering mid-task

**Stop drift**
```
Stop. You're <doing X>. The goal is <Y>. Revert <Z> and continue from <step>.
```

**Force evidence**
```
Don't tell me it works. Run <command> and paste the output.
```

**Get disagreement**
```
What's the strongest argument that this approach is wrong? Steelman it before you
defend the current design.
```

**Scope guard**
```
Only change <file/function>. If you think something else needs changing, list it at
the end instead of doing it.
```

## Handoffs between sessions

**Write a handoff brief (in the old session)**
```
Write HANDOFF.md for a fresh session that will continue this work and has no context.
Include: goal, current state, decisions made and why, what's left, known risks, and
exact commands to verify. Facts only, no persuasion.
```
Read and edit it before you use it. Strip out anything that says "X is fine."

**Pick up a handoff (in the new session)**
```
Read @HANDOFF.md. Before continuing, verify its claims about current state by
running the verify commands. Tell me anything that doesn't match.
```

## Design and decisions

**Compare options**
```
Give me 3 approaches to <problem>. For each: how it works, what it costs to build,
what breaks first under load/change, and when you'd pick it. Then recommend one.
```

**Pre-mortem**
```
Assume this feature shipped and caused an incident a month later. Write the 5 most
likely incident reports. Then tell me which parts of the plan should change.
```

## Tests

**Tests that actually test**
```
Write tests for <function/feature> that would fail if the behavior broke. Test
behavior through the public interface, not implementation details. Include edge cases:
<empty, max, concurrent, unicode, timeout…>. After writing them, break the code on
purpose and confirm each test catches it, then restore the code.
```

## Meta

**Improve my prompt**
```
Here is a prompt I'm about to use: <prompt>. What's ambiguous or missing? What would
you have to guess? Rewrite it.
```

**After a bad session**
```
This session went worse than expected. Looking at the conversation, which of my
instructions were ambiguous or missing? What should go into CLAUDE.md so it doesn't
happen again?
```
