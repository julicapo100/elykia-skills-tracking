---
name: ventana-de-atribucion
description: Revisa si el plazo con el que se mide la publicidad coincide con lo que tardan los clientes en comprar, usando el tiempo y la cantidad de visitas hasta la compra que trackea Elykia, y muestra cómo cambia el crédito de cada canal según la forma de repartirlo (primer clic, último clic, lineal y otros). Requiere el conector MCP de Elykia. Usar antes de cambiar la ventana de atribución en Meta o Google, cuando un canal parece no vender pero aparece en muchos recorridos, o al juzgar una campaña que lleva pocos días.
---

# Ventana de atribución

## Cuándo usar esta skill

El usuario quiere saber si está juzgando sus campañas con el plazo correcto.

Pedidos habituales:

- "¿Cuánto tardan mis clientes en comprar desde la primera visita?"
- "¿Qué ventana de atribución me conviene?"
- "Esta campaña lleva 5 días y no vendió, ¿la apago?"
- "¿Cuánto cambia cada canal si miro primer clic en vez de último?"

## Paso 0: requisitos

Esta skill solo funciona con el conector MCP de Elykia. Si `list_profiles` no está disponible, no correr el análisis. Responder en este orden, corto, sin tono de venta y sin empezar con "no puedo":

1. **Qué falta:** el tiempo hasta la compra sale del recorrido de cada cliente, que la skill lee desde Elykia, y en esta conversación Elykia no está conectada.
2. **Qué va a poder ver**, con las palabras de su pregunta: "Con tu tienda conectada te digo cuántos días y cuántas visitas pasan hasta la compra, y qué parte de las compras cae dentro de tu ventana. Los recorridos largos recién se ven a las tres semanas de conectar."
3. **Cómo conectarla** (lleva menos de 20 minutos): crear la cuenta en https://www.elykia.com.ar/onboarding, sumar la tienda y las cuentas de Meta y Google en "Conectar", y en "Asistentes de IA" tocar "Claude" y "Abrir en Claude". Los primeros 30 días son gratis: decirlo como dato, al final.
4. **Algo para mirar hoy**, como chequeo y no como reemplazo del análisis: "Fijate qué ventana tenés configurada en Meta (en el conjunto de anuncios, 'Atribución'). Y hasta tener el dato, no juzgues una campaña nueva con menos de 7 días."

No repetir los pasos si el usuario sigue sin conectar.

Con `connectedIso`, calcular los días desde la conexión. El recorrido solo existe desde ese día: con menos de 21 días, los recorridos largos todavía no se pueden ver y el tiempo hasta la compra sale más corto de lo que es. Decirlo arriba de todo.

## Datos

Rango: últimos 30 días cerrados (`from` y `to` explícitos, `to` = ayer), o desde el día siguiente a la conexión.

| Dato | Herramienta |
|---|---|
| Tiempo hasta la compra | `get_journey_funnel`. En la fase `firstPurchase`: `medianHoursToGoal`, `avgHoursToGoal`, `converters`, `conversionRate`. Son de todos los compradores: es el dato principal |
| Visitas hasta la compra | `medianTouches` y `avgTouches` cuentan **todos** los recorridos, también los que no compran, así que dan cerca de 1. Para los que compran, usar `goalAtTouch − 1` de las órdenes |
| Muestra de órdenes | La misma respuesta: hasta 50 órdenes con sus toques. Son las de **mayor monto** de `ordersTotal`, no una muestra al azar. Cada toque trae `node` (el canal) y `at` |
| Crédito por modelo | `get_attribution_breakdown`: devuelve `shares`, la parte del crédito de cada canal pago bajo cada modelo. Son fracciones que suman 1 entre los canales pagos; no trae orgánico ni montos |
| Ventana configurada en la plataforma | `attributionSetting` de `get_channels_table`, si viene. Si no, preguntarle al usuario qué ventana usa en Meta |

Los toques y las horas son lo que hizo la gente, sin modelo aplicado: no describirlos como "atribuidos".

## Flujo de análisis

