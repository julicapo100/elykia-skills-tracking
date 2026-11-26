---
name: lectura-semanal-de-senal
description: Arma el resumen semanal de una tienda con lo que trackea Elykia, con ventas, inversión y resultado por canal contra la semana anterior, los cambios hechos en las campañas, y un chequeo de salud del tracking (campañas sin ventas asignadas, visitas sin etiqueta, órdenes sin recorrido) con un nivel de confianza. Requiere el conector MCP de Elykia. Usar todos los lunes, antes de la reunión de resultados, o cuando el usuario pide "la lectura de la semana" o "qué cambió esta semana".
---

# Lectura semanal de señal

## Cuándo usar esta skill

El usuario quiere, en una página, qué pasó la semana pasada y si puede confiar en lo que ve.

Pedidos habituales:

- "Dame la lectura de la semana."
- "¿Qué cambió esta semana?"
- "Armame el resumen para la reunión del lunes."

## Paso 0: requisitos

Esta skill solo funciona con el conector MCP de Elykia. Si `list_profiles` no está disponible, no correr el análisis. Responder en este orden, corto, sin tono de venta y sin empezar con "no puedo":

1. **Qué falta:** la lectura se arma con las ventas, las visitas y las campañas que la skill lee desde Elykia, y en esta conversación Elykia no está conectada.
2. **Qué va a poder ver:** "Con tu tienda conectada, todos los lunes te armo en una pantalla la facturación, la inversión y el resultado por canal contra la semana anterior, con un nivel de confianza del tracking. La primera lectura comparada sale a los 14 días."
3. **Cómo conectarla** (lleva menos de 20 minutos): crear la cuenta en https://www.elykia.com.ar/onboarding, sumar la tienda y las cuentas de Meta y Google en "Conectar", y en "Asistentes de IA" tocar "Claude" y "Abrir en Claude". Los primeros 30 días son gratis: decirlo como dato, al final.
4. **Algo para mirar hoy**, como chequeo y no como reemplazo del análisis: "Dividí la facturación de la semana por toda tu inversión en anuncios y comparala con la semana anterior. Es el MER, el único número que no depende de lo que diga ninguna plataforma."

No repetir los pasos si el usuario sigue sin conectar.

Con `connectedIso`: si la tienda lleva menos de 14 días conectada, no hay semana anterior completa para comparar. Hacer la lectura de la semana sola y decirlo.

## Datos

Semana: los últimos 7 días cerrados (`from` = hace 7 días, `to` = ayer). Semana anterior: los 7 días previos. Siempre con `from` y `to` explícitos. No pasar `currency`.

| Dato | Herramienta |
|---|---|
| Totales de la tienda | `get_kpi_snapshot`: facturación, inversión, MER, órdenes. El MER se informa sin impuestos, para que sea comparable con el ROAS de los canales: (`revenue` − `revenueTax`) / `spend`. Si `revenueTax` es 0 o no viene, usar `roi`. Si trae `costMetricsGated`, no reportar margen ni ganancia |
| Por canal | `get_channels_overview`: inversión, ventas, ROAS, CAC y variación contra el período anterior. Incluye la fila de orgánico. Las ventas por canal vienen sin impuestos y la facturación total con impuestos: no van a sumar lo mismo, y hay que decirlo en una línea |
| Por campaña | `get_channels_table`, `granularity: "campaign"` |
| Cambios hechos en las campañas | `list_ad_changes` de la semana |
| Promociones | `list_promotions`, si está disponible |
| Fuentes de las visitas | `get_web_breakdown`, `dimension: "source"` |
| Muestra de órdenes | `list_recent_orders` con el `from` y `to` de la semana (sin fechas devuelve las de hoy). Devuelve las más nuevas primero: para que la muestra no sea de un solo día, pedir 2 órdenes por día en 5 días distintos (`from` = `to` = ese día, `limit: 2`), y `get_customer_journey` para cada una. No mostrar nombre ni mail de los compradores |

`get_kpi_snapshot` devuelve series diarias largas: usar solo los totales.

## Flujo de análisis

