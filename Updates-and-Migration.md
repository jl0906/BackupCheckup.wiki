# Updates and Migration

## Safe update through the Marketplace (HACS)

Since Home Assistant 2026.11 the Marketplace is built in under **Settings → Marketplace**; on Home Assistant 2026.10 and older it is the separately installed HACS.

1. Create a native Home Assistant backup.
2. Install the BackupCheckup update in the Marketplace (HACS).
3. Restart Home Assistant completely.
4. Reload the browser or Companion App.
5. Check the integration version.
6. Run **Refresh backup data**.
7. Test notifications and backup protection when appropriate.

The config entry, stable entity IDs, and stored analysis data are migrated. Do not delete the config entry merely because of an update.

## Manual update

Replace `/config/custom_components/backup_checkup` completely. Never copy only selected files over an older version; mixed frontend and backend versions can fail.

## Update the runner

The runner is read from `runtime_runner` on the default branch. After a repository update:

1. refresh the App Store,
2. install the offered runner update,
3. restart the app,
4. check its version line.

The runner has its own version line and does not need to match the integration.
Update it only when the BackupCheckup release notes explicitly require a newer
runner or protocol.

## Release 3.2.6

3.2.6 is a bug-fix release. A backup that includes the folder
**Local apps/add-ons** was reported as corrupt with "Archive invalid" a few
seconds after the download, although the backup was intact. Home Assistant
stores this folder as `addons/local` in the backup metadata; folder names are
now validated per path segment and mapped to the archive name `addons_local`.
When a backup copy is rejected, the log and the live log additionally name
the internal reason code.

After the update, restart Home Assistant completely and reload the browser or
the Companion App so the new panel module is loaded, then run
**Check backup protection** again for a backup that was reported as corrupt.
The configuration entry schema stays at version 17; no migration runs. Runner 2
remains the minimum, runner 4 stays recommended, and no runner update is
required.

## Release 3.2.5

3.2.5 is a bug-fix release. Unloading the integration failed with
`TypeError: a coroutine was expected, got True`, most visibly when settings
were saved in the panel and the integration reloaded itself. The unload now
completes, so saved settings are active without a restart and the previous
instance stops its runner health monitor and adaptive polling.

The release also hardens the shutdown itself: the runner discovery loop ends
as soon as the coordinator begins to shut down, the activity log is written
exactly once, and backup verification runs are background tasks that Home
Assistant cancels on unload and on stop. If a reload after saving settings in
the panel or after connecting a newly discovered runner fails, the log now
says so and asks for a restart. Home Assistant also no longer waits for the
discovery loop while it wraps up its start.

After the update, restart Home Assistant completely and reload the browser or
the Companion App so the new panel module is loaded. The configuration entry
schema stays at version 17; no migration runs. Runner 2 remains the minimum,
runner 4 stays recommended, and no runner update is required.

## Release 3.2.4

3.2.4 is a maintenance release. Background requests of the panel, such as the
runner check, the live progress subscription, loading the settings, and the
action buttons, are now always followed up, so a failed request can no longer
end as an unhandled error in the browser console. The remaining changes are a
code-quality cleanup without any change in behavior.

After the update, restart Home Assistant completely and reload the browser or
the Companion App so the new panel module is loaded. The configuration entry
schema stays at version 17; no migration runs. Runner 2 remains the minimum,
runner 4 stays recommended, and no runner update is required.

## Release 3.2.3

3.2.3 fixes the runtime test of backups that contain symbolic or hard links
inside `homeassistant.tar`. The structural verification and the Runtime Runner
now apply the same member policy: safe relative links are accepted, unsafe
links and special files are skipped and reported. A backup with such entries
is reported as **Valid with warnings** through the new warning codes
`archive_links_unsafe` and `archive_members_skipped`; a backup that only
contains safe links stays **Valid**.

The runtime-test part of the fix needs **Runtime Runner 4**. Update the app
after updating the integration: refresh the App Store, install runner 4, and
restart it. Runner 3 keeps working for backups without links and fails with
`unsupported_archive_member` on backups with links; the panel explains that
code and shows a **Runner 4 recommended** chip together with the warning repair
issue. The structural verification fix needs no runner update.

3.2.3 also removes the line "Reason: The operation could not be completed." that
the live log showed for a passed runtime test, and translates the failure codes
of the runner in the panel and in the `error_code` attribute of
`sensor.backup_checkup_runtime_test_status`. A code without a translation is
shown as readable text instead of a generic message.

