# Historial de desarrollo de AZTA

## 17 de diciembre de 2026 · Carrusel de portada

- Base revisada en main, 5ebc735. YouTube rechazaba la página /watch del iframe. Solo las flechas y el teclado activaban la URL /embed/.
- Se inicializan el reproductor y el contador desde HOME_VIDEOS en js/main.js. Editar solo esa lista, en orden de presentación. Se conservan los siete vídeos, el diseño y la navegación circular. Se cambia la URL del script para renovar la caché.
- Despliegue a7c4eb9 verificado en la URL habitual de GitHub Pages tras recargar. En Chrome de escritorio cargaron las siete portadas con sus identificadores y contadores correctos, sin reproducción automática. Probadas ambas flechas y los saltos 1 → 7 y 7 → 1. Sin errores de consola atribuidos a la web.
- Pendiente de comprobar en móvil y confirmar el avance de la reproducción manual. En el navegador remoto el primer vídeo mostró los controles, pero el tiempo seguía en cero al comprobarlo.

## 17 de diciembre de 2026 · Próximas actuaciones

- Retirada la ficha del concierto navideño. El acordeón queda vacío y cerrado por defecto hasta la próxima actualización.
