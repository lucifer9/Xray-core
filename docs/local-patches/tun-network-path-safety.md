# Local patch ledger: TUN network path safety

This file tracks the behavior that remains local relative to the checked upstream mirror. The maintained object is the residual behavior delta, not the original commit hash.

## Patch stack

Checked against: `main@b1ed35bdafa1625a8764fe8df95009fc66df0841` (equal to `upstream/main` at sync time).

The clone now has an `upstream` remote, and `main` mirrors `upstream/main`. The 2026-09-29 and 2026-09-30 synchronizations used the existing `main` without fetching, moving `main`, or pushing.

```text
main b1ed35bd
├── local/tun-carrier-policy  5436cdd3
│   └── local/route-exclusions  671754e8
│       └── local/direct-echo  affff367
├── local/panel  7eec3768  (see balancer-panel.md)
└── fix/tun-udp-self-loop  a5f33022  (see upstream-bug-fixes.md)

dev = --no-ff merge of local/direct-echo, local/panel, and the fix/* branches, then maintenance documentation
```

Before the 2026-09-29 synchronization, the base was `e5e85ca9` and the integration tip was `130d133a`. The previous topic tips were `ee4bb321`, `684a1777`, `6c6b79f0`, and `eee79670`. The 2026-09-29 and 2026-09-30 syncs were accepted and their `backup/*-before-main-rebase-*` refs removed.

## Upstream status vocabulary

| Status | Meaning |
|---|---|
| `local-only` | Upstream does not provide the behavior |
| `candidate` | Possible overlap has not yet been proven |
| `partial` | Upstream provides part of the behavior; retain only the residual delta |
| `absorbed` | Upstream fully provides the same patch or behavior |
| `superseded` | A different upstream design satisfies the complete behavior contract |
| `diverged` | Upstream conflicts with a required local invariant |

## Behavior units

All rows below are checked against `main@b1ed35bd`; the 2026-12-31 sync retains every residual behavior and the existing statuses. Verification and platform limitations are recorded below the table. No complete local commit was absorbed or dropped; units 01, 02 and 10 shrank to residual deltas (see the 2026-10-19 integration decisions), unit 01 shrank again on 2026-10-22, and unit 04 shrank on 2026-10-29.

| Issue | Behavior unit | Local branch | Local commit | Upstream status | Upstream commits | Residual delta |
|---|---|---|---|---|---|---|
| 01 | Lifecycle-scoped dial controls | `local/tun-carrier-policy` | `5436cdd3` | `partial` | `fe2ae23f`, `23e22923` | Closable scoped controller registration (`RegisterScopedDialerController`), one stable snapshot of permanent and scoped controllers per dial, and local DNS dials through that snapshot. Fail-closed controller errors, `BindError` aborts, the controller-before-socket-option order, and UDP controllers receiving the destination rather than the wildcard listen address are upstream behavior |
| 02 | Process-wide Outbound carrier policy ownership | `local/tun-carrier-policy` | `5436cdd3` | `partial` | `fe2ae23f`, `3071fbfa` | Single lifecycle owner, restart-safe cleanup, family isolation, and loopback exemption. Upstream now fails a connection leg when the TUN controller cannot bind it, but keeps one permanent controller and one interface for both IP versions. The carrier binder calls the platform `setinterface` unchanged, so upstream's Windows `BindError` and single-family UDP retry apply to it |
| 03 | Linux Outbound carrier tracking | `local/tun-carrier-policy` | `5436cdd3` | `local-only` | — | Observer-before-snapshot startup, route/link refresh with failure-log de-duplication, and family-specific default-route selection |
| 04 | macOS Outbound carrier tracking | `local/tun-carrier-policy` | `5436cdd3` | `partial` | `6a4274ab` | Routing-socket observation, usable-route selection, and iOS limitation. Family-specific socket binding in `setinterface` is upstream behavior |
| 05 | Windows default-route carrier tracking | `local/tun-carrier-policy` | `5436cdd3` | `partial` | `c7245c03`, `1f304916`, `8989adfd`, `3071fbfa` | Family-specific route selection, combined-metric ordering without Wi-Fi preference, policy ownership, observer-before-snapshot startup, and failure cleanup; scoped-controller integration for upstream WFP DNS resolution; upstream weak host send guard driven by the per-family carriers and the local tracking refresh; reuse upstream route-table APIs and route/interface notifications, and upstream's dual-stack detection in `setinterface` |
| 06 | Common CIDR Automatic system route planner | `local/route-exclusions` | `671754e8` | `local-only` | — | Deterministic normalization, subtraction, capacity checks, fuzz coverage, and large fixture |
| 07 | Linux Excluded route prefixes | `local/route-exclusions` | `671754e8` | `local-only` | — | Common plan installation, incremental ownership, and reverse rollback |
| 08 | macOS Excluded route prefixes | `local/route-exclusions` | `671754e8` | `local-only` | — | Exclusions after protected-default expansion and owned-route rollback |
| 09 | Windows Excluded route prefixes | `local/route-exclusions` | `671754e8` | `local-only` | — | Wintun routes derived from the common route plan |
| 10 | Optional Echo prober seam | `local/direct-echo` | `affff367` | `partial` | `70ef97d5`, `8703fdb1` | Upstream answers Echo in the stack itself, which is Local Echo. Residual: `StackOptions.EchoProber` diverts requests to a prober, the stack owns its lifetime and waits for in-flight replies on Close, replies carry the remote TTL, and missing carriers produce network unreachable from the TUN gateway |
| 11 | Bounded Direct Echo engine | `local/direct-echo` | `affff367` | `local-only` | — | Shared sockets, remapping, matching, limits, carrier replacement, single-stack family degradation, cancellation, and shutdown |
| 12 | Linux Direct Echo transport | `local/direct-echo` | `affff367` | `local-only` | — | Raw ICMPv4/ICMPv6 transport bound to the Linux carrier interface |
| 13 | macOS Direct Echo transport | `local/direct-echo` | `affff367` | `local-only` | — | Family-specific Darwin raw-socket binding and reply metadata |
| 14 | Direct Echo activation | `local/direct-echo` | `affff367` | `local-only` | — | Public configuration, supported-platform activation, startup validation with per-family carrier degradation, ICMP network-unreachable reporting, documentation, and explicit unsupported-platform failure |
| 15 | FreeBSD carrier policy integration | `local/tun-carrier-policy` | `5436cdd3` | `partial` | `c1958dba`, `1dd2a0bd` | Retain upstream escape FIB implementation and system DNS takeover; connect it to the lifecycle owner, publish per-family carriers only after successful FIB synchronization, invalidate carriers on synchronization failure, and wait for monitor shutdown using a pollable descriptor |
| 16 | FreeBSD Excluded route prefixes | `local/route-exclusions` | `671754e8` | `local-only` | — | Apply the common planner after upstream protected-default expansion, validate before interface creation, and propagate route rollback failures |

## 2026-12-31 integration decisions (`main@b1ed35bd`)

`main` advanced from `cb0b20ee` to `b1ed35bd` (v26.12.31) with 27 commits; local `main` already matched upstream. Clean dev `eb75073c` (tree `d68db0f5f0f35f3757e5148e2f13eed8ebe34f45`) was preserved at `backup/dev-before-upstream-sync-20261231-170943`; the sync was accepted and the ref removed. Old topic tips in stack order: `056acb8c`, `2e1ec39c`, `931e0c57`, `bd24a0b0`, `113ac26b`. Merge `2ff782ae` integrates the new topic tips before the 25 maintenance commits. At the operator's request, the rewritten `dev`, `local/*`, and `fix/tun-udp-self-loop` branches were force-pushed to `origin` with leases on their old tips. No deployment.

