# 05 — The Two-Session Review Loop

This is the part with the biggest payoff. The core idea: **the session that built the code doesn't review it, and the reviewer doesn't fix it.**

## Why two sessions

See [02](02-context-and-sessions.md#subagent-vs-new-session-why-start-an-agent-with-no-context-isnt-the-same). In short: a subagent spawned by the builder inherits the builder's framing through the brief it's given. A session *you* start and brief has no stake in the code being right.

## The loop at a glance

```
           Session A (builder)                    Session B (reviewer)
           ───────────────────                    ────────────────────
 commit ─────────────────────────────────────►  R1: full review (fresh)
                                                    └─► review/round-1.md
 triage R1 (doubt it) ◄──────────────────────────────┘
   └─► review/round-1-response.md + fix commits
 ───────────────────────────────────────────►  R2: verify fixes + regressions
                                                 (same session, keeps context)
                                                    └─► review/round-2.md
 triage R2 ◄─────────────────────────────────────────┘
 ───────────────────────────────────────────►  /clear
                                               R3: fresh consistency +
                                                   maintainability pass
                                                    └─► review/round-3.md
 final triage ◄──────────────────────────────────────┘
 stop when a round has no Critical/High findings
```

## Round 1: full review (Session B, fresh)

Commit first and note the base, for example `BASE=main` or the commit before the feature.

```
Use an orchestrator and multiple agents to review the changes in `git diff <BASE>...HEAD`
(feature: <one line>; spec at @docs/.../spec.md).

Work bottom-up:
1. Per function / per file: logic bugs, edge cases, error handling.
2. Per folder / module: integration between files, contracts, shared state.
3. Across modules: data flow end to end, concurrency, failure modes, security.
4. Against the spec: missing behavior, behavior the spec didn't ask for.

Do not trust comments, docs, names, or the spec as proof of behavior. Treat each one as a
claim and try to break it with a concrete input or sequence.

Every finding needs: location (file:line), what happens, a concrete trigger (input, state or
sequence), why it matters, a suggested fix, and confidence (high/medium/low). If you can't
give a concrete trigger, put it under "Questions", not under a severity.

Do not fix anything. Write the report to review/round-1.md, grouped as
Critical / High / Medium / Low / Questions, with a one-paragraph summary at the top.
```

Changes from the original version of this prompt, and why:
- **A precise diff scope** (`BASE...HEAD`) instead of "XYZ files". Reviewers that guess scope miss files or wander off.
- **The spec is an input, not an authority.** This catches "the code matches the spec but the spec is wrong" and "the code does extra things nobody asked for."
- **A concrete trigger is required.** This is the strongest guard against false positives. A finding with no way to reproduce it is a question, not a bug.
- **Confidence labels.** The builder can triage faster, and you can see how sure the reviewer is.
- **A "Questions" bucket.** The reviewer can raise doubts without inflating severity.

Optional extra: for Critical/High findings, add *"for each Critical/High finding, write a failing test on a scratch branch that proves it."* A failing test settles the question.

## Triage (Session A, the builder)

Go back to the builder session (`/resume` if needed). It has the most context about intent, which is what you want for judging findings.

```
Here is an independent review: @review/round-1.md
Use receiving-code-review. Don't accept findings just because they're written down.
For each finding, verify it against the code and decide: FIX, REJECT (with the reason
and evidence), or NEEDS-INFO.
Write the decisions to review/round-1-response.md, then fix the FIX items, one commit
per finding or per closely related group, each with a test where possible.
```

Why the response file matters: rejections are written down with reasons, so the reviewer can **dispute** them in round 2 instead of you being the only judge.

Note the fix range: `FIX_BASE=<commit before the fixes>`.

## Round 2: verify (Session B, same context)

Keep Session B's context. It remembers the original findings and what it already looked at.

```
The builder responded in @review/round-1-response.md and made fixes in
`git diff <FIX_BASE>...HEAD`.

1. For each FIX item: is it actually fixed? Did the fix introduce new problems?
2. For each REJECT item: is the reasoning correct? Accept or dispute it with evidence.
3. Review only the new diff for regressions.

Don't look for new issues in code you already reviewed unless the fixes affect it.
Report only findings with a concrete trigger. An empty report is a valid, good outcome.
Write to review/round-2.md.
```

"An empty report is a valid outcome" is the key line. Without it, the reviewer assumes it's expected to find something, and that's where false positives come from. It does the same job as "don't find bugs for the sake of it," but stated as permission rather than a ban, which works better.

Triage round 2 in Session A the same way.

## Round 3: fresh consistency and maintainability pass (Session B after `/clear`)

Correctness is settled now. This pass is about what a fresh reader notices:

```
Review the feature in `git diff <BASE>...HEAD` for consistency and maintainability,
not correctness:
- naming, structure and error-handling style vs the rest of the codebase
- duplication, dead code, unused parameters, pass-through wrappers
- comments/docs that no longer match the code
- tests that test implementation details instead of behavior
- anything a new teammate would find confusing
Do not fix. Write to review/round-3.md by severity. Empty sections are fine.
```

Good tools for this round: `thermonuclear-maintainability-audit` (add "write to review/round-3.md by severity, do not fix", since the skill sets neither), `/simplify` (it applies fixes, so run it in Session A), `/ponytail-audit`.

## Less copy-paste: let the two sessions message each other

Claude Code sessions on the same machine can message each other ([cross-session messaging](https://code.claude.com/docs/en/cross-session-messaging), v2.1.234+ on native Windows, v2.1.224+ on macOS/Linux/WSL 2; on by default). Claude uses `SendMessage` to send and `ListAgents` to find sessions; `/list-agents` (or `/peers`) shows you who is reachable. An idle session that gets a message starts a turn on it; a busy one reads it between tool calls. This takes the "go to the other terminal, paste the path" step out of the loop.

**Setup:** name both sessions so they can address each other: `claude --name builder` and `claude --name reviewer`, or `/rename` inside a running session.

**The rule that matters: messages carry pointers, never framing.** If the builder writes the reviewer's brief, you've rebuilt the biased subagent from [02](02-context-and-sessions.md), just in another window. So:

1. Save your review prompts once as files you wrote yourself: `review/prompts/r1.md`, `r2.md`, `r3.md` (the prompts above, with `<BASE>` left as a placeholder).
2. In the builder, when the feature is committed:
   ```
   Send the reviewer session exactly this and nothing else:
   "R1 ready. BASE=<sha>. Run the prompt in review/prompts/r1.md with that BASE."
   ```
3. In the reviewer's own R1 prompt, add one line at the end: *"When review/round-1.md is written, message the builder session: 'round-1.md ready'. Don't summarize it."*
4. The builder gets the ping and starts a turn. **Do triage yourself** (the prompt from Triage above), or at least read the response file before it fixes anything. That human checkpoint is the point of the loop.
5. Same pattern for R2. For R3, run `/clear` in the reviewer first, then send the R3 pointer.

**Watch out:**
- Don't let the sessions ping-pong unattended. The docs warn that message loops keep running and use up your plan. Keep yourself in the loop at each triage.
- A message can't approve anything for the receiver and never counts as your consent. Its permission prompts and rules still apply, and slash commands in a message arrive as plain text. If the reviewer runs in auto mode or bypass, incoming messages may be held for your approval in a dialog. They expire after 5 minutes by default (`dialogExpiry`).
- `crossSessionInbound` (`accept` / `hold` / `refuse`, also in `/config`) controls what a session does with incoming messages. Set it to `hold` on the reviewer if you want to see each message before it acts on it.
- Native Windows and WSL 2 sessions on the same PC can't reach each other. Run both sessions on the same side.

**Mods that help here** (see [03](03-toolkit.md)):
- `session-chats` (`/chats`): a pane showing which session messaged which, and what hasn't been answered yet.
- `collision-guard`: asks before editing a file another open session changed recently. That's useful when the reviewer writes a failing-test proof on a scratch branch while the builder fixes code.
- savvy-progress: lets you watch the reviewer's orchestrator and its agents.

## When to stop

Stop when a round produces **no Critical or High findings** and the remaining Mediums are either fixed or knowingly accepted.
Three rounds is typical. If round 3 still finds Critical bugs, the problem is usually the design. Go back to the spec instead of patching.

## More ways to improve it

| Idea | Why |
|------|-----|
| **Use a different model as reviewer** (another Claude model, gstack `/codex`, or the `cross-review` skill below) | Different models make different mistakes. Same-model reviewers share blind spots |
| **`cross-review` skill** ([dmitriyyukhanov](https://skills.sh/dmitriyyukhanov/claude-plugins/cross-review)) as an extra R1 pass | Claude and Codex review the same diff independently, then cross-check each other's findings. Needs the Codex CLI. It **auto-applies** confirmed fixes, so tell it "report only" if you run it as the reviewer |
| **Run `/code-review high` and `/security-review` as cheap extra passes** | Built-in, quick, and they catch a different class of issue than your custom prompt |
| **Give the reviewer the spec, never the builder's chat** | The spec is the intent. The chat is the builder's rationalization |
| **Keep review files in git** | You get a history of what was found, rejected and why. It's good study material too |
| **Track false-positive rate** per round | If many REJECTs hold up in R2, tighten the R1 evidence rules |
| **Turn recurring findings into rules** (reflect mod / CLAUDE.md) | If every review flags "missing input validation on handlers", fix it at the source |
| **For huge diffs, split review by module** in separate fresh sessions | Even an orchestrator loses detail on very large scopes |
| **`/code-review ultra`** for high-stakes changes | Deep multi-agent cloud review, billed. Use it when it's worth the cost |
| **Watch the review crew with savvy-progress** (`autoOpen: "any"`, see [03](03-toolkit.md)) | The orchestrator's agents stop being a black box: you see which one is stuck, which is filling its context, and the running cost |
| **Step through the fix wave with replay-theater** in Session A | After triage fixes, review each edit in order before handing back to Session B, so you catch a bad fix before the reviewer has to |
