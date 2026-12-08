# Nexandi Pricing Analytics 💲📊

**Pricing analytics de punta a punta para una distribuidora B2B de consumo masivo**: desde datos sucios de un ERP hasta precios recomendados, con Python (ETL, análisis y modelos), Power BI (dashboard) y un pipeline automatizado.

> Caso **100 % ficticio** con fines de aprendizaje y portafolio. Empresa, clientes, marcas y cifras son inventados.

Autor: **Efren Cherres Bowen** · ECHB Consulting & Think Analytics · *Calidad que se mide. Datos que mejoran.*

---

## 🏢 El caso en 30 segundos

**Distribuidora Nexandi S.A.** (Guayaquil) vende 56 SKUs de consumo masivo en cajas a ~220 clientes B2B en Guayas, Santa Elena y Los Ríos: tiendas de barrio, minimarkets, mayoristas, cadenas regionales e institucionales (HORECA).

En 2025 las ventas siguen creciendo, pero **el margen no**. La gerencia sospecha que:
- se están regalando descuentos que nadie controla,
- las subidas de precio no acompañaron a la subida de costos,
- la competencia está bajando precios en las categorías clave.

👉 Brief completo: [`docs/00_brief_del_caso.md`](docs/00_brief_del_caso.md)

## ❓ Preguntas de negocio

1. ¿Cuánto del precio de lista llega realmente al bolsillo? (**price waterfall / pocket price**)
2. ¿Qué clientes, vendedores y segmentos tienen descuentos fuera de política? (**fugas de descuento**)
3. ¿Qué tan dispersos son los precios netos para el mismo producto y tipo de cliente? (**dispersión de precios**)
4. ¿Qué tan sensible es la demanda al precio en cada categoría? (**elasticidad**)
5. ¿Cómo estamos frente a la competencia? (**índice de precios**)
6. ¿Qué precio y qué política de descuentos maximiza el margen? (**simulación y optimización**)

## 🗺️ Hoja de ruta (bitácora del proyecto)

| Paso | Qué se hace | Herramienta | Estado | Reel |
|---|---|---|---|---|
| 0 | Caso, estructura del repo y data cruda | GitHub | ✅ | ¿Qué es pricing analytics? |
| 1 | Perfilado de datos y registro de novedades | Python (pandas) + Log de calidad | ⏳ | 12 problemas que encontré en datos de un ERP |
| 2 | Limpieza y consolidación automática de 25 archivos | Python | ⬜ | Une 25 Excel/CSV distintos en 1 clic |
| 3 | Modelo estrella (hechos + dimensiones) | Python → Power BI | ⬜ | Modelo estrella explicado con facturas |
| 4 | Price waterfall y pocket margin | Python + DAX | ⬜ | Tu precio de lista es mentira |
| 5 | Dispersión de precios y fugas de descuento | Python | ⬜ | El vendedor que regalaba el margen |
| 6 | Elasticidad precio por categoría | Python (statsmodels) | ⬜ | Si subo 5 %, ¿cuánto vendo menos? |
| 7 | Índice vs. competencia | Python | ⬜ | ¿Caro o barato? Mídelo |
| 8 | Simulador y precios recomendados | Python | ⬜ | Cómo encontrar el precio óptimo |
| 9 | Dashboard de pricing | Power BI | ⬜ | Dashboard de pricing en 60 s |
| 10 | Automatización: pipeline, pruebas y parámetros | Python | ⬜ | Llega un mes nuevo y todo se actualiza solo |
| 11 | Informe ejecutivo y cierre | Markdown/PDF | ⬜ | 3 decisiones que salen de los datos |

## 📁 Estructura

```
nexandi-pricing-analytics/
├── data/
│   ├── raw/          ← datos tal como salen del ERP (NUNCA se editan)
│   ├── interim/      ← resultados intermedios de limpieza
│   └── processed/    ← tablas finales para Power BI
├── notebooks/        ← exploración y análisis paso a paso
├── src/              ← código reutilizable del pipeline (Paso 2 en adelante)
├── powerbi/          ← archivo .pbix y capturas del dashboard
├── bitacora/         ← log de calidad de datos (novedades y controles)
├── reports/figures/  ← gráficos exportados
└── docs/             ← brief, diccionario de datos y guía de cada paso
```

## 🧰 Stack

Python 3.11+ · pandas · openpyxl · matplotlib · statsmodels · scipy · Power BI Desktop · Git/GitHub

```bash
pip install -r requirements.txt
```

## 📌 Fuentes de datos

Detalle de cada archivo en [`docs/diccionario_datos.md`](docs/diccionario_datos.md).

| Carpeta | Archivo | Contenido |
|---|---|---|
| `ventas/` | `ventas_AAAA_MM.csv` (24 meses, 2024–2025) | Líneas de factura y notas de crédito |
| `maestros/` | `maestro_productos.xlsx` | SKUs, categoría, marca, costos |
| `maestros/` | `maestro_clientes.csv` | Clientes, segmento, zona, vendedor, condiciones |
| `precios/` | `lista_precios.xlsx` | Precios de lista por vigencia |
| `precios/` | `precios_competencia.csv` | Monitoreo semanal de precios de 3 competidores |
| `condiciones/` | `rebates_trimestrales.xlsx` | Notas de crédito por rebate a clientes clave |
| `condiciones/` | `tarifas_flete.csv` | Costo de flete por caja y zona |
