# Especificaciones técnicas

## Datos de una petición

Se guardan en una base SQLite (`joseflix.sqlite3`), tabla `requests`:

| Campo | Contenido |
|---|---|
| `tmdb_id`, `tmdb_url` | Identificador y URL de la ficha en TMDB |
| `media_type`, `title`, `year`, `overview` | Tipo, título, año y sinopsis (de TMDB) |
| `poster_path` | Ruta del póster descargado |
| `requester`, `status`, `download_method`, `priority` | Peticionario, estado, método y prioridad |
| `download_url`, `notes`, `request_date` | Enlace, notas y fecha de solicitud (AAAA-MM-DD) |

Los peticionarios están en la tabla `requesters`. Al abrir una base de una versión anterior se añaden las columnas
que faltan (`priority`, `request_date`) y se registran como peticionarios los nombres que ya figuraban en las
peticiones.

## Claves y textos mostrados

Los estados (`Solicitado`, `Buscando`, `Descargado`, `Subido`, `Notificado`, `Corregir`), los tipos (`Película`,
`Serie`), los métodos (`Sin método`, `JDownloader`, `Transmission`, `aMule`) y las prioridades (`Alta`, `Normal`,
`Baja`) se guardan en la base con esa **clave en español**, sea cual sea el idioma de la interfaz. Lo que ve el
usuario (el emoji y el nombre traducido) sale de `models.label()`. Los filtros comparan por clave.

## Consulta a TMDB

A partir de una URL `themoviedb.org/movie/<id>` o `/tv/<id>`:

1. Se pide la ficha a `api.themoviedb.org/3/<movie|tv>/<id>?language=es-ES` con el token como `Bearer`.
2. Si tiene póster, se descarga de `image.tmdb.org` (tamaño `w342`) a `posters/<id>.jpg`, una sola vez.
3. Se obtienen el título (o el nombre, en series), el año, la sinopsis y el tipo.

Sin token se avisa de que hay que configurarlo; una URL que no sea de película o serie se rechaza.

## Copias de seguridad

Al abrir la aplicación se copia la base a `backups/joseflix-AAAAMMDD-HHMMSS-micros.sqlite3` y se conservan las
**diez últimas**. «Copia de seguridad ahora» hace otra a petición. Al restaurar, antes se guarda una copia del
estado actual y la aplicación se cierra para aplicar el cambio.

## Idioma de la interfaz

La interfaz está en español y en inglés con `gettext`: el español es el idioma fuente y el inglés se lee del
catálogo `po/en.po` (compilado a `.mo` al construir el paquete y en el CI, no se versiona). El idioma se elige en
**Ajustes → Idioma…** (Sistema, Español o English); con «Sistema» se toma el del escritorio o la variable
`$LANGUAGE`, y cualquier otro idioma cae en español.

## Tema

El tema se guarda como `dark_theme` en `config.json` (`true`, `false` o ausente para seguir el sistema). Se aplica
al arrancar, antes de crear la ventana: en Cinnamon/Mint cambiar el tema con la ventana ya presentada no la
repinta, por eso cambiarlo, igual que el idioma, **reinicia** la aplicación con un proceso nuevo. El tema hermano se
deriva del que tenga el sistema (`ui/theming.py`).

## Ajustes

`config.json` guarda el token de TMDB (en claro, con permisos 600), el idioma, el tema, el tamaño de póster y el
sentido del orden. Si no hay token guardado, se usa la variable `TMDB_API_KEY`.

## Identificador de la aplicación

`io.github.seguidodoblado.JoseflixRequest` (antes `es.joseflix.Request`). No afecta a los datos guardados.

Ver también: [Solución de problemas](es-01-7-solucion-problemas), [Glosario](es-01-8-glosario).
