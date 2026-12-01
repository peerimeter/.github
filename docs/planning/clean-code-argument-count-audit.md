# Clean Code Argument Count Audit (F1: >3 Arguments)

Audit of functions and methods with more than 3 parameters across the Peerimeter codebase, categorized by priority and separated into production code and test helpers.

## Methodology & Criteria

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

## Summary (Production Code)

| Repository | High (8+) | Medium (6–7) | Low (4–5) | Total |
| --- | ---: | ---: | ---: | ---: |
| `peerimeter-agent` | 8 | 14 | 78 | **100** |
| `peerimeter-service` | 0 | 3 | 13 | **16** |
| `peerimeter-dashboard` | 0 | 0 | 3 | **3** |
| **Total** | **8** | **17** | **94** | **119** |

Separate **Test Helpers** total: **10** (`peerimeter-agent`: 9, `peerimeter-service`: 1, `peerimeter-dashboard`: 0).

## High Priority (8+ arguments)

Strong candidates for parameter objects (`Options` / `Params` / `Deps` structs) or responsibility splitting.

### `peerimeter-agent` (8)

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

## Medium Priority (6–7 arguments)

Good candidates for grouping related parameters into cohesive structs.

### `peerimeter-agent` (14)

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

### `peerimeter-service` (3)

| Args | Symbol | Location | Signature |
| ---: | --- | --- | --- |
| 7 | `NewWithAuth` | `internal/api/api.go:60` | `(key, publicURL string, store ConfigStore, logger *slog.Logger, requireHTTPS bool, authOptions AuthOptions, corsAllowedOrigins ...string)` |
| 6 | `New` | `internal/api/api.go:56` | `(key, publicURL string, store ConfigStore, logger *slog.Logger, requireHTTPS bool, corsAllowedOrigins ...string)` |
| 6 | `RegistrationEvents` | `internal/noderegistration/endpoint.go:61` | `(networkID, nodeID, syncID string, previous, current json.RawMessage, now time.Time)` |

## Low Priority (4–5 arguments)

Includes idiomatic Go functions taking `context.Context` (`[ctx]`) as first parameter; review 5-argument functions and non-`ctx` 4-argument functions first.

### `peerimeter-agent` (78)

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

### `peerimeter-service` (13)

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

### `peerimeter-dashboard` (3)

| Args | Symbol | Location | Signature |
| ---: | --- | --- | --- |
| 4 | `createClient (anonymous factory)` | `src/api.ts:85` | `(baseURL, key, authModeOrAllowInsecureHTTP, allowInsecureHTTP)` |
| 4 | `drawEdge` | `src/ui/PeerHealthGraph.tsx:178` | `(context, edge, width, height)` |
| 4 | `refresh` | `src/ui/useDashboardController.ts:175` | `(client, networkID, isCurrent, knownNetworks)` |

## Test Helpers (Separate)

Test helper functions with more than 3 parameters (all in Go `*_test.go` files, 4–5 parameters including `t *testing.T`).

### `peerimeter-agent` (9)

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

### `peerimeter-service` (1)

| Args | Symbol | Location | Signature |
| ---: | --- | --- | --- |
| 4 | `newTestAPIWithHTTPS` | `internal/api/api_test.go:23` | `(t *testing.T, publicURL string, requireHTTPS bool, corsAllowedOrigins ...string)` |
