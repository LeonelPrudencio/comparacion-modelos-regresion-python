# Comparación de modelos de regresión mediante Python

## Descripción

Este proyecto desarrolla un análisis comparativo de diferentes técnicas de regresión aplicadas a un conjunto de datos sintético. El objetivo es estudiar el comportamiento de modelos estadísticos y algoritmos de aprendizaje automático, evaluando su capacidad explicativa y predictiva.

El trabajo utiliza Python para implementar modelos de regresión lineal múltiple, selección de variables y técnicas de regularización. Se emplean las bibliotecas `statsmodels` y `scikit-learn` para el ajuste, evaluación y comparación de los modelos.

## Objetivos

- Generar un conjunto de datos sintético para un problema de regresión.
- Realizar un análisis exploratorio descriptivo y gráfico.
- Implementar un modelo de regresión lineal múltiple.
- Aplicar técnicas de selección de variables.
- Analizar el efecto de la regularización sobre los modelos predictivos.
- Comparar el desempeño de diferentes modelos utilizando datos de validación.

## Metodología

### 1. Generación del conjunto de datos

Se construye un dataset sintético mediante `make_regression` de Scikit-learn, compuesto por 290 observaciones, 21 variables predictoras y una variable objetivo.

### 2. Análisis exploratorio de datos

Se estudian las características del conjunto de datos mediante:

- Estadísticos descriptivos.
- Histogramas y diagramas de caja.
- Análisis de correlación.
- Identificación de variables con mayor relación con la variable objetivo.

### 3. Regresión lineal múltiple

Se implementa un modelo de regresión lineal mediante mínimos cuadrados ordinarios (OLS), utilizando `statsmodels`.

Se examinan los coeficientes estimados, la significancia estadística de los predictores y los indicadores de ajuste del modelo.

### 4. Selección de variables

Se aplica un procedimiento de eliminación hacia atrás (*Backward Elimination*) basado en los p-valores, con el propósito de reducir la cantidad de predictores y obtener un modelo más parsimonioso.

### 5. Modelos de regularización

Se implementan y comparan tres técnicas:

- **Ridge (L2):** penaliza la magnitud de los coeficientes para controlar la complejidad del modelo.
- **Lasso (L1):** permite reducir algunos coeficientes hasta cero, contribuyendo a la selección de variables.
- **Elastic Net:** combina las penalizaciones L1 y L2.

Los modelos se entrenan utilizando estandarización de variables y búsqueda de hiperparámetros.

### 6. Comparación de modelos

Se evalúa el desempeño predictivo mediante el Error Cuadrático Medio (MSE) sobre el conjunto de validación.

Los modelos comparados son:

1. Regresión lineal múltiple (OLS completo).
2. Regresión con selección de variables (Stepwise / Backward).
3. Ridge.
4. Lasso.
5. Elastic Net.

## Resultados principales

Los resultados obtenidos en el conjunto de validación fueron:

| Modelo | MSE |
|---|---:|
| Ridge (α = 1.0) | 449.0115 |
| Lasso (α = 0.1) | 449.4362 |
| Stepwise | 449.8305 |
| OLS completo | 455.6295 |
| Elastic Net | 455.8601 |

Ridge obtuvo el menor MSE entre los modelos evaluados, por lo que presentó el mejor desempeño predictivo para el conjunto de datos utilizado.

Los resultados también muestran que la selección de variables y la regularización permiten obtener modelos más simples o controlar la magnitud de los coeficientes sin comprometer significativamente la capacidad predictiva.

## Tecnologías utilizadas

- Python 3.
- NumPy.
- Pandas.
- Matplotlib.
- Scikit-learn.
- Statsmodels.
- Jupyter Notebook.

## Estructura del proyecto

```text
comparacion-modelos-regresion-python/
├── README.md
├── LICENSE
├── notebooks/
│   └── laboratorio_modelos_regresion.ipynb
└── docs/
    └── resumen_laboratorio_regresion.docx
```

## Instalación y ejecución

Instalar las dependencias:

```bash
pip install numpy pandas matplotlib scikit-learn statsmodels jupyter
```

Abrir Jupyter Notebook:

```bash
jupyter notebook
```

Abrir el archivo `notebooks/laboratorio_modelos_regresion.ipynb` y ejecutar las celdas en orden.

## Autor

Leonel Antonio Prudencio Castro

## Licencia

Este proyecto se distribuye bajo la licencia MIT.
