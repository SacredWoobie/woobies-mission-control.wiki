# Notes and Panel Customization

> Applies to Woobie's Mission Control v0.8.0.

## Notes integration

[zer0Kerbal's Notes (Kollege Ruled)](https://github.com/zer0Kerbal/Notes)
support is optional and read-only. Mission Control v0.8.0 is tested with Notes
`0.17.0.0`. Select the main KSP folder in the launcher so Mission Control can
locate the mod's saved text files.

The Notes drawer is available in every dashboard scene and supports:

- active-vessel Ship Log selection;
- saved-note search and filtered previous/next navigation;
- dashboard-only favorites;
- text sizing from 8 px through 18 px;
- pinning one selected note into Flight's Plan workspace.

Pinning another note replaces the existing pin. **Unpin** removes it. The pin
lasts for the current Dashboard Feed session. Mission Control does not create,
edit, or delete Notes files; displayed content is limited to the most recent
32 KiB and is rendered as text rather than executable markup.

Favorites are stored in
`%LOCALAPPDATA%\WoobiesMissionControl\notes_favorites.json`; they do not alter
Notes files or the mod's configuration.

## Flight panels

Ascension, Consumables, and Staging Analysis form the persistent vessel-state
region and remain expanded. Electricity, Heat, Science, and Target belong to
**MONITOR**. Pinned Mission, Resonant Orbit, and Notes panels belong to
**PLAN**.

Workspace panels collapse in place while keeping useful status and controls
visible. Hidden preferences from earlier releases migrate back into the owning
workspace. Restoring a panel selects that workspace, and **Rebalance**
recomputes lane placement without clearing panel state, focus, or scroll.

## Mission Control panels

Transfer Windows, Active Vessels, Astronaut Roster, Upcoming Alarms, and Active
Contracts remain consistently available. They no longer hide into a restore
rail. Celestial-body disclosures and the focused contract reader still provide
progressive disclosure inside those surfaces.

## Utility rail and reset behavior

The utility rail provides Datalink, Notes, and planning tools. Datalink's
refresh/off/on controls affect only the dashboard WebSocket and do not stop
Python, kRPC, or KSP.

Clearing browser site data restores default workspace visibility and layout on
the next load. Notes favorites remain because the local Python runtime stores
them separately.
