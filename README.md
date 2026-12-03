# Prompting Claude Code Well: A Study Guide

This guide is for developers who already use Claude Code and want better results from it.
It is opinionated: it describes one working setup and explains why each piece is there,
so you can change it with a reason instead of copying it blindly.

## The one idea behind everything here

**The model is only as good as the context you give it, and every session gets biased by its own history.**

Most of what follows comes from that idea:
- Give it rich, specific context up front (files, constraints, what "done" means).
- Keep one session on one job, so the context stays clean.
- Use a fresh session when you need an unbiased opinion, such as a review.
- Make it prove claims with evidence (tests, file:line, repro steps) instead of trusting its confidence.

## Reading order

| # | File | What you get | Time |
|---|------|--------------|------|
| 1 | [01-prompting-fundamentals.md](01-prompting-fundamentals.md) | How to write a prompt that works, with before/after examples | 15 min |
| 2 | [02-context-and-sessions.md](02-context-and-sessions.md) | Sessions, subagents, `/clear`, CLAUDE.md, memory: when each one helps | 15 min |
| 3 | [03-toolkit.md](03-toolkit.md) | Skills, plugins and mods worth installing, and which ones not to combine | 20 min |
| 4 | [04-feature-workflow.md](04-feature-workflow.md) | Idea → design → plan → build, step by step | 15 min |
| 5 | [05-review-workflow.md](05-review-workflow.md) | The two-session review loop (the most valuable part) | 20 min |
| 6 | [06-prompt-library.md](06-prompt-library.md) | Prompts you can copy and adapt | reference |
| 7 | [07-anti-patterns.md](07-anti-patterns.md) | Common mistakes and what to do instead | 10 min |
| 8 | [08-exercises.md](08-exercises.md) | Practice tasks to build the habits | 1–2 h |
| 9 | [09-large-codebases.md](09-large-codebases.md) | LSP plugins and code-graph indexers for big repos | 10 min, when needed |

If you only read two: **01** and **05**.

## Quick start (30 minutes)

1. Install Superpowers: `/plugin install superpowers@claude-plugins-official`
2. Read 01, then pick a small real feature from your backlog.
3. Run it through [04-feature-workflow.md](04-feature-workflow.md).
4. Review it with [05-review-workflow.md](05-review-workflow.md) in a **second terminal / session**.
5. Compare the result with how you usually work.

## A note on third-party skills

Skills and plugins are prompts and sometimes code that run with your permissions.
Read a skill's `SKILL.md` (and any scripts) before you install it, the same way you'd read a shell script before piping it to bash.
The ecosystem moves fast; names and install commands here were checked in November 2026 and may have changed.
