# Peerimeter — Implementation Progress

> Living log for Codex CLI. Read `plan.md` and `additional-plan.md` first. Update this file after each coherent implementation task and each session. Entries below record verified work and explicitly separate native backend feasibility from agent tunnel integration.

## Phase checklist

The phase checklist is the current roadmap. Dated logs retain their original
phase numbers and status as historical evidence.

**Phase status:** ✅ Complete · 🔄 In progress · ⬜ Not started · ⛔ Blocked.
A passed test alone does not mean the phase is complete; Phase 1 and later also require the independent review gate.

| Phase | Status | Verification / notes |
|---|---|---|
| 0 — Cross-platform baseline + static JSON | ✅ Complete | Independent agent repo, strict config/key handling, CLI contracts/validation, testable lifecycle/interfaces, native CI and backend feasibility verified on all three; operational run/status/`wg show` belong to Phase 1 |
| 1 — Offline WireGuard on Linux/macOS/Windows | ✅ Complete | Native runtime, directory separation, migration, complete uninstall, CLI presentation, installers and independent review passed at `091bd40` |
| 2 — Agent self-update | ✅ Complete | Inventory-aware HTTPS/SHA256SUMS update, confirmation/`--yes`, rollback/recovery, progress reporting; native CI and review passed in agent PRs #37–#39 |
| 3 — Server + join bundles + sync | ✅ Complete | Core managed enrollment, concurrent network lifecycle, sync, persistence and peer DNS delivered. See the [scope review](#phase-35-scope-review--2026-12-03) and [follow-up](#additional-todos). |
| 4 — NAT traversal + self-healing | ✅ Complete | Direct endpoint discovery, verified same-LAN private endpoint selection, health and bounded recovery delivered. Broader NAT and disruption verification are listed under Additional TODOs. |
| 5 — Browser dashboard + GitHub SSO | ✅ Complete | Browser administration, production SSO, peer-health graph and endpoint audit delivered. Browser CI regression and deployment verification are listed under Additional TODOs. |
| 6 — Browser OAuth enrollment + CLI credentials | ✅ Complete | Service #54, #62, dashboard #44–45, and agent #147–148, #170 are merged; hosted checks passed and the project owner confirmed live acceptance. The independent Phase 6 review passed with no blocking findings. See [Phase 6](#phase-6--browser-oauth-enrollment-and-managed-cli-credentials). |
| 7 — Remote agent updates and safe recovery | 🔄 In progress | Phase 7.a is complete (agent #160–161, #171; service #57–58; dashboard #53–54). Phase 7.b implementation and E2E CI are merged in agent #172–173 (`346db5c`); live native-host acceptance and independent phase-end review remain pending. Phase 7.c (automated maintenance network and `latest handshake` verification) is planned. |
| 8 — MQTT notifications and sync recovery | ⬜ Not started | [Implement network-scoped MQTT notifications and verify agent reconciliation after missed events](#phase-8--mqtt-notifications-and-sync-recovery). |
| 9 — Node and network access control | ⬜ Not started | [Define which nodes can reach other nodes and networks](#phase-9--node-and-network-access-control). |

**Homepage estimate:** Completed phases count as 1, in-progress phases as 0.5,
and planned phases as 0. With 7 complete, 1 in progress and 2 planned,
`(7 + 0.5 × 1) ÷ 10 = 75%` (rounded). Additional TODOs are excluded.

## Current status

- **Roadmap status** — Phases 0–6 and Phase 7.a are complete. Phase 7.b maintenance-tunnel orchestration and E2E CI are merged in agent PRs #172–173 (`346db5c`), with live native-host acceptance and independent phase-end review pending. Phase 7.c and Phases 8–9 remain planned.
- **Next milestone** — Complete live native-host acceptance and independent review for [Phase 7.b](#phase-7b--remote-safe-agent-self-update), then implement [Phase 7.c](#phase-7c--automated-dashboard-driven-maintenance-network-and-handshake-verification).
- **After Phase 6** — [Phase 7.a](#phase-7a--dashboard-driven-remote-agent-updates) covers dashboard-triggered updates, [Phase 7.b](#phase-7b--remote-safe-agent-self-update) covers independent maintenance access during restart and recovery, and [Phase 7.c](#phase-7c--automated-dashboard-driven-maintenance-network-and-handshake-verification) automates per-network maintenance provisioning and `latest handshake` verification from the dashboard; [Phase 8](#phase-8--mqtt-notifications-and-sync-recovery) covers MQTT notifications; [Phase 9](#phase-9--node-and-network-access-control) covers node and network reachability policies. [Additional TODOs](#additional-todos) tracks remaining features and verification, including the dashboard browser-test regression.

## Node metadata, editable WireGuard settings, and underlay refresh — 2026-12-04

Implemented across separate feature worktrees (`feat/node-metadata-and-settings` in `peerimeter-service`, `peerimeter-agent`, and `peerimeter-dashboard`):

- **Node metadata reporting & details modal:** `peerimeter-agent` reports `os`, `mtu`, `keepalive`, `ipv6` (`primary_interface` and `global`), and `hosts_file_managed` in `PUT /api/v1/networks/{networkID}/nodes/{nodeID}/registration`. `peerimeter-service` validates and persists them in the registration document, and `peerimeter-dashboard` displays them in the peer details modal.
- **Editable node WireGuard settings:** Added `PATCH /api/v1/networks/{networkID}/nodes/{nodeID}` in `peerimeter-service` to validate and update `tunnel_address` (within the network CIDR and conflict-free) in the registration document and `mtu`/`keepalive` in `nodes.config`. `peerimeter-dashboard` exposes editable `WireGuard IP`, `MTU`, and `Keepalive (seconds)` fields in `PeerModal`, and `peerimeter-agent` `sync` pulls and reconciles `tunnel_address`, `mtu`, and `keepalive` (including live Linux `LinkSetMTU` and address reconciliation).
- **Primary interface refresh fix:** Updated `daemonRecovery.refreshCandidate` in `peerimeter-agent` to reset the refresh backoff when the primary interface or its addresses change and to immediately push the updated registration even if STUN probing fails.
- **Verification scope:** Service Go unit tests (`CGO_ENABLED=0 go test -count=1 ./...`), agent `go vet` and unit tests (`CGO_ENABLED=0 go test -count=1 ./internal/platform ./internal/discovery ./internal/local ./internal/serviceapi ./internal/agent ./internal/cli`), and dashboard TypeScript lint, Vitest unit tests (`55 passed`), and Vite production build passed in their worktrees; live multi-node runtime and browser E2E verification remain pending.

## Phase 3–5 scope review — 2026-12-03

- **Phase 3** — The service provides network and peer APIs, join bundles, file and PostgreSQL storage, and signed node self-unregistration. The agent supports token-based join, concurrent managed networks, per-network connect/disconnect and sync, leave, and managed hosts-file entries based on WireGuard addresses. Agent PR [#135](https://github.com/peerimeter/peerimeter-agent/pull/135) passed [native Linux, macOS and Windows CI](https://github.com/peerimeter/peerimeter-agent/actions/runs/47012940994). Service PR [#51](https://github.com/peerimeter/peerimeter-service/pull/51) passed [service CI](https://github.com/peerimeter/peerimeter-service/actions/runs/47009807396). CodeRabbit was neutral on both PRs. Short-lived enrollment, broader revocation and revision recovery are listed under Additional TODOs.
- **Phase 4** — Primary-interface reporting, endpoint candidates, peer health, bounded recovery and audit are implemented in agent PR [#118](https://github.com/peerimeter/peerimeter-agent/pull/118) and service PR [#38](https://github.com/peerimeter/peerimeter-service/pull/38). [Native shared-socket STUN verification](#opt-in-userspace-wireguard-bind-with-stun-multiplex--2026-12-02) covers selected backends. The project owner confirmed that same-LAN peers select reachable private-underlay endpoints and hosts-file entries use WireGuard addresses. Broader mixed-OS NAT and disruption scenarios still need runtime evidence. Direct connections remain the only Peerimeter data path.
- **Phase 5** — The browser dashboard ships network and peer administration, join commands, API-key and GitHub team sign-in, a live peer-health graph and an endpoint audit timeline. The user confirmed production SSO on 2026-11-27. Dashboard PRs [#29](https://github.com/peerimeter/peerimeter-dashboard/pull/29) and [#31](https://github.com/peerimeter/peerimeter-dashboard/pull/31) passed their required CI, and PR [#40](https://github.com/peerimeter/peerimeter-dashboard/pull/40) passed its Workers preview and CodeRabbit checks. Dashboard main at `a42454c` still has [two failing browser E2E tests](https://github.com/peerimeter/peerimeter-dashboard/actions/runs/46986511305) covering the peer list/join flow and the graph audit flow. Additional TODOs track restoring green main CI and verifying production deployment behavior.

Earlier milestone evidence remains in the dated logs below, including
[duplicate public endpoint handling](#duplicate-public-endpoint-handling--2026-11-29),
[peer hosts-file records](#peer-hosts-file-records--2026-11-29), and
[GitHub team SSO](#github-team-sso--2026-11-27).

## Independent `review-sol` findings addressed — 2026-12-03

The review fixes are merged across the project repositories:

- **Shared docs/site:** clarified project setup/status guidance and recorded
  the remaining deployment checks (PRs [#80](https://github.com/peerimeter/.github/pull/80),
  [#82](https://github.com/peerimeter/.github/pull/82) and
  [#83](https://github.com/peerimeter/.github/pull/83)).
- **Service:** improved login-origin and migration guidance, added migration
  recovery and backup-restore coverage, typed field validation errors, and
  returned peer display names in the list read model (PRs
  [#45](https://github.com/peerimeter/peerimeter-service/pull/45),
  [#46](https://github.com/peerimeter/peerimeter-service/pull/46),
  [#47](https://github.com/peerimeter/peerimeter-service/pull/47),
  [#48](https://github.com/peerimeter/peerimeter-service/pull/48),
  [#49](https://github.com/peerimeter/peerimeter-service/pull/49) and
  [#50](https://github.com/peerimeter/peerimeter-service/pull/50)).
- **Dashboard:** corrected login and registration messaging, handled blocked
  browser storage, retained peer lists during refresh, improved accessibility
  and mobile layout, updated auth guidance, and consumed peer-list names (PRs
  [#34](https://github.com/peerimeter/peerimeter-dashboard/pull/34),
  [#35](https://github.com/peerimeter/peerimeter-dashboard/pull/35),
  [#36](https://github.com/peerimeter/peerimeter-dashboard/pull/36),
  [#37](https://github.com/peerimeter/peerimeter-dashboard/pull/37),
  [#38](https://github.com/peerimeter/peerimeter-dashboard/pull/38) and
  [#40](https://github.com/peerimeter/peerimeter-dashboard/pull/40)).
- **Agent:** removed a stale installer release fallback, made YAML/CLI/service
  diagnostics safer and more specific, and updated vulnerable Go modules (PRs
  [#128](https://github.com/peerimeter/peerimeter-agent/pull/128),
  [#129](https://github.com/peerimeter/peerimeter-agent/pull/129),
  [#130](https://github.com/peerimeter/peerimeter-agent/pull/130),
  [#131](https://github.com/peerimeter/peerimeter-agent/pull/131) and
  [#132](https://github.com/peerimeter/peerimeter-agent/pull/132)).

The remaining end-to-end checks are the Compose smoke for both storage backends,
a real-browser session-cookie login, and auth/health verification behind a
reverse proxy with multiple service replicas.

## Planning reconciliation — 2026-12-02

Consolidated the Android endpoint recovery, Clean Code argument-count audit,
dynamic endpoint health/recovery, and Nix-on-Droid WireGuard plan documents
into [`additional-plan.md`](additional-plan.md), removing the four redundant
standalone files. Completion is tracked at the subtask level so completed
agent work is not confused with unfinished app or end-to-end work.

- **Clean Code F1 audit:** the user reports that all High (8+) and Medium
  (6–7) findings have been fixed across the agent and service. Those tiers are
  marked complete in the additional requirements; Low (4–5) findings and a
  refreshed count/location audit remain open. No code change or test run was
  part of this planning update.
- **Nix-on-Droid backend:** agent backend selection/IPC PR #115 is merged and
  its three-OS CI evidence is recorded in the consolidated requirements below.
  Checked app PR #4
  directly with `gh` on this date: it now includes app-owned VPN service/IPC,
  live WireGuard peer statistics and endpoints, session-bound tunnel ownership,
  and an agent userspace WireGuard TUN bridge. Both latest Release build checks
  passed (run [46880713888](https://github.com/zerosuxx/nix-on-droid-app/actions/runs/46880713888));
  PR #4 remains open and targets `feat/local-dns-forwarder`. It does not yet
  implement live `UPDATE_ENDPOINTS`, and physical-device VPN lifecycle
  verification remains outstanding. The overall integration is not complete.
- **Endpoint health/recovery:** implementation exists across the agent and
  service, including managed health reporting, endpoint recovery offers and
  bounded recovery logic. Native/mixed-network NAT disruption evidence,
  complete audit/timeline acceptance, and the Android app live endpoint update
  remained incomplete at that review. They are tracked under Additional TODOs.
- **Android endpoint recovery:** not complete. The current Android app protocol
  lacks live endpoint update capability, so Android recovery remains disabled;
  peer-observed endpoints and physical-device/NAT verification are outstanding.

The homepage now shows a 50% roadmap estimate, calculated as 3 completed phases
plus half credit for each of 3 in-progress phases out of 9 equally weighted
phases. `AGENTS.md` requires the tracker and homepage UI to stay synchronized.
Firefox headless rendering was inspected at desktop size; the progress panel,
percentage, phase basis, and tracker link are visible. A Python HTML parser
confirmed the native progress element has value 50/100, and `git diff --check`
passed. The installed Tidy version reports pre-existing HTML5 element and
UTF-8 warnings because it does not recognize this page's HTML5 markup. A final
Antigravity review found no actionable issues. CodeRabbit local review was not
available because its auth status requires reauthentication.

## Peer hosts-file records — 2026-11-29

Agent PR [#107](https://github.com/peerimeter/peerimeter-agent/pull/107) merged
at [`dfb1c46`](https://github.com/peerimeter/peerimeter-agent/commit/dfb1c46adca12094a20906f645f35599bbe15b67).
It uses `github.com/txn2/txeh` to manage network-marked hosts entries on Linux,
macOS and Windows. Managed peers use their service `node_id` (the machine
hostname by default); static YAML supports an optional peer `name`. `run` and
`daemon` expose `--manage-hosts`, enabled by default, to disable management
with `--manage-hosts=false`. Peer records refresh during reconciliation and
every 30 seconds; normal shutdown removes that network's entries, and full
uninstall removes all Peerimeter-marked records. Existing unowned hostnames are
left untouched. Documentation, schema, examples and focused tests are updated.

Follow-up PR [#109](https://github.com/peerimeter/peerimeter-agent/pull/109)
merged at
[`161d07f`](https://github.com/peerimeter/peerimeter-agent/commit/161d07f21730ff70fbc9d3bd57d5dea639f88c59).
Hosts entries now use the peer's single-address WireGuard `AllowedIPs` prefix
(`/32` or `/128`) rather than its local/public UDP endpoint; peers without a
host prefix are omitted. Linux, macOS, Windows, package cross-compile and the
required PR gate passed in
[workflow run 46221905710](https://github.com/peerimeter/peerimeter-agent/actions/runs/46221905710).
Gemini reviewed all four changed files through a subagent and found no
actionable issues.

Native CI passed on Linux, macOS and Windows, including unit tests with `-race`,
and the package cross-compile and required PR gate passed in
[workflow run 46215538418](https://github.com/peerimeter/peerimeter-agent/actions/runs/46215538418).
Local validation at the final PR head also passed: `CGO_ENABLED=0 go test ./...`,
`CGO_ENABLED=0 make lint`, `CGO_ENABLED=0 go build ./...`, and darwin/arm64 plus
windows/amd64 cross-builds. Default-CGO local validation could not run in the
Termux environment because `gcc` is unavailable.

Gemini/Antigravity reviewed the full 26-file PR diff through the requested
subagent and reported no actionable findings. Earlier CodeRabbit findings were
fixed and their review threads resolved; its final check was skipped after the
review allowance was exhausted.

## Sudo-managed sync state — 2026-11-29

Agent PR [#110](https://github.com/peerimeter/peerimeter-agent/pull/110) merged
at [`e7e4565`](https://github.com/peerimeter/peerimeter-agent/commit/e7e456527bda978afd73af8abf3d8e760fe448e8).
When `sync` runs under `sudo` with no explicit `--state-dir`, it checks the
invoking user's XDG state directory when the root state directory contains no
managed networks. Protected credential reads continue to enforce owner,
permission and ACL checks while trusting only the sudo caller UID; local
control requests continue to use the root runtime directory. Linux, macOS and
Windows CI, package cross-compilation and CodeRabbit passed in workflow run
[46225591339](https://github.com/peerimeter/peerimeter-agent/actions/runs/46225591339).
Local `CGO_ENABLED=0` lint, full tests and build passed, as did Windows and
macOS cross-builds and CLI test compilation. Gemini review found no actionable
findings.

## Duplicate public endpoint handling — 2026-11-29

Service PR [#36](https://github.com/peerimeter/peerimeter-service/pull/36)
merged at
[`04ed792`](https://github.com/peerimeter/peerimeter-service/commit/04ed79266f7782a67d48cc4f697fe7199dd13f89).
The service rejects another node's non-empty public endpoint when it matches
an existing registration in the same network, while allowing that node to
refresh its own record. It stores canonical IP:port values and adds the partial
unique index in migration 003; existing identical endpoint strings must be
resolved before that migration runs. Canonicalization applies to new
registrations, so equivalent legacy IPv6 spellings can remain stored as
different strings and evade the index. Operators should check for and resolve
those equivalent legacy endpoints before refreshing registrations, which can
otherwise encounter a conflict. PostgreSQL registration transactions also
lock the network row, and file-backed registration uses its serialized write
queue.

Agent PR [#111](https://github.com/peerimeter/peerimeter-agent/pull/111)
merged at
[`18f4daf`](https://github.com/peerimeter/peerimeter-agent/commit/18f4daf3277c903a4c3b553ab466cafe80952b1b).
On the service's typed endpoint-conflict response, `join` re-probes STUN on
successively higher WireGuard listen ports, starting at the previous port plus
one. It skips ports assigned to the agent's other local networks, persists the
first accepted port, and stops after 32 higher candidates. Transient API
transport errors (including EOF) and HTTP 408, 429, 500, 502, 503, and 504
responses get up to five retries with exponential backoff from 250 ms. Static
config validation reports the duplicate endpoint and both peer indexes, per
user preference; the docs now describe this targeted exception to config value
redaction.

Service CI and CodeRabbit passed in workflow run
[46229979256](https://github.com/peerimeter/peerimeter-service/actions/runs/46229979256).
Agent Linux, macOS, Windows, package cross-compilation and the required
`check` passed in run
[46254751043](https://github.com/peerimeter/peerimeter-agent/actions/runs/46254751043).
CodeRabbit's first agent review findings were fixed and their threads resolved;
the final rerun was skipped. Gemini reviews found no actionable issues. Local
`CGO_ENABLED=0 make test`, `make lint`, `make build`, Windows/macOS cross-builds,
and `git diff --check` passed.

## GitHub team SSO — 2026-11-27

Implemented GitHub OAuth SSO across the service and dashboard. Service PR
[#33](https://github.com/peerimeter/peerimeter-service/pull/33) merged at
[`cf42f4026543ba4e900d948dab4e9a4446b949de`](https://github.com/peerimeter/peerimeter-service/commit/cf42f4026543ba4e900d948dab4e9a4446b949de);
dashboard PR
[#19](https://github.com/peerimeter/peerimeter-dashboard/pull/19) merged at
[`7287159800a75ee6d54926207553fa1dabdd4cce`](https://github.com/peerimeter/peerimeter-dashboard/commit/7287159800a75ee6d54926207553fa1dabdd4cce).

The service checks active membership in the configured GitHub organization/team
at login, uses browser-bound signed OAuth state and 12-hour HttpOnly session
cookies, and validates the configured dashboard origin for cookie-authenticated
writes. OAuth state and sessions are stateless and work across replicas sharing
the signing secret. Removing a user from the team does not revoke an existing
session; a copied cookie remains valid until expiry or secret rotation.
`PEERIMETER_PASSWORD_LOGIN_ENABLED` controls API-key login; it defaults to false
with SSO and true without SSO. SSO team members currently share management
access; user roles are not implemented. API-key dashboard login exchanges the
key for the same signed session format used by SSO, with the username
`superadmin`; GitHub sessions use the account login as the username. The
dashboard stores neither API keys nor GitHub access tokens in session storage.

Local service validation passed: `go test ./...`, `go vet ./...`,
`go build ./...`, and `git diff --check`. Local dashboard validation passed:
`npm test` (20 tests), `npm run lint`, `npm run build`, and
`npm audit --audit-level=moderate` (0 vulnerabilities). Hosted service required
checks passed. Dashboard `check` passed; the final CodeRabbit check was
rate-limited/neutral after the first review's valid findings were fixed. The
optional Cloudflare Workers build check failed without a diagnostic in GitHub's
check summary. Playwright E2E was attempted but could not launch because the
local Chromium executable was missing at the time of PR #19. The user has since
confirmed that production GitHub SSO is configured and login works; PR #20's
hosted Playwright E2E also passed.

## Stateless SSO and dashboard sessions — 2026-11-27

Service PR [#34](https://github.com/peerimeter/peerimeter-service/pull/34)
merged at [`ad9c3aa`](https://github.com/peerimeter/peerimeter-service/commit/ad9c3aaaef3dc630f2870a49d26671834485a464);
dashboard PR [#20](https://github.com/peerimeter/peerimeter-dashboard/pull/20)
merged at [`89ed2bf`](https://github.com/peerimeter/peerimeter-dashboard/commit/89ed2bfde04a8bdf6c7470e387969d3e36c33f20).
They replace process-local OAuth/session state with signed, expiring payloads
that work across replicas sharing `PEERIMETER_AUTH_SESSION_SECRET` (or, without
SSO, the derived API-key signing key). API-key login exchanges the key for the
same session-cookie format as SSO. Dashboard session storage contains only the
service URL and session mode; the sidebar displays `superadmin` or the GitHub
login with its method (`API key` or `GitHub SSO`, dashboard PR #21). Service
tests exercise OAuth state across instances and a cookie issued by one instance
on another.

Local verification passed: service `go test ./...`, `go vet ./...`,
`go build ./...`; dashboard `npm test` (22 tests), `npm run lint`, and
`npm run build`; `git diff --check` in both repositories. Required hosted CI
passed in both PRs; dashboard Playwright E2E and Cloudflare Workers builds also
passed. CodeRabbit returned neutral after its review allowance was exhausted;
its actionable findings were verified and fixed, and all review threads were
resolved. Logout clears the browser cookie; a copied signed cookie remains
valid until the 12-hour expiry or secret rotation.

## Infrastructure provider evaluation — 2026-11-18

Added [`infrastructure.md`](infrastructure.md) with the free-plan and
Terraform-provider comparison for Render, Railway, Supabase, Better Stack and
EMQX Cloud Serverless. It keeps the existing Compose + Mosquitto deployment as
the baseline, treats hosted free tiers as evaluation environments, and records
production selection and validation gates. No infrastructure was provisioned;
the comparison is based on linked vendor documentation checked on this date.

The requested hosted target is now recorded there: Render runs
`zerosuxx/simple-load-balancer:0.1.2` with `BACKEND_URLS` pointing at two
Railway `peerimeter-service` instances, both using Supabase PostgreSQL;
Better Stack monitors the Render URL. The PostgreSQL backend supplies shared
persistent state and transaction-protected registration/address allocation to
both service instances. The deployment still needs a two-instance verification
run for concurrent migrations, shared configuration and routed requests. The
load-balancer image's environment/port/health behavior also needs a deployment
spike. Render and Railway free allocations may not keep this path reliably
available, so the free-tier version is for evaluation.

## Phase 6 — Browser OAuth enrollment and managed CLI credentials

The implementation spans the service, dashboard and agent repositories. The
service PR [#54](https://github.com/peerimeter/peerimeter-service/pull/54)
delivered browser authorization-code/PKCE exchange, short-lived one-time codes,
scoped revocable CLI credentials, exchange throttling and credential
authentication. Release `v0.27.0` was deployed to both Railway service
instances by home-infra workflow
[#47320154112](https://github.com/peerimeter/peerimeter-home-infra/actions/runs/47320154112);
both deployments and health checks succeeded. Dashboard PR
[#44](https://github.com/peerimeter/peerimeter-dashboard/pull/44) added the
consent and credential-management flows, including network selection and
credential revocation. The user approved using the existing signed-in admin
scope for this phase.

Agent PR [#147](https://github.com/peerimeter/peerimeter-agent/pull/147) merged
at `3c49f673e6d531ebd5740d7f18c5a9459bd97986`. It adds interactive and
`--api-url` browser enrollment, loopback state/PKCE validation, protected
per-network credentials, recovery and local-only leave. An API URL with no
scheme now defaults to `https://`; explicit HTTP continues to follow the
existing loopback and opt-in restrictions. Native Linux, macOS and Windows CI,
cross-compilation, and the aggregate `check` passed in workflow
[#47326053397](https://github.com/peerimeter/peerimeter-agent/actions/runs/47326053397).
Review feedback was addressed and all PR conversations were resolved. CodeRabbit
reported `neutral` on the final head because its review allowance was exhausted.
An independent read-only review of `95f17d1c504960578fd3b0c3a0e053e542b2688d`
found one cancellation-handling issue; commit
[`982840f`](https://github.com/peerimeter/peerimeter-agent/commit/982840f3fe15b68f16dd5a9aac068af892067824)
fixed it and added a focused regression test before merge.

Follow-up agent PR [#148](https://github.com/peerimeter/peerimeter-agent/pull/148)
merged at `96e95f1274d31c39e5d8e8e89a6e8140d9dcfe6f` and published agent
release [`v0.56.1`](https://github.com/peerimeter/peerimeter-agent/releases/tag/v0.56.1).
The consent page now defaults the credential label to the resolved node ID, and
the saved join-token conflict gives safe local cleanup and peer-identity
recovery guidance. Its Linux, macOS, Windows, cross-compile, aggregate checks
and release passed in workflow
[#47333515521](https://github.com/peerimeter/peerimeter-agent/actions/runs/47333515521).
Dashboard PR [#45](https://github.com/peerimeter/peerimeter-dashboard/pull/45)
merged at `e7aa912a084f1355fdd697992a2949be09d23276`; a new tab now restores an
active shared service cookie using the remembered service URL, while API keys
remain tab-scoped. Dashboard CI and its Pages deployment passed in workflow
[#47333513689](https://github.com/peerimeter/peerimeter-dashboard/actions/runs/47333513689).

The project owner confirmed on 2026-12-08 that the browser-to-service-to-agent
acceptance is complete, including dashboard consent, code redemption,
revocation behavior, and cached offline behavior. This workspace review
verified the merged implementation PRs and their hosted checks; the live
acceptance was performed by the project owner.

An independent read-only phase-end review passed on 2026-12-09. Reviewer
`/root/phase_review` (`gpt-6.2-astra`) inspected the final cross-repository
revisions: agent `a6fd7fcaeb318fad18d4270ab32ebe8b1fc6b14a`, service
`f00cd37093e05bacc237072c624e1ea9d6fe389b`, and dashboard
`2ededbc419513c590ee9f6f760b2c747e795f7f9`. The review covered CLI input
selection, PKCE exchange, multi-network credential recovery, revocation,
cache restoration, and exact replay; no blocking Phase 6 findings remain.
Service CI passed in [run 48249139270](https://github.com/peerimeter/peerimeter-service/actions/runs/48249139270),
dashboard CI passed in [run 47867347560](https://github.com/peerimeter/peerimeter-dashboard/actions/runs/47867347560),
and the merged agent PR #170 native checks passed in
[run 48177165901](https://github.com/peerimeter/peerimeter-agent/actions/runs/48177165901).
The reviewer reported one non-blocking consent-copy error; dashboard PR
[#58](https://github.com/peerimeter/peerimeter-dashboard/pull/58) corrected it
and passed hosted CI.
The detailed acceptance evidence is recorded in
[additional-plan.md A14](additional-plan.md#a14-phase-6--browser-oauth-enrollment-and-managed-cli-credentials).

## Phase 7 — Remote agent updates and safe recovery

Phase 7 has two ordered parts. **7.a** adds dashboard-controlled, version-pinned
remote update jobs. **7.b** ensures an operator retains independent access to
machines while those jobs stop, replace, restart or recover the main agent.

### Phase 7.a implementation — 2026-12-06

The core dashboard-driven update flow is merged:

- Agent [PR #160](https://github.com/peerimeter/peerimeter-agent/pull/160)
  merged from head `9a0ba818`. Full Go tests, vet, and Linux/macOS/Windows
  cross-builds passed locally. Hosted Linux, macOS, Windows, and cross-compile
  jobs passed.
- Service [PR #57](https://github.com/peerimeter/peerimeter-service/pull/57)
  merged from head `85e84a48`. `make test`, `make build`, and hosted `verify`
  passed. The local PostgreSQL integration suite was skipped because no test
  database URL was configured.
- Dashboard [PR #53](https://github.com/peerimeter/peerimeter-dashboard/pull/53)
  merged from head `18c2a5d0`. All 73 tests, lint, build, dependency audit, and
  hosted CI passed. Local Playwright E2E could not start because Chromium is
  unavailable on this Termux host.

Runtime telemetry follow-up PRs have merged:
[agent #161](https://github.com/peerimeter/peerimeter-agent/pull/161),
[service #58](https://github.com/peerimeter/peerimeter-service/pull/58), and
[dashboard #54](https://github.com/peerimeter/peerimeter-dashboard/pull/54).
They report and display the selected WireGuard engine/backend, STUN socket,
join authentication type, and optional Termux app version. Hosted native agent
CI, service verification, dashboard checks, and applicable CodeRabbit checks
passed. Local service tests/build and dashboard tests (73), lint, build and
audit passed. The project owner confirmed on 2026-12-08 that installed-agent
runtime acceptance for Phase 7.a is complete. An independent review of agent
`a6fd7fcaeb318fad18d4270ab32ebe8b1fc6b14a` found two Windows blockers: readiness
polling held the result file without delete sharing while the helper replaced
it, and an exhausted retry with a completed
`selfupdate.RollbackCompleteError` was reported as `failed` instead of
`rolled_back`. Agent PR
[#171](https://github.com/peerimeter/peerimeter-agent/pull/171) fixed both.
Reviewer `/root/phase_review` (`gpt-6.2-astra`) verified the fixes at agent
`2822988338981223c05969bfc7f0b871c0b5bced`; the Windows installed-binary E2E,
Linux, macOS, cross-compile and aggregate checks passed in
[run 48251729172](https://github.com/peerimeter/peerimeter-agent/actions/runs/48251729172).
The review found no remaining blockers. The hosted E2E verifies the installed
binary update; the project owner performed the live installed-agent acceptance
on 2026-12-08. Service CI passed at reviewed SHA `f00cd37` in
[run 48249139270](https://github.com/peerimeter/peerimeter-service/actions/runs/48249139270);
dashboard CI passed at reviewed SHA `2ededbc` in
[run 47867347560](https://github.com/peerimeter/peerimeter-dashboard/actions/runs/47867347560).
Phase 7.b has not started.

### Phase 7.a — Dashboard-driven remote agent updates

Add administrator-controlled remote agent updates to the dashboard. The
service queues a version-pinned update for selected managed peers, and each
agent retrieves and executes that job through its existing authenticated
control-plane connection. Eligibility is limited to agents joined in managed
mode using an `api_url` plus enrollment-token join bundle and holding a valid
managed authentication: either a registered enrollment-token peer with
node-bound proof or a CLI/device credential that remains active. Static
JSON/offline agents have no control-plane connection and must never be shown as
update targets or receive jobs. The dashboard shows installed versions and
update availability in the peer list, supports per-peer and bulk operations,
and shows each job's progress and final result.

Enrollment-token joins retain the current token model's revocation limit: node
removal invalidates that registration and its queued jobs, but possession of a
still-valid enrollment token may permit a new registration. CLI/device
credentials remain individually revocable.

### Release selection and dashboard behavior

- The dashboard loads the ten most recent published stable agent releases
  from a service-owned, validated release catalog. Include `latest` as the
  default selection and resolve it to one immutable release tag when the job
  is created. Show the concrete tag and release date for every option; exclude
  drafts and prereleases unless a later explicit requirement changes that.
- Compare each peer's reported `agent_cli_version` with the latest stable
  release using semantic-version ordering for the peer-list update-available
  indicator, regardless of the release selected in the update picker. Show
  the current version when up to date and an unknown state when the version is
  absent or invalid. The picker selection determines only the target release
  for the requested job. Allow a specific peer update, selection of multiple
  peers, and bulk update of eligible peers. Require an explicit confirmation
  that summarizes the target version and peer count.
- In the peer details modal, show reported OS/architecture, optional Termux
  app version (`TERMUX_APP__VERSION_NAME` when available), and effective
  runtime settings, including WireGuard engine, backend and STUN socket, plus
  join authentication type (`enrollment_token` or `cli_credential`). Show
  categories only. Accept only validated, non-secret registration fields;
  never expose private keys, credential values or raw config.
- Display per-peer states (queued, waiting for agent, downloading, verifying,
  installing, restarting, succeeded, failed, or expired), timestamps and a
  concise safe error. Bulk operations are collections of independent jobs:
  partial success must be visible, retries target only failed/expired peers,
  and an update in progress must not be queued twice for the same peer. Do not
  block unrelated dashboard use while jobs run.
- The service authorizes release listing and update creation only for network
  owners/admins, validates network membership and node IDs, audits who
  requested which version for which nodes, and exposes versioned job/status
  responses. It must not accept shell text, arbitrary URLs, or unvalidated
  versions as update instructions. Cache the release catalog server-side with
  a bounded refresh interval and a clear stale/unavailable state; the browser
  must not need a GitHub token or call GitHub directly.

### Agent execution and recovery

- Agents poll for work over the authenticated managed-agent API; do not add
  inbound listeners or execute a command supplied by the browser. Bind each
  job to the authenticated node and network, use an opaque job ID and
  idempotent state transitions, and expire unclaimed jobs. Revoked credentials
  and removed nodes cannot claim or continue jobs. Offline agents remain
  pending until the documented expiry and report that state to the dashboard.
- Extend the existing self-update flow to accept an explicit stable release
  tag while preserving `latest` as the interactive CLI default. Download the
  matching platform artifact, verify its SHA-256 manifest and installed-file
  inventory, and use the existing transactional replacement and rollback
  paths. The selected tag is immutable for that job; never silently upgrade
  to a newer tag during execution. At job creation, pin the selected
  platform artifact's SHA-256 digest from the validated release catalog and
  persist it with the job. The agent must require both the release checksum
  manifest and the downloaded artifact to match those pinned values; if a tag,
  asset, or manifest changes after the job is queued, fail safely instead of
  installing different bytes under the same version. Preserve credentials,
  configuration, WireGuard state and service settings.
- Run update work independently of the initiating HTTP request, dashboard tab,
  and agent polling connection. Persist enough job/update state to recover
  after process or host restart. Report terminal success only after the new
  binary starts and reports its expected version; report rollback or recovery
  distinctly. Apply bounded retries and concurrency limits for bulk jobs, and
  prevent a second updater from owning the same installation.
- Support Linux, macOS and Windows using OS-managed service lifecycles and the
  platform's existing installer/update support. Android/Nix-on-Droid remains
  unsupported until its update lifecycle is verified; show it as unsupported
  rather than queueing an update.
- Implement the release catalog, authenticated job API, persistent queue/worker
  and audit/status model across the service and dashboard contracts. Keep the
  service independently usable if GitHub's release API is unavailable.

### Acceptance criteria

- On Linux, macOS and Windows, test a dashboard-triggered update to an exact
  chosen release, the `latest` default, an already-current peer, an offline
  peer, revoked credentials, a missing/unsupported artifact, corrupted
  checksum, interrupted download, process restart, update rollback and bulk
  partial failure. Confirm each status and safe error appears against the
  correct peer, and successful jobs report the exact requested version.
- Verify authorization rejects non-admin requests and cross-network/node job
  targets; malformed tags, arbitrary URLs, shell input and duplicate active
  jobs are rejected. Verify static JSON/offline agents cannot be selected or
  queued, while managed API-joined agents with revoked CLI credentials cannot
  claim or continue jobs, and a valid enrollment-token peer can claim only
  with its registered node proof. Removed nodes cannot claim or continue jobs.
  Verify audit records, job expiry, retry/idempotency and bounded bulk
  concurrency.
- Verify the peer table reports current/latest availability correctly, the
  release picker contains the last ten stable releases with `latest` selected
  initially, and per-peer/bulk confirmation and partial outcomes are usable
  without refreshing or reopening the dashboard. Verify the peer details modal
  shows the agent's reported engine, backend, architecture, STUN socket and
  optional Termux app version and join authentication type, while missing
  values remain unknown and no credential values or secrets are returned.
### Phase 7.b implementation — 2026-12-09

- **Core implementation (`peerimeter-agent` [PR #172](https://github.com/peerimeter/peerimeter-agent/pull/172), merged at `1c049e8`):**
  Added `internal/maintenance` and the `peerimeter-agent maintenance` CLI command group (`preflight`, `start`, `stop`, `status`, `confirm-ssh`, `update`, `recover`, and hidden `run-pending`). Enforces independent keys, non-overlapping CIDRs, narrow `AllowedIPs` (rejecting default, split-default `/1`, and endpoint-capturing routes), Android/Nix-on-Droid `VpnService` rejection, `gofrs/flock` + directory-fsynced `pending-update.json` state persistence, OS-managed tunnel lifecycles (`wg-quick`/`wg` on Linux, `launchd`/`utun` on macOS, `wireguard.exe`/`sc.exe` on Windows), detached updater services (`systemd-run`, `launchd`, `schtasks.exe`), and `SSH_CONNECTION` verification gates.
- **Binary E2E & native CI (`peerimeter-agent` [PR #173](https://github.com/peerimeter/peerimeter-agent/pull/173), merged at `346db5c`):**
  Added `TestMaintenanceBinaryEndToEnd` (`PEERIMETER_MAINTENANCE_E2E=1`) and native OS CI checks (`scripts/ci/maintenance-e2e.sh`, `scripts/ci/maintenance-e2e.ps1`) in `pipeline.yml`, including real Linux kernel `wg-maint` + `wg-quick` + `recover` verification and Windows staged `maint-runner.exe` update-lock isolation. Hosted `linux`, `darwin`, `windows`, `Package / cross-compile`, and `check` passed. Live native-host SSH/reboot acceptance and independent phase-end review remain pending.

### Phase 7.b — Remote-safe agent self-update

Keep a separate SSH path available while a remote update restarts the main
agent. This is a prerequisite for safely operating update jobs on machines
administered over the mesh; it does not replace the version-pinned job contract
in Phase 7.a.

- Preconfigure a maintenance WireGuard tunnel with its own keys and
  non-overlapping addresses, narrow routes and firewall access for authorized
  SSH administrators. Keep its configuration independent of the main agent,
  its updater and the Peerimeter API. A reachable UDP endpoint on the underlay
  is required. Keepalive can maintain a NAT mapping once a direct path exists.
- Start the maintenance tunnel before stopping the main agent. Require a fresh
  authenticated SSH connection from the administrator's side before
  proceeding. The original SSH session may drop, so the maintenance session
  uses the maintenance tunnel IP.
- Run the update under an OS-managed service independent of the initiating
  SSH session. Once the new agent is locally ready, verify a fresh SSH login
  over the main network from the administrator's side before removing the
  maintenance tunnel. If the update or reachability check fails, retain
  maintenance access through rollback and until main-network SSH is restored
  or the operator explicitly stops the maintenance tunnel. Persist a pending
  update across interruption so recovery can resume and maintenance access can
  be restored after an unexpected reboot.
- Start with a Linux pilot using a separate kernel WireGuard interface managed
  by the OS. Validate a separate `wireguard-go`/`utun` service under
  `launchd` on macOS and an independent WireGuard tunnel service on Windows.
  [WireGuard Quick Start](https://www.wireguard.com/quickstart/) ·
  [WireGuard on macOS](https://www.wireguard.com/install/) ·
  [WireGuard tunnel services for Windows](https://git.zx2c4.com/wireguard-windows/about/docs/enterprise.md)
- Android/Nix-on-Droid's `VpnService` allows one active VPN per user or
  profile. Use independently verified LAN SSH or console access for updates
  there. For desktop hosts with no reachable maintenance endpoint, use an
  independent console. [Android VPN documentation](https://developer.android.com/develop/connectivity/vpn)
- Acceptance on each supported desktop OS: SSH over maintenance stays usable
  when the main service stops, the updater survives loss of its initiating
  session, maintenance survives a forced update or rollback failure, and a
  successful end-to-end update cleans up the maintenance tunnel only after a
  fresh main-network SSH login. Verify that a failed maintenance preflight
  leaves the main service running.

### Phase 7.c — Automated dashboard-driven maintenance network and handshake verification

Automate Phase 7.b remote-safe updates when triggered from the dashboard (Phase 7.a), using a service-provisioned maintenance network per managed network and autonomous WireGuard `latest handshake` verification instead of manual `SSH_CONNECTION` confirmation.

- **Service-provisioned per-network maintenance network (`peerimeter-service`):**
  - Automatically provision (on network creation or first maintenance-protected update) a companion maintenance network (`kind: "maintenance"`, `parent_network_id`) with a guaranteed non-overlapping CIDR (e.g. a free `/24` under `10.250.0.0/16`).
  - Each managed node generates its own independent maintenance WireGuard key pair locally during `join`/`sync` (never uploading private keys) and registers its maintenance public key to receive a dedicated maintenance tunnel IP and narrow `AllowedIPs` peer list (default/split-default routes forbidden; `PersistentKeepalive` enabled for NAT mapping).
  - Agents sync the maintenance configuration into an independent `wg-maint.conf` outside the main agent runtime so the OS-managed tunnel (`wg-quick`, `launchd`/`utun`, or Windows WireGuard tunnel service) remains independent of the main `peerimeter-agent` binary and control plane during updates.
- **Autonomous `latest handshake` gates (`peerimeter-agent`):**
  - **Pre-update maintenance gate:** Start the OS-managed maintenance tunnel, record `t0 = now`, and wait for a fresh WireGuard handshake (`LastHandshakeTime > t0`, `ReceiveBytes > 0`) with at least one designated always-on admin/bastion peer on the maintenance interface before stopping the main agent. If no fresh handshake is established within the timeout (e.g. symmetric NAT or unreachable UDP endpoint), abort safely and leave the main agent running.
  - **Post-update main-network gate:** Run `self-update` under the detached OS-managed updater (`systemd-run`, `launchd`, or Windows `schtasks` with staged runner). If the update or rollback fails, retain the maintenance tunnel (`maintenance_retained`). Once the new agent is locally ready (`t1 = now`), verify a fresh WireGuard handshake (`LastHandshakeTime > t1`) with the same designated always-on admin/bastion peer on the main mesh interface (via local IPC/`wgctrl`) before tearing down the maintenance tunnel and reporting `succeeded`.
- **Dashboard & job-lifecycle integration (`peerimeter-dashboard`, `peerimeter-service`):**
  - Allow desktop update jobs to select `protection_mode: "maintenance_tunnel"` (default when a maintenance network and reachable bastion/admin peer are configured; Android/Nix-on-Droid continues to report unsupported).
  - Expose maintenance-aware job states (`maintenance_starting`, `awaiting_maintenance_handshake`, `awaiting_main_handshake`, `maintenance_retained`) and last-handshake telemetry in the dashboard, plus an explicit operator action to release a retained maintenance tunnel after manual recovery.
  - Preserve the **no-relay** policy: direct WireGuard only; if NAT/firewall blocks the maintenance handshake, fail preflight without disrupting the main agent.
- **Acceptance criteria:**
  - Triggering a dashboard update automatically provisions/uses the network's maintenance tunnel, verifies a fresh maintenance `latest handshake` before stopping the main agent, survives main-agent restart, retains maintenance on forced rollback/failure, and tears down the maintenance tunnel only after a fresh main-network `latest handshake` is observed. Verify failed maintenance handshake preflight leaves the main agent running.

## Phase 8 — MQTT notifications and sync recovery

- Implement authenticated, network-scoped MQTT notifications over TLS and
  define a versioned message contract across the agent and service.
- On notification, fetch current peer state through the service API and apply
  it to the selected network. Keep periodic API sync available so agents
  converge after missed events, reconnects or broker outages.
- Verify network isolation, missed-event recovery and eventual convergence
  after the broker returns. WireGuard traffic stays peer to peer.

## Phase 9 — Node and network access control

- Define access control policies that specify which nodes can reach other
  nodes and which networks they can reach.
- Enforce policy consistently in service-managed configuration and agent
  synchronization, including policy updates and revocation.
- Verify allowed and denied node-to-node and node-to-network traffic, including
  isolation between networks and behavior after a node or policy is removed.

## Additional TODOs

These items sit outside the numbered milestones and the roadmap percentage.

- **Managed enrollment and sync** — Add short-lived or one-time revocable
  enrollment, durable scoped device credentials, and administrator revocation.
  Complete authoritative per-network revisions and cached offline convergence.
  Verify network isolation
  across lifecycle operations. Finish configurable peer hostname templates,
  DNS lifecycle edge cases and the Linux `join --interface` override.
  See [the managed runtime requirements](additional-plan.md#a12-phase-3--multiple-networks-in-one-agent-service).
- **Direct connectivity and Android** — Verify first contact and bounded direct NAT
  traversal. Run native and mixed-OS tests for actual socket mappings, IP/port changes, packet loss,
  sleep/wake, backend differences and control-plane outages. Finish app-side
  Android integration, live endpoint updates, and physical-device verification.
  See [the detailed recovery and Android plans](additional-plan.md#consolidated-detailed-plans).
- **Dashboard and deployment** — Restore green browser CI for the peer list,
  join and graph audit flows. Add per-user roles and account management,
  finish diagnostics acceptance and hosting guidance, and smoke-test both
  Compose storage backends, a real browser session login, proxy/multi-replica
  behavior and hosted PostgreSQL. See
  [deployment integration checks](additional-plan.md#cross-component-deployment-verification-todos-2026-12-03).
- **External WireGuard gateway** — Support stock WireGuard clients through a
  Linux gateway with separate addresses, client registration and revocation,
  explicit forwarding allowlists, standard WireGuard config export and optional
  QR export.
  Verify firewall, SNAT and allowed destinations end to end.
- **Cross-platform resilience and release hardening** — Extend service and
  installer coverage for crash/reboot, managed upgrades and rollback. Audit
  authorization, config and gateway policies, document operating limits,
  publish the verified platform matrix and finish performance and failure
  recovery checks. Track the low-priority argument-count audit and
  [designated compatibility cleanup](additional-plan.md#a13-designated-breaking-minor-release-compatibility-cleanup)
  here.

## Repository checklist

- [x] `peerimeter-agent` initialized with independent `.git`, `go.mod`, and CI.
- [x] `peerimeter-service` initialized separately at Phase 3 with independent `.git`, `go.mod`, and CI workflow (initial API merged in PR #1).
- [x] `peerimeter-dashboard` initialized separately at Phase 5 with React/Vite, browser tests and CI; PR #1 is merged.
- [ ] Cross-repo versioned HTTP/JSON and MQTT contracts defined and tested without relative module imports.
- [ ] Record tested commit hash and status for each repository.

## GitHub Actions verification matrix (mandatory from Phase 0)

Status must be one of: **not run / passed / failed / blocked**. Do not change any cell to `passed` without native runner evidence. Record workflow run URLs, commit SHA, date, runner image, WireGuard backend and blockers in the log below.

| OS runner | Native build/unit/CLI (`pipeline.yml:test`) | Real agent traffic/service (`pipeline.yml:integration`) | Native package/install (`pipeline.yml:package`) | Mixed-OS/disruption (`connectivity-e2e.yml`) |
|---|---|---|---|---|
| Ubuntu 24.04 | passed (`4246c6b`) | passed — actual agent (`04648b9`) | passed (`4246c6b`) | blocked — no mixed-OS topology |
| macOS 15 | passed (`4246c6b`) | passed — actual agent (`04648b9`) | passed (`4246c6b`) | blocked — no mixed-OS topology |
| Windows 2022 | passed (`4246c6b`) | passed — actual agent (`04648b9`) | passed (`4246c6b`) | blocked — no mixed-OS topology |

- [x] `peerimeter-agent/.github/workflows/pipeline.yml` runs native build/unit/CLI tests, real agent integration and package/installer gates; its aggregate `check` job gates PR completion.
- [x] The pipeline's integration matrix runs real agent handshake/traffic, restart, cleanup, IPC/operator and native service lifecycle on all three OSes.
- [x] `peerimeter-agent/.github/workflows/connectivity-e2e.yml` exists as a manual entry point and reports a blocked result until a mixed-OS/NAT topology is provisioned; no connectivity pass is claimed.
- [x] macOS/Windows GitHub-hosted tunnel feasibility checked: both passed on the exact target images; no self-hosted fallback currently needed.
- [x] All integration skips and missing infrastructure are reported explicitly, never as a pass; agent E2E remains unavailable and manual E2E workflow fails with a blocked explanation.
- [x] `peerimeter-service` independent CI added at Phase 3; PR #1 `verify`, `action-lock` and aggregate `check` passed on hosted Ubuntu at `eb96f89` (run `43834468132`).

## Additional requirements checklist

- [ ] Additional TODO: configurable peer hostname templates and remaining hosts-file lifecycle verification. Phase 3 delivered marked peer records using WireGuard addresses and a maintained hosts-file library.
- [x] Phase 4: same-LAN peers select reachable private-underlay endpoints. Hosts-file entries use WireGuard addresses. Confirmed by the project owner.

- [x] P0 static JSON schema versioning, validation and protected local key references.
- [x] `peerimeter-agent run --config <path>` makes no API/MQTT/STUN calls.
- [x] Real WireGuard connectivity from static configs on Linux, macOS and Windows, each natively verified.
- [x] systemd, launchd and Windows Service lifecycle with local offline `status` and `wg show`.
- [x] Static config remains usable after online enrollment is added.
- [x] Phase 3 join bundle is Base64URL(unpadded JSON with `version`, `api_url`, `network_id`, `enrollment_token`).
- [x] `join --token <bundle>` derives server URL from token; `--token-file` supported.
- [x] Validate managed join URLs and protect enrollment secrets in local storage and diagnostics.
- [ ] Additional TODO: verify enrollment expiry and replay protection when scoped credentials are added.

- [x] Default Linux interface `pm-$networkName`, with safe deterministic name shortening.
- [ ] Additional TODO: Linux enrollment override via `peerimeter-agent join --interface <name>`.
- [x] Persist local interface selection across restarts and network renames.
- [x] Detect invalid names and local interface collisions.
- [x] WireGuard lifecycle, routing, and status use resolved local name.
- [x] Tests and docs for interface naming.

## Per-repository status

| Repository | Reviewed main commit | CI evidence and follow-up |
|---|---|---|
| `peerimeter-agent` | `04d7b0c` | PR #143 passed [native Linux, macOS and Windows CI](https://github.com/peerimeter/peerimeter-agent/actions/runs/47109778945) and package cross-compilation. CodeRabbit was neutral. Independent maintenance access and mixed-OS disruption tests are pending. |
| `peerimeter-service` | `8cd0d18` | PR #51 passed [service CI](https://github.com/peerimeter/peerimeter-service/actions/runs/47009807396). CodeRabbit was neutral. Scoped credentials, revision recovery and deployment tests are pending. |
| `peerimeter-dashboard` | `a42454c` | PR #40 passed the Workers preview and CodeRabbit checks. [Main CI](https://github.com/peerimeter/peerimeter-dashboard/actions/runs/46986511305) failed two browser E2E tests. |

## Completed work

- Created [peerimeter-agent](https://github.com/peerimeter/peerimeter-agent) as an independent repository. No service code/repository created ahead of Phase 3.
- Implemented versioned strict static JSON parsing/validation, two public templates, secure fresh example generation, private key handling, Linux naming/ownership helpers, platform interfaces and foreground cleanup lifecycle tests.
- Functional `run`, local `status`/`wg show`, safe `sync`/`stop`, protected operator IPC, and native service lifecycle are implemented and tested. Cobra owns CLI parsing/help/completion. The package workflow builds release archives and verifies installers.
- Go **1.27.4** is required in the plan, modules and native CI. Agent self-update is complete as Phase 2.
- Backend feasibility uses real official WireGuard implementations, independent of the unfinished agent.


## Tests executed

- [Initial native CI, `ebb4a1f`](https://github.com/peerimeter/peerimeter-agent/actions/runs/42942950063): Go 1.27.4 build/vet/race/unit/CLI passed on Ubuntu/macOS; Windows failed at the version/format shell gate before tests. Follow-up `ef0abfc` enforces LF checkout, normalizes CR in version output, adds format diagnostics and macOS extended-ACL tests.
- [Native backend feasibility, `ebb4a1f`](https://github.com/peerimeter/peerimeter-agent/actions/runs/42942949983): all three passed actual interface/route creation, authenticated handshake, bidirectional traffic, restart and teardown. Evidence artifacts include SHA, image/version, architecture, timestamp and run URL.
- Runners: Ubuntu 24.04 x64 image `20261101.360.1` (kernel WG); macOS 15 ARM64 image `20261104.0514.1` (native utun/wireguard-go); Windows 2022 x64 image `20261101.353.1` (WireGuardNT, official signed MSI test prerequisite).
- [Follow-up native CI, `ef0abfcf23c385355f383eeda69509eb33dc2962`](https://github.com/peerimeter/peerimeter-agent/actions/runs/42943244505): **passed on all three OSes**, including exact Go 1.27.4, formatting, vet, race/unit tests, build and protected example generation/validation. Windows first-run gate failure resolved; native macOS extended-ACL and Windows DACL security tests passed.
- During the earlier baseline, the Go 1.27.4 toolchain segfaulted in this Termux/Nix ARM64 environment; Go 1.26.4 with an external temporary manifest passed diagnostics only. On 2026-11-29, the review environment successfully ran Go 1.27.4 agent and service checks, including tests/build/lint and service integration. The workspace-root `review-sol.md` records the exact snapshots and results; the earlier toolchain failure is historical, not a current blocker.


## Known blockers / limitations

- No blocking Phase 1 code/review findings remain. Mixed-OS VM agent pairs,
  NAT/IP-change recovery and E2E disruption scenarios are **not run**; the E2E
  workflow still explicitly reports blocked until suitable topology exists.
- Linux integration uses two actual agents in separate namespaces; macOS and
  Windows each use an actual native agent against an independent userspace peer.
- Linux amd64, macOS arm64 and Windows amd64 are natively verified. Linux arm64,
  macOS amd64 and Windows arm64 packages cross-build; their runtime is unverified.
- Agent release [v0.17.0](https://github.com/peerimeter/peerimeter-agent/releases/tag/v0.17.0)
  was published on 2026-11-15 with Linux/macOS/Windows packages and SHA256SUMS.
  Latest/pinned URL resolution also uses explicit fixtures in native installer
  tests; real packaged binaries are installed and executed.
- One named native system service is currently supported per machine. Changing
  macOS/Windows interface addresses requires explicit stop/start. Self-update
  is complete. The service repository and Phase 3 control plane are implemented;
  revocable enrollment/leave, durable per-device credentials, and service-side
  revision/recovery behavior remain outstanding.

## Architectural decisions

- No relay and no desktop UI.
- Separate `peerimeter-agent`, `peerimeter-service` and `peerimeter-dashboard` Git repositories; no monorepo.
- Cross-platform static JSON WireGuard agent is P0; API is optional until Phase 3.
- Managed join bundle includes both HTTPS API URL and opaque enrollment token; Base64URL is not encryption.
- Linux interface naming is local to each enrolled agent/network; see `additional-plan.md`.

## Next steps

1. Complete the cross-component deployment checks recorded in `additional-plan.md`.
2. Continue managed enrollment, per-device revocation/leave and runtime revision recovery while retaining offline static WireGuard operation.
3. Add reachable mixed-OS VM tests and later NAT/disruption recovery tests without treating cross-builds as runtime proof; keep the unverified scenarios explicitly listed.

## Session log — 2026-11-11

- Agent repository created with first commit `ebb4a1f`; all three real backend
  probes passed. Follow-up `ef0abfc` adds macOS extended ACL protection and fixes
  cross-platform line endings; all three native baseline jobs passed.
- Both repositories' progress logs distinguish tested code SHA from later
  documentation-only commits. Phase 0 is not declared fully complete while
  operational run/status/peers depend on unimplemented Phase 1 native/IPC adapters.
- Go pin and future self-update requirements were committed/pushed separately in
  planning commits `3c9a31d` and `025d12c`.
- Added Phase 1 requirements for Linux/macOS `install.sh` and Windows `install.ps1`: latest stable by default, explicit version and installation directory, matching verified release artifacts and native installer tests. Added README presentation/navigation and platform-specific installation examples as a Phase 1 task; neither installer implementation nor README reformatting is claimed complete.

## Phase boundary clarification — 2026-11-11

The earlier session left Phase 0 open because operational run/status/peers require
Phase 1 native/IPC backends. That scheduling dependency is now corrected in
plan.md and additional-plan.md: Phase 0 owns command/argument contracts, functional
offline validation and testable lifecycle/adapter interfaces; Phase 1 owns working
tunnel/service operation and observed local status/peers. Prior session notes
above describe the earlier checklist wording and are superseded by this entry.

Phase 0 is complete against the clarified criteria, supported by native CI at
`ef0abfcf23c385355f383eeda69509eb33dc2962` and backend feasibility at
`ebb4a1f880e39e2ca1003d9551c185a76ee81069` (run links above). No implementation or
test result changed in this documentation correction. Phase 1 remains not started;
there is no claim of working agent tunnels, IPC or service management.

## Phase 1 review gate — requested 2026-11-11

Added a mandatory independent agent review before closing the ongoing Phase 1
and every subsequent phase. A different model is optional; record the actual
reviewer/model, reviewed SHA, findings, fixes and final outcome. Blocking findings
must be resolved and affected tests rerun. Phase 1 review is pending; the phase
is not complete. Native runtime implementation and its CI are in progress.

## CLI argument library — requested 2026-11-11

Use Cobra/pflag for the agent CLI. Pinned stable `spf13/cobra v1.10.2`, verified
against its official release. Phase 1 migrates command/argument handling to Cobra,
adds contextual help and shell completion, and preserves redacted JSON errors.
Native verification of the migration is pending.

## Verified Phase 1 core evidence — 2026-11-11 (expanded phase remains open)

- [Native unit/build/CLI](https://github.com/peerimeter/peerimeter-agent/actions/runs/42948951660): all three passed at `4246c6bea040bfa41a0bd506f0df501310a20367`, exact Go 1.27.4, vet/race/unit, static config/key permissions, Cobra help/completion.
- [Actual agent integration](https://github.com/peerimeter/peerimeter-agent/actions/runs/42948600470): all three passed at `04648b92b7bdc3635fdf12b56d2729667130538a`. Real authenticated handshake and traffic, in-place peer changes, invalid reload preservation, graceful restart/cleanup, systemd/launchd/SCM lifecycle and protected config/key preservation. Linux also verifies SIGKILL recovery, UID-based delegated control and authorization even after socket permission widening; Windows verifies a real nonadmin operator and private-key read denial.
- [Packages/installers](https://github.com/peerimeter/peerimeter-agent/actions/runs/42948951604): all six OS/architecture artifacts built at `4246c6b`; native Linux/macOS/Windows installer checks passed. Actual Unix archive installation and installed binary version/toolchain verified; actual Windows ZIP includes signed pinned WireGuardNT with no separate GUI/MSI. Tests cover latest/pinned URL fixtures, offline archives, custom/spaced paths, invalid checksums, preservation and Windows rollback. No public release was published.
- `4246c6b` differs from `04648b9` only by the extra Unix actual-package test step; runtime sources are identical. Runner images: Ubuntu 24.04 x64 `20261101.360.1`; macOS 15 arm64 `20261104.0514.1`; Windows 2022 x64 `20261101.353.1` (recorded in evidence artifacts).
- Independent reviewer `/root/phase1_review` **passed** final code at `4246c6bea040bfa41a0bd506f0df501310a20367`. Parent model was inherited; concrete model identifier unavailable. No blocking findings remain. Four findings fixed and rechecked: failed install retry/reinstall, delegated nonadmin IPC, Cobra/service script arguments, and concurrent installer snapshot rollback. The latter has a barrier-controlled regression test that failed before the lock fix and passed afterward. Review is independent of platform implementation agents.
- Historical agent failures recorded in its former progress tracker included Linux alias initialization, Windows FILE_ADD_* constants, SYSTEM metadata cleanup ACLs, stale service script flags and Python Windows UTF-8 decoding; all were resolved in the successful runs above.
- ✅ Phase 0 complete; 🔄 Phase 1 in progress; ⬜ Phase 2 not started. Historical “Phase 1 pending” entries above are superseded by this dated completion record.

## 🔄 Phase 1 scope extension — plan commit a022780

The current plan adds mandatory Unix config/state/runtime directory separation,
safe migration and a complete top-level uninstall with dry-run, installation
inventory and native removal tests. These were not part of the implementation
reviewed at 4246c6b and are not complete. The independent review caught the overly
broad checklist marking before it was committed. Phase 1 remains in progress;
all earlier core test passes remain valid evidence, not full-phase completion.

## Additional Phase 1 presentation requirements — 2026-11-11

🔄 Pending verification/implementation: centralized Linux prefix constant,
command-per-file Cobra organization, branded/color-aware version output with
`--json`, and wgshow-style peer rendering from the explicitly pinned MIT example
in additional-plan.md A10. All remain within the ongoing Phase 1 review gate.

## 🔄 Expanded Phase 1 closing review — 2026-11-11

Fixes were committed and pushed in agent `8f247070fb6c4ff571c0de58b8c85196f4d1d9da`.
[Native CI](https://github.com/peerimeter/peerimeter-agent/actions/runs/42998147614)
passed on Linux, macOS and Windows with exact Go 1.27.4 (format, vet, race/unit,
build and CLI smoke). This includes directory ownership, branded CLI and peer
presentation tests; full-phase completion still requires integration and review.

Independent reviewer `/root/phase1_review` reviewed that exact commit; inherited
parent model, concrete model identifier unavailable. Configuration ownership,
provisional migration tracking, runtime identity and Windows deletion locking
passed code review. One blocking finding remains: uninstall must detect a native
service pointing to its executable even when a pre-inventory upgrade has no
recorded service profile. The fix and regression are in progress.

[Integration](https://github.com/peerimeter/peerimeter-agent/actions/runs/42998147627)
and [packages/installers](https://github.com/peerimeter/peerimeter-agent/actions/runs/42998147753)
failed. Follow-up fixes address legacy migration planning before ownership claim,
Windows helper hashing without an unavailable PowerShell cmdlet, default macOS
resource-ancestor fixture permissions and an outdated Unix symlink test. Native
verification and a review of the final corrected commit are pending. Phase 1
remains 🔄 in progress; Phase 2 remains ⬜ not started.

## ✅ Phase 1 accepted — 2026-11-11

Final tested and independently reviewed implementation:
`091bd40d115c7371e1c0f4cd0f18fb8f3ab71ca2`. Subsequent completion records and
README status updates change documentation only.

| Gate | Linux amd64 | macOS arm64 | Windows amd64 |
| --- | --- | --- | --- |
| [Native Go 1.27.4 CI](https://github.com/peerimeter/peerimeter-agent/actions/runs/43002033268) — format, vet, race/unit, build and CLI | passed | passed | passed |
| [Actual WireGuard agent integration](https://github.com/peerimeter/peerimeter-agent/actions/runs/43002033188) | passed | passed | passed |
| [Native packages and installers](https://github.com/peerimeter/peerimeter-agent/actions/runs/43002033328) | passed | passed | passed |

All six Linux/macOS/Windows amd64/arm64 packages built successfully. Native
receipts report the exact final SHA and images Ubuntu 24.04 x64
`20261101.360.1`, macOS 15 arm64 `20261104.0514.1`, Windows 2022 x64
`20261101.353.1`.

Expanded acceptance includes default/custom/spaced config/state/runtime paths,
Unix reboot-style runtime recreation and live migration from actual `4246c6b`
legacy services, ownership-bound configuration/runtime claims, protected
operator access, read-only removal previews, live full removal, changed-file
refusal, retries/idempotency and unrelated/source credential preservation.
Windows additionally verifies signed bundled WireGuardNT, standard ProgramData
ACLs, custom ProgramData program paths and bounded executable self-removal.
All four agent READMEs have consistent navigation, headings, tables, code blocks
and verified local links; stale backend probe descriptions were corrected.
Cobra file organization, centralized prefix, branded version/color/JSON and
refactored public wgshow peer presentation with MIT attribution are complete.

Independent reviewer `/root/phase1_review` **passed code review and final phase
acceptance** at the exact SHA above after inspecting native receipts and Windows
logs. The reviewer inherited the parent model; a concrete model identifier is
unavailable. All blocking findings are resolved: cross-installation config/runtime
ownership, removal/startup exclusion and Windows lock deletion, unhealthy-state
shutdown, provisional migration tracking, untracked native service detection and
ambiguous registration refusal. Native follow-up also fixed asynchronous legacy
shutdown, explicit private test fixtures, PowerShell helper hashing and narrow
standard shared-root ACL handling. No blocking or deferred code findings remain.

Limits remain explicit: Linux tests two actual agents in isolated namespaces;
macOS/Windows test the native agent against an independent userspace WireGuard
peer. Mixed-OS VM links and NAT/network-disruption recovery are **not run**;
other packaged architectures are cross-build only. No public release was
published, so live latest-release downloads remain unverified (URL resolution is
fixture-tested with actual native packages). These limits belong to the later
network/resilience/release work and are not claims of verified connectivity.

✅ Phase 0 complete · ✅ Phase 1 complete · ⬜ Phase 2 not started.

## Phase 1 add-on — STUN command

Added a requirement for a standalone Cobra STUN command with selected or OS-assigned UDP port, observable mapped endpoint, cleanup and native tests on all three platforms. Implementation remains pending; this does not change the Phase 1 completion record for the preceding accepted scope.


## 🔄 Phase 1 STUN add-on implementation

The agent now has a standalone `stun [local-udp-port]` command: explicit port or
OS-selected port 0, configurable STUN server, mapped endpoint JSON, response
validation, and socket cleanup. Diagnostic local and cross-platform builds pass;
review, native per-OS verification and live STUN behavior remain pending.


## Planned Phase 3 requirement — one agent, multiple networks (renumbered 2026-11-15)

Expanded the earlier A1 interface-naming requirement into explicit concurrent
multi-network management by one agent service. Phase 3 includes independent
network state/lifecycle, CLI selection/overview, conflict validation and two-network
native acceptance tests; details are in additional-plan.md A12. This is planned
work and does not claim that multi-network service management is implemented.

## Agent implementation review — 2026-11-14

Reviewed the current sibling `peerimeter-agent` tree at implementation commit
`0c258558099a3fe1258806d9819806b2c66023e6` (with later documentation/CI-name
commits at `360a42e`). The accepted Phase 1 core remains complete; managed
enrollment, MQTT sync and multi-network commands remain Phase 3 work.

Since the original Phase 1 acceptance, the CLI gained a live `status --watch`
view with an interval option and JSON-lines snapshots, responsive terminal
tables, interactive STUN progress/cancellation, refined `wg` / `wg show` output,
color/output controls, and installer progress reporting. The current CLI has no
standalone `peers`, `join`, or `networks` command. STUN is implemented as a
mapping probe, but native checks and live behavior for that add-on remain pending.

The agent CI has consolidated native unit/build checks, actual agent integration,
packages/installers and an aggregate PR `check` into `pipeline.yml`. The separate
`connectivity-e2e.yml` is a manual blocked placeholder until mixed-OS/NAT test
infrastructure is provisioned. The sibling progress log reports local checks
for the later CLI changes, but no fresh native pipeline run was available for
that reviewed snapshot; the native pass cells above refer only to their recorded
historical SHAs and must not be read as verification of `0c25855`.


## Self-update implementation — 2026-11-15

The user moved agent self-update forward to Phase 2. The feature is complete and
merged in [agent PR #37](https://github.com/peerimeter/peerimeter-agent/pull/37),
[PR #38](https://github.com/peerimeter/peerimeter-agent/pull/38) and
[PR #39](https://github.com/peerimeter/peerimeter-agent/pull/39). The engine
uses the installation inventory to select program files, verifies release
packages against SHA256SUMS over HTTPS, journals replacement and can restore the
previous installation after failed readiness or interruption. It preserves
installation data and profile directories and leaves the independently managed
Windows WireGuardNT DLL unchanged. SHA256SUMS shares the HTTPS release trust
channel; it is not a detached signature.

PR #37 merged at `7e3cb8b80587a123097b272c1c81989097a5841e` with native updater
integration. PR #38 merged at `2b4fac8891bf4320f24a8b79a75eab24bd4ea0de` with
interactive confirmation, `--yes`, the `self-update` command name and its
release-check E2E endpoint fix. Its native run
[`43735889325`](https://github.com/peerimeter/peerimeter-agent/actions/runs/43735889325)
passed build/tests, installed-binary E2E, WireGuard integration and all six
package targets on Linux, macOS and Windows. CodeRabbit reported no actionable
comments after the endpoint fix.

PR #39 merged at `8a6fb0d151e728c3ce9abace0413371271d4005e`, adding progress
reporting for release lookup, package download/verification, replacement,
service readiness and rollback. Its native run
[`43745890445`](https://github.com/peerimeter/peerimeter-agent/actions/runs/43745890445)
passed all platform build/test and WireGuard integration jobs, all six package
targets, the action-lock gate and aggregate `check`; CodeRabbit reported no
actionable comments. On a TTY the command animates the current operation on
stderr; with redirected output it prints step start/completion lines. JSON
results remain on stdout.

Local Go 1.27.3 ARM64 validation with `CGO_ENABLED=0` passed the updater
integration tests, `go test ./...`, `go vet ./...` and a production build. The
installed-binary E2E test runs in native CI with its opt-in environment enabled;
it skips by default in a local `go test ./...` invocation. These results do not
provide mixed-OS/NAT connectivity evidence or constitute a public release; those
remain outside the completed self-update scope.

## Phase 3 service start — 2026-11-16

### PostgreSQL storage and local development environment — 2026-11-18 (merged)

Service PR [#16](https://github.com/peerimeter/peerimeter-service/pull/16)
merged the selectable `file` or `postgres` backend. PostgreSQL uses embedded
Goose SQL migrations and GORM with JSONB for network metadata/config, node
configs and registrations. Network creation serializes CIDR-overlap checks,
and registration locks its network row while allocating an address.
`PEERIMETER_IMPORT_FILE` imports the legacy JSON/YAML file store into an empty
database in one transaction; the source files remain untouched. The file
backend remains the service default. The single `compose.yaml` includes the
service and `postgres:18.7-alpine3.24`.

Follow-up service PR [#17](https://github.com/peerimeter/peerimeter-service/pull/17)
merged at `b192742bdb6f4b369740e490647dfe80810ac9c7`. It adds explicit
sidecar-only import support for stores missing `config.json`, detects the
legacy `config.json.registrations/` directory, rejects mistyped/ambiguous
paths, and updates import and backup documentation. `devbox.json` and its lock
pin PostgreSQL `18.6`; `.envrc` loads Devbox and the local `.env`, and provides
scripts to initialize, start and stop PostgreSQL and create the integration
database. Compose uses PostgreSQL 18.7 Alpine; Devbox uses the exact 18.6
package currently available from its package search.

Local validation on the PR head used `CGO_ENABLED=0`: `go test ./...`,
`go vet ./...`, and `go build ./...` passed. The PostgreSQL integration suite
passed against the local Devbox PostgreSQL 18.6 instance, including an
additional startup check with a socket directory containing spaces. PR #17
hosted `verify`, `action-lock`, `check`, and CodeRabbit checks passed. The
independent `/root/postgres_review` reviewer found no remaining blocker on the
final sidecar-path fix. This work does not complete Phase 3.

The shared plan/progress PR [#38](https://github.com/peerimeter/.github/pull/38)
merged, then CodeRabbit identified two stale registration-storage statements.
The corrected wording is in follow-up PR
[#39](https://github.com/peerimeter/.github/pull/39), which merged on 2026-11-18. A subsequent documentation audit corrected the workspace guidance pointer and refreshed this storage status in PR #40.

Supabase CLI is authenticated and sees existing `netguard-prod` and
`netguard-staging` projects; neither was used for tests. Supabase Free includes
two active free projects ([billing](https://supabase.com/docs/guides/platform/billing-on-supabase));
the attempted creation of `peerimeter-test` in the personal free org returned
`Resource has been removed`. The project was not created and no charge was
incurred. A separate Supabase-hosted integration run remains unverified; this
increment does not complete Phase 3.

### User-prioritized automatic discovery increment — started 2026-11-16

The requested scope combines managed node registration/peer exchange from
Phase 3 with direct UDP hole punching and primary-interface-only address
reporting from Phase 4. Relay/TURN remains out of scope. Current work branches
are `feat/agent-discovery` in `peerimeter-service` and `peerimeter-agent`, plus
`docs/agent-discovery-phase` here. The first service slice stores node documents
as independent mode-0600 YAML files and adds a versioned peer-list route; the
agent service API client can decode that peer-list response. Service unit tests
and vet pass with `CGO_ENABLED=0`; the agent service API package tests pass.

The user specified that the WireGuard address pool comes from a service network
resource created through the API. The service now has network `POST`/`GET` and
list routes for private IPv4 CIDRs, a node-registration route that allocates an
unused tunnel address atomically, and peer document listing. The agent model
accepts optional `network.cidr`; its API client can read network metadata and
register a node. A standard-library helper selects the interface carrying the
default route and chooses a peer LAN address only when the reported CIDRs
overlap. RFC1918 CIDR overlap alone does not prove that two nodes share a
reachable LAN; when an overlapping but unreachable LAN candidate is selected,
the agent currently has no automatic public-endpoint fallback.

The agent now has a foreground `join` command that generates/stores a protected
key, reports the selected underlay and an initial STUN mapping, registers the
node, builds its config from the service-allocated address and peer list, then
polls/reconciles peers every 15 seconds. It uses direct WireGuard handshakes
and keepalive only; there is no TURN/relay. Full agent and service unit checks
pass with `CGO_ENABLED=0`; Windows amd64 and macOS arm64 agent cross-builds
pass. Local Go is 1.27.3, while CI pins 1.27.4. Native tunnel/NAT integration
could not run in this Termux environment because it has no `sudo` or root
network privileges.

An independent diff review found and the implementation fixed unsafe path IDs
in node-file persistence and incomplete peer-list response validation. The
follow-up review confirmed those fixes; a direct YAML dependency issue was
corrected with `go mod tidy`. Regression tests cover invalid IDs, legacy
node-file migration, and malformed peer documents. The reviewed object was the
uncommitted working diff, so no reviewed commit SHA is recorded.

An independent review of service and agent code at the committed heads
`79593f91c0739a339beea8215eb96b57d25defac` and
`df9d8bba9aed113312a772e572715bc45e700f52` found no blocking issue. It confirmed
the config/registration storage separation, serialized non-overlapping CIDR
allocation, join key handling and best-effort direct-only traversal claims.
CodeRabbit on agent PR #51 then identified five additional correctness issues:
the refresh worker could race shutdown; a selected endpoint could conflict
with tunnel routes; generated config was written before complete validation;
CIDRs could extend beyond an RFC1918 block; and route-source matching used
subnet containment instead of the exact source address. These are fixed in
agent commit `444a95201b75ec99de8c6f946a98e096eec91b80`, with regression tests;
the current hosted checks and review are pending.
Remaining limitations are the service-wide reusable API token (no per-device
enrollment or revocation), stale registration cleanup (no `leave` API), and
public STUN mappings captured only at join time (no same-socket remapping while
WireGuard owns the port). The join-time STUN probe runs before WireGuard starts,
so it does not verify the mapping for the WireGuard socket; the advertised
mapping may be unusable. Same-socket validation in plan section 8 remains open.
A VPN default route may cause safe discovery failure.
Native LAN/NAT traversal and network-change recovery are still unverified, so
the overall Phase 3/4 milestone remains in progress and is not marked complete.

Local final gates passed: service `go mod tidy -diff`,
`CGO_ENABLED=0 go test ./...`, `go vet ./...`, `go build ./...`; the service
hosted `go test -race ./...` caught a nondeterministic map iteration assumption
in a test, fixed in the follow-up commit below and passed locally without race
instrumentation; agent
`CGO_ENABLED=0 make lint`, `make test`, `make build`, Windows amd64 and macOS
arm64 cross-builds after the five review fixes; and `git diff --check` in all three repositories. The
Termux host has Go 1.27.3; CI is pinned to 1.27.4. The service discovery PR
checks pass; agent hosted checks and CodeRabbit review for the corrected head
are running. The docs PR review requested the Phase 4 status and discovery
limitation clarifications; those were fixed and merged in docs PR #20.

Implementation commits: service
[`79593f9`](https://github.com/peerimeter/peerimeter-service/commit/79593f91c0739a339beea8215eb96b57d25defac),
agent code/review fixes
[`444a952`](https://github.com/peerimeter/peerimeter-agent/commit/444a95201b75ec99de8c6f946a98e096eec91b80),
agent documentation
[`290f56a`](https://github.com/peerimeter/peerimeter-agent/commit/290f56a3b0388597ce88f1bc021d6ca09a6f46ed),
and the initial tracker changes merged in
[`256faae`](https://github.com/peerimeter/.github/commit/256faae).

Created the independent public [`peerimeter-service`](https://github.com/peerimeter/peerimeter-service)
repository. Initial implementation commit `686f3f35aebce5f0eb3a5ab9b4ba024daeb81d2b`,
updated with the toolchain pin at `662c4c442a4b43b9889fbfe0e6850ebef9df6182`,
review fixes at `440c4b563451e825f91368b5c97eb98ee4b66ca2`, and config-ID
validation at `eb96f89fca362f3e48ee1f700af705593bb1c3b9`, merged in
[PR #1](https://github.com/peerimeter/peerimeter-service/pull/1) at
`0b68ed62453c92f6638e22c1c83855a345891d82`.
It adds a chi v5 API with versioned network/node JSON `GET`/`PUT`, a Base64URL
v1 join bundle, Bearer API-key authentication, serialized in-memory writes to
an atomically replaced mode-0600 JSON file, structured logs and graceful HTTP
shutdown. The static API key is intentionally the join bundle's
`enrollment_token`; it is reusable, global, and has no per-agent scope or expiry.
TLS must terminate at a trusted proxy. This does not satisfy one-time scoped
enrollment from the long-term plan.

PR #1's Dockerfile uses a multi-stage non-root image. Follow-up
[PR #2](https://github.com/peerimeter/peerimeter-service/pull/2) switches its
runtime stage to `scratch`, copies CA certificates and minimal passwd/group
files for `app` UID/GID 1000, and preserves the writable config directory. The
project owner confirmed this service image has not been deployed and no data
volume needs migration. PR #2 also adds main-branch SemVer releases from
Conventional Commits: it calculates against the exact event SHA, publishes
multi-platform `vX.Y.Z` and `X.Y.Z` GHCR tags only for an explicit major/minor/
patch bump, and recovers a missing GitHub Release without republishing a tag.
The first main run seeds `v0.0.0` at the repository's root commit. The workflow
uses `ietf-tools/semver-action@v1.12.0`, recorded with its immutable SHA in the
generated Actions lock. The first main run
[`43844562558`](https://github.com/peerimeter/peerimeter-service/actions/runs/43844562558)
passed all jobs, calculated `v0.1.0`, and pushed both image tags for amd64 and
arm64. Buildx reported manifest digest
`sha256:67890b5898c542cc6bd1cfc6315c5da798c0f339ec0c65a9ce62df4b72b293a2`.
The [GitHub Release](https://github.com/peerimeter/peerimeter-service/releases/tag/v0.1.0)
was created for the same main commit.

The service module declares `go 1.27`, while `.go-version` pins the exact
development/CI/container toolchain to Go 1.27.4. Local validation of PR #1 at
`eb96f89` used Go 1.27.3 on Linux ARM64 with `CGO_ENABLED=0`: tests, vet, build,
action-lock verification and `git diff --check` passed. Local race tests and
Docker builds were unavailable there; hosted PR run
[`43834468132`](https://github.com/peerimeter/peerimeter-service/actions/runs/43834468132)
passed Go 1.27.4 format, vet, race/tests, binary build, Docker build,
action-lock verification and aggregate `check`. CodeRabbit's Buildx and shutdown findings were fixed at
`440c4b5`. A later review found that empty node IDs could overwrite network
config and asked to document exact version tags; both were fixed at `eb96f89`,
along with disabling checkout credential persistence. PR #2 merged at
`b2fba5e0972938bdfa4a27a03c4b00c05240ad0a`; its required checks and Docker build
passed, and CodeRabbit withdrew the UID finding after the owner confirmed there
is no existing deployment or data volume. Service PR #3 records the repository
settings policy in its local AGENTS.md and merged at
`f82c3f2308fd467a4ef950da87c92e8d869c9453`. The service `main` branch matches
the agent's settings: strict
`check` and CodeRabbit requirements, resolved review conversations, linear
history, and no force-push or deletion. Repository auto-merge is enabled. PR #1
merged after its current CodeRabbit review passed. Phase 3 remains in progress;
durable agent enrollment/runtime sync, scoped credentials, PostgreSQL/MQTT,
host-file DNS and independent phase review remain outstanding.

Agent [PR #49](https://github.com/peerimeter/peerimeter-agent/pull/49), current
head `01f7959`, added Base64URL join-token validation and one-shot network/node
JSON config pull/push. At that point the join bundle's `enrollment_token` was
the service's shared static API key and granted access to all stored network/node configs.
Tokens are read from owner-protected files or can be passed directly with a
CLI-history/process-list warning; the agent does not persist them. PR #49 leaves
offline static WireGuard operation intact. It does not yet enroll devices,
apply the downloaded objects, reconcile managed runtime, or isolate credentials
per agent. CodeRabbit found that output temp files inherited broad Windows
directory ACLs. The fix creates them with a protected DACL and verifies the
open file before writing; its regression test runs natively on Windows. At the
current head Linux/Windows build tests, Linux/Windows WireGuard integration,
Linux/Windows packages and action-lock have passed. macOS jobs and CodeRabbit
review are pending. Local full tests, lint, build, and Windows/macOS
cross-builds passed with Go 1.27.3 and `CGO_ENABLED=0`; hosted CI pins 1.27.4.

Shared guidance and tracker changes are in
[`.github` PR #13](https://github.com/peerimeter/.github/pull/13), separate from
the service repository. PR #13 records the `go 1.27` module directive, exact
`.go-version` pin, and required generated Action lock/CI verification workflow.
PR #13 passed its required CodeRabbit status and auto-merged at
`76cde408f29631516ed16a64a9dfe1ea188181a9`; its review's earlier CI-pending
finding was corrected before the merge. Service PR #1 merged at
`0b68ed62453c92f6638e22c1c83855a345891d82`; PR #2 added the scratch runtime
and SemVer GHCR release workflow. Agent PR #49 contains the first service
config API client increment. The previously merged `feat/static-config-api`
service branch was deleted after confirming no open PR used it. Shared repo
settings guidance is in [`.github` PR #17](https://github.com/peerimeter/.github/pull/17)
and the local service AGENTS.md policy merged in PR #3. Auto-merge is enabled
at repo and PR level.

## Planned managed multi-network Join and connection controls — 2026-11-17

The project owner clarified the expected Phase 3 service-mode behavior. When
the installed agent service is running, `join` must register the new network
with that service through authenticated local IPC; the service then persists
the profile and automatically brings up that network's tunnel without starting
a competing agent process or interrupting other networks. A newly joined
network defaults to connected. Persist each network's requested connection
state so an explicitly disconnected network stays down after service restart.

Add network-scoped `connect --network <network-id>` and
`disconnect --network <network-id>` commands. Disconnect stops only the
selected tunnel while retaining membership, credentials, keys and desired
configuration; `connect` resumes it. `leave` remains distinct and removes the
managed profile, with server-side revocation dependent on API support. The
static `run --config` path remains single-profile and offline. These requirements
are captured in `additional-plan.md` A12 and `plan.md`'s managed CLI contract;
they are planned and are not current capabilities.

Agent PR [#64](https://github.com/peerimeter/peerimeter-agent/pull/64) is open
for the narrower UX change that makes foreground tunnel startup opt-in via
`join --run`. That PR does not implement joining through the installed service
or multi-network lifecycle control. Its required CI and CodeRabbit review were
still running at the time of this tracker update; auto-merge is enabled under
branch protection.

## Opt-in userspace WireGuard bind with STUN multiplex — 2026-12-02

Agent PR [#123](https://github.com/peerimeter/peerimeter-agent/pull/123) adds
an opt-in userspace WireGuard engine with a custom `conn.Bind` that shares its
active UDP socket between WireGuard packets and STUN mapping checks. The bind
matches STUN responses by transaction ID and server, consumes those responses,
and forwards other datagrams to WireGuard. `PEERIMETER_WG_ENGINE=auto` preserves
the previous backend defaults: Linux kernel WireGuard, Windows WireGuardNT,
macOS's existing userspace backend with `StdNetBind`, and Android's legacy
app-managed userspace backend. Explicit `userspace` enables the shared STUN
bind. Android requires `PEERIMETER_WG_BACKEND=android-vpn` and the updated
companion app.

The engine includes Linux TUN, macOS utun, Windows Wintun and Android
VpnService TUN-FD backends. The Windows package pins and verifies Wintun and
documents the one-time installer migration for existing installations.
Android's TUN-FD bridge was pushed to existing nix-on-droid PR #4 at
`5f87661f`; it is not a separate app PR. The app's Java build was unavailable
locally because no JDK was installed. Its first CodeRabbit review's two
START/descriptor lifecycle findings were fixed. A follow-up review ended with
a WebSocket error and returned no findings.

The agent implementation is commit `0f81838` on PR #123, merged at `363effd`
on 2026-12-02. Its service contract dependency is service PR
[#42](https://github.com/peerimeter/peerimeter-service/pull/42), merged at
`0076c68` from `ef29a11` (initial implementation `9272986`). PostgreSQL-backed
enrollment accepts and stores `wireguard_socket_stun` candidates, which remain
unverified and may be republished for offer freshness. Verified peer-health
observations separately update the effective peer endpoint; publishing a
candidate alone does not prove connectivity. Candidate registration returns
HTTP 503 with file-backed storage. Service PR #43 subsequently fixed
registration of active WireGuard STUN candidates and merged at `a976540`;
its required CI checks passed.

Validation for agent commit `0f81838`: the two local-fixture STUN integration
tests passed on Linux with `CGO_ENABLED=0`; full builds passed for Linux,
Android/arm64, Windows/amd64 and Darwin/arm64 with `CGO_ENABLED=0`; formatting,
Python syntax compilation and `git diff --check` passed. A named CI step runs
the shared-bind integration tests on the Linux, macOS and Windows native
matrix. The PR's Linux, macOS, Windows, and cross-compile CI jobs all passed.
Native results came from [workflow run 46847397112](https://github.com/peerimeter/peerimeter-agent/actions/runs/46847397112),
testing GitHub's merge commit `a14b8d7` for PR head `4563053` on 2026-12-02:

| Native job | Runner image | WireGuard backend exercised |
|---|---|---|
| Linux x64 | Ubuntu 24.04, `ubuntu24` image `20261129.29.1` | Two actual agents used explicit `PEERIMETER_WG_ENGINE=userspace` (wireguard-go); shared-bind integration passed. |
| macOS ARM64 | macOS 15, `macos15` image `20261123.0558.1` | Peer traffic lifecycle used the default utun/userspace backend; the explicit-userspace STUN listen-port probe passed. |
| Windows x64 | Windows 2022, `win22` image `20261123.376.1` | Peer traffic lifecycle used default WireGuardNT; the explicit userspace/Wintun STUN listen-port probe passed. |

The test starts an actual wireguard-go `Device` with an in-memory
netstack TUN and checks that STUN observes the configured ListenPort; a second
case checks STUN response demultiplexing and delivery of a non-STUN datagram.
Local race testing was unavailable because the host has no GCC/CGO compiler.
After service CI
identified an endpoint cooldown integration-test assertion that used a
different candidate endpoint, the test was corrected at `ef29a11` to retry an
unchanged candidate. Service PR #42's required CI checks passed before merge.

An independent read-only subagent review of agent commit `0f81838` found and
verified the fix for an initial ListenPort bug; its follow-up review found no
remaining blockers. The reviewer model was not surfaced by the collaboration
runtime. Hosted CI exchanged peer traffic through the explicit userspace
backend on Linux. On macOS and Windows, native userspace session startup and
the STUN listen-port probes passed, while peer-traffic lifecycle tests used
each platform's default backend; peer traffic through explicit userspace mode
remains unverified there. No live public STUN/NAT test or native Android
userspace tunnel runtime test has run, so those scenarios remain unverified;
this is not a platform-completion claim.

## Agent error and logging audit — issue #182 — 2026-12-29

The audit is implemented across agent PRs [#181](https://github.com/peerimeter/peerimeter-agent/pull/181),
[#199](https://github.com/peerimeter/peerimeter-agent/pull/199), and
[#200](https://github.com/peerimeter/peerimeter-agent/pull/200). PR #181 merged
at `8b43495863fe0dba0da067cf088f483ca6cc8da8` and covers items 4–6, 10, 14,
17, and 24. PR #199 merged at `5ddfed0ee067e4abed57fa6a814b99825fd4c70b`
and covers items 1–3. PR #200's reviewed head is
`fdc6619a5c2568970f6d22d451428f4fc6ec42f4`; it closes the remaining gaps in
items 7, 11, 19, and 21 and records the evidence for the other existing audit
coverage:

- 7: protected key read, write, close, replacement, and failed cleanup paths
  retain operation and resource diagnostics; failed cleanup is propagated.
- 8, 15, and 23: interface conflicts, ownership, rollback, endpoint
  reconciliation, and peer-health paths are covered by native platform and
  unit checks; no live mixed-OS/NAT topology is claimed.
- 9, 12, 18, 20, 22, 25, and 26: credential, browser authorization, update,
  background refresh, reload/rollback, maintenance tunnel, and managed-job
  recovery paths retain actionable errors and retry state, with unit and
  integration coverage.
- 11: HTTP 403 now has actionable network-access guidance; response bodies are
  not exposed. Authentication, missing route, rate limit, server, cancellation,
  timeout, and transport cases retain their existing safe handling.
- 13 and 27: native service lifecycle and shutdown cleanup paths retain
  actionable diagnostics; Linux, macOS, and Windows CI exercise their supported
  native behavior.
- 16: Android companion protocol and session fallback states have mocked
  coverage. Physical-device lifecycle behavior remains unverified.
- 19: remote and local-only leave cleanup is retryable; state-lock close,
  persisted ownership removal, directory cleanup, and platform lock-file
  preservation are covered.
- 21: unchanged daemon configuration warnings are logged once until their
  details change or the warning clears.
- 28: runtime lock ownership failures are covered on Unix and Windows. The
  WireGuardNT adapter close API returns no error, so adapter-removal failures
  cannot be reported or tested through that API and remain explicitly
  unverified.

CI run [52438002550](https://github.com/peerimeter/peerimeter-agent/actions/runs/52438002550)
passed its Linux, macOS, Windows, and cross-compile jobs on the reviewed PR head.
Those jobs include race-enabled unit tests and native lifecycle/integration
checks. Local `CGO_ENABLED=0 make lint` and `CGO_ENABLED=0 make build` also
passed; tests were left to CI. Gemini Hydrogen (Low) reviewed
`fdc6619a5c2568970f6d22d451428f4fc6ec42f4` read-only and found no actionable
defects. CodeRabbit's persisted-ownership finding was fixed at that head and
its review conversation was resolved. The audit makes no claim that STUN alone
guarantees NAT traversal or that the unverified Android and WireGuardNT
behaviors have native verification.