- `567dbc26` removes the `app/routing` and `app/router/session` wrapper interfaces and updates `proxy/tun/tun_system_dns.go` to call `router.ContextFromSession`; `dac0d69e` replaces `session.Outbounds` with a single `session.Outbound` and adds `Name() string` to `proxy.Outbound`. Neither touches units 01–16; see `balancer-panel.md` and `upstream-bug-fixes.md` for the panel and freedom adaptations.
- `8aedd6d4` (XDRIVE `db` backend), `1b02833e` (own WebSocket implementation), `632c549b` (gRPC over `common/http2` and `net/http`), `06479763` (MASQUE over `common/http2`), and `fcb1f685` (`tsudoku` finalmask) all dial through Xray's `FinalMask`/`serviceDial` closures or wrap existing connections, so scoped dialer controllers still apply. `12c8adde` fixes default local DNS initialization and continues to use `localdns.New()`. `efb2a9d7` (`TimeoutWrapperReader` Interrupt/Close propagation), `9ee9ed6e` (`OriginalDestination`), and `d58322b5` (WireGuard/MASQUE UDP response source address) do not touch units 01–16.
- Units 01–16 keep their statuses and residual deltas unchanged. All three TUN topic commits rebased without conflicts and `git range-diff` shows all three patch-identical (`=`).

## Verification at current baseline

Go 1.27.5, Darwin arm64. All required checks of the upstream-sync skill passed on the integration tree (`go build ./...`, race tests for `transport/internet`, `app/dns/localdns`, `proxy/tun`, `proxy/freedom`, `app/panel`, `app/metrics`, `app/observatory/burst`, `core`, and `app/router -skip TestChinaSites`, `infra/conf -run '^TestTunConfig'`, `vprotogen -mode check`, and the Linux/Windows/FreeBSD `go vet` loop), plus `git diff --check` and queue `range-diff`. Additional targeted race tests for `app/proxyman/outbound` and `proxy/dns` also passed (to cover the `Outbound.Name()` adaptation). No conditional check was triggered. No privileged TUN smoke tests or foreign runtime tests ran.

## 2026-12-23 integration decisions (`main@cb0b20ee`)

`main` advanced from `88227214` to `cb0b20ee` (v26.12.22) with 18 commits; local `main` already matched upstream. Clean dev `83b05f2f` (tree `55cb1a10a0515f4ffc9c7067231aa4e0d25cb7fd`) was preserved at `backup/dev-before-upstream-sync-20261223-101808`; the sync was accepted and the ref removed. Old topic tips in stack order: `032f94d6`, `0bfd59a0`, `237268e8`, `43338cd3`, `aafe2bee`. Merge `8b279664` integrates the new topic tips before the 23 maintenance commits. At the operator's request, the rewritten `dev`, `local/*`, and `fix/tun-udp-self-loop` branches were force-pushed to `origin` with leases on their old tips, and the retired `fix/xhttp-h3-dial-leak` was deleted locally and on `origin`. No deployment.

- `0176bef6` adds an optional per-handler flow admission hook. It was the only conflict: `handler.go` keeps upstream's `flowAdmission` field and setter next to the carrier policy fields. The hook runs in `HandleConnection`, so it covers TCP and UDP flows and not ICMP Echo, with or without a prober.
- `0a6b25fb` drops packets to multicast and `255.255.255.255` in `stack.input`, before `handleICMP`. Direct Echo therefore no longer probes those destinations. Unit 10 takes this unchanged.
- `d936ae39` (TURN finalmask) dials through the `MaskDialer` closures. Its fallback lookup uses `net.DefaultResolver`, as freedom, SRV/TXT lookups, and the realm finalmask already did, so it adds no new kind of path around the carrier policy. `58d5fcd6` and `0d9a2f51` replace the HTTP/2 client but keep Xray's dial function. `a9f182b3` wraps `ListenSystemUDP` on Windows; the system dialer opens its UDP sockets with its own `ListenConfig`.
- Units 01–16 keep their statuses and residual deltas. The other commits do not touch them. `git range-diff` shows route exclusions patch-identical, carrier policy changed only at the conflict, and Direct Echo changed only in context. The rebuilt tree differs from a direct merge of upstream into the old `dev` only by that conflict resolution.

## Verification at `main@cb0b20ee`

Go 1.27.5, Darwin arm64. All required checks of the upstream-sync skill passed on the integration tree, including the Linux, Windows, and FreeBSD vet loop. Conditional: the shared stack changed, so `proxy/wireguard` and `proxy/masque` tests ran and passed. The carrier-policy and Direct Echo tips also passed their package tests. The other conditional checks were not triggered. No privileged TUN run and no foreign runtime tests.

## 2026-12-18 integration decisions (`main@88227214`)

Fetched 79 commits since `676eaf66`; local main already matched upstream. Clean dev `993a16d2` (tree `1b21641077be6ac3baa90322213da23c8fdfa0cc`) was preserved at `backup/dev-before-upstream-sync-20261218-100548`, since removed. Old topic tips in stack order: `591ac99b`, `33a0565d`, `b906312c`, `121c4ecc`, `cf9635ad`, `189e4d32`. Merge `3be7d562` integrates the three surviving topic heads before the 21 maintenance commits. No push or deployment.

- Units 01–16 retain the upstream contributions and residuals listed above. Keep caller context through the local DNS move (`78275015`, `b813aa5f`), cancel dispatches before releasing resources and close UDP flows before waiting for Echo (`1c5a1fbf`). Keep the per-family guard in the consolidated Windows file (`862e59a2`).
- `d9131d38` assigns protobuf 11 to GUID. Exclusions remain 12 and Direct Echo moves to 13. JSON keys are unchanged; regenerate old serialized configurations from JSON or Echo will not be enabled.

## Verification at `main@88227214`

Go 1.27.5, Darwin arm64: full build, internet, app/dns/localdns and TUN tests including race, TestTunConfig, protobuf check, range-diff and diff --check passed. Linux, Windows and FreeBSD amd64 test binaries for those three packages compiled and linked. Core, panel, freedom, TUN, conf and splithttp packages also cross-built for those targets and Android/iOS arm64. No privileged TUN smoke or foreign runtime tests. See the panel and fixes ledgers for integration checks.

## 2026-11-09 integration decisions (`main@676eaf66`)

`main` advanced from `a4a3dff5` to `676eaf66` (v26.11.9), adding 24 upstream commits. The old integration tip is `be8a8c81`, its tree is `45dda56614cdda29a7f2514100c7154c13241bc0`, and the old topic tips are `9cf73430`, `bd497d9b`, `79c2a62b`, `de97df64`, `78560042`, and `513477c1`. The clean worktree was frozen with `backup/dev-before-upstream-sync-20261109-202901` and `backup/*-before-sync-20261109-202901`, which remain for acceptance. Topics were rebased using temporary `sync/*-20261109-202901` refs; integration was rebuilt as one no-fast-forward octopus merge followed by the maintenance documentation commits, which folds in the second panel merge `fd8f8015`. No remote refs or deployed processes were changed. The global `url.ssh://git@github.com.insteadof https://github.com` rewrite sends the `https` upstream URL to SSH, which the configured key could not authenticate; fetching used a command-scoped `url.https://github.com/.insteadOf=https://github.com/` override. The SSH signing key needs a passphrase and no agent was available, so with the operator's approval the rewritten commits were created unsigned through command-scoped `commit.gpgsign=false`. Remote URLs and persistent signing settings were not changed.

