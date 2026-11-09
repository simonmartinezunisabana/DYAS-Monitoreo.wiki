# Puesta en marcha

## Repositorio

- Fork del repositorio del profesor: `simonmartinezunisabana/DYAS-Monitoreo` (el remoto `upstream` apunta al original).
- Integrantes en [`integrantes.txt`](https://github.com/simonmartinezunisabana/DYAS-Monitoreo/blob/main/integrantes.txt) y en la página de [inicio](Home) de este Wiki.
- No modifiqué las reglas de alerta ni la lógica de la aplicación. El único cambio en el código del taller es el panel nuevo de `grafana/dashboards/tienda.json` (ver [Dashboard](Dashboard)).

## Pruebas unitarias

Comando: `mvn -B verify`

Resultado:

```text
Tests run: 47, Failures: 0, Errors: 0, Skipped: 0
All coverage checks have been met.
BUILD SUCCESS
```

Las 47 pruebas pasan y la cobertura cumple el umbral mínimo del 80 % que exige JaCoCo.

## Stack con Docker Compose

Comando: `docker compose up -d --build`

![docker compose ps con los cinco servicios arriba](img/01.png)

`pedidos`, `inventario`, `prometheus` y `grafana` quedan `(healthy)` y `jaeger` en `Up` (su imagen no trae herramientas para definir un healthcheck). No hizo falta ninguna configuración manual.
