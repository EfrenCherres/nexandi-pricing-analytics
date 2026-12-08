# Diccionario de datos (según lo que informa el área de Sistemas)

> Así describe Sistemas cada archivo. **Que lo diga Sistemas no significa que los datos lo cumplan**: el Paso 1 consiste en verificarlo.

Todos los valores monetarios están en **USD, sin IVA**. La unidad de venta es la **caja**.

## `data/raw/ventas/ventas_AAAA_MM.csv`

Una fila = una línea de un documento (factura o nota de crédito). Un archivo por mes.

> ⚠️ Nota de Sistemas: "En enero de 2025 migramos al ERP nuevo, así que los archivos de 2024 y 2025 no salen igual."

**ERP anterior (2024):**

| Columna | Descripción |
|---|---|
| Fecha | Fecha de emisión |
| Nro Factura | Número del documento (establecimiento-punto-secuencial) |
| Tipo | FAC = factura, NC = nota de crédito por devolución |
| Cod Cliente / Cliente | Código y nombre del cliente |
| Cod Vendedor / Vendedor | Código y nombre del vendedor |
| SKU / Descripcion | Código y nombre del producto |
| Cantidad | Cajas (negativo en NC) |
| Precio Lista | Precio de lista por caja vigente a la fecha |
| Desc Cliente % | Descuento comercial pactado con el cliente |
| Desc Volumen % | Descuento por volumen de la línea |
| Desc Promo % | Descuento promocional |
| Desc Adic % | Descuento adicional otorgado por el vendedor |
| Precio Neto | Precio por caja después de todos los descuentos de la factura |
| Subtotal | Cantidad × Precio Neto |

**ERP nuevo (2025):**

| Columna | Equivale a (2024) |
|---|---|
| fecha_emision | Fecha |
| num_documento | Nro Factura |
| tipo_doc | Tipo |
| codigo_cliente | Cod Cliente |
| codigo_vendedor | Cod Vendedor |
| sku | SKU |
| cantidad_cajas | Cantidad |
| precio_lista | Precio Lista |
| dscto_cliente, dscto_volumen, dscto_promocion, dscto_adicional | Descuentos |
| precio_neto | Precio Neto |
| valor_neto | Subtotal |

Los descuentos se aplican **en cascada** (uno sobre otro), no se suman:
`precio_neto = precio_lista × (1 − d_cliente) × (1 − d_volumen) × (1 − d_promo) × (1 − d_adicional)`

## `data/raw/maestros/maestro_productos.xlsx`

| Columna | Descripción |
|---|---|
| SKU | Código único del producto |
| Descripción, Categoría, Marca | Atributos |
| Unid x Caja | Unidades por caja |
| Costo 2024 / Costo 2025 | Costo estándar por caja de cada año |
| Estado | Activo / Descontinuado |

## `data/raw/maestros/maestro_clientes.csv`

| Columna | Descripción |
|---|---|
| cod_cliente | Código único del cliente |
| ruc | RUC del cliente |
| razon_social | Nombre |
| segmento | Tienda de barrio, Minimarket, Mayorista, Cadena regional, Institucional |
| zona, ciudad | Ubicación de entrega |
| cod_vendedor | Vendedor asignado |
| condicion_pago | Contado, Contado 2 % (pronto pago), Crédito 30 / 45 días |
| descuento_pactado | Descuento comercial registrado en el sistema |
| fecha_alta | Fecha de creación del cliente |
| limite_credito | Límite de crédito en USD |

## `data/raw/precios/lista_precios.xlsx`

Precio de lista por caja. Una columna por **vigencia** (fecha desde la que rige el precio).
Nota de Comercial: *"Celda vacía = el precio no cambió en esa vigencia."*

## `data/raw/precios/precios_competencia.csv`

Monitoreo semanal que hacen los vendedores en campo.

| Columna | Descripción |
|---|---|
| semana | Semana ISO (AAAA-Wnn) |
| competidor | Distribuidora Costa Mayor, Comercial El Puerto, Mega Abastos |
| sku_nexandi | SKU equivalente de Nexandi |
| precio | Precio observado |
| unidad_precio | Unidad a la que corresponde el precio |
| fuente | Cómo se obtuvo |

## `data/raw/condiciones/rebates_trimestrales.xlsx`

Una hoja por trimestre (Q1-2024 … Q4-2025) con las notas de crédito por rebate emitidas por Contabilidad. Contabilidad identifica al cliente **por su nombre**.

## `data/raw/condiciones/tarifas_flete.csv`

Costo de flete por caja según zona, con su fecha de vigencia.
