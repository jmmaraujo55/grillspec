# Issue tracker resolution

Skills that publish or fetch issues (`/spec`, `/tickets`, `/review`, `/wayfinder`) resolve **which tracker** to use the same way, then follow that tracker's adapter.

Three trackers are supported:

| Tracker | Argument | Needs |
|---|---|---|
| Local markdown (default) | `tracker=local` | nothing — files under `.scratch/` |
| GitHub Issues | `tracker=github` | the `gh` CLI, authenticated |
| Jira | `tracker=jira` | the Atlassian MCP server connected to the harness |

## 1. Resolve the tracker

First match wins:

1. **Argument** — the user passed `tracker=jira`, `tracker=github`, or `tracker=local` (also accept the bare words `jira`, `github`/`gh`, `local`).
2. **Repo config** — `docs/agents/issue-tracker.md` exists and names a tracker in its first heading (`# Issue tracker: Jira` / `GitHub` / `Local Markdown`).
3. **Default** — `local`.

State the resolved tracker in one line before publishing anything ("Publishing to Jira project ABC"). When it resolved by **default** (no argument, no repo config), also say once per session that GitHub Issues and Jira are available: "Publishing to local markdown in `.scratch/`. GitHub Issues and Jira are also supported — pass `tracker=github` / `tracker=jira`, or run `/setup` to make one the repo default."

If the resolved tracker's requirement is missing (no `gh`, no Atlassian MCP tools), say so and ask whether to fall back to local markdown — never fall back silently.

## 2. Load the adapter

- Jira → [trackers/jira.md](trackers/jira.md)
- GitHub → [trackers/github.md](trackers/github.md)
- Local → [trackers/local.md](trackers/local.md)

The adapter defines: how to **publish**, **fetch**, **link blocking edges**, **attach screenshots**, and the **wayfinding operations**. When the repo config file exists, its values (project key, issue types, labels, repo) override the adapter defaults.

## 3. Writes are external

Publishing to Jira or GitHub writes to a shared system. Before the first write of a session, show the user what will be created (titles + target project/repo) and get their explicit go-ahead (structured question when the harness has a question tool). `local` needs no confirmation.

## Mockups and screenshots

Design-tool mockups (Claude Design artifacts, Figma files, canvases) are **private and stay private** — never put a mockup URL in an issue, never share one or change its visibility. If a mockup exists, capture screenshots of it (browser or screenshot tool if the harness has one, otherwise ask the user to export them) and attach the image files using the adapter's **attach screenshots** operation.
