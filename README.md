# Análisis de Clúster — Caso Inmobiliaria (Data Science Fundamentals)

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/edifisivi-gif/ejercicio-de-cluster-analisisdatascience-fundamentals/blob/main/caso_inmobiliaria.ipynb)
![Python](https://img.shields.io/badge/Python-3.x-blue?logo=python&logoColor=white)
![Machine Learning](https://img.shields.io/badge/Unsupervised%20Learning-Clustering-orange)

Ejercicio práctico de segmentación no supervisada (*Cluster Analysis*) aplicado a un caso del sector inmobiliario, desarrollado en Python dentro del cuaderno `caso_inmobiliaria.ipynb`. El objetivo es identificar perfiles diferenciados de clientes a partir de variables financieras y sociodemográficas, y validar estadísticamente qué atributos explican mejor la cohesión y separación de los grupos.

---

## Objetivo

- Explorar y preparar los datos de clientes del caso inmobiliario.
- Aplicar técnicas de agrupamiento (*clustering*) para segmentar la base en grupos homogéneos.
- Evaluar el poder discriminante de cada variable mediante gráficos de error (media e intervalo de confianza del 95%) y perfilar los segmentos resultantes.

---

## Estructura del Repositorio

```text
ejercicio-de-cluster-analisisdatascience-fundamentals/
├── caso_inmobiliaria.ipynb   # Notebook principal con EDA, preprocesamiento, clustering y evaluación
└── README.md                 # Documentación del proyecto
```

---

## Metodología

1. **Carga y exploración inicial (EDA):** Revisión de registros (`[Completar: número de filas y columnas]`), valores faltantes, distribuciones y correlaciones.
2. **Preprocesamiento:** Limpieza de datos, manejo de valores atípicos/nulos y `[Completar: técnica de escalado aplicada, p. ej., StandardScaler / MinMaxScaler]`.
3. **Selección del número óptimo de clústeres:** Definición de `k = 3` mediante `[Completar: método del codo, índice de silueta, dendrograma, etc.]`.
4. **Entrenamiento del modelo:** Aplicación del algoritmo `[Completar: p. ej., K-Means / Clustering Jerárquico / K-Prototypes]` sobre las variables seleccionadas.
5. **Evaluación y perfilamiento:** Análisis de medias e intervalos de confianza del 95% por clúster para identificar las variables que mejor explican la segmentación.

---

## Variables Analizadas y Poder Discriminante

La evaluación visual mediante gráficos de error (media e IC del 95%) muestra el siguiente comportamiento entre los tres segmentos:

| Variable | Separación entre clústeres | Interpretación |
| :--- | :--- | :--- |
| **`TOTALMONTOVENDIDO`** | **Alta** (sin traslape de IC) | Principal motor de segmentación; separa con claridad los tres grupos. |
| **`TOTALSALDOMONTO`** | **Alta** (sin traslape de IC) | Presenta un comportamiento prácticamente idéntico a `TOTALMONTOVENDIDO` (alta colinealidad/redundancia). |
| **`Salario_MarcaClase`** | **Media-Alta** | Aísla con precisión al Clúster 1 (salarios altos) y muestra alta cohesión interna en los clústeres 1 y 2. |
| **`Edad`** | **Nula** (traslape total) | Intervalos amplios y superpuestos entre los tres grupos; no aporta a la diferenciación. |

---

## Perfilamiento de los Clústeres

- **Clúster 0:** Montos vendidos y saldos más bajos (~151M), salario medio-bajo (~1.75M) y mayor dispersión interna en sus variables financieras.
- **Clúster 1:** Montos intermedios-altos (~202M) combinados con el nivel salarial más alto (~3.75M) y alta homogeneidad interna.
- **Clúster 2:** Montos vendidos y saldos más altos (~227M) asociados a la marca de clase salarial más baja (~1.25M), con dispersión casi nula en variables monetarias.

> **Nota técnica:** Se recomienda revisar la redundancia entre `TOTALMONTOVENDIDO` y `TOTALSALDOMONTO`, así como verificar posibles registros con `Edad = 0` y el tamaño muestral de cada clúster en futuras iteraciones del modelo.

---

## Requisitos y Ejecución

### Ejecutar en Google Colab
1. Haz clic en el botón **Open in Colab** al inicio de este README.
2. Verifica la ruta del conjunto de datos (`[Completar: nombre del archivo de datos y ubicación en Drive/local]`).
3. Ejecuta las celdas secuencialmente.

### Tecnologías y Librerías
- **Python 3**
- `pandas`, `numpy`
- `matplotlib`, `seaborn`
- `scikit-learn` *(ajustar si se utilizaron librerías adicionales como `scipy` o `plotly`)*

---

## Autoría y Contexto

Ejercicio desarrollado para el módulo de **Data Science Fundamentals**.

- **Repositorio:** [edifisivi-gif/ejercicio-de-cluster-analisisdatascience-fundamentals](https://github.com/edifisivi-gif/ejercicio-de-cluster-analisisdatascience-fundamentals)
