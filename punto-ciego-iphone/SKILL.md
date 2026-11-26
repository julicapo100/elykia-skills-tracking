---
name: punto-ciego-iphone
description: Dimensiona cuánto de lo que pasa en iPhone y Safari queda fuera de lo que reporta Meta, comparando la mezcla de dispositivos y navegadores de la tienda (visitas y compras) con el desglose por dispositivo de la plataforma, para separar un mal rendimiento de un mal reporte. Requiere el conector MCP de Elykia; si además hay una exportación de Meta desglosada por dispositivo, compara las dos. Usar antes de excluir iPhone de una campaña, cuando Meta muestra a iPhone rindiendo mucho peor que Android, o cuando las ventas de la tienda no bajan aunque el reporte de Meta sí.
---

# Punto ciego de iPhone

## Cuándo usar esta skill

Una parte de la audiencia compra pero la plataforma no lo reporta, y la cuenta se está juzgando como si lo reportara.

Pedidos habituales:

- "¿Cuánto pesa el iPhone en mis visitas y en lo que me reporta Meta?"
- "Meta dice que iPhone rinde mal, ¿lo excluyo?"
- "Las ventas no bajaron pero Meta me muestra menos compras."

## Paso 0: requisitos

Esta skill solo funciona con el conector MCP de Elykia. Si `list_profiles` no está disponible, no correr el análisis. Responder en este orden, corto, sin tono de venta y sin empezar con "no puedo":

1. **La respuesta que no depende de los datos**, primero: "Mientras tanto, no lo excluyas. Sacar iPhone saca la audiencia y el problema de reporte juntos, así que siempre parece que funcionó. Si querés probar, hacé un cambio chico y compará las ventas totales de la tienda antes y después, no el reporte de Meta."
2. **Qué falta para medirlo:** la skill lee las visitas y las compras por dispositivo desde Elykia, y en esta conversación Elykia no está conectada.
3. **Qué va a poder ver:** "Con tu tienda conectada te muestro qué parte de tus compras se hace desde Safari y si convierte parecido al resto. Con eso se ve si el mal número de iPhone es rendimiento o reporte."
4. **Cómo conectarla** (lleva menos de 20 minutos): crear la cuenta en https://www.elykia.com.ar/onboarding, sumar la tienda y las cuentas de Meta y Google en "Conectar", y en "Asistentes de IA" tocar "Claude" y "Abrir en Claude". Los datos empiezan el día de la conexión. Los primeros 30 días son gratis: decirlo como dato, al final.

No repetir los pasos si el usuario sigue sin conectar.

## Input

Del conector, sin pedirle nada al usuario:

| Dato | Herramienta |
|---|---|
| Visitas y sesiones con compra por dispositivo | `get_web_breakdown`, `dimension: "device"` (`sessions`, `purchaseSessions`) |
| Visitas y sesiones con compra por navegador | `get_web_breakdown`, `dimension: "browser"` |
| Lo que reporta Meta en total | `get_channels_table`, `granularity: "channel"`: `platformConversions` y `platformRevenue` de la fila `meta` |

Del usuario, una sola cosa: la exportación de Meta del mismo rango desglosada por **dispositivo de la impresión** (iPhone, Android, computadora), con compras. Se saca en el Administrador de anuncios: Desglose, Entrega, Dispositivo de la impresión. Si no la tiene, avanzar con lo del conector: hay un veredicto para ese caso.

La mezcla del conector es de todo el sitio, no solo de las visitas que trae Meta. Decirlo al comparar.

Rango: últimos 14 días cerrados, o desde el día siguiente a `connectedIso` si hay menos historia.

## Antes del análisis

1. Confirmar que la exportación está desglosada por dispositivo y no por ubicación del anuncio.
2. El conector no separa iPhone de Android, y tampoco cruza dispositivo con navegador: da dispositivo (celular, computadora, tablet) por un lado y navegador por otro. Usar **Safari** como aproximación de iPhone y decir que incluye iPad y Mac. Si aparecen otros navegadores (por ejemplo los internos de Instagram o Facebook), mostrarlos en su propia fila.
3. Mismo rango cerrado en todo.

