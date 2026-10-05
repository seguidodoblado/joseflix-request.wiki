# Troubleshooting

## "Set the TMDB token from Settings" (Configura el token de TMDB desde Ajustes)

You have not saved the token yet. Set it in **Settings → Configure TMDB…** and paste the API read access token (the
long one, starting with `eyJ`, not the short key).

## "Invalid TMDB URL" (URL TMDB no válida)

The URL must be a movie or a series, for example `https://www.themoviedb.org/movie/603` or
`https://www.themoviedb.org/tv/1396`. Person, collection or home page URLs do not work.

## The TMDB lookup fails

If the token and the URL are right, it may be a connection problem or TMDB not responding. The request is not
saved if the lookup fails: try again.

## The poster does not show

It is downloaded when the request is saved. If TMDB has no poster, or the download failed, the record is saved
without it. Posters are in `~/.local/share/joseflix-request/posters/`.

## A restored backup is not visible

After **Restore backup…** the application closes on purpose: open it again to see the restored data. Before
restoring, a copy of the previous state is saved in `backups/`.

## The theme or language does not change right away

That is normal: changing the theme or the language **restarts** the application, because in Cinnamon/Mint a theme
change with the window already shown is not repainted. If it does not open again, open it yourself.

## After updating from 1.0.3

The code moved from `/opt/joseflix-request` to `/usr/share/joseflix-request` and the application ID changed; your
data and settings (`~/.local/share/joseflix-request/`) stay the same. Close the application completely before
installing the new version.

## The icon does not show up after updating a previous install

Log out and in again, or run `gtk-update-icon-cache -f -t /usr/share/icons/hicolor`.

## "GTK 4/PyGObject is not installed" (when running from source)

```bash
sudo apt install python3-gi gir1.2-gtk-4.0
```

## Other known limitations

- There is only one application window at a time.
- The requester list in the filter is loaded at startup: a new requester appears in it after a restart.
- The data is local: there is no sync between computers.

See also: [Usage Guide](en-01-5-usage-guide).
