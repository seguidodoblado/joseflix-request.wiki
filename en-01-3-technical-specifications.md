# Technical specifications

## Request data

Stored in an SQLite database (`joseflix.sqlite3`), table `requests`:

| Field | Content |
|---|---|
| `tmdb_id`, `tmdb_url` | Identifier and URL of the TMDB record |
| `media_type`, `title`, `year`, `overview` | Type, title, year and synopsis (from TMDB) |
| `poster_path` | Path of the downloaded poster |
| `requester`, `status`, `download_method`, `priority` | Requester, status, method and priority |
| `download_url`, `notes`, `request_date` | Link, notes and request date (YYYY-MM-DD) |

Requesters are in the `requesters` table. When a database from an earlier version is opened, the missing columns
(`priority`, `request_date`) are added and the names already present in the requests are registered as
requesters.

## Keys and displayed text

Statuses (`Solicitado`, `Buscando`, `Descargado`, `Subido`, `Notificado`, `Corregir`), types (`Película`, `Serie`),
methods (`Sin método`, `JDownloader`, `Transmission`, `aMule`) and priorities (`Alta`, `Normal`, `Baja`) are stored
in the database with that **Spanish key**, whatever the interface language. What the user sees (the emoji and the
translated name) comes from `models.label()`. Filters compare by key.

## TMDB lookup

From a `themoviedb.org/movie/<id>` or `/tv/<id>` URL:

1. The record is requested from `api.themoviedb.org/3/<movie|tv>/<id>?language=es-ES` with the token as `Bearer`.
2. If it has a poster, it is downloaded from `image.tmdb.org` (`w342` size) to `posters/<id>.jpg`, only once.
3. The title (or name, for series), year, synopsis and type are obtained.

Without a token the user is told to set it; a URL that is not a movie or series is rejected.

## Backups

When the application starts the database is copied to `backups/joseflix-YYYYMMDD-HHMMSS-micros.sqlite3` and the
**last ten** are kept. "Back up now" makes another on request. When restoring, a copy of the current state is
saved first and the application closes to apply the change.

## Interface language

The interface is available in Spanish and English through `gettext`: Spanish is the source language and English is
read from the `po/en.po` catalog (compiled to `.mo` when building the package and in CI, and not versioned). The
language is chosen in **Settings → Language…** (System, Español or English); with "System" it comes from the
desktop or the `$LANGUAGE` variable, and any other language falls back to Spanish.

## Theme

The theme is saved as `dark_theme` in `config.json` (`true`, `false` or absent to follow the system). It is applied
at startup, before the window is created: in Cinnamon/Mint changing the theme once the window is shown does not
repaint it, which is why changing it, like the language, **restarts** the application with a new process. The
sibling theme is derived from the system's (`ui/theming.py`).

## Settings

`config.json` stores the TMDB token (in clear text, with 600 permissions), the language, the theme, the poster size
and the sort direction. If no token is saved, the `TMDB_API_KEY` variable is used.

## Application ID

`io.github.seguidodoblado.JoseflixRequest` (formerly `es.joseflix.Request`). It does not affect the saved data.

See also: [Troubleshooting](en-01-7-troubleshooting), [Glossary](en-01-8-glossary).
