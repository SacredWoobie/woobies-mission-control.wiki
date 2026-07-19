# Getting Started

> Applies to Woobie's Mission Control v0.3.0 on Windows.

## Requirements

- Kerbal Space Program 1; v0.3.0 was accepted against KSP `1.12.5`.
- Python `3.14` available from the command line.
- The kRPC KSP mod/server; the accepted version is `0.5.4`.
- A writable folder outside KSP's `GameData` directory.
- Internet access during first-run Python dependency installation.

Node.js, Vite, pnpm, and the React source are development tools and are not required by an end user.

## Install

1. [Download the v0.3.0 ZIP](https://github.com/SacredWoobie/woobies-mission-control/releases/download/v0.3.0/Woobies-Mission-Control-v0.3.0.zip).
2. Extract the complete archive. Keep the top-level `Dashboard` and `GameData` folders together.
3. Open the extracted `Dashboard` folder and run `Start KSP Dashboard.bat`.
4. On first run, choose Dashboard + ESP32, Dashboard only, ESP32 only, or Exit. See [Installation Options](Installation-Options).
5. In the launcher, choose the main KSP installation folder: the folder that **contains** `GameData`, not `GameData` itself.
6. With KSP closed, review **Mission Control KSP services**. Use **Install / Repair** if a packaged service is missing, outdated, mismatched, or damaged.
7. Start KSP, load a save, and enter Space Center, Tracking Station, the VAB/SPH, or Flight. The main menu is not sufficient because kRPC does not keep its servers active there.
8. Confirm kRPC is running, then choose **Test connection** in the launcher.
9. Start **Dashboard feed (telemetry + React)**. The launcher waits for the loopback server and opens the dashboard automatically.

## Expected addresses

| Purpose | Address or port |
| --- | --- |
| kRPC address | `127.0.0.1` |
| kRPC RPC port | `50000` |
| kRPC stream port | `50001` |
| Mission Control dashboard and telemetry | `http://127.0.0.1:8090/` |

Port `8090` belongs to Mission Control. Do not change kRPC's RPC or stream port to `8090`.

## Confirm the installation

A healthy first launch should show:

- a green Dashboard component status in the launcher;
- **Test connection** reporting a responding kRPC server;
- all three installed Mission Control services reporting current;
- the correct dashboard view for the current KSP scene;
- a connected Datalink tab, normally collapsed at the top of the left rail.

If the browser opens but remains offline or linking, continue with [Troubleshooting](Troubleshooting).

## Stop and restart

Use the launcher's Stop button to stop the Dashboard feed. Closing only the browser tab does not stop the local telemetry process. You can leave the launcher open while moving between KSP scenes; the dashboard changes views automatically.
