# Optional Runtime Runner

The BackupCheckup Runtime Runner is an optional Home Assistant app for Home Assistant OS. It receives only a backup that has already passed structural verification and starts its Home Assistant configuration in Recovery Mode inside a temporary environment.

## When should it be used?

Structural verification proves that the archives and files are readable. The runner adds evidence that the included configuration can start with the installed Home Assistant runtime and reach an internal HTTP endpoint. It is not required for inventory, Health Score, or integrity monitoring.

## Installation

1. Install and configure the BackupCheckup integration first.
2. Open **Settings → Apps → App Store → Repositories**.
3. Add `https://github.com/jl0906/BackupCheckup`.
4. Install and start **BackupCheckup Runtime Runner**.
5. Wait for Home Assistant to pass the discovered runner to BackupCheckup.
6. Run **Check backup protection** again.

The App Store reads `runtime_runner` from the repository's default branch, not from the Marketplace (HACS) release archive. After a runner update, refresh the App Store and install the offered app update.

The app log must show the expected version, for example:

```text
runner initialized version=3 isolation_available=True
```

## Runtime-test sequence

1. The integration structurally verifies the backup.
2. The verified archive is transferred internally over certificate-pinned TLS.
3. The runner checks size and SHA-256.
4. Home Assistant configuration is extracted into a temporary private workspace.
5. A separate network namespace with loopback only is created.
6. Home Assistant starts in Recovery Mode as an unprivileged user without Linux capabilities or Supervisor credentials.
7. An internal readiness probe waits for the temporary HTTP endpoint.
8. The process stops and the upload, configuration, password, and logs are removed.
9. Only bounded, signed evidence is returned to the integration.

## Archive member policy

The structural verification of the integration and the extraction of the
runner apply one policy, so both always reach the same verdict on one backup.

| Archive member | Structural verification (integration) | Extraction (runner 4) |
| --- | --- | --- |
| File, directory | read and counted | restored |
| Symbolic link with a safe target | counted, no warning | recreated with its original relative target |
| Symbolic link with an unsafe target | counted, warning `archive_links_unsafe` | skipped and counted, the test continues |
| Hard link | counted | restored as a private copy of its already extracted target; skipped when that target is missing |
| FIFO, character or block device, anything else | counted, warning `archive_members_skipped` | skipped and counted, the test continues |

A link target is **safe** when it is relative, not empty, and stays inside the
archive after it has been resolved from the folder of the link. It may only
climb with leading `..` segments (`../../deps/x` is fine, `x/../..` is not),
because a named segment could itself be a link. Absolute targets such as
`/etc/passwd` and targets that leave the archive such as `../../../etc/passwd`
are **unsafe**. An entry stored below a link is rejected as an unsafe path by
both sides, because extracting it would write through the link.

A recreated link can only point at a location inside the temporary extraction
folder. A link to an entry that was not extracted is a dangling link, not a way
out of that folder. The runner logs the type of every skipped entry and the
three counters, never a name or a path.

This policy needs **runner 4**. Runner 3 and older stop with
`unsupported_archive_member` at the first link. Backups without links behave
the same on every runner version.

## Storage lifecycle

The runner image is based on the full Home Assistant runtime so it can test the
backup with the installed Home Assistant environment. Its displayed container
image size can therefore be close to the Home Assistant image size. This image
size is not a retained copy of a tested backup.

Uploaded archives and extracted configurations are stored only below
`/run/backup-checkup-runtime`, never in persistent `/data`. They are removed at
the end of every test, the remaining small result files are deleted after the
integration reads them, and the complete runtime root is cleared whenever the
runner starts. Starting with 3.0.12, deletion errors are reported instead of
being ignored, and a background reaper removes abandoned runs after ten minutes.

Persistent `/data` contains only the API token and TLS identity. Runner 2 no
longer stores or reads app options.

## Security model

- no Supervisor restore endpoint,
- no production-configuration mount,
- no host network or published host port,
- no Docker socket or Home Assistant API access,
- separate network namespace,
- unprivileged child, empty capabilities, and `no_new_privs`,
- minimal environment without inherited Supervisor tokens,
- hard process, file-descriptor, core-dump, file-size, and address-space limits,
- one runtime test at a time,
- authenticated discovery, bearer token, certificate pinning, and HMAC-signed terminal evidence.

The controller needs `NET_ADMIN` and `SYS_ADMIN` only to create and initialize the network namespace. These capabilities are not inherited by restored Home Assistant.

## Reachability monitoring

BackupCheckup 3.2.0 keeps track of whether the runner actually answers, instead
of only remembering that one was discovered once.

The read-only health request is sent:

- once at startup, directly after discovery,
- on a configurable interval (default five minutes, `0` disables it),
- whenever the panel is opened or the Overview or Recovery tab is selected,
- immediately before every runtime test,
- on demand through `button.backup_checkup_check_runner` or the
  `backup_checkup.check_runner` action.

