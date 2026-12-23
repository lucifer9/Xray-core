---
name: upstream-sync
description: Synchronize a long-lived local Git patch stack with its upstream branch while preserving local features, detecting exact or partial upstream overlap, shrinking absorbed patches, and validating the residual delta. Use when asked to fetch, rebase, merge, compare, or sync upstream changes into this repository without opening a PR.
compatibility: Requires git and a repository with an upstream remote. This repository uses upstream/main, stacked local/* topic branches, dev as the integration branch, and the patch ledgers under docs/local-patches/.
---

# Upstream Sync

Maintain the smallest behaviorally necessary local delta over the current upstream. Do not preserve a local commit merely because it existed before the sync.

## Required repository model

For this repository, use this dependency order:

```text
upstream/main
└── main
    ├── local/tun-carrier-policy
    │   └── local/route-exclusions
    │       └── local/direct-echo
    ├── local/panel
    └── fix/tun-udp-self-loop

dev = --no-ff merge of local/direct-echo, local/panel, and the fix/* branches, then maintenance documentation
```

`main` is a clean upstream mirror. The TUN topics form a stacked patch queue; `local/panel` and each `fix/*` branch are independent topics on `main`. The `fix/*` branches hold bug fixes that upstream lacks, kept until upstream fixes the bug. `dev` is the validated integration branch: a `--no-ff` merge of `local/direct-echo`, `local/panel`, and the `fix/*` branches, followed by the maintenance documentation commits.

Read `docs/local-patches/tun-network-path-safety.md`, `docs/local-patches/balancer-panel.md`, and `docs/local-patches/upstream-bug-fixes.md` before changing refs. Treat their behavior units and upstream statuses as the source of truth for what local functionality must remain.

## Safety boundaries

- Read repository instructions, `git status`, tracked diffs, remotes, branch tracking, and the patch ledger before changing refs.
- Stop if tracked worktree or index changes are present unless the user explicitly says how to preserve them.
- Never delete, reset, clean, overwrite, or add unrelated untracked files.
- Never sync directly on the current stable `dev`; use a backup ref and a temporary `sync/<date>` branch or separate worktree.
- Never push, force-push, delete remote branches, or update a deployed/shared branch without explicit approval.
- Keep `main` free of local patches and update it only by fast-forward from `upstream/main`.
- Prefer rebase for this private patch queue. Do not merge upstream into every topic branch.
- Do not use patch-id equivalence as proof of behavioral equivalence.
- Do not keep two implementations, hidden fallbacks, or compatibility bypasses when upstream partially absorbs a feature. Rewrite the local patch to the residual behavior only.

## Phase 1: Inspect and freeze the old state

Run the read-only preflight helper:

```bash
.pi/skills/upstream-sync/scripts/preflight.sh upstream/main dev
```

Record:

- old upstream base;
- old integration tip;
- topic branch tips;
- current tree hash;
- tracked worktree/index status;
- current ledger statuses.

Create a timestamped backup branch before rewriting history:

```bash
backup="backup/dev-before-upstream-sync-$(date +%Y%m%d-%H%M%S)"
git branch "$backup" dev
```

Use a temporary branch or worktree for all integration work:

```bash
sync_branch="sync/upstream-$(date +%Y%m%d-%H%M%S)"
git switch -c "$sync_branch" dev
```

If `dev` is shared or deployed, keep it unchanged until the complete sync branch passes validation.

## Phase 2: Fetch and inspect upstream

Fetch without changing local branches:

```bash
git fetch upstream
```

Inspect upstream changes since the ledger's `Checked against` commit, prioritizing paths touched by local patches:

```bash
git log --oneline <old-base>..upstream/main -- \
  transport/internet \
  app/dns/localdns \
  proxy/tun \
  infra/conf/tun.go
```

Detect exact or near-exact patch candidates:

```bash
git cherry upstream/main dev
git log --left-right --cherry-mark --oneline upstream/main...dev
```

Interpret these only as candidate signals. Different patches may implement the same behavior, and similar patches may omit required lifecycle, error, concurrency, or platform semantics.

## Phase 3: Classify overlap by behavior unit

Use the ledger's issue-level behavior units. For each relevant upstream commit, assign one state:

| State | Meaning | Local action |
|---|---|---|
| `local-only` | Upstream lacks the behavior | Retain the local patch |
| `candidate` | Possible overlap not yet proven | Inspect code and run contract tests |
| `partial` | Upstream implements only part | Remove duplicated hunks and retain a minimal residual patch |
| `absorbed` | Upstream contains the same patch/behavior | Drop the local patch |
| `superseded` | Different upstream design satisfies the full contract | Drop the local implementation |
| `diverged` | Upstream behavior conflicts with required local behavior | Keep an explicit minimal delta and document why |

A feature is absorbed only when its behavior tests and invariants pass without the local implementation. File overlap, API-name similarity, or successful conflict resolution is not enough.

When upstream partially absorbs a commit:

1. split the local commit if it contains multiple behavior units;
2. remove the upstream-provided portion;
3. keep only missing behavior;
4. update tests so they assert the residual contract at the highest stable seam;
5. avoid introducing a second source of truth.

## Phase 4: Rebase the patch stack in dependency order

Rebase or rebuild topics in this order:

1. `local/tun-carrier-policy`
2. `local/route-exclusions`
3. `local/direct-echo`
4. `local/panel`
5. each `fix/*` branch

`local/tun-carrier-policy`, `local/panel`, and the `fix/*` branches rebase onto `upstream/main`; `local/route-exclusions` and `local/direct-echo` rebase onto their newly validated parent topic. Use temporary topic refs while working when existing topic branches must remain stable.

Then rebuild `dev`: create a `--no-ff` merge of the new `local/direct-echo`, `local/panel`, and `fix/*` tips, and cherry-pick the maintenance documentation commits that followed the previous merge commit onto it. Code changes never live in `dev` itself.

For each topic:

1. rebase onto its new parent;
2. review every skipped or conflict-resolved commit;
3. drop fully absorbed behavior;
4. rewrite partially absorbed commits into residual deltas;
5. if the topic had a conflict or its `git range-diff` shows any commit other than `=`, run the tests of the packages it changes before proceeding; an unchanged topic is covered by the integration run in Phase 5;
6. update its ledger entries.

Enable recorded conflict reuse, but review every reused resolution:

```bash
git config rerere.enabled true
git config rerere.autoupdate false
```

Never accept a rerere result solely because it applies cleanly.

## Phase 5: Validate behavior and history

Review first, then test the final tree once. A fix found in review after the tests means running them again.

### Review the history and delta

Compare the old and new patch queues, including each `fix/*` branch:

```bash
git range-diff <old-base>..<old-direct-echo> upstream/main..<new-direct-echo>
git range-diff <old-base>..<old-panel> upstream/main..<new-panel>
git range-diff <old-base>..<old-fix> upstream/main..<new-fix>
```

Review the final delta:

```bash
git diff --stat upstream/main..<new-tip>
git diff --check upstream/main..<new-tip>
```

Check specifically for duplicated logic, stale compatibility branches, swallowed errors, lost warnings, weakened fail-closed behavior, generated-file drift, and unmentioned public configuration changes.

### Required checks

Run these on the integration tree in every sync. They are independent, so run them in parallel:

```bash
go build ./...
go test -race ./transport/internet ./app/dns/localdns ./proxy/tun ./proxy/freedom ./app/panel ./app/metrics ./app/observatory/burst ./core
go test -race ./app/router -skip TestChinaSites
go test ./infra/conf -run '^TestTunConfig'
go run ./infra/vprotogen/main.go -mode check -pwd ./
(for os in linux windows freebsd; do GOOS=$os GOARCH=amd64 CGO_ENABLED=0 go vet -testinggoroutine=false ./transport/internet ./app/dns/localdns ./proxy/tun || exit 1; done)
```

The race run replaces a plain run of the same packages. The vet loop is the cross-platform check: it type-checks the platform files and tests that a macOS build skips, so it replaces separate application builds and test-binary builds.

When a local patch starts or stops changing a package, update this list in the same sync.

### Conditional checks

Run a check when the upstream range, a conflict resolution, or a local edit meets its trigger:

| Trigger | Check |
|---|---|
| The shared stack in `proxy/tun` (`stack.go`, `stack_echo.go`, `tcp_*.go`, `udp_*.go`) changed | `go test ./proxy/wireguard ./proxy/masque` |
| Freedom's UDP dial or `transport/internet/system_dialer.go` changed | Run `TestUDPRedialsWhenSocketTakesTunSourcePort` on upstream without the fix, to decide whether F2 is absorbed |
| `core/xray.go`, `infra/conf/xray.go`, or `app/metrics` changed | Start a built binary from a JSON configuration with `metrics.listen` on loopback and request `/panel/api/status`; the panel tests bypass JSON configuration |
| `infra/conf/tun.go` or `proxy/tun/config.proto` changed | `run -test` on a configuration combining TUN, route exclusion, and Direct Echo |
| Android, iOS, or Darwin files or build tags in `proxy/tun` changed | `GOOS=android` and `GOOS=ios` with `GOARCH=arm64 CGO_ENABLED=0 go build ./proxy/tun` |
| Linux route, carrier, or Echo code changed | `TestLinux.*Smoke` as root in an isolated network namespace through `orb`, with `XRAY_TUN_PRIVILEGED_SMOKE=1`; report it as not run if the VM is unavailable |

Add any other check only for a concrete risk in this sync's changes, and name that risk in the report.

### Known baseline failures

These also fail on untouched upstream. Accept them as listed, and investigate only a different failure:

- `app/router` `TestChinaSites` needs `resources/geosite.dat`, which is absent locally.
- Android `infra/conf` test binaries and the full Android application fail to link with `github.com/wlynxg/anet: invalid reference to net.zoneCache`.
- `go vet` reports unreachable code in `infra/conf/xray.go` and protobuf-message copylocks in `transport/internet/splithttp`.
- `go vet` reports `testing.T.Fatal` called from a non-test goroutine in `transport/internet/finalmask_tcp_test.go`, so the vet loop disables that analyzer. Remove the flag once upstream fixes the test.

## Phase 6: Update the ledger and promote

For every behavior unit touched by the sync, update:

- `Upstream status`;
- `Upstream commits`;
- `Checked against`;
- `Residual delta`;
- `Verification`.

The ledger's verification entries are history. Phase 5 alone decides which checks the next sync runs.

Do not store the only mapping in commit messages or Git notes. Commit hashes and patch IDs are secondary identifiers; the behavior unit and its tests are primary.

Promote the validated topic tips and integration branch only after all checks pass. Preserve the backup ref until the user accepts the sync result. Do not push unless explicitly requested.

## Final report

Report:

- old and new upstream bases;
- old backup ref;
- new topic and integration tips;
- absorbed, partial, superseded, and retained behavior units;
- required checks run, and each conditional check run with its trigger;
- unresolved risks or platform checks not run;
- whether any push or remote mutation occurred.
