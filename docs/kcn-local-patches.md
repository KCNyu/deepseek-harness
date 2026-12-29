# KCN local patches

The default branch of `KCNyu/deepseek-harness` is `kcn/maintain`. It carries the patches below and the packaging workflow. The current upstream base is `c66d0951286d8351e85186dc50d660ae2703ba4c`. Compare against the merged base with `git diff master...kcn/maintain -- packages` even when the mirror has advanced.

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

## Switch an installed fork build

Use the host-local installer with a fresh versioned prefix and set `NODE_SRC` to the verified Node executable in the current installation. Check the candidate CLI version, both profile configurations and a loopback web launch with an isolated home before switching.

1. Resolve the live `dsh-current` symlink and check that the running service uses that installation. Keep its directory. Save the link, service unit, launcher, profile manifests, lockfiles, patches and plugin links before changing them.
2. Check that the new prefix contains Cordis, `@deepseek-ai/dsh-im-bundle` and `@deepseek-ai/dsh-im-telegram-store`. Route the two IM dependencies through `dsh-current` in the web profile manifest, pnpm lockfile and installed links. Confirm the shared Cordis link follows the same pointer.
3. Restart only with explicit permission. Immediately before switching, check for running sessions, scheduled deliveries, headless jobs and connected clients. Stop if idle state cannot be verified. Replace the pointer atomically and restart the service.
4. Verify the process executable, CLI version, profile links, authenticated client bundle and schedule inventory. Check for HTTP 401 on a trusted host without credentials and 403 on an untrusted host. Require a successful RPC result for `clawockStudio/list`, `session/list` (pass `{"_request":{}}` as arguments) and `schedule/catalog`. HTTP 200 can carry an RPC error.
5. If verification fails, restore the saved pointer and changed profile files and links, restart the previous installation and repeat the checks. Use the target captured before this switch for rollback. Keep the backup until recovery has been verified.