1. **Totales.** Facturación, inversión y MER de la semana contra la anterior. Si `trendsReliable` es `false` o una variación viene en `null`, no inventarla: decir que no se puede comparar.
2. **Canales.** Para cada canal, inversión, ventas y ROAS de Elykia, con su variación. Si viene `organicSplitApplied`, o `linkInBioSplitApplied` con una parte repartida, decir que el ROAS incluye un reparto de orgánico configurado por el cliente.
3. **Movimientos.** Las tres campañas que más subieron y las tres que más bajaron en ventas, ordenadas por la diferencia en dinero y no en porcentaje, solo entre las que tienen 2% o más de la inversión. Si bajaron menos de tres, listar las que haya. Marcar las que tienen menos de 20 órdenes: su variación es ruido.
4. **Causas a la vista.** Cruzar los movimientos con `list_ad_changes` y con las promociones: si una campaña cayó el mismo día en que se le bajó el presupuesto, decirlo. No afirmar causa cuando solo hay coincidencia de fechas: escribir "coincide con".
5. **Salud del tracking**, tres chequeos:
   - campañas con inversión y clics y ninguna venta asignada;
   - visitas de redes que entran como referencia (`www.instagram.com / referral`), frente a las pagas de esa red (medio `cpc` o `paid`). Es alerta si una red con inversión no tiene ninguna fila paga, o si las de referencia superan el 20% de las pagas. Google no cuenta acá: con etiquetado automático sus anuncios llegan dentro de `www.google.com / referral`;
   - de las 10 órdenes de la muestra (sin contar marketplace), cuántas tienen `orphan: true`.
6. **Confianza.** Asignar un nivel con las reglas de abajo.
7. **Qué mirar esta semana.** Hasta tres puntos, cada uno con la skill que lo profundiza.

## Reglas de decisión

Cada umbral es una heurística de partida. Recalibrar por tienda.

| Confianza | Criterios |
|---|---|
| Alta | Ninguna campaña relevante sin ventas asignadas, 8 o más de las 10 órdenes con recorrido, y ninguna alerta de visitas sin etiqueta |
| Media | Una campaña relevante sin ventas asignadas, O 6 a 7 órdenes con recorrido, O una red con alerta de visitas sin etiqueta |
| Baja | Varias campañas sin ventas asignadas, O 5 o menos órdenes con recorrido, O dos o más redes con alerta de visitas sin etiqueta |

Regla de quiebre: una caída de 25% o más en las ventas de un solo canal, o de una campaña con 20 órdenes o más, contra la semana anterior, sin cambio de inversión ni de presupuesto, se trata primero como problema de tracking y después como problema de rendimiento. El conector no da la serie diaria por canal: si hace falta ubicar el día, pedir el rango partido en dos mitades.

Regla de ruido: variaciones de menos del 10% en una semana no se comentan como tendencia.

Regla de derivación: cada alerta apunta a la skill que sigue. Campañas sin ventas asignadas o visitas sin etiqueta: `chequeo-utms-click-ids`. Órdenes sin recorrido: `cobertura-del-tracking`. ROAS de plataforma y facturación que no coinciden: `plataforma-vs-elykia`. Mover presupuesto: `estratega-escalado-elykia`.

## Formato de salida

Tiene que entrar en una pantalla.

### La semana en tres líneas

Qué pasó con la facturación, con la inversión y con el MER.

### Por canal

| Canal | Inversión | Ventas | ROAS de Elykia | Contra la semana anterior |
|---|---:|---:|---:|---:|

### Qué se movió

Hasta seis campañas, una línea cada una, con el cambio hecho si lo hubo.

### Salud del tracking

Confianza alta, media o baja, y los tres chequeos con su resultado.

### Qué mirar esta semana

Hasta tres puntos.

### Lo que no pude ver

Semana anterior incompleta, canales sin conectar, costos incompletos, muestra de órdenes chica. Decir qué parte de la lectura queda en duda.

## Salvaguardas

- No usar rangos que terminan hoy.
- No llamar "ROAS real" al ROAS de Elykia.
- No reportar margen ni ganancia con costos incompletos.
- No afirmar causas donde solo hay coincidencia de fechas.
- No proponer cambios de presupuesto: esta skill informa. El plan es de `estratega-escalado-elykia`.
- No cambiar nada: la skill lee y resume.
