# 03 — Toolkit: Skills, Plugins, Mods

**Skills** are packaged instructions (a `SKILL.md`, sometimes with scripts) that Claude loads when a task matches, or when you type `/skill-name`.
**Plugins** bundle skills, commands, hooks and agents; install them with `/plugin`.
**Mods** change Claude Code's own interface or behaviour (panels, hooks, rules). You can write your own with the built-in `plugin-authoring` skill.

## The golden rule: one process framework per session

Frameworks like Superpowers, Ponytail, gstack and pstack each come with an opinion about *how* to work: when to ask, when to plan, how much to build.
Load two and the model gets conflicting instructions ("always write a full spec first" vs "build the smallest thing"). It then follows them half each, or switches between them unpredictably.

- Pick **one** process framework for a given session.
- Small, single-purpose skills (a grilling interview, a specific review) combine fine with a framework.
- If you have several frameworks installed, say which one to use: "Use Superpowers for this; ignore other process skills."

---

## Process frameworks (pick one per session)

### Superpowers ⭐ (default recommendation)
- **What:** A full development process: `brainstorming` → spec → `writing-plans` → `subagent-driven-development` / `executing-plans`, with `test-driven-development`, `systematic-debugging`, `verification-before-completion`, `requesting-code-review`, `receiving-code-review`.
- **Why it works:** It turns "build X" into written artifacts (spec, plan) you can review before code exists, and it enforces verification before claiming done.
- **Install:** `/plugin install superpowers@claude-plugins-official`
- **Best for:** Features of any real size. Bug hunts (`systematic-debugging`).
- **Watch out:** It is thorough and asks many questions. For a 10-line change, tell it to skip the ceremony.

