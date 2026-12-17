# Historial de desarrollo de AZTA

## 17 de diciembre de 2026 · Carrusel de portada

- Base revisada en main, 5ebc735. YouTube rechazaba la página /watch del iframe. Solo las flechas y el teclado activaban la URL /embed/.
- Se inicializan el reproductor y el contador desde HOME_VIDEOS en js/main.js. Editar solo esa lista, en orden de presentación. Se conservan los siete vídeos, el diseño y la navegación circular. Se cambia la URL del script para renovar la caché.
- Pruebas en la web anterior de escritorio. Reproducido el fallo inicial y comprobados los reproductores al navegar de 1 a 7 y de 7 a 1. Prueba local con DOM simulado de ambas vueltas completas y sus contadores.
- Resuelto el bloqueo de acceso de la integración. Tras desplegar, comprobar la primera carga, las dos flechas y la reproducción manual de cada vídeo en escritorio y móvil.
