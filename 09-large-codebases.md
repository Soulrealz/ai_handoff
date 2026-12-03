# 09 — Large Codebases: Helping the AI Find Its Way

On a small repo, Claude does fine with `grep`, glob and reading files. On a big one (hundreds of thousands of lines, a monorepo, a kernel), that approach breaks down:
- it reads whole files to find one function, and context fills with noise;
- it misses callers it never grepped for, which is where integration bugs hide;
- every new session pays the same exploration cost again.

**Code-intelligence tools** fix this. They index the code once (symbols, call graphs, types) and let the agent *query* it instead of reading it.

## When you need this

You probably **don't** need it if the repo fits in a few thousand files and sessions find things quickly.
You probably **do** if:
- Claude keeps asking where things are, or confidently edits the wrong one of three similar functions;
- reviews miss cross-module effects ("this change broke a caller in another package");
- `/context` shows most of the window used by file reads before any work starts.

Try the cheap fixes first, in this order:

1. **A good CLAUDE.md map:** a short section of "where things live" and "entry points". It's free and often enough.
2. **Scope your prompts:** `@path/to/module` and "only look in X" (see [01](01-prompting-fundamentals.md)).
3. **LSP plugins** (below).
4. **An indexer MCP server** (below).

## Level 1: LSP plugins (go-to-definition for the agent)

The official marketplace has language-server plugins (e.g. `rust-analyzer-lsp@claude-plugins-official`, with equivalents for other languages). They give Claude real *go to definition*, *find references* and type information instead of text search, which helps most with refactors and "who calls this?" questions.

`/plugin` → browse `claude-plugins-official` → search for your language + "lsp".

## Level 2: indexer MCP servers

| Tool | What it builds | Languages | Notes |
|------|----------------|-----------|-------|
| [codebase-memory-mcp](https://github.com/DeusData/codebase-memory-mcp) (DeusData) | A persistent **knowledge graph**: functions, classes, call chains, via tree-sitter + LSP-style type resolution | Many | **This is the "Linux kernel in minutes" one.** Its README claims the kernel (~28M LOC, 75K files) indexes in about 3 minutes, and it claims a 99% token reduction across 35 repos. Both are the project's own numbers. Local only, MIT, single binary written in C. `codebase-memory-mcp install` auto-registers with Claude Code and adds skills. The first index blocks until done |
| [semcode](https://github.com/facebookexperimental/semcode) (Meta, experimental) | Index of functions, types, macros, **call graphs and commit history** (tree-sitter + LanceDB) | C/C++ first; also Rust, Python, Zig | Built for the kernel community. Read-only MCP tools: `find_function`, `find_callers`, `find_callees`, `find_callchain`, `diff_functions`, `grep_functions`. Build from source with cargo, `semcode-index -s .`, register via `--mcp-config`. Claims ~500 ms change detection on a 93k-file tree. Vector search is "mostly untested" |
| [Serena](https://github.com/oraios/serena) | IDE-like **symbol tools** (find/edit by symbol) backed by language servers | Whatever has an LSP | Mature and widely used. Some of its file/shell tools overlap with Claude Code's own, and its docs say those are disabled by default in agent harnesses |

**Install safety:** some of these offer `curl … | bash` installers. Read the script first, or download the release and run it yourself. An MCP server has the same access to your machine as any program you run.

## How it changes prompting

With an index connected, steer Claude to it, especially in reviews:

```
Before reading files, use the code graph to find every caller of <function> and
every implementation of <interface>. Then read only those.
```

And in the review orchestrator prompt from [05](05-review-workflow.md), at the integration levels:

```
For each changed public function, query its callers through the index and check that
each caller still holds under the new behavior.
```

This is the step a grep-based reviewer most often skips on a big codebase, and the one that catches "fixed here, broke there."

## Keep the index fresh

An out-of-date index is worse than none, because the agent trusts it. Re-index after big merges or branch switches. semcode needs new files `git add`-ed before it sees them, and some upgrades need a full reindex.
