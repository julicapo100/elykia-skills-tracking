# Skills de Claude para tracking, con Elykia

Diez skills de Claude para revisar si lo que medís de tu publicidad es confiable. Solo leen y diagnostican: no cambian campañas, etiquetas ni nada de tu tienda. Cada una termina con "Lo que no pude ver": qué dato faltó y qué conclusión queda en duda por eso.

## Las skills

| # | Skill | Carpeta | Qué responde | Qué lee |
|---|---|---|---|---|
| 1 | Auditor de señal de Pixel y API de conversiones | `auditor-senal-pixel-capi` | ¿Meta aprende de compras bien enviadas? | Tus capturas del Administrador de eventos y las órdenes de tu tienda |
| 2 | Chequeo de UTMs e identificadores de clic | `chequeo-utms-click-ids` | ¿Mis anuncios llegan etiquetados? | Las visitas por fuente y las ventas por campaña (también acepta una exportación) |
| 3 | Prueba de compra | `prueba-de-compra` | ¿Llegó mi compra de prueba con su recorrido? | La orden y sus visitas |
| 4 | Cobertura del tracking | `cobertura-del-tracking` | ¿Qué parte de mis ventas tiene origen? | Tus últimas órdenes y su recorrido |
| 5 | Clics que no llegan | `clics-que-no-llegan` | ¿Pago clics que no se vuelven visitas? | Clics por campaña y visitas por fuente |
| 6 | Punto ciego de iPhone | `punto-ciego-iphone` | ¿Cuánto de iPhone queda fuera del reporte? | Visitas y compras por dispositivo y navegador |
| 7 | Lo que dice la plataforma y lo que trackea Elykia | `plataforma-vs-elykia` | ¿Cuánto me puedo apoyar en el ROAS de la plataforma? | Ventas por canal y campaña, según la plataforma y según Elykia |
| 8 | Ventana de atribución | `ventana-de-atribucion` | ¿Mido con el plazo correcto? | El tiempo y las visitas hasta la compra |
| 9 | Lectura semanal de señal | `lectura-semanal-de-senal` | ¿Qué cambió esta semana y puedo confiar en lo que veo? | Totales, canales, campañas y cambios de la semana |
| 10 | Recorrido del cliente y plan de escalado | `estratega-escalado-elykia` | ¿Qué campañas subo, bajo o pauso hoy? | Campañas, costos y recorridos |

Las skills leen todo esto solas una vez que conectás tu tienda a Claude (abajo está cómo).

## Cuándo sirve cada una

- **Primer día:** 1, 2 y 3.
- **Primera semana:** 4, 5 y 6.
- **Desde la segunda semana:** 7, 8, 9 y 10.

Los datos de Elykia arrancan el día en que conectás tu tienda.

## Conectar Elykia a Claude

Lleva menos de 20 minutos y es gratis por 30 días.

1. Creá tu cuenta en [elykia.com.ar](https://www.elykia.com.ar/onboarding).
2. En **Conectar**, sumá tu tienda y tus cuentas de Meta y Google.
3. En **Asistentes de IA**, tocá **Claude** y después **Abrir en Claude**.
4. En la ficha de Elykia del directorio de Claude, tocá **Conectar** y confirmá.

Para probar: "¿Cuál fue mi última venta y de dónde vino?".

## Instalar las skills

**Claude (web y app).** Cada carpeta es una skill. Comprimí la carpeta que quieras usar en un archivo .zip y subila desde la sección de skills de Claude.

**Claude Code.** Copiá las carpetas a tu carpeta de skills:

```bash
mkdir -p ~/.claude/skills
cp -r auditor-senal-pixel-capi chequeo-utms-click-ids prueba-de-compra \
      cobertura-del-tracking clics-que-no-llegan punto-ciego-iphone \
      plataforma-vs-elykia ventana-de-atribucion lectura-semanal-de-senal \
      estratega-escalado-elykia ~/.claude/skills/
```

**Sin skills.** Abrí el `SKILL.md`, pegá el texto al empezar el chat y hacé tu pedido.

## Qué no hacen

- No editan etiquetas, eventos ni conversiones.
- No pausan campañas ni cambian presupuestos.
- No completan con suposiciones lo que no pudieron ver.

## Créditos

El formato de las skills (cuándo usarla, datos, flujo, reglas de decisión, formato de salida, salvaguardas) toma ideas de [gtm-tracking-claude-skills](https://github.com/mardab96/gtm-tracking-claude-skills) de Marek Dąbrowski / AdLume, publicado con licencia MIT. El contenido de estas skills es propio.
