# VAB and SPH

> Applies to Woobie's Mission Control v0.8.0.

<p align="center">
  <a href="https://raw.githubusercontent.com/SacredWoobie/woobies-mission-control/v0.8.0/docs/images/v0.7.3/editor-catppuccin-portrait.png">
    <img src="https://raw.githubusercontent.com/SacredWoobie/woobies-mission-control/v0.8.0/docs/images/v0.7.3/editor-catppuccin-portrait.png" width="900" alt="Woobie's Mission Control v0.8.0 VAB workspace with staging, resources, electricity planning, and pinned plans">
  </a>
</p>

The Editor view combines craft identity and totals with MechJeb-backed staging,
resource inventory, read-only electricity planning, and compact pinned plans
before launch. It works in both the VAB and SPH.

## Craft overview

One full-width header groups the current craft's:

- name and save context;
- wet, dry, and resource mass;
- part, stage, and crew-capacity counts;
- total and resource cost;
- selected reference body, altitude, and Mach.

Mass, Build, and Cost use consistent high-contrast groups. Altitude and Mach
remain directly editable, and the reference-body list comes from the running
game so installed planet packs are available.

Changing the body or completing a numeric edit coalesces the conditions briefly,
then submits one recalculation. The last confirmed same-craft values remain
visible and labeled recalculating until the new results arrive. **Recalculate**
remains available as a manual fallback.

## Craft analysis

Staging Analysis and Craft Summary share a wide row.

Staging shows atmospheric and vacuum delta-v, start-to-burnout TWR, burn time,
and the current launch stage. Dense vehicles keep the active stage accessible
and explain omitted distant stages rather than silently truncating them. Valid
zero-delta-v terminal stages remain in the sequence.

Craft Summary is dedicated to the complete stock/mod resource inventory. Its
bars use the same color language as Flight consumables, and unavailable values
are not announced as valid zero. Craft totals come from KRPC.StageStats `0.2.10`;
full staging simulation additionally requires MechJeb 2 and
KRPC.WoobiesMechJeb `0.8.10`.

On an airless body, atmospheric and vacuum results converge while TWR follows
the selected body's gravity. Short-landscape layouts bound the staging list and
use compact two-column resources to remain inside the viewport.

## Electricity planner

The Electricity surface keeps live craft data and planning assumptions
separate. Its source-backed readout shows:

- total battery charge and capacity;
- generated and consumed EC/s in continuously visible component ledgers;
- current net rate and battery endurance;
- conservative circular-orbit eclipse time and whether the next eclipse holds;
- daylight recharge time and recurring-orbit sustainability.

The scenario rail can change body, altitude, shadow entry, sunlight
availability, and which consumer roles are included. Those controls are
session-only calculations: they do not toggle parts, edit action groups, or
mutate the craft.

WoobiesControlStats `0.2.21` prefers Dynamic Battery Storage's editor model when
that integration is ready and otherwise inventories supported stock modules.
Unavailable or warming data is labeled instead of being treated as zero. New
Craft clears the previous electrical snapshot immediately, and part or PAW
changes are refreshed by editor events plus a bounded compatibility check.

## Assigned plans

A saved Delta-V or Resonant Orbit plan assigned to the current craft appears as
a compact operational briefing beside the analysis.

- Resonant Orbit shows constellation count, carrier/deployment orbit facts, and
  an **EDIT PLAN** action that reopens that exact plan.
- Mission Plan compares budget with craft capability, highlights reserve or
  shortfall, shows the connected route, and expands long routes inside a bounded
  region.

Wide layouts keep Staging and Resource Inventory as the stable central core,
with Electricity alongside them and a dedicated third column when a companion
plan is pinned. The Editor remains read-only: checking off mission steps and
creating transfer nodes are Flight-only actions.
