# File structure

## User data

Everything in `~/.local/share/joseflix-request/` (or in `$XDG_DATA_HOME`):

| Path | Content |
|---|---|
| `joseflix.sqlite3` | The requests and the requesters |
| `config.json` | Settings: TMDB token (in clear text, 600 permissions), language, theme, poster size and order |
| `backups/` | The last ten copies of the database |
| `posters/` | Downloaded posters (`<TMDB id>.jpg`) |

## Source code (repository)

```
src/joseflix_request/
├── __init__.py      # __version__
├── __main__.py       # Entry point: sets the language and launches the interface
├── config.py          # Paths, settings and backups
├── store.py            # SQLite database: requests and requesters
├── tmdb.py              # TMDB record lookup and poster download
├── models.py             # Keys of statuses, types, methods and priorities, and their translated text
├── i18n/
│   └── __init__.py        # install() + _() + ngettext() (gettext, domain "joseflix-request")
└── ui/
    ├── __init__.py         # interface package
    ├── gui.py               # Main window, record, dialogs, menus and About window
    └── theming.py            # Light/dark sibling GTK theme and icon (symbolic/colored) depending on the mode
```

## Tests, quality and packaging

```
tests/                 # pytest: settings and backups, database, TMDB, keys, theme and i18n
└── gui/               # automated tests on the real window, isolated (own X server, D-Bus, no network)
pyproject.toml         # dependencies, pytest (pythonpath=src) and ruff (line length 100)
.github/workflows/
├── ci.yml             # three jobs: ruff + pytest, isolated GUI tests (own Xvfb/D-Bus) and .deb + lintian; also reusable (workflow_call)
└── cd.yml             # when a vX.Y.Z tag is pushed: runs CI and, if it passes, publishes the CI's .deb as a draft
build-deb.sh           # builds the .deb (checks version consistency, compiles i18n)
debian/                # control, rules, changelog, copyright, postinst, .desktop, launcher and manual pages
i18n-extract.sh        # regenerates po/joseflix-request.pot and updates po/*.po
i18n-compile.sh        # compiles po/*.po to src/joseflix_request/i18n/<language>/LC_MESSAGES/*.mo
po/                    # joseflix-request.pot, en.po and README.md
```

## Files installed by the package

| Path | Content |
|---|---|
| `/usr/bin/joseflix-request` | Launcher: sets `PYTHONPATH` and runs `python3 -m joseflix_request` |
| `/usr/share/joseflix-request/` | Application code (`joseflix_request/`, with the compiled translations) |
| `/usr/share/applications/joseflix-request.desktop` | Application menu entry |
| `/usr/share/icons/hicolor/scalable/apps/joseflix-request.svg` | Icon |
| `/usr/share/man/man1/joseflix-request.1.gz` and `/usr/share/man/es/man1/joseflix-request.1.gz` | Manual page, in English and Spanish |
| `/usr/share/doc/joseflix-request/` | `copyright` and `changelog.Debian.gz` |

Up to 1.0.3 the application was installed in `/opt/joseflix-request`.

See also: [Technical Specifications](en-01-3-technical-specifications).
