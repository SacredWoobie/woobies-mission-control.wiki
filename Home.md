# Woobie's Mission Control

**Current release: [v0.7.0](https://github.com/SacredWoobie/woobies-mission-control/releases/tag/v0.7.0)**

Woobie's Mission Control is a local browser dashboard and mission-planning
workspace for Kerbal Space Program 1. It uses
[kRPC](https://krpc.github.io/krpc/) for live game data and serves the
dashboard from your computer at `http://127.0.0.1:8090/`.

<p align="center">
  <a href="https://raw.githubusercontent.com/SacredWoobie/woobies-mission-control/v0.7.0/docs/images/v0.7.0/flight-damage-monitor.png">
    <img src="https://raw.githubusercontent.com/SacredWoobie/woobies-mission-control/v0.7.0/docs/images/v0.7.0/flight-damage-monitor.png" width="900" alt="Woobie's Mission Control v0.7.0 Flight Monitor with its instrument plate, DAMAGE annunciator, and focused broken-part report">
  </a>
</p>

## Start here

| If you want to... | Go to... |
| --- | --- |
| Install Mission Control for the first time | [Getting Started](Getting-Started) |
| Move from an older release | [Upgrading to v0.7.0](Upgrading-to-v0.7.0) |
| Plan a transfer or satellite constellation | [Mission Planning](Mission-Planning) |
| Understand the launcher and DLL repair | [Launcher and Service Maintenance](Launcher-and-Service-Maintenance) |
| Learn what each KSP scene displays | [Flight](Flight-Dashboard), [Mission Control](Mission-Control-Overview), or [VAB/SPH](VAB-and-SPH) |
| Configure Notes or dashboard panels | [Notes and Panel Customization](Notes-and-Panel-Customization) |
| Diagnose a problem | [Troubleshooting](Troubleshooting) |

## What's new in v0.7.0

- Added a read-only VAB/SPH electricity planner with generated and consumed
  ledgers, battery endurance, eclipse survival, recharge, and recurring-orbit
  checks. Dynamic Battery Storage is used when available, with a stock-module
  fallback.
- Redesigned the Editor around a stable staging/resources/electricity core and
  a dedicated companion column when a Mission or Resonant Orbit plan is pinned.
- Added a hardware-style Flight instrument plate that keeps MONITOR/PLAN
  selection, Master Warning, annunciators, and workspace rebalance together.
- Kept saved Delta-V plan feedback in its own row so Update and Save as new do
  not cover confirmation or error messages.
- Hardened editor lifecycle refreshes so New Craft and third-party PAW actions
  cannot retain the prior craft or stale electrical rates.
- Made v0.7.0 the first public successor installable through v0.6.1's
  explicitly confirmed managed updater.

## What Mission Control is for

- Build and save Delta-V or Resonant Orbit plans using the current game's body
  catalog.
- Assign a plan to a craft and carry it from the VAB/SPH into Flight.
- Keep vessel state, systems, staging, targeting, and mission progress visible
  on a second screen.
- Review the current program and manage a selected tracked vessel from the
  Space Center or Tracking Station.
- Preview a transfer maneuver against the active orbit before explicitly
  choosing whether to create one KSP node.

Mission Control does not execute maneuver nodes, warp, steer, stage, or change
throttle. The optional ESP32 bridge is the separate component that can stage or
trigger abort after its physical arm checks.

## Scene map

| KSP scene | Dashboard view |
| --- | --- |
| Space Center or Tracking Station | Program status, transfer windows, fleet, roster, alarms, and contract reader |
| VAB or SPH | Craft overview, staging/resources/electricity analysis, and pinned plans |
| Flight | Persistent vessel state plus Monitor and Plan workspaces |
| Main menu or no kRPC connection | Linking/offline state; load a save before troubleshooting |

## Download

- [Download Woobies-Mission-Control-v0.7.0.zip](https://github.com/SacredWoobie/woobies-mission-control/releases/download/v0.7.0/Woobies-Mission-Control-v0.7.0.zip)
- [Download the SHA-256 checksum](https://github.com/SacredWoobie/woobies-mission-control/releases/download/v0.7.0/Woobies-Mission-Control-v0.7.0.zip.sha256)
- [Read the v0.7.0 release notes](https://github.com/SacredWoobie/woobies-mission-control/releases/tag/v0.7.0)

This is an unofficial community project and is not affiliated with or endorsed
by the developers or publishers of Kerbal Space Program or any supported mod.
