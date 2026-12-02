# Semana 9 — Sustentación del análisis temporal

## 1. ¿Por qué un periodo 2026-A no equivale a una fecha?

Porque representa una clasificación académica y no un día específico del calendario. No permite determinar cuándo ocurrió un evento.

## 2. ¿Qué cantidad de registros se excluyeron por problemas de fecha y por qué?

Se excluyeron cuatro de los 170 eventos recibidos debido a incidencias relacionadas con fechas ausentes, imposibles o posteriores al corte establecido.

El conjunto temporal válido quedó conformado por 166 eventos.

## 3. ¿En qué se diferencian un conteo de eventos y un conteo de aprendices?

Un aprendiz puede tener varios eventos asociados. Por esta razón, los 166 eventos no representan 166 personas. El universo académico de referencia contiene 11 registros.

## 4. ¿Por qué una media móvil no debe presentarse como una predicción?

Porque utiliza observaciones históricas para suavizar fluctuaciones. No constituye por sí misma un modelo de pronóstico.

## 5. ¿Qué podría explicar un cambio semanal sin que haya cambiado el desempeño académico?

Los cambios en el calendario de actividades, la concentración de entregas, los retrasos en el registro o las diferencias en la captura de información.

## 6. ¿Qué eventos faltaría registrar para estimar tiempos reales de entrega o cumplimiento?

La asignación de actividades, las fechas límite, las fechas efectivas de entrega y los estados de cumplimiento de cada actividad.

## Sustentación para público no técnico

El análisis permitió identificar cómo cambia la cantidad de evidencias registradas durante diferentes semanas.

Se detectaron cuatro cambios relevantes. Sin embargo, estos cambios no demuestran necesariamente una mejora o disminución del rendimiento académico.

Los resultados permiten identificar periodos que requieren revisión, pero deben complementarse con información adicional antes de tomar decisiones.



# Cuestionario de conocimientos

## 1. ¿Por qué el texto 2026-A no puede tratarse como la fecha de un evento?

Porque identifica un periodo académico y no contiene una fecha específica.

## 2. ¿Qué efecto produce errors="coerce"?

Convierte las fechas imposibles o incompatibles en NaT. Esta conversión debe registrarse para garantizar la trazabilidad de las exclusiones.

## 3. Diferencia entre fecha de registro y fecha efectiva de entrega

La fecha de registro indica cuándo se incorporó la información al sistema. La fecha efectiva de entrega indica cuándo se realizó realmente la entrega.

## 4. ¿Para qué sirven los componentes .dt?

Permiten extraer el año, mes, día y semana ISO de una fecha para facilitar agrupaciones y análisis temporales.

## 5. ¿Por qué registrar el año ISO?

Porque una semana ISO puede pertenecer a un año diferente del año calendario, especialmente cerca del inicio o final de año.

## 6. Diferencias entre las frecuencias de resample()

- D: agrupa los registros por día.
- W-SUN: agrupa por semanas que finalizan el domingo.
- MS: agrupa por meses etiquetados con el primer día del mes.

## 7. ¿Qué significa una semana con cero eventos?

Significa que no existen eventos registrados para ese intervalo. No necesariamente implica ausencia de actividad académica.

## 8. ¿Qué representa una media móvil de tres semanas?

Representa el promedio de los eventos de tres semanas consecutivas. Los dos primeros periodos no cuentan con una ventana completa y, por tanto, no presentan una media móvil válida bajo este criterio.

## 9. ¿Qué representa cumsum()?

Calcula la suma acumulada de eventos. No equivale a contar personas únicas, porque una persona puede generar varios eventos.

## 10. ¿Por qué pct_change() debe multiplicarse por 100?

Porque devuelve una variación relativa en formato decimal. Multiplicarla por 100 permite expresarla como porcentaje.

## 11. ¿Qué hacer cuando el denominador anterior es cero?

Registrar la variación porcentual como no definida y utilizar la diferencia absoluta como información complementaria.

No se debe presentar un porcentaje infinito como un resultado válido.

## 12. ¿Por qué un cambio relevante no demuestra una mejora formativa?

Porque el indicador mide la cantidad de eventos registrados y no directamente el aprendizaje, la calidad de las evidencias ni el cumplimiento académico.

Se requiere información complementaria para evaluar el desempeño.