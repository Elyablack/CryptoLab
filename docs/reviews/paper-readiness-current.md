# CryptoLab paper readiness

Review date: 2026-12-13  
Scope: research and public-data paper simulation only. The repository does not
permit live trading.

## Current assessment

The deployed paper service is operating normally. CryptoLab is not ready to
place real orders, and the active Rotation research strategy remains
`NO_CANDIDATE`.

## Verified VDS state

- The VDS runs application revision `38ae6a2593ef8a45ad80b9b2231e25c6b0bf94ba`.
  The current repository `main` was `6dedad70042f1cc1c205d894d55a343666045b18`;
  the changes in this review are newer and not yet deployed.
- The single paper container was running and healthy, with zero restarts.
  `paper health` passed at checkpoint 1200 with current data and successful
  reconciliation.
- The service uses public market data only. Telegram is disabled, no exchange
  private credentials are configured, and metrics bind to host loopback.
- UFW allows inbound SSH only. The backup timer is enabled.
- The VDS has two local SQLite snapshot sets and two encrypted offsite archives.
  The latest archive was restored to separate paths on both the workstation and
  VDS. Structural verification and deep paper reconciliation passed.
- The restored archive was about 12 hours behind the live session at the time
  of the drill. Its health check correctly rejected stale progress. Treat this
  as the measured backup recovery-point gap, not as zero data loss.

## Changes prepared in this revision

- Market database adoption now verifies column types, required `NOT NULL`
  constraints, and the complete composite key before changing `user_version`.
- Multi-symbol `paper status` recalculates reconciliation without appending a
  new durable revision.
- Exchange-provided retry delays are bounded. Excessive or non-finite delays
  fail without retrying before the server's requested time.
- The Compose service drops all Linux capabilities and disables privilege
  escalation.
- CI now smoke-tests the full CLI, paper subcommands, Compose configuration,
  and container build. GitHub Actions use pinned Node 24 releases and full
  commit SHAs.

## Remaining release and operations gates

1. Run CI and Security for this revision, then deploy the exact SHA using the
   manual paper deployment workflow. The live VDS has not received these code
   or Compose changes yet.
2. Verify the deployed container's `CapDrop` and `no-new-privileges` settings,
   then recheck paper health and perform a restart/recovery check on the VDS.
3. Configure and test an independently hosted monitor and an alert destination.
   The Prometheus scrape and alert rule files in the repository are not active
   monitoring until an external Prometheus/Alertmanager and delivery route are
   configured.
4. Measure end-to-end checkpoint and recovery time on the target VDS. The
   10,000-candle fail-closed session limit bounds growth, but development
   component timings are not a VDS recovery SLA.
5. Decide whether the observed roughly 12-hour backup freshness is sufficient
   for paper operations, or set a shorter backup interval and measure it again.

Until these gates pass, describe the deployment as a healthy paper service
with an unconfigured external alert route, not as fully independent operation.
