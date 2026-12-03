# 02 — Context and Sessions

Context is everything the model can "see": your messages, files it read, tool output, its own earlier replies.
Managing context is most of what separates good results from mediocre ones.

## Context goes stale and gets biased

As a session grows:
- **Anchoring.** Early decisions and explanations shape everything after. If it decided "the bug is in the parser" an hour ago, it keeps looking there.
- **Self-justification.** A session that wrote code will tend to defend it. It knows what the code is *meant* to do, so it reads that intent into what the code actually does.
- **Dilution.** Long sessions get compacted (summarized). Summaries lose detail, and you can't see what was lost.

So: **a fresh session is a tool.** Use it on purpose.

## Subagent vs new session: why "start an agent with no context" isn't the same

This trips up many people. When the building session spawns a "fresh, unbiased" subagent to review:

1. **The parent writes the subagent's brief.** That brief carries the parent's framing: what it thinks the feature does, what it considers in scope, sometimes what it thinks is fine. The subagent starts from the builder's view.
2. **The parent reads and summarizes the result.** Findings pass back through the biased session, which may downplay or "already handled" them.
3. **Scope is chosen by the author.** Areas the builder didn't think about usually aren't in the brief, and those are where the bugs are.

A **new session that you start and brief yourself** has none of this. You write the brief, the reviewer reads the code cold, and the findings reach you directly.

Subagents are still great for **parallel work inside one job**, such as an orchestrator fanning out reviewers *inside the review session*. Subagents aren't the problem. The problem is the builder choosing what the reviewer sees.

## Tools for managing context

| Tool | What it does | When |
|------|--------------|------|
| New terminal / new session | Clean slate | Reviews, new unrelated task, second opinion |
| `/clear` | Wipes the current conversation | Same as above, reusing the terminal |
| `/compact [focus]` | Summarizes history to free space | Long task you must continue; tell it what to keep |
| `/resume`, `--continue` | Re-open an old session | Returning to the builder after the review |
| `CLAUDE.md` (project) | Loaded into every session in that repo | Conventions, commands, architecture rules, "never do X" |
| `~/.claude/CLAUDE.md` (user) | Loaded in every session everywhere | Your personal preferences (commit style, file locations) |
| Memory | Facts Claude saves across sessions | Things you've told it that it should not forget |
| Files on disk (specs, plans, review reports) | Durable, inspectable handoff | **The best way to pass work between sessions** |

### Hand off through files, not chat

Specs, plans and review reports as `.md` files in the repo are:
- inspectable: you can read and edit them before the next session uses them;
- neutral: the next session reads the artifact, not the previous session's mood;
- reusable: the same review file goes to the builder, back to the reviewer, and into git history.

Superpowers does this by default: brainstorm → spec file → plan file → implementation.

## CLAUDE.md: what goes in it

Good:
- How to build, test, lint (exact commands).
- Architecture rules ("handlers never touch the DB directly; go through `repo/`").
- Non-obvious conventions and their reasons.
- Known traps ("`legacy/` is generated, never edit").

Bad:
- Long essays. It's loaded every time; keep it tight.
- Things the model can find by reading code.
- Stale information. A wrong CLAUDE.md is worse than none.

Run `/init` in a repo to get a starting CLAUDE.md, then cut it down.

## Git as a context tool

Commit (or at least stage) before each review round. That gives you:
- a precise diff to review (`git diff main...HEAD`, or `abc123..HEAD` for "only what the fixes changed");
- a way to roll back a bad fix wave;
- a clear answer to "what did round 2 change?"

Use worktrees (`superpowers:using-git-worktrees`, or plain `git worktree add`) when you want a reviewer or a parallel experiment running without touching your working copy.
