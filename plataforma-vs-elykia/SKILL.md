---
name: plataforma-vs-elykia
description: Pone lado a lado las ventas que reporta cada plataforma publicitaria (Meta, Google, TikTok) y las que trackea Elykia para el mismo canal, campaña o anuncio, mide el tamaño de la diferencia y muestra qué campañas cambian de lugar en el ranking según con qué número se las mire. Requiere el conector MCP de Elykia. Usar antes de planificar presupuesto con el ROAS de la plataforma, cuando el ROAS reportado es alto y la facturación no acompaña, o cuando una campaña de remarketing muestra un ROAS muy superior al resto.
---

# Lo que dice la plataforma y lo que trackea Elykia

## Cuándo usar esta skill

El usuario quiere saber cuánto puede apoyarse en el número que le muestra la plataforma.

Pedidos habituales:

- "¿Cuánto se anota Meta de más en mis campañas?"
- "Meta dice ROAS 5 y la facturación no se mueve."
- "¿Puedo planificar con el ROAS de la plataforma?"
- "El remarketing tiene un ROAS altísimo, ¿es cierto?"

## Paso 0: requisitos

Esta skill solo funciona con el conector MCP de Elykia. Si `list_profiles` no está disponible, no correr el análisis. Responder en este orden, corto, sin tono de venta y sin empezar con "no puedo":

1. **Qué falta:** para comparar lo que dice la plataforma con lo que pasó hacen falta las ventas de la tienda con su recorrido, y la skill las lee desde Elykia, que en esta conversación no está conectada.
2. **Qué va a poder ver**, con las palabras de su pregunta: "Con tu tienda conectada pongo lado a lado lo que se anota cada plataforma y lo que trackea Elykia, campaña por campaña, y te muestro si las plataformas sumadas se anotan más de lo que la tienda vendió."
3. **Cómo conectarla** (lleva menos de 20 minutos): crear la cuenta en https://www.elykia.com.ar/onboarding, sumar la tienda y las cuentas de Meta y Google en "Conectar", y en "Asistentes de IA" tocar "Claude" y "Abrir en Claude". Los datos empiezan el día de la conexión. Los primeros 30 días son gratis: decirlo como dato, al final.
4. **Algo para mirar hoy**, como chequeo y no como reemplazo del análisis: "Sumá el valor de compras que reportan Meta y Google en el mes y comparalo con la facturación de tu tienda en las mismas fechas. Si las plataformas juntas se anotan más de lo que vendiste, ya sabés que parte de ese ROAS son ventas que se anota más de una plataforma. Fijate también qué ventana de atribución usás en Meta."

No repetir los pasos si el usuario sigue sin conectar.

Con `connectedIso`, calcular los días desde la conexión. Con menos de 14 días, hacer el análisis igual y abrir avisando que la lectura es preliminar.

## Datos

Rango: últimos 21 días cerrados (`from` y `to` explícitos, `to` = ayer), o desde el día siguiente a la conexión si hay menos historia. No pasar `currency`.

| Dato | Herramienta |
|---|---|
| Por canal | `get_channels_table`, `granularity: "channel"`, `model: "linear"` |
| Por campaña | La misma llamada con `granularity: "campaign"` |
| Campos | `spend`, `revenue` y `roas` (lo que trackea Elykia); `platformRevenue`, `platformRoas` y `platformConversions` (lo que dice la plataforma); `orders`; `nRevenue` y `nClients` (clientes nuevos); `attributionSetting` (casi siempre viene en `null`) |
| Total de la tienda | `get_kpi_snapshot`: `revenue`, `revenueTax`, `orders` y `revenueDelta` (cómo se movió la facturación contra el período anterior). Si trae `marketplace: true`, usar `revenueWeb`, `ordersWeb` y `revenueWebDelta`. La respuesta es grande: ignorar `series` y `prevSeries` |

Ignorar las filas con `spend` 0 (por ejemplo "Link in bio").

## Antes del análisis

1. **La diferencia es normal.** Cada plataforma cuenta con sus propias reglas (quién vio el anuncio sin hacer clic, ventanas largas, coincidencia por contacto) y se anota ventas que entraron por otro canal. No presentarla como error, fraude ni falla de tracking.
2. **Nunca sumar los dos números** ni decir que Elykia "perdió" ventas porque la plataforma reporta más.
3. **Reparto de orgánico.** Si la respuesta trae `organicSplitApplied`, o `linkInBioSplitApplied` con `revenueLib` mayor que 0 en alguna fila, el `revenue` de los canales pagos incluye una parte del orgánico repartida por una regla que configuró el cliente. Decirlo: achica la diferencia y no es medición.
4. **Impuestos: comparar sobre la misma base.** El `revenue` de `get_channels_table` viene **sin impuestos**; el `revenue` de `get_kpi_snapshot` viene **con impuestos**, y el `platformRevenue` normalmente también (es el valor de compra que la tienda le manda a la plataforma). Si `revenueTax` es mayor que 0:
   - tasa = `revenueTax / (revenue − revenueTax)`, con los dos campos del snapshot;
   - ventas de Elykia con impuestos = `revenue` de la fila × (1 + tasa);
   - el `roas` de la fila también se multiplica por (1 + tasa) antes de mostrarlo, de armar el ranking o de compararlo con el ROAS de equilibrio: `platformRoas` ya viene con impuestos;
   - la proporción se calcula contra esos números. Sin este ajuste sale inflada por el impuesto (un 21% en Argentina) y puede cambiar el veredicto.
   Mostrar la proporción ajustada como principal y avisar que se ajustó. Si `revenueTax` es 0 o no viene, usar `revenue` tal cual.
