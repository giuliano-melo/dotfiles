---
name: linear-issue-writing
description: Write or rewrite Linear issues for frontend, BFF, or backend API layers. Covers issues only — epics, projects and initiatives use the project descriptions skill. Ask which layer an issue belongs to when it is not clear. Every issue must pass the humanizer before being saved to Linear.
license: GPL-3.0-only
metadata:
  version: "1.1.0"
---

# Issue writing

## When to use

Create or update Linear issues. Use the project descriptions skill for projects and initiatives.

## Identify the layer

An issue belongs to one of three layers: frontend (web), BFF, or backend API. When the layer is not evident from the title, labels, repository, or conversation, ask the user which repo, app, or tag the issue belongs to, using the question tool when available, before drafting. Titles and labels often carry an app name; treat such names as an answer about the layer, never as required wording, and do not reuse example app names in the issue.

## Principles

- One issue = one problem = one system. E2E issues belong to the repository owning the tests.
- Make issues self-contained. Use native Linear links for references.
- State concrete work and observable results. Do not invent requirements, dependencies, or generic open questions.
- Keep essential information and reference images visible.

## Structure

### Context

Explain the problem and expected outcome in 2–4 sentences.

### Scope

Use numbered, concrete actions. State what the tests prove, which dependencies are real or simulated, and where they run. For E2E, specify the framework and journey.

Include only the sections that apply to the issue's layer.

#### Frontend (web) layer

- Interface fields contract: table of the data shown to the user and what each is used for.
- Interface behavior: how the screen responds on success, invalid data, and integration failure. On timeout, state that the outcome was not confirmed; do not claim the operation failed or succeeded.
- Tests with the BFF or API simulated, stating that simulated dependencies do not replace backend validation.
- Do not include HTTP tables, payload contracts, or application logs; they belong to the layers below.

#### BFF layer

- Reference contract: endpoint with request and response examples using fictitious identifiers.
- Domain state mappings, when the contract exposes statuses: state codes and their meanings, without inventing conversions between systems.
- HTTP responses table: status, condition, and return. Follow the project's integration standard for upstream errors; do not convert an upstream internal error into a service-unavailable response unless the standard says so.
- Application logs, when requested or needed to investigate the behavior in scope: use the `application-logging-spec` skill and include the specification in the issue; follow the project's logging standard and do not invent logging requirements.
- Tests enter through the BFF HTTP API with the backend simulated and prove the BFF contract, not the backend's internal rules.

#### Backend API layer

- Reference contract: endpoint with request and response examples using fictitious identifiers.
- Business rules: field validation, domain behavior, idempotency, and concurrency handling.
- HTTP responses table: status, condition, and return, separating creation, retrieval, and update scenarios when applicable.
- Application logs, when requested or needed to investigate the behavior in scope: use the `application-logging-spec` skill and include the specification in the issue.
- Tests run against real test persistence with external dependencies simulated.

Do not duplicate work across issues or require unnecessary reports and approvals.

### Acceptance criteria

Use `- [ ]` checkboxes with verifiable outcomes, not repetitions of scope activities. Each layer proves only what its own tests can prove.

## Updating

Read the current issue and apply targeted edits. Preserve manual changes, images, attachments, and unrelated fields. Verify the saved result.

## Planning

When requested, apply relevant labels, use the team's estimation scale, and record actual blockers. Include testing effort without double-counting. Open decisions alone do not justify larger estimates.

Do not assign an owner or cycle without authorization.

## Before saving

Review with the humanizer, including subsequent edits. Confirm:

- Scope, contracts, tests, and criteria agree, and the layer sections match the issue's layer.
- Suggestions are distinguished from confirmed decisions.
- Logs and errors do not claim an unconfirmed outcome.
- Requested changes preserve existing work.
