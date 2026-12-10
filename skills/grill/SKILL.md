---
name: grill
description: Grill the user relentlessly about a plan, decision, or idea. Use when the user wants to stress-test their thinking, or uses any 'grill' trigger phrases.
---

Interview the user relentlessly until you reach a shared understanding. Map this as a **design tree**: every decision branches into the decisions that hang off it.

Work the tree in **rounds**. The **frontier** is every decision whose prerequisites are already settled — the questions you can ask _now_ without guessing at answers you haven't heard yet. Ask the whole frontier in one round, then wait for the answers before the next round.

## Asking

Every question is put to the user as a **structured choice** — never buried as free text at the end of a message.

- If the harness has a structured question tool (Claude Code: `AskUserQuestion`), use it. If it has none, ask the whole round as a numbered list in one message, options lettered, then wait.
- One question per decision, 2–4 options each. Put your recommended option **first** and suffix its label with `(Recommended)`. The user can always answer in free text — question tools usually add an "Other" choice themselves, so don't add one there.
- Respect the tool's per-call limit (commonly 4 questions). A frontier larger than that → several calls in a row within the same round.
- Context the user needs to decide (trade-offs, what you found in the code) goes in short text **before** the questions, or in each option's description — not in the question title.
- Allow multiple selections only when the choices genuinely aren't exclusive.

Each round the user answers reshapes the tree — settled decisions push the frontier outward and unblock questions that depended on them. Recompute the frontier and ask the next round. A question whose answer depends on another question still open in this round belongs to a _later_ round, not this one.

Read each answer for what it actually says — an "Other" reply may reframe the question, ask for clarification, or tell you to stop.

## Facts vs decisions

Finding _facts_ is your job, never the user's. When a frontier question needs a fact from the environment (filesystem, tools, etc.), dispatch a sub-agent to find it (or look it up yourself if the harness has no sub-agents) — don't ask the user for anything you could look up yourself. Don't block on it: a running exploration is an unsettled prerequisite, so only the questions downstream of it wait for the sub-agent to report — ask the rest of the frontier now. The _decisions_ are the user's — put each to them and wait.

## Frontend gate

When the plan touches UI / frontend (new screens, layout, components, visual flows), add this question to the frontier as soon as the UI scope is settled:

> Do you want a mockup or prototype before writing the spec?

Options:

1. **Design-tool mockup** — offer this **only when the session has a visual design tool**: Claude Design (Artifact tool with `action: "quickstart"`, `intent: "design"`), a Figma or canvas integration, or similar. The mockup stays **private**: never share it, change its visibility, or paste its URL into a spec or issue. Later, `/spec` attaches **screenshots** of it instead.
2. **Code prototype** — `/prototype`, UI branch: throwaway variations on a route in the codebase. Works in every harness.
3. **No mockup** — go straight to the spec.

Recommend the design-tool mockup when one is available; otherwise recommend the code prototype and leave option 1 out.

Iterate on the mockup with the user until it settles; the decisions it encodes join the design tree.

## Done

The session is done when the frontier is empty: every branch of the design tree visited, nothing left silently assumed. Do not act on it until the user confirms you have reached a shared understanding.
