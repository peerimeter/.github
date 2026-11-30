# Android (Nix-on-Droid) Endpoint Recovery Plan

## Goal

Enable endpoint recovery (`daemon`-side STUN candidate refresh, coordinated UDP hole punching, and startup revalidation) on the Termux / Nix-on-Droid `android-vpn` backend without stopping and restarting the active `VpnService` tunnel.

## Current Limitation

- `peerimeter-agent` currently communicates with the Nix-on-Droid app over an abstract Unix socket (`\x00peerimeter-vpn-v1`) using only `START`, `STATUS`, and `STOP`.
- `androidVPNSession.Reconcile` (`internal/platform/backend_androidvpn.go`) rejects all configuration and endpoint changes (`"Android VPN configuration changes require stopping and restarting the tunnel"`) because the app does not yet support live peer endpoint updates on a running tunnel.
- As a result, `internal/cli/daemon.go` disables recovery (`canRecover := !platform.IsAndroidVPN(app.backend)`), leaving only passive `peerHealthTracker` observation and `PUT .../peer-health` reporting active on Android while `Recover` resolves to `unsupported`.

## Implementation Steps

### 1. Extend the Nix-on-Droid App IPC Protocol (`peerimeter-vpn`)
- Add a new operation to the abstract socket protocol (e.g., `UPDATE_ENDPOINTS`, with version/capability signaling):
  - Input: `network_id`, `session_id`, and a list of `{public_key, endpoint}` updates.
  - Behavior: update only the specified peer endpoint(s) on the live WireGuard backend without restarting `VpnService` or the tun interface, and optionally trigger an immediate handshake/keepalive attempt.
  - Backward compatibility: return a clear `unsupported` error code on older app versions, and require supporting app versions to expose `capabilities: ["update_endpoints"]` in the `STATUS` response so `daemon` can detect support reliably.

### 2. Update the `peerimeter-agent` Backend (`internal/platform/backend_androidvpn.go`)
- In `androidVPNSession.Reconcile`:
  - When `desired` differs from `session.desired` **only** in peer `Endpoint` fields (network, interface, private key, addresses, and `AllowedIPs` remain unchanged), invoke `UPDATE_ENDPOINTS` instead of returning an error.
  - On success, update the endpoints in `session.desired`; on failure or timeout (where the app may have applied the new endpoint even though the response was lost), do not assume `session.desired` still matches the live tunnel—have `Reconcile` send `UPDATE_ENDPOINTS` idempotently (or reconcile against the live `STATUS` snapshot) so `Recover` rollback reliably restores the previous endpoint.
  - Non-endpoint configuration changes should continue to return `"Android VPN configuration changes require stopping and restarting the tunnel"` (or trigger a controlled restart).

### 3. Enable Recovery in `daemon` (`internal/cli/daemon.go`, `internal/agent/endpoint_recovery.go`)
- Replace the unconditional `canRecover := !platform.IsAndroidVPN(app.backend)` check with capability-based detection:
  - During `bootstrap` / `STATUS`, check whether the running app advertises `UPDATE_ENDPOINTS` support; if not, keep `canRecover = false` (safe fallback to the current `unsupported` audit behavior).
  - When supported, enable `revalidatePrevious`, `refreshCandidate`, and `runner.Recover`.
- Verify that `refreshCandidate`'s separate-socket STUN mapping (`WireGuardEndpoint` built from the observed public IP and `ListenPort`/prior port) actually reaches the Android app's WireGuard socket; document that under cellular/CGNAT or endpoint-dependent NAT where the app's WireGuard socket receives a different external port, separate-socket STUN cannot discover it without app-side active-socket probing.
- Verify that `sendRecoveryProbe` (in-tunnel UDP probe to `recoveryProbePort`) traverses the tun interface under Android `VpnService` and triggers a WireGuard handshake (or rely on `PersistentKeepalive` / `UPDATE_ENDPOINTS` to initiate it).

### 4. Testing and Validation
- **Agent unit/IPC tests** (`internal/platform/backend_androidvpn_linux_test.go`):
  - Test the `UPDATE_ENDPOINTS` success path, failure/`unsupported` handling, and the 65,536-byte message size limit using the mocked abstract socket server.
- **Physical device verification (Nix-on-Droid)**:
  - Verify across Wi-Fi <-> cellular transitions that `daemon` detects underlay/health changes, refreshes the STUN candidate, updates the peer endpoint live in the app without dropping the VPN, and restores `healthy` connectivity.
