# Entrega-TFI-Comision-25262---AAC
Comision 25262 - Trabajo Final Integrador -  Adriana A. Cruz - DNI 26689598

# Proyecto Final Data Analytics: Análisis de Rendimiento Comercial y ROI de Marketing

Este repositorio contiene el análisis completo de datos de ventas, marketing y clientes de 2024, desarrollado como el Proyecto Final de Python para Data Analytics. El objetivo principal es evaluar el comportamiento comercial, medir la rentabilidad de las campañas de marketing (ROI) y generar *insights* para la toma de decisiones estratégicas.

---

##  Hallazgos (Key Insights)

* **Catálogo Equilibrado y de Bajo Riesgo:** La contribución de ingresos está distribuida de manera casi idéntica entre las tres categorías principales (Electrodomésticos, Electrónica, Decoración), asegurando una base de ingresos estable.
* **ROI de Marketing Elevado:** Los costos de las campañas son extremadamente bajos en relación con los ingresos que generan, produciendo una Ganancia Diaria Neta (Net Index) que es **más del doble** que la de las ventas sin campaña.
* **Canales Estratégicos:** **Email** y **RRSS** son los canales más rentables y eficientes, mientras que la ciudad de **Mar del Plata** se identifica como el objetivo geográfico principal para futuras campañas segmentadas.
* **Productos Clave:** **Lámpara de Mesa** y **Auriculares** son los principales impulsores de ingresos.

---

##  Estructura del Proyecto

El análisis se lleva a cabo en el *notebook* principal (`CRUZ_ADRIANA_TFI.ipynb`), que sigue una metodología de 4 etapas (ETL, Análisis Cuantitativo, Visualización).

| Archivo/Directorio | Descripción |
| :--- | :--- |
| **`CRUZ_ADRIANA_TFI.ipynb`** | **Notebook Principal:** Contiene la ejecución completa del proyecto: carga de datos, limpieza, transformaciones ETL, cálculos de índices netos, generación de todos los reportes y visualizaciones (Matplotlib, Seaborn, Plotly). |

En el ZIP
| **`originales/`** | Contiene las fuentes de datos CSV originales (`ventas.csv`, `marketing.csv`, `clientes.csv`). |
| **`Datos Limpios/`** | **Salida de la Etapa 2 (ETL):** Contiene los DataFrames limpios y normalizados listos para el análisis (`ventas_etl.csv`, `clientes_etl.csv`, `mktg_etl.csv`). |
| **`reportes/`** | **Salida de la Etapa 3/4:** Almacena los informes clave generados (Ej., `ventas_top80_completo.csv`, `comparativo_ventas_producto_canal.csv`). |

---

##  Metodología y Trazabilidad (Índice de Contenido)

El flujo de trabajo refleja la ejecución secuencial de las actividades originales, ajustadas para el uso eficiente de Pandas.

### ETAPA 1 — RECOPILACIÓN Y PREPARACIÓN DE DATOS

* Actividad 1.1 – Creación del documento y carga de DataFrames.
* Actividad 1.4 – Introducción a Pandas: Análisis exploratorio inicial (EDA).
* Actividad 1.5 – Calidad de datos: Identificación de valores nulos y duplicados.

### ETAPA 2 — PREPROCESAMIENTO, LIMPIEZA Y CÁLCULOS BÁSICOS

* Actividad 2.1 – Limpieza de datos (Manejo de Nulos, Duplicados, Fechas, y Normalización).
* **Actividad 1.3 (Reporte)** – Estructuras de Datos: Reporte de estadísticas descriptivas y Top Products.
* **Actividad 1.2 (Script)** – Script básico: Cálculo de ventas mensuales usando DataFrames limpios.
* Actividad 2.2 – Transformación de datos: Tabla de productos de alto rendimiento (TOP 80%).
* Actividad 2.3 – Agregación: Resumen de ventas por categoría.
* Actividad 2.4 – **Integración de datos:** Combinación de ventas y marketing para el Índice Neto Diario.

### ETAPA 3 — ANÁLISIS ESTADÍSTICO Y CONSOLIDACIÓN

* Actividad 3.1 – Estadística descriptiva: Medidas de tendencia central y dispersión.
* Actividad 3.2 - Análisis Exploratorio de Datos (EDA)
* Actividad 3.3 – Correlación: Análisis de relación entre Precio y Cantidad.
* Actividad 3.4 – Consolidación de datos: Guardado de los datasets finales.

### ETAPA 4 — VISUALIZACIÓN DE DATOS Y PRESENTACIÓN FINAL

* Actividad 4.1 – Visualización con Matplotlib
* Actividad 4.2 - Visualizacion con Seaborn 
* Actividad 4.3 – Visualización interactiva con Plotly (Treemap de Rentabilidad y Segmentación de Clientes).
* Actividad 4.4 – Presentación final.

---

##  Dependencias (Libraries)

Para ejecutar el notebook, se requieren las siguientes librerías de Python:

* `pandas`
* `numpy`
* `os`
* `datetime`
* `matplotlib.pyplot`
* `seaborn`
* `plotly.express`
* `ipywidgets` (para el dashboard interactivo)
