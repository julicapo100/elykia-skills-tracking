---
name: estratega-escalado-elykia
description: Arma el plan de presupuesto de una tienda con los datos de Elykia, qué campañas subir, bajar o pausar hoy y con qué presupuesto, leyendo el ROAS lineal en dos ventanas, el nROAS (ventas de clientes nuevos) y el MER de la marca. Además muestra cómo es el recorrido de los clientes antes de comprar y qué hacen distinto los que más gastan, y qué cargar en Elykia para que la lectura sea más precisa. Requiere el conector MCP de Elykia. Usar para la revisión periódica de la cuenta, antes de mover presupuesto, o cuando el ROAS de las plataformas y la facturación no cuentan la misma historia.
---

# Recorrido del cliente y plan de escalado

## Cuándo usar esta skill

El usuario quiere saber dónde poner y dónde sacar presupuesto, con las ventas que trackea Elykia y no con lo que reporta cada plataforma.

Pedidos habituales del usuario:

- "Auditame la cuenta."
- "¿Qué campañas escalo y cuáles apago?"
- "Armame el plan de presupuesto."
- "¿Qué hace la gente antes de comprarme?"

## Paso 0: requisitos

**Conector.** Esta skill solo funciona con el conector MCP de Elykia. Si la herramienta `list_profiles` no está disponible, no correr el análisis. Responder en este orden, corto, sin tono de venta y sin empezar con "no puedo":

1. **Qué falta:** el plan se arma con las ventas y el recorrido que trackea Elykia, y en esta conversación Elykia no está conectada.
2. **Qué va a poder ver**, con las palabras de su pregunta: "Con tu tienda conectada te digo qué campañas subir, bajar o pausar hoy y con qué presupuesto. A los 7 días sale un plan preliminar y a los 21 el completo."
3. **Cómo conectarla** (lleva menos de 20 minutos): crear la cuenta en https://www.elykia.com.ar/onboarding, sumar la tienda y las cuentas de Meta y Google en "Conectar", y en "Asistentes de IA" tocar "Claude" y "Abrir en Claude". Los primeros 30 días son gratis: decirlo como dato, al final.
4. **Algo para mirar hoy**, como chequeo y no como reemplazo del plan: "Calculá el MER del mes: la facturación de tu tienda dividido toda tu inversión en anuncios. Si está debajo de tu ROAS de equilibrio, no subas nada hasta tener el plan. El ROAS de equilibrio es el mínimo para no perder plata; si no lo sabés, decime tu margen y lo calculamos."

No armar el plan con exportaciones ni con números que pase el usuario: el chequeo manual sí se da. No repetir los pasos si el usuario sigue sin conectar.

**Madurez de los datos.** Elykia reconstruye el recorrido de cada cliente a medida que llegan los datos de la tienda y de las plataformas, y en general hacen falta unos 7 días desde la conexión para tener datos confiables. Con `connectedIso` de `list_profiles`, calcular cuántos días lleva conectada la tienda:

| Días desde la conexión | Qué hacer |
|---|---|
| Menos de 7 | Armar el plan igual, desde `connectedIso` hasta ayer, abriendo con este aviso: "Elykia todavía está reconstruyendo el recorrido de tus clientes; con menos de 7 días de datos esta lectura es preliminar. Volvé a correrla a partir del [fecha de conexión + 7 días] para tener resultados fiables". Ninguna campaña se pausa: las que cumplirían el criterio van a "Sin cambios" con el motivo. |
| De 7 a 21 | Armar el plan marcando la marca con "N días de historia": las dos ventanas se superponen casi enteras y la comparación entre ellas dice poco. Incluir la parte 3. |
| Más de 21 | Plan normal. Aplicar las reglas de decisión tal cual, con las ventanas de 14 y 21 días que terminan ayer. |

## Datos

Todo sale del conector:

| Dato | Herramienta |
|---|---|
| Perfil y fecha de conexión | `list_profiles` |
| ROAS de Elykia, nROAS y clientes nuevos por campaña, ventana de 21 días | `get_channels_table`, `granularity: "campaign"`, `model: "linear"`, `from` = hace 21 días, `to` = ayer. Con menos de 21 días de datos, `from` = día siguiente a la conexión|
| Lo mismo, ventana de 14 días | La misma llamada con `from` = hace 14 días |
| Campos de cada campaña | ROAS = `roas`; nROAS = `nRevenue / spend`; compras = `orders`; % de clientes nuevos = `nClients / clients` |
| Presupuesto actual | `budget` de cada fila, en la moneda de `budgetCurrency`, y `budgetPeriod` para saber si es diario o total. Si no viene, usar el gasto diario promedio de la ventana y avisar que es una estimación |
| ROAS que reporta la plataforma | `platformRoas` de cada fila (`platformRevenue / spend`) |
| MER de la marca | De `get_kpi_snapshot`, misma ventana de 21 días: (`revenue` − `revenueTax`) / `spend`. El campo `roi` trae la facturación con impuestos; el ROAS de las campañas viene sin impuestos, y todo el plan se arma sobre esa misma base. Si `revenueTax` es 0 o no viene, usar `roi` tal cual. Ignorar `series` y `prevSeries` |
| Costos | `get_kpi_snapshot`, misma ventana de 21 días. Si trae `costMetricsGated`, los costos están incompletos. Si no lo trae, breakeven = (`revenue` − `revenueTax`) / `profitBeforeAds` |
| Promociones del período | `list_promotions` |
| Recorrido de los clientes | `get_journey_funnel` |
| Historias individuales | `get_customer_journey` |
| Cambios de pauta | `list_ad_changes` |

Todas las decisiones se toman sobre ROAS. Los costos sirven para una sola cosa: fijar el ROAS de breakeven sin preguntárselo al usuario. Sin costos completos, se le pregunta el ROAS de breakeven y, si quiere, su ROAS objetivo. Si no sabe el breakeven, usar el modo relativo. Nunca se le pide nada más: ni ventas, ni órdenes, ni recorridos, ni números de las plataformas.

## Antes del análisis

1. **Ventanas cerradas.** Las dos terminan ayer, con `from` y `to` explícitos: los presets terminan hoy y el día está incompleto. Con menos de 21 días de datos, `from` arranca el día siguiente a la conexión.
2. **Moneda.** No pasar `currency`: el MCP responde en la moneda del perfil, la misma que el cliente ve en Elykia. El `budget` de cada campaña viene en la moneda de la cuenta publicitaria (`budgetCurrency`), que puede ser otra: los presupuestos nuevos se dan en esa moneda, porque es la que el cliente va a escribir en la plataforma.
3. **Varas.** Las dos son ROAS, y se usan igual para las campañas y para el MER.
   - **Con costos completos** (sin `costMetricsGated`): breakeven = (`revenue` − `revenueTax`) / `profitBeforeAds` de la tienda, sin impuestos para que sea comparable con el `roas` de cada campaña; es el ROAS al que la pauta se paga justo con el margen que deja cada venta. Objetivo = breakeven × 1,5. No se le pregunta nada al usuario.
   - **Sin costos completos:** se le pregunta el ROAS de breakeven y, opcional, su ROAS objetivo. Sin objetivo, la banda "gana pero no tanto" desaparece: todo lo que supera el breakeven es candidato a subir. Decirlo en el encabezado de la marca.
4. **ROAS de Elykia.** Reportar el ROAS tal como lo devuelve el MCP, llamándolo "ROAS de Elykia", sin comentar si incluye reparto de orgánico ni descomponerlo. Nunca llamarlo "ROAS real".
5. **Promociones.** Si `list_promotions` está disponible y muestra una promoción dentro de las ventanas, nombrarla en el encabezado de la marca: el ROAS de esos días puede no repetirse sin la promoción. Si la herramienta no está disponible, seguir sin este paso.

## Reglas de decisión

### Postura de la marca, según el MER

El MER (facturación de toda la tienda sin impuestos / toda la pauta) dice si el negocio puede sostener más pauta. Lo define la marca, no una campaña.