- `967ade1e` extends `autoSystemWfpBlockLeak` with `all`, `allexceptlan`, bare ports and port ranges, `tcp`/`udp`, `icmp`, and CIDR scopes, and always allows loopback, DHCP, and IPv6 neighbor discovery. In `tun_windows.go` it warns about DNS servers outside the TUN for every filter set, passes the filters to `dnsOutsideTUN`, and enables `resolveOnOwn` under `block.systemDNS() && updater != nil`. This was the sync's only conflict, in the carrier-policy commit: take upstream's structure and keep the local condition `t.options.AutoOutboundsInterface != ""`, because the local stack removes `updater`. Unit 05 keeps its residual delta: the resolver still takes one scoped-controller snapshot per dial, and the weak host send guard still reads the per-family carriers. Unit 09 still builds `covered` from the planned routes, so a DNS server inside an excluded prefix is reported as outside the TUN. Values that cover public addresses (`all`, `allexceptlan`, `tcp`, `udp`, ports) also block other programs' traffic to `autoSystemRoutingTableExclude` prefixes, which leave through the physical interface; Xray's own sockets stay exempt. The existing `tcp/<port>` values already behaved this way, and the filter does not change which routes are installed, so no code changed.
- `ad98ffd4`, `36756ad6`, and `2d287bbd` log Windows IPv6 setup failures instead of exiting when `DisabledComponents` turns IPv6 off, and then make `misconfigtun` treat IPv6 as unrouted. Unit 05 selects the IPv6 carrier from the IPv6 route table; without a usable IPv6 default route, `selectWindowsDefaultRoute` returns `errNoOutboundCarrier`, which `refresh` treats as family degradation rather than a startup error, so the carrier policy does not reintroduce the exit. The guard families still follow `route6`, as upstream's do. This was reasoned from the code; Windows was not run.
- `2e4c13d8` closes and removes an inbound whose `Start` fails after the manager is running. A failed TUN `Start` already releases its stack, prober, tracker, interface, and carrier policy (and with it carrier ownership), and leaves the handler fields nil; the following `Close` does nothing, since `CloseIfExists` skips typed nil pointers. No change.
- `63ca2e0c` (freedom `finalRules` `logLevel` and `delay`, MASQUE default policy), `fff4acac` (cancellable WireGuard endpoint lookup, still through Xray's `dns.Client`), `858c44f4` (UdpHop), `a52db8f6` (`TimeoutWrapperReader` returns `ErrReadTimeout`; the TUN handler uses it as upstream does), `abecd7d9` (geodata `.dat.gz`), XDRIVE (`556767e4`, `043d2e47`, `af8f9673`), mux (`bb335c6b`, `5745dea2`), uTLS and REALITY (`3d3a5041`, `a5d52d2d`, `924a5e78`), dependency, CI, and version commits do not touch units 01–16. A search of the upstream non-test diff for new dial, listen, HTTP transport, resolver, or raw socket calls found only the WireGuard lookup moved into a goroutine.
- `git range-diff` shows the carrier-policy commit changed only in the resolved hunk; the route-exclusion and Direct Echo commits are patch-identical. No local behavior was newly absorbed, superseded, dropped, or reduced. Before the ledger update, the rebuilt integration tree (`dd96b4e9d5a305cad70a5b8dcc1160a136647cbc`) differed from `git merge-tree --write-tree be8a8c81 upstream/main` only by that resolution replacing the conflict markers in `tun_windows.go`.

## Verification at `main@676eaf66`

Validated on 2026-11-09 against `main@676eaf66` using Go 1.27.3 on macOS arm64.

- The carrier-policy and route-exclusion tips each passed `go build ./...`, `go test` for `transport/internet`, `features/dns/localdns`, and `proxy/tun/...`, and `infra/conf -run '^TestTunConfig'`; Windows vet passed for `proxy/tun` at the carrier-policy tip, and Darwin, Linux, Windows, and FreeBSD vet at the route-exclusion tip. The Direct Echo tip passed `go build ./...` and `go test ./proxy/tun/...`.
- The integration passed `go build ./...`, `go test` and `go test -race` for `transport/internet`, `features/dns/localdns`, and `proxy/tun/...`, `go test ./infra/conf` plus race for `^TestTunConfig`, and `go test` for `app/proxyman/...`, `proxy/wireguard`, `proxy/masque`, `core`, `common/buf`, `common/mux`, and `app/dispatcher`. The panel and fix checks are recorded in their ledgers.
- Darwin arm64, Linux arm64/amd64, Windows amd64, and FreeBSD amd64 application builds passed, and the internet, localdns, TUN, config, panel, metrics, router, burst, freedom, and splithttp test binaries compiled/linked for each with `-exec=/usr/bin/true` (compile/link only on foreign targets), and `app/proxyman/inbound`, which has no tests, compiled. Android arm64 internet, localdns, and TUN test binaries compiled/linked. Darwin vet passed for the affected packages, and Linux, Windows, and FreeBSD vet for internet, localdns, and TUN.
- `vprotogen -mode check`, `vformat -mode check`, queue range-diffs, and `git diff --check` passed. The built Darwin application passed `run -test` with a combined TUN, automatic-route exclusion, Direct Echo, balancer, and loopback metrics configuration; this validates configuration, not privileged traffic forwarding.
- No privileged macOS TUN/ICMP end-to-end tests, Linux privileged/runtime tests, Windows/FreeBSD runtime behavior (including the new WFP values and `DisabledComponents` handling), or Android/iOS execution ran. iOS was not compiled in this sync.

## 2026-11-01 integration decisions (`main@a4a3dff5`)

`main` advanced from `0afec660` to `a4a3dff5` (v26.10.31), adding 10 upstream commits. The old integration tip is `3931341a`, its tree is `f6db9b231b3f2b91fe072dc347e1683004239f92`, and the old topic tips are `65b24c9e`, `cbbb503c`, `5dcbceb6`, `2028b710`, `df7f43b8`, and `a0ad53d6`. The clean worktree was frozen with `backup/dev-before-upstream-sync-20261101-123657`, which remains for acceptance. Topics were rebased using temporary `sync/*-20261101-123657` refs; integration was rebuilt as a no-fast-forward octopus merge followed by the previous maintenance documentation commits. No remote refs or deployed processes were changed. The configured SSH key could neither authenticate the fetch nor sign local rewritten commits; fetching used a command-scoped HTTPS URL rewrite override, and local commits used command-scoped signing overrides. Remote URLs and persistent signing settings were not changed.

- `6cdd323a` extends Windows WFP leak filters to TCP/UDP ports and expands `dns` to port 53, the Windows DNS Client, and TCP/UDP 853. It does not supply scoped lifecycle ownership, family-specific carrier selection, route exclusions, or Direct Echo, so units 01–16 keep their existing status, upstream absorption references, and residual delta. Take upstream's validation, filters, DNS requirements, and resolver activation under the expanded system-DNS condition unchanged; the resolver still takes one scoped-controller snapshot per dial, and the weak host send guard still reads the per-family carriers. Excluded routes still determine the routes installed and used for DNS coverage checks.
- `d1140de2` upgrades the pinned protobuf generators (Go v1.36.12, gRPC v1.6.2) and removes the fictitious compiler version. The TUN schema keeps upstream WFP field 10, Direct Echo field 11, and exclusions field 12. The generated file merged cleanly with the new header, and the new generator's check mode passes at both schema-changing topic tips and integration; no manual regeneration was needed.
- `6ea0ab5d` disables MPTCP by default only for inbound TCP listeners; explicit `sockopt.TcpMptcp` still applies. `316e07a5` and `e7a69fa8` add XHTTP server `h2Params` and OPTIONS uplinks, not a new outbound dial path. `0c3402d7` adds streaming gzip decoding to the existing geodata download path; `bc7c8952` changes HTTP response reading; `9b8190f5` rejects empty SNI in the shared TLS/QUIC ClientHello parser. None bypasses scoped carrier controls. `6ca6d8a6` fixes CLI iteration over explicit balancer tags (see the panel ledger); `a4a3dff5` bumps the version.
- All eight code commits rebased without conflicts or skipped commits. `git range-diff` shows carrier policy, all three panel commits, and both fixes patch-identical; exclusions and Direct Echo differ only in context around upstream's WFP configuration expansion. No local behavior was newly absorbed, superseded, dropped, or reduced. Before the new ledger update, the rebuilt integration tree (`71b97efe0d937c92ec7a42a4c5965ff99cdf14c3`) exactly matched `git merge-tree --write-tree 3931341a upstream/main`, confirming that rebuilding the queue introduced no extra tree changes.

## Verification at 2026-11-01 baseline (`main@a4a3dff5`)

Validated on 2026-11-01 against `main@a4a3dff5` using Go 1.27.3 on macOS arm64.

- Every topic tip and every panel commit passed `go build ./...`; each topic passed its targeted package tests before integration. The integration passed `go test` and `go test -race` for `transport/internet`, `features/dns/localdns`, and `proxy/tun/...`, plus targeted TUN config tests with and without race detection. Panel, metrics, router (excluding the asset-dependent `TestChinaSites`), burst, freedom, and splithttp tests passed; panel/router mutation, burst latest-sample, and both fix packages also passed race checks.
- Additional integration tests passed for all of `infra/conf`, `core`, `proxy/http`, `common/protocol/tls`, `common/protocol/quic`, `app/geodata`, `proxy/wireguard`, `proxy/masque`, and `app/proxyman/outbound`. XHTTP OPTIONS plain-mode, CORS preflight, header-limit, and H3 failure cleanup tests passed explicitly; upstream skips the OPTIONS TLS subtests on arm64.
- Affected-package vet passed except upstream's existing `infra/conf/xray.go:674` unreachable-code warning and splithttp's protobuf-message copylocks warnings. The same warnings were reproduced on an untouched `upstream/main@a4a3dff5` worktree; no unrelated code was changed. All other analyzers passed with `-unreachable=false` only for `infra/conf` and `-copylocks=false` only for splithttp. Linux, Windows, and FreeBSD component vet passed for internet, localdns, and TUN.
- Darwin arm64, Linux arm64/amd64, Windows amd64, and FreeBSD amd64 application builds passed. The affected internet, localdns, TUN, config, panel, metrics, router, burst, freedom, and splithttp test binaries compiled/linked for each with `-exec=/usr/bin/true` (compile/link only on foreign targets). Android arm64 internet/localdns/TUN binaries compiled/linked; the full Android application and config package were not tried because of the previously recorded `wlynxg/anet` link failure. iOS arm64 TUN compiled/linked with `CGO_ENABLED=1`, but the host linker assumed macOS and no iPhoneOS SDK is installed: this does not establish a deployable iOS build.
- `vprotogen -mode check`, `vformat -mode check`, queue range-diffs, and `git diff --check` passed. The built Darwin application passed `run -test` with a combined TUN, automatic-route exclusion, Direct Echo, and loopback metrics configuration; this validates configuration, not privileged traffic forwarding.
- No privileged macOS TUN/ICMP end-to-end tests ran (non-interactive sudo is unavailable). The Orb Linux VM was stopped; Linux privileged/runtime/race tests, Windows/FreeBSD runtime behavior, and Android/iOS execution were not run.
- Static inspection found a separate upstream risk in `316e07a5`: `ListenXH` parses `h2Params` after binding a listener and returns on a type error without explicitly closing it. This server startup error path is independent of local F1 and was not changed or runtime-reproduced in this sync. Normal XHTTP package/race tests do not establish its cleanup correctness.

## 2026-10-29 integration decisions (`main@0afec660`)

`main` advanced from `2dfee4b8` to `0afec660` with 2 commits. No local commit was absorbed or dropped, and no behavior unit changed. The old integration tip was `f9d596a3`, and the old topic tips were `412f8875`, `a26699ef`, `14acb343`, `1b43460f`, `b46b2c94`, and `40b0a0e1`. The sync was accepted and its `backup/*-before-sync-20261029-174338` and `backup/dev-before-upstream-sync-20261029-174338` refs were removed. The operator had fast-forwarded `main` and pushed it to `origin/main` before the sync; after it, the rewritten `dev`, `local/*`, and `fix/*` branches were force-pushed to `origin` with leases on their old tips at the operator's request.

- `55eecaed` moves `proxyman.InboundConfig` to the end of `config.App` in `infra/conf`, so the inbound manager is created after the router, DNS, observatory, and metrics apps. No local code looks up a feature while apps are created; the only local `inbound.Manager` lookup is in `panel.New`, which `MetricsHandler.Start` calls after every feature is registered. The TUN topics do not touch `infra/conf/xray.go`, and `go test ./infra/conf` passes with upstream's updated `TestXrayConfig`.
- `0afec660` only bumps the version in `core/core.go`.
- All topics rebased without conflicts, and `git range-diff` shows every commit patch-identical. The code tree of the new integration tip differs from the old one only in the three upstream files.

## Verification at 2026-10-29 baseline (`main@0afec660`)

Validated on 2026-10-29 against `main@0afec660` using Go 1.27.3 on macOS arm64.

- Each topic tip passed `go build ./...`.
- The integration tree passed `go test` and `go test -race` for `./transport/internet ./features/dns/localdns ./proxy/tun/...`, `./infra/conf -run '^TestTunConfig'`, `./proxy/freedom`, and `./transport/internet/splithttp`, plus `go test` for all of `infra/conf`, `core`, `proxy/wireguard`, `proxy/masque`, and `app/proxyman/outbound`. `vprotogen -mode check`, `vformat -mode check`, and `git diff --check` passed.
- Darwin arm64, Linux arm64/amd64, Windows amd64, and FreeBSD amd64 application builds passed, and the affected-package test binaries, including `infra/conf`, compiled/linked for each with `-exec=/usr/bin/true`. Linux, Windows, and FreeBSD vet passed for `transport/internet`, `features/dns/localdns`, and `proxy/tun/...`. Android test binaries compiled/linked except `infra/conf`, which was not tried (known `wlynxg/anet` link failure); iOS arm64 `proxy/tun` compiled/linked with `CGO_ENABLED=1`.
- Linux privileged tests through `orb`, Windows/FreeBSD runtime behavior, Android/iOS execution, and privileged macOS TUN end-to-end behavior were not run in this sync.

## 2026-10-29 integration decisions (`main@2dfee4b8`)

`main` advanced from `1b1647cd` to `2dfee4b8` with 17 commits. No complete local commit was absorbed or dropped; unit 04 shrank. The old integration tip was `78783dc5`, and the old topic tips were `9a3ff492`, `120a5a13`, `66db7097`, and `c9af85f4`. The sync was accepted and its `backup/*-before-sync-20261029-151049` and `backup/dev-before-upstream-sync-20261029-151049` refs were removed. `main` was fast-forwarded and pushed to `origin/main` before the sync; after it, the rewritten `dev` and `local/*` branches were force-pushed to `origin` with leases on their old tips, and the `fix/*` branches were pushed. All of this was at the operator's request.

- `6a4274ab` makes Darwin `setinterface` set only the option of the socket's family. Unit 04 already did exactly this, so the hunk is now upstream behavior and takes upstream's comment. Upstream's `TestSetinterfaceSocketFamilies` binds the dual-stack UDP socket that the local `TestSetInterfaceBindsIPv6SocketWithoutIPv4Option` covered, so the local test was removed; `TestSelectDarwinDefaultRouteSkipsUnusableEarlierRoute` and the Direct Echo binding test stay.
- `3071fbfa` gives the local DNS client and the Windows `resolveOnOwn` resolver a socket of the DNS server's IP version, makes Windows `setinterface` bind IPv4 only on dual-stack UDP and return `BindError`, and retries a Windows UDP dial with a single-family socket on `BindError`. Both resolvers keep the per-dial controller snapshot of unit 01 after upstream's network selection. The system dialer keeps the snapshot call and takes upstream's retry unchanged; `common/errors.Error` unwraps, so the retry still sees a `BindError` returned through the carrier controller. Units 01 and 05 list `3071fbfa` for this; their residual behavior is unchanged.
- `78b5a6ec` generates `.pb.go` files with `infra/vprotogen` (in-process `protocompile`, header `protoc v6.33.5`) and checks them in CI. `proxy/tun/config.pb.go` was regenerated in the route-exclusions commit, which only changed its header from `v7.36.2`; the Direct Echo commit needed no change, and `vprotogen -mode check` passes at both commits and on the integration tree.
- `229799a7` and `613d8147` change the freedom outbound (`blockDelay`, `fragment`/`noises` warnings), `8a3c0cbf` fixes Darwin TCP keepalive options, `bca08ac0` fixes Linux IPv6 `process` routing, and the DNS outbound, geodata, file loader, `api adrules`, WebSocket, XDRIVE, and dependency commits do not touch units 01–16.
- `git range-diff` shows the carrier-policy commit changed as described above. The route-exclusion commit no longer changes `config.pb.go`'s header and import grouping, which now match upstream's generator; its other differences are context. The Direct Echo commit differs only around the removed Darwin test.
- `dev` now also merges `fix/xhttp-h3-dial-leak` and `fix/tun-udp-self-loop`; see `upstream-bug-fixes.md`.

## Verification at 2026-10-29 baseline (`main@2dfee4b8`)

Validated on 2026-10-29 against `main@2dfee4b8` using Go 1.27.3 on macOS arm64.

- Each of the three TUN topic commits passed `go build ./...`, Darwin `go vet` for `transport/internet`, `features/dns/localdns`, and `proxy/tun/...`, Linux, Windows, and FreeBSD vet for the same packages, `go test` for those packages, and `infra/conf -run '^TestTunConfig'`.
- The integration tree passed `go test` and `go test -race` for `./transport/internet ./features/dns/localdns ./proxy/tun/...`, `./infra/conf -run '^TestTunConfig'`, `./proxy/freedom`, and `./transport/internet/splithttp`, plus `go test` for `proxy/wireguard`, `proxy/masque`, and `app/proxyman/outbound`. `vprotogen -mode check`, `vformat -mode check`, and `git diff --check` passed.
- Darwin arm64, Linux arm64/amd64, Windows amd64, and FreeBSD amd64 application builds passed. Linux, Windows, and FreeBSD affected-package test binaries compiled/linked with `-exec=/usr/bin/true`; Android did too except `infra/conf` (the known `wlynxg/anet` link failure, reproduced on untouched `main@2dfee4b8`); iOS arm64 `proxy/tun` compiled/linked with `CGO_ENABLED=1`.
- Linux privileged tests through `orb`, Windows/FreeBSD runtime behavior, Android/iOS execution, and privileged macOS TUN end-to-end behavior were not run in this sync. The Windows `BindError` retry through the carrier controller was compiled and reasoned about only.

## 2026-10-22 integration decisions

`main` advanced from `92ccc939` to `1b1647cd` with 13 commits. No complete local commit was absorbed or dropped; unit 01 shrank. The old integration tip was `890585cc`, and the old topic tips were `90784725`, `b7414c7e`, `4f747c06`, and `aaeae4f2`. The sync was accepted and its `backup/*-before-sync-20261022-101007` and `backup/dev-before-upstream-sync-20261022-101007` refs were removed. No remote refs were changed.

- `23e22923` passes the UDP destination, rather than the local listen address, to dialer controllers. Unit 01 already did this through the controller snapshot, so that part is now upstream behavior. The conflict in `transport/internet/system_dialer.go` keeps the snapshot call `controllers.controlOutboundSocket(ctx, network, destAddr.String(), c, sockopt)` and takes upstream's unnamed address parameter and comment, so the UDP destination lines are no longer in the local diff. `TestScopedDialerControllerRejectsUDP` still asserts the destination for scoped controllers.
- `557657b5` reads large Linux TCP segments straight into Xray buffers and changes `parsePacket` to take the bytes that lie in following buffers. `input` joins every packet except unverified TCP into one piece before handling it, so `handleICMP` and the Echo hook still see a whole payload; `probeEcho` already clones the payload before the prober answers asynchronously. Only the three `parsePacket` calls in `stack_echo_test.go` needed the new argument; unit 10 is otherwise unchanged and `stack.go` merged without conflicts.
- `12b7f85d` (Linux UDP `process` routing), `3653dcb4` (Finalmask inbound source IP `filter`), XDRIVE, HTTP outbound, SOCKS UDP timer, Docker permissions, geodata workflow, built-in RootCAs, `cpuid` bump, and the version commit do not touch units 01–16. `3653dcb4` filters inbound connections by source address and is unrelated to excluded routes.
- `git range-diff` shows the carrier-policy and Direct Echo commits changed as described above; the route-exclusion commit is patch-identical.

## Verification at 2026-10-22 baseline

Validated on 2026-10-22 against `main@1b1647cd` using Go 1.27.2 on macOS arm64.

- Each of the three TUN topic commits passed `go build ./...`, Darwin `go vet` for `transport/internet`, `features/dns/localdns`, and `proxy/tun/...`, and Linux (amd64, arm64), Windows, and FreeBSD vet for the same packages.
- The integration tree passed `go test` and `go test -race` for `./transport/internet ./features/dns/localdns ./proxy/tun/...` and `./infra/conf -run '^TestTunConfig'`, plus `go test` for `proxy/wireguard` and `proxy/masque`, which share the stack.
- Darwin arm64, Linux arm64/amd64, Windows amd64, and FreeBSD amd64 application builds passed. Windows, FreeBSD, and Android affected-package test binaries compiled/linked with `-exec=/usr/bin/true`; iOS arm64 `proxy/tun` compiled/linked with `CGO_ENABLED=1`.
- Linux arm64 test binaries ran as root through `orb` in a temporary veth-connected IPv4/IPv6 namespace: the full `proxy/tun`, `transport/internet`, and `features/dns/localdns` packages, `infra/conf -run '^TestTunConfig'`, and the four `TestLinux.*Smoke` tests. The namespaces were removed afterwards.
- The Linux application-level TUN run from 2026-10-19 (Echo through automatic routes, exclusions, IPv6 network unreachable) was not repeated. Windows/FreeBSD runtime behavior, Android/iOS execution, and privileged macOS TUN end-to-end behavior were not run in this sync.

## 2026-10-19 branch restructuring

After the sync below, the operator merged `local/dial-controls` into `local/tun-carrier-policy` and based `local/panel` directly on `main`. The scoped controller API has no caller other than the carrier policy, and upstream had absorbed the fail-closed half of unit 01, so the two commits became one (`90784725`). The panel does not depend on TUN behavior; `dev` now merges `local/direct-echo` and `local/panel`. The code trees of the new `local/tun-carrier-policy`, `local/route-exclusions`, and `local/direct-echo` tips are identical to the old `local/tun-carrier-policy` (`01506d47`), `local/route-exclusions` (`7ac4dc19`), and `local/direct-echo` (`26275e4b`) tips, and the code tree of `dev` is identical to the old `dev`; only the commit graph changed. The operator accepted the result; the `backup/*-before-restack-20261019-101655` refs were removed. No remote refs were changed.

## 2026-10-19 integration decisions

`main` advanced from `701af607` to `92ccc939` with 22 commits. The operator chose upstream semantics wherever upstream and the local stack disagreed. The old integration tip was `77544aa0`. The sync was accepted and its `backup/*-before-sync-20261019-094330` and `backup/dev-before-upstream-sync-20261019-094330` refs were removed. No remote refs were changed.

- `fe2ae23f` makes every dialer controller error abort the TCP and UDP dial, and aborts on `BindError` from the `interface` socket option. It absorbs the fail-closed half of unit 01, so the required/legacy split was removed: `RegisterRequiredDialerController` became `RegisterScopedDialerController`, which differs from `RegisterDialerController` only in being closable. Controllers now run before socket options, as upstream orders them; `TestRequiredDialerControllerRunsAfterSocketOptions` and the best-effort legacy tests were deleted, and a test asserts that permanent controller errors abort TCP and UDP dials through the shared snapshot. Local DNS lost its local best-effort exception and fails closed like the dialer.
- `fe2ae23f` also makes the upstream TUN controller return `setinterface` failures. The local carrier policy already does, and still replaces that controller, so unit 02 is `partial`.
- `70ef97d5` and `8703fdb1` replace gVisor with Xray's own TCP/IP stack and delete `proxy/tun/icmp`. Upstream `handleICMP` answers Echo in place, which is Local Echo, so `localEchoProber` was removed and the Handler passes a prober only with `enableIcmpEchoForwarding`. The stack hook lives in `stack_echo.go`; the gVisor IPv6 Echo interception (`stack_gvisor_ipv6_echo.go`) has no counterpart because the new stack routes ICMPv6 Echo through `handleICMP`. Reply and Destination Unreachable construction and Direct Echo reply checksum validation use the stack's `putIPHeader`/`sum`/`checksum`. The stacks of WireGuard and MASQUE pass no prober and keep upstream behavior.
- Test fakes implement the new `Tun` (`ReadPacket`/`WritePacket`) and `Stack` interfaces. The gVisor handler tests were rewritten in `stack_echo_test.go` against the stack's packet path.
- `1dd2a0bd` adds FreeBSD system DNS takeover. Its `FreeBSDTun` fields are kept next to the carrier tracking fields; `Close` stops carrier tracking (monitor, wait, escape FIB) and then removes the system DNS entry. FreeBSD routing README text now names FreeBSD alongside the exclusion paragraph.
- The remaining upstream commits (Hysteria, Lua, MASQUE XMUX, REALITY, SS2022, XDNS, Noise, WireGuard device setup, Vision, XDRIVE, dependency bumps, version) do not touch units 01–16. A search of the upstream diff found no new non-test code that opens sockets outside `internet.DialSystem` or the finalmask `dialTCP`/`dialUDP` closures; the new XDNS DoH resolver dials through those closures, so carrier binding still applies.
- `git range-diff` shows the four TUN topic commits changed and the three panel commits patch-identical.

## Verification at 2026-10-19 baseline

Validated on 2026-10-19 against `main@92ccc939` using Go 1.27.2 on macOS arm64.

- Each of the seven topic commits passed `go build ./...`, Darwin `go vet` for `transport/internet`, `features/dns/localdns`, and `proxy/tun/...`, and Linux, Windows, and FreeBSD vet for `proxy/tun/...` and `transport/internet`.
- The integration tree passed `go test` and `go test -race` for `./transport/internet ./features/dns/localdns ./proxy/tun/...` and `./infra/conf -run '^TestTunConfig'`, plus `go test` for `proxy/wireguard`, `proxy/masque`, and the WireGuard/MASQUE scenarios, which share the new stack.
- Darwin arm64, Linux arm64/amd64, Windows amd64, and FreeBSD amd64 application builds passed. Windows, Linux, and FreeBSD affected-package test binaries compiled/linked with `-exec=/usr/bin/true`; Android did too except `infra/conf` (the known `wlynxg/anet` link failure); iOS arm64 `proxy/tun` compiled/linked with `CGO_ENABLED=1`.
- Linux arm64 test binaries ran as root through `orb`: the full `proxy/tun`, `transport/internet`, and `features/dns/localdns` packages and `infra/conf -run '^TestTunConfig'`, and the four `TestLinux.*Smoke` tests in temporary veth-connected IPv4/IPv6 namespaces.
- In the same namespaces the Linux application ran a TUN inbound with automatic routes, an exclusion, and `enableIcmpEchoForwarding`. Echo to addresses the far side owns was answered in both IP versions, Echo to unowned routed addresses was not (so no Local Echo fallback), the excluded prefix was routed by the OS over the physical link, removing the IPv6 default route produced "Destination unreachable: No route" from the TUN gateway while IPv4 kept working, and the TUN was removed on shutdown. The namespaces were removed afterwards.
- Windows/FreeBSD runtime behavior, Android/iOS execution, and privileged macOS TUN end-to-end behavior were not run in this sync.

## 2026-10-11 integration decisions

`main` advanced from `836a6fed` to `701af607` with 6 commits. No file touched by upstream is touched by the local stack, and no behavior unit was absorbed or dropped. The old integration tip was `e8ef14da`. The sync was accepted and its `backup/*-before-*-20261011-082431` refs were removed.

- `c7dbfd5e` (Hysteria) removes cached clients of stopped instances and locks `Instance.IsRunning`. The QUIC dial path is unchanged and still reaches the required controllers, so unit 02 stays `local-only`.
- `2cc08769` (ECH DoH) only adds MITM context values before the existing `internet.DialSystem` call; unit 02 is unchanged.
- `5af2e9c2` (built-in TLS root CAs), `aa7aa9ad` (MASQUE WARP key handling), `8855145e` (Lua `script` for DNS and routing; see balancer-panel.md) and `701af607` (version) do not touch units 01–16.
- `git range-diff` shows all 15 local commits patch-identical; the rebase had no conflicts.

## Verification at 2026-10-11 baseline

Validated on 2026-10-11 against `main@701af607` using Go 1.27.2 on macOS arm64.

- Each of the seven topic commits passed `go build ./...` and `go vet` for `transport/internet`, `features/dns/localdns`, and `proxy/tun/...` on Darwin, plus Windows and Linux vet for `proxy/tun/...`.
- The integration tree passed `go test` and `go test -race` for `./transport/internet ./features/dns/localdns ./proxy/tun/...` and `./infra/conf -run '^TestTunConfig'`, plus `go test` for `transport/internet/hysteria` and `core`, which upstream touched.
- Darwin arm64, Linux arm64/amd64, Windows amd64, and FreeBSD amd64 application builds passed. Windows, Linux, FreeBSD, and Android affected-package test binaries compiled/linked with `-exec=/usr/bin/true`; iOS arm64 `proxy/tun` test binaries compiled/linked with `CGO_ENABLED=1`.
- `app/dns` `TestDOHNameServer` (external DoH EOF) and `TestDNSScriptGeoIPFallback` fail identically on untouched `main@701af607`. Test binaries for `transport/internet/tls`, `masque`, and Hysteria `bbr` could not be built because `github.com/stretchr/testify@v1.12.1` could not be downloaded; those packages built through `go build ./...`.
- Linux privileged smoke tests, Windows/FreeBSD runtime behavior, Android/iOS execution, and privileged macOS TUN end-to-end behavior were not run in this sync.

## 2026-10-10 integration decisions

`main` advanced from `7da5dae6` to `836a6fed` with 7 commits. No complete topic or behavior unit was absorbed or dropped. The old integration tip was `b1ff120c`. The sync was accepted and its `backup/*-before-*-20261010-090750` refs were removed. No remote refs were changed.

- `8989adfd` adds a Windows `outboundGuard` that turns weak host send off on the `autoOutboundsInterface` interface for the IP versions routed to the TUN, restores it on stop or interface change, and warns while forwarding is on. Windows ignores the carrier binding otherwise, so unit 05 needs this behavior as well. Upstream drives the guard from the legacy `updater.Get()` and its own route/interface callbacks, which unit 05 replaced. Keep the guard's behavior, but read each guarded IP version's carrier from `outboundCarrierPolicy.carrier`, since IPv4 and IPv6 may use different interfaces, and keep state per IP version. `Start` sets the routed IP versions and runs the first check; the local tracking refresh runs it after every route/interface notification; `Close` restores weak host send after tracking stops. No second callback pair or updater is reinstated.
- `1a60fc78` duplicates the iOS NetworkExtension descriptor and always closes Xray's own copy. It merged cleanly into the local Darwin tracking changes; unit 04 is unchanged.
- `9e55a6ed` (MASQUE WARP) changes only TLS, QUIC, and HTTP/3 setup on the existing MASQUE dial paths; its new UDP listeners are loopback test fixtures. No dial path skips the required controllers, so unit 02 stays `local-only`.
- `37184948` (XDNS finalmask), `2eedef51` (DNS pubsub), `2a14c507` (SOCKS UDP statistics) and `836a6fed` (mux UDP) do not touch units 01–16.
- `git range-diff` shows only the carrier-policy commit changed; the other 13 commits are patch-identical.

## Verification at 2026-10-10 baseline

Validated on 2026-10-10 against `main@836a6fed` using Go 1.27.2 on macOS arm64.

- Each of the seven topic commits passed `go build ./...` and `go vet` for `transport/internet`, `features/dns/localdns`, and `proxy/tun/...` on Darwin, plus Windows and Linux vet for `proxy/tun/...`.
- The integration tree passed `go test` and `go test -race` for `./transport/internet ./features/dns/localdns ./proxy/tun/...` and `./infra/conf -run '^TestTunConfig'`, the MASQUE, XDNS, SOCKS and mux package tests, and `go vet -unreachable=false ./infra/conf`.
- Darwin arm64, Linux arm64/amd64, Windows amd64, and FreeBSD amd64 application builds passed. Windows, Linux, FreeBSD, and Android affected-package test binaries compiled/linked with `-exec=/usr/bin/true`; iOS arm64 `proxy/tun` test binaries compiled/linked with `CGO_ENABLED=1`.
- The Windows weak host send guard was compiled and vetted only; it has no unit test and was not run on Windows. Linux privileged smoke tests, Windows/FreeBSD runtime behavior, Android/iOS execution, and privileged macOS TUN end-to-end behavior were not run in this sync.

## 2026-10-07 integration decisions

`main` advanced from `6243d2a2` to `7da5dae6` with 14 commits. No complete topic or behavior unit was absorbed or dropped. The old integration tip was `d8add1e1`. The sync was accepted and its `backup/dev-before-upstream-sync-20261007-135031` ref was removed. No remote refs were changed.

- `1f304916` adds Windows WFP leak blocking and DNS skip handling, renames Linux `autoSystemDNS` to `autoSystemDnsToGateway`, and makes system DNS configuration failure stop startup. WFP permits Xray's own traffic, so it does not replace the carrier policy. Callback-registration failure cleanup has small behavioral overlap with unit 05; retain the single local tracking lifecycle rather than reinstating upstream's legacy updater/callbacks.
- Preserve upstream DNS skip checks alongside lifecycle-scoped required controllers in localdns. Windows' new `resolveOnOwn` must also obtain `DialerControllerControl(ctx)` for every DNS dial, rather than iterate the legacy controller list. Its regression test verifies required errors propagate and closing the registration allows later DNS dials.
- System DNS configuration failure now uses the existing startup cleanup function, stopping carrier tracking and releasing policy ownership as well as closing the stack/TUN. This fix belongs to the carrier-policy topic.
- Resolve the protobuf collision by retaining upstream system DNS at **9**, upstream WFP at **10**, local Direct Echo at **11**, and moving local excluded routes to **12**. JSON names for local features are unchanged. This follows the previously confirmed JSON-only configuration contract; old binary protobuf configurations containing field 10 exclusions must be regenerated from JSON or converted with the old schema. A wire-format regression test distinguishes WFP and excluded routes; the DNS/Echo test uses the new DNS JSON name and the required Linux gateway.
- Regenerate `proxy/tun/config.pb.go` with installed `protoc` 36.2 and `protoc-gen-go` v1.36.11.
- Preserve `1e08d48d`'s IPv6-disabled Windows startup handling and `08775afd`'s removal of the UDP packet clone. `e0bae212` adds WireGuard fake pong only; it does not replace TUN Direct Echo.
- The remaining upstream commits do not supply behavior units 01–16. Existing Windows and FreeBSD partial-overlap statuses remain; no additional local feature was removed.

## Verification at 2026-10-07 baseline

Validated on 2026-10-07 against `main@7da5dae6` using Go 1.27.1 on macOS arm64.

- Each of the four topic tips passed `go build ./...`, targeted internet/localdns/TUN tests, `infra/conf` tests matching `^TestTunConfig`, affected-package vet, and Windows TUN/config test compilation. The known unreachable-code analyzer was disabled only for `infra/conf`.
- The integration tree passed `go test -race ./transport/internet ./features/dns/localdns ./proxy/tun/...` and `go test -race ./infra/conf -run '^TestTunConfig'`.
- Darwin, Linux arm64, Windows amd64, and FreeBSD amd64 application builds passed. Linux, Windows, and FreeBSD affected-package test binaries compiled/linked with `-exec=/usr/bin/true`; Windows/FreeBSD were not executed.
- Linux internet, localdns, TUN, and targeted config test binaries ran as root through `orb`. Four `TestLinux.*Smoke` tests passed in temporary, isolated IPv4/IPv6 veth-connected network namespaces: raw sockets, real Direct Echo round trips, excluded-route installation, and carrier tracking startup. The namespaces were removed after the tests.
- Built Darwin and Linux applications passed `run -test` with a combined TUN, route exclusion, and Direct Echo JSON configuration.
- Android arm64 affected-package test binaries compiled except `infra/conf`. The complete Android application failed to link with `github.com/wlynxg/anet: invalid reference to net.zoneCache`; the same error was reproduced on an untouched `main@7da5dae6` worktree.
- iOS arm64 affected-package and targeted config test binaries compiled/linked with `CGO_ENABLED=1`; the linker assumed macOS for Go objects. This does not establish a deployable iOS build.
- Full `go vet ./infra/conf` still reports `infra/conf/xray.go:620:3: unreachable code`, reproduced on untouched `main@7da5dae6`. Other analyzers passed with `-unreachable=false`.
- Reviewed the four-commit `git range-diff`, final residual diff, protobuf generation, and `git diff --check`. Reassigning the DNS failure cleanup to its owning carrier commit left the validated final code tree unchanged.
- Windows/FreeBSD runtime behavior, Android/iOS execution, Linux race tests, privileged macOS TUN end-to-end behavior, and live Linux system DNS takeover remain unverified. The full two-namespace application traffic/carrier replacement scenario from 2026-09-29 was not repeated; the Linux checks above exercise the component smoke tests.


## 2026-09-30 integration decisions

`main` advanced from `e5e85ca9` to `6243d2a2` with six commits. None overlaps units 01–16; every status above is unchanged and no local commit was absorbed or dropped.

- `35e616d3` moves `PacketConnWrapper` from `transport/internet` to `common/net`. It is a type relocation only and does not touch controller registration, so unit 01 stays `local-only`. The one local reference (`connectionRawConn` in `system_dialer_controller_order_test.go`) now uses `net.PacketConnWrapper`; the fix is folded into the unit 01 commit rather than added as a separate commit.
- `fc8f8a45` (XDNS finalmask), `6243d2a2` (geodata matchers), `0fc37920` (HTTPUpgrade headers), `48ad0300` (`api adu` Hysteria) and `08cb6e6b` (WireGuard startup races) do not touch `transport/internet` controllers, `features/dns/localdns`, `proxy/tun`, or `infra/conf/tun.go`.
- `fc8f8a45` also changes `transport/internet/memory_settings.go` so `MemoryStreamConfig.FinalMask` is nil when no TCP/UDP masks are configured (previously always non-nil). This touches the dial path unit 02 depends on, so it was checked by reading code: the nil-mask branches in `proxy/wireguard`, `splithttp`, `hysteria`, `masque` and `kcp` dial through `internet.DialSystem`, which reaches `DefaultSystemDialer.Dial` where required controllers run. Masked paths still reach the same dialer through the `dialTCP`/`dialUDP` closures. No path skips the required controllers, so unit 02 stays `local-only`. No test exercises this end to end.
- `git range-diff` against the previous stack shows only the unit 01 commit changed (the test fix above); the other six commits are patch-identical.

## 2026-09-29 integration decisions

- `efc9e6da` returns an error when the TUN updater has no interface, but ordinary TCP/UDP dialers still log and ignore legacy controller errors. It does not absorb unit 02's fail-closed contract. Required controllers remain necessary.
- Keep `540b9070`'s destination-family UDP wildcard selection alongside the required-controller ordering. Preserve the transport changes from `8267cf95`.
- Keep Windows adapter reuse, startup retries, and route/address/DNS cleanup from `c7245c03` and `5dda894e`. Keep the local combined-metric policy rather than upstream Wi-Fi preference.
- Keep Darwin kqueue waiting from `aa3d6589`, UDP statistics handling from `c412e77a`, and UDP connection cleanup from `7b8ade3e`.
- Keep Linux `autoSystemDNS` from `47a2c2ff`. System DNS takeover and local DNS controller integration are separate features.
- Resolve the protobuf collision by retaining upstream `auto_system_dns = 9`, retaining `auto_system_routing_table_exclude = 10`, and moving `enable_icmp_echo_forwarding` to **11**. JSON names and behavior are unchanged. The operator confirmed JSON-only configuration. Old binary protobuf configurations must be regenerated from JSON or explicitly converted with the old schema; field 9 now means system DNS, not Direct Echo.
- Regenerate only `proxy/tun/config.pb.go` with installed `protoc` 36.2 (`v7.36.2` in the generated header) and `protoc-gen-go` v1.36.11. Keep the truthful generator version in the header.
- FreeBSD now retains upstream automatic routing/FIB support instead of the old local unsupported-platform rejection. Direct Echo remains unsupported there. FreeBSD network behavior has not been run on a FreeBSD host.

## Verification at 2026-09-30 baseline

Validated on 2026-09-30 against `main@6243d2a2` using Go 1.27.1 on macOS arm64. Linux arm64 test binaries and the application were cross-compiled locally and executed through `orb`; the VM has no Go toolchain. Each of the four topic commits was also built (`go build ./...`) and vetted individually, so every layer of the stack compiles on its own.

### Passed

```text
go test ./transport/internet ./features/dns/localdns ./proxy/tun/...
go test ./infra/conf -run '^TestTunConfig'
go test -race ./transport/internet ./features/dns/localdns ./proxy/tun/...
go test -race ./infra/conf -run '^TestTunConfig'
go vet ./transport/internet ./features/dns/localdns ./proxy/tun/...
go vet -unreachable=false ./infra/conf
go build -o <external-output>/xray-darwin ./main
GOOS=linux GOARCH=arm64 CGO_ENABLED=0 go build -o <external-output>/xray-linux ./main
```

- macOS tests include real IPv6 UDP socket binding and kqueue lifecycle tests. The built application also passed `run -test` with the combined TUN, exclusion, and Direct Echo JSON configuration.
- Linux executed the `transport/internet`, `features/dns/localdns`, and `proxy/tun` test binaries as root from their package directories (`proxy/tun` reads `testdata/` by relative path), plus `infra/conf` tests matching `^TestTunConfig`.
- Linux executed all four `TestLinux.*Smoke` tests as root in an isolated network namespace with a veth-connected IPv4/IPv6 gateway: raw socket creation, IPv4/IPv6 Direct Echo round trips, automatic route installation, and carrier tracking startup.
- The live two-namespace application test from 2026-09-29 was not repeated. `main` changed nothing under `proxy/tun`, `features/dns/localdns`, or controller registration, and the topic commits are patch-identical to the 2026-09-29 stack except for one test-file line. `main` did change `PacketConnWrapper`'s package and how `FinalMask` is constructed on the dial path (see the integration decisions), so the 2026-09-29 result (TUN-routed Echo in both families, exclusion traffic staying on the physical route, carrier replacement without restart, IPv4 continuing after IPv6 default-route removal, IPv6 network-unreachable reply, TUN removal on shutdown) is carried over from the earlier stack and has not been re-observed on this base.
- Windows amd64 and FreeBSD amd64 test binaries compiled for `transport/internet`, `features/dns/localdns`, `proxy/tun/...`, and `infra/conf`, using `go test -exec=/usr/bin/true` (compile/link only, not execution).
- Android arm64 compiled the same packages except `infra/conf` (see below). iOS arm64 compiled/linked these packages with `CGO_ENABLED=1`; the host linker warned that it assumed macOS for Go object files, so this does not establish a deployable iOS build.
- The protobuf/JSON regression test verifies that system DNS and Direct Echo can be enabled independently or together.
- Reviewed `git range-diff` against the old four-commit stack and checked the final diff for whitespace errors and loss of upstream fixes.

### Known baseline failures and unverified behavior

- Full `go vet ./infra/conf` fails at `infra/conf/xray.go:620:3: unreachable code`. Reproduced on an untouched `main@6243d2a2` worktree. Other vet checks pass with only that analyzer disabled; no unrelated source fix was made.
- Android `infra/conf` test linking fails with `github.com/wlynxg/anet: invalid reference to net.zoneCache`. Reproduced on untouched `main`; not introduced by these patches.
- Windows and FreeBSD runtime network behavior is unverified. Android and iOS were not executed.
- macOS privileged TUN/raw-ICMP end-to-end tests were not run: non-interactive sudo is unavailable. Socket-binding, kqueue, unit, race, build, and configuration checks passed without root.
- Linux race tests were not run: the VM lacks Go and the macOS host lacks a Linux cgo cross-toolchain. macOS race tests passed.
- Linux `systemd-resolved` is inactive, so live system DNS takeover was not exercised. Its existing routing/rollback unit tests passed in the Linux TUN test binary.
- The complete `infra/conf` test suite requires repository geodata assets; only the targeted TUN config suite was executed.

## Earlier synchronizations

The 2026-07-28 and 2026-07-29 syncs were accepted and their `backup/dev-before-upstream-sync-*` refs removed. Earlier pre-reorganization history is no longer preserved: the code tree at the former `local/direct-echo` tip was identical to that old history's tip; only the local commit boundaries changed.

The 2026-07-28 sync reviewed `5b1b4105` and `4aba687d`. `5b1b4105` was patch-equivalent to the previous baseline's `d291486c` process-lookup fix, and `4aba687d` changed gRPC/XHTTP local-address reporting. Neither overlapped units 01–14.

The 2026-07-29 sync reviewed `6ab123bf`, `18e28390`, and `5ca6f4b7`. These added XMC finalmask padding, reduced the XHTTP default `maxConnections`, and bumped the release version. None overlapped units 01–14; the patch queue was rebased verbatim. Targeted tests, race tests, and Linux/Darwin/Windows/FreeBSD/Android/iOS compile checks passed at that baseline.

On 2026-07-30 the queue was refined in place: unit 03 gained refresh failure-log de-duplication, and units 11/14 gained per-family startup degradation and ICMP network-unreachable reporting. Fixups were squashed into their owning patches. Verification included `go test ./proxy/tun/...` and a live IPv4-only host check.

## Synchronization procedure

Use the project skill `/skill:upstream-sync` in `.pi/skills/upstream-sync/SKILL.md`. In this clone, pass `main` explicitly to its preflight helper. Every successful synchronization must update this ledger's checked commit, overlap statuses, upstream references, residual deltas, and verification evidence. Do not treat compile-only checks as platform runtime validation.
