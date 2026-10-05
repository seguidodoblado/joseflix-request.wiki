# Instalación y configuración

## 1. Token de TMDB

La aplicación obtiene las fichas de [The Movie Database](https://www.themoviedb.org/). Necesitas el **token de
acceso de lectura de la API** (el largo, que empieza por `eyJ`) de tu cuenta de TMDB, y se configura en
**Ajustes → Configurar TMDB…**. Sin él no se puede guardar una petición, porque cada vez que se guarda se consulta la ficha.

## 2. Paquete DEB (recomendado)

Descarga el `.deb` de la [última release](https://github.com/seguidodoblado/joseflix-request/releases) e
instálalo:

```bash
sudo apt install ./joseflix-request_<versión>_all.deb
```

`apt` instala automáticamente `python3-gi` y `gir1.2-gtk-4.0` (GTK 4/PyGObject). El paquete instala el código en
`/usr/share/joseflix-request` (hasta la 1.0.3, en `/opt/joseflix-request`), con su `copyright`, el `changelog` y
páginas de manual en inglés y español (`man joseflix-request`). Tus datos, en
`~/.local/share/joseflix-request/`, no cambian al actualizar.

## Entorno de desarrollo

El paquete no tiene dependencias de tiempo de ejecución propias: solo el Python y las bibliotecas del sistema. Para
las herramientas de desarrollo (`pytest` y `ruff`) se usa un entorno virtual que hereda los paquetes del sistema,
porque PyGObject no se instala bien con `pip`:

```bash
sudo apt install python3-gi gir1.2-gtk-4.0 gettext
python3 -m venv --system-site-packages .venv
source .venv/bin/activate
pip install -e ".[dev]"
```

Ejecutar la aplicación desde el repositorio **con los datos aislados**, para no tocar los reales:

```bash
sh i18n-compile.sh
XDG_DATA_HOME=/tmp/joseflix-pruebas PYTHONPATH=src python3 -m joseflix_request
```

## Construir el paquete DEB desde el código

```bash
./build-deb.sh
sudo apt install ../joseflix-request_<versión>_all.deb
```

## Comprobaciones (para contribuir)

```bash
sh i18n-compile.sh   # compila las traducciones (las pruebas de idioma las necesitan)
pytest
ruff check .
./build-deb.sh && lintian --fail-on error ../joseflix-request_<versión>_all.deb
```

Las pruebas apuntan `XDG_DATA_HOME` a una carpeta temporal antes de importar el paquete, así que nunca tocan tus
datos. El CI de GitHub ejecuta esas mismas comprobaciones y construye el `.deb`. Al subir una etiqueta `vX.Y.Z`, el
workflow CD ejecuta el CI sobre ese commit y, solo si pasa, comprueba que la etiqueta coincide con
`debian/changelog` y deja la release en borrador con ese mismo `.deb` (no lo vuelve a construir), las notas y su
SHA-256, para que la revises y la publiques desde GitHub.

## Traducciones

```bash
./i18n-extract.sh   # regenera po/joseflix-request.pot y actualiza po/*.po con las cadenas nuevas
# traduce a mano las cadenas nuevas o marcadas "fuzzy" en po/<idioma>.po
./i18n-compile.sh   # compila a .mo
LANGUAGE=en XDG_DATA_HOME=/tmp/joseflix-pruebas PYTHONPATH=src python3 -m joseflix_request   # probarlo
```

`build-deb.sh` ya llama a `i18n-compile.sh`. Más detalle en
[`po/README.md`](https://github.com/seguidodoblado/joseflix-request/blob/main/po/README.md) del repositorio.

Ver también: [Guía de uso](es-01-5-guia-uso), [Estructura de archivos](es-01-6-estructura-archivos).