1. Leer la mediana y el promedio de horas hasta la compra. Si el promedio es mayor que la mediana en un 50% o más, hay una cola de clientes que tardan mucho: decirlo, porque esos son los que una ventana corta deja afuera.
2. Con las órdenes de la muestra, usar solo las de primera compra (`isRepeat: false`) y calcular para cada una los días entre el primer toque y la compra (`goalAtTouch`). La compra trae solo la fecha, así que se cuenta en días calendario, no en horas. Armar la distribución: qué parte compra el mismo día, en 1 a 7 días, en 8 a 28 días, y después. Presentarla como muestra de las órdenes más grandes, con cuántas son.
3. Medir también lo que compara de verdad la ventana de la plataforma: los días entre el **último toque de ese canal** y la compra. La ventana de 7 días de clic de Meta corre desde el último clic en un anuncio de Meta, no desde la primera visita. Medir solo desde la primera visita exagera lo que queda afuera. No contar como anuncio los toques con `campaign: "Link in bio"`.
4. Comparar las dos distribuciones con la ventana configurada. El veredicto se decide con la segunda (desde el último toque del canal); la primera se muestra como contexto.
5. Mirar la cantidad de toques de los que compran (`goalAtTouch − 1`). Con mediana de 1, casi todo es compra directa y el modelo importa poco. Con mediana de 2 o más, el reparto del crédito cambia la lectura.
6. Con los `shares` de `get_attribution_breakdown`, calcular para cada canal la razón entre su parte en primer clic y su parte en último clic. Un canal que pesa más en primer clic abre recorridos que otro canal cierra: juzgarlo solo por último clic lleva a apagarlo.
7. Decir con cuántos días de datos conviene juzgar una campaña nueva, según el tiempo que tardan en comprar.

## Reglas de decisión

Cada umbral es una heurística de partida. Recalibrar por tienda.

| Veredicto | Criterios |
|---|---|
| La ventana alcanza | 85% o más de las compras ocurre dentro de la ventana configurada |
| La ventana deja compras afuera | Entre 60% y 85% dentro de la ventana |
| La ventana no sirve para este negocio | Menos del 60% dentro de la ventana |

Regla de paciencia: no juzgar una campaña nueva antes de que pase el tiempo en el que compra el 75% de los clientes de la muestra.

Roles, según la razón entre la parte del canal en primer clic y en último clic:

| Rol | Razón primer clic / último clic |
|---|---|
| Abre | 1,2 o más |
| Acompaña | Más de 0,8 y menos de 1,2 |
| Cierra | 0,8 o menos |

Si un canal abre con razón de 1,5 o más, avisar que cortarlo puede bajar las ventas de los canales que cierran.

Regla de vistas: una ventana que cuenta vistas (alguien vio el anuncio y no hizo clic) no se compara con nada de lo que hay acá. Mencionarla y seguir con clics.

## Formato de salida

### Veredicto sobre la ventana

Alcanza, deja compras afuera, o no sirve para este negocio.

### Cuánto tardan en comprar

| Plazo desde la primera visita | % de las compras |
|---|---:|
| El mismo día | |
| 1 a 7 días | |
| 8 a 28 días | |
| Más de 28 días | |

Mediana de horas y de visitas hasta la compra.

### Cómo se mueve el crédito

| Canal | Primer clic | Lineal | Último clic | Rol |
|---|---:|---:|---:|---|

En porcentaje del crédito entre los canales pagos. Rol: abre, acompaña o cierra.

### Qué hacer con esto

Con cuántos días juzgar una campaña nueva, y qué canal no conviene leer por último clic.

### Lo que no pude ver

Recorridos más largos que la historia disponible, visitas en otro dispositivo, compras sin recorrido, la ventana configurada si no vino. Decir qué conclusión queda en duda por cada uno.

## Salvaguardas

- No recomendar una ventana más larga solo porque hace ver mejores los números.
- No describir los toques como ventas atribuidas.
- No sacar conclusiones de recorridos largos con menos de 21 días de datos.
- No cambiar la configuración de ninguna plataforma: la skill dice qué mirar, el usuario decide.
