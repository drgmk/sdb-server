# Automated operations

This document records the intended maintenance workflow for an `sdb-server`
deployment. It is a runbook, not a replacement for the scheduler's saved
configuration: credentials, host-specific paths, and the live scheduler state
remain outside Git.

## Daily health review

The production deployment has a local Codex automation named **SDB server
health and repair**. It runs each day at 07:30 in the server's local timezone.
It reviews the three repositories and the running deployment without changing
application data in the normal case.

The review covers:

- the expected `sdf`, `sdb review`, Apache, fit-worker, and tunnel process
  topology, including stale PID files, duplicate service trees, zombies, and
  abandoned fitting processes;
- local and public route probes, authentication redirects, the Herschel
  redirect, and TLS validity;
- launchd state for the website, verified backup, and sampler-work cleanup
  jobs;
- host pressure and trend signals: load, memory pressure, swap, process RSS,
  CPU, disk/inode headroom, log growth, and export/work-tree growth;
- redacted, interval-bounded log summaries for backend failures, proxy errors,
  restarts, OOM signals, and tunnel reconnects;
- strict read-only SQLite quick checks, `sdf-index verify`, queue progress,
  import/export health, and current dirty targets;
- the current verified backup snapshot and its manifest/hash coverage; and
- Time Machine destination/configuration and inclusion of the authoritative
  databases and local snapshot root.

The automation keeps a local, non-versioned observation history at
`~/.codex/automations/sdb-server-health-and-repair/memory.md`. It records
baselines and transient operational details so a single high memory or swap
sample is not mistaken for a leak.

## Repair authority

The automation is deliberately conservative. It may perform only these repairs
without a new human decision:

1. Restart the complete `com.drgmk.sdb-server` launchd service once after two
   failed health checks, then verify recovery. It must not loop restarts.
2. Run `bin/backup` once if the most recent local snapshot is stale, the backup
   job failed, or the newest snapshot is incomplete. It verifies the new
   snapshot afterward.

It must not automatically kill processes, delete files, clean sampler work,
retry fit/import jobs, rebuild indexes, repair databases, alter configuration,
modify source, or perform Git/package operations. Those actions require a
reviewed diagnosis and an explicit decision.

## Backup expectations

`bin/backup` is the fast recovery layer for corruption and operator error. Its
current manifest is defined by the script and `config/server.conf`; do not
duplicate a fixed file list in monitoring instructions. At minimum, the
currently configured authoritative `sdb` database, `sdf-operator.sqlite`,
assets, credentials, and applicable SDB/SDF/deployment configuration must be
covered and verified.

Older retained snapshots can legitimately predate a newly added manifest item.
When the newest snapshot is complete and verified, report that as a normal
retention transition with its expected roll-off date; do not treat it as a
current backup failure or rerun a backup solely for that reason.

Time Machine (or an equivalent incremental off-machine service) is the
disk-loss recovery layer. Check it separately from local snapshot freshness.
A temporarily unmounted network destination, an inaccessible share root, or a
process lacking Full Disk Access makes backup recency *unknown*; it does not by
itself prove that off-machine protection is missing. Conversely, an absent
network destination, excluded authoritative paths, a reliable stale timestamp,
or persistent hard backup errors need attention.

## Monitoring rules that avoid false alarms

- Use `sqlite3 -readonly` or an immutable read-only URI for active databases.
  Never open abandoned `.sdf-index-*.sqlite` scratch indexes: even a nominally
  read-only SQLite open can recover and modify them. Inspect their metadata
  only.
- Restore a controlled `PATH`, or use absolute command paths, after sourcing
  `bin/common`; a host configuration may otherwise hide standard utilities.
- Parse Apache timestamps into numeric date/time values before applying an
  interval filter. Raw bracketed log timestamps are not lexically sortable
  across months.
- Separate generic vulnerability/WordPress scans from genuine application-route
  misses when aggregating 404s. Do not expose raw access or authentication log
  records in reports.
- Treat a tunnel reconnect burst as informational if it is followed by a
  successful registration and public probes pass. Escalate only persistent
  reconnects or user-visible route failures.
- Retained zero-byte fit locks, old partial exports, historical nonzero launchd
  exits, and metadata-stable scratch files are historical context. Escalate
  only if their count, timestamps, or current service behavior changes.

## Maintenance jobs

The normal daily schedule is (Codex can be weekly, daily is probably overkill):

| Local time | Job | Purpose |
| --- | --- | --- |
| 03:15 | `com.drgmk.sdb-backup` | Create a verified retained snapshot. |
| 04:15 | `com.drgmk.sdb-cleanup` | Remove eligible superseded sampler work. |
| 07:30 | Codex health review | Verify service, host, data, backups, and public availability. |

The cleanup review compares the eligible and actually removed counts. It flags
new lock/mtime side effects, but does not remove old locks or sampler work
itself. See [the main README](../README.md#sampler-work-cleanup) for retention
semantics and the commands for inspecting launchd and cleanup logs.

## Changing the automation

Treat the live Codex automation and this runbook as a pair. When changing the
schedule, checks, or repair authority:

1. update the live automation;
2. update this document in the same operational change; and
3. preserve the automation's `memory.md` history unless it contains sensitive
   material that needs a separate retention decision.

The automated report should lead with `HEALTHY`, `DEGRADED`, or `DOWN`.
`DEGRADED` is reserved for a current actionable fault or material protection
gap, not normal retention transitions, recovered transient tunnel events, or
known observability limitations.
