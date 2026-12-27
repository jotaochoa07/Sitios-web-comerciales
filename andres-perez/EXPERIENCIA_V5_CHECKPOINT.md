# Checkpoint Experiencia V5 · Hacer espacio

27 diciembre 2026 · Prototipo privado para revisión, sin publicar.

Se implementaron las cinco intervenciones aprobadas por Jota tras la auditoría de Astra (A1, A2, A3, A5, A6). V4.1 permanece intacta.

- Hero: legibilidad durante la salida, conservando la entrada del titular y la profundidad.
- Enfoque: acercamiento óptico de hasta 2,6 % en escritorio, puntos de lectura y línea ajustada al paso real; en móvil solo transición de puntos.
- Servicios y preguntas: acordeones nativos con transición de 220 ms en navegadores que la admiten. Reserva de altura en Servicios; interacción nativa como alternativa.
- Motion: geometría registrada, actualizaciones limitadas a escenas cercanas y escritura solo de valores modificados.
- Móvil: ajuste tipográfico y espacio interno del segundo bloque para anchos compactos.
- Se conservan nueve escenas, imágenes, contenido, testimonios reservados y agenda demostrativa; A4 no se ejecutó.

## Validación
Chrome escritorio y marcos móviles 390/320; navegación, puntos del corredor, teclado, acordeones, artículo y diálogo de agenda comprobados. Movimiento reducido simulado mediante copia temporal. En una muestra de una actualización del corredor se contaron 33→0 llamadas a getBoundingClientRect y 100→1 llamadas a setProperty. No es una medición de FPS, tiempo de respuesta o Core Web Vitals. Pendientes dispositivos físicos, otros motores y auditoría de accesibilidad/rendimiento completa.

Los HTML autocontenidos, fuentes, activos y registro de QA se respaldaron en destino privado. Se preservó V4.1, sin modificaciones. Próximo paso: revisión de Jota y validación profesional de fotografía, contenidos y autorización de testimonios; agenda real, administración y publicación solo después.