The configuration entry schema stays at version 17; no migration runs and no
option was added. Entity IDs and unique IDs are unchanged. Runner 2 remains the
minimum, runner 4 is recommended, and protocol 2 is unchanged.

3.2.3 is the first ZIP release. The Marketplace (HACS) now installs the release
asset `backup_checkup.zip` instead of the repository source. Nothing changes
for an update through the Marketplace (HACS). For a manual installation,
extract `backup_checkup.zip` into `/config/custom_components/backup_checkup`;
the archive contains the integration files directly. Releases up to 3.2.2 have
no such asset.

This documentation now says **Marketplace (HACS)**. Home Assistant 2026.11
builds HACS in as the Marketplace under **Settings → Marketplace** and removes
the separate HACS integration during the update; BackupCheckup stays installed
and keeps receiving updates. On Home Assistant 2026.10 and older, use HACS as
before.

## Release 3.2.2

3.2.2 stops the recorder warning that state attributes of the activity log and
recovery readiness sensors exceed 16384 bytes. The large detail attributes of
the affected entities are no longer written to the recorder database and
therefore no longer appear in long-term attribute history; they remain
available live in `hass.states`, in templates, in the websocket API, and in the
panel. The entity states themselves are still recorded, and the long-term
statistics of `sensor.backup_checkup_recovery_readiness` are unchanged.

3.2.2 also stops the "problem detected" push notification that arrived on every
Home Assistant restart and was resolved again minutes later. Push notifications
and health repair issues now wait for the finished start plus 120 seconds, and
a newly detected problem set is only pushed when a second check about three
minutes later still reports it. Entity states are not delayed; only the
notification and the repair issues wait. Recovery messages and the test
notification are still sent immediately. Both delays are fixed constants and
are not configurable.

The configuration entry schema stays at version 17; no migration runs. Entity
IDs and unique IDs are unchanged. Runner 2 remains the minimum, runner 3 stays
recommended, and no runner update is required.

## Release 3.2.1

3.2.1 fixes verification being skipped with `backup_in_progress` directly after
a Home Assistant restart. The native backup manager reports `blocked` until
Home Assistant has finished starting, and BackupCheckup 3.1.0 to 3.2.0 treated
that start phase like a running backup. Now only creating, receiving, or restoring a
backup blocks a check, and a skipped check records the backup manager state in
the activity log. Adaptive polling uses the same three states.

The Runtime Runner now ships its own `CHANGELOG.md`, so Home Assistant can show
its release notes in the app update dialog. The runner itself is unchanged:
runner 2 remains the minimum, runner 3 stays recommended, and no runner update
is required.

The configuration entry schema stays at version 17; no migration runs. After
the HACS update, restart Home Assistant completely and reload the browser or
Companion App so the `backup-checkup-panel-3.2.1-r1.js` module is loaded.

## Release 3.2.0

3.2.0 replaces the derived progress display with a measured one. The structural
check reports the bytes it has really read, so the percentage rises continuously
during the archive scan instead of stalling at 95 %. Steps that cannot be
measured are shown as indeterminate with a runtime and a sign of life.

The optional Runtime Runner is now monitored. A new connectivity binary sensor,
an Expert sensor and button, and the `backup_checkup.check_runner` action report
whether it answers. If it does not, the runtime test is no longer started at all
and reports `not_started` instead of an inconclusive result.

The configuration entry schema moves to version 17. Existing settings migrate
automatically; the new **Runner check interval** starts at five minutes.

Runner 3 is recommended but not required. Without it the runtime test keeps
working and shows its phases, and the panel shows a **Runner 3 recommended**
chip together with a warning repair issue.

The panel overview was rebuilt around three status cards and now renders a menu
button in narrow layouts, so the Home Assistant sidebar can be opened by tapping
on a phone in portrait orientation.

Automations keep working: `progress_percent`, `stage`, and `stages` remain
available as aliases next to the new `steps` and `overall_percent` attributes.

## Release 3.1.0

3.1.0 fixes structural verification on Home Assistant OS aborting with
`insufficient_free_space` although the data disk has ample room. Earlier
releases staged the working copy in the Core container's `/tmp`, which Home
Assistant OS mounts as a RAM-backed tmpfs of roughly half the installed memory.
Verification copies are now staged in `.cache/backup_checkup` inside the
configuration directory on the persistent data partition. Home Assistant
excludes `.cache/*` from its own backups, so a backup created during a running
check never contains the working copy.

