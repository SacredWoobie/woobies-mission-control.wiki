# Installation Options

> Applies to Woobie's Mission Control v0.8.0.

The first run of `Start KSP Dashboard.bat` offers four choices. Use Up/Down and Enter, or type the option number and press Enter.

1. **Set up Dashboard and ESP32 Controlpad**
2. **Set up just Mission Control Dashboard**
3. **Set up just ESP32 Controlpad**
4. **Exit**

## What each option installs

| Choice | Packages installed in the local `.venv` |
| --- | --- |
| Dashboard + ESP32 | `krpc` `0.6.0`, `protobuf` `7.35.1`, `websockets` `16.0`, and `pyserial` `3.5` |
| Dashboard only | `krpc` `0.6.0`, `protobuf` `7.35.1`, and `websockets` `16.0` |
| ESP32 only | `krpc` `0.6.0`, `protobuf` `7.35.1`, and `pyserial` `3.5` |
| Exit | Nothing |

The BAT creates a package-local `.venv` and installs only the selected dependencies. It does not add, upgrade, or remove packages in your system Python environment.

Both component sections remain visible afterward. A component skipped during first run has a **Set up** button where its Start button would normally appear. Selecting it later adds only that component's dependencies to the existing `.venv`.

## Files and folders

Keep the extracted package intact:

- `Dashboard` contains the launcher, Python runtime, compiled browser dashboard, and optional control-pad bridge.
- `GameData` contains the four allowlisted Mission Control KSP services the launcher can install or repair.
- `QUICKSTART.txt`, `README.md`, and `CHANGELOG.md` are offline references.

Do not extract or move the complete Mission Control release beneath KSP's
`GameData`. Only the four service folders inside the package's `GameData`
folder belong there; the launcher's **Install / Repair** action manages them.

## Interrupted setup

Run `Start KSP Dashboard.bat` again. It reuses and repairs the package-local environment. Setup details are written to `mission_control_setup.log`; review this file before sharing it because it may contain local paths.

For a read-only diagnostic from Command Prompt:

```bat
"Start KSP Dashboard.bat" --check
```

Trusted-LAN access is a launcher runtime setting, not a setup option or an
additional dependency. Leave it off unless every device on the selected
Private network is trusted. See [Network and Safety](Network-and-Safety).
