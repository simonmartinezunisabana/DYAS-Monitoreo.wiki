# Trazas distribuidas

Los dos servicios envían sus spans por OTLP (HTTP, puerto 4318) a Jaeger. El muestreo está al 100 % (`management.tracing.sampling.probability=1.0`), así que cada petición queda registrada.

## Traza normal: `POST /api/pedidos`

![Traza normal con spans de pedidos e inventario](img/08.png)

La traza `5402a75` dura **1,3 ms**, pasa por **2 servicios** y tiene **3 spans**:

| Span | Servicio | Duración | Qué representa |
|---|---|---|---|
| `http post /api/pedidos` | pedidos | ≈ 1,3 ms (toda la traza) | La petición recibida por pedidos (span raíz). |
| `http post` | pedidos | ≈ 900 µs | La llamada saliente a inventario hecha con `RestClient`. |
| `http post /api/inventario/{producto}/reservas` | inventario | ≈ 157 µs | La petición ya dentro de inventario. Es hija del span anterior porque viajó con el encabezado `traceparent`. |

La diferencia entre el span `http post` visto desde pedidos (900 µs) y el span de inventario (157 µs) son unos 740 µs: es el tiempo que se va en el cliente HTTP y en la red entre contenedores, no en la lógica de inventario.

## Traza lenta: inventario con 800 ms de latencia

Para esta traza activé el simulador de fallas con `POST /api/fallas?latenciaMs=800` y busqué en Jaeger con *Min Duration* en 700 ms.

![Traza lenta: el tiempo se va en inventario](img/19.png)

La traza `3227e09` dura **802 ms**. El span de **inventario** dura **800 ms**, es decir, prácticamente todo el tiempo de la petición. Con eso se identifica que el **servicio responsable de la demora es inventario**, no pedidos: pedidos solo espera la respuesta (su span `http post` también dura ~800 ms porque incluye esa espera).

Sin trazas, las métricas solo dirían que *ambos* servicios están lentos (el p95 de pedidos y de inventario subieron juntos, ver [Alertas](Alertas)) y habría que adivinar dónde se originó el problema. La traza lo muestra directamente.

> En la página [Correlación](Correlacion) se ve también una traza fallida, con los spans marcados en rojo.
