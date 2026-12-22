# Estructura de archivos

## Datos de usuario

Todo en `~/.local/share/joseflix-request/` (o en `$XDG_DATA_HOME`):

| Ruta | Contenido |
|---|---|
| `joseflix.sqlite3` | Las peticiones y los peticionarios |
| `config.json` | Ajustes: token de TMDB (en claro, permisos 600), idioma, tema, tamaño de póster y orden |
| `backups/` | Las diez últimas copias de la base de datos |
| `posters/` | Pósters descargados (`<id de TMDB>.jpg`) |

## Código fuente (repositorio)

```
src/joseflix_request/
├── __init__.py      # __version__
├── __main__.py       # Punto de entrada: fija el idioma y lanza la interfaz
├── config.py          # Rutas, ajustes y copias de seguridad
├── store.py            # Base de datos SQLite: peticiones y peticionarios
├── tmdb.py              # Consulta de una ficha en TMDB y descarga del póster
├── models.py             # Claves de estados, tipos, métodos y prioridades, y su texto traducido
├── i18n/
│   └── __init__.py        # install() + _() + ngettext() (gettext, dominio "joseflix-request")
└── ui/
    ├── __init__.py         # paquete de la interfaz
    ├── gui.py               # Ventana principal, ficha, diálogos, menús y «Acerca de»
    └── theming.py            # Tema GTK hermano claro/oscuro e icono simbólico o de color según el modo
```

## Pruebas, calidad y empaquetado

```
tests/                 # pytest: ajustes y copias, base de datos, TMDB, claves, tema e i18n
└── gui/               # pruebas automáticas sobre la ventana real, aisladas (servidor X y D-Bus propios, sin red)
pyproject.toml         # dependencias, pytest (pythonpath=src) y ruff (línea de 100)
.github/workflows/
├── ci.yml             # tres jobs: ruff + pytest, pruebas de interfaz aisladas (Xvfb y D-Bus propios) y .deb + lintian; también reutilizable (workflow_call)
└── cd.yml             # al subir una etiqueta vX.Y.Z: ejecuta el CI y, si pasa, publica en borrador el .deb del CI
build-deb.sh           # construye el .deb (comprueba que las versiones coincidan, compila i18n)
debian/                # control, rules, changelog, copyright, postinst, .desktop, lanzador y manuales
i18n-extract.sh        # regenera po/joseflix-request.pot y actualiza po/*.po
i18n-compile.sh        # compila po/*.po a src/joseflix_request/i18n/<idioma>/LC_MESSAGES/*.mo
po/                    # joseflix-request.pot, en.po y README.md
```

## Archivos instalados por el paquete

| Ruta | Contenido |
|---|---|
| `/usr/bin/joseflix-request` | Lanzador: fija `PYTHONPATH` y ejecuta `python3 -m joseflix_request` |
| `/usr/share/joseflix-request/` | Código de la aplicación (`joseflix_request/`, con las traducciones compiladas) |
| `/usr/share/applications/joseflix-request.desktop` | Entrada del menú de aplicaciones |
| `/usr/share/icons/hicolor/scalable/apps/joseflix-request.svg` | Icono |
| `/usr/share/man/man1/joseflix-request.1.gz` y `/usr/share/man/es/man1/joseflix-request.1.gz` | Página de manual, en inglés y en español |
| `/usr/share/doc/joseflix-request/` | `copyright` y `changelog.Debian.gz` |

Hasta la 1.0.3 la aplicación se instalaba en `/opt/joseflix-request`.

Ver también: [Especificaciones técnicas](es-01-3-especificaciones-tecnicas).
