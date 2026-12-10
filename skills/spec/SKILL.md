---
name: spec
description: Turn the current conversation into a spec and publish it to the issue tracker (local markdown by default; GitHub Issues and Jira via tracker=github or tracker=jira) — no interview, just synthesis of what you've already discussed.
disable-model-invocation: true
---

This skill takes the current conversation context and codebase understanding and produces a spec. Do NOT interview the user — just synthesize what you already know.

Resolve the issue tracker with [../setup/TRACKER.md](../setup/TRACKER.md) (argument > `docs/agents/issue-tracker.md` > local markdown) and follow its adapter.

## Process

1. Explore the repo to understand the current state of the codebase, if you haven't already. Use the project's domain glossary vocabulary throughout the spec, and respect any ADRs in the area you're touching.

2. Sketch out the seams at which you're going to test the feature. Existing seams should be preferred to new ones. Use the highest seam possible. If new seams are needed, propose them at the highest point you can. The fewer seams across the codebase, the better - the ideal number is one.

   Confirm the seams: ask the user with a structured question (the harness's question tool when it has one, e.g. `AskUserQuestion` in Claude Code; otherwise a numbered list), recommended option first and marked `(Recommended)`.

3. If the conversation produced a **design-tool mockup** (via `/grill`'s frontend gate — Claude Design, Figma, a canvas tool): capture screenshots of its key screens (browser or screenshot tool if the harness has one, otherwise ask the user to export them) and save them under `.scratch/<feature-slug>/screenshots/`. **Never** put the mockup's URL in the spec, and never share it or change its visibility — screenshots are the only thing that leaves it. A `/prototype` in the codebase is referenced by its route/path instead.

4. Write the spec using the template below. Show the title and target (project/repo/path) and get the user's go-ahead, then publish it with the adapter's **publish** operation (Jira: issue type `specType`, default Epic). Attach the screenshots with the adapter's **attach screenshots** operation and reference them under **Solution**.

5. Report the created issue key/URL.

<spec-template>

## Problem Statement

The problem that the user is facing, from the user's perspective.

## Solution

The solution to the problem, from the user's perspective. If mockup screenshots were attached, reference them here (by attachment name) — never a link to the mockup itself.

## User Stories

A LONG, numbered list of user stories. Each user story should be in the format of:

1. As an <actor>, I want a <feature>, so that <benefit>

<user-story-example>
1. As a mobile bank customer, I want to see balance on my accounts, so that I can make better informed decisions about my spending
</user-story-example>

This list of user stories should be extremely extensive and cover all aspects of the feature.

## Implementation Decisions

A list of implementation decisions that were made. This can include:

- The modules that will be built/modified
- The interfaces of those modules that will be modified
- Technical clarifications from the developer
- Architectural decisions
- Schema changes
- API contracts
- Specific interactions

Do NOT include specific file paths or code snippets. They may end up being outdated very quickly.

Exception: if a prototype produced a snippet that encodes a decision more precisely than prose can (state machine, reducer, schema, type shape), inline it within the relevant decision and note briefly that it came from a prototype. Trim to the decision-rich parts — not a working demo, just the important bits.

## Testing Decisions

A list of testing decisions that were made. Include:

- A description of what makes a good test (only test external behavior, not implementation details)
- Which modules will be tested
- Prior art for the tests (i.e. similar types of tests in the codebase)

## Out of Scope

A description of the things that are out of scope for this spec.

## Further Notes

Any further notes about the feature.

</spec-template>
