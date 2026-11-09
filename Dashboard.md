# Dashboard en Grafana

El dashboard **Tienda - Observabilidad** no se armó a mano: Grafana lo **aprovisiona** al arrancar desde `grafana/dashboards/tienda.json` y las fuentes de datos desde `grafana/provisioning/datasources/datasources.yml`. Por eso queda versionado en Git y cualquiera obtiene lo mismo con `docker compose up`.

## Dashboard con tráfico de k6

![Dashboard Tienda - Observabilidad con tráfico de k6](img/06.png)

| Fila | Panel | Qué muestra |
|---|---|---|
| Tráfico HTTP (RED) | **Peticiones por segundo** | *Rate*: peticiones por segundo de cada servicio (consulta 3). |
| | **Tasa de errores 5xx** | *Errors*: fracción de peticiones 5xx (consulta 5). La línea roja marca el 5 % de la alerta; el `or ... * 0` de la consulta hace que muestre 0 cuando no hay errores. |
| | **Latencia p95** | *Duration*: p95 por servicio (consulta 6), con una línea roja en 500 ms. |
| | **Peticiones por endpoint y código de estado** | La tasa desglosada por servicio, método, URI y código HTTP. Permite ver los 200, 201, 404 y 409 de k6. |
| Métricas de negocio | **Pedidos por resultado (por minuto)** | El `Counter` `pedidos_total` separado por `resultado`. |
| | **Stock del inventario** | El `Gauge` `inventario_stock` por producto. |
| JVM (USE) | **Memoria heap usada** | *Utilization* de memoria de cada JVM. |
| | **Uso de CPU del proceso** | *Utilization* de CPU de cada servicio. |

## Panel nuevo del equipo

Agregué la fila **Inventario (panel del equipo)** con el panel **Peticiones por endpoint del inventario**, que muestra qué endpoints del servicio de inventario reciben más tráfico:

```promql
sum by (uri) (rate(http_server_requests_seconds_count{application="inventario", uri!~"/actuator.*"}[1m]))
```

![Panel nuevo: peticiones por endpoint del inventario](img/07.png)

En la gráfica se ven los dos endpoints del inventario: `/api/inventario/{producto}` (consulta de stock) y `/api/inventario/{producto}/reservas` (la reserva que dispara pedidos), cada uno con unos 10 req/s, que es la tasa de iteraciones de k6.

El panel está guardado en `grafana/dashboards/tienda.json` (id 13, y se subió la `version` del dashboard a 2), no solo en la interfaz de Grafana.

## Verificación desde cero

Para comprobar que el panel viene del archivo y no del estado interno de Grafana, apagué todo con `docker compose down -v` (borra también los volúmenes) y volví a levantar con `docker compose up -d --build`. El panel nuevo aparece sin ninguna acción manual:

![Panel nuevo tras recrear el stack](img/21.png)
