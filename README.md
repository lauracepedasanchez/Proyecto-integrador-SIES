# Proyecto-integrador-SIES
## Objetivo
Por medio del dataset de la Línea de Emergencias 123 de Bogotá, se aplicaron conceptos de Big Data, procesamiento distribuido en PySpark, almacenamiento columnar Parquet, análisis estadístico y visualización interactiva, con validación de portabilidad en Databricks.

## Periodo analizado
**Nov 2024 – Oct 2026** (`230,404` registros consolidados; `229,804` registros únicos válidos en las 20 localidades de Bogotá).

## Volumen consolidado en Parquet
`230,404` registros persistidos en formato columnar **Parquet** particionado por `ANIO` (`2024`, `2025` y `2026`).

## Análisis geográfico y criterios de depuración
En el dashboard se visualizan las **20 localidades oficiales de Bogotá** (códigos `01` a `20`, incluido Sumapaz), excluyendo trazablemente `SIN DATO` y `FUERA DE BOGOTÁ` (`598` registros en la auditoría del Parquet; `229,804` registros únicos en las 20 localidades al preparar el tablero), manteniendo el mismo criterio territorial de la Unidad 4.

Para garantizar coherencia entre indicadores, gráficas y filtros, se excluyen los registros `Sin Clasificar` en el tablero de modo que las tarjetas KPI, las visualizaciones de prioridad/severidad y el filtro de prioridad operen sobre las cuatro categorías clasificadas (`Critica`, `Alta`, `Media`, `Baja`). Asimismo, se corrigen caracteres dañados por codificación (`utf-8` / `iso-8859-1`) y se normalizan los tipos de incidente con tilde para evitar duplicados por variantes ortográficas.

## Arquitectura End-to-End
1. **Ingesta (`raw/*.csv`):** lectura multi-archivo delimitada por `;` con prueba de codificación (`utf-8` e `iso-8859-1`), validación de legibilidad y proyección temprana de columnas clave.
2. **Procesamiento en PySpark:** normalización de marcas temporales, enriquecimiento mediante *Broadcast Join* con el catálogo de localidades, homologación de prioridades y tipos de incidente, deduplicación y control de errores con `PipelineError` y bloques `try-except`.
3. **Almacenamiento (`processed/emergencias_24m_parquet`):** escritura segura en **Parquet** particionado por `ANIO` mediante directorio temporal de *staging* y liberación explícita de memoria con `unpersist()`.
4. **Visualización Interactiva (Dash + Plotly):** tablero en el puerto `8082` con mapa rotado de las 20 localidades, filtros sincronizados (vista temporal, mes/año/día, localidad, tipo de emergencia, prioridad, jornada y rango horario), seis visualizaciones coordinadas y descarga de réplica HTML autocontenida.

## Instrucciones de Despliegue

### Google Colab
1. Monta Google Drive y abre el cuaderno de la Actividad 5:
   ```python
   from google.colab import drive
   drive.mount("/content/drive")