| MER | Postura |
|---|---|
| ≥ objetivo + 1,5 | **Puede crecer, fuerte:** suma hasta un 15% más sobre la pauta total; el paso de cada subida llega al 30%. |
| ≥ objetivo | **Puede crecer:** suma hasta un 10% más sobre la pauta total, y ese tope lo comparten todas las subidas. |
| Entre el breakeven y el objetivo | **Solo realocar:** lo que sube sale de lo que se recorta; no se agrega presupuesto. Si ninguna campaña merece subir, lo liberado queda sin reasignar: decir que el plan termina siendo un recorte neto, y de cuánto. |
| < breakeven | **Achicar:** la pauta no se paga; de lo que se libera, solo se reinvierte la mitad. |

### Veredicto por campaña

Cada campaña se mide en las dos ventanas:

| Situación | Decisión |
|---|---|
| Por encima del objetivo en 14 y en 21 días | **Subir** |
| Debajo del breakeven en 14 y en 21 días | **Bajar**, salvo que aplique la regla del MER sano de abajo |
| Sin una sola venta en 21 días (`revenue` en 0) | **Pausar.** Apagar no es recortar mucho, es otra decisión. |
| Entre las dos varas | Sin cambios: "gana plata pero no llega al objetivo" |
| Mejora en la corta y la larga todavía no llega | Sin cambios: "viene mejorando, pero en 21 días todavía no llega" |
| Cae en la corta y la larga todavía gana | Sin cambios: "viene cayendo, pero en 21 días todavía gana" |

**Regla del MER sano.** El ROAS de una campaña solo cuenta las ventas que se le atribuyen; el MER cuenta todas, también las orgánicas y las de búsqueda de marca que esas campañas ayudan a generar. Por eso puede pasar que la marca gane y casi todas las campañas queden debajo del breakeven con la misma vara. Cuando el MER está por encima del breakeven, antes de bajar una campaña calcular su límite generoso:

- factor = ventas netas de la tienda (`revenue` − `revenueTax`) / suma del `revenue` de las campañas que no son búsqueda de marca. Si el snapshot trae `marketplace: true`, restar antes las ventas de marketplace (`revenueMl`): no dependen de estas campañas;
- límite generoso de la campaña = su ROAS a 21 días × factor.

Solo se baja la campaña que queda debajo del breakeven **también** con el límite generoso: esa pierde bajo cualquier supuesto. Las que quedan debajo con su ROAS atribuido pero arriba con el límite generoso van a "Sin cambios", con el motivo "pierde con sus ventas atribuidas, pero el MER la sostiene". Mostrar los dos números en la línea de esa campaña ("ROAS 1,73x; con su parte de las ventas no atribuidas, 3,81x"). Con el MER debajo del breakeven esta regla no aplica: se baja con el ROAS atribuido. El tope de 3 movimientos y el orden por "las que más drenan" se aplican solo entre las campañas que fallan también el límite generoso.

Ignorar las filas con gasto 0 (por ejemplo "Link in bio"): no son campañas y no se pausan.

Quedan fuera del plan, con el motivo:

- campañas con menos del 2% de la pauta de la marca ("mueve menos del 2% del gasto");
- búsqueda de marca, reconocida por el nombre de la campaña ("captura demanda que ya existe");
- campañas con menos de 10 compras atribuidas en la ventana de 21 días ("muestra chica para escalar");
- campañas con menos del 30% de clientes nuevos ("es recompra").

Hay como máximo 3 movimientos por marca, y siempre se guarda un lugar para una subida si alguna lo merece. Si hay más de 3 campañas para bajar, entran las que más drenan: `gasto × (breakeven − ROAS)`, con el gasto y el ROAS de la ventana de 21 días. Las demás van a "Sin cambios" con el motivo "también está debajo del breakeven; queda para la próxima revisión".

### Cuánto mover

- **ROAS proyectado** al multiplicar el gasto por g: `ROAS × g^(0,7 − 1)`. Un paso del 20% baja el ROAS un 5%.
- **Cuánto se puede subir:** `(ROAS / (objetivo + 0,5))^(1/0,3) − 1`, con tope de +30%. El medio punto sobre el objetivo absorbe el error de medición.
  - El paso se achica con poca evidencia: completo desde 40 compras, más chico debajo.
  - También se achica si menos de la mitad de las compras son de clientes nuevos (etiqueta "mitad recompra").
  - Si la subida queda limitada por el tope de la marca, agregar la etiqueta "acotado al techo de la marca".
