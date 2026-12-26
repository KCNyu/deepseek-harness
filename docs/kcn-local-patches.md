# KCN local patches

The default branch of `KCNyu/deepseek-harness` is `kcn/maintain`. It carries the patches below and the packaging workflow. The current upstream base is `e018ed8b99eca2bef24dcd5299146e4e9ab002c4`. Compare against the merged base with `git diff master...kcn/maintain -- packages` even when the mirror has advanced.

Use `fork` for `KCNyu/deepseek-harness` and `upstream` for `deepseek-ai/deepseek-harness`. Local `master` tracks `upstream/master` and pushes to `fork/master`. Keep the mirror free of local commits. Never force-push during sync or push to upstream.

## Patch set

| # | Files | Intent |
|---|---|---|
| 1 | `packages/client/connection/src/client/index.ts` | `isLoopback: true`: this deployment is reached through the nginx/Tailscale trusted-host fence plus browser-session auth; upstream only treats the embedded web transport or a loopback page as the operator host, which disables Settings document editing on the remote entry. |
| 2 | `packages/api/session-controller/src/history.ts` | `DEFAULT_MAX_MESSAGES = 20` (for mobile first-load payload) and `paginate()` stops a page at 2000 events as well as at `maxMessages`; one message can carry a large tool-event burst. |
| 3 | `packages/api/session-controller/src/list.ts` | Adopt persisted Sessions whose `cwd` matches a Workspace in the web Host's `session.list`; headless Sessions bypass `session.create(workspaceId)` and otherwise stay Ungrouped. |

## Sync the mirror

Start with a clean checkout. Run each command only if the previous one succeeded. Review workflow changes before pushing. Keep all inherited workflows disabled on the fork, including any newly registered ones. Stop on divergence and investigate.

```sh
git fetch upstream master
git fetch fork
git merge-base --is-ancestor fork/master upstream/master
git merge-base --is-ancestor master upstream/master
git diff fork/master upstream/master -- .github/workflows
git switch master
git merge --ff-only upstream/master
git push fork master
git switch kcn/maintain
```

## Upgrade the patched build

Periodically sync the mirror, then merge the reviewed upstream snapshot into the maintenance branch. Resolve conflicts and stage the resolutions before reviewing the staged diff. Use `git merge --abort` to abandon a pending merge.

```sh
git switch kcn/maintain
git pull --ff-only fork kcn/maintain
git merge --no-ff --no-commit master
git diff --cached master -- packages
```

If Git reports that the branch is already up to date, skip the merge commit. Otherwise check the patch table, update the upstream base above to the merged SHA or matching tag, stage the edits, run `git diff --cached --check`, commit and push with `git push fork kcn/maintain`.

## Verify packaging

[The packaging workflow](../.github/workflows/kcn-patch-build.yml) runs on same-repository pull requests and pushes to `kcn/maintain` and accepts manual runs on that branch. Keep it on the default branch for manual dispatch. Check `gh workflow list --all --limit 100 -R KCNyu/deepseek-harness` after sync. Only KCN patch build should be active.

Confirm the pack job succeeded for the pushed SHA. It verifies the packed install and uploads the dsh and vendor families and the Landlock entry as `dsh-kcn-npm-<sha>` for 14 days. Before deploying separately, verify the extracted `COMMIT` against that SHA and run `sha256sum -c SHA256SUMS`. A push leaves the running installation unchanged.
