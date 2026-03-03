# TelecomX — Análisis de Evasión de Clientes (Churn)

![Python](https://img.shields.io/badge/Python-3.12-blue?logo=python)
![Pandas](https://img.shields.io/badge/Pandas-2.x-150458?logo=pandas)
![Status](https://img.shields.io/badge/Status-Completado-brightgreen)
![Curso](https://img.shields.io/badge/Alura-LATAM-orange)

## Descripción

Este proyecto forma parte del **Challenge de Data Science de Alura LATAM**. El objetivo es analizar los datos de clientes de **TelecomX** para identificar los factores que llevan a la cancelación del servicio (churn), y generar insights estratégicos que ayuden a reducir la tasa de evasión.

---

## Objetivos

- Extraer y procesar datos desde una API en formato JSON
- Aplicar el proceso **ETL** (Extracción, Transformación y Carga)
- Realizar un **Análisis Exploratorio de Datos (EDA)**
- Identificar patrones y factores clave asociados al churn
- Generar recomendaciones estratégicas basadas en los datos

---

## Estructura del Proyecto

```
Challenge-telecomx-churn/
│
├── TelecomX_LATAM.ipynb        # Notebook principal con todo el análisis
├── TelecomX_Data.json          # Dataset de clientes de TelecomX
├── TelecomX_diccionario.md     # Diccionario de datos
│
├── churn_distribucion.png      # Gráfico: distribución de churn
├── churn_categoricas.png       # Gráfico: churn por variables categóricas
├── churn_genero_senior.png     # Gráfico: churn por género y adulto mayor
├── churn_numericas.png         # Gráfico: churn por variables numéricas
├── correlacion.png             # Matriz de correlación
│
└── README.md
```

---

## Tecnologías Utilizadas

| Librería | Uso |
|---|---|
| `pandas` | Manipulación y análisis de datos |
| `numpy` | Operaciones numéricas |
| `matplotlib` | Visualización de datos |
| `seaborn` | Visualización estadística |
| `requests` | Extracción de datos desde la API |

---

## Instalación y Uso

**1. Clona el repositorio:**
```bash
git clone https://github.com/Data-Analyst-Esteban/Challenge-telecomx-churn.git
cd Challenge-telecomx-churn
```

**2. Instala las dependencias:**
```bash
pip install pandas numpy matplotlib seaborn requests
```

**3. Abre el notebook:**
```bash
jupyter notebook TelecomX_LATAM.ipynb
```
O ábrelo directamente en **VS Code** o **Google Colab**.

---

## Principales Hallazgos

- La tasa de churn es de **~26.5%**, considerablemente alta para el sector
- Los contratos **mes a mes** tienen una tasa de churn de ~42%
- Clientes con **Fibra Óptica** cancelan más (~41%) que los de DSL (~19%)
- El **cheque electrónico** está asociado a la mayor tasa de cancelación (~45%)
- Los primeros **12 meses** son el período más crítico de retención
- Clientes con **cargos mensuales altos** y **pocos meses de contrato** tienen mayor riesgo

---

## Recomendaciones Estratégicas

1. **Programa de fidelización temprana** — beneficios en los primeros 6 meses
2. **Incentivar contratos anuales** — descuentos por compromiso a largo plazo
3. **Revisión del servicio de Fibra Óptica** — mejorar calidad y soporte
4. **Migración a pago automático** — reducir el uso de cheque electrónico
5. **Atención especial a adultos mayores** — planes simplificados y soporte preferencial
6. **Modelo predictivo** — usar las variables identificadas para alertas tempranas de churn

---

## Autor

**Esteban** — [Data-Analyst-Esteban](https://github.com/Data-Analyst-Esteban)

Proyecto desarrollado como parte del Challenge Data Science — **Alura LATAM**
