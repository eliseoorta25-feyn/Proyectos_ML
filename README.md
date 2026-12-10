# Clustering Jerárquico Aglomerativo - Tienda

Cuaderno de Jupyter que realiza segmentación de clientes de una tienda mediante **clustering jerárquico aglomerativo**.

## Objetivo

Agrupar a los clientes en segmentos con comportamientos similares, basados en variables como ingresos anuales y puntuación de gasto, para apoyar estrategias de marketing dirigido.

## Datos

El análisis utiliza el archivo `Mall_Customers.csv` (no incluido en este repositorio). Entre sus columnas se esperan encontrar:

- `CustomerID`
- `Gender`
- `Age`
- `Annual Income (k$)`
- `Spending Score (1-100)`

## Metodología

1. Carga y exploración de los datos.
2. Preprocesamiento y escalado de variables numéricas.
3. Cálculo de la matriz de distancias entre clientes.
4. Construcción del **dendrograma** para visualizar la jerarquía de clusters.
5. Selección del número óptimo de clusters.
6. Aplicación de `AgglomerativeClustering` (scikit-learn).
7. Visualización de los grupos resultantes.

## Requisitos

```bash
pip install pandas numpy matplotlib seaborn scipy scikit-learn jupyter
```

## Estructura del repositorio

```
.
├── Clustering_jerarquico_aglomerativo_tienda.ipynb
├── Mall_Customers.csv          # Archivo de datos (no incluido)
└── README.md
```

## Cómo usar

1. Clona este repositorio o descarga los archivos.
2. Coloca `Mall_Customers.csv` en la misma carpeta que el cuaderno.
3. Abre el archivo `.ipynb` con **Jupyter Notebook**, **JupyterLab** o **Google Colab**.
4. Ejecuta las celdas en orden.

## Resultados esperados

Se identifican varios segmentos de clientes diferenciados por nivel de ingreso y puntuación de gasto, representados gráficamente mediante un dendrograma y diagramas de dispersión.

---
