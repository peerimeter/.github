# Android (Nix-on-Droid) Endpoint Recovery Plan

## Goal

Enable endpoint recovery (`daemon`-side STUN candidate refresh, coordinated UDP hole punching, and startup revalidation) on the Termux / Nix-on-Droid `android-vpn` backend without stopping and restarting the active `VpnService` tunnel.

## Current Limitation

- The WireGuard control implementation currently under review in the `nix-on-droid-app` repository (PR branch `feat/wireguard-vpn`) communicates over the abstract Unix socket (`\x00peerimeter-vpn-v1`) using `PING`, `START`, `STATUS`, `WG`, and `STOP`. It does not yet support live peer endpoint updates.
- `androidVPNSession.Reconcile` (`internal/platform/backend_androidvpn.go`) rejects all configuration and endpoint changes (`"Android VPN configuration changes require stopping and restarting the tunnel"`) because the app does not yet support live peer endpoint updates on a running tunnel.
- As a result, `internal/cli/daemon.go` disables recovery (`canRecover := !platform.IsAndroidVPN(app.backend)`), leaving only passive `peerHealthTracker` observation and `PUT .../peer-health` reporting active on Android while `Recover` resolves to `unsupported`.
- `refreshCandidate` currently probes from an ephemeral UDP socket (`ProbeContext(..., 0, ...)`). That socket may receive a different NAT mapping from the WireGuard socket. `registerManagedEndpoint` can preserve an explicitly supplied `WireGuardEndpoint`, but an ephemeral STUN result cannot establish the WireGuard socket's external port.
- Peer-health reports currently omit the endpoint that the reporting peer's live WireGuard backend has learned for each peer. A recently authenticated packet from a node can reveal its translated public endpoint to the peer that received it, but the service does not yet use that observation in recovery offers.

## Correctness Requirements Before Enabling Recovery

### Idle peers with no verified handshake

When an endpoint has never completed a handshake, any increase in `SentBytes` without an increase in `ReceivedBytes` is evidence of unanswered outbound traffic, including small handshake retries and keepalives below the general idle-traffic allowance. After `trafficGrace()` elapses, report `degraded` with `unanswered_outbound_traffic`. Once a handshake verifies the endpoint, retain the existing higher traffic threshold so ordinary idle protocol traffic does not cause false degradation.

### Port-translating NAT and STUN source socket

- Prefer a peer-observed endpoint for an existing, recently authenticated path: the reporting node can report the live endpoint it sees for that peer, and the service can use it in recovery offers between that same pair. WireGuard updates peer endpoints from authenticated traffic, which exposes the NAT's translated source address to the receiver.
- Keep peer observations pair-scoped. Do not treat one peer's observed mapping as a global candidate for every remote, since endpoint-dependent NAT can produce different mappings per destination. Require a fresh report, current registered public keys for both nodes, a healthy path, and a recent verified handshake.
- The candidate's `WireGuardEndpoint` port must come from a trustworthy observation. `registerManagedEndpoint` must preserve an explicitly supplied `WireGuardEndpoint`; when it is absent, an existing prior-port value is only a last-known fallback for a separate ephemeral STUN probe, not a verified current mapping. Do not mark or present it as newly observed.
- Do not probe by binding a second socket to the active WireGuard `ListenPort`: the port is already owned, and socket reuse would not ensure that the STUN response is delivered to the probe. Do not silently stop and restart the active VPN tunnel to free the port.
- Peer observation can restore an existing path when at least one peer can complete an authenticated exchange. A first-contact path with no reachable observer still needs active-socket probing or another independently verified discovery mechanism; a separate ephemeral STUN socket is not sufficient under port-translating NAT.
- Prefer IPv4 STUN destinations for hostnames, with IPv6 fallback. An IPv6-capable device must still be able to publish an IPv4 candidate for IPv4-only peers. IPv6 literal STUN server addresses should use IPv6.
- STUN only observes a UDP mapping; it does not guarantee traversal through endpoint-dependent NAT, CGNAT, or firewalls.

## Implementation Steps

### 1. Extend the Nix-on-Droid App IPC Protocol (`peerimeter-vpn`)
- Add a new operation to the abstract socket protocol (e.g., `UPDATE_ENDPOINTS`, with version/capability signaling):
  - Input: `network_id`, `session_id`, and a list of `{public_key, endpoint}` updates.
  - Behavior: update only the specified peer endpoint(s) on the live WireGuard backend without restarting `VpnService` or the tun interface, and optionally trigger an immediate handshake/keepalive attempt.
  - Backward compatibility: return a clear `unsupported` error code on older app versions, and require supporting app versions to expose `capabilities: ["update_endpoints"]` in the `STATUS` response so `daemon` can detect support reliably.
