# KCN local patches

This fork (`KCNyu/deepseek-harness`) carries a small set of deployment patches on
top of the released tag. They are maintained as ordinary commits on
`kcn/patches-<release>` (currently `kcn/patches-0.3.0-rc.4`), one commit per
patch, so the source is the source of truth and the host no longer edits
`node_modules` strings.

## Patch set

| # | Files | Intent |
|---|---|---|
| 1 | `packages/client/connection/src/client/index.ts` | `isLoopback: true`: this deployment is reached through the nginx/Tailscale trusted-host fence plus browser-session auth; upstream only treats the embedded web transport or a loopback page as the operator host, which disables Settings document editing on the remote entry. |
| 2 | `packages/api/session-controller/src/history.ts` | `DEFAULT_MAX_MESSAGES = 20` (for mobile first-load payload) and `paginate()` stops a page at 2000 events as well as at `maxMessages`; one message can carry a large tool-event burst. |
| 3 | `packages/api/session-controller/src/list.ts` | Adopt persisted Sessions whose `cwd` matches a Workspace in the web Host's `session.list`; headless Sessions bypass `session.create(workspaceId)` and otherwise stay Ungrouped. |

## Build (CI only)

`.github/workflows/kcn-patch-build.yml` runs on pushes to the patch branch and on
`workflow_dispatch`. It installs, builds, packs the `dsh` and `vendor` families
(plus the Landlock entry), verifies the packed install, and uploads
`dsh-kcn-npm-<sha>.tgz` as an artifact. Do not build the full tree on the host:
the box has ~2 GiB RAM.

Inherited upstream workflows are not registered on this fork; only this
workflow should be enabled.

## Upgrading to a new release

1. `git fetch origin --tags && git merge dsh-v<next>` (upstream tag) into the
   patch branch; resolve conflicts in the three files above.
2. Push; CI packs and verifies.
3. Install the artifact on the host with `pnpm`/`npm` using the `file:` tarball
   map that `scripts/release/verify-packed-install.ts` builds, then restart
   `dsh.service`.

Until that install path is exercised on this host, the running 0.3.0-rc.1
install is still patched by the host script `/usr/local/bin/dsh-patch.sh`
(equivalent changes in the built `lib/`), and `dsh-patch.sh --check` remains the
runtime check.
