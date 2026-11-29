# Peerimeter WireGuard backend for Nix-on-Droid

## Goal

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

## Implementation status (2026-11-29)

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
- The app-side WireGuard implementation is in the open
  [PR #4](https://github.com/zerosuxx/nix-on-droid-app/pull/4), based on the
  open DNS-forwarder [PR #3](https://github.com/zerosuxx/nix-on-droid-app/pull/3),
  which in turn is stacked on open [PR #2](https://github.com/zerosuxx/nix-on-droid-app/pull/2).
  PR #4 adds the app-owned VPN controller and WireGuard tunnel library, consent
  handling, foreground operation, tunnel cleanup, and live peer state. Its CI
  APK build passed. The app checks the connecting local socket client's UID
  against its own app UID. The full app PR stack is not merged yet.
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
#2 targets `master`, #3 targets `feat/termux-api`, and #4 targets
`feat/local-dns-forwarder`. Merge #2 into `master`; then retarget #3 to
`master` and merge it. Retarget #4 to `master` after #3 merges, then merge it.
Build/install the APK from the resulting `master` and finish physical-device
verification before calling the integration complete.

## Repositories and starting point

- Nix-on-Droid app repository: `zerosuxx/nix-on-droid-app`
- App work is currently split across the stacked PRs described above; base
  implementation branches are `feat/termux-api`, `feat/local-dns-forwarder`
  and `feat/wireguard-vpn`.
- Peerimeter CLI repository: `~/projects/peerimeter/peerimeter-agent`
- Keep commits and pull requests separate for the app and agent repositories.

The DNS forwarder in PR #3 and VPN service in PR #4 are separate app
integrations under `com.termux.nix`. The forwarder resolves DNS through
Android's resolver and custom hosts file; it is not the VPN tunnel transport.

## Backend selection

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

## Proposed architecture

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

## Command behavior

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

## Implementation phases

### 1. Environment and feasibility spike — partially complete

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

### 2. App-side VPN service and IPC — implemented in open PR #4; pending merge/device verification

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

### 3. Peerimeter CLI backend selection and IPC client — merged in agent PR #115; pending end-to-end verification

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

### 4. Packaging and end-to-end verification — in progress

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

## Security and compatibility requirements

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

## Acceptance criteria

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

## Known constraints and open decisions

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

## References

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
