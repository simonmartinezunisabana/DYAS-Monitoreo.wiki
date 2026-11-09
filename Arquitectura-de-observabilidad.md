# Arquitectura de observabilidad

## Diagrama del stack

```mermaid
flowchart LR
    K6["k6 / curl<br/>(genera tráfico)"] -->|"POST /api/pedidos"| P["pedidos :8081"]
    P -->|"POST reservas<br/>+ encabezado traceparent"| I["inventario :8082"]

    P -. "spans por OTLP (4318)" .-> J["Jaeger :16686"]
    I -. "spans por OTLP (4318)" .-> J

    PR["Prometheus :9090"] -->|"scrape /actuator/prometheus<br/>cada 5 s"| P
    PR -->|"scrape /actuator/prometheus<br/>cada 5 s"| I

    G["Grafana :3000"] -->|"PromQL"| PR
    G -->|"consulta por traceId"| J
```

Las flechas continuas indican quién inicia la comunicación. Las **métricas** funcionan por *pull*: Prometheus va a buscarlas. Las **trazas** funcionan por *push*: cada servicio las envía a Jaeger.

## Qué hace cada componente

| Componente | Qué hace, con mis palabras |
|---|---|
| **pedidos** (8081) | Recibe los pedidos de los clientes. Antes de confirmar uno, llama a inventario para reservar las unidades. Si inventario falla, responde `503`. |
| **inventario** (8082) | Guarda el stock en memoria y responde a las reservas. Incluye un simulador de fallas (`/api/fallas`) para meterle latencia o errores en caliente. |
| **Actuator + Micrometer** | Dentro de cada servicio, publican las métricas (peticiones HTTP, JVM y las propias `pedidos_total` e `inventario_stock`) en `/actuator/prometheus`. La aplicación solo las expone y no sabe quién las lee. |
| **OpenTelemetry** | También dentro de cada servicio, crea un *span* por cada operación y los envía por OTLP a Jaeger. |
| **Prometheus** (9090) | Cada 5 segundos hace un `GET` a `/actuator/prometheus` de cada servicio y guarda la serie de tiempo. Además evalúa las reglas de `alertas.yml`. |
| **Grafana** (3000) | Dibuja los dashboards consultando a Prometheus con PromQL. Sus fuentes de datos (Prometheus y Jaeger) y el dashboard se cargan desde archivos del repositorio, por eso quedan versionados. |
| **Jaeger** (16686) | Recibe los spans, los agrupa por `traceId` y muestra el recorrido de una petición por los servicios con el tiempo de cada paso. |
| **k6** | Genera tráfico sintético continuo para que las gráficas y las alertas tengan datos. Solo corre con `docker compose run`. |

## Cómo se conectan las tres señales

- La **métrica** avisa que algo anda mal (por ejemplo, la tasa de errores 5xx supera el 5 %).
- La **traza** dice en qué servicio y en qué paso ocurrió.
- El **log** da el detalle del error. El `traceId` aparece en cada línea de log y es el mismo que identifica la traza en Jaeger.

Para que la traza no se corte entre servicios, `pedidos` construye su cliente HTTP con el `RestClient.Builder` que inyecta Spring Boot: ese builder agrega el encabezado `traceparent` (estándar W3C Trace Context) a la llamada, y así `inventario` crea sus spans como hijos de los de `pedidos`.
