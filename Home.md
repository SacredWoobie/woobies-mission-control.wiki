# Woobie's Mission Control

**Current release: [v0.4.3](https://github.com/SacredWoobie/woobies-mission-control/releases/tag/v0.4.3)**

Woobie's Mission Control is a local browser dashboard and mission-planning
workspace for Kerbal Space Program 1. It uses
[kRPC](https://krpc.github.io/krpc/) for live game data and serves the
dashboard from your computer at `http://127.0.0.1:8090/`.

<p align="center">
  <a href="https://raw.githubusercontent.com/SacredWoobie/woobies-mission-control/v0.4.3/docs/images/v0.4.3/flight-dashboard-mission-planning.png">
    <img src="https://raw.githubusercontent.com/SacredWoobie/woobies-mission-control/v0.4.3/docs/images/v0.4.3/flight-dashboard-mission-planning.png" width="900" alt="Woobie's Mission Control v0.4.3 Flight systems and science dashboard">
  </a>
</p>

## Start here

| If you want to... | Go to... |
| --- | --- |
| Install Mission Control for the first time | [Getting Started](Getting-Started) |
| Move from an older release | [Upgrading to v0.4.3](Upgrading-to-v0.4.3) |
| Plan a transfer or satellite constellation | [Mission Planning](Mission-Planning) |
| Understand the launcher and DLL repair | [Launcher and Service Maintenance](Launcher-and-Service-Maintenance) |
| Learn what each KSP scene displays | [Flight](Flight-Dashboard), [Mission Control](Mission-Control-Overview), or [VAB/SPH](VAB-and-SPH) |
| Configure Notes or hidden panels | [Notes and Panel Customization](Notes-and-Panel-Customization) |
| Diagnose a problem | [Troubleshooting](Troubleshooting) |

## What's new in v0.4.3

Version 0.4.3 adds Flight science-lab operations, fusion and fission reactor
telemetry and controls, and guarded System Heat radiator-loop controls. The
dashboard understands Near Future curved solar panels, accounts for shared
fusion fuels when estimating reactor life, and distinguishes active
non-retractable radiators from unavailable controls.

Current-stage consumables now fall back to StageStats when stock kRPC cannot
identify the active stage. Flight also gains more resilient electricity-source
accounting, faster initial linking, long-duration time columns, a collapsible
transfer-readiness section, and targeted docking and surface-start planning
corrections.

## What Mission Control is for

- Build and save Delta-V or Resonant Orbit plans using the current game's body
  catalog.
- Assign a plan to a craft and carry it from the VAB/SPH into Flight.
- Keep orbit, resources, staging, electricity, heat, science, target, docking,
  and mission progress visible on a second screen.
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
| Space Center or Tracking Station | Program overview, guarded vessel actions, and transfer-window board |
| VAB or SPH | Craft Summary, staging analysis, and pinned plan |
| Flight | Complete Flight dashboard and pinned mission progress |
| Main menu or no kRPC connection | Linking/offline state; load a save before troubleshooting |

## Download

- [Download Woobies-Mission-Control-v0.4.3.zip](https://github.com/SacredWoobie/woobies-mission-control/releases/download/v0.4.3/Woobies-Mission-Control-v0.4.3.zip)
- [Download the SHA-256 checksum](https://github.com/SacredWoobie/woobies-mission-control/releases/download/v0.4.3/Woobies-Mission-Control-v0.4.3.zip.sha256)
- [Read the v0.4.3 release notes](https://github.com/SacredWoobie/woobies-mission-control/releases/tag/v0.4.3)

This is an unofficial community project and is not affiliated with or endorsed
by the developers or publishers of Kerbal Space Program or any supported mod.
