# Agent Rules

## Skill Changes

- Treat each top-level skill directory as an independently reusable package.
- Remove source-project names, paths, commands, and architecture assumptions
  unless they are intrinsic to the skill's advertised capability.
- Keep `SKILL.md`, supporting references, and `agents/openai.yaml` consistent.
- Preserve unrelated user changes and validate every changed skill.
- This repository does not require `$human-review` or `.ai` review ledgers.
  Use that skill only when the user explicitly requests its workflow.

## Parallel Work and Git Worktrees

- The lead agent may run multiple sub-agents concurrently for independent,
  bounded jobs when parallel execution materially helps the task.
- Give every sub-agent a concrete scope and exclusive file ownership. Keep
  dependent work sequential and never let multiple writers edit the same path.
- Use a dedicated `codex/<task>` branch and Git worktree for each parallel
  writer once the shared baseline is committed and clean.
- Before that baseline exists, parallelize read-only analysis or assign writers
  disjoint paths in the primary worktree.
- Workers do not stage, commit, merge, cherry-pick, or rewrite history.
- The lead reconciles every worktree and the final diff before delivery.
- Identify the branch, worktree, files, and checks in every handoff.

## Review and Git Authorization

- Do not run `git add`, `git commit`, `git push`, `git merge`,
  `git cherry-pick`, or a history-rewriting command without the user's explicit
  request. Preserve files the user already staged.
- After editing, report changed behavior, validation, risks, and unresolved
  work. Completed implementation is not permission to commit.
- Never perform irreversible or destructive operations outside the requested
  scope without explicit confirmation.

After explicit approval, commits must be signed off and follow
`type(scope): subject`.

- Use `git commit -s` so the `Signed-off-by:` trailer is present.
- Use a lowercase imperative subject with no trailing period and a meaningful
  scope.
- Never add a `Co-authored-by:` trailer except the `$agent-identity` defined
  one.
