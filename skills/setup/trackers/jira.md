# Issue tracker: Jira

Issues and specs live in Jira. Use the **Atlassian MCP** tools for every operation — never the REST API by hand.

**Requires** the Atlassian MCP server connected to your harness (Claude Code, Codex, Cursor and others all accept MCP servers). If its tools aren't in the session, stop and tell the user — offer `tracker=github` or `tracker=local` instead.

## Config

Values come from `docs/agents/issue-tracker.md` when present; otherwise use the defaults and ask for anything missing.

| Key | Default | Notes |
|---|---|---|
| `cloudId` | — | `getAccessibleAtlassianResources` once per session; if several sites, ask the user which. |
| `project` | — | Project key (e.g. `ABC`). If unknown, list projects and ask the user which; then suggest `/setup` to save it. |
| `specType` | `Epic` | Issue type for a spec / wayfinder map. |
| `ticketType` | `Task` | Issue type for tickets; set its `parent` to the spec/map issue. |
| `labels` | none | Optional labels applied to every created issue (e.g. `agent-ready`). |

Pass `cloudId` as a **top-level** argument on every execute-family call, never inside `inputs`.

## Operations

- **Publish (create issue)**: `createJiraIssue` with project, issue type, summary, description (markdown). For a ticket, set `parent` to the spec/map key.
- **Fetch**: `getJiraIssue` (use `view: "evidence"` to include issue links); comments via `listJiraIssueComments` (discover it).
- **Comment**: `addOrEditJiraIssueComment`.
- **Blocking edge**: `createJiraIssueLink` via `executeWrite` with `linkType: "Blocks"`, `inwardIssue: <blocker>`, `outwardIssue: <blocked>`. If "Blocks" isn't valid on the site, call `listJiraIssueLinkTypes` and pick the type whose inward wording is "is blocked by".
- **Attach screenshots**: `uploadAttachmentToJiraIssue` (two phases: call with `filePath` → run the returned `uploadCommand` → call again with `fileId`). To show the image inline in the description instead, stop after phase 1 and pass the `fileId` via `inlineFileId` to `editJiraIssue`.
- **Close / transition**: `listJiraIssueTransitions` → `transitionJiraIssue`.
- **Assign to me**: `atlassianUserInfo` for the accountId → `editJiraIssue` assignee.

If an operation name above isn't in your tool list, call `discover` with the goal — never guess an operation name.

## When a skill says "publish to the issue tracker"

Create a Jira issue in the configured project.

## When a skill says "fetch the relevant ticket"

`getJiraIssue <KEY>` plus its comments.

## Wayfinding operations

Used by `/wayfinder`.

- **Map**: an issue of `specType` (Epic) with label `wayfinder-map`, holding the Destination / Notes / Decisions-so-far / Not-yet-specified / Out-of-scope body.
- **Child ticket**: a `ticketType` issue with `parent` = map, label `wayfinder-<type>` (`research`/`prototype`/`grilling`/`task`).
- **Blocking**: native "Blocks" links (see above). A ticket is unblocked when every blocker is in a Done status category.
- **Frontier query**: `searchJiraIssuesUsingJql` with `parent = <MAP> AND statusCategory != Done AND assignee IS EMPTY`, then drop any whose "is blocked by" links point to a not-Done issue (`getJiraIssue` with `view: "evidence"`); first by rank wins.
- **Claim**: assign to me — the session's first write.
- **Resolve**: comment the answer, transition to Done, then append a context pointer (title + link + gist) to the map's Decisions-so-far via `editJiraIssue`.
