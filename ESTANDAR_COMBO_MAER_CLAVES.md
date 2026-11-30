# Academia Teseracto · Estándar de entrega de un combo MAER
**Versión operativa 1.0, 1 de diciembre de 2026.**

Esta especificación materializa la nueva exigencia del combo: una trazabilidad bidireccional entre el papel y la web. No altera ni da por aprobado el documento canónico MAER Capa 2 v0.1.

## Qué entrega cualquier combo
1. Cuaderno de academia, con enunciados, espacio de trabajo, progresión y claves por ejercicio.
2. Deberes de casa, con las mismas familias y variantes; cada enunciado lleva una clave exacta.
3. Guía de comprensión docente: explicar el propósito, prerrequisitos, qué se hace, por qué, cómo se verifica y cuál es el error típico. Soluciones del cuaderno y de casa.
4. Consulta digital, no destinada a impresión: índice por clave y soluciones razonadas; descargable desde la web.
5. PDF maestro con índice de bloques y todos los anteriores, con marcadores.
6. Web responsive de apoyo con buscador por clave, navegable por nivel y tema, avance y retroceso, visualización apropiada, pista y variantes. En cualquier punto del portal debe ser fácil encontrar la entrada del buscador.
7. Paquete de despliegue no destructivo y prueba de correspondencia PDF ↔ web antes de entregar.

## Registro común y estabilidad de las claves
- M01, M02…: familia estable de método. Sirve para explorar problemas relacionados.
- B01P-01: identificador estable de un ejercicio. En esta colección B = bloque de Bachillerato, P = práctica, R = revisión, H = casa. O = recuperación de octubre; N = colección de noviembre; F = ficha focal; R01 = refuerzo de rectas; D01 = diagnóstico; V = variante digital.
- Cada ejercicio contiene código único, familia, nivel de destreza, grupo, tipo, enunciado, pasos, apoyo visual y referencia de origen en el índice privado. Los datos web no incluyen identidad del alumnado.
- No reciclar, borrar ni renumerar una clave ya impresa. Corregir errores preservando la URL; para un enunciado nuevo asignar otra clave. Si se mueve una ruta, conservar redirección o alias. Los códigos pueden buscarse sin guiones y sin distinguir mayúsculas.
- URL persistente: https://academia-teseracto.github.io/matematicas/maer/?codigo=B01P-01 .
- Si se amplía con otras asignaturas, reservar un prefijo inequívoco, mantener los códigos ya utilizados y añadir al índice global.

## Criterios de validación
- Todos los códigos PDF existen en el registro web y abren el ejercicio exacto, no una solución de otro número.
- Todos los ejercicios tienen pasos no vacíos y apoyo visual adecuado (gráfica, recta numérica, representación de fracciones o transformación guiada).
- Cada método tiene ejemplos/variantes adicionales, pistas y una explicación de la decisión.
- Revisar matemáticas, signos, denominadores, extremos, huecos, límites, redondeos y el dominio original. Si una gráfica es ilustrativa, indicarlo como tal.
- El modo diagnóstico se resuelve sin consultar la explicación; no introducir derivadas en la secuencia de consolidación solo por estar en el anexo.
- Mantener la decisión MAER de diagnóstico, diana, regreso al objetivo real, práctica autónoma y revisión: 4/5 sin ayuda, en dos días separados al menos una semana y con una tarea diferente. El portal no certifica por sí solo el dominio del estudiante.
- Probar móvil, tableta y ordenador, teclado, enlaces y rutas relativas bajo el subdirectorio de GitHub Pages. No publicar nombres, informes internos, notas ni datos de menores.
