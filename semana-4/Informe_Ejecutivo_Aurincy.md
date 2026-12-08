# AURINCY | Recomendaciones estratégicas

**Proyecto:** Análisis comercial y de ventas con Google Sheets  
**Fuente:** Base de datos simulada de 100 registros de pedidos (julio a octubre de 2026)  
**Autora:** Ruth Betsaida Casilla García

---

## 📌 Descripción del análisis

Este documento presenta las recomendaciones estratégicas derivadas del análisis comercial de Aurincy, un emprendimiento simulado de jabones artesanales.

El análisis utiliza una base de datos de 100 registros de pedidos correspondientes al período de julio a octubre de 2026. Se examinan las ventas, los productos, las categorías, los canales de venta, las provincias, los estados de los pedidos y los descuentos aplicados.

Un aspecto fundamental del análisis es la diferenciación entre las ventas netas registradas y las ventas efectivas, excluyendo los pedidos cancelados. Esta distinción permite identificar oportunidades comerciales sin considerar como ventas aquellos pedidos que no llegaron a concretarse.

> **Nota:** Los pedidos, clientes y datos comerciales son simulados con fines educativos. Los resultados no representan operaciones comerciales reales de Aurincy.

## 1. Cómo se calcularon las cifras: ventas efectivas

La base registra RD$112,612.50 en ventas netas, pero 33 de los 100 pedidos están cancelados y suman RD$38,078.75, aproximadamente el 34% del total.

Un pedido cancelado no representa una venta efectiva. Por esta razón, las comparaciones entre productos, categorías, canales y provincias utilizan los pedidos que no están cancelados.

| Concepto | Todos los pedidos | Ventas efectivas (sin cancelados) |
|---|---:|---:|
| Pedidos | 100 | 67 |
| Venta bruta | RD$120,125.00 | RD$79,850.00 |
| Descuentos | RD$7,512.50 | RD$5,316.25 |
| Venta neta | RD$112,612.50 | RD$74,533.75 |

De los RD$74,533.75 de ventas efectivas, RD$32,545.00 corresponden a pedidos todavía En preparación, es decir, aún no enviados ni entregados.

### Efecto de excluir los cancelados en los rankings

| Indicador | Con cancelados | Sin cancelados |
|---|---|---|
| Producto líder | Manteca corporal de cacao (RD$24,997.50) | Exfoliante de café (RD$15,485.00) |
| Manteca corporal de cacao | 1.º lugar | 4.º lugar |
| Categoría líder | Cuidado corporal | Cuidado facial |
| Hidratación | 3.ª categoría | Última categoría |
| Provincia en 3.er lugar | Puerto Plata | Santiago |
| La Romana | 4.ª provincia | Última provincia |
| Canal líder | Tienda web | Tienda web (sin cambio) |
| Provincia líder | Duarte | Duarte (sin cambio) |

## 2. Reducción de cancelaciones y mejora del seguimiento de pedidos

### Hallazgo

De los 100 pedidos registrados:

| Estado del pedido | Cantidad | Porcentaje |
|---|---:|---:|
| Cancelado | 33 | 33% |
| En preparación | 29 | 29% |
| Entregado | 24 | 24% |
| Enviado | 14 | 14% |

Los pedidos cancelados representan el estado más frecuente.

La cancelación no se distribuye de manera uniforme entre los productos:

| Producto | Pedidos | Cancelados | Tasa de cancelación |
|---|---:|---:|---:|
| Manteca corporal de cacao | 20 | 10 | 50% |
| Jabón de miel | 20 | 8 | 40% |
| Jabón de carbón activado | 16 | 5 | 31% |
| Jabón de avena | 14 | 4 | 29% |
| Árbol de Té Pure | 15 | 4 | 27% |
| Exfoliante de café | 15 | 2 | 13% |

Por canal, Tienda web presenta la tasa de cancelación más alta (37%, 11 de 30 pedidos), seguida de Instagram (35%), WhatsApp (30%) y Feria/Presencial (30%).

Por provincia, Santiago registra una tasa de cancelación de apenas 8% (1 de 12 pedidos), mientras que La Romana (43%) y La Vega (42%) presentan las tasas más altas.

### Recomendación

Investigar las causas de cancelación de Manteca corporal de cacao y Jabón de miel, los dos productos con mayor cantidad de pedidos cancelados.

Establecer un proceso de confirmación del pedido, mediante pago o mensaje de confirmación, antes de pasarlo a preparación. Comenzar por Tienda web, que presenta la mayor tasa de cancelación.

También se recomienda comparar el proceso de gestión de pedidos de Santiago con el de La Romana y La Vega para identificar posibles diferencias en la atención y el seguimiento.

