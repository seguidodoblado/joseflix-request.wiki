# Historial de versiones

Este es un resumen de los hitos principales. El detalle completo, versión a versión, está en
[`CHANGELOG.md`](https://github.com/seguidodoblado/joseflix-request/blob/main/CHANGELOG.md) del repositorio.

## Versión actual: 1.1.1 (2026-12-22)

Tres fallos corregidos: restaurar la copia de seguridad más antigua con la carpeta de copias llena ya no la borra
antes de restaurarla; renombrar un peticionario a un nombre que ya existe fusiona ambos en lugar de lanzar un error
de integridad; y el título se escapa al construir el marcado de la cabecera de la ficha, así que un título con «&»
(como «Law & Order») ya no la deja en blanco. Además, pruebas automáticas de la interfaz sobre la ventana real
(49 pruebas en total), el logotipo pasa a `src/joseflix_request/assets/`, y `CONTRIBUTING`, `PRIVACY`, `README`,
`SECURITY` y `SUPPORT` pasan a ser un único fichero bilingüe cada uno.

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
- **1.1.1** — Tres fallos corregidos (copias de seguridad, fusión de peticionarios, título con «&»), pruebas
  automáticas de la interfaz, logotipo en `assets/` y documentos de comunidad bilingües en un único fichero.

Ver también: [Solución de problemas](es-01-7-solucion-problemas).
