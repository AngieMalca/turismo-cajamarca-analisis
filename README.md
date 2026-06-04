# 🏛️ Turismo en Cajamarca: Impacto COVID y Recuperación (2019–2025)

> **Análisis Exploratorio de Datos** | Python · Pandas · Matplotlib · Seaborn
> **Fuente:** MINCETUR — Sistema de Información Estadística de Turismo
> **Autora:** Angie Tatiana Malca Díaz

---

## 🎯 Contexto

Cajamarca posee un patrimonio arqueológico y monumental relevante (Ventanillas de Otuzco, Cumbemayo, Belén, Kuntur Wasi) y un evento cultural de talla nacional: el Carnaval de Cajamarca. Este proyecto analiza **7 años de datos oficiales de visitantes** para entender el impacto de la pandemia y la recuperación del sector turístico regional.

### Preguntas que responde
1. ¿Cuánto cayó el turismo por COVID-19 y cómo se recuperó?
2. ¿Cuál es el sitio turístico más visitado de Cajamarca?
3. ¿Existe estacionalidad en las visitas?
4. ¿Qué proporción de visitantes son nacionales vs. extranjeros?
5. ¿Dónde está Cajamarca en el ranking turístico nacional?

---

## 📊 Hallazgos principales

| Métrica | Valor |
|---|---|
| Visitantes acumulados 2019–2025 | **1.45 millones** |
| Caída por COVID-19 (2020) | **−72%** vs 2019 |
| Recuperación al 2024 | **79%** del nivel pre-pandemia |
| Sitio más visitado | **Complejo Monumental Belén** (621K) |
| Mes pico | **Agosto** (seguido de Febrero — Carnaval) |
| % visitantes extranjeros | **~3%** (turismo casi 100% nacional) |
| Posición nacional 2024 | **Puesto 11 de 25** departamentos |

---

## 📁 Estructura del proyecto

```
proyecto_turismo_cajamarca/
│
├── data/
│   ├── raw/
│   │   └── Visitantes_sitios_turisticos_2019_2025.csv   # Original MINCETUR
│   └── processed/
│       ├── visitantes_total.csv
│       ├── visitantes_nacional.csv
│       └── visitantes_extranjero.csv
│
├── outputs/                          # Visualizaciones
│   ├── final_01_evolucion.png        # LinkedIn 1
│   ├── final_02_sitios.png           # LinkedIn 2
│   ├── final_03_nacional.png         # LinkedIn 3
│   ├── 03_estacionalidad.png
│   ├── 04_nacional_extranjero.png
│   └── 05_ranking_nacional.png
│
├── notebooks/
│   └── turismo_cajamarca_analisis.ipynb
│
└── README.md
```

---

## 📈 Visualizaciones para LinkedIn

### 1. Evolución del turismo
![Evolución](outputs/final_01_evolucion.png)

### 2. Sitios turísticos
![Sitios](outputs/final_02_sitios.png)

### 3. Ranking nacional
![Ranking](outputs/final_03_nacional.png)

---

## 🛠️ Reproducción

```bash
pip install pandas matplotlib seaborn jupyter
jupyter notebook notebooks/turismo_cajamarca_analisis.ipynb
```

> Nota: el notebook usa la fuente *Latin Modern Roman* para el estilo editorial. Si no está instalada, cambia a `"DejaVu Serif"` en la celda de estilo (sección 8).

---

## 📚 Fuente de datos

| Fuente | Dataset | Portal |
|---|---|---|
| MINCETUR | Visitantes a Sitios Turísticos 2019–2025 | [datosabiertos.gob.pe](https://datosabiertos.gob.pe) |

---

## 👩‍💻 Autora

**Angie Tatiana Malca Díaz** — Estudiante de Ingeniería de Sistemas (IX ciclo), becaria PRONABEC, intercambio en la PUCP. Data Analyst & DB Architecture Jr.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Angie_Malca-C9184A?logo=linkedin)](https://www.linkedin.com/in/angie-malca)

*Datos 100% reales y de acceso público.*
