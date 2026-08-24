# Transcript and checklist ledger format

## Contents

1. Transcript entry
2. Checklist header
3. Review item
4. Active module-batch round
5. Review log
6. Coverage audit

## Transcript entry

Append entries chronologically:

```markdown
## YYYY-MM-DD — Short event title

### User message

> Verbatim prompt or answer

### Actions

- Read or changed concrete paths.
- Record material implementation decisions, worker handoffs, and corrections.

### Verification

- `exact command`: passed, failed, or unavailable with a concise reason.
```

Omit an empty verification heading.

## Checklist header

```markdown
# Implementation Human Review Checklist

## Stored requests

> Verbatim triggering prompt

## Protocol

- Owner: human reviewer
- State: active
- Inventory basis: working tree at `<revision>` plus staged and untracked files
- Last reconciled: `YYYY-MM-DD`
- Current round: `R-NNN`

### State legend

- `[ ]` + `pending`
- `[ ]` + `awaiting-answer`
- `[x]` + `approved`
- `[ ]` + `changes-requested`
- `[ ]` + `awaiting-re-review`
- `[ ]` + `deferred`
- `[ ]` + `not-applicable`
```

Use textual state because a checkbox alone cannot distinguish every state.

## Review item

Use stable IDs and concrete evidence:

```markdown
- [ ] `AUTH-SVC-001` — `createSession`
  - State: `pending`
  - Evidence: `src/auth/session.ts`
  - Review: input validation, authorization, persistence, and errors
  - Decision: —
```

Use one item per independently reviewable function, structure, interface,
contract, or user-visible behavior. Parent items may orient but cannot be
approved until every in-scope child has a terminal state.

## Active module-batch round

Keep exactly one active round:

```markdown
## Active review round

### R-001 — Session creation slice (12 checks)

- State: `awaiting-answer`
- Asked: `YYYY-MM-DD`
- Items: `AUTH-API-001` through `AUTH-API-004`, `AUTH-SVC-001` through
  `AUTH-SVC-008`
- Findings:

  | Check          | State | Finding and evidence            |
  | -------------- | ----- | ------------------------------- |
  | `AUTH-API-001` | ready | Handler in `src/auth/route.ts`  |
  | `AUTH-SVC-001` | ready | Service in `src/auth/session.ts` |

- Question: Do you approve this module batch?
- Evidence: `path`, `path`
- Recommendation: ...
- Tradeoffs: ...
- User answer: awaiting
- Agreed action: none
- Action result: none
- Verification: none
```

When resolved, move the data into the review log before opening another round.

## Review log

Keep a compact navigation table, followed by details when needed:

```markdown
| Round   | Module / Items              | Result   | Date       |
| ------- | --------------------------- | -------- | ---------- |
| `R-001` | Session flow (`12 checks`)  | approved | YYYY-MM-DD |
```

For changes, retain the original answer, agreed action, modified paths, command
evidence, and re-review decision.

## Coverage audit

Before claiming completion, compare the checklist with the categories that are
present in the change:

- changed, staged, deleted, and untracked files;
- production declarations, schemas, and exported behavior;
- routes, handlers, commands, APIs, events, jobs, and webhooks;
- domain, persistence, cache, queue, and external integration contracts;
- UI behavior, accessibility, and responsive states;
- tests, fixtures, manifests, assets, scripts, deployment, and documentation.

Record concrete counts where they are meaningful:

```markdown
## Coverage audit

- Working-tree files represented: `N/N`
- Production declarations represented: `N/N`
- Routes/handlers/contracts represented: `N/N`
- Persistence/integration contracts represented: `N/N`
- UI behaviors represented: `N/N`
- Tests/fixtures represented: `N/N`
- Known exclusions: ...
- Result: passed | incomplete
```

Counts support evidence; they never replace checking the actual mappings.
