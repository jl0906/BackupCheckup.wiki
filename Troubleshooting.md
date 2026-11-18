# Troubleshooting

## Integration cannot be found

1. Confirm `/config/custom_components/backup_checkup/manifest.json` exists.
2. Remove any accidental extra directory level from the release archive. `backup_checkup.zip` (3.2.3 and newer) contains the integration files directly; `manifest.json` must end up in `backup_checkup` itself.
3. Restart Home Assistant completely.
4. Clear the browser cache if necessary and search again under **Add integration**.
5. Confirm Home Assistant 2026.3.0 or newer is installed.

## Panel is black or missing

1. Confirm **Show sidebar panel** is enabled.
2. Restart Home Assistant after the update.
3. Reload the browser with `Ctrl+F5` or clear the Companion App cache.
4. For manual installs, replace the complete integration directory.
5. In browser network tools, confirm the versioned `backup-checkup-panel` module returns HTTP 200.

For 3.2.1, the working module URL ends in `backup-checkup-panel-3.2.1-r1.js`
and defines `backup-checkup-panel-v3-2-1-r1`. If an older module is still
shown, replace the complete integration directory, restart Home Assistant, and
reload the browser or Companion App.

The integration continues monitoring even if the panel fails to render.

## No backups or backup manager unavailable

Open Home Assistant's native backup page. If it also has no data, the issue is outside BackupCheckup. Check the Backup integration, Supervisor, and storage agents, then restart Home Assistant if the manager remains unavailable.

## Backup is reported as stale

Age uses complete 24-hour periods. Inspect the exact timestamp in attributes or an Expert timestamp sensor. A newer complete manual backup can temporarily cover an overdue automatic backup, while schedule problems remain visible separately.

## Redundancy warning despite multiple backups

Redundancy applies to copies of the **newest regular backup**, not arbitrary old files. Confirm the same newest backup is present on the required number of reachable agents.

## Suspicious backup size

Automatic checking compares only backups with matching origin and scope. Check whether contents were removed or whether a technical app-update snapshot is involved. In fixed mode, verify the configured minimum.

## Integrity states

### `password_required`

Home Assistant could not supply the correct password. Check the Emergency Kit or backup password in native backup settings. BackupCheckup does not store a separate password.

### `corrupt`

Metadata, an outer or inner archive, a file, or the SQLite check failed. Keep the file for diagnosis, check a copy from another location, create and verify a new backup, and do not rely on the failed file as the only recovery point.

#### Integrity check reports "Archive invalid" / corrupt right after the download

Up to 3.2.5 a backup that includes the folder **Local apps/add-ons** was
reported as `corrupt` with the reason **Archive invalid** a few seconds after
the download, and the log showed `error_type=KeyError`. Home Assistant stores
this folder as `addons/local` in the backup metadata, and the structural
verification rejected every folder name that contains a slash. The backup
itself was intact.

This is fixed in 3.2.6. On 3.2.5 and older, deselect the folder
**Local apps/add-ons** when creating the backup, or update the integration.

From 3.2.6 on, the log line of a rejected copy ends with the internal reason
code, for example `error_type=KeyError reason=backup_metadata_missing`, and
the live log shows the same code as **Detail**. The code never contains paths
or names. The most common codes:

| Code | Meaning |
| --- | --- |
| `backup_metadata_missing` | The backup contains no `backup.json`. It is incomplete or its creation or upload was interrupted. |
| `missing_expected_archives_count_N` | `N` add-ons or folders are listed in the metadata, but their archives are not in the backup. |
| `database_path_invalid` | The Home Assistant database inside the backup is not a regular file at its expected path. |
| `database_duplicate` | The backup contains the Home Assistant database more than once. |
| `backup_metadata_folders_invalid` | The metadata lists a folder name that is not a safe relative name. |

A foreign error without such a code, for example from the archive library, is
logged with its error type only.

### `unreadable`

Download or opening failed. Check reachability, permissions, free space in the verification staging directory, and the native storage agent. This result does not necessarily prove archive corruption.

The code `temporary_storage_unavailable` means the private working directory could not be created inside the staging directory. Check that the configured staging directory still exists and is writable, or clear the setting to return to the automatic location.

### `valid_with_warnings`

All archives were readable, but a non-blocking inconsistency was detected. Inspect the fixed warning codes in attributes or sanitized diagnostics.

Since 3.2.3 two warnings describe entries that a restore would not reproduce:

