# Flight Dashboard

> Applies to Woobie's Mission Control v0.3.0.

<p align="center">
  <a href="https://raw.githubusercontent.com/SacredWoobie/woobies-mission-control/v0.3.0/docs/images/v0.3.0/flight-dashboard-landscape.png">
    <img src="https://raw.githubusercontent.com/SacredWoobie/woobies-mission-control/v0.3.0/docs/images/v0.3.0/flight-dashboard-landscape.png" width="900" alt="Populated v0.3.0 Flight dashboard">
  </a>
</p>

The Flight view keeps the active vessel's important telemetry visible on a second display. Data is read-only; flight actions remain in KSP except for the separately configured ESP32 control pad.

## Panels

| Panel | Information |
| --- | --- |
| Time & Comms | Universal time, mission elapsed time, link state, and optional RemoteTech delay |
| Ascension | Navball, heading, pitch, roll, SAS source/mode, throttle, altitude, orbit, speeds, and sparklines |
| Consumables | Vessel-total and current-stage resources using shared resource colors |
| Heat Management | System Heat loops in kW, or automatic stock part-temperature and heat-flux monitoring in W |
| Electricity | Total output plus reactor, solar, RTG, alternator, fuel-cell, and other contributors |
| Science | Recoverable/transmittable science, experiment count, biome, situation, and career science total |
| Staging Analysis | Atmospheric or vacuum delta-v, TWR, burn time, and per-stage results |
| Target | Target orbit, distance, relative velocity, and docking alignment when available |
| Pinned note | One optional read-only note selected from the Notes drawer |

## Ascension and SAS

The navball uses the familiar blue sky and ochre ground treatment. Sparklines fill their available chart width and begin accumulating from the moment the feed connects.

The gray SAS tile reports:

- **SAS** when stock SAS is active;
- **Smart A.S.S (MechJeb)** when MechJeb controls attitude;
- **Off** when neither source is active.

When Smart A.S.S is active, KSP can briefly toggle stock SAS before MechJeb takes control again. The dashboard filters that transient state rather than flashing the wrong source.

## Staging mode

Use **VAC** or **ATMO** in Staging Analysis. The active choice is blue and applies to summary and per-stage values. Atmospheric results depend on the current flight conditions; vacuum results show the vacuum simulation.

## Panel collapse behavior

Use a panel's hide control to collapse it. A compact instrument icon appears on the left rail; select that icon to restore the panel. Visibility choices persist in browser storage.

The Flight restore icons represent the panel rather than using text: clock, navball, fuel gauge, thermometer, lightning bolt, flask, stylized delta-v, bullseye, notebook, and thumbtacked notebook.

- Datalink starts collapsed after a successful connection.
- Notes remains independently available below Datalink.
- A pinned note, when present, is restored from the bottom of the Flight panel icon list.

## Responsive layout

The dashboard uses the same telemetry in landscape and portrait. Landscape fills multiple columns across a normal 1080p monitor. Portrait reorganizes the panels into narrower columns and uses bounded internal scrolling for long content rather than allowing one list to stretch the entire page.

See [Notes and Panel Customization](Notes-and-Panel-Customization) for Notes, pinning, favorites, and layout persistence.
