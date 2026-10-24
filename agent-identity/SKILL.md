---
name: agent-identity
description: "MUST use before any git commit, and before any GitHub operation with the gh CLI. Defines two identities: the Maintainer Account (global git config) and the Agent Account (Kal'tsit <ama10@sne.moe>). Covers Co-authored-by and Signed-off-by trailers, gh login verification, and the split between gh (GitHub management) and git (all git actions)."
---

# Agent Identity

## Identities

| Account | Identity | Used for |
| --- | --- | --- |
| Maintainer Account | Global git config (`git config --global user.name` / `user.email`) | Commit author, committer, `Signed-off-by:`, every git action |
| Agent Account | `Kal'tsit <ama10@sne.moe>` | `Co-authored-by:` trailer, every `gh` operation |

## Rules

1. Every commit an agent creates MUST use `git commit -s`. The `Signed-off-by:` trailer MUST come from the global git config. NEVER set or override `user.name`, `user.email`, `GIT_AUTHOR_*`, `GIT_COMMITTER_*`, or `--author`.
2. Every commit an agent creates MUST include exactly this trailer:
   `Co-authored-by: Kal'tsit <ama10@sne.moe>`
   NEVER add any other `Co-authored-by:` trailer.
3. Do all git actions with `git` and the pre-configured global git config: clone, fetch, pull, push, checkout, branch, merge, rebase, tag, remote, credentials. NEVER change git config, remotes, credential helpers, or SSH settings to make an action work.
4. Use `gh` ONLY to manage GitHub resources: repositories, issues, pull requests, reviews, releases, workflows/actions runs, labels, gists, API queries.
5. NEVER use `gh` for git connections or git actions. Forbidden: `gh auth setup-git`, `gh repo clone`, `gh repo sync`, `gh pr checkout`, `gh auth login`, `gh auth switch`, `gh auth logout`, `gh auth refresh`, `gh config set git_protocol`. Use the `git` equivalent instead (`git clone`, `git fetch` + `git checkout`, etc.).
6. Before the first `gh` operation in a session, verify the logged-in GitHub user is the Agent Account. If verification fails, STOP and report to the user. NEVER log in, switch accounts, or continue with another account.

## Commit

```sh
git commit -s --trailer "Co-authored-by: Kal'tsit <ama10@sne.moe>" -m "<subject>" -m "<body>"
```

Requires git ≥ 2.32. On older git, put the trailer as the last line of the message body; `-s` appends `Signed-off-by:` after it.

Check the result:

```sh
git log -1 --format='%an <%ae>%n%(trailers)'
```

Expected: author equals the global config identity; trailers contain one `Co-authored-by: Kal'tsit <ama10@sne.moe>` and one `Signed-off-by:` with the global config identity.

When a repository has its own commit rules (message format, scopes), follow them in addition to these rules.

## gh Login Verification

```sh
gh auth status --active --hostname github.com
gh api user --jq .email
```

Pass: the second command prints `ama10@sne.moe`.

If it prints an empty value or `null` (email not public), use:

```sh
gh api user/emails --jq '.[] | select(.email == "ama10@sne.moe") | .email'
```

Pass: prints `ama10@sne.moe`. Any other result, an API error, or `gh` not logged in: verification failed. STOP and report the logged-in login (`gh api user --jq .login`) to the user. NEVER run `gh auth refresh` or any other auth command to fix scopes or login.

## Examples

| Task | Use |
| --- | --- |
| Create a PR from a pushed branch | `git push` then `gh pr create` |
| Check out a PR locally | `git fetch origin pull/<N>/head:<branch>` then `git checkout <branch>` |
| Clone a repo | `git clone <url>` |
| Create a GitHub repo | `gh repo create <name> --private` (no `--clone`, no `--push`; then add the remote and push with `git`) |
| Merge a PR on GitHub | `gh pr merge <N>` |
| Re-run a workflow | `gh run rerun <id>` |
