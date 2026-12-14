# pipeline-rca-cases

120 casos de fallas en pipelines PySpark con la causa raíz anotada. Datos
sintéticos. Es el conjunto de la tesis *Evaluación de agentes basados en
LLM para el diagnóstico de causa raíz en fallas de pipelines de datos*
(UNI, 2026). El código que lo genera está en
[pipeline-rca-agent](https://github.com/pv4r/pipeline-rca-agent).

## Estructura

```
casos/caso_XXXX/          log.txt, esquemas, estadísticas, historial_codigo.patch
etiquetas/caso_XXXX.json  categoría, origen y elemento afectado
linea_base/               resultados de un clasificador por reglas sobre el log
resultados_referencia/    1440 diagnósticos de MiniMax-M3.1-Flash (4 niveles x 3 repeticiones)
```

Categorías, 20 casos cada una:

- Datos: D1 cambio de tipo, D2 columna ausente o renombrada, D3 nulos
- Código: C1 error de lógica, C2 unión por clave no única
- Configuración: K1 ruta inexistente o sin permiso

Las etiquetas con `"ambiguo": true` (20 casos) tienen un log que apunta a
otra categoría.

## Citar

P. Vargas, "pipeline-rca-cases," versión 1.0, 2026. [En línea].
Disponible en: https://github.com/pv4r/pipeline-rca-cases

## Licencia

CC BY 4.0
