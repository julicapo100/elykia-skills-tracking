---
name: clics-que-no-llegan
description: Compara los clics que cobra una plataforma publicitaria con las visitas que llegan a la tienda desde esa plataforma, y separa si la diferencia es de carga de la página (la persona se va antes de que cargue) o de medición (la visita llega pero no se registra o pierde su etiqueta). Requiere el conector MCP de Elykia. Usar cuando la plataforma reporta muchos más clics que visitas, cuando el costo por clic es bueno y las visitas no aparecen, o antes de culpar al anuncio por una campaña que no vende.
---

# Clics que no llegan

## Cuándo usar esta skill

La plataforma dice que la gente hizo clic y la tienda no la ve llegar.

Pedidos habituales:

- "Meta dice 4.000 clics esta semana. ¿Cuántos llegaron?"
- "Pago clics y no veo visitas."
- "¿El problema es mi página o mi tracking?"

## Paso 0: requisitos

Esta skill solo funciona con el conector MCP de Elykia. Si `list_profiles` no está disponible, no correr el análisis. Responder en este orden, corto, sin tono de venta y sin empezar con "no puedo":

1. **Qué falta:** la skill lee las visitas de la tienda desde Elykia, y en esta conversación Elykia no está conectada.
2. **Qué va a poder ver**, con las palabras de su pregunta: "Con tu tienda conectada pongo los clics que te cobra Meta al lado de las visitas que llegaron a la tienda desde Meta, y te digo si se perdieron en el camino o entraron sin etiqueta."
3. **Cómo conectarla** (lleva menos de 20 minutos): crear la cuenta en https://www.elykia.com.ar/onboarding, sumar la tienda y las cuentas de Meta y Google en "Conectar", y en "Asistentes de IA" tocar "Claude" y "Abrir en Claude". Los datos empiezan el día de la conexión. Los primeros 30 días son gratis: decirlo como dato, al final.
4. **Algo para mirar hoy**, como chequeo y no como reemplazo del análisis: "En el Administrador de anuncios sumá las columnas 'Clics en el enlace' y 'Visitas a la página de destino'. Si las visitas son menos del 70% de los clics, el problema es de carga. Abrí un anuncio en el celular y contá cuánto tarda."

No repetir los pasos si el usuario sigue sin conectar.

## Datos

Rango: los últimos 7 días cerrados (`from` y `to` explícitos, `to` = ayer), o desde el día siguiente a `connectedIso` si hay menos historia.

| Dato | Herramienta |
|---|---|
| Clics del canal y de cada campaña | `get_channels_table`, `granularity: "channel"` y después `"campaign"`. Campo `clicks`. `outboundClicks` (clics hacia afuera) y `landingPageViews` (visitas a la página de destino según la plataforma) muchas veces vienen en `null`: usarlos solo si traen valor |
| Visitas que llegaron desde ese canal | `get_web_breakdown`, `dimension: "source"`. Cada fila es `fuente / medio`. La fila paga se reconoce por el medio (`cpc`, `paid`); Meta suele llegar como `ig` o `fb`. La fila de referencia de la misma red (`www.instagram.com / referral`) va aparte |
| Visitas totales del sitio | `get_web_performance` |
| Páginas de entrada | `get_web_breakdown`, `dimension: "landing"`. Es de todo el sitio, no se puede filtrar por fuente |

El conector no da sesiones por campaña. Por campaña solo hay clics.

## Antes del análisis

1. Elegir el número más comparable. `clicks` incluye a veces clics que no van a la tienda (al perfil, a "ver más", reacciones). Si la respuesta trae `landingPageViews` u `outboundClicks`, usarlos. Si solo trae `clicks`, decir que la diferencia está exagerada por diseño.
2. Mismo rango cerrado en todas las llamadas.
3. Si las visitas de la red entran repartidas entre una fila paga y una de referencia, mostrar las dos: es un problema de etiqueta, y sigue en `chequeo-utms-click-ids`.

## Flujo de análisis

1. Armar la escalera: clics, visitas a la página de destino según la plataforma (si viene), sesiones registradas desde esa fuente, sesiones totales.
2. Calcular dos proporciones por separado: visitas a la página sobre clics, y sesiones sobre visitas a la página.
3. La primera habla de carga: velocidad, peso de la página, navegador interno de la app.
4. La segunda habla de medición: parámetros que se pierden, redirecciones, cambios de dominio, bloqueadores.
5. Sumar la fila de referencia de la misma red. Si los clics "aparecen" al sumarla, no se perdieron: llegaron sin etiqueta. Eso es un problema de UTMs y sigue en `chequeo-utms-click-ids`.
6. Ver a dónde manda cada campaña. El conector no trae el link de destino: listar las campañas por clics y pedirle al usuario el link de las dos o tres primeras. Comparar con las páginas de entrada con más sesiones. Si la campaña con más clics apunta a una página que casi no figura como entrada, el problema está en ese link. Si el usuario no da los links, saltear la comparación y anotarlo.
7. Decir cuál de los problemas es más grande y qué se arregla primero.

## Reglas de decisión

Cada umbral es una heurística de partida, no una regla de la plataforma. Recalibrar por cuenta.

| Veredicto | Criterios |
|---|---|
| Diferencia normal | Visitas a la página en 80% o más de los clics, y sesiones en 70% o más de las visitas a la página |
| Primero, carga | Visitas a la página por debajo del 70% de los clics, sin importar la segunda proporción |
| Primero, medición | Visitas a la página en 80% o más de los clics, pero sesiones por debajo del 50% de las visitas a la página |

Cuando solo hay `clicks` (es lo más común), comparar clics contra sesiones pagas de esa red con una sola proporción:

| Veredicto | Sesiones pagas sobre clics |
|---|---|
| Los clics llegan | 70% o más |
| Zona gris | Entre 40% y 70%. Sumar la fila de referencia: si con ella pasa de 70%, los clics llegan pero sin etiqueta; si no, es un problema a investigar |
| Hay un problema a investigar | Menos de 40% |

En este modo no se puede separar carga de medición sin abrir el link: decirlo, y pedirle al usuario que abra un anuncio en el celular y cuente cuánto tarda.

Regla de redirección: si el link de destino redirige y el parámetro no sobrevive hasta la dirección final, detenerse y arreglar eso primero.

Regla de alcance: esta skill termina cuando el visitante llega. Visitas sanas sin ventas es un problema de página u oferta, y queda afuera.

## Formato de salida

### Veredicto

Con las dos proporciones: normal, primero carga, o primero medición. Con una sola: los clics llegan, zona gris, o hay un problema a investigar.

### La escalera

| Paso | Cantidad | % del paso anterior |
|---|---:|---:|

Las sesiones totales del sitio van abajo, como referencia y sin porcentaje: no son un escalón.

### Dónde se concentra

| Campaña | Clics | % de los clics | Página de destino (si el usuario la dio) |
|---|---:|---:|---|

Y al lado, las páginas de entrada con más sesiones.

### Orden de arreglos

Qué arreglar primero, y qué va a seguir sin poder leerse hasta que se arregle.

### Lo que no pude ver

Qué número faltó (por ejemplo, las visitas a la página según la plataforma) y qué proporción queda ilegible por eso.

## Salvaguardas

- No comparar clics totales con sesiones y llamar pérdida a toda la diferencia.
- No culpar al anuncio por una diferencia que está entre el clic y la carga.
- No recomendar cambios de tracking sin que alguien abra el link de destino.
- No opinar sobre la conversión de la página.
- No cambiar nada: la skill lee y diagnostica.
