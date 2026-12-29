# Análisis de Establecimientos Educativos y Bibliotecas Populares en Argentina

Trabajo Práctico 01 de la materia **Laboratorio de Datos** (FCEN, UBA)

**Trabajo en equipo (4 integrantes).**

**Conclusión principal:** por provincia, donde hay más establecimientos educativos suele haber más bibliotecas populares, pero esa relación no se sostiene al comparar departamentos. [Informe completo](InformeFinal.pdf).

![Bibliotecas populares por provincia](Resultados/visualizacion-1-barras.png)

![Población en edad escolar y establecimientos por nivel](Resultados/visualizacion-2.png)

![Establecimientos y bibliotecas cada 1000 habitantes por departamento](Resultados/scatter-visualizacion-4.png)

## Cómo ejecutarlo

```bash
pip install -r requirements.txt
python TablasLimpieza/tablas-corregidas.py      # limpieza y modelo relacional
python Visualizaciones/visualizacion_2.py       # población vs. establecimientos
python Visualizaciones/visualizacion-3-boxplot.py
```

## Conclusiones

- La cantidad de establecimientos crece con la población en edad escolar de cada departamento.
- Hay departamentos con amplia cobertura educativa y ninguna biblioteca popular.
- La coincidencia provincial parece responder más a población y desarrollo urbano que a un vínculo directo.

## Descripción General

Este proyecto analiza la relación entre la oferta de Establecimientos Educativos (EE) y la presencia de Bibliotecas Populares (BP) a nivel departamental en Argentina, evaluando cómo se ajusta dicha infraestructura a la densidad poblacional por rangos etarios.

El desarrollo abarca desde el diagnóstico de calidad de datos bajo el marco GQM (Goal Question Metric) hasta la normalización en 3ra Forma Normal (3FN), el procesamiento ETL en Python/SQL y el análisis exploratorio visual (scatter plots, boxplots y gráficos de barras).

## Contenido y Metodología

- **Evaluación de Calidad (GQM):** Análisis de completitud, consistencia e integridad sobre las fuentes originales en 1FN.
- **Modelado Relacional:** Diseño de Diagrama Entidad-Relación (DER) y estructuración de tablas relacionales en Tercera Forma Normal (3FN).
- **Procesamiento y Normalización ETL:** Normalización de nombres de provincias/departamentos, mapeo de grupos etarios censales y tratamiento de valores nulos o atípicos con Pandas y SQL.
- **Consultas SQL:** Integración de datos relacionales para obtener rankings de oferta educativa por departamento y densidad poblacional.
- **Análisis Exploratorio y Visualización:** Análisis de correlación entre población en edad escolar y cantidad de EE, distribución de BP por departamento y detección de valores atípicos mediante boxplots interprovinciales.

## Fuentes de datos

El análisis procesa e integra tres fuentes de datos abiertos oficiales:

- [Padrón Oficial de Establecimientos Educativos 2022](https://www.argentina.gob.ar/educacion/evaluacion-e-informacion-educativa/padron-oficial-de-establecimientos-educativos)
- [Padrón de Bibliotecas Populares](https://datos.gob.ar/dataset/cultura-mapa-cultural-espacios-culturales)
- [Censo 2022 - Población por Departamento (INDEC)](https://www.indec.gob.ar/indec/web/Nivel4-Tema-2-41-165)

## Tecnologías Utilizadas

- **Lenguaje:** Python
- **Análisis y Manipulación:** Pandas
- **Base de Datos y Consultas:** SQL (DuckDB)
- **Visualización:** Matplotlib, Seaborn
- **Entorno de Desarrollo:** Spyder
