# Diseño Experimental para la Recuperación Metalúrgica de Cobalto, Manganeso y Níquel
### Obtenidos de Cátodos de Baterías de Iones de Litio Desechadas

> **Experimental Design for Metallurgical Recovery of Cobalt, Manganese and Nickel**  
> *Obtained from Spent Lithium-Ion Battery Cathodes*

---

## Descripción | Description

**ES** — Este repositorio contiene el análisis estadístico completo de un diseño factorial 2³ con puntos centrales, aplicado a la flotación por espuma de tres minerales estratégicos —cobalto (Co), manganeso (Mn) y níquel (Ni)— recuperados desde cátodos de baterías de iones de litio en desuso. El objetivo es modelar y optimizar la recuperación metalúrgica en función de tres variables operacionales: velocidad de agitación (RPM), flujo de aire y tiempo de flotación.

**EN** — This repository contains the full statistical analysis of a 2³ factorial design with center points, applied to froth flotation of three strategic minerals —cobalt (Co), manganese (Mn) and nickel (Ni)— recovered from spent lithium-ion battery cathodes. The goal is to model and optimize metallurgical recovery as a function of three operational variables: agitation speed (RPM), airflow rate, and flotation time.

---

## Contexto | Context

**ES** — La creciente demanda de baterías para vehículos eléctricos genera grandes volúmenes de residuos con alto contenido de metales críticos. La recuperación de Co, Mn y Ni desde cátodos NMC mediante flotación representa una alternativa sustentable a la minería primaria, contribuyendo a la economía circular de materiales estratégicos.

**EN** — The growing demand for electric vehicle batteries generates large volumes of waste rich in critical metals. Recovering Co, Mn, and Ni from NMC cathodes via froth flotation offers a sustainable alternative to primary mining, supporting the circular economy of strategic materials.

---

## Diseño Experimental | Experimental Design

| Factor | Nivel bajo (−1) | Centro (0) | Nivel alto (+1) |
|--------|:-----------:|:------:|:----------:|
| RPM | 1100 | 1300 | 1500 |
| Aire / Airflow [L/min] | 2 | 4 | 6 |
| Tiempo / Time [min] | 2 | 5 | 8 |

- **Diseño / Design:** Factorial completo 2³ | Full factorial 2³  
- **Puntos centrales / Center points:** 4 réplicas por mineral | 4 replicates per mineral  
- **Total de corridas / Total runs:** 12 por mineral | 12 per mineral  
- **Variable respuesta / Response variable:** Recuperación metalúrgica [%] | Metallurgical recovery [%]

---

## Estructura del Repositorio | Repository Structure

```
├── flotacion_cobalto.ipynb      # Análisis completo — Cobalto (Co)
├── flotacion_manganeso.ipynb    # Análisis completo — Manganeso (Mn)
├── flotacion_niquel.ipynb       # Análisis completo — Níquel (Ni)
└── README.md
```

Cada notebook incluye | Each notebook includes:

1. Ingreso y codificación de datos experimentales
2. Cálculo de efectos por método de contrastes
3. Análisis de puntos centrales (error puro y curvatura)
4. Gráfico de probabilidad normal de efectos
5. Modelo matemático en variables codificadas
6. Validación del modelo (R² y predicho vs experimental)
7. Superficies de respuesta 3D y mapas de contornos
8. Optimización global por Evolución Diferencial
9. Función de predicción para condiciones arbitrarias

---

## Tecnologías | Tech Stack

![Python](https://img.shields.io/badge/Python-3.10+-3776AB?style=flat&logo=python&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=flat&logo=numpy)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=flat&logo=pandas)
![Matplotlib](https://img.shields.io/badge/Matplotlib-11557c?style=flat)
![SciPy](https://img.shields.io/badge/SciPy-8CAAE6?style=flat&logo=scipy&logoColor=white)

| Librería | Uso |
|----------|-----|
| `numpy` | Cálculo matricial y estadístico |
| `pandas` | Manejo de datos experimentales |
| `matplotlib` | Visualizaciones 2D/3D |
| `scipy.stats` | Gráfico de probabilidad normal |
| `scipy.optimize` | Optimización global (Evolución Diferencial) |

---

## Resultados Destacados | Key Results

| Mineral | R² del modelo | Óptimo: RPM | Óptimo: Aire [L/min] | Óptimo: Tiempo [min] |
|---------|:------------:|:-----------:|:-------------------:|:--------------------:|
| Cobalto (Co) | 0.9815 | 1100 | 2 | 2 |
| Manganeso (Mn) | 0.9444 | 1100 | 2 | 2 |
| Níquel (Ni) | 0.9527 | 1100 | 2 | 2 |

*\* Ejecutar el notebook para obtener los resultados de cada mineral.*

---

## Cómo Ejecutar | How to Run

```bash
# Clonar el repositorio | Clone the repository
git clone https://github.com/Nanashi-JT/NOMBRE_REPO.git
cd NOMBRE_REPO

# Instalar dependencias | Install dependencies
pip install numpy pandas matplotlib scipy

# Abrir los notebooks | Open the notebooks
jupyter notebook
```

---

## Autor | Author

Desarrollado como parte de un proyecto de investigación en procesamiento de minerales  
y análisis de datos aplicado a la minería sustentable.

*Developed as part of a research project in mineral processing  
and data analysis applied to sustainable mining.*

---
