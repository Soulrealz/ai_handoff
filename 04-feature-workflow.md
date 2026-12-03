# 04 — Feature Workflow: Idea → Design → Plan → Build

Shown with Superpowers. The phases work the same with any framework.

```
Session A (builder)
  1. Brainstorm ──► spec.md
  2. Grill the spec ──► spec.md (revised)
  3. Plan ──► plan.md
  4. Build (TDD, subagents per task) ──► commits
  5. Self-verify ──► tests/build green
          │
          ▼  commit, then go to 05-review-workflow.md (Session B)
```

## 1. Brainstorm → spec

Start the session with the context a new teammate would need:

```
I want to build <feature>. Use Superpowers brainstorming.
Context: <who uses it, why now, related code at @path, constraints>.
Out of scope: <things you explicitly don't want>.
Ask me questions one at a time before proposing a design.
```

- Answer the questions properly. This is where quality comes from, and lazy answers give a lazy spec.
- When it proposes approaches, ask "what would make you pick the other option?" if the choice isn't obvious.
- The output is a spec file. **Read it yourself.** If anything surprises you, fix it now.

## 2. Grill the spec

Still in Session A, or better in a fresh one with only the spec:

```
/grill-me  @docs/.../spec.md
```

You're looking for undecided branches: error cases, migrations, concurrency, permissions, empty states, "what happens when the upstream is down." Put the answers back into the spec.

## 3. Plan

```
Use writing-plans on @docs/.../spec.md.
Tasks should be small enough that each one is a single reviewable commit with its own tests.
```

Check the plan for:
- task order (does anything depend on a later task?);
- tests for each task, not one "add tests" task at the end;
- tasks that are really three tasks.

## 4. Build

```
Execute @docs/.../plan.md with subagent-driven-development. Use TDD. Commit after each task.
```

- Let it run, but read the commits as they land, at least skimming. If something is drifting, stop it early.
- If a task fails twice in the same way, stop and switch to `systematic-debugging` instead of letting it keep trying.

## 5. Self-verify

```
Run the full test suite, linter and build. Paste the output.
List anything from the spec that is not implemented or not tested.
```

The second line matters. It makes the builder compare the result to the spec instead of to its memory of the plan.

**Then commit and move to the review workflow in a new session.** Don't review in Session A.

## Sizing: when to skip steps

| Change size | Do |
|-------------|----|
| Typo / one-liner | Just ask |
| Small bugfix | `systematic-debugging` → fix → test |
| Small feature (< ~1 day) | Brainstorm briefly → plan → build → one review round |
| Real feature | Everything here + full review loop |
| Architecture change | Everything, plus grill hard, plus consider pstack `arena` or competing designs |
