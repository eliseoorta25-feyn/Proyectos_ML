# 👤 Reconocimiento Facial con PCA y SVC

¿Es posible enseñarle a una computadora a reconocer rostros solo con imágenes?  
Este cuaderno muestra cómo hacerlo paso a paso usando **Machine Learning**: reducimos la complejidad de las caras con **PCA** (Análisis de Componentes Principales) y las clasificamos con una **Máquina de Vectores de Soporte (SVC)**.

---

## 🎯 ¿Qué hace este proyecto?

El objetivo es construir un sistema que pueda identificar a una persona a partir de su rostro, sin usar redes neuronales profundas. Para ello:

1. Cargamos imágenes de rostros.
2. Reducimos su dimensionalidad con **PCA**, quedándonos solo con las características más importantes (los "rostros propios" o *eigenfaces*).
3. Entrenamos un clasificador **SVC** para distinguir entre las diferentes personas.
4. Evaluamos el modelo con métricas como precisión, matriz de confusión y reporte de clasificación.

---

## 🖼️ ¿Con qué datos trabajamos?

Se utiliza el conjunto de datos **Olivetti Faces**, que contiene imágenes de rostros de 40 personas distintas (10 imágenes por persona).

En tu carpeta local deberías tener la carpeta `olivetti_faces/` con las imágenes.  
> ⚠️ **Nota:** Este conjunto de datos **no está incluido** en el repositorio por su tamaño. Debes descargarlo o tenerlo disponible localmente en la misma carpeta que el cuaderno.

---

## 🧠 ¿Cómo funciona el análisis?

El flujo del cuaderno es el siguiente:

1. **Carga de imágenes**: se leen los rostros y se convierten en matrices numéricas.
2. **Preprocesamiento**: se aplanan las imágenes y se separan en datos de entrenamiento y prueba.
3. **Reducción de dimensionalidad con PCA**: se comprimen cientos de píxeles en unos pocos componentes principales que capturan la esencia de cada rostro.
4. **Clasificación con SVC**: se entrena una máquina de vectores de soporte para predecir a quién pertenece cada rostro.
5. **Evaluación**: se mide el rendimiento del modelo con datos no vistos y se visualizan los errores mediante una matriz de confusión.

---

## 🛠️ Tecnologías utilizadas

- **Python 3**
- **Jupyter Notebook**
- **numpy** – operaciones con arrays e imágenes
- **pandas** – manejo de datos y resultados
- **matplotlib** y **seaborn** – visualización de rostros y métricas
- **scikit-learn** – PCA, SVC, train/test split, métricas de evaluación
- **PIL / OpenCV** (opcional) – carga y manipulación de imágenes

---

## ▶️ Cómo ejecutar el cuaderno

1. Clona este repositorio o descarga los archivos:

   ```bash
   git clone https://github.com/TU_USUARIO/TU_REPOSITORIO.git
   ```

2. Asegúrate de tener la carpeta **`olivetti_faces/`** con las imágenes en la misma ubicación que el cuaderno.

3. Instala las dependencias:

   ```bash
   pip install numpy pandas matplotlib seaborn scikit-learn jupyter
   ```

4. Abre el cuaderno:

   ```bash
   jupyter notebook Rec_Facial_PCA_Eliseo_Orta_SVC.ipynb
   ```

   O súbelo a **Google Colab** y ejecútalo desde el navegador (recuerda subir también las imágenes).

5. Ejecuta las celdas en orden y observa cómo el modelo aprende a distinguir rostros.

---

## 📊 Resultados esperados

Al finalizar el análisis tendrás:

- Una visualización de los **eigenfaces** (componentes principales que representan los rostros).
- Un modelo entrenado capaz de predecir la identidad de una persona a partir de su rostro.
- La **precisión** del modelo sobre datos de prueba.
- Una **matriz de confusión** que muestra en qué casos el modelo se confunde entre personas.

---

## 📁 Estructura del proyecto

```
6_Machine_Learning/
├── Rec_Facial_PCA_Eliseo_Orta_SVC.ipynb
├── olivetti_faces/             # Carpeta con las imágenes (local)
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