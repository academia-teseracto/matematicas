# Academia Teseracto · actualización MAER v1.3

## Instalación sobre el portal existente de GitHub Pages

Actualización sin subcarpetas, diseñada para el repositorio `academia-teseracto/matematicas`.
 
1. Descomprime el ZIP.
2. En https://github.com/academia-teseracto/matematicas abre la raíz del repositorio (normalmente rama `main`).
3. Elige **Add file → Upload files**. Sube directamente los archivos descomprimidos, no el ZIP.
4. Confirma los cambios (Commit changes). El `index.html` restaura la portada del portal matemático general; `404.html` ofrece compatibilidad con los antiguos enlaces. No borres las carpetas anteriores `assets`, `data`, `temas` ni los demás materiales.
5. Comprueba en Settings → Pages que el origen de la publicación sigue siendo la rama y carpeta raíz que usas antes. Espera al despliegue de Pages en Actions.
6. Comprueba:
   - Portal general: https://academia-teseracto.github.io/matematicas/
   - Biblioteca: https://academia-teseracto.github.io/matematicas/maer.html
   - Enlace directo: https://academia-teseracto.github.io/matematicas/maer.html?codigo=B01P01
   - Enlace anterior: https://academia-teseracto.github.io/matematicas/maer/?codigo=B01P-01 
   - Escribe `b 1 p 1`, `B01PP01` y `parabolla` para comprobar los alias y sugerencias.
7. Descarga los nuevos PDF desde MAER. No uses copias antiguas para imprimir nuevos cuadernos.

## Qué cambia

- 296 ejercicios, 27 procedimientos y 976 pasos conservados: las claves internas son estables.
- Códigos visibles sin guiones. Los guiones, espacios, tildes y mayúsculas son indiferentes; también se admiten alias con ceros iniciales omitidos si son inequívocos.
- Autocompletado, coincidencias aproximadas y búsqueda por tema en ambos buscadores MAER. Una aproximación requiere elegir una sugerencia para no abrir otro ejercicio por error.
- Cada índice PDF enlaza a la página real de su propio documento. Cada ejercicio enlaza a su explicación mediante una URL HTTPS absoluta. El pie de cada página vuelve al índice.
- La página MAER y los PDF están en la raíz y tienen nombres únicos. El sitio anterior y sus recursos permanecen; los nuevos archivos no requieren Python ni un servidor.
- Las descargas de GitHub Pages son públicas. Los materiales no incluyen datos personales de alumnos. No imprimir los solucionarios.

La aplicación funciona con HTML/CSS/JavaScript estático. Para que el enlace de un PDF llegue a Internet, la actualización debe estar publicada. Algunos visores de PDF muestran una alerta de seguridad al abrir un enlace externo; permite la apertura o usa un navegador normal y busca la clave.
