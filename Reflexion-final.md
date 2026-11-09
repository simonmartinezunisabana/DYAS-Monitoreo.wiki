# Reflexión final

## ¿Qué diferencia hay entre monitoreo y observabilidad? Un ejemplo con este taller

El **monitoreo** responde preguntas que ya conozco de antemano: "¿cuántas peticiones fallan?" o "¿el p95 pasó de 500 ms?". Se resuelve con métricas y alertas. La **observabilidad** es poder hacer preguntas nuevas a partir de los datos que el sistema produce, incluso para fallas que no anticipé.

En el taller: la alerta `TasaDeErroresAlta` (monitoreo) solo me dijo que más del 5 % de las peticiones fallaban en `pedidos` e `inventario`. Para saber **dónde** y **por qué** tuve que hacer preguntas que ninguna alerta traía armadas: ¿qué petición concreta falló?, ¿en qué servicio nació el error? Eso lo respondieron el log con `traceId` y la traza de Jaeger: el error nació en el span de `inventario` (`FallaSimuladaException`) y `pedidos` solo lo propagó como un 503. Lo mismo con la latencia: las métricas mostraron los dos servicios lentos, pero fue la traza la que mostró que 800 ms de 802 ms estaban en inventario.

## ¿Por qué la latencia se mide con percentiles y no con el promedio?

Porque el promedio esconde los casos lentos. Si 95 peticiones tardan 10 ms y 5 tardan 2 segundos, el promedio es ≈ 110 ms: un número que no describe a ningún usuario real (los más rápidos esperaron 10 ms y los más lentos 2 s). El percentil 95 dice que el 95 % tardó menos que cierto valor, así que se fija en la cola de peticiones lentas, que es lo que el usuario percibe como "el sistema anda lento". Por eso la alerta `LatenciaP95Alta` y el panel de latencia usan `histogram_quantile(0.95, ...)` sobre los *buckets* del histograma y no el promedio.

## ¿Por qué los errores 404 y 409 no cuentan para la alerta de tasa de errores?

Porque no son fallas del servicio sino respuestas correctas de negocio: `404` significa que el producto no existe (por ejemplo `tablet`) y `409` que no hay stock (por ejemplo `portatil`). El servicio funcionó como debía; el problema fue la petición o el estado de los datos. Los `5xx` sí indican que el servicio no pudo cumplir su trabajo.

Los datos del taller lo muestran: en la consulta 7, k6 provoca ≈ 8,5 % de `producto_inexistente` y ≈ 7,6 % de `sin_stock`, cerca de un 16 % de los pedidos con 4xx sin que nada esté roto. Si esos códigos contaran, la alerta (umbral del 5 %) estaría disparada permanentemente con tráfico normal y dejaría de servir, porque nadie le haría caso. Una alerta debe avisar de un síntoma que requiere una acción.

## ¿Qué pasaría con las trazas si `InventarioClienteHttp` usara `RestClient.create()`?

La llamada a inventario seguiría funcionando igual, pero **se perdería la propagación del contexto**: `RestClient.create()` no pasa por el `RestClient.Builder` que inyecta Spring Boot, que es el que agrega el encabezado `traceparent`. Sin ese encabezado, inventario no sabe a qué traza pertenece la petición y abre una traza nueva. En Jaeger aparecerían **dos trazas separadas** (una de pedidos con un span saliente sin hijos y otra de inventario) en vez del árbol de 3 spans que se ve en la captura 08; el grafo *System Architecture* `pedidos → inventario` tampoco se armaría. Además, el `traceId` de los logs de pedidos ya no coincidiría con el de inventario, así que se rompería la correlación del paso 7. Las métricas no se afectarían.

## ¿Qué tendría que agregar a este stack para obtener la bonificación de observabilidad de la entrega 3 de mi proyecto?

El sistema del Proyecto 3 es **AsisTec**: un backend Node.js con arquitectura hexagonal y una app Expo/web servida por nginx. Según el README del Corte 3 ya tiene una parte de la observabilidad como bonificación: métricas con `prom-client`, Prometheus y un tablero de Grafana con p95, errores y *throughput* ligados al SLO, en el perfil `observabilidad` de su `docker-compose`. Comparándolo con la checklist de este taller, lo que tendría que agregar o confirmar es:

1. **Trazas distribuidas con Jaeger.** Sumar un contenedor de Jaeger al compose e instrumentar el backend con el SDK de OpenTelemetry para Node (instrumentación de Express y HTTP). Como el backend es un solo proceso, para que la traza atraviese **al menos dos componentes** habría que hacer que la app web propague el encabezado `traceparent` hacia la API (pasando por nginx), de modo que la traza nazca en el cliente y continúe en el backend. Las llamadas de los adaptadores de entrada hacia los casos de uso y la base de datos se pueden marcar como spans propios, respetando la regla de dependencia del hexágono (la instrumentación vive en los adaptadores, no en el dominio).
2. **Logs con `traceId`.** Un logger estructurado (por ejemplo, `pino`) que agregue el `traceId` activo a cada línea, para repetir el recorrido métrica → log → traza de este taller.
3. **Reglas de alerta.** Un `alertas.yml` en Prometheus con, al menos, una alerta sobre el p95 de crear solicitud (umbral del SLO: 500 ms) o sobre la tasa de errores, con `for:` para evitar falsos positivos, y comprobar su ciclo Inactive → Pending → Firing como en la sección [Alertas](Alertas).
4. **Confirmar lo que ya existe.** Que cada servicio con métricas aparezca en **UP** en los targets de Prometheus, que haya **al menos una métrica de negocio propia** graficada (por ejemplo, solicitudes por estado o escaladas por sede) y que todo el tablero esté aprovisionado desde el repositorio, como el `tienda.json` de este taller.

## Aprendizajes

Lo más útil fue ver que las tres señales se complementan y que el `traceId` las conecta: la métrica avisa, el log explica y la traza ubica. También me quedó claro que la observabilidad se diseña con el sistema (propiedades, dependencias y métricas propias) y que tener los dashboards, las fuentes de datos y las alertas versionados en el repositorio hace el stack reproducible con un solo `docker compose up`.
