# Descripción del producto

## ¿Qué es?

Joseflix Request es una aplicación de escritorio para Linux (GTK 4 + PyGObject) para gestionar las peticiones de
películas y series del servidor Plex **Joseflix**. Está pensada para un uso personal: no tiene servidor, no crea
cuentas y todos los datos se guardan en el equipo del usuario.

## Público objetivo

Quien administra un servidor Plex y recibe peticiones de otras personas (familia, amistades) y necesita llevar la
cuenta de qué se ha pedido, quién lo ha pedido, en qué punto está y cómo se está descargando.

## Problema que resuelve

Las peticiones llegan por mensajes sueltos y se pierden. Joseflix Request las reúne en una lista:

- **Rellena la ficha sola**: pegas la URL de TMDB y la aplicación obtiene el título, el año, el tipo, la sinopsis y
  el póster.
- **Sigue cada petición**: peticionario, estado (solicitado, buscando, descargado, subido, notificado o a
  corregir), método de descarga, prioridad y fecha de solicitud.
- **Filtra y ordena**: por título, estado, tipo, peticionario, prioridad y fecha.
- **Protege los datos**: copia de seguridad automática al abrir la aplicación y restauración desde Ajustes.

## Qué NO hace

- No se conecta a Plex ni gestiona la biblioteca: solo lleva el registro de las peticiones.
- No descarga las películas ni las series: guarda el método y el enlace que tú indicas.
- No avisa a los peticionarios: el estado «Notificado» lo marcas tú.
- No sincroniza entre equipos: los datos son locales.

Ver también: [Especificaciones técnicas](es-01-3-especificaciones-tecnicas), [Glosario](es-01-8-glosario).