**Meta sugerida (a validar):**
- Reducir la tasa general de cancelación del 33% a menos del 20%.
- Reducir la tasa de cancelación de Tienda web del 37% a menos del 25%.

## 3. Optimización del catálogo de productos

### Hallazgo

Considerando únicamente las ventas efectivas, el ranking de productos es el siguiente:

| Posición | Producto | Venta neta efectiva | Unidades |
|---|---|---:|---:|
| 1 | Exfoliante de café | RD$15,485.00 | 34 |
| 2 | Jabón de miel | RD$14,120.00 | 37 |
| 3 | Jabón de carbón activado | RD$12,835.00 | 33 |
| 4 | Manteca corporal de cacao | RD$12,512.50 | 25 |
| 5 | Árbol de Té Pure | RD$11,531.25 | 33 |
| 6 | Jabón de avena | RD$8,050.00 | 25 |

La Manteca corporal de cacao encabeza las ventas cuando se incluyen los pedidos cancelados (RD$24,997.50), pero cae al cuarto lugar al excluirlos, debido a que la mitad de sus pedidos se cancela.

El Exfoliante de café presenta el comportamiento más consistente: tiene pocas cancelaciones y el mayor monto de ventas netas efectivas.

Por otro lado, el Jabón de avena registra el menor valor de ventas en ambos escenarios.

### Recomendación

- Priorizar la disponibilidad del Exfoliante de café y del Jabón de miel, que combinan ventas altas con cancelaciones bajas o moderadas.
- Investigar las causas de cancelación de la Manteca corporal de cacao antes de reforzar su inventario.
- Diseñar una promoción o un combo para el Jabón de avena, producto con menor venta.
- Evaluar combinaciones de productos, por ejemplo, Jabón de avena junto con Exfoliante de café.
- Crear combos entre categorías para incentivar compras de mayor valor.

## 4. Fortalecimiento de los canales de venta

### Hallazgo

| Canal | Pedidos efectivos | Venta neta efectiva | Tasa de cancelación |
|---|---:|---:|---:|
| Tienda web | 19 | RD$20,398.75 | 37% |
| Feria/Presencial | 19 | RD$18,883.75 | 30% |
| Instagram | 15 | RD$18,845.00 | 35% |
| WhatsApp | 14 | RD$16,406.25 | 30% |

Tienda web continúa siendo el canal con mayor venta neta efectiva, aunque su ventaja frente a Feria/Presencial e Instagram es pequeña: menos de RD$1,600 respecto a Feria/Presencial.

Además, presenta la tasa de cancelación más alta de los cuatro canales.

### Recomendación

- Fortalecer Tienda web mediante acciones orientadas a reducir las cancelaciones.
- Implementar confirmación de pedidos y seguimiento de su estado.
- Mejorar la comunicación con los clientes durante el proceso de compra.
- Mantener las actividades de Feria/Presencial, que presentan buen volumen de pedidos con una tasa de cancelación menor.
- Desarrollar contenido comercial y atención personalizada en Instagram y WhatsApp para ampliar la conversión.

## 5. Desarrollo de estrategias comerciales por categoría

### Hallazgo

| Posición | Categoría | Venta neta efectiva | Unidades |
|---|---|---:|---:|
| 1 | Cuidado facial | RD$24,366.25 | 66 |
| 2 | Cuidado corporal | RD$22,170.00 | 62 |
| 3 | Exfoliación | RD$15,485.00 | 34 |
| 4 | Hidratación | RD$12,512.50 | 25 |

Cuidado facial ocupa el primer lugar cuando se excluyen los pedidos cancelados.

Cuidado corporal, que registra RD$34,367.50 en ventas brutas, pasa al segundo lugar.

Exfoliación e Hidratación tienen un solo producto cada una, por lo que su desempeño corresponde al del Exfoliante de café y la Manteca corporal de cacao, respectivamente.

### Recomendación

- Mantener una oferta sólida en Cuidado facial y Cuidado corporal.
- Revisar las causas de cancelación de la Manteca corporal de cacao antes de invertir en promociones para Hidratación.
- Evaluar promociones combinadas entre categorías.
- Incentivar la compra de varios productos en un mismo pedido mediante combos.

## 6. Desarrollo de estrategias comerciales por provincia

### Hallazgo

| Posición | Provincia | Pedidos efectivos | Venta neta efectiva | Tasa de cancelación |
|---|---|---:|---:|---:|
| 1 | Duarte | 18 | RD$17,275.00 | 36% |
| 2 | Santo Domingo | 12 | RD$13,802.50 | 33% |
| 3 | Santiago | 11 | RD$13,290.00 | 8% |
| 4 | Puerto Plata | 11 | RD$12,460.00 | 31% |
| 5 | La Vega | 7 | RD$8,871.25 | 42% |
| 6 | La Romana | 8 | RD$8,835.00 | 43% |

