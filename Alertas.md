# Alertas

Las dos reglas están en `prometheus/alertas.yml` y **no las modifiqué ni las desactivé**:

| Regla | Condición | `for` | Severidad |
|---|---|---|---|
| `TasaDeErroresAlta` | más del 5 % de las peticiones de un servicio terminan en 5xx | 30 s | crítica |
| `LatenciaP95Alta` | el p95 de la latencia de un servicio supera 500 ms | 30 s | advertencia |

El estado cambia así: **Inactive** (la condición no se cumple) → **Pending** (se cumple, pero todavía no pasó el tiempo de `for`) → **Firing** (se cumplió durante todo el `for`).

## `TasaDeErroresAlta`: errores en inventario

Con k6 generando tráfico, activé el 30 % de errores con `POST /api/fallas?tasaError=0.3`.

**1. Inactive:** antes de provocar nada, las dos reglas están en reposo.

![Las dos alertas en Inactive](img/09.png)

**2. Pending:** a los pocos segundos de activar los errores, la regla pasa a *Pending* para `inventario`, con un valor de 7,2 % (por encima del umbral del 5 %).

![TasaDeErroresAlta en Pending](img/10.png)

**3. Firing:** tras 30 segundos más en esa condición, pasa a *Firing*, con una instancia por servicio: `pedidos` en 17,1 % e `inventario` en 26,2 %.

![TasaDeErroresAlta en Firing](img/11.png)

**Panel del dashboard en el mismo intervalo:** la **Tasa de errores 5xx** cruza la línea roja del 5 % hacia las 19:53 y sube hasta ≈ 30 % en inventario y ≈ 23 % en pedidos. Es la misma señal que ve la alerta.

![Panel Tasa de errores 5xx superando el umbral](img/12.png)

## `LatenciaP95Alta`: latencia en inventario

Luego cambié los errores por latencia con `POST /api/fallas?latenciaMs=800`. Cada llamada a `/api/fallas` reemplaza toda la configuración, así que los errores volvieron a 0.

**Firing:** la regla se dispara para `inventario` (p95 ≈ 0,799 s) y para `pedidos` (≈ 0,796 s), ambos por encima de 0,5 s.

![LatenciaP95Alta en Firing](img/17.png)

> En esta captura `TasaDeErroresAlta` todavía aparece en Firing: acababa de apagar los errores y la ventana de 1 minuto de la consulta aún no los había "olvidado".

**Panel del dashboard:** el **p95** salta de unos pocos milisegundos a ≈ 800 ms hacia las 20:04 y cruza la línea roja de 500 ms.

![Panel Latencia p95 superando el umbral](img/18.png)

Pedidos también sube a ≈ 800 ms aunque el problema es de inventario, porque pedidos espera la respuesta de inventario. Las métricas muestran *que* hay lentitud en ambos; la traza ([Trazas](Trazas)) muestra *dónde* se origina.

## Vuelta a la normalidad

Con `DELETE /api/fallas` se quitaron la latencia y los errores. Después de uno o dos minutos (la ventana `[1m]` tarda en olvidar los datos anteriores), las dos alertas vuelven a **Inactive**:

![Las dos alertas de nuevo en Inactive](img/20.png)

## Resumen del ciclo

| Alerta | Inactive | Pending | Firing | Inactive |
|---|---|---|---|---|
| `TasaDeErroresAlta` | captura 09 | captura 10 | captura 11 (+ panel, captura 12) | captura 20 |
| `LatenciaP95Alta` | captura 09 | n/a | captura 17 (+ panel, captura 18) | captura 20 |

Ambas alertas llegaron a *Firing* y regresaron a *Inactive*; el estado *Pending* lo capturé para `TasaDeErroresAlta`.
