# 🛍️ Clustering Jerárquico Aglomerativo – Segmentación de Clientes de Tienda

¿Alguna vez te has preguntado cómo agrupar a los clientes de un negocio sin saber de antemano cuántos tipos de clientes existen?

Este cuaderno resuelve exactamente eso: utiliza **clustering jerárquico aglomerativo** para segmentar automáticamente a los clientes de una tienda según su comportamiento de compra, sin necesidad de etiquetas previas.

---

## 🎯 ¿Qué hace este proyecto?

El objetivo es dividir a los clientes en grupos (clusters) con características similares, basados en:

- **Ingresos anuales**
- **Puntuación de gasto (Spending Score)**

Así el negocio puede diseñar estrategias de marketing dirigidas a cada segmento, en lugar de tratar a todos los clientes por igual.

---

## 📊 ¿Con qué datos trabajamos?

Se utiliza el archivo **`Mall_Customers.csv`**, que contiene información anónima de clientes de un centro comercial.

Entre sus columnas más importantes están:

| Columna | Qué representa |
|---------|----------------|
| `CustomerID` | Identificador del cliente |
| `Gender` | Género |
| `Age` | Edad |
| `Annual Income (k$)` | Ingreso anual en miles de dólares |
| `Spending Score (1-100)` | Puntuación de gasto (de 1 a 100) |

> ⚠️ **Nota:** Este archivo de datos **no está incluido** en el repositorio por motivos de privacidad y tamaño. Debes descargarlo por tu cuenta y colocarlo en la misma carpeta que el cuaderno.

---

## 🧠 ¿Cómo funciona el análisis?

El flujo del cuaderno es el siguiente:

1. **Carga y exploración** de los datos con `pandas`.
2. **Preprocesamiento**: selección de variables relevantes y escalado.
3. **Matriz de distancias**: se calcula qué tan parecidos son los clientes entre sí.
4. **Dendrograma**: se dibuja un árbol jerárquico para visualizar cómo se agrupan los clientes y decidir cuántos clusters son los óptimos.
5. **Clustering aglomerativo**: se aplica `AgglomerativeClustering` de `scikit-learn`.
6. **Visualización**: se grafican los segmentos resultantes en un diagrama de dispersión.

---

## 🛠️ Tecnologías utilizadas

- **Python 3**
- **Jupyter Notebook**
- **pandas** – manipulación de datos
- **numpy** – operaciones numéricas
- **matplotlib** y **seaborn** – visualización de gráficos
- **scipy** – cálculo de distancias y jerarquías
- **scikit-learn** – modelo de clustering

---

## ▶️ Cómo ejecutar el cuaderno

1. Clona este repositorio o descarga los archivos:

   ```bash
   git clone https://github.com/TU_USUARIO/TU_REPOSITORIO.git
   ```

2. Asegúrate de tener **`Mall_Customers.csv`** en la misma carpeta que el cuaderno.

3. Instala las dependencias:

   ```bash
   pip install pandas numpy matplotlib seaborn scipy scikit-learn jupyter
   ```

4. Abre el cuaderno:

   ```bash
   jupyter notebook Clustering_jerarquico_aglomerativo_tienda.ipynb
   ```

   O súbelo a **Google Colab** y ejecútalo directamente desde el navegador.

5. Ejecuta las celdas en orden y observa el dendrograma y los clusters formados.

---

## 📈 Resultados esperados

Al finalizar el análisis obtendrás:

- Un **dendrograma** que muestra la jerarquía de agrupamiento de los clientes.
- Una recomendación del **número óptimo de clusters**.
- Un gráfico con los **segmentos de clientes** diferenciados por ingresos y gasto.
- Una interpretación de cada grupo (ej: clientes de bajo ingreso y bajo gasto, clientes VIP, etc.).

---

## 📁 Estructura del proyecto

```
6_Machine_Learning/
├── Clustering_jerarquico_aglomerativo_tienda.ipynb
├── Mall_Customers.csv          # (descárgalo por tu cuenta)
└── README.md                   # ← este archivo
```

---

## ✍️ Autor

**Eliseo Orta**  
Portafolio de proyectos de Machine Learning  
📧 tu-correo@ejemplo.com  
🐙 github.com/TU_USUARIO

---

> Desarrollado con ❤️ y Python. Si te sirve, ¡dale una ⭐ al repositorio!