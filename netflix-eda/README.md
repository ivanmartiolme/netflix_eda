Análisis Exploratorio del Dataset "Netflix Titles"

Este repositorio contiene un análisis completo del dataset Netflix Titles, que incluye más de 8.800 títulos del catálogo de Netflix con información sobre su tipo, país, reparto, fecha de incorporación, duración y más.

El objetivo del proyecto es aplicar un proceso ordenado de:
    1.Exploración del dataset
    2.Limpieza y normalización
    3.Visualizaciones básicas
    4. Conclusiones exploratorias

Este análisis forma parte de un ejercicio práctico de Análisis Exploratorio de Datos (EDA).

📂 Estructura del repositorio
├── data/
│   └── netflix_titles.csv
├── notebooks/
│   ├── 1_exploracion.ipynb
│   ├── 2_limpieza.ipynb
│   └── 3_visualizaciones.ipynb
├── README.md
└── requirements.txt (opcional)

1. Exploración del dataset

En este notebook se analiza:

    - Dimensiones del dataset
    - Tipos de datos
    - Valores nulos
    - Duplicados
    - Rango y coherencia de columnas
    - Distribuciones iniciales

Principales hallazgos:

    - Existen valores nulos en director, cast, country y date_added.
    - No hay registros duplicados en la clave primaria show_id.
    - Los formatos de fecha y duración requieren normalización.
    - Predominan títulos del tipo Movie.

2. Limpieza y normalización

Se realizaron las siguientes transformaciones:

    -Conversión de date_added a tipo fecha.
    -Separación de duration en:
        -duration_int (parte numérica)
        -duration_type ("min", "Season", etc.)
    -Eliminación de espacios y valores extraños.
    -Normalización de categorías.
    -Tratamiento de valores nulos (mantenerlos cuando representaban ausencia real de información).

Todas las decisiones están justificadas dentro del notebook.

3. Visualizaciones básicas

Incluye al menos:

    ✔ Histograma de duración de películas
    ✔ Gráfica de barras de títulos por categoría/país
    ✔ Gráfico de líneas mostrando evolución de títulos añadidos por año
    ✔ Otros gráficos exploratorios para entender patrones del dataset

4. Conclusiones exploratorias

Se resumen los puntos más importantes encontrados durante el proyecto:

    - El catálogo está dominado por películas.
    - La plataforma ha aumentado el ritmo de incorporación de títulos desde 2015.
    - Los géneros dominantes están relacionados con drama y comedia.
    - La duración de las películas se distribuye principalmente entre 80 y 120 minutos.
    - La estructura del dataset es sólida, pero presenta valores nulos inevitables en columnas como director o cast.

Puedes leer las conclusiones completas en el/los notebooks finales.

Requisitos

Si deseas ejecutar el proyecto localmente:

pandas
numpy
matplotlib
seaborn
jupyter

Puedes instalarlo con:
pip install -r requirements.txt