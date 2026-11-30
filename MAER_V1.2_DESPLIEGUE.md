# Actualización aditiva MAER por código · v1.2
Repositorio: academia-teseracto/matematicas · rama main.
La actualización añade un buscador persistente sobre el portal v1.1 sin sustituir el catálogo, sus prácticas, fracciones ni la antigua guía de parábolas.

## Subida
1. Guarda una copia de la versión actual del repositorio.
2. Descomprime **Teseracto_Matematicas_v1.2_MAER_GitHub.zip**.
3. En GitHub, Add file → Upload files. Arrastra los **contenidos** del ZIP: index.html (único archivo existente que se reemplaza), la carpeta maer/ y los dos nuevos .md dentro de docs/. No arrastres el ZIP cerrado ni una carpeta contenedora adicional.
4. Confirma los cambios en main. No borres ningún archivo anterior. Si index.html se ha modificado desde la v1.1, integra únicamente la sección .maer-quick y sus estilos en el index vigente.
5. Settings → Pages: Deploy from a branch, main, / (root); si ya estaba activo, espera a que termine el despliegue.

URL del portal: https://academia-teseracto.github.io/matematicas/
URL del buscador: https://academia-teseracto.github.io/matematicas/maer/
Prueba de enlace: https://academia-teseracto.github.io/matematicas/maer/?codigo=B01P-01

## Alcance
296 ejercicios exactos o variantes, 27 familias, 976 pasos. 288 ejercicios impresos (176 en academia, revisión y diagnóstico; 112 en casa), más 8 variantes digitales opcionales.
La secuencia actual son 70 actividades de la V2 de cinco clases: parábolas, dominios, significado de límite, indeterminación 0/0, laterales/continuidad. La prueba diagnóstica de octubre va como anexo; no implica que sus contenidos se hayan impartido.
Los materiales son anónimos; las soluciones descargables en una web pública no son privadas. La edición sustituida V1 de cinco clases no se vuelve a imprimir: se utiliza su revisión V2.
La nueva lista de temas mencionada por el profesor todavía no se había adjuntado al crear esta versión; los ejercicios provienen de los materiales recuperados y de 8 variantes digitales opcionales.

## Pruebas
Comprobación de los 296 códigos y del contenido que renderiza el JavaScript, 27 métodos, 976 pasos y enlaces PDF sin códigos huérfanos. CSS preparado para adaptarse a las tres pantallas; la ejecución visual en navegador real no pudo completarse por no estar disponible el binario de Chromium.
