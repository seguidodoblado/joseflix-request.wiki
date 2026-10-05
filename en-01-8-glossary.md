# Glossary

**Request**
: A record of a movie or series that someone asked for on the Plex server, with its status, priority and date.

**Requester**
: The person who makes a request. Managed in **Settings → Manage requesters…**.

**Status**
: Where the request stands: Requested, Searching, Downloaded, Uploaded, Notified or Fix.

**Notified**
: The person who asked for it already knows it is available. Notified requests can be cleared in one go.

**Download method**
: What is being used to get the title: JDownloader, Transmission, aMule, or "No method".

**TMDB (The Movie Database)**
: Public movie and series database from which the record and the poster are obtained from its URL.

**Read access token**
: TMDB's long credential (starts with `eyJ`) that the application needs to look records up. It is stored in
`config.json`, readable only by your user.

**Key**
: The Spanish value with which a status, type, method or priority is stored in the database (`Solicitado`,
`Película`…). It does not change with the interface language.

**Backup**
: A copy of the database in `backups/`. One is made when the application starts and the last ten are kept.

**Plex**
: Media server where the movies and series are published. Joseflix is the name of the author's server.

See also: [Technical Specifications](en-01-3-technical-specifications).
