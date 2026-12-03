# 01 — Prompting Fundamentals

## The mental model

Treat Claude like a very fast senior engineer who joined the team **five minutes ago**.
They're skilled but know nothing about your project, your past decisions, or what you have in your head.
Anything you leave out, they guess, and they guess confidently.

A good prompt answers the questions a new teammate would ask before starting:

| Question | Prompt element |
|----------|----------------|
| What do you want? | **Goal**, stated as an outcome, not just an action |
| Why? | **Motivation**: lets it make good calls in cases you didn't foresee |
| Where? | **Scope**: files, folders, functions, or "only X, don't touch Y" |
| What are the rules? | **Constraints**: stack, style, perf, compatibility, what not to change |
| How will we know it's done? | **Done criteria**: tests pass, behavior X observable, file Y produced |
| How do you want the result? | **Output shape**: a diff, an md file, a list ranked by severity, a question first |

You don't need all six every time. For anything bigger than a one-liner, you usually need at least goal, scope and done criteria.

## Before / after

**Weak:**
> add caching to the user service

**Strong:**
> Add read-through caching to `UserService.getById` in `src/services/user.ts`.
> Why: the profile page calls it ~40 times per request and p95 latency is 900ms.
> Use the existing Redis client in `src/infra/redis.ts`; don't add new dependencies.
> Invalidate on `updateUser` and `deleteUser`. TTL 5 minutes.
> Done when: existing tests pass, and you add tests for hit, miss and invalidation.
> Before writing code, tell me if you see a reason this design is wrong.

The second prompt is longer, but it will need fewer corrections, and corrections are what make sessions slow and messy.

## Principles

### 1. Say why, not only what
"Don't use `any`" gets you code with no `any` in it. "We're migrating to strict mode, so new code must type-check under `strict: true`" gets you code that also avoids `as unknown as X` workarounds, because the model understands the goal.

### 2. Point at things instead of describing them
Use `@path/to/file`, paste the error, link the failing test. "The auth thing is broken" makes the model go searching; `@src/auth/session.ts line 88 throws TokenExpired on refresh — stack trace below` lets it start working.

### 3. Define "done" so it can check itself
The best done criteria can be run: a test command, a curl, a build. Without them, the model decides it's done when the code *looks* right.
Superpowers' `verification-before-completion` skill enforces this.

### 4. Ask for questions first on anything ambiguous
"Ask me clarifying questions before you start" or a grilling skill (see 03) is the cheapest way to find gaps.
One round of questions costs less than one round of wrong code.

### 5. Don't lead the witness
The model tends to agree with you. Your framing becomes its conclusion.

| Leading | Neutral |
|---------|---------|
| "This function is buggy, find the bug" | "Review this function. Report bugs if any exist, with evidence." |
| "Is this approach good?" | "Give the strongest argument against this approach, then for it." |
| "I think the race condition is in X, right?" | "Where could a race condition occur in this flow? Rank by likelihood." |

A leading prompt doesn't make the model lie, but it does change what it looks for and how hard.

### 6. Ask for evidence, not confidence
"Are you sure?" gets you "Yes!" or a reversal you can't trust either way.
Ask for evidence: "Show the line that proves it," "write a failing test," "run it and paste the output."

### 7. Say what *not* to do
Models like to be helpful and will "also fix" things nearby. If you want a review, say **"do not fix anything."** If you want a minimal change, say **"don't refactor surrounding code."**

### 8. Specify the output format when someone (or something) will consume it
"Write findings to `review/round-1.md`, one section per severity, each with: location, what, why, repro, suggested fix." Structure makes the next step (the fix session) much more reliable.

### 9. One job per prompt and one theme per session
Bundling "fix the bug, also rename these, also update the docs" means each part gets less attention. Sequence the work instead.

### 10. When the result is bad, fix the prompt, not just the output
If you correct the same thing twice, it belongs in `CLAUDE.md`, a memory, or a rule (see the reflect mod in 03). A correction you have to repeat is a prompt bug.

## Plan before code for anything non-trivial

Use plan mode (`Shift+Tab` to cycle modes) or a planning skill. Reading and fixing a plan costs minutes; reading and fixing a wrong implementation costs much more.

## Effort and model choice

- Harder reasoning (architecture, gnarly bugs, reviews) → strongest model, higher effort.
- Mechanical work (renames, boilerplate, following a written plan) → a cheaper/faster model is fine, and subagents can run it.
- If the model keeps getting something subtly wrong, try more effort or a stronger model before you write a longer prompt.
