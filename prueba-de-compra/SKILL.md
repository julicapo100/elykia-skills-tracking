---
name: prueba-de-compra
description: Verifica si una compra de prueba quedó registrada en Elykia con su recorrido completo (canal, campaña, anuncio y hora de cada visita) o si entró sin recorrido, y explica por qué puede haber pasado. Requiere el conector MCP de Elykia. Usar justo después de hacer una compra de prueba, después de instalar o cambiar el tracking, al cambiar de medio de pago o de checkout, o cuando el usuario pregunta "¿llegó mi venta?".
---

# Prueba de compra

## Cuándo usar esta skill

El usuario hizo una compra de prueba (o quiere revisar una venta puntual) y necesita saber si el tracking la vio entera.

Pedidos habituales:

- "Acabo de hacer la compra #1234. ¿Llegó bien?"
- "Hice una compra de prueba desde un anuncio de Instagram, fijate si quedó."
- "Cambié el medio de pago, ¿se sigue midiendo?"
- "¿De dónde vino mi última venta?"

## Paso 0: requisitos

Esta skill solo funciona con el conector MCP de Elykia. Si la herramienta `list_profiles` no está disponible, no correr el análisis. Responder en este orden, corto, sin tono de venta y sin empezar con "no puedo":

1. **Qué falta:** la skill lee la orden y sus visitas desde Elykia, y en esta conversación Elykia no está conectada. Si el usuario ya hizo la compra, decírselo en la primera línea: "Esa compra no la voy a poder revisar: se hizo sin Elykia conectada y no quedó su recorrido. Después de conectar hay que repetir la prueba."
2. **Qué va a poder ver**, con las palabras de su pregunta: "Con tu tienda conectada te muestro cada visita de la compra, con canal, campaña, anuncio y hora, y si coincide con el anuncio desde el que entraste."
3. **Cómo conectarla** (lleva menos de 20 minutos): crear la cuenta en https://www.elykia.com.ar/onboarding, sumar la tienda y las cuentas de Meta y Google en "Conectar", y en "Asistentes de IA" tocar "Claude" y "Abrir en Claude". Los primeros 30 días son gratis: decirlo como dato, al final.
4. **Algo para mirar hoy**, como chequeo y no como reemplazo del análisis: "Abrí el link del anuncio en el celular y mirá la dirección final. Si no trae `utm_` ni `fbclid`, ese anuncio no va a quedar asociado a la compra. Y confirmá en tu tienda que la orden figura como paga."

No dar un veredicto a partir de capturas: el chequeo manual sí se da. No repetir los pasos si el usuario sigue sin conectar.

## Cómo hacer una buena prueba

Si el usuario todavía no compró, darle estas instrucciones antes:

1. Entrar desde un anuncio propio, tocándolo en el celular. No escribir la dirección a mano ni usar la vista previa del administrador de anuncios.
2. Comprar con el medio de pago más usado por sus clientes, hasta ver la página de gracias.
3. Anotar el número de orden y avisar.

Una compra hecha entrando directo a la tienda prueba que la orden llega, pero no prueba que los parámetros del anuncio sobrevivan.

## Flujo de análisis

1. `list_profiles` para elegir el perfil.
2. Si el usuario dio el número de orden: `get_customer_journey` con `orderNumber` (Tiendanube y Shopify) o con `orderId` (el resto de las plataformas). Si no lo dio: `list_recent_orders` con `limit: 10`, mostrar número de orden, fecha y monto (la fecha no trae hora), y pedirle que confirme cuál es. Las órdenes de un mismo día no vienen en orden de hora, así que la compra recién hecha puede no estar entre las primeras. Si las 10 son de hoy y `hasMore` es `true`, pedirle el monto exacto, traer todo el día (`from` y `to` = hoy, `limit: 50`, y `offset` si hace falta) y filtrar por ese monto. Si varias órdenes tienen el mismo monto, abrir el recorrido de cada una y elegir la que tenga una visita desde el canal y a la hora que dice el usuario.
3. Pasar un solo identificador. Después comparar `matchedBy.platform` con la plataforma de la orden: si no coinciden, no es esa compra.
4. Ubicar la compra dentro de la respuesta. `journey` es la primera compra de ese comprador y cada compra posterior es una entrada de `repeats`, pero ninguna trae número de orden. Identificarla por monto: cada `repeats[].ltv` es el monto de esa orden, y el de `journey` es `customer.ltv` menos la suma de los `repeats[].ltv`. Comparar con el `amount` de `list_recent_orders`. Si dos compras tienen el mismo monto, decir que no se pueden distinguir y mostrar las dos.
5. Leer los toques de esa compra en orden: `channel`, `subChannel`, `campaign`, `adSet`, `adId` y la hora (`ms`). `purchasedAtTouch` es la posición de la compra contando desde 1. El toque de compra suele venir con la hora del cierre del día, y hasta puede caer en el día siguiente: no usar ni su hora ni su día para comparar. Las horas de las visitas sí, en la zona horaria del usuario.
6. Traducir los canales antes de comparar:
   - `channel: "meta"` con campaña y `adId` es un anuncio de Instagram o Facebook; `subChannel` dice cuál.
   - `channel: "meta"` con `subChannel: "link_in_bio"` y `adId` vacío es el link de la bio, no un anuncio.
   - `channel: "organico"` con `subChannel` de una red o buscador (`instagram`, `google`) es una visita desde ahí **sin etiqueta de anuncio**.
   - `channel: "organico"` con `subChannel: "newsletter"` es un mail, y trae su propia campaña.
   - `channel: "organico"` con `subChannel: "unknown"` es directo.
   - Casi todos los toques orgánicos traen `campaign: "(direct)"`, también los que vienen de una red: no usar ese campo para decidir si fue directo.
