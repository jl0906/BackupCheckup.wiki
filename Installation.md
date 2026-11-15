# Installation

## Install through the Marketplace (HACS)

Since Home Assistant 2026.11 the Marketplace is built in under **Settings → Marketplace**; on Home Assistant 2026.10 and older it is the separately installed HACS. The steps are the same in both.

1. Open the Marketplace (HACS) in Home Assistant.
2. Add `https://github.com/jl0906/BackupCheckup` as a custom repository in the **Integration** category.
3. Install **BackupCheckup**.
4. Restart Home Assistant completely.
5. Open **Settings → Devices & services → Add integration**.
6. Search for **BackupCheckup** and complete the guided setup.

Direct Marketplace (HACS) link:

[![Open BackupCheckup in the Marketplace (HACS)](https://my.home-assistant.io/badges/hacs_repository.svg)](https://my.home-assistant.io/redirect/hacs_repository/?owner=jl0906&repository=BackupCheckup&category=integration)

## Manual installation

1. Download `backup_checkup.zip` from the GitHub release. Starting with 3.2.3 this asset contains the integration files directly, without a wrapping folder.
2. Extract it into `/config/custom_components/backup_checkup`. For 3.2.2 and older, download the source archive of the release and copy its complete `custom_components/backup_checkup` directory there instead.
3. Confirm that `/config/custom_components/backup_checkup/manifest.json` exists.
4. Restart Home Assistant.
5. Add BackupCheckup from **Settings → Devices & services**.

Always replace the complete integration directory during an update. Mixing files from different versions can cause a black panel, stale entities, or incompatible data models.

## Optional sidebar panel

The sidebar is disabled by default. It can be enabled during setup or later in the BackupCheckup options. The integration remains fully usable without the panel through devices, entities, actions, Repairs, and the standard options dialog.

After enabling the panel or installing an update, a forced browser reload (`Ctrl+F5`) or a Companion App restart may be necessary because Home Assistant caches frontend modules.

## Optional Runtime Runner

The Runtime Runner is **not required**. The regular integration can monitor, download, decrypt, and structurally verify backups without it.

The runner adds runtime evidence by starting the Home Assistant configuration from an already verified backup in a temporary, network-isolated environment. See [[Runtime-Runner]] for installation and safety details.

## Verify the installation

At least these entities should be available after setup:

- `sensor.backup_checkup_status`
- `sensor.backup_checkup_health_score`
- `sensor.backup_checkup_integrity_status`
- `sensor.backup_checkup_recovery_readiness`
- `binary_sensor.backup_checkup_problem`
- `button.backup_checkup_run_recovery_assessment`
- `button.backup_checkup_refresh`

If entities are missing, open the BackupCheckup device and check the selected entity mode. See [[Troubleshooting]] for additional checks.

