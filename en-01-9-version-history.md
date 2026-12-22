# Version history

This is a summary of the main milestones. The full, version-by-version detail is in
[`CHANGELOG.md`](https://github.com/seguidodoblado/joseflix-request/blob/main/CHANGELOG.md) in the repository.

## Current version: 1.1.1 (2026-12-22)

Three bugs fixed: restoring the oldest backup when the backups folder is full no longer deletes it before
restoring it; renaming a requester to a name that already exists now merges the two instead of raising an
integrity error; and the title is escaped when building the request editor's heading markup, so a title with "&"
(e.g. "Law & Order") no longer leaves it blank. Also, automated interface tests on the real window (49 tests in
total), the logo moves to `src/joseflix_request/assets/`, and `CONTRIBUTING`, `PRIVACY`, `README`, `SECURITY` and
`SUPPORT` each become a single bilingual file.

## Main milestones

- **0.1.0 / 1.0.0** — First version and migration to GTK 4 and PyGObject.
- **1.0.0-2 to 1.0.0-2ubuntu11** — First published release: request date with a calendar and ordering by it, poster
  sizes, request counter, backups and restore, status colors and the "Clear notified" button.
- **1.0.0-2ubuntu14** — Changing the theme restarts the application and derives the sibling of the system theme,
  keeping the accent; button to change the date order.
- **1.0.1-1** — Poster range up to 240 px and a delayed list rebuild while dragging the slider.
- **1.0.2-1** — Monochrome symbolic icons in the menus with the dark theme.
- **1.0.3-1** — "About" with the standard GNOME window.
- **1.1.0** — Spanish/English interface, system theme, Debian-compliant packaging, real application ID, tests, CI and
  CD, privacy and GPL-3.0-or-later license.
- **1.1.1** — Three bugs fixed (backups, merging requesters, title with "&"), automated interface tests, logo in
  `assets/` and bilingual community documents in a single file.

See also: [Troubleshooting](en-01-7-troubleshooting).
