# Historial de versiones

Este es un resumen de los hitos principales. El detalle completo, versión a versión, está en
[`CHANGELOG.md`](https://github.com/seguidodoblado/joseflix-request/blob/main/CHANGELOG.md) del repositorio.

## Versión actual: 1.1.0 (2026-10-05)

Interfaz en español e inglés, con **Ajustes → Idioma…**, y tema Sistema, Claro u Oscuro con iconos simbólicos del
sistema. El código pasa de un único fichero a un paquete (`src/joseflix_request/`, con la interfaz en `ui/`), el
paquete Debian se instala en `/usr/share/joseflix-request` y pasa lintian sin errores, y el identificador de la
aplicación es `io.github.seguidodoblado.JoseflixRequest`. Hay 46 pruebas, integración continua y un despliegue que
solo deja la release en borrador si el CI pasa. Se añaden la política de privacidad, los documentos de comunidad en
español e inglés y la licencia es GPL-3.0 o posterior. `config.json`, que guarda el token de TMDB, pasa a permisos 600.

## Hitos principales

- **0.1.0 / 1.0.0** — Primera versión y migración a GTK 4 y PyGObject.
- **1.0.0-2 a 1.0.0-2ubuntu11** — Primera release publicada: fecha de solicitud con calendario y orden por ella,
  tamaños de póster, contador de peticiones, copias de seguridad y restauración, colores por estado y botón «Limpiar
  notificados».
- **1.0.0-2ubuntu14** — El cambio de tema reinicia la aplicación y deriva la variante del tema del sistema,
  conservando el acento; botón para cambiar el orden de la fecha.
- **1.0.1-1** — Rango de póster hasta 240 px y reconstrucción de la lista con retardo al arrastrar el control.
- **1.0.2-1** — Iconos simbólicos monocromos en los menús con el tema oscuro.
- **1.0.3-1** — «Acerca de» con la ventana estándar de GNOME.
- **1.1.0** — Idioma español/inglés, tema del sistema, paquete conforme a Debian, identificador real, pruebas, CI y
  CD, privacidad y licencia GPL-3.0 o posterior.

Ver también: [Solución de problemas](es-01-7-solucion-problemas).
