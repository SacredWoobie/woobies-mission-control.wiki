# Woobie's Mission Control

**Current release: [v0.3.0](https://github.com/SacredWoobie/woobies-mission-control/releases/tag/v0.3.0)**

Woobie's Mission Control is a local browser dashboard and optional ESP32 control-pad bridge for Kerbal Space Program 1. It uses [kRPC](https://krpc.github.io/krpc/) for live game data and serves the dashboard only from your computer at `http://127.0.0.1:8090/`.

<p align="center">
  <a href="https://raw.githubusercontent.com/SacredWoobie/woobies-mission-control/v0.3.0/docs/images/v0.3.0/flight-dashboard-landscape.png">
    <img src="https://raw.githubusercontent.com/SacredWoobie/woobies-mission-control/v0.3.0/docs/images/v0.3.0/flight-dashboard-landscape.png" width="900" alt="Woobie's Mission Control v0.3.0 Flight dashboard">
  </a>
</p>

## Start here

| If you want to... | Go to... |
| --- | --- |
| Install Mission Control for the first time | [Getting Started](Getting-Started) |
| Choose Dashboard, ESP32, or both | [Installation Options](Installation-Options) |
| Move from 0.2.x or an early React build | [Upgrading to v0.3.0](Upgrading-to-v0.3.0) |
| Understand the launcher and DLL repair | [Launcher and Service Maintenance](Launcher-and-Service-Maintenance) |
| Learn what each scene displays | [Flight](Flight-Dashboard), [Mission Control](Mission-Control-Overview), or [VAB/SPH](VAB-and-SPH) |
| Configure Notes or hidden panels | [Notes and Panel Customization](Notes-and-Panel-Customization) |
| Diagnose a problem | [Troubleshooting](Troubleshooting) |

## What v0.3.0 includes

- A compiled React/TypeScript dashboard delivered through the local Python telemetry server; end users do not install Node.js, Vite, or pnpm.
- A complete Flight workspace for navigation, orbit, resources, thermal, electrical, science, staging, target, docking, and Notes telemetry.
- A read-only Mission Control overview for program totals, contracts, vessels, Kerbonauts, and combined Stock/Kerbal Alarm Clock alarms.
- A VAB/SPH craft summary with mass, cost, parts, stages, crew capacity, resources, and live MechJeb staging analysis.
- Responsive landscape and portrait layouts plus persistent instrument-style panel collapse controls.
- Automatic stock thermal monitoring in watts when System Heat is not available; System Heat telemetry remains in kilowatts.
- The complete v0.2.4 launcher compatibility preflight, targeted service repair, connection test, update controls, Notes integration, and bounded reconnect behavior.
- Optional ESP32 stage/abort controls with independent local arm gates.

## Scene map

| KSP scene | Dashboard view |
| --- | --- |
| Space Center or Tracking Station | Read-only Mission Control overview |
| VAB or SPH | Craft Summary and editor staging analysis |
| Flight | Complete Flight dashboard |
| Main menu or no kRPC connection | Linking/offline state; load a save before troubleshooting |

## Download

- [Download Woobies-Mission-Control-v0.3.0.zip](https://github.com/SacredWoobie/woobies-mission-control/releases/download/v0.3.0/Woobies-Mission-Control-v0.3.0.zip)
- [Download the SHA-256 checksum](https://github.com/SacredWoobie/woobies-mission-control/releases/download/v0.3.0/Woobies-Mission-Control-v0.3.0.zip.sha256)
- [Read the v0.3.0 release notes](https://github.com/SacredWoobie/woobies-mission-control/releases/tag/v0.3.0)

This is an unofficial community project and is not affiliated with or endorsed by the developers or publishers of Kerbal Space Program or any supported mod.