- `archive_links_unsafe`: the backup contains a symbolic or hard link whose
  target is absolute or points outside the archive. The link is not followed
  and the Runtime Runner skips it.
- `archive_members_skipped`: the backup contains special files such as FIFOs or
  device nodes. They carry no data and are skipped.

Ordinary relative links, for example a `custom_components` folder linked to a
development checkout, are accepted without a warning. See
[Features and Interface](Features-and-Interface#integrity-warnings) for the
full list.

### `aborted`

A safety boundary stopped the check. Common codes:

- `download_size_limit`: confirm expected size, then increase the download limit if justified,
- `expanded_size_limit`: investigate unexpected expansion,
- `archive_member_limit` or `metadata_size_limit`: investigate unusual archive structure and create a new backup,
- `insufficient_free_space`: the verification staging directory cannot hold a complete copy of the backup plus a safety reserve (1 GB up to 10 GB, depending on disk size). Free space on that disk, point the **Verification staging directory** at a larger disk, or disable database verification. Releases before 3.1.0 staged in the Core container's `/tmp`, which Home Assistant OS keeps in RAM; update if you still see this on a system with plenty of disk space,
- `verification_timeout` or `database_timeout`: check storage performance and load, then deliberately raise the timeout.

An aborted result does not prove corruption.

## Manual check is unavailable

Only administrators can start it. A regular backup must exist, no other check may be running, the configured cooldown must have expired, and the native backup manager must not be creating, receiving, or restoring a backup. While Home Assistant creates, receives, or restores a backup the request is refused with a clear message; automatic checks simply retry on the next refresh.

## Verification skipped with `backup_in_progress`

BackupCheckup never stages a verification copy while Home Assistant's backup
manager works on a backup. Exactly three manager states block a check:

- `create_backup`: a backup is being created,
- `receive_backup`: an uploaded backup is being received,
- `restore_backup`: a backup is being restored.

Manual and simulation requests are refused, and automatic checks retry on the
next refresh. The activity log entry (`integrity_check_request` or
`integrity_check_schedule`, outcome `skipped`) shows the **Backup manager
state** that caused the skip. Wait until the native backup page no longer shows
the operation, then start the check again.

Directly after a restart the manager reports `blocked` until Home Assistant has
finished starting. BackupCheckup 3.1.0 to 3.2.0 treated this start phase like a
running backup and skipped checks with `backup_in_progress` although no backup
was running. This was a bug and is fixed in 3.2.1: `blocked` no longer blocks
verification. As before, `idle`, `unknown`, and `unavailable` do not block it
either.

## Staging directory is rejected

The optional staging directory must be an absolute path to an existing, writable real directory. Symbolic links, files, the configuration root, `.storage`, `backups`, and `tmp_backups` are rejected. Create the directory first, then enter its path. Leave the field empty to return to the automatic location `.cache/backup_checkup` inside the configuration directory.

## Database verification fails

Create and verify a new backup, then investigate Recorder and production database health. The check runs against a temporary copy and cannot damage the original database.

## Temporary data could not be removed

BackupCheckup creates a Repair. Check filesystem permissions and disk errors, then restart Home Assistant. Startup cleanup removes only old, unambiguously named BackupCheckup temporary directories.

## Notification test button is unavailable

Enable mobile notifications and select at least one enabled Companion App `notify` entity. Disabled, removed, or unrelated notification services are rejected.

## Sidebar cannot be opened on a phone

Open the panel and tap the menu button at the top left. In a narrow layout the
panel renders it next to the BackupCheckup icon; it opens the Home Assistant
sidebar without an edge swipe.

If the swipe gesture itself does not work, check that the page does not scroll
sideways: at 360 pixels width `document.scrollingElement.scrollWidth` must not
be larger than `clientWidth`. Verify it in the browser developer tools with the
device toolbar set to 360 × 800:

```js
document.scrollingElement.scrollWidth <= document.scrollingElement.clientWidth
```

The expected result is `true`. A `false` result means another card or dashboard
element is wider than the screen.

## Runner is not reachable and the test was not started

The runtime test reports **Not started** with an error code when the runner did
not answer before the upload. This is not an inconclusive result: nothing was
transferred and nothing was executed.

1. Check that the **BackupCheckup Runtime Runner** app is installed and started.
2. Press **Check now** on the runner card, or run `backup_checkup.check_runner`.
3. Watch `binary_sensor.backup_checkup_runtime_runner`.
4. Run **Check backup protection** again once the runner is online.

Error codes: `runner_unavailable` (no answer), `runner_protocol_mismatch`
(different protocol), `runner_too_old` (update required), `runner_tls_invalid`
(certificate cannot be verified), and `runner_create_failed` (the runner refused
the run).

## A step shows no percentage

The SQLite database check and the isolated Home Assistant start provide no
measurable amount of work. They are shown as indeterminate with a pulsing bar,
the runtime, and the last sign of life. This is intentional: BackupCheckup does
not estimate a percentage from elapsed time.

If the sign of life is older than 30 seconds the line turns yellow, after two
minutes red. The job still ends at its configured timeout, so wait for
`verification_timeout_minutes` or `runtime_timeout_minutes` before intervening.

## Runner is not detected

1. Confirm Home Assistant OS is used.
2. Start the app and open its log.
3. Look for `discovery registered`.
4. Confirm integration and runner support the same protocol.
5. Reload the integration or restart Home Assistant.

## Runner test fails

Check protocol compatibility first. BackupCheckup 3.0.14 requires runner 2;
later integration versions may continue using that runner unchanged.

Stable codes include:

- `home_assistant_memory_limit`: virtual address-space limit reached,
- `home_assistant_file_limit`: file-size boundary reached,
- `home_assistant_permission_denied`: the temporary configuration or runtime log
  is not accessible; runner 3.0.11 and newer prepare the runtime log for the
  unprivileged sandbox user. Refresh the App Store, rebuild or reinstall the
  current runner, and confirm `runner initialized version=2` in its log,
- `home_assistant_runtime_missing`: Home Assistant Python module missing from the image,
- `home_assistant_cli_incompatible`: unsupported startup option,
- `home_assistant_start_timeout`: instance did not become ready,
- `home_assistant_exited`: another early process exit,
- `sandbox_preflight_failed`: privilege separation could not be confirmed.

Codes that describe the backup itself, translated in the panel since 3.2.3:

- `unsafe_archive_path`, `archive_member_limit`, `archive_member_duplicate`,
  `expanded_size_limit`: a safety limit of the runner stopped the extraction,
- `homeassistant_archive_missing`, `homeassistant_archive_unreadable`,
  `homeassistant_config_missing`, `archive_member_unreadable`: the Home
  Assistant part of the backup is missing or cannot be read,
- `backup_metadata_invalid`, `backup_metadata_missing`,
  `backup_metadata_too_large`, `backup_metadata_unreadable`: `backup.json` is
  not usable,
- `password_required`: the backup is encrypted and no password is available,
- `unsupported_archive_member`: only runner 3 and older, see the next section.

A failure that the runner reports while answering a request carries the prefix
`runner_`, for example `runner_archive_size_limit`.

Increase the limits in **BackupCheckup → Settings → Runtime Runner** only when
backup size and host resources justify it. The section appears only when the
runner has been detected.

## Runtime test fails with `unsupported_archive_member`

The backup contains symbolic or hard links inside `homeassistant.tar`, for
example a `custom_components` folder linked to a development checkout, linked
add-on data, `deps`, or media. Runtime Runner 3 and older accept only regular
files and directories and stop the extraction at the first link, although the
structural verification reported the same backup as valid.

Update the Runtime Runner app to **version 4** (App Store → refresh → update →
restart). Runner 4 recreates safe relative links, skips unsafe links and
special files, and continues the test. No change to the backup is needed.

Starting with BackupCheckup 3.2.3 the structural verification applies the same
policy without a runner update: safe links are accepted silently, and a backup
with unsafe links or special files is reported as **Valid with warnings**
(`archive_links_unsafe`, `archive_members_skipped`) instead of plain valid.

## Live log shows "Reason: The operation could not be completed" on a passed runtime test

This was a display error. The journal entry of a finished runtime test always
carried an error-code field, filled with a placeholder when the test passed,
and the panel rendered every value of that field as an error message. The
result itself was correct: **Status: passed** was the real outcome.

This is fixed in 3.2.3. A successful entry no longer carries an error code, the
panel never renders an error text for a completed entry, and a failure code
without a translation is shown as readable text instead of the generic message.
Entries written by 3.2.2 are displayed correctly after the update as well.

## Runner storage appears too large

First distinguish the container image size from writable runtime data. A large
image is expected because the runner includes the Home Assistant runtime. After
a completed test, the log should contain `run deleted`. Version 3.0.12 also logs
`stale run deleted` when its ten-minute reaper removes an abandoned run.

Any `cleanup_failed` entry means removal could not be confirmed. Restarting the
runner clears its non-persistent runtime root before accepting another test. If
the error returns, retain the sanitized log and report it; do not publish the
uploaded backup or extracted files.

## Unexpected Health Score

Inspect `sensor.backup_checkup_health_score` attributes. `raw_deductions` shows every signal, `deductions` the applied values, and `suppressed_correlated_deductions` symptoms not counted twice.

## Recorder warning about state attributes

Home Assistant logs a warning from `homeassistant.components.recorder.db_schema`:

```text
State attributes for sensor.backup_checkup_recovery_readiness exceed maximum
size of 16384 bytes. This can cause database performance issues; Attributes
will not be stored
```

The same warning appears for `sensor.backup_checkup_activity_log`. Both
entities carry the complete panel data as state attributes, and the recorder
refuses to store an attribute row larger than 16 KiB.

This is fixed in 3.2.2. The existing log lines stop after updating and
restarting Home Assistant. Nothing was lost: the attributes remain available
live in `hass.states`, in templates, in the websocket API, and in the panel,
and only the recorder skips them, so they no longer appear in long-term
attribute history. The entity states are still recorded, the long-term
statistics of `sensor.backup_checkup_recovery_readiness` are unchanged, and no
database cleanup is needed.

## Problem notification after every restart

Every Home Assistant restart sends **BackupCheckup: Problem detected** to the
selected device, followed a few minutes later by **All previously reported
backup problems have been resolved**.

The first evaluation ran while Home Assistant was still starting. At that point
the backup agents of other integrations are not registered yet and the native
backup configuration can still be missing, so the first snapshot reported
problems such as a storage error, a missing required location, a missing
redundant copy, or a missing automatic schedule. The same cause briefly created
Repairs entries.

This is fixed in 3.2.2: notifications and health repair issues now wait until
Home Assistant has started plus 120 seconds, and a newly detected problem has
to be confirmed by a second check about three minutes later. No configuration
change is needed, and both delays are fixed constants that cannot be
configured.

## Thread-safety warning during adaptive polling

The warning `hass.async_create_task from a thread other than the event loop` in
`coordinator.py` identifies the 3.0.12 adaptive backup-state listener. Upgrade
the integration to 3.0.13 and restart Home Assistant completely. The listener
is marked as an event-loop `@callback` in 3.0.13; changing polling options or
disabling the runner is not required.

## Saving settings in the panel logs `Error unloading entry BackupCheckup`

Up to 3.2.4 the log shows `Error unloading entry BackupCheckup for
backup_checkup` with `TypeError: a coroutine was expected, got True` whenever
the integration is unloaded: after saving settings in the panel, after a
manual reload, after changing options, and when the entry is disabled or
removed. The integration registered the cancel function of its runner
discovery task as an unload callback; that function returns `True`, which
Home Assistant treats as a coroutine. The unload aborted, the entry stayed in
the state "Failed to unload", and the reload did not set it up again.

This is fixed in 3.2.5. On 3.2.4 and older, restart Home Assistant after
saving; the saved settings are active after the restart.

From 3.2.5 on, a reload that still fails or is refused after saving is logged
as `BackupCheckup could not be reloaded after saving the panel settings` or
`BackupCheckup was not reloaded after saving the panel settings`. The settings
are stored in both cases; restart Home Assistant to apply them. The same
messages end with `after connecting the Runtime Runner` when the reload that
follows a newly discovered runner fails.

## Home Assistant takes minutes to report that it has started

Up to 3.2.4 the runner discovery loop of BackupCheckup counted as pending
start-up work. The loop never finishes, so Home Assistant waited for its own
time limit before it reported the start as complete, and logged
`Setup timed out for bootstrap waiting on` with a task named
`backup_checkup_runtime_runner_discovery`. This is fixed in 3.2.5, where the
loop is a background task.

The 120 second hold on notifications and health repair issues is unrelated:
it begins only after Home Assistant has started and does not delay the start.

## Debug logging

Temporarily add:

```yaml
logger:
  default: info
  logs:
    custom_components.backup_checkup: debug
```

Restart, reproduce the issue, and remove debug logging afterward.

## Preparing a bug report

Include BackupCheckup version, Home Assistant version, installation type, exact steps, relevant sanitized logs, and diagnostics. Never publish backups, passwords, Emergency Kit data, or unredacted configuration.
