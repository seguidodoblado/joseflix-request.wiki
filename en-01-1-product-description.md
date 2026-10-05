# Product description

## What is it?

Joseflix Request is a desktop application for Linux (GTK 4 + PyGObject) to manage the movie and series requests of
the **Joseflix** Plex server. It is meant for personal use: it has no server, creates no accounts and keeps all
its data on the user's computer.

## Target audience

Whoever runs a Plex server and receives requests from other people (family, friends) and needs to keep track of
what was requested, who asked for it, where it stands and how it is being downloaded.

## Problem it solves

Requests arrive as loose messages and get lost. Joseflix Request gathers them in one list:

- **Fills in the record by itself**: you paste the TMDB URL and the application gets the title, year, type,
  synopsis and poster.
- **Tracks each request**: requester, status (requested, searching, downloaded, uploaded, notified or to fix),
  download method, priority and request date.
- **Filters and sorts**: by title, status, type, requester, priority and date.
- **Protects the data**: automatic backup when the application starts and restore from Settings.

## What it does NOT do

- It does not connect to Plex or manage the library: it only keeps the log of the requests.
- It does not download the movies or series: it stores the method and the link you give it.
- It does not notify the requesters: you mark the "Notified" status yourself.
- It does not sync between computers: the data is local.

See also: [Technical Specifications](en-01-3-technical-specifications), [Glossary](en-01-8-glossary).
