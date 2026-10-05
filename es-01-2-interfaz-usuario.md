# Interfaz de usuario

## Ventana principal

Una sola ventana (1100×700 por defecto, redimensionable) con tres zonas:

- **Barra de menús**, con tres botones: **Ajustes**, **Tema** y **Ayuda**, y a la derecha el botón **Limpiar
  notificados**.
- **Barra de filtros**: buscador de título, y desplegables de **Estado**, **Tipo**, **Peticionario** y
  **Prioridad**, campo de **Fecha** (AAAA-MM-DD, admite una parte), botón de orden y botón **Nueva petición**.
- **Lista de peticiones**, con una fila por petición, y debajo un contador («12 peticiones»).

## Menú Ajustes

- **Configurar TMDB…**: el token de acceso de lectura de TMDB.
- **Idioma…**: Sistema, Español o English. Se aplica reiniciando la aplicación.
- **Gestionar peticionarios…**: crear, editar y borrar peticionarios.
- **Copia de seguridad ahora** y **Restaurar copia de seguridad…**.

## Menú Tema

- **Modo del sistema**, **Modo claro** y **Modo oscuro**. Cambiar de tema reinicia la aplicación.
- **Tamaño de póster**: un control deslizante de 64 a 240 píxeles.

## Menú Ayuda

- **Acerca de**: ventana estándar de GNOME con el logotipo, la versión, el autor (con el correo como enlace), el
  enlace al repositorio, la licencia GPL-3.0 o posterior, los créditos de TMDB y, con la interfaz en inglés, los
  créditos de traducción.

## Fila de la lista

Cada fila muestra el póster, el título y el año, el tipo, el peticionario y la fecha, el método de descarga, la
prioridad (con su color) y el estado. Las filas «Buscando» y «Notificado» llevan un color de fondo suave. Un doble
clic abre la ficha.

## Ficha de la petición

Una ventana con la sinopsis y el póster, y los campos **URL TMDB**, **Peticionario**, **Enlace de descarga**,
**Notas**, **Fecha de solicitud** (con calendario), **Estado**, **Tipo**, **Método de descarga** y **Prioridad**.
Los botones son **Cancelar**, **Abrir enlace** (si hay uno), **Eliminar** (con confirmación) y **Guardar**.

## Tema e iconos

«Claro» y «Oscuro» cambian al tema GTK hermano del que tenga el sistema, conservando el acento (`Mint-Y-Aqua` ↔
`Mint-Y-Dark-Aqua`). Los iconos de los menús son simbólicos (monocromos) con el tema oscuro y de color con el
claro.

Ver también: [Guía de uso](es-01-5-guia-uso).