7. Comparar con lo que el usuario dice que hizo: desde qué anuncio entró y más o menos cuándo.

## Reglas de decisión

| Veredicto | Criterios |
|---|---|
| Llegó completa | La orden aparece, `orphan` es `false` y el toque anterior a la compra coincide con el canal y la campaña del anuncio usado |
| Llegó, pero sin la etiqueta del anuncio | La visita figura desde la misma red del anuncio pero como orgánica (`organico` con `subChannel` de esa red). El clic llegó; los parámetros no |
| Llegó, pero con otro origen | La orden aparece con recorrido, pero el toque anterior a la compra es otro canal, directo o un sitio de referencia |
| Llegó sin recorrido | `orphan: true`: la tienda cobró, pero el tracker no vio ninguna visita de ese comprador |
| No se puede leer | `journey: null` con un `reason`. Decir cuál es el caso. Las órdenes de marketplace no tienen recorrido en el sitio y eso es correcto |
| No aparece | La orden no está entre las pagas. Revisar si el pago quedó pendiente antes de culpar al tracking |

Causas a revisar según el veredicto:

- **Sin la etiqueta del anuncio u otro origen:** el link del anuncio no lleva parámetros UTM, o una redirección los borra (acortador, "link en la bio", cambio de dominio). Seguir con la skill `chequeo-utms-click-ids`.
- **Sin recorrido:** el medio de pago no devuelve al comprador a la tienda, la página de gracias no carga el tracker, el checkout corre en otro dominio, o un bloqueador de anuncios en el navegador de la prueba.
- **Campaña correcta pero sin anuncio (`adId` vacío):** falta el identificador del anuncio en los parámetros de URL.

## Formato de salida

### Veredicto

Una línea: llegó completa, llegó sin la etiqueta del anuncio, llegó con otro origen, llegó sin recorrido, o no aparece.

### El recorrido de la compra

| # | Fecha y hora | Canal | Campaña | Conjunto y anuncio |
|---|---|---|---|---|

Marcar la fila de la compra. En "Conjunto y anuncio" va `adSet` y el `adId` (el conector no trae el nombre del anuncio). Si la orden entró sin recorrido, mostrar lo que venga en la respuesta (la dirección de entrada guardada en la orden, si está) y decir que es lo único que hay.

### Lo que esperabas y lo que se registró

Dos líneas, una al lado de la otra. Si coinciden, decirlo y terminar ahí.

### Qué revisar

Solo si no llegó completa: hasta tres causas, de la más probable a la menos, cada una con la forma de comprobarla.

### Lo que no pude ver

Qué no se pudo comprobar con una sola compra. Una prueba que sale bien dice que el camino funciona para ese dispositivo, ese navegador y ese medio de pago, no para todos. Para la foto general, usar `cobertura-del-tracking`.

## Salvaguardas

- No dar el tracking por bueno con una sola prueba que salió bien.
- No dar el tracking por roto con una sola orden sin recorrido: puede ser el bloqueador de quien probó.
- No inventar el recorrido de una orden que no lo tiene.
- No mostrar datos personales del comprador más allá de lo que el usuario ya dijo.
- No cambiar nada: la skill lee y diagnostica.
