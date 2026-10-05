# Usage guide

## First start

1. Open **Settings → Configure TMDB…** and paste your TMDB read access token.
2. If you want, choose the language in **Settings → Language…** and the theme in the **Theme** menu.
3. Click **New request**.

## Registering a request

1. Copy the movie or series URL on TMDB (for example `https://www.themoviedb.org/movie/603`).
2. In **New request**, paste it into **TMDB URL**.
3. Choose the **Requester** (if there are none, create one first in **Settings → Manage requesters…**), the
   **Status**, the **Download method**, the **Priority** and the **Request date**, and add the **Download link**
   and the **Notes** if you wish.
4. Click **Save**. On saving, TMDB is queried and the title, year, type, synopsis and poster are filled in. It is
   also queried when you **edit** a request, so you need a connection and the TMDB URL must still be valid.

## Following and editing requests

- **Double-click** a row to open its record, change the status or priority, or click **Open link**.
- **Delete** removes the request, after confirmation.
- The typical status flow is: Requested → Searching → Downloaded → Uploaded → Notified. "Fix" marks the ones that
  need to be redone.

## Filtering and sorting

The top bar combines the title search with the status, type, requester, priority and date filters. The sort button
toggles between "Oldest first" and "Newest first". The counter at the bottom says how many requests are shown.

## Clearing the notified ones

**Clear notified** deletes every request in the "Notified" status, after confirmation with the exact number.

## Managing requesters

**Settings → Manage requesters…** creates, edits (renames, and updates their requests) and deletes requesters.
When one is deleted, its requests are left without a requester.

## Backups

One is made when the application starts (the last ten are kept). **Back up now** makes another, and **Restore
backup…** replaces the data with a chosen copy; it first saves one of the current state and the application closes,
so you can open it again.

## Language and theme

**Settings → Language…** and the **Theme** menu restart the application when applied. The poster size is adjusted
with the slider in the **Theme** menu and is remembered.

See also: [Troubleshooting](en-01-7-troubleshooting).
