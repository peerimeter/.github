# Dynamic WireGuard Endpoint Health and Recovery Plan

## Goal

Keep managed WireGuard peers connected when a node's public IP address or NAT
UDP port changes, and report whether the currently configured peer path has
actually worked. The agent must distinguish a STUN-observed candidate endpoint
from an endpoint verified by WireGuard traffic.

This work remains direct WireGuard only. It does not add a relay, TURN, or a
claim that every NAT/firewall combination can be traversed.

## Current behavior and observed failure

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

## Design principles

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

## Recommended architecture

### Endpoint observation, exchange, and verification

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

### Health model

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

### UDP hole punching and recovery trigger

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

## Service contract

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

### Audit trail for agent sync and peer coordination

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

## Implementation phases

### Phase 1 — Health semantics and test seams

- Define health classification from handshake age, traffic counters, and
  keepalive configuration.
- Add a deterministic clock and fake runtime snapshots for unit tests.
- Add status fields for endpoint observation and health without exposing
  private keys or enrollment tokens.
- Verify idle peers remain `unknown` and do not trigger recovery.
- Define the structured event schema and correlation IDs for agent sync,
  endpoint changes, pairing attempts, peer verification, and health changes.

### Phase 2 — Candidate endpoint refresh and coordination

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

### Phase 3 — Health-triggered recovery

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

### Phase 4 — Native and NAT validation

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

## Acceptance criteria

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

## Risks and open decisions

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

## Out of scope

- TURN, relay, or guaranteed NAT traversal.
- Declaring raw UDP port scans or STUN observations as proof that WireGuard is
  reachable.
- Restarting every interface on every scheduled sync.
- Automatically changing a static/offline peer's endpoint through the service.

## References

- [WireGuard: Known Limitations](https://www.wireguard.com/known-limitations/)
  describes authenticated roaming and endpoint updates from received packets.
- [WireGuard: Quick Start](https://www.wireguard.com/quickstart/) documents
  `PersistentKeepalive` as a way to keep a NAT/firewall mapping alive.
- [RFC 8489: STUN](https://www.rfc-editor.org/rfc/rfc8489.html) says STUN can
  discover a mapped address and assist traversal, but is not traversal by
  itself.
- [RFC 5128: P2P Communication across NATs](https://www.rfc-editor.org/rfc/rfc5128.html)
  describes UDP hole punching and its failure with endpoint-dependent NATs.
