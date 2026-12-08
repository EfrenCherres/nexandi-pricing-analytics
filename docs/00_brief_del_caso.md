# Brief del caso – Distribuidora Nexandi S.A.

> Caso ficticio con fines educativos.

## La empresa

Distribuidora Nexandi S.A. es una distribuidora de consumo masivo con sede en Guayaquil. Compra a fabricantes y vende **por caja** a negocios (B2B). Desde febrero de 2025 tiene además una **marca propia** ("Nexandi") en arroz, aceite, atún y galletas.

| Dato | Valor |
|---|---|
| Portafolio | 56 SKUs en 10 categorías |
| Clientes | ~220 activos |
| Cobertura | 10 zonas: Guayaquil (Norte, Centro, Sur), Samborondón, Daule, Durán, Milagro, Santa Elena, Babahoyo, Quevedo |
| Fuerza de ventas | 8 vendedores asignados por zona |
| Periodo de datos | enero 2024 – diciembre 2025 |

### Segmentos de clientes y política comercial

| Segmento | Descuento comercial de política | Comentario |
|---|---|---|
| Tienda de barrio | 0 % – 2 % | Muchos clientes, compras pequeñas y frecuentes |
| Minimarket | 2 % – 4 % | |
| Institucional (HORECA) | 3 % – 5 % | Hoteles, restaurantes, catering |
| Mayorista | 5 % – 8 % | Revenden a otras tiendas; rebate 1,5 % si compran ≥ USD 100.000 en el trimestre |
| Cadena regional | 6 % – 9 % | Cuentas clave; rebate 3 % si compran ≥ USD 150.000 en el trimestre |

**Otros descuentos que existen en la factura:**
- **Volumen** (por línea): 2 % desde 50 cajas, 4 % desde 100 cajas, 6 % desde 200 cajas.
- **Promoción**: cada mes Mercadeo pone en promoción algunos SKUs (5 %, 7 % o 10 %).
- **Adicional**: lo puede dar el vendedor "para cerrar la venta". **La política dice que es excepcional y no debería pasar del 2 %.**

**Fuera de la factura:**
- **Pronto pago**: 2 % para clientes con condición "Contado 2 %".
- **Rebate** trimestral (notas de crédito) a mayoristas y cadenas.
- **Flete**: lo paga Nexandi; el costo por caja depende de la zona.

## El problema

La Gerencia General escribe:

> "Vendimos más en 2025 que en 2024, pero el margen bruto no se mueve, y en aceites y arroz siento que estamos perdiendo plata. Los vendedores dicen que sin descuento no venden y que Costa Mayor está regalando el arroz. Quiero saber, con datos: **dónde se nos va el margen, qué tan sensibles son nuestros clientes al precio y qué precios y descuentos deberíamos tener en 2026.**"

## Entregables esperados

1. Datos limpios y un modelo de datos confiable (con un log de calidad que respalde cada decisión de limpieza).
2. Price waterfall: de precio de lista a pocket price y pocket margin, por segmento, cliente, vendedor y SKU.
3. Detección de fugas: descuentos fuera de política y clientes con precio "de mayorista" sin serlo.
4. Elasticidad precio por categoría y posición frente a la competencia.
5. Simulador de escenarios de precio y recomendación de precios/política para 2026.
6. Dashboard en Power BI.
7. Pipeline automatizado: cuando llega un mes nuevo, todo se recalcula sin trabajo manual.

## Glosario rápido

| Término | Significado |
|---|---|
| **Precio de lista** | Precio oficial por caja antes de cualquier descuento |
| **Precio de factura** | Lo que dice la factura después de los descuentos en línea |
| **Pocket price** | Lo que realmente queda: precio de factura − rebate − pronto pago − flete |
| **Pocket margin** | Pocket price − costo del producto |
| **Price waterfall** | Gráfico de cascada que muestra cómo se "cae" el precio de lista hasta el pocket price |
| **Elasticidad precio** | % de cambio en cantidad ante 1 % de cambio en precio (ej. −1,5 → si subo 1 %, vendo 1,5 % menos) |
| **Índice de precio vs. competencia** | Nuestro precio / precio del competidor × 100 |
