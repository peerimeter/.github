# Peerimeter — Additional Implementation Requirements

> Read **both `plan.md` and this file** before implementing any phase. This file supplements `plan.md`; when this file provides a more specific requirement, follow it. Preserve all original non-goals: **no relay, no desktop UI**. Track actual implementation status in `docs/planning/progress.md` in the `.github` repository.

## Imported plans and implementation status (2026-12-02)

The four detailed plans and audit are consolidated into this file below. This
summary records current completion state. A completed code subtask does not
imply that its end-to-end acceptance criteria or parent phase are complete.

### Android endpoint recovery

The detailed requirements are consolidated under the corresponding heading
below.

- [x] The plan is incorporated here; its **implementation remains in
  progress**. PR #4 in `zerosuxx/nix-on-droid-app` now includes runtime peer
  endpoint reporting, but it is still open and requires merge/device
  verification.
- [ ] Keep Android recovery disabled until the app also advertises and supports
  live peer endpoint updates (`UPDATE_ENDPOINTS`).
- [ ] Add capability-gated `UPDATE_ENDPOINTS`, idempotent reconciliation and
  rollback behavior to the Android app protocol/backend.
- [ ] Report only fresh, authenticated, pair-scoped peer endpoint observations;
  a separate-socket STUN result remains an unverified candidate.
- [ ] Verify first-contact and recovery behavior on-device, including
  port-translating NAT, IPv4/IPv6 candidate selection, idle-peer health
  classification and tunnel continuity.
- [x] Recovery correctness constraints and the app/backend protocol boundary
  are documented, including the rule that STUN alone does not guarantee NAT
  traversal.

### Clean Code argument-count audit (F1)

The original inventory and audit method are consolidated under the
corresponding heading below.

- [x] Audit plan incorporated here.
- [x] **High (8+) and Medium (6–7) priority findings addressed** in the agent
  and service repositories, per the implementation update recorded on
  2026-12-02.
- [ ] Low priority findings (4–5 arguments) remain an optional follow-up; the
  audit's original counts are a baseline and should be refreshed before
  claiming the entire audit is complete.
- [ ] Refresh source locations and counts after the refactors; distinguish
  production functions from test helpers and idiomatic Go `context.Context`
  parameters.

### Dynamic endpoint health and recovery

The detailed design and acceptance criteria are consolidated under the
corresponding heading below.

- [x] The plan is incorporated here.
- [x] **Core health and recovery implementation exists** in the agent and
  service: peer health reporting, endpoint recovery offers, candidate refresh,
  bounded recovery attempts and peer-observed endpoint handling are present in
  the repositories.
- [ ] The feature remains **in progress** until the acceptance requirements
  for durable timeline/audit coverage and native/mixed-network NAT disruption
  verification are evidenced. Keep candidate, advertised and verified
  endpoints distinct; never infer reachability from STUN success.
- [ ] Complete Android-specific runtime endpoint update support through the
  separate Android recovery plan below.

### Nix-on-Droid WireGuard backend

The detailed integration plan and acceptance criteria are consolidated under
the corresponding heading below.

