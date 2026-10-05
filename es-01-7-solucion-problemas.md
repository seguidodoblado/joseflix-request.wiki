# Solución de problemas

## «Configura el token de TMDB desde Ajustes»

Todavía no has guardado el token. Ábrelo en **Ajustes → Configurar TMDB…** y pega el token de acceso de lectura de
la API (el largo, que empieza por `eyJ`, no la clave corta).

## «URL TMDB no válida»

La URL tiene que ser de una película o una serie, por ejemplo `https://www.themoviedb.org/movie/603` o
`https://www.themoviedb.org/tv/1396`. Las de personas, colecciones o la portada no sirven.

## Falla la consulta a TMDB

Si el token es correcto y la URL también, puede ser un problema de conexión o que TMDB no responda. La petición no
se guarda si la consulta falla: vuelve a intentarlo.

## No aparece el póster

Se descarga al guardar la petición. Si TMDB no tiene póster, o la descarga falló, la ficha se guarda sin él. Los
pósters están en `~/.local/share/joseflix-request/posters/`.

## Una copia restaurada no se ve

Tras **Restaurar copia de seguridad…** la aplicación se cierra a propósito: vuelve a abrirla para ver los datos
restaurados. Antes de restaurar se guarda una copia del estado anterior en `backups/`.

## El tema o el idioma no cambian al momento

Es normal: cambiar de tema o de idioma **reinicia** la aplicación, porque en Cinnamon/Mint un cambio de tema con la
ventana ya mostrada no se repinta. Si no se abre de nuevo, ábrela tú.

## Tras actualizar desde la 1.0.3

El código pasó de `/opt/joseflix-request` a `/usr/share/joseflix-request` y el identificador de la aplicación
cambió; tus datos y tu configuración (`~/.local/share/joseflix-request/`) siguen igual. Cierra del todo la
aplicación antes de instalar la nueva versión.

## El icono no aparece tras actualizar una instalación anterior

Cierra la sesión y vuelve a entrar, o ejecuta `gtk-update-icon-cache -f -t /usr/share/icons/hicolor`.

## «GTK 4/PyGObject no está instalado» (al ejecutar desde el código fuente)

```bash
sudo apt install python3-gi gir1.2-gtk-4.0
```

## Otras limitaciones conocidas

- Solo hay una ventana de la aplicación a la vez.
- La lista de peticionarios del filtro se carga al abrir: un peticionario nuevo aparece en él al reiniciar.
- Los datos son locales: no hay sincronización entre equipos.

Ver también: [Guía de uso](es-01-5-guia-uso).
