# Notes and Panel Customization

> Applies to Woobie's Mission Control v0.3.0.

<p align="center">
  <a href="https://raw.githubusercontent.com/SacredWoobie/woobies-mission-control/v0.3.0/docs/images/v0.3.0/notes-drawer.png">
    <img src="https://raw.githubusercontent.com/SacredWoobie/woobies-mission-control/v0.3.0/docs/images/v0.3.0/notes-drawer.png" width="540" alt="Woobie's Mission Control Notes drawer">
  </a>
</p>

## Notes integration

Notes support is optional and read-only. Select the main KSP folder in the launcher so Mission Control can locate the Notes mod's saved text files.

The Notes tab is available in every dashboard scene and supports:

- active-vessel Ship Log selection;
- saved-note search and filtered previous/next navigation;
- Dashboard-only favorites;
- text sizing from 8 px through 18 px;
- pinning one selected note into the Flight dashboard.

The note title, file information, text controls, and content remain in separate visual regions so long titles do not run underneath the size buttons.

Pinning another note replaces the existing pin. **Unpin** removes it. The pin lasts for the current Dashboard Feed session and appears only in Flight.

Mission Control does not create, edit, or delete Notes files. Displayed content is limited to the most recent 32 KiB of a note and is rendered as text rather than executable markup.

Favorites are stored in `%LOCALAPPDATA%\WoobiesMissionControl\notes_favorites.json`; they do not alter Notes files or the mod's configuration.

## Left restore rail

Flight and Mission Control panels collapse into square icons at the left edge. Hidden-panel choices persist in browser storage.

- Flight uses instrument icons for Time & Comms, Ascension, Consumables, Heat, Electricity, Science, Staging, Target, Notes, and a pinned note.
- Mission Control uses rocket, Kerbonaut, and alarm-clock icons.
- Datalink starts collapsed whenever the link is already connected and appears above Notes in every scene.
- Notes stays available independently even when every scene panel is visible.
- A pinned note's thumbtacked notebook icon appears last in the Flight list.

## Reset a hidden layout

Select each left-rail icon to restore its panel. If browser site data is cleared, ordinary panels return to their default visible state on the next load. Notes favorites are unaffected because they are stored by the local Python runtime, not in the browser.
