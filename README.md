# grillspec

Agent skills for a spec-driven engineering flow: interview first, write the spec, slice it into tickets, implement test-first, review against the spec. Works in Claude Code, Codex, Cursor and any agent that loads [Agent Skills](https://agentskills.io).

Adapted from [mattpocock/skills](https://github.com/mattpocock/skills) (MIT).

## Main flow

```
grill-docs ──► spec ──► tickets ──► implement ──► review
 (interview     (publish  (tracer-bullet  (TDD at agreed   (standards ×
  + glossary     spec)     tickets with    seams, commit    spec, 2 axes)
  + ADRs)                  blocking edges)  locally)
```

- **Frontend changes**: `grill` asks whether to make a mockup first — in a design tool when the session has one (only screenshots go into the spec), or a `prototype` in code.
- **Hard bugs**: `diagnose`.
- **Work too big for one session**: `wayfinder`.

## Skills

| Skill | What it does | Invoked by |
|---|---|---|
| `grill` | Relentless interview in rounds of structured questions; frontend mockup gate | model or user |
| `domain` | Maintains the `CONTEXT.md` glossary + ADRs | model or user |
| `grill-docs` | `grill` + `domain` | user |
| `spec` | Conversation → spec → tracker | user |
| `tickets` | Spec → vertical-slice tickets with blocking edges | user |
| `implement` | Update from the default branch, branch, TDD, migration rules, review, local commit | user |
| `tdd` | Red → green at agreed seams | model or user |
| `review` | Two-axis review (standards / spec) since a fixed point | model or user |
| `modules` | Deep-module vocabulary (reference) | model or user |
| `setup` | Per-repo tracker + domain-doc config | user |
| `diagnose` | Feedback-loop-first bug diagnosis | model or user |
| `prototype` | Throwaway logic/UI prototypes | model or user |
| `research` | Primary-source research by a background agent | model or user |
| `handoff` | Compact the session for a fresh agent | user |
| `merge-conflicts` | Resolve an in-progress merge/rebase | model or user |
| `wayfinder` | Map of decision tickets for huge efforts | user |
| `writing-for-agents` | How to write skills / `AGENTS.md` / `CLAUDE.md` | model or user |

## Issue trackers

Three trackers are supported. `spec`, `tickets`, `review` and `wayfinder` all resolve the tracker the same way.

| Tracker | How to select | Needs |
|---|---|---|
| **Local markdown** (default) | nothing, or `tracker=local` | nothing — files under `.scratch/<feature>/` |
| **GitHub Issues** | `tracker=github` | the `gh` CLI, authenticated |
| **Jira** | `tracker=jira` | the Atlassian MCP server connected to your agent |

```
spec                   # local markdown (default)
spec tracker=github    # GitHub Issues via gh
spec tracker=jira      # Jira via the Atlassian MCP
```

Resolution: argument > `docs/agents/issue-tracker.md` (written by `setup`) > local markdown. Run `setup` once in a repo to make GitHub Issues or Jira its default. Details in [skills/setup/TRACKER.md](skills/setup/TRACKER.md) and the adapters in [skills/setup/trackers/](skills/setup/trackers/).

## Guardrails baked in

- Questions to the user are structured choices, recommended option first — through the agent's question tool when it has one, a numbered list otherwise.
- `implement` updates from the default branch before starting, commits locally, and never pushes, opens PRs, merges or deploys without explicit authorization in the current message.
- Migrations: generated only by the project's own migration tool; run only against a local or isolated development database, after showing the target.
- Writes to a shared tracker (GitHub, Jira) are shown and confirmed before the first one.
- Design-tool mockups stay private; specs get screenshots, never links.

## Install

### Claude Code

```bash
claude plugin marketplace add jmmaraujo55/grillspec
```

```bash
claude plugin install grillspec@grillspec
```

Skills are then available as `/grillspec:spec`, `/grillspec:grill-docs`, etc.

### Codex

```bash
codex plugin marketplace add jmmaraujo55/grillspec
```

```bash
codex plugin add grillspec@grillspec
```

Invoke a skill by name (`$spec`, `$grill-docs`) or pick it from `/skills`.

### Cursor

```bash
cursor-agent plugin marketplace add https://github.com/jmmaraujo55/grillspec
```

Then run `/plugins` inside the agent and install `grillspec` from that marketplace. Skills are available as `/spec`, `/grill-docs`, etc.

### Any other agent

```bash
npx skills@latest add jmmaraujo55/grillspec
```

Install **all** the skills together: `spec`, `tickets`, `review`, `wayfinder` and `implement` read the tracker rules that live in `setup`.

### Name collisions

Claude Code namespaces plugin skills (`/grillspec:spec`), so nothing collides there. Other agents may not. In Cursor, and in loose-file installs via `npx skills`, a skill here that shares its name with one you already have (`spec`, `tdd`, `prototype`, `research`, `implement`, …) is shadowed by it. In those agents, don't keep grillspec alongside [mattpocock/skills](https://github.com/mattpocock/skills) or another pack with the same skill names — remove one first.

### Then, once per repo (optional)

Run the `setup` skill to pick GitHub Issues or Jira instead of local markdown, and to choose where the glossary and ADRs live.

### Names in this README

Skills are written by their bare name (`spec`). Inside the skills you will see `/spec`-style mentions; read them as "the `spec` skill", whatever prefix your agent uses.

## License

MIT. Original work © Matt Pocock, modifications © Joao Araujo — see [LICENSE](LICENSE).