- [x] The plan is incorporated here.
- [x] **Agent backend selection and IPC client implemented** in
  [peerimeter-agent PR #115](https://github.com/peerimeter/peerimeter-agent/pull/115);
  agent CI passed on Linux, macOS and Windows.
- [ ] **App integration in progress.** PR #4 in
  [`zerosuxx/nix-on-droid-app`](https://github.com/zerosuxx/nix-on-droid-app/pull/4)
  implements the app-owned VPN service/controller and IPC, live WireGuard peer
  statistics/endpoints, session-bound tunnel ownership, and an agent userspace
  WireGuard TUN bridge. Its two latest Release build checks passed on
  2026-12-02. The PR is still open and targets `feat/local-dns-forwarder`;
  device-level VPN lifecycle verification remains outstanding.
- [ ] The #4 protocol does not yet provide capability-gated live
  `UPDATE_ENDPOINTS`, so Android recovery remains disabled. Its reported live
  endpoint state is useful input for recovery once endpoint mutation support
  is implemented.
- [ ] Verify the package-name environment marker in shell/launcher contexts,
  consent and tunnel lifecycle, status/WG/stop, active-VPN conflicts, and
  service-owned tunnel persistence on a physical device.
- [x] Preserve the single-active-Android-VPN constraint and fail-closed backend
  selection requirements in the consolidated requirements below.

### Cross-component deployment verification TODOs (2026-12-03)

- [ ] **Docker Compose:** smoke-test the service with both file and PostgreSQL
  storage; verify startup, readiness and the config API in each setup.
- [ ] **Browser session:** use a real browser to verify dashboard login with the
  service session cookie, session restore, authenticated API requests and
  logout.
- [ ] **Proxy/replica topology:** when deployed this way, verify auth/session
  behavior and health/readiness through the reverse proxy and across service
  replicas.

## A1. Configurable Linux WireGuard interface name

### Objective

For a Peerimeter network, the default **Linux** WireGuard interface name must derive from the network name as `pm-$networkName`. An operator must be able to override the local interface name during agent enrollment/initialization. This is a **device-local setting**, not a setting that renames the network or changes interfaces on other peers.

Examples (subject to Linux interface naming limits):

- Peerimeter network `production` -> Linux interface `pm-production`.
- Peerimeter network `dev` -> Linux interface `pm-dev`.
- An agent enrolled with `--interface wg-prod` -> that machine uses `wg-prod` for the network, regardless of other agents' interface names.

### Linux naming constraints — mandatory

Linux network interface names must be **at most 15 bytes** (not characters) and must not be empty or contain forbidden characters (notably `/`, `:`, whitespace); use a conservative ASCII-safe set for generated names. Never blindly concatenate an arbitrary user-supplied network name to `pm-` and pass it to the OS.

Keep the `pm-` build-time default in a single named constant (`ifname.DefaultPrefix`); calculate available slug bytes from its length. Existing persisted names remain authoritative.

Implement a single, deterministic function to derive the default name:

1. Use `pm-` + an ASCII-safe normalized version of the Peerimeter network display name.
2. When the full result would exceed 15 bytes, truncate the human-readable part and append a short **stable hash of the immutable network ID**, maintaining the 15-byte limit. This avoids collisions among long network names sharing a prefix.
3. If normalization yields no useful name, use a stable ID-derived fallback (e.g. `pm-<short-id>`).
4. Detect conflicts with an existing OS interface or with another locally managed Peerimeter network. Do not take over an unrelated interface; return a clear actionable error.
5. Validate explicitly supplied interface names against Linux's length and naming rules; reject invalid names with an actionable error rather than silently truncating or changing them.
6. Test names with hyphens, spaces, Unicode, punctuation, long common prefixes, duplicates, and empty/invalid input.

**Note:** `pm-$networkName` is the conceptual default. For names that do not fit Linux constraints, use the deterministic safe form above. Document the exact algorithm so names remain stable across restarts.

### Agent CLI and persistence

Support a Linux-specific override at enrollment:

```bash
# Default: derived from the server's network name
peerimeter-agent join --token <BASE64URL_JSON_BUNDLE>

# Explicit local interface name
peerimeter-agent join --token <BASE64URL_JSON_BUNDLE> --interface wg-prod
```

Implementation requirements:

- In **static mode**, resolve the interface name from the validated local JSON `network.id` and `network.name`. In **managed mode**, resolve it from the authoritative server-provided network ID and name; do not trust an arbitrary client-provided network label in online enrollment.
- Persist the **resolved local interface name** alongside the enrolled network's identity in the agent's protected local state. A restart or server config sync must not silently rename a functioning interface.
- Precedence during initial enrollment: explicit `--interface` > generated default. After enrollment, the persisted local selection wins over subsequent network display-name changes.
- The interface name must **not** be included in globally shared peer WireGuard configuration as a requirement for other peers; each Linux agent may choose its own local name.
- All WireGuard configuration, addresses, routes, health checks, status output, service startup, and cleanup must use the locally resolved interface name instead of hard-coded values.
- Support joining multiple Peerimeter networks on one machine without local interface naming collisions. If the CLI's enrollment token maps to more than one network, require an explicit network selection or otherwise avoid ambiguous interface creation.
- Avoid implicit renaming of an existing interface. A post-enrollment rename (if supported) must be a separate deliberate, safe operation with rollback; it is **not required** for the MVP.
- The flag is Linux-specific. On macOS/Windows, either reject it with a clear message or document platform-specific behavior; do not claim the requested Linux interface name maps directly to an `utun` device or Windows adapter.
- Do not print or persist enrollment secrets in plaintext logs.

Recommended agent configuration representation (illustrative):

```yaml
networks:
  <network-id>:
    interface_name: wg-prod
    interface_name_source: explicit # or generated
```

Use whichever protected local configuration format is already selected by `plan.md`; avoid adding YAML solely for this requirement.

### CLI UX

`peerimeter-agent status` and `peerimeter-agent wg show` should clearly identify the network and the actual local interface, for example:

```text
Network: production (network-id)
Interface: wg-prod
Status: connected
```

### Acceptance criteria

- [ ] On Linux, `production` defaults to `pm-production` when the name is valid and fits.
- [ ] `--interface wg-prod` creates/manages `wg-prod` instead of `pm-production`.
- [ ] Names exceeding 15 bytes are deterministically shortened with an ID-based suffix, remain unique for tested inputs, and stay stable across restarts.
- [ ] Invalid explicit names are rejected before any networking changes.
- [ ] Locally persisted interface choices survive agent/service restart and network display-name changes.
- [ ] Two locally enrolled networks cannot accidentally manage the same interface.
- [ ] All interface lifecycle and route operations honor the resolved local name.
- [ ] Unit tests pass (`go test ./...`); privileged Linux integration tests verify actual interface creation/cleanup with default and custom names.
- [ ] README documents defaults, overrides, OS-specific behavior, and limitations.

## A2. Codex progress tracking (`progress.md`)

Codex must maintain the shared tracker at `docs/planning/progress.md` in the `.github` repository. If it already exists, preserve and update it; **do not overwrite previous work logs**. Do not create a duplicate tracker in `peerimeter-agent`.

Minimum structure:

1. Project status and current active phase.
2. Checklist for every phase from `plan.md`, initially marked not started unless supported by actual repository evidence.
3. Completed tasks with short implementation notes and relevant file paths.
4. Tests executed with commands and actual results; do not claim success unless executed.
5. Known bugs, limitations, blockers, and next actions.
6. Important architectural decisions, including the interface naming algorithm and its persistence format.

Update `docs/planning/progress.md` after each coherent task and at the end of every Codex session. Keep the phase checklist in `plan.md` consistent if that file also contains progress markers, but treat the shared tracker as the primary running log. Do not erase historical test failures; record when they were resolved.

## A3. Development ordering

Implement interface-name resolution and persistence early, during the first Linux agent/WireGuard integration phase. It must be used by the real Linux networking adapter, not added afterward as a CLI-only flag with no effect.

Do not start relay, DERP, TURN, desktop apps, or mobile apps.


## A4. TOP PRIORITY — Offline, static-JSON cross-platform agent BEFORE the API

This section **overrides any Linux-first or server-first scheduling in `plan.md`**. The first functional milestone must support **Linux, macOS and Windows** using only locally supplied static JSON, with no central API server, MQTT broker, GitHub SSO or STUN server required. This is a fixed requirement, not an optional later optimization. No relay.

### Offline operating mode and CLI

```bash
peerimeter-agent validate-config --config ./peerimeter.static.json
peerimeter-agent run --config ./peerimeter.static.json
peerimeter-agent service install --config /absolute/path/peerimeter.static.json
peerimeter-agent service start
peerimeter-agent status
peerimeter-agent wg show
# Linux only: local override at initialization (also persist for future service use)
peerimeter-agent run --config ./peerimeter.static.json --interface wg-prod
```

- The agent must run continuously and manage a **real WireGuard tunnel** without communicating with any Peerimeter API.
- Static configs supply the exact remote peers and reachable endpoint addresses; offline mode cannot discover new public endpoints or distribute peer changes magically. WireGuard-native authenticated endpoint roaming may still work. Automatic cross-NAT rediscovery comes later, with the API/STUN phase.
- Do not make `join` a prerequisite to `run --config`; static and managed modes share the same WireGuard reconciliation engine but have different config providers.
- Support safe restarts and service installation for systemd (Linux), launchd (macOS), and Windows Service. Native OS adapter integration is mandatory, not simulated by Linux-specific commands.
- Explicitly document required privileges, WireGuard backend/install prerequisites and route/adapter behavior for each OS. Windows/macOS adapters must be implemented and tested on their actual OS; cross-compilation is only an early check.
- The CLI should show usable offline `status` and `wg show` views, using local daemon IPC or local WireGuard state, with no server dependencies.

### Static JSON schema (illustrative, versioned)

```json
{
  "version": 1,
  "mode": "static",
  "network": {"id": "network-home", "name": "home"},
  "interface": {
    "private_key_file": "/secure/path/to/wg.key",
    "address": ["10.80.0.10/32"],
    "listen_port": 51820,
    "name": "wg-prod"
  },
  "peers": [
    {
      "public_key": "<base64-WireGuard-public-key>",
      "allowed_ips": ["10.80.0.11/32"],
      "endpoint": "203.0.113.20:51820",
      "persistent_keepalive_seconds": 25
    }
  ]
}
```

- `interface.name` is **optional** and, if provided, is a Linux-only override; otherwise Linux generates the default `pm-$networkName` with the safe 15-byte algorithm from A1. `--interface` overrides `interface.name` at initial setup; a persisted choice wins on later restarts. Windows/macOS must not pretend an arbitrary Linux interface name is an OS adapter identifier; reject unsupported explicit names clearly.
- Treat the example address and public key placeholder as illustrative, **not a runnable credential**. Provide two valid generated/configurable fixtures and document creating keys on each platform.
- Use `private_key_file` rather than embedding a private key in general config; protect key files, never print secrets, and reject insecure or missing key-file permissions where the OS provides that check.
- Validate duplicates, malformed keys, overlapping/conflicting local addresses, endpoints, ports, network IDs, invalid CIDRs and routes **before** changing OS state. On failure, preserve the previously functional tunnel where possible.
- No outbound API, MQTT or STUN calls in static mode; outbound WireGuard UDP to explicit peer endpoints is expected.
- Static config may be intentionally updated by an operator and reapplied; it is not overwritten by server config.

### Cross-platform acceptance gates

- [x] `go test ./...` and build succeed on Linux, macOS and Windows CI runners.
- [x] Real WireGuard adapter can create tunnel, set IP, add peer, configure route and clean up on each OS.
- [x] At least two agents connect using only static JSON, confirmed with actual WireGuard handshake and traffic, no API server. Verified with two isolated Linux agents; macOS/Windows native agent links use an independent userspace WireGuard reference peer. Mixed-OS agent pairs remain explicitly unverified.
- [x] Continuous daemon/service startup, shutdown, restart and status work on all three OSes.
- [x] Linux generated/custom interface names and collisions are covered by tests.
- [x] Cross-OS scenarios (Linux <-> Windows, Linux <-> macOS, Windows <-> macOS, where available) are tested or explicitly left unverified rather than marked complete.
- [x] No use of server enrollment, MQTT or STUN in the static agent execution path.

## A5. Later managed enrollment: one Base64URL(JSON) join token, including API URL

When Phase 3 introduces server enrollment, **the user must not have to specify `--server` separately**. The server (and later browser dashboard) generates a portable join token that packages an absolute HTTPS API URL and an opaque, short-lived/one-time enrollment secret.

**Token wire format:** `base64url_no_padding(utf8(JSON))`, with strict schema validation and a version discriminator.

```json
{
  "version": 1,
  "api_url": "https://peerimeter.example.com",
  "enrollment_token": "<opaque-random-one-time-secret>"
}
```

```bash
peerimeter-agent join --token <BASE64URL_JSON_BUNDLE>
peerimeter-agent join --token-file /secure/path/join-token.txt
# Linux optional local name override:
peerimeter-agent join --token <BASE64URL_JSON_BUNDLE> --interface wg-prod
```

Implementation rules:

1. Decode Base64URL safely, enforce size limits, reject malformed JSON/unknown version, missing fields and extraneous/unsafe URL parts. Validate URL with `net/url`: HTTPS required by default; no embedded username/password, fragment, query, or unexpected schemes. Development-only HTTP must require a deliberate explicit opt-in; never silently downgrade.
2. **Base64 is encoding, not encryption or authentication.** The inner enrollment token is a secret. It must be cryptographically random, time-limited and redeemed at most once (atomic server-side consumption). Apply rate limiting, expiry and network scoping.
3. Never log, persist in progress files, echo in diagnostics, or expose the full bundle in API errors. Prefer `--token-file` or stdin support for automation because CLI arguments can appear in process listings and shell history. Explicitly document this risk for `--token`.
4. The server is authoritative for device/network membership and issues device credentials independently of WireGuard key material. Prefer locally generated keys and upload only public keys.
5. After successful redemption, persist the validated API URL, device credentials and network ID securely; discard the one-time bundle/secret. Keep startup/update behavior independent of the original enrollment token.
6. `join --token` automatically determines the control-plane address from the decoded bundle. Avoid requiring or silently accepting a separate `--server` in normal enrollment. Add test vectors for Base64URL decode, URL validation, expired/reused tokens and negative cases.
7. Clearly separate two meanings of token: the **encoded join bundle** (transport container) vs the **opaque enrollment credential** inside it. Neither is a WireGuard key.

Acceptance criteria:
- [ ] Server API/dashboard can issue a one-time enrollment credential and export the join bundle.
- [ ] `peerimeter-agent join --token <bundle>` needs no server argument and enrolls successfully.
- [ ] Wrong/expired/reused token is rejected and does not install a partially authorized network.
- [ ] Static `run --config` still works without connectivity to the server.
- [ ] Secret redaction, URL validation and CLI credential handling have tests.

## A14. Phase 6 — Browser OAuth enrollment and managed CLI credentials

### Objective

Allow an interactive user to join one or more networks without first obtaining
or pasting an enrollment token. Preserve the existing token-based flow for
automation and backward compatibility. When neither a token (flag, token file,
or stdin) nor an API URL is supplied, prompt for the API URL and start a
browser-based authorization flow. The resulting agent credential must be
individually identifiable and manageable from the dashboard.

### CLI entry and API URL resolution

Support an explicit `--api-url` flag for the interactive flow. Resolve inputs
in a documented order and never prompt for a token when token input is already
available:

1. If `--token`, `--token-file`, or token stdin is supplied, use the existing
   join-bundle flow; `--api-url` is unnecessary because the bundle contains it.
2. If no token input is supplied and `--api-url` is supplied, start browser
   authorization against that API.
3. If neither token input nor `--api-url` is supplied and stdin is a terminal,
   prompt for the API URL and start browser authorization.
4. If neither is supplied and stdin is not a terminal, fail with usage guidance
   instead of hanging on a prompt.

Validate the API URL with the same HTTPS-by-default rules as A5. Permit plain
HTTP only through the existing deliberate development opt-in. Avoid logging
credentials, authorization codes, callback URLs containing secrets, or token
responses.

### Browser authorization and callback

1. The CLI creates a cryptographically random, single-use `state` and PKCE
   verifier/challenge, then starts a loopback-only HTTP callback listener on an
   available ephemeral port. Bind only to loopback; reject requests from other
   hosts and validate `state` and the callback path before exchanging anything.
2. The CLI opens the system browser to the API's authorization endpoint, which
   redirects to the dashboard. If browser opening is unavailable, print the
   authorization URL for the user to open manually; this URL must not itself
   grant access.
3. The user signs in to the dashboard, selects one or more networks, reviews
   the requested CLI/device access, and explicitly approves it. The dashboard
   must enforce the signed-in user's existing network membership and role
   permissions; the CLI cannot request arbitrary network IDs or grant itself
   access.
4. On approval, the dashboard/API redirects a short-lived, single-use
   authorization code to the exact loopback callback URI registered for this
   CLI attempt. The CLI validates state, then exchanges the code with its PKCE
   verifier over HTTPS; the API returns the credential response to the CLI's
   HTTPS client, not through the browser redirect or loopback callback. Do not
   require copying a code or token in the normal flow. Codes must be scoped to the
   client, callback URI, selected networks and user, expire quickly, and be
   atomically redeemable once. Denial, timeout, malformed callbacks and browser
   cancellation must terminate cleanly and leave no partial enrollment.
5. After successful authorization, the service provisions/registers the device
   and all approved network memberships, either transactionally or with an
   explicit recoverable result that identifies partial failures. The CLI
   confirms which networks were accepted and managed. Apply the networks to
   the existing service when running, following A12's local IPC and isolation
   requirements.

Use OAuth Authorization Code with PKCE or an equivalent standard, reviewed
loopback authorization design. Do not put long-lived credentials in the
browser redirect, URL query, shell history, or process arguments. Bind the
callback to loopback only, use unpredictable state, enforce exact redirect URI
matching, rate-limit exchanges, and make codes short-lived and one-time. The
service remains authoritative for identity, authorization, membership and
device registration.

### Dedicated manageable CLI credential

The preferred outcome is a dedicated, revocable CLI/device credential rather
than reusing a user's dashboard session or a generic enrollment token:

- Issue a unique credential per CLI installation/device, scoped to the
  authorized device and approved network memberships, with an explicit name,
  creation/last-used timestamps and revocation status.
- Store the credential in the agent's protected local credential store; never
  store it in plaintext config, logs, status output, or the dashboard.
- Let the dashboard list CLI/device credentials and their networks, show
  non-secret metadata, and revoke an individual credential. Revocation must
  prevent future API authentication and stop or remove managed memberships in
  accordance with the product's documented policy; define behavior for cached
  offline tunnels explicitly.
- Support credential rotation/renewal without requiring the user to repeat
  dashboard login when the current credential is still valid. Keep device
  authentication separate from WireGuard private keys and dashboard sessions.
- A user may authorize one or multiple networks in one flow. If some network
  registrations fail, report each result and provide a safe retry path without
  duplicating successful registrations or leaving untracked credentials.

### Acceptance criteria

- [x] With no token input and no `--api-url`, an interactive terminal prompts
  for the API URL.
- [x] In non-interactive mode, `--api-url` starts browser authorization without
  waiting for token stdin; without `--api-url`, a missing token exits promptly
  with guidance. Agent PR #170 added a non-consuming stdin readiness probe and
  regression coverage; its hosted native checks passed.
- [x] `join --api-url <url>` starts the same flow without prompting for the URL.
  A missing URL scheme defaults to `https://`; explicit HTTP remains subject to
  the documented loopback and opt-in restrictions.
- [x] The browser opens to the dashboard, login and multi-network selection
  work, and approval completes through the local callback without manual code
  copying. The project owner confirmed the live browser-to-service-to-agent
  flow on 2026-12-08.
- [x] State, PKCE, loopback binding, callback validation, expiry, one-time code
  redemption, denial and cancellation are covered by tests and security review.
  The independent Phase 6 review on 2026-12-09 found no blocking issues.
- [x] One or multiple authorized networks are registered and managed by the
  running service without disrupting existing networks; partial failures are
  recoverable and accurately reported. The project owner confirmed the live
  flow; service/agent coverage and hosted checks passed.
- [x] A dedicated CLI/device credential is protected locally, visible as
  revocable metadata in the dashboard, and revocation blocks subsequent API
  authentication. Cached offline behavior was documented and verified during
  the project owner's acceptance on 2026-12-08.
- [x] Existing `join --token`, `--token-file`, and stdin flows remain supported
  and do not unexpectedly launch a browser or prompt for an API URL.
- [x] Native CLI, service and dashboard checks pass; cross-component browser
  authorization and callback behavior is verified end to end. Agent PR #170,
  service PR #62 and dashboard PRs #44–45 passed their hosted checks; the live
  end-to-end acceptance was performed by the project owner.

Phase 6 acceptance is covered by service PRs #54 and #62, dashboard PRs #44–45,
and agent PRs #147–148 and #170. The project owner performed the live
browser-to-service-to-agent acceptance on 2026-12-08. The independent review
outcome, exact revisions, findings and hosted CI evidence are in the
[Phase 6 progress record](progress.md#phase-6--browser-oauth-enrollment-and-managed-cli-credentials).

## A6. Revised execution order and Codex instructions

1. **Phase 0:** cross-platform project baseline, versioned static JSON model, functional offline config validation, CLI command/argument contracts, and testable lifecycle/adapter interfaces. Native build/unit/CLI validation and early backend feasibility checks belong here. Runtime-dependent CLI commands must explicitly report unavailable until Phase 1; operational tunnels and local status/`wg show` are not Phase 0 completion gates.
2. **Phase 1:** actual Linux, macOS and Windows static WireGuard agents and services (API-free), including operational `run --config`, local `status` and `wg show`, authenticated local IPC or real local WireGuard state, with native verification. This implements the runtime behind the Phase 0 CLI contracts.
3. **Phase 2:** inventory-aware agent self-update, including confirmation, SHA256SUMS verification, rollback/recovery and native platform tests.
4. **Phase 3:** central API, PostgreSQL, join bundles (`api_url` + `enrollment_token`), MQTT and online config provider, reusing static mode's reconciler.
5. **Phase 4:** STUN, direct NAT traversal, dynamic IP recovery/self-healing.
6. **Phase 5:** browser dashboard and GitHub SSO.
7. **Phase 6:** browser OAuth enrollment, multi-network consent, and dedicated
   manageable CLI/device credentials (A14).
8. **Phase 7.a:** dashboard-driven, version-pinned remote agent updates.
9. **Phase 7.b:** independent maintenance WireGuard access during agent
   self-update and recovery.
10. **Phase 8:** MQTT notifications and sync recovery.

[Additional TODOs](progress.md#additional-todos) include gateway support, cross-platform resilience, packaging and hardening.

**Codex must read `plan.md`, `additional-plan.md` and `docs/planning/progress.md` before coding; preserve and update the shared tracker after each coherent implementation task.** Reconcile any conflicting old wording (e.g. “Linux first”) in favor of A4–A6. Do not start server/dashboard work until Phase 1 cross-platform static-mode requirements have been implemented to the extent test infrastructure permits, with remaining native verification clearly recorded as blockers.


## A7. Mandatory repository separation (new requirement)

- Use **three distinct code repositories**, named `peerimeter-agent`, `peerimeter-service`, and `peerimeter-dashboard`; no shared monorepo or shared Go module.
- `peerimeter-agent` contains the Go CLI, always-on service, static JSON mode, real WireGuard lifecycle for Linux/macOS/Windows, networking/routing, STUN and reconnect. The agent must compile and run without the service repository or any API.
- `peerimeter-service` contains the central Go REST API, configuration storage, PostgreSQL, MQTT coordination, GitHub organization-team SSO, and management of external-client gateways. No browser frontend, desktop application, or relay.
- `peerimeter-dashboard` contains the browser-only React/TypeScript UI. Its initial sign-in uses the existing service API key; it can be served separately with service CORS restricted to exact trusted origins or behind a same-origin reverse proxy. No desktop app and no relay.
- **Build and verify the offline agent in `peerimeter-agent` before starting the implementation in `peerimeter-service`.**
- Implement the API-key dashboard after the service exposes the required network, peer and join-bundle endpoints.
- Use versioned, documented HTTP/JSON and MQTT contracts at the repository boundary; the service is the schema owner, while the agent pins compatible contracts/releases. Avoid long-term relative Go module replacements, importing another repository's `internal` packages, or duplicating business logic across repositories.
- Keep builds, CI, testing, commits, tags and releases independent; record progress for **each code repo** in `docs/planning/progress.md`.
- A local workspace may contain the code repositories and shared planning repository; the workspace parent is not a Git repository.
- `pm-` is the Linux default interface prefix everywhere. Use this prefix consistently in documentation, defaults, examples, and tests.

## A8. Mandatory native cross-platform GitHub Actions tests (P0/P1)

GitHub Actions is required **from Phase 0**, within `peerimeter-agent` (not in a monorepo). The current agent implementation consolidates routine validation, native integration and release packaging in `pipeline.yml`; keep mixed-topology E2E separate:

1. `.github/workflows/pipeline.yml`: on pull requests, pushes to `main` and manual dispatch, run native `test` and privileged `integration` jobs on `ubuntu-24.04`, `macos-15`, and `windows-2022` with `fail-fast: false`; also build packages and run native installer tests. The aggregate `check` job must fail if any PR gate is unsuccessful. Successful cross-compilation alone does not pass the native gate.
2. `.github/workflows/connectivity-e2e.yml`: manual E2E entry point for Linux network-namespace NAT/IP-change simulation and reachable cross-OS WireGuard connectivity. Until the topology exists, report a visible blocked result; do not claim this placeholder as a connectivity pass. Jobs on separate OS runner VMs are not automatically in one LAN; arrange a reachable test peer or test network. No application relay.

**Acceptance evidence per OS:** runner/image, backend prerequisites, tested commit SHA, native interface creation, successful authenticated handshake, bidirectional tunnel traffic, agent restart/teardown, test log, and status. Test-status vocabulary: `passed`, `failed`, `blocked`, or `not run`. Never silently skip required checks, and never report `passed` for an unverified OS. If GitHub-hosted macOS or Windows cannot run a native WG tunnel, record the limitation and use a self-hosted runner; don't loosen the acceptance criteria.

Secure CI: use temporary WireGuard keys, least-privilege GitHub token permissions, bounded timeouts and teardown; keep secrets out of logs/artifacts. Do not expose a privileged private test network to untrusted pull requests. `peerimeter-service` later receives its own independent API/web GitHub Actions workflows.

**Update `docs/planning/progress.md` after each CI run and milestone with the per-platform matrix and links to results; keep Phase 0 focused on the offline agent rather than building an API to make CI pass.**

## A9. Mandatory phase-end independent review

Before closing the ongoing Phase 1 or any later phase, run a separate review
agent against the phase contract, final implementation and actual test evidence.
The reviewer must not be the author of the reviewed changes. It may use a different
model if available; report the actual reviewer/model and reviewed code SHA.
Resolve blocking findings, rerun affected tests and obtain follow-up verification.
Record findings, fixes, evidence, deferred non-blocking items and the final review
outcome in `docs/planning/progress.md`. Independent review supplements native tests and never
substitutes for real tunnel/traffic verification. A phase with open correctness,
security or acceptance blockers remains in progress.

## A10. Phase 1: standalone STUN command

Add a Cobra `stun` command based on the requested [netguard-client example](https://github.com/zer0go/netguard-client/blob/develop/cmd/stun.go), refactored to Peerimeter conventions. Accept an optional UDP port: use that exact available port when supplied, otherwise bind port 0 and report the OS-assigned port. Return the observed mapped address/port and the local port in structured output; reject invalid ports and close sockets on every exit path. Verify both modes natively on all three OSes. STUN mapping is diagnostic groundwork and must not be presented as successful peer connectivity or automatic NAT recovery.

## A11. Phase 1: refactored wgshow-style peer listing

Use [the requested wgshow example](https://github.com/zer0go/wgctrl-go/blob/47ad6fc7d7a95296fe893b49c1d4584b4eb6ac40/cmd/wgshow/main.go)
as the reference for human-readable WireGuard device/peer presentation. The
reviewed file revision is `47ad6fc7d7a95296fe893b49c1d4584b4eb6ac40` (MIT-licensed).
Refactor the relevant formatting into testable agent code; do not embed the
example main/flag/log.Fatal structure or introduce a second CLI parser.

- CLI implementation update (reviewed 2026-11-14): `wg show` provides the
  traditional wgshow-style human-readable peer listing, and bare `wg` defaults
  to the same view. Both accept `--json` and return the stable public peer
  array. `status` renders the agent/interface state and peer summary; there is
  no separate `peers` CLI command. Keep the Cobra command in its own source file
  and separate state acquisition, formatting, color policy and I/O.
- Read actual authorized local agent/backend snapshots on Linux, macOS and
  Windows. Do not bypass daemon ownership by opening a competing WireGuard
  manager or assume direct wgctrl access works identically on every platform.
- Display the selected network/interface, public peer identity, endpoint,
  AllowedIPs, latest handshake age, received/sent bytes and persistent keepalive.
  Private/preshared keys must never enter the renderer or diagnostic output.
- Refactor unsafe assumptions: absent endpoints, never-handshaken/future-clock
  timestamps, zero/disabled keepalive, empty peer lists, large byte counters and
  singular/plural durations must render clearly without panic or fabricated
  connectivity. Honor NO_COLOR, redirected output and explicit color controls.
- Preserve applicable copyright/license attribution when adapting code. Add
  focused renderer tests, plain/color/JSON CLI tests and native integration
  assertions against real backend state. Automation must opt into `wg --json`
  or `wg show --json` when parsing peer data. Completion requires implementation,
  native verification and independent review; see `docs/planning/progress.md` for evidence.


## A12. Phase 3 — Multiple networks in one agent service

The agent now runs multiple managed networks in one installed service.
Agent PRs [#102](https://github.com/peerimeter/peerimeter-agent/pull/102) and
[#135](https://github.com/peerimeter/peerimeter-agent/pull/135) cover concurrent
runtimes and dynamic join, connect/disconnect and leave. The requirements below
describe the full scope. Remaining acceptance is tracked in
[Additional TODOs](progress.md#additional-todos).

- When the installed service is running, `join` must enroll and register the new
  network with that service over authenticated local IPC. The service must
  persist the network as a separate managed profile and automatically bring up
  its tunnel, without starting a second agent process or interrupting existing
  networks. A successful CLI `join` in service mode therefore means the
  service has accepted the new profile and is managing its connection; it must
  not run the tunnel in the CLI process.
- Provide `connect --network <network-id>` and
  `disconnect --network <network-id>` to bring only the selected network's
  tunnel up or down. `disconnect` is a temporary connection-state change: it
  preserves enrollment, keys, credentials and desired configuration, and the
  network remains listed as managed. `connect` resumes that network. Neither
  command may stop or restart other networks or the whole service. `leave`
  remains the separate operation for removing local managed state and, when
  supported by the API, revoking server-side membership.
- Persist the requested connected/disconnected state across service restarts.
  Newly joined networks default to connected; a previously disconnected
  network must remain disconnected after reboot until explicitly connected.

- Persist separate protected network identities, WireGuard keys, enrollment/device
  credentials, desired configurations and revisions. Define device versus network
  credential scope explicitly; never accidentally reuse one network's credentials.
- Give each network independent interface ownership, listen-port allocation,
  reconciliation, API/MQTT subscriptions, cached offline operation and failure state.
- `sync` refreshes each selected node's registration and endpoint information,
  fetches the peer list for that network, and applies it to its running
  configuration. By default it processes all joined networks. Use
  `--network-id <network-id>` to select one. The service-side configuration API
  remains available separately.
- Expose `peerimeter-agent networks` as an overview of every managed network. In
  managed mode, `status`, `wg show` and `diagnose` accept
  `--network <network-id>` and require it when the target is ambiguous. `sync`
  uses its implemented `--network-id <network-id>` flag.
  `connect --network <network-id>`, `disconnect --network <network-id>`,
  `reconnect <peer-id> --network <network-id>` and
  `leave --network <network-id>` always require an explicit selection.
  `disconnect` stops only the selected tunnel while retaining its managed
  profile; `leave` removes that profile. `service stop` remains service-wide.
  Ambiguous mutations must fail clearly.
- Keep `wg` as an alias for `wg show`; `wg [show] --json` returns the stable
  public peer data. Static
  `run --config` remains profile-scoped and independent of managed network
  selection.
- Joining, connecting, disconnecting, updating, leaving or recovering one network must not restart,
  delete or overwrite another network's interface, routes, credentials or DNS entries.
- Acceptance: at least two networks managed simultaneously by one service on every
  supported OS; verify join to a running service automatically connects the new
  network, independent traffic, connect/disconnect persistence, leave, update,
  restart, offline cache, one-network failure isolation, conflict rejection and
  complete owned-resource cleanup.
- Validate interface names, listen ports, overlapping routes/AllowedIPs and generated
  hostnames across networks before applying changes; reject unsupported conflicts.
- Distinguish network-scoped disconnect/leave from service-wide stop and full
  uninstall. Uninstall must enumerate all owned networks and preserve unrelated
  resources.
- Acceptance: at least two networks managed simultaneously by one service on every
  supported OS; verify independent traffic, join/leave, update, restart, offline cache,
  one-network failure isolation, conflict rejection and complete owned-resource cleanup.

## A13. Designated breaking minor-release compatibility cleanup

Prepare a dedicated breaking minor release that removes migration and
backward-compatibility code retained only for older Peerimeter releases. Peerimeter
is still in `0.y.z`, so a breaking change increments the minor version (for example,
`v0.14.0` to `v0.15.0`), rather than moving to `v1.0.0`. The GitHub release
description must prominently state **Breaking changes included** and explain the
removed compatibility paths and required operator action. Keep the cleanup in its
designated breaking minor release. The Windows `pma.exe`
inventory and self-update compatibility marked for the next breaking release in
`peerimeter-agent` are current examples.

The `v0.39.0` agent release already removed older installation inventories and
markers, self-update transaction filenames, the `pma.exe` alias, and local
`network.json` state. This follow-up cleanup targets `peerimeter-agent v0.40.0`
from `v0.39.0` and `peerimeter-service v0.15.0` from `v0.14.1`. The agent also
retires the combined Unix service layout migration. Upgrade by stopping the
agent, backing up operator configuration and managed credentials/state,
uninstalling with `v0.39.0`, installing `v0.40.0`, then restoring only
current-format state with restrictive permissions. Exclude the old state's
`.profile` marker; the new registration creates a marker for the new install. The service retires
file-store imports into PostgreSQL, embedded node/registration readers from the
JSON index, and the old registration sidecar-directory reader. Keep the file backend for existing file data, or export and import it
manually before changing backends. PostgreSQL's forward schema migrations remain
supported. No obsolete compatibility fallback was found in the dashboard during
this inventory.

- Before implementation, inventory obsolete compatibility readers, one-time data
  migrations, legacy filenames/formats, fallback behavior and release-cleanup markers
  across `peerimeter-agent`, `peerimeter-service` and `peerimeter-dashboard`. Record
  each item and the release/version range it supports.
- Confirm the target minor version and the end of support for the older formats or
  releases. Remove only code whose compatibility window has ended; retain current
  formats, current APIs and required fresh-install behavior.
- Keep canonical forward database/schema migrations needed to create or upgrade a
  supported installation. Remove only obsolete compatibility/import paths after
  their input formats are explicitly retired. Preserve existing user data.
- Make separate reviewable PRs in each owning repository, with CI covering clean
  installs, current upgrades, and the removal of obsolete fallback paths. Update
  user and operator documentation to state the new minimum supported version and
  any required upgrade path.
- Acceptance: every inventoried item has a resolution, no in-scope obsolete
  compatibility shim remains, supported upgrade paths pass CI, and independent
  review confirms no active data or API migration was removed accidentally.


## Consolidated detailed plans

The following sections preserve the full plan and audit content in this file. Their heading levels are indented one level to keep them subordinate to this consolidated section.


## Android (Nix-on-Droid) Endpoint Recovery Plan

### Goal

Enable endpoint recovery (`daemon`-side STUN candidate refresh, coordinated UDP hole punching, and startup revalidation) on the Termux / Nix-on-Droid `android-vpn` backend without stopping and restarting the active `VpnService` tunnel.

### Current Limitation

- The WireGuard control implementation in the open [`nix-on-droid-app` PR #4](https://github.com/zerosuxx/nix-on-droid-app/pull/4) communicates over the abstract Unix socket (`\x00peerimeter-vpn-v1`) using `PING`, `START`, `STATUS`, `WG`, and `STOP`. Its current head includes live peer endpoint reporting in status, but it does not yet support live peer endpoint updates (`UPDATE_ENDPOINTS`) or capability signaling for that operation. PR #4's latest Release builds passed on 2026-12-02; the PR is not merged and physical-device verification remains outstanding.
- `androidVPNSession.Reconcile` (`internal/platform/backend_androidvpn.go`) rejects all configuration and endpoint changes (`"Android VPN configuration changes require stopping and restarting the tunnel"`) because the app does not yet support live peer endpoint updates on a running tunnel.
- As a result, `internal/cli/daemon.go` disables recovery (`canRecover := !platform.IsAndroidVPN(app.backend)`), leaving only passive `peerHealthTracker` observation and `PUT .../peer-health` reporting active on Android while `Recover` resolves to `unsupported`.
- `refreshCandidate` currently probes from an ephemeral UDP socket (`ProbeContext(..., 0, ...)`). That socket may receive a different NAT mapping from the WireGuard socket. `registerManagedEndpoint` can preserve an explicitly supplied `WireGuardEndpoint`, but an ephemeral STUN result cannot establish the WireGuard socket's external port.
- This plan's original baseline omitted runtime peer endpoints from health reports. The agent and service now report and consume fresh peer-observed endpoints for the specific authenticated peer pair; stale or unhealthy reports are excluded. The Android app's open PR #4 also returns live runtime peer endpoints in status, but it does not yet support changing those endpoints live.

### Correctness Requirements Before Enabling Recovery

#### Idle peers with no verified handshake

When an endpoint has never completed a handshake, any increase in `SentBytes` without an increase in `ReceivedBytes` is evidence of unanswered outbound traffic, including small handshake retries and keepalives below the general idle-traffic allowance. After `trafficGrace()` elapses, report `degraded` with `unanswered_outbound_traffic`. Once a handshake verifies the endpoint, retain the existing higher traffic threshold so ordinary idle protocol traffic does not cause false degradation.

#### Port-translating NAT and STUN source socket

- Prefer a peer-observed endpoint for an existing, recently authenticated path: the reporting node can report the live endpoint it sees for that peer, and the service can use it in recovery offers between that same pair. WireGuard updates peer endpoints from authenticated traffic, which exposes the NAT's translated source address to the receiver.
- Keep peer observations pair-scoped. Do not treat one peer's observed mapping as a global candidate for every remote, since endpoint-dependent NAT can produce different mappings per destination. Require a fresh report, current registered public keys for both nodes, a healthy path, and a recent verified handshake.
- The candidate's `WireGuardEndpoint` port must come from a trustworthy observation. `registerManagedEndpoint` must preserve an explicitly supplied `WireGuardEndpoint`; when it is absent, an existing prior-port value is only a last-known fallback for a separate ephemeral STUN probe, not a verified current mapping. Do not mark or present it as newly observed.
- Do not probe by binding a second socket to the active WireGuard `ListenPort`: the port is already owned, and socket reuse would not ensure that the STUN response is delivered to the probe. Do not silently stop and restart the active VPN tunnel to free the port.
- Peer observation can restore an existing path when at least one peer can complete an authenticated exchange. A first-contact path with no reachable observer still needs active-socket probing or another independently verified discovery mechanism; a separate ephemeral STUN socket is not sufficient under port-translating NAT.
- Prefer IPv4 STUN destinations for hostnames, with IPv6 fallback. An IPv6-capable device must still be able to publish an IPv4 candidate for IPv4-only peers. IPv6 literal STUN server addresses should use IPv6.
- STUN only observes a UDP mapping; it does not guarantee traversal through endpoint-dependent NAT, CGNAT, or firewalls.

### Implementation Steps

#### 1. Extend the Nix-on-Droid App IPC Protocol (`peerimeter-vpn`)
- Add a new operation to the abstract socket protocol (e.g., `UPDATE_ENDPOINTS`, with version/capability signaling):
  - Input: `network_id`, `session_id`, and a list of `{public_key, endpoint}` updates.
  - Behavior: update only the specified peer endpoint(s) on the live WireGuard backend without restarting `VpnService` or the tun interface, and optionally trigger an immediate handshake/keepalive attempt.
  - Backward compatibility: return a clear `unsupported` error code on older app versions, and require supporting app versions to expose `capabilities: ["update_endpoints"]` in the `STATUS` response so `daemon` can detect support reliably.
- For first-contact peers without an authenticated peer observation, an app-side active-socket STUN capability remains a possible fallback. It must report the mapping for the WireGuard socket itself and preserve the running `VpnService`; probing a new ephemeral socket is not sufficient. Advertise this capability separately if implemented.
- Include each peer's live WireGuard endpoint in `STATUS` snapshots after roaming. Do not report the configured endpoint as a fresh observation when the runtime endpoint is unavailable.

#### 2. Update the `peerimeter-agent` Backend (`internal/platform/backend_androidvpn.go`)
- In `androidVPNSession.Reconcile`:
  - When `desired` differs from `session.desired` **only** in peer `Endpoint` fields (network, interface, private key, addresses, and `AllowedIPs` remain unchanged), invoke `UPDATE_ENDPOINTS` instead of returning an error.
  - On success, update the endpoints in `session.desired`; on failure or timeout (where the app may have applied the new endpoint even though the response was lost), do not assume `session.desired` still matches the live tunnel—have `Reconcile` send `UPDATE_ENDPOINTS` idempotently (or reconcile against the live `STATUS` snapshot) so `Recover` rollback reliably restores the previous endpoint.
  - Non-endpoint configuration changes should continue to return `"Android VPN configuration changes require stopping and restarting the tunnel"` (or trigger a controlled restart).

#### 3. Enable Recovery in `daemon` (`internal/cli/daemon.go`, `internal/agent/endpoint_recovery.go`)
- Replace the unconditional `canRecover := !platform.IsAndroidVPN(app.backend)` check with capability-based detection:
  - During `bootstrap` / `STATUS`, check whether the running app advertises `UPDATE_ENDPOINTS` support; if not, keep `canRecover = false` (safe fallback to the current `unsupported` audit behavior).
  - When supported, enable `revalidatePrevious`, `refreshCandidate`, and `runner.Recover`.
- Keep `refreshCandidate`'s separate-socket STUN result distinct from a WireGuard endpoint. Use a fresh peer observation for the specific recovery pair when available; under port-translating NAT, ephemeral STUN cannot discover the active WireGuard socket's mapped port.
- Verify that `sendRecoveryProbe` (in-tunnel UDP probe to `recoveryProbePort`) traverses the tun interface under Android `VpnService` and triggers a WireGuard handshake (or rely on `PersistentKeepalive` / `UPDATE_ENDPOINTS` to initiate it).
- Add `observed_endpoint` to peer-health paths. Populate it only when authenticated traffic established that exact live WireGuard path after the last configured endpoint change, and the handshake remains recent. If the endpoint changes before a new authenticated packet verifies it, omit the observation. This keeps the report tied to the actual WireGuard path rather than an unrelated STUN mapping or an older endpoint.
- In recovery offers, let a node use only its own fresh observation of the remote peer's endpoint. Validate that both registered keys still match, the path is healthy, and the observation is recent. Keep the report pair-scoped; do not rewrite the remote node's global registration candidate based on one observer.
- The service stores only the latest report per reporting node. A newer degraded report replaces the prior healthy report, so its endpoint observation is not used for recovery; recovery falls back to the registered candidate or omits the peer endpoint until a fresh healthy report arrives.

#### 4. Testing and Validation
- **Agent unit/IPC tests** (`internal/platform/backend_androidvpn_linux_test.go`):
  - Test the `UPDATE_ENDPOINTS` success path, failure/`unsupported` handling, and the 65,536-byte message size limit using the mocked abstract socket server.
- **Physical device verification (Nix-on-Droid)**:
  - Verify across Wi-Fi <-> cellular transitions that `daemon` detects underlay/health changes, refreshes the STUN candidate, updates the peer endpoint live in the app without dropping the VPN, and restores `healthy` connectivity.
  - Under port-translating NAT, compare the reported candidate port with the mapping observed from the active WireGuard socket; verify that an ephemeral STUN socket is never presented as the WireGuard port.
  - Reboot one side under an endpoint-independent port-translating NAT. Verify that an outbound authenticated recovery exchange lets the receiving peer observe the new public IP:port, that it reports `observed_endpoint`, and that the service delivers that endpoint only to the reporting peer as a fresh recovery offer.
  - Verify IPv4 candidate discovery on a dual-stack device and IPv6 server fallback when IPv4 STUN is unavailable.
  - Verify low-rate unanswered handshake retries move a never-verified endpoint to `degraded` after its configured grace period, while idle traffic on a recently verified path remains healthy or unknown as specified.

Android recovery must remain disabled until the app advertises live endpoint updates and exposes runtime peer endpoints in `STATUS`. Peer-observed discovery can handle existing reachable peer pairs without active-socket STUN; first contact still needs an independent discovery path. Successful IPC unit tests alone do not prove NAT behavior or tunnel continuity.


## Clean Code Argument Count Audit (F1: >3 Arguments)

Audit of functions and methods with more than 3 parameters across the Peerimeter codebase, categorized by priority and separated into production code and test helpers.

### Methodology & Criteria

- **Rule:** Clean Code **F1 (Too Many Arguments)** — functions and methods should ideally have 0–3 parameters.
- **Scope:**
  - `peerimeter-agent` (Go + Python scripts; Python scripts had 0 findings)
  - `peerimeter-service` (Go)
  - `peerimeter-dashboard` (TypeScript/TSX; destructured React `props` objects count as 1 parameter)
- **Priority Tiers:**
  - **High:** `8+` parameters
  - **Medium:** `6–7` parameters
  - **Low:** `4–5` parameters
- **Go `context.Context` note:** Functions marked with `[ctx]` accept `context.Context` as their first parameter, which is idiomatic in Go.

### Summary (Production Code)

| Repository | High (8+) | Medium (6–7) | Low (4–5) | Total |
| --- | ---: | ---: | ---: | ---: |
| `peerimeter-agent` | 8 | 14 | 78 | **100** |
| `peerimeter-service` | 0 | 3 | 13 | **16** |
| `peerimeter-dashboard` | 0 | 0 | 3 | **3** |
| **Total** | **8** | **17** | **94** | **119** |

Separate **Test Helpers** total: **10** (`peerimeter-agent`: 9, `peerimeter-service`: 1, `peerimeter-dashboard`: 0).

### High Priority (8+ arguments)

Strong candidates for parameter objects (`Options` / `Params` / `Deps` structs) or responsibility splitting.

#### `peerimeter-agent` (8)

| Args | Symbol | Location | Signature |
| ---: | --- | --- | --- |
| 13 `[ctx]` | `staticCommandWithBackground` | `internal/cli/static.go:43` | `(ctx context.Context, commandName, path, override string, layout paths.Layout, operator string, out io.Writer, backend platform.Backend, remoteReload func(...), refresh time.Duration, disableHosts bool, hostsFilePath string, background func(...))` |
| 11 `[ctx]` | `runManagedConfigs` | `internal/cli/multi_network.go:132` | `(ctx context.Context, commandName, override, operator string, layout paths.Layout, configs []managedConfig, out io.Writer, backend platform.Backend, disableHosts bool, hostsFilePath string, background func(...))` |
| 10 `[ctx]` | `staticCommandWithRefresh` | `internal/cli/static.go:39` | `(ctx context.Context, commandName, path, override string, layout paths.Layout, operator string, out io.Writer, backend platform.Backend, remoteReload func(...), refresh time.Duration)` |
| 9 `[ctx]` | `runDaemonNetwork` | `internal/cli/daemon_recovery.go:47` | `(ctx context.Context, runner agent.RecoveryRuntime, base paths.Layout, options paths.Options, networkID string, preferSudoState bool, interval time.Duration, canRecover, debug bool)` |
| 9 | `executeUnixRemoval` | `internal/uninstall/uninstall.go:882` | `(plan removalPlan, inv installstate.Inventory, purge bool, purgeContents map[string][]string, lock, updateLock io.Closer, updateLockHeld *bool, remove trackedFileRemover, out io.Writer)` |
| 8 `[ctx]` | `selfUpdateAt` | `internal/cli/self_update.go:165` | `(ctx context.Context, out io.Writer, jsonOutput bool, installDir, currentVersion, goos, goarch string, deps selfUpdateDeps)` |
| 8 `[ctx]` | `staticCommand` | `internal/cli/static.go:35` | `(ctx context.Context, commandName, path, override string, layout paths.Layout, operator string, out io.Writer, backend platform.Backend)` |
| 8 `[ctx]` | `registerManagedEndpoint` | `internal/cli/sync_registration.go:43` | `(ctx context.Context, client *serviceapi.Client, networkID, nodeID, publicKey string, underlay discovery.Underlay, desired config.Config, candidate *serviceapi.EndpointCandidate)` |

### Medium Priority (6–7 arguments)

Good candidates for grouping related parameters into cohesive structs.

#### `peerimeter-agent` (14)

| Args | Symbol | Location | Signature |
| ---: | --- | --- | --- |
| 7 `[ctx]` | `checkForUpgradeAt` | `internal/cli/check_update.go:40` | `(parent context.Context, out io.Writer, color string, reportCurrent, jsonOutput bool, endpoint string, client *http.Client)` |
| 7 `[ctx]` | `selfUpdate` | `internal/cli/self_update.go:113` | `(ctx context.Context, out, promptOut io.Writer, in io.Reader, jsonOutput, yes bool, colorMode string)` |
| 7 `[ctx]` | `verifyAndCommitUpdatedInstallation` | `internal/cli/self_update.go:294` | `(ctx context.Context, installDir, goos, tag string, applied appliedUpdate, managedService *installstate.Profile, deps selfUpdateDeps)` |
| 7 | `rollbackInstalledUpdate` | `internal/cli/self_update.go:699` | `(progress *selfUpdateProgress, dir string, rollback func(...), p installstate.Profile, cause error, manage updateServiceManager, wait updateServiceWaiter)` |
| 7 `[ctx]` | `reportSyncAudit` | `internal/cli/sync.go:260` | `(ctx context.Context, client *serviceapi.Client, networkID, nodeID, syncID, kind, result string)` |
| 7 `[ctx]` | `refreshManagedRegistration` | `internal/cli/sync_registration.go:15` | `(ctx context.Context, client *serviceapi.Client, networkID, nodeID, publicKey string, underlay discovery.Underlay, desired config.Config)` |
| 6 `[ctx]` | `syncActiveDaemonNetwork` | `internal/cli/daemon.go:108` | `(ctx context.Context, layout paths.Layout, options paths.Options, activeNetworkID string, preferSudoState, debug bool)` |
| 6 `[ctx]` | `refreshManagedPeers` | `internal/cli/join.go:84` | `(ctx context.Context, client *serviceapi.Client, networkID, nodeID string, underlay []string, desired config.Config)` |
| 6 `[ctx]` | `executeWithEnvironment` | `internal/cli/root.go:122` | `(ctx context.Context, args []string, out, errOut io.Writer, backend platform.Backend, settings config.Environment)` |
| 6 | `scheduleWindowsUpdate` | `internal/cli/self_update_helper.go:46` | `(inv installstate.Inventory, files map[string][]byte, tag string, profile *installstate.Profile, out io.Writer, jsonOutput bool)` |
| 6 `[ctx]` | `restartServiceAfterRecoveryAbort` | `internal/cli/self_update_helper.go:253` | `(ctx context.Context, profile *installstate.Profile, lock io.Closer, cause error, start func(...), wait func(...))` |
| 6 `[ctx]` | `loadManagedRegistration` | `internal/cli/sync_registration.go:19` | `(ctx context.Context, client *serviceapi.Client, networkID, nodeID, publicKey string, desired config.Config)` |
| 6 `[ctx]` | `fetchAt` | `internal/selfupdate/release.go:38` | `(ctx context.Context, client *http.Client, goos, goarch, latestEndpoint, releaseBase string)` |
| 6 | `removeApprovedTree` | `internal/uninstall/purge.go:90` | `(root *os.Root, name, rootPath string, approved map[string]bool, enforceApproved bool, removed *[]string)` |

#### `peerimeter-service` (3)

| Args | Symbol | Location | Signature |
| ---: | --- | --- | --- |
| 7 | `NewWithAuth` | `internal/api/api.go:60` | `(key, publicURL string, store ConfigStore, logger *slog.Logger, requireHTTPS bool, authOptions AuthOptions, corsAllowedOrigins ...string)` |
| 6 | `New` | `internal/api/api.go:56` | `(key, publicURL string, store ConfigStore, logger *slog.Logger, requireHTTPS bool, corsAllowedOrigins ...string)` |
| 6 | `RegistrationEvents` | `internal/noderegistration/endpoint.go:61` | `(networkID, nodeID, syncID string, previous, current json.RawMessage, now time.Time)` |

### Low Priority (4–5 arguments)

Includes idiomatic Go functions taking `context.Context` (`[ctx]`) as first parameter; review 5-argument functions and non-`ctx` 4-argument functions first.

#### `peerimeter-agent` (78)

| Args | Symbol | Location | Signature |
| ---: | --- | --- | --- |
| 5 `[ctx]` | `checkForUpgrade` | `internal/cli/check_update.go:36` | `(parent context.Context, out io.Writer, color string, reportCurrent, jsonOutput bool)` |
| 5 | `daemonSyncOptions` | `internal/cli/daemon.go:127` | `(layout paths.Layout, options paths.Options, networkID, sudoStateDir string, preferSudoState bool)` |
| 5 | `persistJoinedNetworkState` | `internal/cli/join.go:258` | `(layout paths.Layout, bundle serviceapi.JoinBundle, nodeID string, allowInsecureHTTP bool, initial config.Config)` |
| 5 `[ctx]` | `retryPublicEndpointConflict` | `internal/cli/join_registration.go:16` | `(ctx context.Context, registration serviceapi.NodeRegistration, register registerNodeFunc, probe func(...), portAvailable func(...))` |
| 5 `[ctx]` | `requestAllNetworks` | `internal/cli/network_runtime.go:149` | `(ctx context.Context, layout paths.Layout, requestedID, operation string, out io.Writer)` |
| 5 | `renderActionSummary` | `internal/cli/response.go:79` | `(out io.Writer, raw []byte, fields map[string]json.RawMessage, color bool, width int)` |
| 5 | `renderMultiNetworkSnapshots` | `internal/cli/response.go:132` | `(out io.Writer, fields map[string]json.RawMessage, rawNetworks json.RawMessage, color bool, width int)` |
| 5 `[ctx]` | `ExecuteWithEnvironment` | `internal/cli/root.go:73` | `(ctx context.Context, args []string, out, errOut io.Writer, settings config.Environment)` |
| 5 `[ctx]` | `execute` | `internal/cli/root.go:114` | `(ctx context.Context, args []string, out, errOut io.Writer, backend platform.Backend)` |
| 5 | `startAndWaitForUpdatedService` | `internal/cli/self_update.go:64` | `(start, wait, stop func(...), startMessage, readyMessage string)` |
| 5 | `confirmSelfUpdate` | `internal/cli/self_update.go:140` | `(in io.Reader, promptOut io.Writer, current, latest string, colorMode ...string)` |
| 5 `[ctx]` | `checkReleaseAndConfirmUpdate` | `internal/cli/self_update.go:332` | `(ctx context.Context, out io.Writer, jsonOutput bool, currentVersion string, deps selfUpdateDeps)` |
| 5 `[ctx]` | `applyWindowsHelperUpdate` | `internal/cli/self_update_helper.go:333` | `(ctx context.Context, installDir, transactionDir string, inv installstate.Inventory, profile *installstate.Profile)` |
| 5 `[ctx]` | `syncManagedNetwork` | `internal/cli/sync.go:175` | `(ctx context.Context, app *application, opts syncOptions, layout paths.Layout, networkID string)` |
| 5 | `RegisterWithDirectories` | `internal/installstate/inventory.go:701` | `(dir, docDir, dataDir, lockDir string, allowInsecure bool)` |
| 5 | `rollbackInventoryFile` | `internal/installstate/inventory.go:836` | `(dataDir, previousName string, previousData []byte, previousErr error, allowInsecure bool)` |
| 5 `[ctx]` | `ApplyConfig` | `internal/local/local.go:375` | `(ctx context.Context, dir string, identity Identity, data []byte, out io.Writer)` |
| 5 `[ctx]` | `(*linuxSession).addMissingLinuxAddresses` | `internal/platform/backend_linux.go:294` | `(ctx context.Context, addresses []netlink.Addr, present, wanted map[string]bool, undo *undoStack)` |
| 5 | `PeerOverview` | `internal/presentation/overview.go:16` | `(out io.Writer, snapshot platform.Snapshot, now time.Time, color bool, width int)` |
| 5 | `StatusOverview` | `internal/presentation/overview.go:86` | `(out io.Writer, snapshot platform.Snapshot, now time.Time, color bool, width int)` |
| 5 | `Table` | `internal/presentation/table.go:15` | `(out io.Writer, headers []string, rows [][]string, color bool, width int)` |
| 5 `[ctx]` | `executeWithRegistrationProbeAndFinalizer` | `internal/uninstall/uninstall.go:659` | `(ctx context.Context, opts Options, out io.Writer, probe registrationProbe, remove trackedFileRemover)` |
| 5 | `reverifyPlanUnderLock` | `internal/uninstall/uninstall.go:848` | `(dir string, initialInv installstate.Inventory, confirmedPlan removalPlan, purge bool, confirmedPurgeContents map[string][]string)` |
| 4 | `(*managedRunner).finishRecovery` | `internal/agent/endpoint_recovery.go:248` | `(base platform.Desired, probes map[string]recoveryProbe, verified map[string]verifiedPath, cause error)` |
| 4 | `confirmInteractive` | `internal/cli/confirm.go:66` | `(in io.Reader, out io.Writer, prompt string, colorMode ...string)` |
| 4 | `newControlCommand` | `internal/cli/control.go:16` | `(app *application, name, short, operation string)` |
| 4 | `generateMesh` | `internal/cli/generate_example.go:45` | `(directory string, count, stunPeer int, stunServer string)` |
| 4 | `ensureListenPortAvailable` | `internal/cli/multi_network.go:294` | `(configDir, stateDir, networkID string, port int)` |
| 4 | `writeStatusSnapshots` | `internal/cli/network_runtime.go:123` | `(out io.Writer, snapshots []platform.Snapshot, serviceStatus service.Status, inspectionErr error)` |
| 4 | `renderResponse` | `internal/cli/response.go:18` | `(out io.Writer, raw []byte, color bool, width int)` |
| 4 | `renderRemovedSummary` | `internal/cli/response.go:111` | `(out io.Writer, fields map[string]json.RawMessage, color bool, width int)` |
| 4 `[ctx]` | `Execute` | `internal/cli/root.go:65` | `(ctx context.Context, args []string, out, errOut io.Writer)` |
| 4 | `replaceInstalledFiles` | `internal/cli/self_update.go:423` | `(progress *selfUpdateProgress, installDir string, snapshot installstate.Inventory, files map[string][]byte)` |
| 4 | `restartServiceAfterFailure` | `internal/cli/self_update.go:649` | `(profile *installstate.Profile, cause error, manage updateServiceManager, wait updateServiceWaiter)` |
| 4 | `writeSelfUpdateResult` | `internal/cli/self_update.go:753` | `(out io.Writer, jsonOutput bool, result selfUpdateResult, color bool)` |
| 4 `[ctx]` | `applyHelperUpdateWithRetry` | `internal/cli/self_update_helper.go:378` | `(ctx context.Context, installDir string, manifest helperManifest, files map[string][]byte)` |
| 4 | `helperRollback` | `internal/cli/self_update_helper.go:598` | `(dir string, rollback func(...), profile installstate.Profile, cause error)` |
| 4 `[ctx]` | `watchStatusJSON` | `internal/cli/status_watch.go:20` | `(ctx context.Context, runtimeDir string, interval time.Duration, out io.Writer)` |
| 4 | `watchStatusTerminal` | `internal/cli/status_watch.go:173` | `(cmd *cobra.Command, runtimeDir string, interval time.Duration, app *application)` |
| 4 `[ctx]` | `runSTUN` | `internal/cli/stun_view.go:57` | `(ctx context.Context, out io.Writer, port int, server string)` |
| 4 | `writeSyncResult` | `internal/cli/sync.go:105` | `(out io.Writer, jsonOutput bool, networkIDs []string, peerCount int)` |
| 4 | `endpointCandidatePort` | `internal/cli/sync_registration.go:73` | `(candidate *serviceapi.EndpointCandidate, previous string, listenPort int, localAddresses []string)` |
| 4 | `validatePeer` | `internal/config/config.go:205` | `(index int, peer Peer, local []netip.Prefix, state *peerValidationState)` |
| 4 | `SelectEndpoint` | `internal/discovery/underlay.go:123` | `(local, peer []string, peerPort int, publicEndpoint string)` |
| 4 | `SyncAt` | `internal/hostfile/hostfile.go:104` | `(path, networkID, networkName string, entries []Entry)` |
| 4 | `syncAt` | `internal/hostfile/hostfile.go:108` | `(path, networkID, networkName string, entries []Entry)` |
| 4 | `persistInventoryWithReference` | `internal/installstate/inventory.go:770` | `(inv Inventory, dir, dataDir string, allowInsecure bool)` |
| 4 | `restoreInstallReference` | `internal/installstate/inventory.go:806` | `(dir string, previous []byte, previousErr error, allowInsecure bool)` |
| 4 | `checkTrustWithPolicy` | `internal/installstate/security_unix.go:166` | `(path string, info os.FileInfo, directory, allowInsecureDirectory bool)` |
| 4 | `checkACLWithPolicy` | `internal/installstate/security_windows.go:52` | `(path string, private, directory, allowInsecureDirectory bool)` |
| 4 | `allowedUntrustedAccess` | `internal/installstate/security_windows.go:117` | `(mask uint32, path string, directory, private bool)` |
| 4 | `checkTrustWithPolicy` | `internal/installstate/security_windows.go:137` | `(path string, info os.FileInfo, directory, allowInsecureDirectory bool)` |
| 4 `[ctx]` | `Request` | `internal/local/local.go:450` | `(ctx context.Context, dir, operation string, out io.Writer)` |
| 4 | `listenWithHooks` | `internal/local/native_unix.go:121` | `(dir, operator string, beforeListen, onClose func(...))` |
| 4 | `listenWithHooks` | `internal/local/native_windows.go:213` | `(dir, operator string, beforeListen, onClose func(...))` |
| 4 | `unixDefaults` | `internal/paths/paths.go:77` | `(target, rootConfig, rootState, rootRuntime string)` |
| 4 `[ctx]` | `(androidVPNBackend).send` | `internal/platform/backend_androidvpn.go:361` | `(ctx context.Context, operation string, desired Desired, sessionID string)` |
| 4 | `darwinPreflight` | `internal/platform/backend_darwin.go:158` | `(ops darwinOps, index int, c config.Config, wanted []netip.Prefix)` |
| 4 `[ctx]` | `startLinux` | `internal/platform/backend_linux.go:128` | `(ctx context.Context, d Desired, links linuxLinks, openWG func(...))` |
| 4 `[ctx]` | `(*linuxSession).addMissingLinuxRoutes` | `internal/platform/backend_linux.go:313` | `(ctx context.Context, routes []netlink.Route, wanted map[string]bool, undo *undoStack)` |
| 4 | `PeerList` | `internal/presentation/peers.go:31` | `(out io.Writer, snapshot platform.Snapshot, now time.Time, color bool)` |
| 4 `[ctx]` | `Fetch` | `internal/selfupdate/release.go:34` | `(ctx context.Context, client *http.Client, goos, goarch string)` |
| 4 `[ctx]` | `getJSON` | `internal/selfupdate/release.go:120` | `(ctx context.Context, client *http.Client, url string, out any)` |
| 4 `[ctx]` | `getBytes` | `internal/selfupdate/release.go:131` | `(ctx context.Context, client *http.Client, url string, limit int64)` |
| 4 | `writeTempSiblingFile` | `internal/selfupdate/transaction.go:214` | `(targetPath, prefix string, info os.FileInfo, writeFn func(...))` |
| 4 | `serviceAllowedUntrustedAccess` | `internal/service/native_windows.go:86` | `(mask uint32, path string, directory, private bool)` |
| 4 | `verifyExistingServiceSnapshot` | `internal/service/service.go:181` | `(destination, keyPath string, desired config.Config, key []byte)` |
| 4 | `secureSnapshot` | `internal/service/service.go:249` | `(cfg Config, destination, key string, secure func(...))` |
| 4 `[ctx]` | `(*Client).ReportAudit` | `internal/serviceapi/audit.go:49` | `(ctx context.Context, networkID, nodeID string, events []AuditEvent)` |
| 4 `[ctx]` | `(*Client).ReportAuditBatch` | `internal/serviceapi/audit.go:54` | `(ctx context.Context, networkID, nodeID string, events []AuditEvent)` |
| 4 `[ctx]` | `(*Client).RegisterNode` | `internal/serviceapi/client.go:252` | `(ctx context.Context, networkID, nodeID string, registration NodeRegistration)` |
| 4 `[ctx]` | `(*Client).request` | `internal/serviceapi/client.go:313` | `(ctx context.Context, method, path string, body []byte)` |
| 4 `[ctx]` | `(*Client).doWithRetry` | `internal/serviceapi/client.go:348` | `(ctx context.Context, method, path string, body []byte)` |
| 4 `[ctx]` | `(*Client).readRecoveryPlan` | `internal/serviceapi/recovery.go:48` | `(ctx context.Context, networkID, nodeID, query string)` |
| 4 `[ctx]` | `(*Client).ReportPeerHealth` | `internal/serviceapi/recovery.go:90` | `(ctx context.Context, networkID, nodeID string, report PeerHealthReport)` |
| 4 `[ctx]` | `probeServerOnNetwork` | `internal/stunprobe/stun.go:91` | `(ctx context.Context, port int, server, network string)` |
| 4 | `writeDryRunReport` | `internal/uninstall/uninstall.go:142` | `(opts Options, plan removalPlan, inv installstate.Inventory, out io.Writer)` |
| 4 `[ctx]` | `executeWithRegistrationProbe` | `internal/uninstall/uninstall.go:656` | `(ctx context.Context, opts Options, out io.Writer, probe registrationProbe)` |

#### `peerimeter-service` (13)

| Args | Symbol | Location | Signature |
| ---: | --- | --- | --- |
| 5 `[ctx]` | `(*API).previousRecoveryOffers` | `internal/api/endpoint_recovery.go:111` | `(ctx context.Context, networkID, nodeID string, nodes map[string]json.RawMessage, now time.Time)` |
| 4 | `(*API).decodeJSONOrWriteError` | `internal/api/configs.go:129` | `(w http.ResponseWriter, r *http.Request, dst any, invalidMessage string)` |
| 4 | `activeRecoveryOffers` | `internal/api/endpoint_recovery.go:141` | `(networkID, nodeID string, nodes map[string]json.RawMessage, now time.Time)` |
| 4 | `verifyPayload` | `internal/api/github_auth.go:193` | `(secret, purpose, token string, destination any)` |
| 4 | `(*API).listPeersResponse` | `internal/api/peers.go:24` | `(w http.ResponseWriter, r *http.Request, networkID, excludedNodeID string)` |
| 4 `[ctx]` | `(*Store).RegisterNode` | `internal/configstore/store.go:270` | `(ctx context.Context, networkID, nodeID string, value json.RawMessage)` |
| 4 `[ctx]` | `(*Store).PutNode` | `internal/configstore/store.go:289` | `(ctx context.Context, networkID, nodeID string, value json.RawMessage)` |
| 4 | `(*Store).persistYAML` | `internal/configstore/store.go:583` | `(root, networkID, nodeID string, value json.RawMessage)` |
| 4 | `writeFileAtomically` | `internal/configstore/store.go:604` | `(targetPath, tempPattern string, labels atomicWriteLabels, data []byte)` |
| 4 | `Document` | `internal/noderegistration/document.go:26` | `(nodeID string, value, metadata json.RawMessage, registrations map[string]json.RawMessage)` |
| 4 `[ctx]` | `(*Store).PreviouslyVerified` | `internal/postgresstore/audit.go:30` | `(ctx context.Context, network, node string, since time.Time)` |
| 4 `[ctx]` | `(*Store).RegisterNode` | `internal/postgresstore/store.go:472` | `(ctx context.Context, networkID, nodeID string, value json.RawMessage)` |
| 4 `[ctx]` | `(*Store).PutNode` | `internal/postgresstore/store.go:549` | `(ctx context.Context, networkID, nodeID string, value json.RawMessage)` |

#### `peerimeter-dashboard` (3)

| Args | Symbol | Location | Signature |
| ---: | --- | --- | --- |
| 4 | `createClient (anonymous factory)` | `src/api.ts:85` | `(baseURL, key, authModeOrAllowInsecureHTTP, allowInsecureHTTP)` |
| 4 | `drawEdge` | `src/ui/PeerHealthGraph.tsx:178` | `(context, edge, width, height)` |
| 4 | `refresh` | `src/ui/useDashboardController.ts:175` | `(client, networkID, isCurrent, knownNetworks)` |

### Test Helpers (Separate)

Test helper functions with more than 3 parameters (all in Go `*_test.go` files, 4–5 parameters including `t *testing.T`).

#### `peerimeter-agent` (9)

| Args | Symbol | Location | Signature |
| ---: | --- | --- | --- |
| 5 | `writeManagedConfigFixture` | `internal/cli/multi_network_test.go:207` | `(t *testing.T, layout paths.Layout, id string, port int, addresses []string)` |
| 5 | `buildAgentE2E` | `internal/cli/self_update_e2e_test.go:342` | `(t *testing.T, root, output, version, serverURL string)` |
| 5 `[ctx]` | `waitForE2EVersion` | `internal/cli/self_update_e2e_test.go:436` | `(t *testing.T, ctx context.Context, executable, caPath, expected string)` |
| 5 `[ctx]` | `waitForWindowsCommandVersion` | `internal/cli/self_update_e2e_test.go:458` | `(t *testing.T, ctx context.Context, command, caPath, expected string)` |
| 5 | `serveMockAndroidVPNWithOptions` | `internal/platform/backend_androidvpn_linux_test.go:250` | `(t *testing.T, listener net.Listener, requestCount int, startedInitially, rejectStart bool)` |
| 4 | `prepareE2EInstallation` | `internal/cli/self_update_e2e_test.go:283` | `(t *testing.T, oldBinary string, notices []byte, release map[string][]byte)` |
| 4 | `makeWindowsE2EArchive` | `internal/cli/self_update_e2e_test.go:360` | `(t *testing.T, executable, notices, dll []byte)` |
| 4 | `serveMockAndroidVPNWithState` | `internal/platform/backend_androidvpn_linux_test.go:246` | `(t *testing.T, listener net.Listener, requestCount int, startedInitially bool)` |
| 4 | `serveMockAndroidVPNRequest` | `internal/platform/backend_androidvpn_linux_test.go:287` | `(connection net.Conn, requests chan ..., started *bool, rejectStart bool)` |

#### `peerimeter-service` (1)

| Args | Symbol | Location | Signature |
| ---: | --- | --- | --- |
| 4 | `newTestAPIWithHTTPS` | `internal/api/api_test.go:23` | `(t *testing.T, publicURL string, requireHTTPS bool, corsAllowedOrigins ...string)` |


## Dynamic WireGuard Endpoint Health and Recovery Plan

### Goal

Keep managed WireGuard peers connected when a node's public IP address or NAT
UDP port changes, and report whether the currently configured peer path has
actually worked. The agent must distinguish a STUN-observed candidate endpoint
from an endpoint verified by WireGuard traffic.

This work remains direct WireGuard only. It does not add a relay, TURN, or a
claim that every NAT/firewall combination can be traversed.

### Current behavior and observed failure

- `join` probes STUN using the configured WireGuard listen port and registers
  the resulting public `IP:port` with the service.
- A running WireGuard backend owns that UDP port. During `sync`, the agent
  cannot bind it for STUN, so `refreshManagedRegistration` reuses the last
  registered public endpoint.
- Managed networks sync at startup and every five minutes by default. The
  service updates a node's registration and peers receive changed endpoint
  data at their next sync.
- The `stun` command binds its own UDP socket. It cannot inspect or send STUN
  through the active WireGuard socket using the current backend APIs. Its
  observed mapping is only a candidate; NATs can assign a different external
  port per socket or destination.
- WireGuard reports handshake timestamps, counters, configured endpoints and
  keepalive settings. A successful authenticated handshake confirms that a
  peer path worked at that time. A STUN response or an open-looking UDP port
  does not.
- A stale handshake alone is not proof of failure when a peer is idle. Health
  classification must account for recent sent/received traffic and the peer's
  keepalive setting; when there is not enough evidence, report `unknown`.

The observed Nix-on-Droid case has the local peer configured with
`78.92.199.84:51821`, while a separate STUN socket reported
`78.92.199.84:36990`. The peer has no handshake. This discrepancy is a strong
signal to investigate, but the separate-socket result does not establish the
WireGuard socket's actual external mapping. The current architecture cannot
measure the exact active socket mapping without backend changes that expose or
share that socket.

### Design principles

1. **Separate observation from verification.** Store the reported endpoint and
   its observation time separately from peer-path health and last successful
   handshake.
2. **Verify with WireGuard.** A peer is reachable only after a recent valid
   WireGuard handshake or a defined end-to-end probe over the tunnel. STUN
   validates only that a STUN server returned a mapping.
3. **Do not declare idle peers unhealthy.** Health is `unknown` without recent
   traffic or an explicit probe opportunity. Do not restart a tunnel based
   only on an old handshake timestamp.
4. **Do not confuse sockets.** A separate STUN socket produces a candidate
   mapping, not the active WireGuard mapping. The current OS backends do not
   expose WireGuard's UDP socket to the agent: Linux kernel WireGuard owns it,
   macOS uses WireGuard-Go's internal bind, Windows uses WireGuardNT, and the
   Android app owns its VPN transport. Do not restart an interface just to
   repeat a STUN probe unless later evidence shows that this is necessary and
   the downtime is justified.
5. **Preserve the last-known-good configuration.** If probing, registration,
   peer-list retrieval, or tunnel reconciliation fails, restore or retain the
   working configuration and retry with backoff.
6. **Keep platform behavior explicit.** Linux kernel WireGuard, macOS embedded
   WireGuard, Windows WireGuardNT, and the experimental Android VPN backend
   have different ownership and restart semantics. Use the existing backend
   seam; do not assume one platform's socket behavior applies to all.

### Recommended architecture

#### Endpoint observation, exchange, and verification

Use three distinct endpoint states:

1. **Candidate:** an address and port observed by STUN on a dedicated socket,
   or a source address learned from an authenticated WireGuard packet. Record
   its source and observation time. A STUN candidate may be destination-specific
   and may not match the mapping used toward a peer.
2. **Advertised:** the candidate published by the node to the service and
   distributed to its peers. Preserve the last-known-good advertised value if
   a new registration fails.
3. **Verified:** a peer has recently completed a valid WireGuard handshake or
   an explicit authenticated probe over the tunnel. This status is directional:
   one node observing a handshake proves that direction worked, not that every
   other peer can reach it.

When a local underlay change occurs (or during bounded periodic candidate
checks), take a fresh STUN observation on a dedicated socket without
interrupting the active tunnel. Construct a WireGuard-reachable candidate
rather than assuming the separate STUN socket's ephemeral port is usable by
peers (for example, combine the observed public IP with the configured WireGuard
listen port when direct/cone NAT behavior applies, and document that
endpoint-dependent NATs where the active WireGuard port cannot be determined
from a separate socket remain unsupported without active-socket probing).
Publish it as a candidate, not as proven reachability. Keep any currently
functioning (`healthy`) WireGuard endpoint active and do not replace it with an
unvalidated candidate before verification; use the candidate for recovery only
when the existing path needs recovery. When service peers receive a changed
candidate for a path that needs recovery, coordinate a bounded UDP hole-punch
attempt: both agents send WireGuard traffic toward the other's current
candidate during an overlapping window, then use the authenticated
handshake/result to decide whether the path works. The control plane supplies
rendezvous and timing; it does not carry or relay tunnel packets.

Investigate the least invasive supported way for each backend to cause
outbound WireGuard handshake traffic to a peer after an endpoint update. Do
not assume changing a configured endpoint immediately sends a handshake.
Persistent keepalive is useful for maintaining an established NAT binding, but
it is not endpoint discovery and does not by itself prove reachability. If a
peer's normal traffic can trigger a handshake, use that result; otherwise
specify a small authenticated tunnel probe before claiming that idle paths are
actively checked.

WireGuard's authenticated roaming behavior can update a peer's endpoint when
valid packets arrive from a new source address. This is valuable evidence and
may repair one direction automatically, but it cannot help if packets keep
going to an obsolete endpoint and no valid packet reaches the peer. Endpoint
exchange plus coordinated punching is the recovery path for that case.

The runtime owner must serialize endpoint changes against ordinary sync,
reconcile, stop, and shutdown. Preserve the last-known-good endpoint if a
registration or peer update fails. Avoid tunnel restarts in the first
implementation; revisit an active-socket probe or rebind only if candidate
exchange and coordinated attempts are insufficient on supported networks.

#### Health model

Expose health as one of:

- `healthy`: a successful handshake has been observed for the currently
  configured endpoint within the configured verification window, or a
  tunnel-level probe received a valid response. When the configured endpoint
  changes, invalidate verification evidence from the previous endpoint and
  require fresh verification before reporting the new endpoint `healthy`.
- `degraded`: there is evidence of attempted traffic with no successful
  handshake/response after the retry window.
- `unknown`: insufficient evidence, including an idle peer with no active
  probe.

Keep the raw endpoint, `last_handshake`, sent/received counters, observation
time, health state, and last recovery result available in `status`/`wg` output.
Never label a peer healthy solely because its endpoint is present or a STUN
probe succeeded.

#### UDP hole punching and recovery trigger

- Trigger endpoint re-observation on an underlay address/interface change.
- Distribute changed candidates to the affected peers, then coordinate
  simultaneous outbound WireGuard traffic within a short, bounded window. The
  goal is to create compatible NAT mappings at both ends; it is best-effort.
- For a peer with recent outbound traffic, classify the path as degraded only
  after a configurable grace window and repeated failed verification attempts.
- Do not mark unknown/idle peers degraded or restart their tunnels solely
  because their handshake is old.
- Enforce per-network cooldown, bounded retries, jitter, and cancellation on
  stop/shutdown. Coalesce concurrent recovery requests.
- Continue normal periodic service sync. Recovery is event/health driven and
  must not restart every tunnel at every five-minute sync.
- If a coordinated attempt fails, record that direct reachability could not be
  verified. Do not silently fall back to a relay; relay support is out of scope.

### Service contract

The current registration document already carries `public_endpoint`, local
addresses and `listen_port`. Preserve that contract initially and add metadata
for endpoint source/time and revision only if existing timestamps are
insufficient. The service should distribute a changed candidate promptly
enough for a coordinated attempt; the current five-minute sync cadence may
make that recovery slow, so evaluate a versioned invalidation/push signal as
part of this work.

Do not store a service-side `healthy` claim based on an agent's own STUN
result. Peer-path verification is directional and must come from a successful
WireGuard handshake or an explicit peer probe. If faster coordination is
needed, add a small versioned endpoint revision/invalidation mechanism; do not
add MQTT solely as a shortcut. The rendezvous service coordinates outbound
attempts but does not proxy or relay WireGuard packets.

#### Audit trail for agent sync and peer coordination

The service must retain a chronological, queryable event trail so an operator
can reconstruct what happened to a node and to a specific peer relationship.
Record structured events for at least:

- agent registration, sync start/result, and rejected or failed sync;
- public endpoint candidate changes, including old/new endpoint, observation
  source, revision, and timestamp;
- peer-list/config revision delivered to each agent;
- a pairing or coordinated hole-punch attempt requested, delivered, started,
  retried, timed out, or cancelled;
- peer-reported handshake/probe result, with reporting node, remote peer,
  direction, timestamp, and observed endpoint/revision;
- health-state transitions (`unknown`, `healthy`, `degraded`) and the evidence
  that caused the transition;
- recovery actions and their result, including endpoint refresh and
  configuration reconciliation.

Each event should include stable `network_id`, `node_id`, and, when applicable,
both peer IDs plus an attempt/correlation ID. Store event time in UTC and keep
server receipt time separately when agent clocks may differ. Make it possible
to query a node's sync timeline and a peer-pair timeline independently, then
correlate them by endpoint revision and attempt ID. The event trail is
diagnostic history, not the source of truth for current registrations or
health.

Never record private keys, enrollment tokens, API credentials, full request
bodies, or unrelated personal data. Bound event retention and query ranges;
define indexes for network/node/time and network/peer-pair/time. The service
should distinguish an event reported by an agent from a fact independently
observed by the service, and should not label an unverified report as a
successful connection.

### Implementation phases

#### Phase 1 — Health semantics and test seams

- Define health classification from handshake age, traffic counters, and
  keepalive configuration.
- Add a deterministic clock and fake runtime snapshots for unit tests.
- Add status fields for endpoint observation and health without exposing
  private keys or enrollment tokens.
- Verify idle peers remain `unknown` and do not trigger recovery.
- Define the structured event schema and correlation IDs for agent sync,
  endpoint changes, pairing attempts, peer verification, and health changes.

#### Phase 2 — Candidate endpoint refresh and coordination

- Refresh a candidate mapping on underlay changes using a separate STUN socket;
  label it as a candidate rather than verified endpoint.
- Update the managed node registration and deliver an endpoint revision to
  affected peers.
- Add a serialized, bounded coordination window in which peers send outbound
  WireGuard traffic toward each other's candidate endpoints.
- Preserve the last-known-good advertised endpoint on service or peer-update
  failures. Static mode remains offline and unchanged.
- Define backend-specific ways to cause an outbound handshake/probe without
  rewriting an OS-owned WireGuard socket. Document unsupported cases.
- Persist service audit events for sync outcomes, endpoint revisions, peer
  update delivery, and coordination attempt lifecycle.

#### Phase 3 — Health-triggered recovery

- Wire the health classifier into the managed daemon runtime.
- Trigger endpoint refresh and coordinated punching after an underlay change
  or evidence of failed active traffic, with cooldown and bounded retry
  behavior. Also run a bounded periodic candidate check (without restarting
  idle tunnels) so that public IP changes occurring while peers are idle and
  without a local interface change are still detected and eventually
  re-registered; note that a separate STUN socket cannot observe silent NAT port
  remaps of the active WireGuard socket when the public IP is unchanged, so
  detecting those remaps requires future active-socket probing or re-join.
- Verify each directional path using actual WireGuard handshakes or an
  explicit authenticated tunnel probe.
- Report recovery attempts, results, and last verified handshake in status and
  structured logs, without logging secrets.
- Provide service queries/API output that reconstructs one agent's timeline or
  one peer-pair's timeline from the persisted events.

#### Phase 4 — Native and NAT validation

- Add Linux tests using network namespaces and a controlled STUN server where
  available.
- Add macOS and Windows native backend tests for endpoint reconciliation and
  outbound verification attempts.
- Verify Nix-on-Droid app-owned VPN behavior on a physical device and extend
  its versioned protocol only if needed to update endpoints or cause a
  coordinated outbound attempt. No tunnel stop/start should be assumed.
- Exercise public-IP changes, NAT port remapping, blocked UDP, STUN failure,
  service outage, duplicate endpoint conflict, process shutdown, and rollback.
- Record the mixed-OS/NAT test topology and outcomes. Unit/fake tests alone do
  not verify NAT traversal.

### Acceptance criteria

- A changed public IP or candidate NAT port is eventually re-registered
  without requiring a manual `join`, without routinely stopping the tunnel.
- Other managed peers receive the refreshed endpoint and reconcile it.
- Peers make a coordinated best-effort outbound attempt after receiving changed
  candidates.
- A peer is marked healthy only after an actual successful WireGuard path
  verification; STUN success alone never counts.
- Idle peers do not cause disruptive restarts.
- Failed probe or service update leaves the last-known-good advertised endpoint
  intact and reports that the new candidate remains unverified.
- Recovery is serialized, cancellable, rate-limited, and covered by unit and
  platform tests.
- Operators can trace an agent sync and every affected peer-pair attempt in
  chronological order, with correlation IDs and endpoint revisions.
- Event records identify whether a result came from an agent report or direct
  service observation and contain no credentials or private key material.
- Static configurations remain offline and unchanged.
- Documentation states that symmetric NATs, restrictive firewalls, or
  unsupported platform socket behavior can still prevent direct connectivity.

### Risks and open decisions

- **Candidate versus active mapping:** The current backends do not expose the
  active WireGuard UDP socket to the agent. Separate-socket STUN may report a
  different mapping, especially with endpoint-dependent NAT. Treat it as a
  candidate and verify with WireGuard traffic. Only consider an active-socket
  integration after evaluating the maintenance and platform cost.
- **Verification window:** Select the initial grace and retry intervals from
  observed WireGuard handshake behavior and integration tests; do not equate
  the 25-second persistent keepalive interval with a required handshake
  interval.
- **NAT mapping semantics:** STUN and peer destinations can receive different
  mappings under symmetric NAT. A successful STUN result may still fail at
  peers; require WireGuard verification and document that limitation.
- **Endpoint propagation delay:** Existing peers discover updates on their next
  service sync (five minutes by default). Decide later whether to add an
  authenticated push/invalidation mechanism.
- **Android control:** The Android app owns its VPN socket. Agent-side Linux
  assumptions must not be used; define explicit app IPC operations and consent
  to any short reconnect window.
- **Hole-punch semantics:** Decide how each backend can trigger outbound
  handshake traffic after a peer update. A config endpoint update may not
  generate traffic by itself. A paired timing window is needed when both NATs
  must observe outbound packets before accepting inbound traffic.
- **Active verification:** Decide whether a handshake caused by normal traffic
  is sufficient for the first version or whether to add a small authenticated
  tunnel probe so idle paths can be checked without user traffic.

### Out of scope

- TURN, relay, or guaranteed NAT traversal.
- Declaring raw UDP port scans or STUN observations as proof that WireGuard is
  reachable.
- Restarting every interface on every scheduled sync.
- Automatically changing a static/offline peer's endpoint through the service.

### References

- [WireGuard: Known Limitations](https://www.wireguard.com/known-limitations/)
  describes authenticated roaming and endpoint updates from received packets.
- [WireGuard: Quick Start](https://www.wireguard.com/quickstart/) documents
  `PersistentKeepalive` as a way to keep a NAT/firewall mapping alive.
- [RFC 8489: STUN](https://www.rfc-editor.org/rfc/rfc8489.html) says STUN can
  discover a mapped address and assist traversal, but is not traversal by
  itself.
- [RFC 5128: P2P Communication across NATs](https://www.rfc-editor.org/rfc/rfc5128.html)
  describes UDP hole punching and its failure with endpoint-dependent NATs.


## Peerimeter WireGuard backend for Nix-on-Droid

### Goal

Make the existing `pma` commands able to manage a WireGuard tunnel through a
VPN service hosted by the Nix-on-Droid Android app. Keep the current native
backend as the default outside Nix-on-Droid and preserve existing behavior on
Linux, macOS and Windows.

The ordinary Linux build of the CLI runs inside Nix-on-Droid's proot
environment. It selects the backend at runtime from environment variables and
communicates with the Android app through a versioned local socket protocol
when Android VPN mode is selected. No separate Android build is required. The
Android app owns the Android `VpnService`, its TUN descriptor and the
WireGuard userspace backend.

### Implementation status (2026-12-02)

- The agent side is implemented and merged in
  [peerimeter-agent PR #115](https://github.com/peerimeter/peerimeter-agent/pull/115).
  It selects `android-vpn` from `TERMUX_APP__PACKAGE_NAME=com.termux.nix` by
  default, supports the explicit `PEERIMETER_WG_BACKEND` override, and uses the
  version-1 `peerimeter-vpn-v1` abstract Unix socket. The Go client validates
  the peer UID, bounds newline-delimited JSON messages to 64 KiB, and sends
  `START`, `STATUS` and `STOP` requests. Tunnel-session cleanup includes a
  session ID; the explicit `pma stop` command sends an empty session ID, which
  the app accepts as an unscoped stop for the requested network. Mock-socket
  tests cover the client lifecycle and backend selection. Agent CI passed on
  Linux, macOS and Windows, as well as package cross-compilation and the
  required `check`.
- The app-side WireGuard implementation is in open
  [PR #4](https://github.com/zerosuxx/nix-on-droid-app/pull/4), based on the
  open DNS-forwarder [PR #3](https://github.com/zerosuxx/nix-on-droid-app/pull/3),
  which in turn is stacked on open [PR #2](https://github.com/zerosuxx/nix-on-droid-app/pull/2).
  PR #4 adds the app-owned VPN controller and WireGuard tunnel library, consent
  handling, foreground operation, tunnel cleanup, and live peer state. Its CI
  APK build passed. The current PR head additionally reports live peer
  endpoints, bridges the agent userspace WireGuard TUN, and waits for a prior
  tunnel to release before startup. Both latest Release build checks passed on
  2026-12-02 (runs [46879818993](https://github.com/zerosuxx/nix-on-droid-app/actions/runs/46879818993)
  and [46880713888](https://github.com/zerosuxx/nix-on-droid-app/actions/runs/46880713888)).
  The app checks the connecting local socket client's UID against its own app
  UID. PR #4 remains open and targets `feat/local-dns-forwarder`; the full app
  PR stack is not merged. It does not yet expose capability-gated live peer
  endpoint updates, and no physical-device VPN lifecycle verification is
  recorded.
- PR #3 implements the app's local DNS forwarder and reads
  `/data/data/com.termux.nix/files/usr/etc/custom_hosts`; its CI APK build
  passed. It serves localhost at `127.0.0.1:2053`; Nix-on-Droid must point
  `/etc/resolv.conf` at `127.0.0.1` and use proot's `-p` port rewrite. This is
  separate from the VPN service and does not authenticate other local apps
  that can query the loopback listener. Android versions below 10 do not start
  this forwarder; on those devices, do not leave localhost as the only
  nameserver. Restore the Nix-on-Droid-provided resolver configuration or set
  `/etc/resolv.conf` to a DNS server reachable on the active network.
- An earlier installed feasibility APK confirmed that the app socket could be
  reached with `PING`. The current PR #4 APK has not yet completed a physical
  device test of VPN consent, tunnel startup, peer traffic, restart, stop,
  revocation or conflict with another VPN. Those remain end-to-end work.
- The actual availability of `TERMUX_APP__PACKAGE_NAME` in interactive,
  non-interactive and launcher contexts has not yet been recorded. The agent's
  selection behavior is covered by Go tests, but those tests do not establish
  that the marker is exported by every Nix-on-Droid invocation context.

The PR stack currently targets the previous feature branch at each step:
##2 targets `master`, #3 targets `feat/termux-api`, and #4 targets
`feat/local-dns-forwarder`. Merge #2 into `master`; then retarget #3 to
`master` and merge it. Retarget #4 to `master` after #3 merges, then merge it.
Build/install the APK from the resulting `master` and finish physical-device
verification before calling the integration complete.

### Repositories and starting point

- Nix-on-Droid app repository: `zerosuxx/nix-on-droid-app`
- App work is currently split across the stacked PRs described above; base
  implementation branches are `feat/termux-api`, `feat/local-dns-forwarder`
  and `feat/wireguard-vpn`.
- Peerimeter CLI repository: `~/projects/peerimeter/peerimeter-agent`
- Keep commits and pull requests separate for the app and agent repositories.

The DNS forwarder in PR #3 and VPN service in PR #4 are separate app
integrations under `com.termux.nix`. The forwarder resolves DNS through
Android's resolver and custom hosts file; it is not the VPN tunnel transport.

### Backend selection

Use the Nix-on-Droid package-name variable for automatic selection, with an
explicit backend variable taking precedence:

```text
TERMUX_APP__PACKAGE_NAME=com.termux.nix  -> default android-vpn
otherwise                                  -> default native
PEERIMETER_WG_BACKEND=native|android-vpn   -> explicit override
```

- `PEERIMETER_WG_BACKEND=native`: use the current platform-native backend,
  even when running in Nix-on-Droid.
- `PEERIMETER_WG_BACKEND=android-vpn`: use the app's VPN service over the
  local socket, even if the package-name marker is absent.
- If the backend variable is unset or empty and the package-name marker is
  exactly `com.termux.nix`, default to `android-vpn`.
- If the backend variable is unset or empty and the package-name marker is
  absent or has another value, default to `native` and preserve current
  behavior. An explicitly empty variable is treated as unset by the current
  agent implementation.
- Any other value: fail early with an actionable error listing the supported
  values.
- An explicit `android-vpn` selection with no compatible app/socket must fail
  clearly; do not silently fall back to native Linux netlink in proot.

Investigate `TERMUX_APP__PACKAGE_NAME=com.termux.nix` as an environment marker
for the Nix-on-Droid shell. Check whether it is present and unchanged in an
interactive shell, a non-interactive `pma` invocation, and any service or
launcher context used by the app. Do not assume `TERMUX_VERSION` identifies
Nix-on-Droid. `PEERIMETER_WG_BACKEND` always overrides automatic selection.

If the marker is absent in one of the required contexts, decide whether to
export it deliberately from the Nix-on-Droid app or set the backend in the
Nix-on-Droid shell configuration. Do not add implicit backend switching based
only on `$PREFIX` or filesystem paths.

### Proposed architecture

```text
pma run / daemon / status / wg / stop
        |
        | selected by environment (native default outside Nix-on-Droid)
        v
Peerimeter Go Android-VPN backend (Linux binary in proot)
        |
        | versioned, local Unix-domain socket protocol
        v
Nix-on-Droid app IPC server
        |
        +--> Activity requests Android VPN consent when needed
        +--> foreground VpnService owns the TUN descriptor and lifecycle
        +--> WireGuard Android tunnel library configures peers and reports state
```

The Android service, not the CLI process, owns the long-lived tunnel. `run` and
`daemon` must be able to wait for or observe service state without being the
process that keeps the TUN descriptor alive. The existing CLI backend/session
boundary should remain the agent-side seam; select the Android-VPN backend
from `PEERIMETER_WG_BACKEND` and `TERMUX_APP__PACKAGE_NAME` before any native
Linux backend operation.

Use the dedicated abstract Unix socket `peerimeter-vpn-v1`; do not overload
DNS-forwarder requests or expose arbitrary shell-command execution through
the VPN socket. The current version-1 protocol uses request IDs, bounded,
newline-delimited JSON, structured errors and session IDs for stop ownership.
Both sides must validate inputs and never log private keys or enrollment
tokens. The agent checks the server's peer UID against its own effective UID.

Suggested initial operations:

- `START`: start a configured Peerimeter network or update it within the same
  app session. The app supports same-session updates, but the merged agent
  currently rejects changed peer or interface configuration before sending an
  update. Until agent reconciliation supports this, stop and restart the tunnel
  after changing its configuration.
- `STATUS`: return service/tunnel state and selected network/interface details.
- `WG`: return WireGuard peer state needed by `pma wg` (handshakes, byte
  counters, endpoints and allowed IPs).
- `STOP`: stop the Peerimeter-owned tunnel and close the TUN descriptor.
- `PING` or `INFO`: protocol/version and service readiness handshake.

The app must use Android's VPN consent flow before establishing the TUN,
declare a `VpnService` protected by `BIND_VPN_SERVICE`, run as a foreground
service while connected, and protect the WireGuard transport socket from
routing back into its own VPN. The implementation must safely handle process
death, service restart, socket disconnects, repeated start/stop requests and
Android revoking VPN consent.

### Command behavior

- `pma run`: validate the existing Peerimeter config, send `START`, surface the
  Android consent flow when required, then report service/tunnel startup
  failures clearly. Preserve foreground command semantics while the app
  service owns the actual tunnel lifecycle.
- `pma daemon`: request persistent service operation and observe its state;
  do not rely on the proot daemon process staying alive to keep the tunnel up.
- `pma status`: query the app service and display disconnected, starting,
  connected, permission-required and unavailable states distinctly. The current
  app reports `permission_required` while VPN consent is pending; it does not
  expose a distinct `starting` state yet, so add that state if this distinction
  remains part of the CLI contract.
- `pma wg`: query real WireGuard peer state from the service. Do not fabricate
  data from the configured YAML.
- `pma stop`: stop only the Peerimeter tunnel owned by this integration.
- `native` backend: all commands retain their current platform-native paths.

Android permits only one active VPN interface per user/profile. The initial
implementation should support one Peerimeter tunnel and reject multiple
simultaneous configured networks with a clear explanation. It must not silently
replace another VPN. Document that starting this service may deactivate an
existing VPN such as Twingate.

### Implementation phases

#### 1. Environment and feasibility spike — partially complete

- Inspect the current app integration and socket server implementation.
- Record whether `TERMUX_APP__PACKAGE_NAME` is present in the shell and command
  contexts listed above, including its exact value.
- The earlier feasibility APK confirmed socket `PING` reachability from the
  proot process. Reconfirm it with the merged PR stack and record the exact
  device/app build when doing the final device test.
- PR #4 selects and integrates the WireGuard Android tunnel library; verify
  its API-level and license implications as part of app review and release.
- Verify the Android consent and foreground-service lifecycle on a physical
  device. Record the active-VPN conflict behavior.
- The automatic selector is already implemented in the agent; record whether
  the package marker is present in each actual shell/launcher context before
  relying on automatic selection in the released Nix-on-Droid profile.

#### 2. App-side VPN service and IPC — implemented in open PR #4; pending merge/device verification

- Add the VPN service, required manifest declarations and consent activity
  handling in the temporary Nix-on-Droid checkout.
- Add a dedicated local socket API with versioned request/response schemas.
- Add start, status, WireGuard status, stop and readiness operations.
- Add a distinct `starting` status for a pending consent/start flow; the current
  app reports `permission_required` during that period.
- Integrate a pinned WireGuard Android tunnel-library version; keep private
  material in memory where possible and redact it from all app/CLI logs.
- Start with one tunnel and provide deterministic cleanup on stop, failure,
  revocation and service destruction.
- Add JVM/unit tests for protocol parsing, validation, permission outcomes and
  lifecycle transitions; build the APK and perform a physical-device smoke
  test.

#### 3. Peerimeter CLI backend selection and IPC client — merged in agent PR #115; pending end-to-end verification

- Add parsing and validation for `PEERIMETER_WG_BACKEND`; use
  `TERMUX_APP__PACKAGE_NAME=com.termux.nix` to select `android-vpn` when no
  explicit backend is set, otherwise default to `native`.
- Keep the existing standard Linux build and select its backend at runtime;
  do not add a separate `GOOS=android` build.
- Add a Go IPC client with deadlines, protocol version negotiation, bounded
  messages, structured errors and no secret-bearing debug output.
- Adapt the Peerimeter configuration and key material to the app protocol
  without changing the existing native backend's behavior.
- Route `run`, `daemon`, `status`, `wg` and `stop` through the selected backend.
- Ensure Android-VPN selection fails closed when the app service is absent or
  incompatible; never fall back to Linux netlink.
- Add Go tests with a fake Unix socket server for selection, protocol errors,
  connection loss, retries where safe, and command behavior.
- Resolve the remaining lifecycle mismatch: clean agent shutdown currently
  calls `session.Close`, which sends a session-scoped `STOP` and stops the
  app-owned tunnel. If the tunnel must survive CLI exit, change Android session
  cleanup to detach without stopping it; preserve the explicit `pma stop`
  command's unscoped `STOP` behavior. Verify both paths on device.

#### 4. Packaging and end-to-end verification — in progress

- Use the standard `aarch64-linux` `pma` build in the Nix-on-Droid
  environment; no separate Android build is required.
- Verify automatic backend selection from the package-name marker and explicit
  `native`/`android-vpn` overrides.
- Verify on a physical Android device: first-time consent, start, app/service
  restart, `status`, `wg`, stop, revoked permission, absent app, malformed
  socket messages and coexistence/conflict with another VPN.
- Verify normal Linux behavior with the variable unset and with
  `PEERIMETER_WG_BACKEND=native` explicitly set.
- Document setup, permissions, limitations and troubleshooting in both
  repositories where appropriate.

### Security and compatibility requirements

- The app must reject socket clients unless Android peer credentials identify
  the Nix-on-Droid app UID; fail closed if client credentials are unavailable
  or do not match. The agent separately checks that the server UID matches its
  own effective UID. Do not treat an abstract socket name as a permission
  boundary.
- Validate network IDs, interface addresses, routes, peers and protocol
  versions on both sides. Never accept a request to execute arbitrary commands.
- Never write private keys or enrollment tokens to logs, crash reports, socket
  diagnostics or world-readable temporary files.
- Keep the VPN transport socket outside the VPN to prevent routing loops.
- Handle Android's single-VPN behavior explicitly and do not claim simultaneous
  operation with another VPN app.
- Preserve the native backend and its existing tests/builds unchanged when the
  new backend is not selected.

### Acceptance criteria

- [ ] The behavior of `TERMUX_APP__PACKAGE_NAME` is verified in each relevant
      Nix-on-Droid shell/launcher context and recorded.
- [ ] `TERMUX_APP__PACKAGE_NAME=com.termux.nix` selects `android-vpn` by
      default; other or missing values select `native` by default.
- [ ] `PEERIMETER_WG_BACKEND` accepts only `native` and `android-vpn` and
      overrides automatic selection in either direction.
- [ ] The standard Linux build runs in proot and selects either backend at
      runtime; no separate Android build is needed.
- [ ] `android-vpn` uses the app socket and fails clearly if the app service is
      absent, incompatible or permission is denied; there is no netlink fallback.
- [ ] `run`, `daemon`, `status`, `wg` and `stop` operate against the actual
      service-owned WireGuard tunnel.
- [ ] The tunnel survives CLI exit and is cleaned up when explicitly stopped
      or when the Android VPN service is revoked/destroyed.
- [ ] Private keys and tokens never appear in logs or diagnostics.
- [ ] The single-active-VPN limitation and one-tunnel initial scope are
      documented and enforced.
- [ ] Go unit tests, Android app tests/build, native Linux checks and physical
      device smoke tests pass; exact device/API level and commands are recorded.

### Known constraints and open decisions

- Whether `TERMUX_APP__PACKAGE_NAME=com.termux.nix` is exported into the
  Nix-on-Droid shell is unverified. Check and record it in interactive,
  non-interactive and launcher contexts before relying on automatic selection.
- The IPC transport is now the abstract Unix socket `peerimeter-vpn-v1`, and
  an earlier feasibility APK confirmed `PING` reachability from proot. Recheck
  reachability with the merged app build; full tunnel behavior is not yet
  verified on device.
- Review the exact WireGuard Android tunnel-library version, license and API
  level compatibility in app PR #4 before that dependency is released.
- Decide whether CLI `run` blocks until stop or returns after the service
  reports connected; preserve documented CLI semantics where practical.
- Decide how to map multiple Peerimeter networks to Android's one VPN
  interface after the single-network MVP is verified.

### References

- [Nix-on-Droid README](https://github.com/nix-community/nix-on-droid/blob/master/README.md)
  — app/proot overview and distinction from the Termux distribution.
- [Nix-on-Droid configuration options](https://nix-community.github.io/nix-on-droid/nix-on-droid-options.html)
  — session environment variables.
- [Android VPN developer guide](https://developer.android.com/develop/connectivity/vpn)
  and [VpnService API](https://developer.android.com/reference/android/net/VpnService.html)
  — consent, service lifecycle, TUN setup and active-VPN constraints.
- [WireGuard Android repository](https://github.com/WireGuard/wireguard-android)
  — Android tunnel library and userspace backend.
- [Nix-on-Droid app PR #3](https://github.com/zerosuxx/nix-on-droid-app/pull/3)
  — current local DNS-forwarder integration pattern and starting branch.
