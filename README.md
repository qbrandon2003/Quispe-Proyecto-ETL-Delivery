# 🍔 Pipeline ETL & Inteligencia de Mercado — Food Delivery

Trabajo Práctico Integrador del módulo **Python para Análisis de Datos (ETL en Databricks)** — Data Academy Latam.
**Instructor:** Ing. Christian Condori · **Autor:** [Quispe Huauquisto, Brandon Raul]

---

## 🎯 Contexto de negocio
Una startup de Food Delivery quiere expandirse en Estados Unidos. Antes de decidir en qué ciudades invertir, el directorio necesita entender cómo operan los competidores, qué categorías dominan y cómo se comportan los precios por región.

Este proyecto construye un **pipeline ETL completo en Databricks**. Extrae los datos crudos de scraping, los limpia y los guarda como una tabla gobernada en **Unity Catalog**. Después responde las preguntas del CEO con **Spark SQL** y gráficos ejecutivos.

## 🏗️ Arquitectura

| Fase | Qué se hace | Herramienta |
|---|---|---|
| 📥 **EXTRACT** | Lectura de `restaurants.csv` y de los 10 archivos particionados de `restaurant-menus.csv` | Pandas (`read_csv` + `concat`) |
| 🧹 **TRANSFORM** | Mapeo de rangos de precio, split de direcciones, limpieza de texto, casteo numérico y filtros de calidad | Pandas |
| 🗄️ **LOAD** | Conversión a Spark y carga como tabla Delta `catalogo.esquema.master_food_data` | `spark.createDataFrame` + `saveAsTable` |
| 📊 **BI** | Consultas SQL sobre la tabla del catálogo y gráficos para el CEO | `spark.sql().toPandas()` + Seaborn / Matplotlib |

## 📁 Estructura del repositorio

```
├── Notebooks/
│   ├── NB_01_02_03.ipynb   → Fases EXTRACT, TRANSFORM y LOAD
│   └── NB_04.ipynb         → Fase BUSINESS INTELLIGENCE (reporte al CEO)
├── restaurant-menus.csv/   → 10 archivos CSV con los platos de cada restaurante
├── restaurants.csv/        → Catálogo maestro de restaurantes
└── Trabajo Práctico Integrador - Pipeline ETL Databricks.pdf
```

## 🧹 Principales transformaciones
- **Rango de precios:** `$`, `$$`, `$$$` y `$$$$` se traducen a *Económico*, *Moderadamente caro*, *Caro* y *Muy caro* con un diccionario y `.map()`.
- **Direcciones:** se separan en `calle`, `ciudad` y `estado_zip`. Se usa `.str.rsplit(',', n=3)` porque cerca del 3% de las direcciones traen una suite u oficina que, con un split normal, terminaría en la columna `ciudad`.
- **Precios de platos:** se pasan de texto (`"15.99 USD"`) a `float` y se eliminan los precios nulos, en 0 y negativos.
- **Filtros de calidad:** se quitan los restaurantes sin puntaje y se dejan solo los consolidados (`ratings > 100`) antes del `INNER JOIN`.

## 📊 Hallazgos para el CEO

| Pregunta | Resultado |
|---|---|
| 🗺️ ¿Dónde hay más restaurantes consolidados? | **Milwaukee** (123) y **Seattle** (119) lideran, con casi tres veces más que la tercera ciudad. |
| 💲 ¿El mercado es caro? | **No.** El 67% de los restaurantes son *Económicos* y menos del 1% son *Caros*. |
| 🏙️ ¿Dónde es más caro comer? | En **Seattle** (~$12 por plato), frente a ~$9.50 en Milwaukee. |
| 🏆 ¿Más caro = mejor calidad? | **No.** Los restaurantes económicos y los moderados tienen un score casi igual (≈4.6), y los caros puntúan menos (4.45). |

## ▶️ Cómo ejecutarlo
1. Conectar este repositorio en Databricks como **Git folder**.
2. En `NB_01_02_03`, ajustar la variable `RUTA_BASE` con la ruta del Git folder y ejecutar todo (*Run all*).
3. Ejecutar `NB_04`. La primera celda instala `seaborn`, que no viene en el cómputo Serverless.

## 🛠️ Tecnologías
Databricks (Serverless) · Unity Catalog · Delta Lake · PySpark · Spark SQL · Pandas · NumPy · Matplotlib · Seaborn · GitHub