The result is published by `binary_sensor.backup_checkup_runtime_runner`
(`connectivity`) and, in Expert mode, by `sensor.backup_checkup_runtime_runner`
with the states `online`, `offline`, `not_configured`, and `incompatible`.
Neither the runner address nor its token appears in any state, attribute, log
line, or repair message.

If the runner does not answer, the runtime test is **not started**. The result
is reported as `not_started` with the matching error code instead of an
inconclusive result for a test that never ran. The same applies to every
failure before the upload, including a runner that is already busy with another
test. A connection that breaks while the isolated instance is already running
stays `inconclusive`, because the outcome of that test is genuinely unknown.

Supervisor discovery is watched continuously while the runner is unreachable, so
a reinstalled app with a new token and certificate is adopted automatically. If
the app stops being announced for three cycles, a repair issue is created.

## Version policy

| Runner | Support |
| --- | --- |
| 1 and older | rejected with `runner_too_old` and a repair issue |
| 2 | supported; coarse phases only, no measured step progress |
| 3 | supported; live step progress, boot events, extended health; cannot test backups that contain link entries |
| 4 | recommended since BackupCheckup 3.2.3; additionally tests backups with symbolic or hard links |

The integration reports the minimum and the recommended runner version through
`MIN_RUNNER_VERSION` and `RECOMMENDED_RUNNER_VERSION`. A connected runner 2 or 3
creates the warning repair issue **Runtime Runner update recommended** and shows
a **Runner 4 recommended** chip in the panel. Everything keeps working; with
runner 2 the live detail is missing, and with runner 2 or 3 a backup that
contains links fails the runtime test with `unsupported_archive_member`.

Protocol 2 is unchanged in runner 3 and runner 4. The fields of runner 3 are
additive, so it also works with BackupCheckup 3.1.0, which simply ignores them.
Runner 4 adds no field at all.

## Runner 3 status fields

`GET /v1/runs/{id}` additionally returns:

- `runner_version` and `protocol`,
- `step`: the running step with `state`, `determinate`, `percent`, `done`,
  `total`, `unit`, `started_at`, and `heartbeat_at`,
- `steps`: every step with its state,
- `events`: the reached boot milestones `sandbox_preflight_ok`,
  `process_started`, `port_listening`, and `http_responding`.

`progress_percent` remains available for protocol-2 clients and is calculated
from the same step weights the integration uses.

`GET /v1/health` additionally returns `runner_version`, `capabilities`
(`step_progress`, `boot_events`), `uptime_seconds`, and `active_runs`. It never
returns paths or host information.

## Settings

Starting with BackupCheckup 3.0.14 and runner 2, these settings are managed
in the BackupCheckup sidebar panel under **Settings → Runtime Runner**. This
section is visible only after a runner has been discovered. Values are sent for
each new test, so changing them does not require an app restart.

| Option | Default | Range | Purpose |
| --- | ---: | ---: | --- |
| `maximum_archive_gb` | 50 | 1–2048 | Rejects larger uploads. |
| `maximum_expanded_gb` | 250 | 1–8192 | Stops extraction beyond this limit. |
| `runtime_timeout_minutes` | 20 | 2–60 | Stops an instance that does not become ready. |
| `runner_health_interval_minutes` | 5 | 0–60 | Background reachability check; `0` checks only on demand. |

The child additionally has an 8 GiB virtual-address-space limit and a 2 GiB file-size limit. These retain hard boundaries without unnecessarily rejecting large but valid Home Assistant backups during startup.

## Result states

- **Runner not available:** no connected compatible app
- **Not run:** no runtime test for the current backup
- **Not started:** the runner did not answer, so no test was started
- **Running:** upload, extraction, boot, or probing is active
- **Runtime start verified:** Recovery Mode, isolation, and readiness were confirmed
- **Failed:** Home Assistant exited or never became ready
- **Stopped by a safety limit:** timeout or controlled resource boundary
- **Inconclusive:** internal or incomplete result

Stable error codes distinguish memory limit, file limit, permission failure, missing runtime, CLI incompatibility, startup timeout, generic exit, and sandbox preflight failure.

## Updating

The integration and runner use separate update paths and independent versions.
A Marketplace (HACS) update does not replace the app, but the runner no longer needs an update
for every integration release. Update it only when the release notes name a new
runner or protocol version. Every runner version is described in the app's own
`CHANGELOG.md`, which Home Assistant shows in the app update dialog.

BackupCheckup 3.0.14 requires a one-time update to runner 2 because it moves
the limits into the integration and introduces protocol 2. Future integration
updates can continue using runner 2 until a runner change is announced.

BackupCheckup 3.2.0 recommends, but does not require, runner 3. Without the
update the runtime test keeps working and shows its phases; live step progress,
boot events, and the extended health details need runner 3.

BackupCheckup 3.2.3 recommends, but does not require, runner 4. Runner 4 is
needed to run the runtime test on a backup that contains symbolic or hard
links; see [Archive member policy](#archive-member-policy).
