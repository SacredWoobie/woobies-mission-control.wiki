# Flight Dashboard

> Applies to Woobie's Mission Control v0.4.2.

<p align="center">
  <a href="https://raw.githubusercontent.com/SacredWoobie/woobies-mission-control/v0.4.0/docs/images/v0.4.0/flight-dashboard-mission-planning.png">
    <img src="https://raw.githubusercontent.com/SacredWoobie/woobies-mission-control/v0.4.0/docs/images/v0.4.0/flight-dashboard-mission-planning.png" width="900" alt="Woobie's Mission Control v0.4.0 Flight dashboard with a pinned mission plan">
  </a>
</p>

The Flight view keeps the active vessel's important telemetry and assigned
mission plan visible on a second display. Most data is read-only. The dashboard
can create one explicitly previewed transfer node; executing that node and all
other flight actions remain in KSP.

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
| Mission Plan | Remaining budget, craft reserve, mission steps, and transfer readiness for the assigned craft |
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

Each stage shows its KSP stage number, start-to-burnout TWR range, and estimated
burn time. The summary uses the active vessel and current reference body.

## Mission progress

An assigned Delta-V or Resonant Orbit plan appears as a normal Flight panel.
Mission steps are checked off by the player; Mission Control does not infer that
a burn or deployment is complete merely because time has passed.

For a saved MechJeb departure, **Check maneuver** compares the planned transfer
with the active parking orbit. **Create KSP node** appears only after a fresh
preview passes the readiness checks. See [Mission Planning](Mission-Planning)
for the complete workflow.

## Panel collapse behavior

Use a panel's hide control to collapse it. A compact instrument icon appears on the left rail; select that icon to restore the panel. Visibility choices persist in browser storage.

The Flight restore icons represent the panel rather than using text: clock, navball, fuel gauge, thermometer, lightning bolt, flask, stylized delta-v, bullseye, notebook, and thumbtacked notebook.

- Datalink starts collapsed after a successful connection.
- Notes remains independently available below Datalink.
- A pinned note, when present, is restored from the bottom of the Flight panel icon list.

## Responsive layout

The dashboard uses the same telemetry in landscape and portrait. Landscape fills multiple columns across a normal 1080p monitor. Portrait reorganizes the panels into narrower columns and uses bounded internal scrolling for long content rather than allowing one list to stretch the entire page.

See [Notes and Panel Customization](Notes-and-Panel-Customization) for Notes, pinning, favorites, and layout persistence.
