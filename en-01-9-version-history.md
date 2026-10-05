# Version history

This is a summary of the main milestones. The full, version-by-version detail is in
[`CHANGELOG.md`](https://github.com/seguidodoblado/joseflix-request/blob/main/CHANGELOG.md) in the repository.

## Current version: 1.1.0 (2026-10-05)

Interface in Spanish and English, with **Settings → Language…**, and a System, Light or Dark theme with system
symbolic icons. The code moves from a single file to a package (`src/joseflix_request/`, with the interface in
`ui/`), the Debian package installs in `/usr/share/joseflix-request` and passes lintian with no errors, and the
application ID is `io.github.seguidodoblado.JoseflixRequest`. There are 46 tests, continuous integration and a
deployment that only leaves the release as a draft if CI passes. The privacy policy, the community documents in
Spanish and English are added and the license is GPL-3.0 or later. `config.json`, which stores the TMDB token, now
has 600 permissions.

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

See also: [Troubleshooting](en-01-7-troubleshooting).
