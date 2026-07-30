# Developer Mock Dashboard

> This page is for contributors, screenshot work, and repeatable UI issue reproduction. End users do not need the mock server.

The repository includes a managed mock that serves the same production React build used by the real dashboard while supplying populated Flight, VAB/SPH, and Mission Control telemetry without KSP or kRPC.

## Start it

From a source checkout, double-click:

```text
tools\Mock Mission Control.bat
```

The menu can start a fixed Flight, Editor, or Mission Control scene, or cycle through all three every 15 seconds. It also provides status, restart, logs, and a PID-validated stop action.

PowerShell examples:

```powershell
& ".\tools\Mock Mission Control.bat" start flight
& ".\tools\Mock Mission Control.bat" restart editor
& ".\tools\Mock Mission Control.bat" restart inactive
& ".\tools\Mock Mission Control.bat" restart cycle
& ".\tools\Mock Mission Control.bat" status
& ".\tools\Mock Mission Control.bat" logs
& ".\tools\Mock Mission Control.bat" stop
```

## Behavior

- Serves the production dashboard and WebSocket on `127.0.0.1:8090`.
- Uses populated telemetry fixtures rather than the developer drawer.
- Updates Flight trends at 4 Hz.
- Supports Editor reference-body, altitude, Mach, and recalculation commands.
- Supports Notes browsing and pinning commands.
- Supports transfer planning, maneuver-preview fixtures, and shared planner
  persistence for UI development. It does not create a real KSP node.
- Stores its process metadata and logs under ignored `tools\.mock`.
- Validates the saved process identity before stopping anything.

The real Dashboard Feed must be stopped first because both use port `8090`.

## Frontend development

For live source development with Vite, use:

```powershell
.\scripts\dashboard-dev.ps1 start
.\scripts\dashboard-dev.ps1 stop
```

Before release or production-loopback testing, build the verified bundle:

```powershell
powershell.exe -NoProfile -ExecutionPolicy Bypass -File .\tools\Build-Frontend.ps1 -InstallDependencies -StageRuntimeWeb
python -m unittest discover -s tests -p "test_*.py"
```

Production builds omit fixture data and development controls.
