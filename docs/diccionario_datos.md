# Diccionario de datos — Semana 8 (fuentes simuladas)

Los archivos son **ficticios** y no contienen información institucional oficial ni datos personales reales.

| Archivo | Campos clave | Unidad de observación |
|---|---|---|
| `semana5_seguimiento_transformado.csv` | `documento`, `ficha`, `prioridad_revision`, `promedio_dos_notas`, indicadores de calidad | Registro de seguimiento ficticio (puede tener conflictos) |
| `catalogo_fichas_simulado.csv` | `ficha`, `programa_catalogo`, `regional_catalogo`, `modalidad_catalogo` | Ficha única |
| `evidencias_simuladas_semana8.csv` | `id_evidencia`, `documento`, `ficha`, `tipo_evidencia`, `estado_entrega` | Evento (relación 1:N con un documento/ficha) |
| `seguimiento_periodo_b_simulado.csv` | `documento`, `ficha`, `periodo`, `nota_python`, `nota_datos` | Seguimiento por periodo |

Los umbrales y etiquetas del caso se usan únicamente con fines pedagógicos.
