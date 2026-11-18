# Features and Interface

## Backup inventory

BackupCheckup reads Home Assistant's native backup inventory and distinguishes regular automatic and manual backups from small technical app-update snapshots. It evaluates:

- date and age of the newest regular backup,
- automatic or manual origin,
- reported completeness and failed components,
- size and change compared with a backup of matching origin and scope,
- available storage agents and copies of the newest backup,
- native backup-manager and automatic-schedule state,
- locally observed automatic successes and failures.

**Refresh backup data** only reloads the lightweight inventory. It does not download or fully scan a backup.

## Central status and recommendation

`sensor.backup_checkup_status` reports the highest-priority current problem, such as no backup, stale, incomplete, storage error, or integrity failure. Every simultaneous cause remains available in attributes and dedicated binary sensors.

`sensor.backup_checkup_recommendation` turns the primary state into a useful next action, such as creating a backup, checking the schedule, repairing storage, reviewing backup contents, or replacing a failed recovery point.

## Health Score

The deterministic Health Score ranges from 0 to 100 and explains every deduction through these attributes:

- `deductions`: deductions actually applied,
- `component_deductions`: applied deduction by cause group,
- `raw_deductions`: every detected candidate,
- `suppressed_correlated_deductions`: related symptoms not counted twice,
- `score_version`: calculation-model version.

Related symptoms are correlation-aware. A storage outage can cause a storage error, missing location, and insufficient redundancy at the same time; only the strongest deduction in that cause group affects the score. Independent problems can still combine.

| Condition | Typical deduction |
| --- | ---: |
| No backup | 100 |
| Corrupt or unreadable backup | 60 |
| Backup manager unavailable | 50 |
| Stored checksum changed | 40 |
| Stale backup | 20 / 25 / 35 depending on severity |
| Incomplete backup | 25 |
| Latest automatic backup failed | 20 |
| Storage error | 20 |
| Suspicious size | 15 |
| Insufficient redundancy | 15–25 |
| Automatic backup overdue | 15 |
| Integrity warning | 11 |
| Schedule missing or overdue | 10 |
| Observed success rate below 95 / 80 / 60% | 5 / 12 / 20 |
| Consecutive automatic failures | 5 each, maximum 15 |

## Size and history analytics

BackupCheckup uses only backups inside the configured analytics window. Sizes are compared only when origin and backup scope match, preventing a manual partial backup from being compared with a complete automatic backup.

It calculates size trend, average comparable size, longest observed gap, automatic success rate, and consecutive automatic failures. This is a bounded local observation history, not unlimited long-term statistics.

## Check backup protection

**Check backup protection** is the central non-destructive verification. It selects the newest regular backup, prefers an available local copy, and otherwise uses another reachable native storage agent.

The structural phase:

1. checks expected size and free space in the staging directory,
2. downloads the selected copy,
3. calculates SHA-256,
4. decrypts protected backups with credentials supplied by Home Assistant,
5. validates metadata, paths, and archive boundaries,
6. completely reads all nested archives and regular files,
7. optionally checks the included SQLite database,
8. stores only bounded evidence and removes temporary data.

Every folder a Home Assistant backup can include is supported: Share, SSL, Media, and **Local apps/add-ons**. Home Assistant lists the last one as `addons/local` in the backup metadata, and its archive is named `addons_local`.

**Valid** proves structural readability, not the availability of every external dependency. **Valid with warnings** means the archive was completely readable but a non-blocking inconsistency was detected. **Aborted** means a configured safety limit stopped the check and does not prove corruption.

The older **Verify latest backup** action and button remain as compatibility aliases for the same protected pipeline.

### Integrity warnings

The `warnings` attribute of `sensor.backup_checkup_integrity_status` lists fixed
codes. Any warning turns **Valid** into **Valid with warnings**; none of them
means the archive is corrupt. The panel names them next to the warning count.

| Warning | Meaning |
| --- | --- |
| `checksum_changed` | The same backup has a different SHA-256 than at its last check. |
| `storage_copy_size_mismatch` | The storage locations report different sizes for the same backup. |
| `reported_size_mismatch` | The downloaded copy has a different size than its storage location reported. |
| `alternate_storage_copy_used`, `storage_copy_verification_failed` | Another copy of the backup failed and a second location was verified instead. |
| `unexpected_inner_archives_<n>` | The backup contains inner archives that its metadata does not declare. |
| `archive_links_unsafe` | Since 3.2.3. The backup contains a symbolic or hard link with an unsafe target. |
| `archive_members_skipped` | Since 3.2.3. The backup contains special files such as FIFOs or device nodes. |

A link target is **safe** when it is relative, not empty, and stays inside the
archive after it has been resolved from the folder of the link. It may only
climb with leading `..` segments (`../../deps/x` is fine, `x/../..` is not),
because a named segment could itself be a link. Absolute targets such as
`/etc/passwd` and targets that leave the archive such as `../../../etc/passwd`
are **unsafe**. An entry stored below a link is rejected as an unsafe path by
both sides, because extracting it would write through the link.

