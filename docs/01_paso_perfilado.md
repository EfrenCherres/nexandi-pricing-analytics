# Paso 1 – Perfilado de datos y log de novedades

**Objetivo:** conocer los datos antes de tocarlos. En este paso **no se limpia nada**: solo se **detecta, se mide y se registra** cada problema, con una decisión propuesta. La limpieza será el Paso 2 y se hará con código, aplicando exactamente lo que registres aquí.

> Regla de oro: `data/raw/` nunca se edita. Si "arreglas" un archivo a mano en Excel, el pipeline deja de ser reproducible.

---

## 1.1 Subir el repo a GitHub (10 min)

1. Descomprime la carpeta `nexandi-pricing-analytics` en `C:\Portafolio\`.
2. GitHub Desktop → **File → Add local repository** → elige la carpeta → *create a repository* si te lo pide.
3. Primer commit: `Paso 0: caso, estructura y data cruda`.
4. **Publish repository** → desmarca *Keep this code private* (repo público).

## 1.2 Preparar el entorno (10 min)

En la terminal, dentro de la carpeta del repo:

```bash
python -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt
```

Abre `notebooks/01_perfilado.ipynb` en VS Code o Jupyter y selecciona el kernel `.venv`.

## 1.3 Perfilar cada fuente

Para **cada archivo** responde estas preguntas. Las funciones de pandas que te sirven están al lado.

| # | Pregunta | Cómo verificarlo |
|---|---|---|
| 1 | ¿Se puede leer? ¿Con qué separador, codificación y fila de encabezado? | `pd.read_csv(sep=..., encoding=...)`, `pd.read_excel(header=...)` |
| 2 | ¿Cuántas filas y columnas? ¿Los nombres de columnas coinciden entre archivos del mismo tipo? | `.shape`, `.columns` |
| 3 | ¿Cada columna tiene el tipo de dato que debería (fecha, número, texto)? | `.dtypes`, `.info()` |
| 4 | ¿Hay vacíos? ¿Dónde y cuántos? | `.isna().sum()` |
| 5 | ¿Hay filas duplicadas completas? ¿Y llaves duplicadas (SKU, cliente)? | `.duplicated()`, `.duplicated(subset=[...])` |
| 6 | ¿Las categorías de texto están escritas siempre igual? | `.value_counts()`, `.unique()` |
| 7 | ¿Los códigos tienen un formato único? | `.str.match(r"...")`, `.str.len()` |
| 8 | ¿Los números están en rangos razonables? ¿Hay negativos o extremos? | `.describe()`, ordenar y mirar los extremos |
| 9 | ¿Las fechas están en un solo formato y dentro del periodo? | `pd.to_datetime(..., errors="coerce")` y contar los NaT |
| 10 | ¿Hay filas que no son datos (títulos, totales, notas)? | mirar `.head()` y `.tail()` |
| 11 | ¿Las tablas se pueden unir? ¿Todo SKU/cliente de ventas existe en su maestro? | `.isin()`, `merge(..., indicator=True)` |
| 12 | ¿Los cálculos cuadran? (precio neto vs. descuentos en cascada; subtotal = cantidad × precio neto) | recalcular y comparar con una tolerancia |

> 💡 Pista: hay **más de 20 novedades** escondidas entre los 31 archivos. Algunas son obvias, otras solo aparecen cuando comparas archivos entre sí (preguntas 2, 11 y 12). Revisa también la **carpeta** de ventas, no solo el contenido.

## 1.4 Registrar en la bitácora

Copia tu plantilla **Log_Calidad_Reutilizable** en `bitacora/Log_Calidad_Nexandi.xlsx` y llena:

1. **Inventario de fuentes**: un registro por archivo o grupo (ruta, formato, separador, codificación, filas, columnas, periodo, responsable de la fuente).
2. **Log de novedades**: un registro por problema encontrado:

| Campo | Ejemplo |
|---|---|
| ID | NOV-001 |
| Archivo / columna | ventas 2024 / Fecha |
| Descripción | Fechas con dos formatos distintos |
| Filas afectadas | 734 (2,1 %) |
| Impacto | Medio: las fechas que no se convierten se pierden del análisis mensual |
| Decisión propuesta | Convertir probando ambos formatos; las que fallen, registrarlas y revisarlas |

3. **Totales de control**: total de filas y de `Subtotal` por archivo **tal como viene**. Al final del Paso 2 compararás contra estos totales para demostrar que no se perdió ni se duplicó nada sin explicación.

## 1.5 Entregable del paso

- [ ] Notebook `01_perfilado.ipynb` ejecutado de principio a fin, con tus hallazgos comentados en celdas Markdown.
- [ ] `bitacora/Log_Calidad_Nexandi.xlsx` con inventario, novedades y totales de control.
- [ ] Commit: `Paso 1: perfilado y log de novedades`.
- [ ] Envíame tu lista de novedades: te digo cuáles encontraste, cuáles faltan (con pistas, no con la respuesta) y si tus decisiones son correctas.

## 🎬 Idea de reel del paso

**"12 problemas que encontré en los datos de un ERP (y cómo los detecto en 1 minuto)"**
Gancho: *"Tu dashboard está mal antes de que lo hagas. Mira por qué."* Muestra 3 novedades reales del log (ej. dos formatos de fecha, el archivo duplicado, la fila TOTAL) y cierra con la regla de oro: *no se limpia a mano; se registra y se automatiza.*
