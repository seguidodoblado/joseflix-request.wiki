# Installation & setup

## 1. TMDB token

The application gets the records from [The Movie Database](https://www.themoviedb.org/). You need the **API read
access token** (the long one, starting with `eyJ`) from your TMDB account, set in **Settings → Configure TMDB…**.
Without it a request cannot be saved, because every save looks the record up.

## 2. DEB package (recommended)

Download the `.deb` from the [latest release](https://github.com/seguidodoblado/joseflix-request/releases) and
install it:

```bash
sudo apt install ./joseflix-request_<version>_all.deb
```

`apt` automatically installs `python3-gi` and `gir1.2-gtk-4.0` (GTK 4/PyGObject). The package installs the code in
`/usr/share/joseflix-request` (up to 1.0.3, in `/opt/joseflix-request`), with its `copyright`, the `changelog` and
manual pages in English and Spanish (`man joseflix-request`). Your data, in `~/.local/share/joseflix-request/`,
does not change when updating.

## Development environment

The package has no runtime dependencies of its own: just the system's Python and libraries. For the development
tools (`pytest` and `ruff`) a virtual environment that inherits the system packages is used, because PyGObject
doesn't install well with `pip`:

```bash
sudo apt install python3-gi gir1.2-gtk-4.0 gettext
python3 -m venv --system-site-packages .venv
source .venv/bin/activate
pip install -e ".[dev]"
```

Run the application from the repository **with the data isolated**, so as not to touch the real data:

```bash
sh i18n-compile.sh
XDG_DATA_HOME=/tmp/joseflix-tests PYTHONPATH=src python3 -m joseflix_request
```

## Building the DEB package from source

```bash
./build-deb.sh
sudo apt install ../joseflix-request_<version>_all.deb
```

## Checks (for contributing)

```bash
sh i18n-compile.sh   # compiles the translations (the language tests need them)
pytest
ruff check .
./build-deb.sh && lintian --fail-on error ../joseflix-request_<version>_all.deb
```

The tests point `XDG_DATA_HOME` to a temporary folder before importing the package, so they never touch your data.
GitHub CI runs those same checks and builds the `.deb`. When a `vX.Y.Z` tag is pushed, the CD workflow runs CI on
that commit and, only if it passes, checks that the tag matches `debian/changelog` and leaves the release as a draft
with that same `.deb` (it doesn't build it again), the notes and its SHA-256, for you to review and publish from
GitHub. If anything fails, no draft is created.

## Translations

```bash
./i18n-extract.sh   # regenerates po/joseflix-request.pot and updates po/*.po with the new strings
# translate the new or "fuzzy" strings by hand in po/<language>.po
./i18n-compile.sh   # compiles to .mo
LANGUAGE=en XDG_DATA_HOME=/tmp/joseflix-tests PYTHONPATH=src python3 -m joseflix_request   # try it
```

`build-deb.sh` already calls `i18n-compile.sh`. More detail in the repository's
[`po/README.md`](https://github.com/seguidodoblado/joseflix-request/blob/main/po/README.md).

See also: [Usage Guide](en-01-5-usage-guide), [File Structure](en-01-6-file-structure).