New in this release:

- the optional **Verification staging directory** setting (setup assistant,
  options flow, and panel) for placing the working copy on any other disk,
- verification is refused while the native backup manager is busy,
- diagnostics show staging capacity without exposing the path,
- the free-space reserve is capped at 10 GB on large disks.

The config entry schema moves to version 16 and migrates automatically. Stale
verification data left in `/tmp` by earlier releases is swept once on the first
start after the update.

**Runner compatibility:** the minimum compatible Runtime Runner remains **2**.
No runner update is required for 3.1.0.

## Release 3.0.14

BackupCheckup 3.0.14 moves the runner's archive, extraction, and startup-time
limits from the Home Assistant app configuration into a conditional **Runtime
Runner** section in the BackupCheckup panel. Runner 2 receives the limits
with each test and still applies immutable safety ranges locally.

This release introduces runner protocol 2 and therefore requires one final app
update to runner 2. From this point onward, integration-only releases do not
require a runner update unless their release notes explicitly say otherwise.
Existing monitoring configuration, entity IDs, and stored analysis remain
compatible.

## Release 3.0.13

3.0.13 fixes a Home Assistant thread-safety violation in adaptive polling. The
native backup state listener is now explicitly marked as an event-loop
`@callback`, so coordinator state changes and adaptive refresh task creation no
longer run from an executor thread. A CI regression check enforces this rule for
callbacks registered with `async_track_state_change_event`.

Existing configuration, entities, stored analysis, runner cleanup behavior, and
runtime-test results remain compatible. Install the integration from the new
`v3.0.13` release, restart Home Assistant completely, then update the optional
runner separately and confirm `runner initialized version=3.0.13`.

## Release 3.0.12

3.0.12 repairs the sidebar panel delivered by HACS. The published 3.0.11 Git
tag still contained the 3.0.10 JavaScript custom-element name, even though the
backend registered a 3.0.11 component. Because release tags are immutable
installation sources, a corrected file on the default branch could not repair
an existing 3.0.11 installation.

The frontend now uses the synchronized component and asset
`backup-checkup-panel-3.0.12-r1.js`. A CI check prevents future releases when
the manifest, backend registration, and JavaScript component name disagree. A
runtime render probe also loads and renders the panel during validation instead
of relying on syntax checks alone. Existing configuration, entities, and stored
analysis data remain compatible.

Runner storage cleanup is hardened in the same release. Deletion failures are
no longer suppressed, and abandoned uploads or terminal run directories are
removed by a ten-minute background reaper. The runner image remains comparable
in size to Home Assistant because it contains the Home Assistant runtime; this
is separate from temporary backup storage.

Install the integration from the new `v3.0.12` release tag, restart Home
Assistant completely, and reload the browser or Companion App. Update the
optional runner separately through the App Store and confirm
`runner initialized version=3.0.12`.

## Release 3.0.11

3.0.11 fixes a Runtime Runner startup failure that could end with
`home_assistant_permission_denied`. The runner now creates the temporary Home
Assistant log for the unprivileged sandbox UID/GID before starting the isolated
process. Existing integration configuration, entities, and stored analysis data
remain compatible.

The published 3.0.11 tag contains a mismatched frontend component and should be
replaced with 3.0.12. The Runtime Runner permission fix itself remains included
in all newer versions.

## Rollback

1. Download the desired older release.
2. Remove only the old `custom_components/backup_checkup` directory.
3. Copy the complete older directory into the same location.
4. Restart Home Assistant.

Keep the BackupCheckup config entry to preserve entity IDs and dashboard references. Newer optional stored fields can be ignored by older releases and never modify Home Assistant backups.

## Release 3.0.10

3.0.10 is an organizational release based on 3.0.9. User documentation moved from the repository into this Wiki. The README now contains only the product summary, HACS installation, runner note, and canonical Wiki link. Runtime and security fixes from 3.0.9 remain included.

## Problem after an update

Check:

- complete restart rather than only reload,
- integration and runner versions,
- browser or Companion App cache,
- complete replacement of the integration directory,
- Marketplace (HACS) and App Store updates as separate operations.

See [[Troubleshooting]] for further steps.
