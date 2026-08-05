# VAB and SPH

> Applies to Woobie's Mission Control v0.4.3.

<p align="center">
  <a href="https://raw.githubusercontent.com/SacredWoobie/woobies-mission-control/v0.4.0/docs/images/v0.4.0/editor-vab-mission-plan.png">
    <img src="https://raw.githubusercontent.com/SacredWoobie/woobies-mission-control/v0.4.0/docs/images/v0.4.0/editor-vab-mission-plan.png" width="900" alt="Woobie's Mission Control v0.4.0 VAB analysis with a pinned resonant-orbit plan">
  </a>
</p>

The Editor view combines a stock/mod-resource Craft Summary with MechJeb-backed stage simulation before launch. It works in both the VAB and SPH.

## Craft Summary

- Wet mass, dry mass, and resource mass in kilograms.
- Part and stage counts.
- Crew capacity.
- Total and resource cost.
- Every stock or mod resource currently aboard the craft.

Resource bars use the same color language as Flight consumables. Craft Summary data comes from `KRPC.StageStats 0.2.7` and does not require a craft to be launched.

## Analysis conditions

Choose a reference body, altitude above sea level, and Mach number. The body list comes from the running game and therefore includes installed planet packs.

Changing the body or completing a numeric edit coalesces changes briefly, then
submits body, altitude, and Mach as one recalculation. The last confirmed
same-craft values remain visible and are labeled recalculating until the new
atmosphere and vacuum results are ready. **Recalculate** remains available as a
manual fallback.

## Editor staging analysis

Atmospheric and vacuum values are shown together for each propulsive stage:

- stage and total delta-v;
- start-to-burnout TWR;
- burn time;
- current launch stage.

On an airless body, atmospheric and vacuum results converge while TWR updates for the selected body's gravity.

The stage sequence includes valid zero-delta-v terminal stages, such as a final
decoupler, without hiding earlier powered stages. StageStats 0.2.7 publishes
completed editor snapshots promptly when exact MechJeb completion can be
proven and uses a conservative timed confirmation path otherwise.

Full stage simulation requires MechJeb 2 and `KRPC.WoobiesMechJeb`. If Craft
Summary works but staging does not, verify those integrations and use the
launcher's connection test.

## Assigned plan

A saved plan assigned to the current craft appears beside the editor analysis.
This makes it possible to compare the vehicle with its mission before launch.
The editor view is read-only: checking off mission steps and creating transfer
nodes are Flight-only actions.
