# RetroPlay Studio

🎮 **RetroPlay Studio** es un prototipo web adaptable a móviles y PC para organizar una biblioteca retro y personalizar controles táctiles.

## Primera versión — v0.1

- Importación local de archivos y detección básica por extensión.
- Biblioteca con búsqueda y eliminación de entradas.
- Editor visual de controles: arrastra los botones, cambia el tamaño y guarda perfiles globales o por juego.
- Gestor para guardar códigos de trucos como notas asociadas a un juego.
- Preferencias de calidad, resolución, FPS, volumen y filtro.
- Catálogo inicial de sistemas previstos.

## Ejecutar

Abre `index.html` en un navegador moderno o publica el repositorio con GitHub Pages.

## Importante: alcance del prototipo

Esta versión **todavía no ejecuta juegos ni incluye motores de emulación**. El importador registra los nombres y metadatos de los archivos seleccionados; no conserva los archivos binarios después de cerrar o recargar la página. Los trucos se guardan como notas y todavía no se aplican al juego. Las opciones gráficas son preferencias guardadas para futuras integraciones.

La siguiente etapa será añadir almacenamiento local persistente y conectar motores compatibles, verificando compatibilidad, licencias y requisitos de cada plataforma. Los usuarios deben importar únicamente archivos que tengan derecho a utilizar.

## Tecnologías

- HTML
- CSS
- JavaScript
- localStorage para preferencias y metadatos locales

## Licencia

MIT. Los motores de emulación y otros componentes de terceros conservarán sus propias licencias.