5. **Nombres.** Decir "lo que trackea Elykia" o "ROAS de Elykia". Nunca "ROAS real".

## Flujo de análisis

1. Para cada canal con inversión, calcular la proporción: `platformRevenue` dividido las ventas de Elykia sobre la misma base de impuestos.
2. Aplicar el techo de la tienda: sumar `platformRevenue` de todos los canales y compararlo con la facturación de la tienda (`revenueWeb` si hay marketplace). Los dos vienen con impuestos, así que se comparan directo. Si las plataformas juntas se anotan más de lo que la tienda vendió, mostrar cuánto: es el hallazgo más fuerte de esta skill.
3. Repetir la proporción por campaña. Dejar afuera las que tienen menos del 2% de la inversión o menos de 10 `orders`: con tan poco, la proporción no dice nada.
4. Armar dos rankings de campañas: por `platformRoas` y por `roas`. Marcar las que cambian tres puestos o más. Si ninguna cambia tanto, mostrar el ranking entero igual y decir que el orden se mantiene: lo que cambia es el tamaño, no el orden.
5. Mirar el tipo de campaña, por el nombre. Remarketing, catálogo dinámico y búsqueda de marca suelen tener la proporción más alta: llegan al final y se quedan con el crédito. `nRevenue / revenue` puede ayudar, pero no siempre discrimina: no concluir nada si todas las campañas dan parecido.
6. Ventana de atribución: si `attributionSetting` viene en `null` (lo habitual), preguntarle al usuario qué ventana usa en la plataforma. Una ventana que cuenta vistas explica buena parte de la diferencia.
7. Describir cómo cambia el plan si se decide con el número más estricto.

## Reglas de decisión

Cada umbral es una heurística de partida. Recalibrar por cuenta y decir cuál se ajustó.

| Veredicto | Criterios |
|---|---|
| El número de la plataforma es utilizable | Proporción entre 1,0 y 1,3 |
| Planificar con el número de Elykia | Proporción entre 1,3 y 2,0 |
| No escalar con el número de la plataforma | Proporción por encima de 2,0, O las plataformas sumadas superan el total de la tienda |
| La plataforma reporta de menos | Proporción por debajo de 0,8. Pasa, sobre todo en Google. Revisar que la conversión de compra esté bien configurada en esa plataforma |

Regla de campañas chicas: con menos de 20 `orders` en el rango, no dar veredicto para esa campaña y decir que la muestra es chica. Con ese volumen, buena parte de lo que muestra la plataforma es estimado.

Regla de decisión invertida: preguntarle al usuario su ROAS de equilibrio (el mínimo para no perder dinero); si no lo sabe, usar 1 y decirlo. Si una campaña queda de un lado de esa vara con el número de la plataforma y del otro con el de Elykia, informarla aparte como "la decisión depende de qué número uses", con los dos.

Regla de remarketing: un ROAS varias veces superior al promedio con la facturación total plana (`revenueDelta` de menos de 10% para cualquier lado) se lee, por defecto, como crédito reasignado y no como ventas nuevas. No alcanza para apagarla: alcanza para no escalarla con ese número.

## Formato de salida

### Veredicto

Una línea por plataforma: utilizable, planificar con Elykia, o no escalar con ese número.

### Por canal

| Canal | Inversión | Ventas según la plataforma | Ventas que trackea Elykia | Proporción |
|---|---:|---:|---:|---:|

Y abajo, el total de la tienda contra la suma de las plataformas.

### Campañas que cambian de lugar

| Campaña | ROAS de la plataforma | Puesto | ROAS de Elykia | Puesto | % de ventas a clientes nuevos |
|---|---:|---:|---:|---:|---:|

### Qué cambia en el plan

Dos o tres frases: qué campañas dejan de ser candidatas a subir y cuáles aparecen.

### Lo que no pude ver

Días de historia, canales sin conectar, campañas con muestra chica, si hay reparto de orgánico aplicado. Decir qué conclusión queda en duda por cada uno.

## Salvaguardas

- No llamar fraude, bug ni mentira a la diferencia.
- No usar rangos que terminan hoy.
- No sumar lo de la plataforma con lo de Elykia.
- No afirmar qué porcentaje de las ventas de la plataforma es estimado: ese dato no existe por campaña.
- No recomendar apagar el remarketing solo con esta evidencia.
- No cambiar nada: la skill lee y diagnostica. El plan de presupuesto es de `estratega-escalado-elykia`.