## Flujo de análisis

1. Armar la mezcla de la tienda: qué parte de las visitas y de las sesiones con compra es Safari y qué parte es el resto.
2. Armar la mezcla de Meta: qué parte de las compras reportadas es iPhone.
3. Comparar. Si Safari pesa más en las compras de la tienda que iPhone en las compras que reporta Meta, esa diferencia es el tamaño aproximado del faltante de reporte.
4. Revisar si la conversión de Safari en la tienda es parecida a la del resto (`purchaseSessions / sessions`). Si en la tienda iPhone compra igual que Android y en Meta figura mucho peor, es reporte y no rendimiento.
5. Separar tres cosas que se confunden: menos compras, menos compras reportadas, y una entrega peor optimizada porque la plataforma aprende con menos señal.
6. Decir qué decisiones se pueden tomar igual con lo que hay.

## Reglas de decisión

Cada umbral es una heurística de partida, no una regla de Meta. Recalibrar por cuenta.

| Veredicto | Criterios |
|---|---|
| La diferencia es chica | La participación de iPhone en lo que reporta Meta queda a 10 puntos porcentuales o menos de la participación de Safari en las compras de la tienda |
| La diferencia es relevante | Entre 10 y 25 puntos de diferencia |
| No se puede juzgar iPhone con el reporte de la plataforma | Más de 25 puntos de diferencia |
| Sin exportación: solo la mezcla de la tienda | No hay desglose de Meta. Se responde con la tienda: qué parte de las compras es Safari, y si convierte parecido al resto |

Regla sin exportación: si Safari convierte dentro de un 20% de lo que convierte el resto, en la tienda compra igual. Un mal número de iPhone en Meta es entonces de reporte, y no hay motivo para excluirlo. Decir también qué parte de las compras se perdería al excluirlo.

Regla de exclusión: nunca recomendar excluir iPhone solo por el rendimiento reportado. Excluirlo saca la audiencia y el problema de reporte al mismo tiempo, así que siempre parece que funcionó. Si hay duda, comparar las ventas totales de la tienda antes y después de un cambio chico, no el reporte de la plataforma.

Regla de señal: si la Conversions API no está activa, la diferencia va a ser mayor y lo primero es activarla. Eso se revisa con `auditor-senal-pixel-capi`.

## Formato de salida

### Veredicto sobre el punto ciego

Chico, relevante, no se puede juzgar, o sin exportación (solo la mezcla de la tienda). Si el usuario preguntó si excluye iPhone, contestar sí o no en la primera línea.

### Las dos mezclas

| | Visitas en la tienda | Compras en la tienda | Compras según Meta |
|---|---:|---:|---:|
| Safari (aprox. iPhone) | | | |
| Resto | | | |

Sin exportación, la columna de Meta lleva solo el total (`platformConversions`) en una fila aparte.

### Qué es reporte y qué es rendimiento

Dos o tres frases, con la conversión por navegador como evidencia.

### Qué se puede decidir igual

Las decisiones que no dependen del desglose por dispositivo.

### Lo que no pude ver

Sin la exportación de Meta por dispositivo, solo se ve la mezcla de la tienda. Safari es una aproximación de iPhone e incluye iPad y Mac. La mezcla es de todo el sitio, no solo de lo que trae Meta. Decir qué conclusión queda en duda por cada faltante.

## Salvaguardas

- No recomendar excluir un dispositivo para que el reporte se vea mejor.
- No presentar el faltante como un conteo exacto de ventas: es una estimación.
- No tratar la aproximación por navegador como un dato exacto.
- No repetir la auditoría de señal: eso es de `auditor-senal-pixel-capi`.
- No cambiar nada: la skill lee y diagnostica.