Links are common in Home Assistant configurations and a safe link raises no
warning. Entries that are neither files nor directories are never counted in
`file_count`. The [Runtime Runner](Runtime-Runner#archive-member-policy)
applies exactly the same policy when it extracts the backup.

## SQLite database verification

Deep verification temporarily extracts the included Home Assistant database and runs SQLite `PRAGMA integrity_check`. This requires additional time and temporary space. The production database is never opened or modified.

## Repair issues

When enabled, BackupCheckup synchronizes Home Assistant Repairs for important conditions such as missing, stale, incomplete, or non-redundant backups, storage failures, integrity problems, and failed temporary cleanup. Resolving a problem removes the corresponding Repair.

After a Home Assistant restart, health repair issues are synchronized only once Home Assistant has started plus a fixed 120 seconds, so storage agents that register late during the start phase do not create Repairs that resolve themselves.

## Mobile notifications

Localized messages are sent to selected Companion App targets when an active problem group first appears or changes. An unchanged condition is not resent at every poll. An optional recovery message is sent when all previously reported problems are resolved.

Starting with 3.2.2 two delays protect against false alarms. After a Home Assistant restart, notifications wait until Home Assistant has started plus 120 seconds, because storage agents of other integrations register during the start phase. A newly detected problem is then confirmed by a second check about 3 minutes later before it is pushed, so a short storage or network dropout does not produce a problem/resolved pair.

Recovery messages and the test notification are sent immediately. Entity states are not delayed; the sensors show the current snapshot the whole time, and only the push notification waits. Both delays are fixed constants and cannot be configured.

## Privacy-safe live log

The optional activity journal shows steps such as inventory refresh, download, extraction, database checking, status changes, notifications, and runner stages. It stores fixed action, outcome, and error codes instead of backup names, paths, tokens, or passwords.

The bounded journal can remain memory-only or be persisted for 1–30 days. Administrators can filter, export, and clear it.

## Live progress

Starting with 3.2.0 both long-running jobs report a single, typed progress model
instead of a percentage derived from log entries.

The structural check is divided into eight steps: prepare, select copy,
download, read archive, inner archives, database check, evaluate, and clean up.
The isolated runtime test uses seven: prepare runner, upload backup, unpack
backup, start Home Assistant, wait for response, clean up runner, and finish.
Every step carries a fixed weight; the overall percentage is the sum of the
finished steps plus the measured share of the running one.

Measured steps report real counters. The download and the archive scan report
bytes, the inner-archive step reports processed archives, and the runner reports
the uploaded and unpacked bytes. The overall percentage therefore rises
continuously while the archive is read.

### Steps that cannot be measured

Some work provides no measurable amount: SQLite's `PRAGMA integrity_check`
returns a single answer, and a starting Home Assistant instance is opaque until
it responds. These steps are shown as **indeterminate**: the bar pulses, the
percentage stays at the start of that phase, and the card shows how long the
step has been running and when the last sign of life arrived. No percentage is
estimated from elapsed time.

If no sign of life arrives for more than 30 seconds the timing line turns
yellow, after two minutes red. The job itself keeps running until its configured
timeout.

A failed, aborted, or inconclusive job keeps the position it really reached. The
bar never jumps to 100 % to signal that something ended.

### Live log and progress

Progress reaches the activity journal at most once per completed tenth of a
measured step, so a multi-hour check can no longer flood the bounded buffer. The
log tab hides these progress records by default; the **Hide progress** filter
shows them. While a check runs, the log tab offers a shortcut back to the live
card on the overview.

## Sidebar panel

The optional panel contains four sections:

- **Overview:** hero with Health Score and the two main actions, three equal
  status cards for Backups, Integrity check, and Runner & restore test, then
  problems, recommendation, storage locations, and collapsible health details
- **Recovery:** Recovery Score, evidence level, risks, inventory comparison, one
  combined protection check with a structure and a runtime section, preparedness,
  and emergency plan
- **Settings:** every integration option for administrators
- **Live log:** filterable activity events and export

Both check cards show the live block described above while a job runs, and the
last result when none does. The runner card additionally shows whether the
optional runner answers, its version, a **Runner 4 recommended** chip when an
older runner is connected, and a **Check now** button.

On a narrow screen the panel shows a menu button that opens the Home Assistant
sidebar, and the tab bar scrolls instead of widening the page.

The panel is an additional interface. Monitoring continues when it is disabled.

## Diagnostics download

Open **Settings → Devices & services → BackupCheckup → three-dot menu → Download diagnostics**. The sanitized report contains configuration, counts, states, and verification evidence. Backup names and IDs, contents, passwords, and selected notification entity IDs are excluded.