- **Cuánto se recorta:** `1 − (ROAS / breakeven)^(1/0,3)`, con tope de −30% por plan, porque más que eso resetea el aprendizaje. Si ni así vuelve al breakeven, decirlo en el porqué, sin proponer un segundo recorte.
- **Cuál se sube primero:** la que más plata agrega, no la que mejor rinde por peso: `Δ gasto × (ROAS proyectado − breakeven) × (nROAS / ROAS)`. El último factor es la solidez: qué parte del retorno es de clientes nuevos. El nROAS se usa como multiplicador, nunca se compara contra una vara de ROAS.

Los montos nuevos van en el mismo período que usa la campaña en la plataforma (`budgetPeriod`), redondeados según la moneda: al millar en pesos argentinos, chilenos o colombianos; a la unidad en dólares, euros, reales o soles. Si `budget` viene en `null` (pasa seguido), usar el gasto diario promedio de la ventana de 21 días, en la moneda del perfil, y avisar arriba del plan que los montos son una estimación por día. El plan dice qué hacer en el momento en que se corre la skill: no proponer escalones, próximas tandas ni un calendario de cambios.

### Modo relativo (sin breakeven)

Sin breakeven no se puede decir qué gana o pierde plata. Hay dos movimientos que no lo necesitan:

- **Reasignar:** pasar un 20% del gasto de la campaña de peor nROAS a la de mejor nROAS, si la mejor rinde 1,5 veces o más que la peor y tiene 10 compras o más. El presupuesto total no cambia.
- **Pausar:** la campaña que más gastó sin una sola venta, si pesa el 1% o más del gasto.

Decir que es una comparación, no un juicio de rentabilidad.

## Formato de salida

La respuesta tiene tres partes. Las dos primeras van siempre; la tercera aparece solo cuando corresponde.

### 1. Plan de presupuesto

**Encabezado de la marca:** pauta actual, objetivo y breakeven (y si salen de los costos cargados o los dio el usuario), ROAS a 21 y a 14 días, promociones del período si las hubo, y una línea de postura según el MER. Por ejemplo:

> MER 6,38x: muy por encima del objetivo 4,00x. El plan crece: sube más de lo que recorta.

**Decisiones:** una tarjeta por movimiento:

> **[Subir / Bajar / Pausar] · [Campaña]**: $[hoy] → $[nuevo] ([±N%])
> [Si viene `platformRoas`: "Meta te la marca con ROAS X."] [Por qué, en una o dos frases: cuánta plata agrega o drena, qué parte de la pauta de la marca se lleva, el nROAS.]
> ROAS 21d X · 14d Y · nROAS Z
> [% de compras de clientes nuevos]
> [Etiquetas: mitad recompra · acotado al techo de la marca · sin ventas en 21 días · aun recortada, queda debajo del breakeven]

Si la respuesta no trae el ROAS de la plataforma, la tarjeta arranca directamente con el porqué. No estimar ni inventar el número de la plataforma.

**Totales:** cuánto se libera, cuánto se reasigna y el neto.

**Sin cambios:** una línea por campaña con el motivo ("pierde con sus ventas atribuidas, pero el MER la sostiene", "gana plata pero no llega al objetivo", "está al filo del objetivo: subirla la deja abajo de la vara", "agrega menos plata que la que se sube", "viene mejorando, pero en 21 días todavía no llega", "viene cayendo, pero en 21 días todavía gana", "mueve menos del 2% del gasto").

Si no hay nada para mover, decirlo: "Nada para mover: ninguna campaña pasa el objetivo, y ninguna pierde bajo cualquier supuesto en las dos ventanas."

Ejemplos de tarjeta:

> **Subir · Ventas | Advantage+ | Ajuares**: $250.000 → $300.000 (+20%)
> Meta te la marca con ROAS 7,2. Es la que más plata agrega de la marca y en plata nueva rinde 4,14x. Se lleva el 31% de la pauta.
> ROAS 21d 5,19x · 14d 5,18x · nROAS 4,14x
> 80% de las compras son de clientes nuevos

