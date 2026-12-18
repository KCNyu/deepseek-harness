# KCN local patches

The fork (`KCNyu/deepseek-harness`) maintains all deployment patches on `master`, currently based on `dsh-v0.3.0-rc.4`. Local `master` tracks `fork/master`. Fetching `origin` refreshes the upstream development reference `origin/master`. Only merge selected release tags into the fork. Never push to `origin` or force-push the maintenance branch.

## Patch set

| # | Files | Intent |
|---|---|---|
| 1 | `packages/client/connection/src/client/index.ts` | `isLoopback: true`: this deployment is reached through the nginx/Tailscale trusted-host fence plus browser-session auth; upstream only treats the embedded web transport or a loopback page as the operator host, which disables Settings document editing on the remote entry. |
| 2 | `packages/api/session-controller/src/history.ts` | `DEFAULT_MAX_MESSAGES = 20` (for mobile first-load payload) and `paginate()` stops a page at 2000 events as well as at `maxMessages`; one message can carry a large tool-event burst. |
| 3 | `packages/api/session-controller/src/list.ts` | Adopt persisted Sessions whose `cwd` matches a Workspace in the web Host's `session.list`; headless Sessions bypass `session.create(workspaceId)` and otherwise stay Ungrouped. |

## Build in CI

[The packaging workflow](../.github/workflows/kcn-patch-build.yml) runs on pushes to `master` and supports manual dispatch. It packs the dsh and vendor families and the Landlock entry, verifies the packed install, and uploads the `dsh-kcn-npm-<sha>` artifact with `COMMIT` and `SHA256SUMS` for 14 days. Keep inherited workflows disabled on the fork.

## Upgrade to a new release

Start with a clean checkout. Set `tag` to the chosen upstream release, for example `dsh-v0.3.0-rc.4`.

```sh
git switch master
git pull --ff-only fork master
git fetch origin --tags
git merge --no-ff "refs/tags/${tag:?set the release tag}"
```

Resolve any conflicts and finish the merge. Review `git diff "$tag" HEAD -- packages` against the patch table, update the base tag above, commit any adjustments and run `git push fork master`.

Confirm the pack job succeeded for the pushed SHA. Before deploying separately, verify the artifact's `COMMIT` against that SHA and run `sha256sum -c SHA256SUMS` in the extracted directory. A push leaves the running installation unchanged.
