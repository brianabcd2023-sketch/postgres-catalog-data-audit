# postgres-catalog-data-audit

Auditoría de datos, análisis estadístico de precios y simulación de riesgos sobre un catálogo de productos almacenado en **PostgreSQL**, desarrollado en **Python** con **Jupyter Notebook**.

## Qué analiza este proyecto

- **Conexión y extracción desde PostgreSQL:** consulta directa a la vista `public.v_catalogo_auditoria` mediante `psycopg2` y `pandas`.
- **Detección de outliers y estadística descriptiva:** cálculo de cuartiles (`Q1: 46.95`, `Mediana: 190.85`, `Q3: 524.47`) y rango intercuartílico (`IQR: 477.51`) con diagramas de caja (*boxplots*).
- **Distribución y ajuste log-normal:** transformación `log10` sobre los precios unitarios y superposición de la campana de Gauss teórica (`mu` y `sigma`).
- **Simulación de Monte Carlo:** simulación de **10.000 pedidos** aleatorios de 20 artículos para estimar escenarios por percentiles (`P5: $4,483`, `P50: $9,178`, `P95: $22,494`).
- **Auditoría de empaque y parsing con Regex:** detección de inconsistencias entre presentación y cantidad real en **526 de 8.262 artículos (6,4%)**, y extracción de volumen y material mediante expresiones regulares (`re`) para comparar el precio por litro.

## Tecnologías utilizadas

- Python (`pandas`, `numpy`, `matplotlib`, `psycopg2`, `re`)
- PostgreSQL
- Jupyter Notebook