- For first-contact peers without an authenticated peer observation, an app-side active-socket STUN capability remains a possible fallback. It must report the mapping for the WireGuard socket itself and preserve the running `VpnService`; probing a new ephemeral socket is not sufficient. Advertise this capability separately if implemented.
- Include each peer's live WireGuard endpoint in `STATUS` snapshots after roaming. Do not report the configured endpoint as a fresh observation when the runtime endpoint is unavailable.

### 2. Update the `peerimeter-agent` Backend (`internal/platform/backend_androidvpn.go`)
- In `androidVPNSession.Reconcile`:
  - When `desired` differs from `session.desired` **only** in peer `Endpoint` fields (network, interface, private key, addresses, and `AllowedIPs` remain unchanged), invoke `UPDATE_ENDPOINTS` instead of returning an error.
  - On success, update the endpoints in `session.desired`; on failure or timeout (where the app may have applied the new endpoint even though the response was lost), do not assume `session.desired` still matches the live tunnel—have `Reconcile` send `UPDATE_ENDPOINTS` idempotently (or reconcile against the live `STATUS` snapshot) so `Recover` rollback reliably restores the previous endpoint.
  - Non-endpoint configuration changes should continue to return `"Android VPN configuration changes require stopping and restarting the tunnel"` (or trigger a controlled restart).

### 3. Enable Recovery in `daemon` (`internal/cli/daemon.go`, `internal/agent/endpoint_recovery.go`)
- Replace the unconditional `canRecover := !platform.IsAndroidVPN(app.backend)` check with capability-based detection:
  - During `bootstrap` / `STATUS`, check whether the running app advertises `UPDATE_ENDPOINTS` support; if not, keep `canRecover = false` (safe fallback to the current `unsupported` audit behavior).
  - When supported, enable `revalidatePrevious`, `refreshCandidate`, and `runner.Recover`.
- Keep `refreshCandidate`'s separate-socket STUN result distinct from a WireGuard endpoint. Use a fresh peer observation for the specific recovery pair when available; under port-translating NAT, ephemeral STUN cannot discover the active WireGuard socket's mapped port.
- Verify that `sendRecoveryProbe` (in-tunnel UDP probe to `recoveryProbePort`) traverses the tun interface under Android `VpnService` and triggers a WireGuard handshake (or rely on `PersistentKeepalive` / `UPDATE_ENDPOINTS` to initiate it).
- Add `observed_endpoint` to peer-health paths. Populate it only when authenticated traffic established that exact live WireGuard path after the last configured endpoint change, and the handshake remains recent. If the endpoint changes before a new authenticated packet verifies it, omit the observation. This keeps the report tied to the actual WireGuard path rather than an unrelated STUN mapping or an older endpoint.
- In recovery offers, let a node use only its own fresh observation of the remote peer's endpoint. Validate that both registered keys still match, the path is healthy, and the observation is recent. Keep the report pair-scoped; do not rewrite the remote node's global registration candidate based on one observer.
- The service stores only the latest report per reporting node. A newer degraded report replaces the prior healthy report, so its endpoint observation is not used for recovery; recovery falls back to the registered candidate or omits the peer endpoint until a fresh healthy report arrives.

### 4. Testing and Validation
- **Agent unit/IPC tests** (`internal/platform/backend_androidvpn_linux_test.go`):
  - Test the `UPDATE_ENDPOINTS` success path, failure/`unsupported` handling, and the 65,536-byte message size limit using the mocked abstract socket server.
- **Physical device verification (Nix-on-Droid)**:
  - Verify across Wi-Fi <-> cellular transitions that `daemon` detects underlay/health changes, refreshes the STUN candidate, updates the peer endpoint live in the app without dropping the VPN, and restores `healthy` connectivity.
  - Under port-translating NAT, compare the reported candidate port with the mapping observed from the active WireGuard socket; verify that an ephemeral STUN socket is never presented as the WireGuard port.
  - Reboot one side under an endpoint-independent port-translating NAT. Verify that an outbound authenticated recovery exchange lets the receiving peer observe the new public IP:port, that it reports `observed_endpoint`, and that the service delivers that endpoint only to the reporting peer as a fresh recovery offer.
  - Verify IPv4 candidate discovery on a dual-stack device and IPv6 server fallback when IPv4 STUN is unavailable.
  - Verify low-rate unanswered handshake retries move a never-verified endpoint to `degraded` after its configured grace period, while idle traffic on a recently verified path remains healthy or unknown as specified.

Android recovery must remain disabled until the app advertises live endpoint updates and exposes runtime peer endpoints in `STATUS`. Peer-observed discovery can handle existing reachable peer pairs without active-socket STUN; first contact still needs an independent discovery path. Successful IPC unit tests alone do not prove NAT behavior or tunnel continuity.
