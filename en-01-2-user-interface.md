# User interface

## Main window

A single window (1100×700 by default, resizable) with three areas:

- **Menu bar**, with three buttons: **Settings**, **Theme** and **Help**, and on the right the **Clear notified**
  button.
- **Filter bar**: title search, and dropdowns for **Status**, **Type**, **Requester** and **Priority**, a **Date**
  field (YYYY-MM-DD, a part is accepted), a sort button and the **New request** button.
- **Request list**, one row per request, with a counter below ("12 requests").

## Settings menu

- **Configure TMDB…**: the TMDB read access token.
- **Language…**: System, Español or English. It is applied by restarting the application.
- **Manage requesters…**: create, edit and delete requesters.
- **Back up now** and **Restore backup…**.

## Theme menu

- **System mode**, **Light mode** and **Dark mode**. Changing the theme restarts the application.
- **Poster size**: a slider from 64 to 240 pixels.

## Help menu

- **About**: the standard GNOME window with the logo, version, author (with the e-mail as a link), the repository
  link, the GPL-3.0-or-later license, the TMDB credits and, with the interface in English, the translator credits.

## List row

Each row shows the poster, the title and year, the type, requester and date, the download method, the priority
(in its color) and the status. "Searching" and "Notified" rows have a soft background color. A double click opens
the record.

## Request record

A window with the synopsis and the poster, and the fields **TMDB URL**, **Requester**, **Download link**,
**Notes**, **Request date** (with a calendar), **Status**, **Type**, **Download method** and **Priority**. The
buttons are **Cancel**, **Open link** (if there is one), **Delete** (with confirmation) and **Save**.

## Theme and icons

"Light" and "Dark" switch to the sibling GTK theme of the one the system has, keeping the accent (`Mint-Y-Aqua` ↔
`Mint-Y-Dark-Aqua`). The menu icons are symbolic (monochrome) with the dark theme and colored with the light one.

See also: [Usage Guide](en-01-5-usage-guide).
