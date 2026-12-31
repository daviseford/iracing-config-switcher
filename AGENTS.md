# iracing-config-switcher

Windows batch scripts and tracked iRacing configuration files for switching between personal and party/guest sim-rig profiles.

## Layout

- `configs/` - tracked iRacing config presets (`personal_app.ini`, `party_app.ini`, `rendererDX11.ini`, `camera.ini`, `controls.cfg`, `joyCalib.yaml`, `monitor_notes.txt`).
- `notes/core.ini` - tracked `core.ini` reference.
- Root batch scripts: `to_party.bat`, `to_personal.bat`, `backup_ini_files.bat`, `start_programs.bat`.

## Guardrails

- **Do not execute the `.bat` scripts during automated checks:** they overwrite local iRacing `.ini` files and launch Windows desktop apps via machine-specific paths.
- **Known path mismatch:** `to_party.bat` and `to_personal.bat` reference `configs\core.ini`, while the tracked file currently lives at `notes/core.ini`. Keep existing layout unless explicitly asked to fix it.
- **Privacy & repo hygiene:** This is a public repository. Never commit credentials, personal license data, or local `backup_files/` snapshots.
