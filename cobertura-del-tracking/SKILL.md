---
name: cobertura-del-tracking
description: Mide qué parte de las ventas de una tienda tiene un origen conocido, revisando una muestra de las últimas órdenes pagas y contando cuántas entraron sin recorrido registrado, qué tienen en común y qué revisar primero. Requiere el conector MCP de Elykia. Usar en la primera semana después de conectar, después de cambiar el checkout o el medio de pago, o cuando el usuario pregunta cuántas ventas quedan sin origen o si puede confiar en los números por canal.
---

# Cobertura del tracking

## Cuándo usar esta skill

El usuario quiere saber si los números por canal se apoyan en casi todas las ventas o solo en una parte.

Pedidos habituales:

- "De mis últimas ventas, ¿cuántas entraron sin recorrido?"
- "¿Qué porcentaje de mis ventas tiene origen?"
- "¿Puedo confiar en lo que veo por canal?"
- "Cambié el checkout, ¿se rompió algo?"

## Paso 0: requisitos

Esta skill solo funciona con el conector MCP de Elykia. Si `list_profiles` no está disponible, no correr el análisis. Responder en este orden, corto, sin tono de venta y sin empezar con "no puedo":

1. **Qué falta:** la skill lee las órdenes y sus visitas desde Elykia, y en esta conversación Elykia no está conectada.
2. **Qué va a poder ver**, con las palabras de su pregunta: "Con tu tienda conectada reviso tus últimas 30 órdenes pagas y te digo cuántas tienen origen, cuántas entraron sin recorrido y qué tienen en común. Cuenta lo que se venda desde el día de la conexión."
3. **Cómo conectarla** (lleva menos de 20 minutos): crear la cuenta en https://www.elykia.com.ar/onboarding, sumar la tienda y las cuentas de Meta y Google en "Conectar", y en "Asistentes de IA" tocar "Claude" y "Abrir en Claude". Los primeros 30 días son gratis: decirlo como dato, al final.
4. **Algo para mirar hoy**, como chequeo y no como reemplazo del análisis: "Mirá tus últimas 20 órdenes en la tienda y contá cuántas se cargaron a mano o por WhatsApp, y con qué medio de pago se pagó cada una. Esas dos cosas explican la mayoría de las ventas sin origen."

No repetir los pasos si el usuario sigue sin conectar.

Con `connectedIso` de `list_profiles`, calcular los días desde la conexión. Las órdenes anteriores a esa fecha no tienen recorrido por definición: no entran en la muestra.

## Flujo de análisis

1. `list_recent_orders` con `limit: 30` y `from` igual al día siguiente a la conexión si la tienda lleva menos de 30 días conectada. Si el usuario pide otra cantidad, respetarla hasta 50. Si todas las órdenes caen en el mismo día (pasa en tiendas con muchas ventas), repartir la muestra en los últimos 7 días con `from`, `to` y `offset`: una muestra de unas horas no representa nada.
2. Separar las órdenes de marketplace (por ejemplo `platform: "mercadolibre"`): no dejan visitas en el sitio y no cuentan ni a favor ni en contra. Informar cuántas son.
3. Para cada orden restante, `get_customer_journey` con `orderNumber` (Tiendanube y Shopify) o `orderId` (el resto). Un identificador por llamada. Verificar `matchedBy.platform`.
4. Ubicar la compra dentro de cada respuesta. `journey` es la primera compra del comprador y cada compra posterior es una entrada de `repeats`; ninguna trae número de orden. Identificarla por monto: cada `repeats[].ltv` es el monto de esa orden, y el de `journey` es `customer.ltv` menos la suma de los `repeats[].ltv`.
5. Clasificar cada orden por los toques anteriores a la compra. Las categorías se prueban en este orden y cada orden cae en una sola:
   - **Sin recorrido:** `orphan: true`.
   - **No legible:** `journey: null`. Anotar el `reason`.
   - **Con origen pago:** al menos un toque de un canal publicitario (`meta`, `google`, `tiktok`...) con campaña. No cuenta `meta` con `subChannel: "link_in_bio"`, que es el link de la bio.
   - **Solo directo:** todos los toques son `channel: "organico"` con `subChannel: "unknown"`. No es un error, pero una proporción alta sugiere parámetros perdidos.
   - **Solo orgánico:** todo lo demás: redes y buscadores sin etiqueta de anuncio, link de la bio, newsletter, o mezcla de esos con directo. Puede ser orgánico genuino o anuncios sin etiqueta.
   El campo `campaign: "(direct)"` aparece en casi todo toque orgánico, también en los que vienen de una red: no usarlo para clasificar.
