# Correlación métrica → log → traza

Con los errores activados en inventario (`tasaError=0.3`) recorrí el ciclo completo de diagnóstico, que es el uso real de la observabilidad.

## 1. La métrica avisa

La alerta `TasaDeErroresAlta` pasó a *Firing* para `pedidos` e `inventario` y el panel de errores 5xx superó el 5 % (ver [Alertas](Alertas)). La métrica dice **que** algo falla, pero no dónde ni por qué.

![TasaDeErroresAlta en Firing](img/11.png)

## 2. El log de `pedidos` dice qué pasó y en qué petición

```sh
docker compose logs --tail 300 pedidos | grep ERROR
```

![Log ERROR de pedidos](img/14.png)

La línea que usé:

```text
pedidos-1  | 2026-11-09T00:57:23.300Z ERROR 1 --- [pedidos] [nio-8081-exec-6] [71f6765560500027e8be8ef463bc5995-b5b05af5269640d3] e.u.dyas.tienda.comun.ManejadorErrores : Error al atender la solicitud: El inventario respondió 500
```

El bloque `[traceId-spanId]` lo agrega Spring Boot automáticamente:

- **traceId:** `71f6765560500027e8be8ef463bc5995`
- **spanId de pedidos:** `b5b05af5269640d3`

El mensaje indica que el problema no está en pedidos: *el inventario respondió 500*.

## 3. El log de `inventario` con el mismo traceId

```sh
docker compose logs inventario | grep 71f6765560500027e8be8ef463bc5995
```

![Log ERROR de inventario con el mismo traceId](img/15.png)

```text
inventario-1  | 2026-11-09T00:57:23.299Z ERROR 1 --- [inventario] [nio-8082-exec-5] [71f6765560500027e8be8ef463bc5995-9251b1e02cc0babc] e.u.dyas.tienda.comun.ManejadorErrores : Error al atender la solicitud: Falla simulada en el servicio de inventario
```

El **traceId es el mismo** en los dos servicios. El spanId cambia (`9251b1e02cc0babc` en inventario) porque cada servicio registra su propio span dentro de la misma traza. La causa original está en inventario: *Falla simulada en el servicio de inventario*, y ocurrió un milisegundo antes que el error de pedidos (los logs están en UTC; en Jaeger la hora local es 19:57:23, UTC-5).

## 4. La traza en Jaeger muestra el recorrido completo

Abrí `http://localhost:16686/trace/71f6765560500027e8be8ef463bc5995`:

![Traza fallida en Jaeger](img/16.png)

La traza (2,0 ms, 2 servicios, 3 spans) tiene los **tres spans marcados con el ícono rojo de error**. Al abrir el span de `inventario` se ve:

- `error = true`
- `exception = FallaSimuladaException`
- El evento `exception` con el mensaje *Falla simulada en el servicio de inventario* y su *stacktrace*.
- El spanId `9251b1e02cc0babc`, **el mismo que aparece en el log de inventario**.

## Conclusión del recorrido

| Señal | Qué respondió |
|---|---|
| **Métrica** (alerta y panel) | Hay más del 5 % de errores 5xx. |
| **Log** de pedidos | Una petición concreta falló porque inventario respondió 500. |
| **Log** de inventario (mismo `traceId`) | La falla se originó dentro de inventario: falla simulada. |
| **Traza** | La petición pasó por pedidos → inventario y el error nació en el span de inventario (`FallaSimuladaException`). |

El `traceId` es el hilo que une las tres señales.
