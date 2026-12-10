---
name: setup
description: Configure a repo for the grillspec skills — pick its issue tracker (local markdown, GitHub Issues, or Jira) and domain doc layout. Optional; skills default to local markdown without it.
disable-model-invocation: true
---

# Setup

Scaffold the per-repo configuration the grillspec skills read:

- **Issue tracker** — where specs and tickets live. Resolution rules: [TRACKER.md](TRACKER.md).
- **Domain docs** — where `CONTEXT.md` and ADRs live, and how skills consume them.

Optional: without it, skills write specs and tickets as local markdown under `.scratch/`. Run it to move a repo to **GitHub Issues** or **Jira**, and to save the project key and issue types so skills stop asking.

This is a prompt-driven skill, not a script. Explore, present what you found, confirm with the user, then write.

## Process

### 1. Explore

Read what exists; don't assume:

- `git remote -v` — GitHub repo? Which one?
- `CLAUDE.md` / `AGENTS.md` at the repo root — does either exist? Already an `## Agent skills` section?
- `CONTEXT.md`, `CONTEXT-MAP.md`, `docs/adr/`, `src/*/docs/adr/`
- `docs/agents/` — prior output of this skill?
- `.scratch/` — sign the local-markdown convention is already in use
- Monorepo signals — `pnpm-workspace.yaml`, `workspaces` in `package.json`, populated `packages/*`

### 2. Ask

Summarise what's present and missing, then ask the user with structured questions (the harness's question tool when it has one, e.g. `AskUserQuestion` in Claude Code; otherwise a numbered list), recommended option first and marked "(Recommended)".

**A — Issue tracker.** Always offer all three: **Local markdown**, **GitHub Issues**, **Jira**. Recommend GitHub Issues when exploration found a GitHub remote and the `gh` CLI is authenticated; otherwise recommend Local markdown. Offer Jira as usable only when the Atlassian MCP tools are present in the session — if they aren't, say so in the option's description.

- Jira → get the `cloudId` (`getAccessibleAtlassianResources`), list projects and ask which project key. Then ask in one call: spec issue type (default `Epic`), ticket issue type (default `Task`), optional labels (default none).
- GitHub → confirm the repo inferred from `git remote`.
- Local → nothing more to ask.

**B — Domain docs.** Default single-context (`CONTEXT.md` + `docs/adr/` at the root) — write it without asking. Offer multi-context (`CONTEXT-MAP.md`) only when exploration found monorepo signals.

### 3. Confirm

Show a draft of:

- The `## Agent skills` block for `CLAUDE.md` / `AGENTS.md` (selection rules in step 4).
- `docs/agents/issue-tracker.md` — copy of the chosen adapter from [trackers/](trackers/), with a `## Config` block filled in (Jira: cloudId, project, specType, ticketType, labels; GitHub: owner/repo).
- `docs/agents/domain.md` — from [domain.md](domain.md).

Let the user edit before writing.

### 4. Write

**Pick the file to edit:** `CLAUDE.md` if it exists, else `AGENTS.md`. If neither exists, ask which to create. Never create one when the other exists. If an `## Agent skills` block already exists, update it in place.

```markdown
## Agent skills

### Issue tracker

[one-line summary — e.g. "Jira project ABC (Epic specs, Task tickets)"]. See `docs/agents/issue-tracker.md`.

### Domain docs

[single-context | multi-context]. See `docs/agents/domain.md`.
```

### 5. Done

Tell the user which skills now read these files (`/spec`, `/tickets`, `/review`, `/wayfinder`, and anything reading `CONTEXT.md`). They can edit `docs/agents/*.md` directly later; a per-call `tracker=` argument still overrides the file.
