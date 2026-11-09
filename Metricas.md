# Métricas y PromQL

## Targets en Prometheus

Prometheus lee `/actuator/prometheus` de los dos servicios de la tienda: ambos están en **UP** dentro del job `tienda` (2/2 up).

![Targets de Prometheus en UP](img/02.png)

> Para las consultas usé k6 generando tráfico continuo (10 iteraciones por segundo). Cada iteración consulta el stock, crea un pedido y lo consulta.

## Consulta 3: Rate (peticiones por segundo)

```promql
sum by (application) (rate(http_server_requests_seconds_count{uri!~"/actuator.*"}[1m]))
```

![Consulta 3](img/03.png)

| application | Resultado |
|---|---|
| pedidos | ≈ 15,98 req/s |
| inventario | ≈ 17,40 req/s |

**Interpretación:** es la **R** del método RED. Muestra cuántas peticiones por segundo atiende cada servicio en el último minuto, sin contar las que hace Prometheus a `/actuator`. Inventario atiende un poco más que pedidos porque recibe las consultas de stock directas más las reservas que pedidos le reenvía. Como es un contador, se consulta siempre con `rate`: el valor crudo solo dependería de cuándo arrancó el servicio.

## Consulta 5: Errors (fracción de peticiones 5xx)

```promql
sum by (application) (rate(http_server_requests_seconds_count{uri!~"/actuator.*", status=~"5.."}[1m]))
/
sum by (application) (rate(http_server_requests_seconds_count{uri!~"/actuator.*"}[1m]))
```

Mientras no hay errores 5xx devuelve "Empty query result", porque no existe ninguna serie con `status=~"5.."` para dividir. La capturé con el simulador de fallas activo en inventario (`tasaError=0.3`, es decir, el 30 % de sus operaciones falla con 500):

![Consulta 5 con errores activados](img/13.png)

| application | Resultado |
|---|---|
| pedidos | ≈ 0,219 (21,9 %) |
| inventario | ≈ 0,318 (31,8 %) |

**Interpretación:** es la **E** del método RED. La fracción de inventario (31,8 %) es coherente con el 30 % configurado. La de pedidos es menor (21,9 %) porque solo falla con `503` cuando la llamada a inventario falla, y una parte de sus peticiones (como `GET /api/pedidos/{id}`) no llama a inventario. Esta consulta solo cuenta los 5xx: los 404 y 409 son respuestas correctas del negocio y no fallas del servicio (ver la [reflexión final](Reflexion-final)).

## Consulta 6: Duration (latencia p95)

```promql
histogram_quantile(0.95, sum by (application, le) (rate(http_server_requests_seconds_bucket{uri!~"/actuator.*"}[1m])))
```

![Consulta 6](img/04.png)

| application | Resultado |
|---|---|
| pedidos | ≈ 0,00387 s (≈ 3,9 ms) |
| inventario | ≈ 0,00096 s (≈ 1,0 ms) |

**Interpretación:** es la **D** del método RED. El 95 % de las peticiones de inventario tarda menos de ~1 ms y el 95 % de las de pedidos menos de ~3,9 ms. Pedidos es más lento porque en su tiempo está incluida la llamada a inventario. Con tráfico normal estamos muy por debajo del umbral de 500 ms de la alerta `LatenciaP95Alta`. Se calcula a partir de los *buckets* del histograma (`_bucket`), que se publican gracias a la propiedad `percentiles-histogram.http.server.requests=true`.

## Consulta 7: métrica de negocio (pedidos por resultado)

```promql
sum by (resultado) (increase(pedidos_total[5m]))
```

![Consulta 7](img/05.png)

| resultado | Pedidos en 5 min | Proporción |
|---|---|---|
| confirmado | ≈ 874,7 | ≈ 83,9 % |
| producto_inexistente | ≈ 88,5 | ≈ 8,5 % |
| sin_stock | ≈ 79,1 | ≈ 7,6 % |

**Interpretación:** `pedidos_total` es un `Counter` propio que escribe el equipo (no lo genera Spring Boot) y cuenta cada pedido según su resultado. `increase(...[5m])` dice cuántos se sumaron en los últimos 5 minutos (los decimales vienen de que Prometheus extrapola el rango). Casi 84 % de los pedidos se confirman; los otros dos resultados son casos de negocio que k6 provoca a propósito (producto `tablet` inexistente y `portatil` sin stock). No aparece `error_inventario` porque en ese momento inventario no estaba fallando.
