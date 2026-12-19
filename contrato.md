# Contrato de Datos: Plataforma de Analítica y Predicción (Occidente Antioqueño)

## Módulo 1: Contexto Regional (Peajes y Clima)

### 1. Peajes INVIAS — `peajes_invias`
* **Filtro:** `Peaje ILIKE '%SAN CRISTOBAL%'` y `Departamento = 'Antioquia'`
* **Archivo fuente:** `6._Resumen_Mensual_por_estación_de_Peaje_Tráfico_y_Recaudo_2014_a_jun_2026.xlsx`
* **Hoja:** `TABLA DE SALIDA DETALLE REPORTE`
* **Clave primaria:** `(IdPeaje, FechaDesde, FechaHasta, IdCategoriaTarifa)`
* **Frecuencia:** Mensual / quincenal
* **Responsable:** INVIAS

| Columna | Tipo | ¿Puede faltar? | Ejemplo |
| --- | --- | --- | --- |
| IdReporte | entero | no | 17800 |
| IdPeaje | entero | no | 26 |
| Peaje | texto | no | San Cristobal |
| Departamento | texto | no | Antioquia |
| Municipio | texto | no | San Cristobal |
| Divipola | texto | no | 05190 |
| Proyecto | texto | no | IP - Vías del Nus |
| FechaDesde | fecha | no | 2026-01-01 |
| FechaHasta | fecha | no | 2026-01-15 |
| IdCategoriaTarifa | entero | no | 1 |
| Tarifa | número | no | 24600 |
| Trafico | entero | no | 98093 |
| TraficoEvasores | entero | no | 0 |
| TraficoExentos787 | entero | no | 560 |
| TraficoTotal | entero | no | 98653 |
| Recaudo | número | no | 2413087800 |
| RecaudoEvasores | número | no | 0 |
| RecaudoTotal | número | no | 2413087800 |
| TPDM | entero | no | 3182 |
| FechaCorte | fecha | no | 2026-01-15 |

### 2. Clima — `clima_diario`
* **Fuente:** API Open-Meteo (`https://api.open-meteo.com/v1/forecast?latitude=6.50&longitude=-75.75&daily=temperature_2m_max,precipitation_sum&timezone=America%2FBogota`)
* **Clave primaria:** `fecha`
* **Frecuencia:** Diaria, 6:00 a. m.
* **Responsable:** Open-Meteo

| Columna | Tipo | ¿Puede faltar? | Ejemplo |
| --- | --- | --- | --- |
| fecha | fecha | no | 2026-10-03 |
| temperatura_max | número | no | 28.5 |
| lluvia_mm | número | no | 6.3 |
| es_dia_lluvioso | booleano | no | TRUE |

---

## Módulo 2: Analítica, Recomendaciones y ML para Negocios

### 3. Ventas diarias — `ventas_por_dia`
* **Fuente:** Archivo Excel/CSV cargado por cada negocio (piloto: `ventas_caseron.xlsx`)
* **Clave primaria:** `(negocio_id, fecha)`
* **Frecuencia:** Bajo demanda
* **Responsable:** Cada negocio autenticado

| Columna | Tipo | ¿Puede faltar? | Ejemplo |
| --- | --- | --- | --- |
| negocio_id | texto/entero | no | caseron_piloto |
| Fecha | fecha | no | 2026-10-01 |
| Total de Pedidos | entero | no | 18 |
| Monto Total de Impuestos | número | no | 0.00 |
| Efectivo | número | no | 743000.00 |
| UPI | número | no | 0.00 |
| Tarjeta | número | no | 0.00 |
| Razorpay | número | no | 0.00 |
| Stripe | número | no | 0.00 |
| Flutterwave | número | no | 0.00 |
| Costo de Envío | número | no | 0.00 |
| Descuento | número | no | 0.00 |
| Propina | número | no | 0.00 |
| Total | número | no | 831000.00 |
| Total (Sin Propina) | número | no | 831000.00 |

### 4. Ventas por producto — `ventas_por_producto`
* **Fuente:** Archivo Excel/CSV cargado por cada negocio (piloto: `productos_vendidos_Caseron.xlsx`)
* **Clave primaria:** `(negocio_id, nombre_producto, nombre_categoria)`
* **Frecuencia:** Bajo demanda
* **Responsable:** Cada negocio autenticado

| Columna | Tipo | ¿Puede faltar? | Ejemplo |
| --- | --- | --- | --- |
| negocio_id | texto/entero | no | caseron_piloto |
| Nombre del Producto | texto | no | Bandeja Paisa |
| Nombre de la Categoría | texto | no | Platos Fuertes |
| Cantidad Vendida | entero | no | 120 |
| Precio de Venta | número | no | 38000 |
| Ingresos Totales | número | no | 4560000 |

---

## Reglas de relación
* **Módulo 1 y Módulo 2:** Independientes, sin `JOIN` entre sí.
* **`ventas_por_dia` y `ventas_por_producto`:** Independientes, sin `JOIN` a nivel de venta individual.