### Ponytail
- **What:** A "lazy senior developer" persona that pushes toward writing *less* code (YAGNI). Commands: `/ponytail`, `/ponytail-review`, `/ponytail-audit`, `/ponytail-debt`, `/ponytail-gain`, `/ponytail-help`.
- **Install:** `/plugin marketplace add DietrichGebert/ponytail`, then `/plugin install ponytail@ponytail`
- **Best for:** Keeping features small, and auditing over-built code.
- **Evidence:** The project claims large savings (−54% code). An independent [JetBrains test](https://blog.jetbrains.com/ai/2026/07/ponytail-skill-claude-tested/) of 80 paired tasks measured about −15% code and −10% cost, mostly where there was room to over-build. [Scott Logic](https://blog.scottlogic.com/2026/06/16/ponytail-yagni-and-the-problem-with-prompt-benchmarks.html) questions the benchmark method. It's useful, just less dramatic than the README says.
- **Watch out:** Its minimalism pulls against Superpowers' thoroughness. Don't run both as the session's process.

### gstack (Garry Tan)
- **What:** A set of "specialist" skills (`/office-hours`, `/plan-ceo-review`, `/review`, `/qa`, `/browse`, `/retro`, `/cso`, `/codex`, …), so one generic assistant acts more like a team of roles.
- **Install:** clone [garrytan/gstack](https://github.com/garrytan/gstack) into `~/.claude/skills/gstack` and run `./setup` (needs Bun).
- **Best for:** Product-level thinking and QA. `/codex` gets a second opinion from a different model family, which is good for reviews.

### pstack
- **What:** A Claude Code port ([michael-denyer/pstack-claude](https://github.com/michael-denyer/pstack-claude)) of Lauren Tan's opinionated Cursor skill stack. Skills include `architect` (sketch types/signatures/modules before code), `arena` (N parallel attempts, then merge the best parts), `deslop`, `interrogate`, and several `principle-*` skills. It also ships a version of the thermo-nuclear review (below).
- **Best for:** People who like a type-first, architect-first approach. `arena` works well for hard problems where the first attempt is rarely the best.

### savvy-flow (johnnyvizz/claude-kit)
- **What:** `/savvy-flow <task>` makes the session an **orchestrator**: it plans, owns design decisions, delegates each task to a tiered worker subagent and then adversarially reviews what comes back. Tiers: `savvy-light` (Opus, low effort: renames, config, running tests), `savvy-medium` (Opus, medium: standard features), `savvy-careful` (Opus, high: delicate refactors, invariant-preserving fixes), `savvy-heavy` (Opus, xhigh: messy or unfamiliar code, root-cause debugging), `savvy-fable` (Fable, high: the hardest logic).
- **Why it works:** The expensive model spends its effort on planning and judging, cheap workers do the mechanical parts, and every result gets reviewed before it's accepted.
- **Install:** `/plugin marketplace add johnnyvizz/claude-kit`, `/plugin install savvy-flow@claude-kit`. Or copy `skills/savvy-flow` to `~/.claude/skills/` and `agents/*.md` to `~/.claude/agents/` to keep the short names (`/savvy-flow`, `savvy-careful`).
- **Best for:** Big, splittable tasks. Run the orchestrator on your strongest model at high effort.
- **Watch out:** It is a process framework, so it replaces Superpowers for that session; don't stack them. Pair it with the savvy-progress mod (below) so you can see the crew.

---

## Single-purpose skills (combine freely)

### grill-me / grilling (Matt Pocock)
- **What:** Turns the interview around: Claude questions *you* about a plan, branch by branch, until no decision is left open. It doesn't act until you confirm.
- **Install:** `npx -y skills add mattpocock/skills --skill grill-me --agent claude-code` **and** the `grilling` skill (grill-me is a thin wrapper around it), or the `mattpocock-skills@claude-plugins-official` plugin for the whole set.
- **Invoke:** `/grill-me` manually (it's set to not auto-trigger). For code plans, `/grill-with-docs` checks your plan against the existing codebase and domain model.
- **Best use:** After a spec exists, grill it before writing the plan. Superpowers' brainstorming already interviews you, so running grill-me *on the finished spec* catches what that pass missed, without the two interviews fighting each other.

### thermonuclear-maintainability-audit ⭐ (and its parent, thermo-nuclear-code-quality-review)
- **What:** A very strict maintainability review. The recommended version is [Mergelabs/Aether-Codex `thermonuclear-maintainability-audit`](https://github.com/Mergelabs/Aether-Codex/blob/main/skills/thermonuclear-maintainability-audit/SKILL.md), adapted from Cursor's `thermo-nuclear-code-quality-review` ([cursor/plugins](https://github.com/cursor/plugins); pstack ships a fork too).
- **What it checks, in priority order:** structural regressions → "code judo" misses (simplifications that *delete* complexity instead of moving it) → spaghetti growth (ad-hoc conditionals and one-off branches) → type and boundary cleanliness (casts, `any`/`unknown`, needless optionals, silent fallbacks) → file size (flags pushing a file past ~1k lines) → modularity and reuse of existing helpers → legibility. It also flags thin wrappers and pass-through helpers, and sequential work that could run in parallel or isn't atomic.
- **How it behaves:** It reviews the current branch's changes PR-style and prefers "a smaller number of high-conviction comments", with "presumptive blockers" for approval. It doesn't define a severity scale or an output file, so tell it where to write and how to group findings (see round 3 in [05](05-review-workflow.md)). It reads as report-only but doesn't say so explicitly, so add "do not fix" yourself.
- **Not covered:** security, performance, tests. It's a maintainability lens, not a full audit.
- **Install in Claude Code:** the repo is packaged as a *Codex* plugin, but the `SKILL.md` is plain markdown. Copy it to `~/.claude/skills/thermonuclear-maintainability-audit/SKILL.md` (or `.claude/skills/...` in a project). Trigger with "thermonuclear maintainability audit" or "structural code review".
- **Best use:** The **last** review pass, after correctness is settled. It's harsh on purpose and its "be ambitious" wording can push toward big restructures, so triage the output; don't apply all of it.

### Built into Claude Code
| Command | Use |
|---------|-----|
| `/code-review [level] [target]` | Correctness review of the diff/PR. Levels `low` → `max`; `--fix` applies findings |
| `/code-review ultra` | Deep multi-agent review in the cloud (billed, user-triggered) |
| `/simplify` | Quality-only cleanup (reuse, simplification). Doesn't hunt bugs |
| `/security-review` | Security pass on pending changes |
| `/init` | Generate a starter CLAUDE.md |
| Plan mode (`Shift+Tab`) | Read-only planning before edits |

---

## Mods and habit tools

These are the mods I actually run every day. Mods need Claude Code 2.1.287+.

### reflect-mod ⭐ (bayramannakov/claude-reflect)
- **What:** After each short prompt you send, a cheap Haiku check asks "is this a reusable correction?" If yes, a **band above the prompt** shows the rule (for example "Use pnpm, not npm, in this repo") with buttons: **Save to ./CLAUDE.md**, **Save to ~/.claude/CLAUDE.md**, swap scope, **Edit**, **Skip**. Saved rules land in a `## Learned rules` section and apply to the current session immediately. Repeats merge into one row with a count.
- **Commands:** `remember: <rule>` skips the check and goes straight to the band. `/reflect-queue` lists what it found, `/reflect-pause` toggles it.
- **Install:** `/plugin marketplace add bayramannakov/claude-reflect`, `/plugin install reflect-mod@claude-reflect-marketplace`. Use this *or* the older Python plugin, not both.
- **Why it matters:** It puts principle 10 from 01 into practice. A correction you give twice is a missing rule.
- **Tip:** Be picky. Save rules that are true in general and skip one-off preferences, or CLAUDE.md gets noisy. Costs one small model call per eligible prompt.

### habit-review
- `/habit-review` reads your past prompts across sessions, finds corrections you keep repeating, and *suggests* rules (you check the ones to apply). It fits well with reflect: reflect catches rules in the moment, habit-review finds patterns over weeks.
- Mine is a home-made skill that reads my own notes vault, so you'd write your own version: "make a skill that scans my last 30 days of Claude prompts in `~/.claude/projects/*.jsonl` and lists corrections I repeated, with quotes."

### savvy-progress (johnnyvizz/claude-kit)
- **What:** A progress bar above the prompt plus an **agents panel** (`/agents-info` toggles it): every running, finished and planned subagent with its model, effort, step progress, context fill, estimated cost and time. Built for savvy-flow, which drives the bar, but it shows **any** subagent.
- **Why it matters:** Multi-agent reviews (05) and orchestrated flows are otherwise a black box. You can see which agent is stuck, which one is burning context, and what the run is costing.
- **Settings I use** (the important part):
  ```json
  "pluginConfigs": {
    "savvy-progress@inline": {
      "options": { "language": "auto", "autoOpen": "any" }
    }
  }
  ```
  - `autoOpen: "any"` opens the panel (once per session) when *any* subagent starts, not just savvy workers. The default `savvy` only opens it for savvy-flow, so with plain `Agent` calls you'd never see it unless you ran `/agents-info`.
  - The key must match how the mod is loaded. The README shows `"savvy-progress"`, but a mod loaded from a folder (see "Loading mods from a folder" below) is registered as `savvy-progress@inline`, and the plain key is silently ignored. Installed from the marketplace it would be `savvy-progress@claude-kit`. If a setting "does nothing", check the key first.
- **Install:** `/plugin install savvy-progress@claude-kit`, or load the folder by hand.

### filetree (data-goblin/claude-code-filetree)
- **What:** An IDE-style file tree in the right sidebar that shows **where Claude is working**: files it reads or greps shimmer purple, writes orange, commits green, and collapsed folders open to show them. Git status per file with `+N -N` line counts, branch and ahead/behind in the header.
- **Why it matters:** You spot it wandering into the wrong folder, or reading 40 files for a one-line fix, while it happens instead of after. Selecting a file in the tree also passes it to Claude as context, so "what changed here?" just works.
- **Needs:** fullscreen layout (`/tui fullscreen`) and a terminal at least 110 columns wide. `/filetree` reopens it, `/filetree <path>` pins another folder. Settings (in `/config`): which activity shimmers, follow Claude on/off, date/age/size column.
- **Install:** `/plugin marketplace add data-goblin/claude-code-filetree`, `/plugin install filetree@claude-code-filetree`.

### replay-theater
- **What:** Records every Edit/Write in a turn. When the turn ends, a hint `▶ Replay: 5 edits (press r)` appears; the pane then steps through the edits one diff at a time with Prev/Next. It only watches, never blocks.
- **Why it matters:** After a long autonomous turn you review *each change in order* in a minute, instead of one giant `git diff`. Good habit in the builder session before you hand anything to the reviewer.
- **Install:** from Anthropic's `claude-code-playground` example mods (`claude-code/mods/replay-theater`); load the folder by hand.

### blast-radius
- **What:** Holds risky shell commands (`rm -rf`, `git reset --hard`, `git clean`, `git checkout -- .`, force push, migrations) and shows **what they would change** (the files, the dirty files, the remote commits that would be dropped, the pending migrations), with **Proceed** / **Cancel**. Claude sees the reason when you cancel.
- **Why it matters:** Permission prompts tell you the command; this tells you the damage. Worth having once you start using auto mode.
- **Install:** same playground repo as replay-theater (`claude-code/mods/blast-radius`).

### cache-tax (karanb192/claude-code-mods)
- **What:** Stops a send once when the prompt cache has gone cold and shows the estimated cost of rewriting it (e.g. "$6.61" on a 330k-token session). `/keepwarm 90m` before a break keeps the cache warm with periodic pings.
- **Why it matters:** Coming back to a huge session after lunch and typing "continue" can cost more than the whole morning did. Often the better move is `/clear` and start from a handoff note (02).
- **Watch out:** Pings cost tokens. Only arm it when you'll really come back.
- **Install:** `/plugin marketplace add karanb192/claude-code-mods`, `/plugin install cache-tax@claude-code-mods`.

### you-should-know (built in)
- Every few turns, a separate model reads the session and asks: *is there something consequential the user should know that the main session isn't covering?* If yes, a "Heads up" card with one line appears above the prompt, and you can expand it for an explanation. Most of the time the answer is "none" and nothing shows, so you can't make it appear on demand.
- Real examples it showed me:
  - "Your dashboard server is still running the old code, so the new checkbox won't show until you restart it."
  - "The main agent is building on your branch directly, so don't switch branches until it finishes."
  - "The Godot editor you opened may overwrite the agent's changes to the project file, so close it."
- If you keep typing past its cards, it backs off and checks less often. Read them; they're rare for a reason.
- Comes with Claude Code; leave it on.

### Loading mods from a folder (how I run them)
Instead of installing each mod through `/plugin`, I clone them into one folder (`~/claude-mods/<name>`, each with its `.claude-plugin/plugin.json`) and point Claude Code at all of them:

```powershell
# Windows: semicolon-separated list, set once as a user env var, then open a new terminal
[Environment]::SetEnvironmentVariable('CLAUDE_CODE_PLUGIN_DIRS', 'C:\Users\you\claude-mods\filetree;C:\Users\you\claude-mods\reflect-mod', 'User')
```
```bash
# Linux/macOS/WSL: same idea in your shell rc, or per session:
claude --plugin-dir ~/claude-mods/filetree
```

- `git pull` in a clone updates the mod; you can read every line before it runs.
- Mods loaded this way show up as `<name>@inline`, which is the key you use in `pluginConfigs` (see savvy-progress above).
- Handy for running the same mods in several profiles (e.g. Windows and WSL) from one folder.

### Other mods worth a look

Mods launched on 1 Oct 2026 (Claude Code v2.1.287+). They are small JS/TS event handlers that run **inside the Claude Code process, unsandboxed**, and each one sees the whole session. So:

- Before installing, clone the repo and run `claude plugin validate ./the-mod`. It lists the events the mod hooks and the APIs it calls (watch for `$.process.run`, `$.http.fetch`, `$.env.get`).
- Install **one at a time** and pin the version you reviewed.
- If something acts strangely, `claude --safe-mode` starts a session with no mods.
- Install the usual way: `/plugin marketplace add <owner>/<repo>`, `/plugin install <mod>@<marketplace>`, `/reload-plugins`.

Picks grouped by what they help with. Descriptions come from the guides below and the mod authors; I haven't tested them:

| Job | Mod | What it does |
|-----|-----|--------------|
| Context | `context-bar`, `context-xray` (`/xray`) | Shows what fills the context window |
| Context | `taskcut` | Compacts between finished pieces of work |
| Context | `mcp-diet` | Turns MCP tools on/defer/hide per project, so fewer tool schemas eat context |
| Cost | `usage-meter`, `token-ledger`, `nextcost` | Plan usage and reset countdown / session cost / price of the next message |
| Honesty | `goalpost-guard` | Holds edits that weaken a check (test, lint rule) just to make it pass |
| Honesty | `witness` | Counts an item as done only after it's read back |
| Honesty | `absolutely-not` | Strips praise openers and verbal tics |
| Review | `redpen` | Line-by-line review of replies and diffs |
| Review | `codex` | Runs OpenAI Codex as a subagent, for a different-model second opinion |
| Safety | `git-gates` | Refuses commit/push/merge unless your message asked for it |
| Safety | `collision-guard` | Asks before editing a file another open session changed recently. **Useful for the two-session review loop** |
| Orchestration | `session-chats` (`/chats`) | Pane showing which session messaged which and what's unanswered; resume closed sessions. `npx claude-code-templates@latest --mod productivity/session-chats`. A scanner flagged an unpinned `npx` and its session persistence, so read it first. Pairs with the cross-session messaging in [05](05-review-workflow.md) |
| Safety | `undo-agent` | Snapshots before subagent edits, `/undo-agent last` |
| Visibility | `subagent-ledger`, `plan-progress` | Cost per subagent / progress bars for plans (overlaps savvy-progress) |
| Debug | `drift-radar` (`/drift`) | Shows diffs in the system prompt and tool descriptions between sessions |

Where to find more:
- [awesome-claude-code-mods](https://github.com/karanb192/awesome-claude-code-mods): about 6,000 mods, each with a scanned "reach" level from L0 (only draws/remembers) to L3 (network). Prefer low-reach mods.
- [claude-mods.com](https://claude-mods.com): about 300 mods, each checked by hand.
- Guides: [Capital & Compute](https://capitalandcompute.net/blog/best-claude-code-mods/), [Claude Marketplaces](https://claudemarketplaces.com/blog/claude-code-mods).
- Ignore `0xDarkMatter/claude-mods`. It ranks first for "claude mods" but is a plugin collection, not mods.

### Build your own
If you keep wishing Claude Code did X (a panel, a hook that runs tests after each edit, a status line), ask Claude to "make a mod that…". The `plugin-authoring` skill handles it. Hooks (in `settings.json`) are the reliable way to make something happen *every* time. Memory and CLAUDE.md are only suggestions the model may skip.

---

## Suggested starter kit

1. Superpowers (process)
2. grill-me + grilling (stress-test specs)
3. thermonuclear-maintainability-audit (final quality pass)
4. reflect-mod (stop repeating yourself)
5. savvy-progress with `autoOpen: "any"` + filetree (see what agents and Claude are doing)
6. replay-theater + blast-radius (review edits per turn, see damage before risky commands)
7. Built-ins: `/code-review`, `/simplify`, `/security-review`

Try Ponytail, gstack, pstack or savvy-flow **later, one at a time, replacing Superpowers** for a few features, and compare.
