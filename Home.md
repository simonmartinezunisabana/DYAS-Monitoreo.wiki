# Taller de Monitoreo y Observabilidad

**Curso:** Diseño y Arquitectura de Software · Ingeniería Informática · Universidad de La Sabana · 2026
**Repositorio:** https://github.com/simonmartinezunisabana/DYAS-Monitoreo

## Integrantes

| Nombre | Correo institucional |
|---|---|
| Simón Martínez | simonmaga@unisabana.edu.co |

El taller se desarrolló de forma individual.

## Propósito del taller

Instrumentar una aplicación de dos servicios (una tienda con `pedidos` e `inventario`, hechos en Java + Spring Boot) y montar con un solo `docker compose up` el stack que permite saber si el sistema funciona bien y, cuando no, encontrar la causa:

- **Métricas** con Spring Boot Actuator + Micrometer, recolectadas por **Prometheus**.
- **Dashboards** en **Grafana**, aprovisionados desde archivos del repositorio.
- **Trazas distribuidas** con OpenTelemetry y **Jaeger**.
- **Alertas** evaluadas por Prometheus.
- **Correlación** de logs y trazas a través del `traceId`.

## Contenido del Wiki

1. [Puesta en marcha](Puesta-en-marcha): repositorio, pruebas y stack levantado.
2. [Arquitectura de observabilidad](Arquitectura-de-observabilidad): diagrama del stack y qué hace cada componente.
3. [Métricas y PromQL](Metricas): targets y consultas 3, 5, 6 y 7 con su interpretación.
4. [Dashboard en Grafana](Dashboard): captura del dashboard y panel nuevo versionado.
5. [Trazas distribuidas](Trazas): traza normal y traza lenta.
6. [Alertas](Alertas): ciclo Inactive → Pending → Firing → Inactive.
7. [Correlación métrica → log → traza](Correlacion)
8. [Reflexión final](Reflexion-final)