> **Bajar · Ventas | Nueva colección | Max conv.**: $250.000 → $175.000 (−30%)
> Pierde contra el breakeven en las dos ventanas. Se baja el máximo, 30%, y debería quedar cerca de 1,58x, todavía debajo del breakeven. Se lleva el 36% de la pauta.
> ROAS 21d 1,42x · 14d 1,60x
> aun recortada, queda debajo del breakeven

> **Pausar · Tráfico IG**: $5.000 → $0
> Sin una sola venta no hay ROAS que arreglar bajando el presupuesto. Pesa poco, el 7% de la pauta, pero es plata que se va igual.
> sin ventas en 21 días

### 2. Cómo compra tu gente

Con `get_journey_funnel` sobre la ventana de 21 días, fase de adquisición, con `milestones: ["view_content", "add_to_cart", "begin_checkout"]`:

- **El cliente promedio:** mediana de horas hasta la compra (`medianHoursToGoal`), y los 3 caminos más comunes de `topConvertingPaths`, de donde sale por qué canal entra más seguido y por cuál cierra. `medianTouches` cuenta todos los recorridos y no solo los que compran: para los toques de los compradores usar `goalAtTouch − 1` de las órdenes.
- **Los que más gastan:** de las órdenes que devuelve la herramienta (hasta 50, ordenadas por monto), usar las de primera compra (`isRepeat: false`), y describirlas (son las de mayor monto de todo el período, así que ya son "los que más gastan"; no compararlas entre sí): cantidad de toques, días hasta la compra (la compra trae solo la fecha) y canal de entrada (el campo del toque es `node`). Los productos vistos, solo si la respuesta los trae.
- **Una historia concreta:** un cliente de los que más gastan, contado con `get_customer_journey`. Las órdenes del embudo no traen identificador: buscar la orden en `list_recent_orders` por fecha y monto, y si no aparece una coincidencia única, saltear esta parte. No mostrar nombre ni mail.
- **Qué significa para el plan:** una o dos frases que conecten con la parte 1. Por ejemplo: si una campaña que se baja es la que abre los recorridos de los clientes que más gastan, decirlo.

Los toques son lo que hizo la gente, sin modelo de atribución: no describirlos como "atribuidos". Si hay muchas órdenes huérfanas (compras sin sesión registrada), decir qué parte de las compras queda sin camino.

### 3. Para sacarle más a Elykia

Solo aparece si:

- **No hay costos cargados** (`costMetricsGated`) **o no hay objetivo, ni calculado ni dado por el usuario**: invitar a cargar los costos en Elykia → Costos. Con costos, el breakeven y el objetivo salen de los márgenes de la tienda en vez de un número que hay que dar de memoria, y el plan separa lo que conviene subir de lo que solo conviene sostener.
- **Hay menos de 21 días de datos:** decir cuántos días lleva Elykia recopilando, y recomendar volver a correr el plan cuando las dos ventanas tengan datos propios.

Tono: una invitación de dos o tres líneas, no un pitch.

### 4. Lo que no pude ver

Va siempre, aunque sea una línea. Qué dato faltó y qué parte del plan queda en duda por eso: campañas sin presupuesto informado, costos incompletos, órdenes sin recorrido, canales sin conectar (`unconnectedChannels`), días de historia.

## Salvaguardas

- No usar el ROAS de la plataforma como número de decisión; solo como contraste.
- No inventar ni estimar el ROAS de la plataforma cuando el conector no lo trae.
- No llamar "ROAS real" al ROAS de Elykia.
- No reportar POAS, margen ni ganancia: los costos solo sirven para fijar el breakeven. Con `costMetricsGated`, no usarlos ni para eso.
- No recortar más del 30% por plan ni pausar una campaña que tiene ventas.
- No escalar búsqueda de marca ni campañas que viven de la recompra.
- No usar el evento `purchase` del navegador como señal de compra.
- No inventar caminos para órdenes de marketplace: no tienen toques en el sitio.
- No usar rangos que terminan hoy.
- No preguntarle al usuario nada que no sea el breakeven y el objetivo.
- No proponer escalones ni cambios para los días siguientes: el plan es lo que conviene hacer hoy.
- No apagar ni editar nada: la skill propone, el usuario decide.
