---
name: human-review
description: Build, track, resume, and close a durable, transcript-led human review of repository changes. Use when the user requests a structured implementation review, review checklist, question-answer-action workflow, approval tracking, module-batched walkthrough, or persistent review record. Do not activate merely because ordinary repository edits are being made.
---

# Human Review

Create a durable audit trail and let the human approve, revise, defer, or reject
one coherent module batch at a time. Treat the transcript as chronological
history and the checklist as current review state.

## Required files

Use:

- `.ai/transcript.md` for material prompts, decisions, actions, failures,
  corrections, validation, and review checkpoints in chronological order.
- `.ai/checklist.md` for the complete review inventory, stable IDs, current
  question, answers, actions, evidence, and approval state.

Read [references/ledger-format.md](references/ledger-format.md) completely before
creating or restructuring either file. Never store secrets, credentials,
private keys, raw tokens, or generated dependency contents in a ledger.

During parallel work, designate one lead as the sole ledger writer. Other
workers may read the ledgers and report material events and evidence to the lead.

## Reconstruct context

Before opening or resuming a review:

1. Read the repository instructions and skills applicable to changed paths.
2. Read `.ai/transcript.md` and `.ai/checklist.md` completely when they exist.
3. Inspect the working tree plus changed, staged, deleted, and untracked files
   without changing them.
4. Reconcile the request, transcript, checklist, implementation, and worker
   reports.

Do not ask the first review question until this preflight is complete.

## Record material events

Append a material user request, correction, approval, rejection, deferral,
scope change, implementation request, Git request, or stop request before acting
on it. Preserve the user's wording when practical and redact secrets.

After acting, append material changes, failures, corrective reruns, and
validation evidence. Do not rewrite history to make it appear cleaner.

## Build the checklist from evidence

Inventory the surfaces that actually exist in the reviewed change, such as:

- repository structure, ownership boundaries, dependencies, configuration, and
  vendored assets;
- changed production types, interfaces, functions, schemas, and exported
  behavior;
- routes, handlers, jobs, commands, APIs, webhooks, events, and serialized
  contracts;
- domain behavior, persistence, migrations, caches, queues, and external
  adapters;
- views, components, interaction states, validation, accessibility, and
  responsive behavior;
- security, authentication, authorization, privacy, and client/server trust
  boundaries;
- tests, fixtures, documentation, scripts, deployment artifacts, intentional
  removals, unsupported behavior, and deferrals.

Give every independently reviewable item a stable ID. Never renumber an existing
ID; append a new one when scope grows. Store the triggering request and state the
inventory basis and known coverage limits.

## Run module-batch rounds

Review one owning module or tightly coupled vertical slice per conversation.
Aim for 10–50 independently tracked checks when the inventory is large enough;
use a smaller complete batch when the entire scope has fewer checks. Split an
oversized module and combine only directly coupled smaller areas.

Prioritize decisions that can invalidate downstream work:

1. architecture, ownership, and trust boundaries;
2. public or cross-module contracts;
3. domain and use-case behavior;
4. persistence and external integrations;
5. UI, accessibility, and responsive behavior;
6. tests, deployment, documentation, and cleanup.

Each round states its module, item count and IDs, compact findings, implemented
behavior, why it matters, recommendation, tradeoffs, and one explicit decision
request. A batch approval covers only listed checks whose work is complete;
partial answers retain per-check state.

## Persist answers, actions, and results

Before acting on an answer, append it to the transcript and active round, then
set each affected check to one of:

- `pending`
- `awaiting-answer`
- `approved`
- `changes-requested`
- `awaiting-re-review`
- `deferred`
- `not-applicable`

For requested changes, preserve approved checks, record the agreed action,
implement only that scope, verify it, record evidence, and set affected checks
to `awaiting-re-review`. Implementation is not approval.

## Resume and close safely

On continuation, record the message, repeat preflight, find the sole active
round, and continue without replaying approved questions. Keep at most one
active `awaiting-answer`, `changes-requested`, or `awaiting-re-review` round.

Close only when every item is approved, deferred, or not applicable; requested
actions are implemented and re-reviewed; validation passed or its failure was
accepted; and the ledgers agree. Review completion never grants permission to
stage, commit, push, merge, deploy, or rewrite history.

## Integrity rules

- Prefer source paths, declarations, diffs, and command output over prior
  claims.
- Preserve stable IDs, historical failures, and previous answers.
- Never approve an item, child, or parent on the assistant's authority.
- Record assistant work as actions, not human decisions.
- Keep the user-facing review self-contained even though ledgers persist state.
