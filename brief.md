# Brief de Producto: Plataforma de Analítica y Predicción (2 Módulos Independientes)

## Arquitectura general
La plataforma consta de **dos módulos desacoplados** que no hacen `JOIN` entre sí en la base de datos:
1. **Módulo 1 — Contexto Regional (Peajes y Clima):** datos públicos del corredor vial Medellín – Occidente Antioqueño.
2. **Módulo 2 — Inteligencia de Negocios (Multi-negocio / Autoservicio):** plataforma diseñada para **cualquier negocio**. Cada comercio se autentica, sube sus propios archivos Excel/CSV y recibe análisis, recomendaciones y predicciones con ML sobre sus propios datos. *El Restaurante El Caserón se usa únicamente como caso de prueba inicial (piloto) para validar el flujo y los cálculos.*

---

## Módulo 1: Peajes y Clima (Datos Públicos Regionales)

### Usuario y objetivo
Consulta pública o interna para entender el flujo vehicular y las condiciones climáticas en el corredor Medellín – Sopetrán (Occidente Antioqueño).

### Fuentes
1. **Peajes INVIAS:** `6._Resumen_Mensual_por_estación_de_Peaje_Tráfico_y_Recaudo_2014_a_jun_2026.xlsx` — tabla de salida con tráfico y recaudo por estación y rango `FechaDesde` – `FechaHasta` (enfocado en `SAN CRISTOBAL`).
2. **Clima (API Open-Meteo):** pronóstico diario sin API key, por latitud y longitud de Sopetrán.

### Destino (PostgreSQL)
1. `trafico_peajes` — una fila por estación (`IdPeaje`) y rango `FechaDesde` – `FechaHasta`.
2. `clima_diario` — una fila por fecha (temperatura, precipitación/lluvia).

### Frecuencia
* **Clima:** diario a las 6:00 a. m.
* **Peajes INVIAS:** mensual/quincenal, cada vez que INVIAS publique un nuevo corte.

### Calidad mínima
* Sin peajes sin `IdPeaje`, `FechaDesde` o `FechaHasta`.

### Criterio de éxito
* Idempotente (correr dos veces deja los mismos registros sin duplicar).
* Peaje `26 CISNEROS` (`01/01/2026` – `15/01/2026`): `TraficoTotal` = `98,653` y `RecaudoTotal` = `$2,413,087,800`.

---

## Módulo 2: Analítica, Recomendaciones y ML para Cualquier Negocio

### Usuario y objetivo
Dueños o administradores de **cualquier negocio** (restaurantes, discotecas, comercios, servicios, etc.) que **inician sesión en la plataforma y cargan sus propios Excel/CSV**. El sistema limpia los datos, calcula sus KPIs, genera recomendaciones prácticas (qué reponer, cuándo reforzar personal, qué días potenciar) y entrena/ejecuta **modelos de ML para predecir** ventas y demanda futura de ese negocio.

### Fuentes (esquema genérico + caso de prueba inicial)
La plataforma acepta archivos de cualquier negocio asociados a su `negocio_id` bajo una estructura estándar:
1. **Ventas por día:** historial agregado por fecha.
2. **Ventas por producto:** historial agregado por producto y categoría.

**Caso de prueba inicial (piloto):** se usarán los archivos reales del **Restaurante El Caserón** únicamente para probar y validar la plataforma:
* `ventas_caseron.xlsx` (`2026-10-01` a `2026-10-31`, agregado por día).
* `productos_vendidos_Caseron.xlsx` (`2026-01-01` a `2026-11-19`, agregado por producto y categoría).

*(Otros negocios, como una discoteca o cualquier otro comercio, subirán sus propios archivos con la misma estructura y quedarán aislados por su `negocio_id`.)*

### Destino (PostgreSQL)
1. `ventas_por_dia` — una fila por fecha y `negocio_id`.
2. `ventas_por_producto` — una fila por producto, categoría y `negocio_id`.

### Tres KPI principales (por negocio)
1. **Ventas por día** = `Total (Sin Propina)`
2. **Pedidos por día** = `Total de Pedidos`
3. **Ticket promedio** = `Total (Sin Propina)` / `Total de Pedidos`

**Desglose adicional (columnas reales, no KPIs nuevos):**
* **Ventas por método de pago:** `Efectivo`, `Tarjeta`, `UPI`, `Razorpay`, `Stripe`, `Flutterwave`.
* **Producto más vendido:** mayor `Cantidad Vendida`.
* **Mayor ingreso por producto:** mayor `Ingresos Totales`.

*Ejemplo de referencia (datos de prueba de El Caserón):* `2026-10-03` → `43` pedidos, `$3,143,000.00` total, ticket promedio = `$73,093`.

### Componente de ML y recomendaciones
* **Predicción:** pronóstico de ventas y demanda diaria por `negocio_id` a partir del histórico cargado por cada usuario.
* **Recomendaciones:** sugerencias accionables basadas en los resultados de cada negocio (productos estrella, días pico para reforzar personal, días bajos para promociones o eventos).

### Frecuencia
* **Bajo demanda:** cada vez que un negocio inicia sesión y sube un nuevo archivo Excel/CSV (opcional: reentrenamiento diario/semanal a las 6:00 a. m. si hay datos nuevos).

### Calidad mínima
* Saltar fila 1 de los Excel (título); la fila 2 es el encabezado real.
* Todo registro debe quedar ligado a un `negocio_id` (aislamiento total entre negocios).
* Sin fechas duplicadas por negocio en `ventas_por_dia`.
* Sin `Total de Pedidos = 0` con `Total (Sin Propina) > 0`.
* Sin `Total (Sin Propina)` vacío.
* Sin producto sin `Nombre de la Categoría`.

### Criterio de éxito
* Idempotente (subir el mismo archivo dos veces no duplica filas).
* En la prueba piloto con *El Caserón*, el día `2026-10-10` debe dar `78` pedidos y `$1,887,000.00` en ventas.

---

## Fuera de alcance
* Relacionar o cruzar (hacer `JOIN`) el Módulo 1 con el Módulo 2.
* Compras a proveedores, devoluciones y nómina.
* Tráfico diario de peajes (INVIAS publica por rango `FechaDesde` – `FechaHasta`, no día a día).
* Detalle venta por venta con producto (los archivos son agregados por día y por producto, sin detalle por ticket individual).


