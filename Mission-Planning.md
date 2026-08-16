# Mission Planning

> Applies to Woobie's Mission Control v0.8.0.

The Delta-V and Resonant Orbit planners are available from the dashboard's
Tools rail in Mission Control, the VAB/SPH, and Flight. They use the body
catalog from the running game, including supported planet packs.

Planning does not change the active craft. The only direct KSP write in this
workflow is the separately confirmed creation of one maneuver node in Flight.

## Delta-V plans

Build a route by choosing the starting body and adding each destination or
intermediate stop. A stop can end at the surface or in a parking orbit, with
arrival choices such as powered capture, aerocapture, atmospheric landing, or
a user-defined reserve.

The planner provides two transfer modes:

- **Simple** calculates ideal MechJeb dates for the interplanetary legs in
  sequence.
- **Advanced** opens a porkchop plot for each eligible leg and saves the
  selected departure.

Local moon transfers that do not need a heliocentric window use the dashboard's
idealized orbital model. Custom Delta-V steps can be inserted for corrections,
rendezvous, or mission-specific reserves.

The result is a planning budget rather than a guarantee. Engine performance,
steering losses, inclination changes, aerobraking, and piloting can all change
the Delta-V actually required.

## Resonant Orbit plans

Choose the central body, target circular altitude, satellite count, and whether
deployment begins from a lower or higher resonant orbit. The planner shows:

- target, carrier, and resonant orbital periods;
- the deployment orbit's apoapsis and periapsis;
- separation timing and expected spacing;
- approximate line-of-sight coverage at the chosen altitude.

The result assumes evenly spaced satellites and ideal release timing. It is
intended as an operational guide, not an automated deployment script.

## Saving and assigning plans

Drafts are retained while you work. A named plan can be saved to the shared
Mission Control planner file and assigned to the active craft. The same
assignment then appears in the VAB/SPH or Flight when Mission Control can match
the craft identity.

In Flight, completed steps can be checked off and the latest completion can be
undone. Mission progress is a checklist controlled by the player; changing
scenes does not automatically mark a step complete.

Planner data is stored under `%LOCALAPPDATA%\WoobiesMissionControl` with bounded
history and backup recovery. Browser tabs connected to the same feed share the
same saved library.

When a saved plan is loaded, **Update plan** changes that record and **Save as
new** creates another. Confirmation and error feedback use a dedicated header
row so those messages remain visible without covering either save action.

## Transfer maneuver workflow

When the next incomplete step is a saved MechJeb departure, Flight compares the
plan with the active vessel:

1. Confirm the vessel is in the expected body and parking-orbit envelope.
2. Select **Check maneuver** to calculate the burn against the current orbit.
3. Review the actual node time and Delta-V beside the saved plan.
4. Select **Create KSP node** only if the preview is acceptable.

The preview is tied to the current browser connection and exact saved solution.
A reload, reconnect, or recalculation requires a fresh check. Mission Control
creates one node but does not execute it, control MechJeb, or advance the
mission checklist automatically.

## Supporting sources

Transfer calculations are powered in part by
[MechJeb 2](https://github.com/MuMech/MechJeb2). The resonant-orbit model is
derived from the MIT-licensed
[ResonantOrbitCalculator](https://github.com/linuxgurugamer/ResonantOrbitCalculator)
and Eric Meyer's original
[Resonant Orbit Calculator](https://meyerweb.com/eric/ksp/resonant-orbits/).
Mission Control's release package includes the applicable licenses, notices,
and bridge source.
