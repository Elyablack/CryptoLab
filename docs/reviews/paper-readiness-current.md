# CryptoLab paper readiness

Review date: 2026-12-14
Scope: research and public-data paper simulation only. The repository does not
permit live trading.

## Current assessment

The deployed paper service is operating normally. CryptoLab is not ready to
place real orders, and the active Rotation research strategy remains
`NO_CANDIDATE`.

## Verified VDS state

- The VDS and repository `main` run revision
  `1b3564a98a200659e2f043380f9a8d85ba88a5bf`.
- CI and Security passed for that revision, and the manual paper deployment
  workflow completed successfully.
- The single paper container was recreated from the pinned image and returned
  healthy with zero restarts. Startup logs confirm recovery from durable state.
  `paper health` passed at checkpoint 1201 with current data and successful
  reconciliation.
- The running container has `CapDrop=["ALL"]`,
  `no-new-privileges=true`, 512 MiB memory and one CPU limit. Metrics remain
  bound to host loopback.
- The service uses public market data only. Telegram notifications are enabled
  for the configured chat; Telegram API accepted startup and recovery events.
  No exchange private credentials are configured, and metrics bind to host
  loopback.
- UFW allows inbound SSH only. The backup timer is enabled.
- The backup timer runs every two hours with persistent catch-up. A fresh
  backup completed at 2026-12-14 08:07:35 UTC; exactly two local snapshot sets
  and two encrypted offsite archives were retained on `admin`. Both database
  backups passed structural verification. Read-only health checks against the
  latest snapshot and live session both reported checkpoint 1217 and zero
  observed checkpoint lag.
- A timed offsite recovery drill on the VDS took 40.7 seconds from fetching the
  latest encrypted archive through reaching healthy current paper progress.
  The restored state and market databases passed integrity checks; an isolated
  run backfilled five candle sets and reached the live checkpoint with zero
  fills. The production container and databases were not changed. This is one
  measured drill, not an SLA.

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

## Monitoring and remaining operations gates

1. A credential-free GitHub Actions workflow probes the public SSH endpoint
   and Telegram API. The intentional [failure test](https://github.com/Elyablack/CryptoLab/actions/runs/49590912086)
   delivered an email to the connected Gmail inbox on 2026-12-15 at 16:34 UTC.
   The scheduled run at 04:57 UTC passed both probes. Only one scheduled run
   was observed before the cron minutes were refreshed on 2026-12-15. The next
   scheduled run still needs verification. GitHub can delay or drop scheduled
   events, so the 15-minute cadence is not yet demonstrated and is not an SLA.
2. The workflow does not yet inspect the paper process or checkpoint. A
   restricted read-only SSH monitor identity and key would be needed for that;
   provisioning and storing that key in GitHub was rejected by the automated
   approval review. No such access was added.
3. Backup freshness was re-evaluated at the latest successful run: checkpoint
   lag was zero and retention counts were two local plus two offsite. This is a
   point-in-time measurement; continue checking the latest archive timestamp
   against live checkpoint and the chosen two-hour schedule.

Until notification delivery and application-level external checking are
verified, describe the deployment as a healthy paper service with partial
external monitoring, not as fully independent operation.
