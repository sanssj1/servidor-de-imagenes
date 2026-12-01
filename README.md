# SERVIDOR DE IMÁGENES

Sitio web informativo que presenta el proyecto de instalación de Ubuntu Server mediante FOG Project y tecnología PXE.

## Objetivo

Documentar de forma visual y clara la solución terminada: su arquitectura de red, el flujo de arranque, los servicios utilizados, las incidencias resueltas, los resultados y la demostración audiovisual de instalación.

## Secciones del sitio

- Proyecto y trabajo en equipo.
- Arquitectura de red.
- Cómo funciona el arranque PXE.
- Demostración de instalación de Ubuntu Server.
- Componentes y servicios.
- Registro fotográfico.
- Problemas y soluciones.
- Resultados del proyecto.
- Glosario del proyecto.

## Tecnologías y funcionalidades

- HTML5, CSS3 y JavaScript.
- Diseño responsive con menú móvil, animaciones y barra de progreso de lectura.
- Galería de fotografías con ampliación mediante lightbox.
- Botones para copiar comandos y fragmentos de configuración.
- Reproductor HTML5 para assets/videos/instalacion-ubuntu-server.mp4.

## Fotografías y video

La galería incorpora equipo-proyecto.png, rack-netplan.jpg, prueba-conectividad.jpg y diagnostico-interfaces.jpg. El video de demostración se incorporará en assets/videos/instalacion-ubuntu-server.mp4; mientras no esté disponible, la página muestra una presentación visual integrada en su lugar.

## Estructura de archivos

    /
    ├── index.html
    ├── styles.css
    ├── script.js
    ├── README.md
    |-- assets/fotos/equipo-proyecto.png
    |-- assets/fotos/rack-netplan.jpg
    |-- assets/fotos/prueba-conectividad.jpg
    |-- assets/fotos/diagnostico-interfaces.jpg
    |-- assets/videos/
        └── instalacion-ubuntu-server.mp4

## Uso local

Abrí index.html directamente en un navegador. Para probar el video y todos los recursos como en un sitio publicado, también podés servir la carpeta con cualquier servidor local estático.

## Publicación con GitHub Pages

1. Subí estos archivos a un repositorio de GitHub.
2. En Settings → Pages, elegí la rama principal y la carpeta raíz (/root).
3. Guardá la configuración y esperá la publicación.

Sitio público: https://sanssj1.github.io/servidor-de-imagenes/