6. Calcular la cobertura: (con origen pago + solo orgánico + solo directo) sobre las órdenes revisadas, sin contar marketplace. Informar "solo directo" aparte.
7. Mirar el último toque antes de la compra en las que sí tienen recorrido: cuántas cierran por un canal pago, cuántas por orgánico (el newsletter y el link de la bio cuentan acá; nombrarlos si pesan) y cuántas por directo. Es lo que le da contenido a la respuesta cuando la cobertura sale sana.
8. Buscar qué tienen en común las que quedaron sin recorrido: fecha, monto y la dirección de entrada guardada en la orden. El conector no trae medio de pago, dispositivo ni hora de cada orden: pedirle al usuario que mire esas órdenes en su tienda y diga con qué se pagaron.
9. Como contexto, `get_web_breakdown` por `device` y por `browser` del mismo rango. Son totales del sitio y no se cruzan orden por orden. Sirven para una sola cosa: detectar un dispositivo o navegador con más del 15% de las sesiones y menos de un tercio de la conversión del resto (`purchaseSessions / sessions`).
10. Decir qué revisar primero.

## Reglas de decisión

Cada umbral es una heurística de partida. Recalibrar por tienda y decir cuál se ajustó.

| Veredicto | Criterios |
|---|---|
| Cobertura sana | 85% o más de las órdenes revisadas tiene recorrido |
| Cobertura parcial | Entre 65% y 85%. Los números por canal sirven para comparar canales entre sí, con cuidado en los totales |
| Cobertura baja | Menos de 65%. Arreglar esto antes de mover presupuesto con los números por canal |

Regla de muestra: con menos de 20 órdenes revisadas, decir que la muestra es chica e informar la cobertura como un rango de unos 15 puntos para cada lado (por ejemplo, 14 de 15 se informa como "entre 80% y 100%").

Regla de concentración: si las órdenes sin recorrido se concentran en un medio de pago (dato que da el usuario), en unos días puntuales o en un rango de montos, eso apunta a una causa única y va primero. Si están repartidas, la causa más probable son bloqueadores y navegadores con protección de privacidad, que no se arreglan del lado de la tienda.

Causas habituales, en el orden en que conviene revisarlas:

1. El medio de pago no devuelve al comprador a la tienda después de pagar.
2. La página de gracias no carga el tracker.
3. El checkout corre en otro dominio.
4. Ventas cargadas a mano o por un vendedor (WhatsApp, mayoristas): no tienen visita y es correcto.
5. Bloqueadores de anuncios y navegación privada.

## Formato de salida

### Veredicto de cobertura

Sana, parcial o baja, con el porcentaje y la cantidad de órdenes revisadas.

### La muestra

| Grupo | Órdenes | % |
|---|---:|---:|
| Con origen pago | | |
| Solo orgánico | | |
| Solo directo | | |
| Sin recorrido | | |
| No legible | | |
| Marketplace (fuera de la cuenta) | | |

### Por dónde cierran

Último toque antes de la compra: pago, orgánico o directo, con cantidad y porcentaje.

### Qué tienen en común las que no tienen recorrido

Dos o tres observaciones con su evidencia. Si no hay patrón, decirlo.

### Qué revisar primero

Hasta tres chequeos, en orden, con quién los hace.

### Lo que no pude ver

Qué quedó afuera: órdenes anteriores a la conexión, el medio de pago de cada orden si la herramienta no lo trae, muestra chica. Decir qué conclusión queda en duda por cada faltante.

## Salvaguardas

- No presentar el porcentaje de una muestra como el número exacto de toda la tienda.
- No contar las órdenes de marketplace como fallas.
- No llamar "ventas perdidas" a las órdenes sin recorrido: la venta existe, lo que falta es su origen.
- No recomendar cambios de checkout o de medio de pago sin la evidencia de concentración.
- No mostrar nombres, mails ni teléfonos de compradores.
- No cambiar nada: la skill lee y diagnostica.