Duarte y Santo Domingo mantienen los dos primeros lugares en ventas netas efectivas.

Santiago sube al tercer puesto debido a su baja tasa de cancelación.

La Romana y La Vega presentan las tasas de cancelación más altas y los menores valores de ventas netas efectivas.

### Recomendación

- Priorizar las acciones comerciales en Duarte y Santo Domingo por su volumen de ventas.
- En Duarte, trabajar especialmente en la reducción de cancelaciones, ya que concentra el mayor número de pedidos efectivos.
- Utilizar el comportamiento de Santiago como referencia para estudiar buenas prácticas de cumplimiento.
- Investigar las causas de cancelación en La Romana y La Vega antes de diseñar campañas comerciales específicas para estas provincias.

## 7. Mejora del análisis de descuentos y ventas

### Hallazgo

La base registra RD$120,125.00 en ventas brutas y RD$7,512.50 en descuentos, lo que deja RD$112,612.50 en ventas netas.

Los descuentos representan aproximadamente el 6.25% de las ventas brutas y el 6.66% de las ventas efectivas.

El descuento aplicado varía entre productos:

| Producto | Descuento sobre venta bruta |
|---|---:|
| Jabón de avena | 8.2% |
| Jabón de carbón activado | 7.7% |
| Manteca corporal de cacao | 7.2% |
| Árbol de Té Pure | 5.7% |
| Jabón de miel | 5.0% |
| Exfoliante de café | 4.2% |

También existen diferencias entre canales:

| Canal | Descuento sobre venta bruta |
|---|---:|
| WhatsApp | 6.9% |
| Feria/Presencial | 6.8% |
| Tienda web | 6.4% |
| Instagram | 5.0% |

El Jabón de avena presenta el mayor descuento y también el menor valor de ventas.

En cambio, el Exfoliante de café, que lidera las ventas netas efectivas, recibe el menor descuento.

### Recomendación

- Establecer criterios para la aplicación de promociones comerciales.
- Revisar si los descuentos aplicados al Jabón de avena y al Jabón de carbón activado generan un aumento suficiente en las ventas.
- Comparar los resultados por producto y canal antes de ampliar los descuentos.
- Evitar aplicar descuentos innecesarios a productos que ya presentan buenos resultados comerciales.
- Evaluar el impacto de los descuentos sobre las ventas netas y no únicamente sobre el volumen de pedidos.

## 📌 Consideraciones del análisis

Los resultados corresponden a una base de datos simulada de 100 registros de pedidos, creada con fines educativos. Los datos no representan operaciones comerciales reales de Aurincy.

Las comparaciones de este documento utilizan ventas efectivas, es decir, pedidos que no están cancelados.

Sin embargo, estas ventas incluyen pedidos En preparación y Enviados, que todavía no representan necesariamente ingresos cobrados o entregados. Si se consideran exclusivamente los pedidos entregados, la venta neta sería de RD$27,335.00.

Las tasas de cancelación por producto, canal y provincia se calculan sobre grupos pequeños, de entre 12 y 30 pedidos. Por esta razón, deben interpretarse como señales que requieren investigación y no como conclusiones definitivas.

Las metas sugeridas son puntos de partida y deben ajustarse de acuerdo con la realidad operativa del negocio.

El archivo no contiene información sobre costos de envío ni segmentos de clientes, por lo que estos aspectos no forman parte de las recomendaciones de esta etapa.

Las recomendaciones representan oportunidades identificadas a partir de los datos y deben validarse con información operativa real antes de su implementación.

## 💡 Conclusión

El análisis demuestra la importancia de distinguir entre los pedidos registrados y las ventas efectivas para interpretar correctamente el comportamiento comercial de Aurincy.

La exclusión de los pedidos cancelados modifica los rankings de productos y categorías, lo que permite identificar oportunidades que podrían pasar desapercibidas al analizar únicamente las ventas netas registradas.

Entre las principales oportunidades identificadas se encuentran la reducción de cancelaciones, la optimización del catálogo, el fortalecimiento de los canales de venta, el desarrollo de estrategias por provincia y la revisión de los descuentos comerciales.

Estas recomendaciones convierten los resultados del análisis de datos en posibles acciones para mejorar la gestión comercial y respaldar la toma de decisiones.

---

**Autora:** Ruth Betsaida Casilla García

Proyecto práctico de análisis de datos y recomendaciones estratégicas con Google Sheets.
