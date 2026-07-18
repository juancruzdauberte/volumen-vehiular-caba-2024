# TPI — Volumen Vehicular CABA 2024

**Trabajo Práctico Integrador · Diplomatura en Ciencia de Datos**  
Dataset: Observatorio de Movilidad · Gobierno de la Ciudad de Buenos Aires

---

## ¿Qué es este proyecto?

Pipeline completo de ciencia de datos sobre el tráfico vehicular de CABA durante 2024.  
Recorre todas las etapas: ingesta, limpieza, análisis exploratorio, ingeniería de features, modelado y comunicación de resultados.

**Pregunta central:**  
> ¿Se puede predecir el volumen vehicular en un punto de la ciudad dado el contexto temporal y geográfico de la observación?

---

## Datos

| Dataset | Descripción | Filas |
|---|---|---|
| `conteo_vehicular_2024.csv` | Conteos semanales por ubicación (base de modelado) | 4,812 |
| `conteo_Vehicular_detalle_semanal_2024.csv` | Detalle por tipo de vehículo y franja horaria | ~130k |
| `comunas.shp` | Shapefile de comunas de CABA | 15 comunas |

---

## Hallazgos clave del EDA

- **59.2 millones** de vehículos contados en 95 sensores durante 2024
- **Julio** es el mes de mayor tráfico (5.68M); **diciembre** el menor (4.03M) — contra lo esperado
- El pico diario ocurre a las **16h**, con ratio 10.8x respecto al valle de las 4h
- **Viernes** es el día de mayor tráfico; **domingo** el menor
- Las **autopistas** duplican en mediana a los carriles exclusivos (15.9k vs 5.8k veh/semana)
- El **74.2% del tráfico** es auto/camión; taxis 15.7%, colectivos 5.6%, motos 4.0%
- La correlación más fuerte con el target es `cantidad_carriles` (+0.48)
- Top 3 ubicaciones: Córdoba Av. 4570 · Gaona Av. 2300 · Corrientes Av. 5220

---

## Modelos

### Regresión — ¿Cuántos vehículos habrá?

| Modelo | MAE | RMSE | R² |
|---|---|---|---|
| Regresión Lineal (baseline) | 4,888 | 6,515 | 0.395 |
| **Random Forest** | **1,212** | **2,211** | **0.930** |
| XGBoost | 1,362 | 2,239 | 0.929 |

**Random Forest** es el mejor modelo: R²=0.930, error promedio de ±1,212 vehículos/semana.

### Clasificación — ¿Nivel de congestión bajo / medio / alto?

| Clase | Precision | Recall | F1 |
|---|---|---|---|
| alto | 0.92 | 0.98 | 0.95 |
| bajo | 0.90 | 0.94 | 0.92 |
| medio | 0.91 | 0.81 | 0.86 |
| **global** | | | **0.91** |

Accuracy global: **91%**. Los errores ocurren entre clases adyacentes, nunca entre extremos.

---

## Features más importantes

Las variables **geoespaciales y de infraestructura** dominan por encima de las temporales:
1. `dist_centro_km` — distancia al Obelisco
2. `cantidad_carriles` — capacidad de la vía
3. `n_comuna_enc` — zona de la ciudad
4. `especificacion_via_enc` — tipo de vía (autopista, avenida, etc.)

El volumen varía más por **dónde** se mide que por **cuándo**.

---

## Estructura del proyecto

```
tpi-diplo/
├── notebooks/
│   └── tpi_volumen_vehicular.ipynb   # Notebook principal (narrativa + código)
├── data/
│   ├── conteo_vehicular_2024.csv
│   ├── conteo_Vehicular_detalle_semanal_2024.csv
│   └── comunas.*                      # Shapefile CABA
├── outputs/
│   ├── figures/                       # 10 gráficos (01–10)
│   └── reports/
│       └── mapa_sensores_interactivo.html
└── README.md
```

---

## Cómo ejecutar

```bash
# Desde la raíz del proyecto
jupyter notebook notebooks/tpi_volumen_vehicular.ipynb
# Kernel → Restart & Run All
```

**Dependencias:** pandas, numpy, matplotlib, seaborn, geopandas, scikit-learn, xgboost, folium
