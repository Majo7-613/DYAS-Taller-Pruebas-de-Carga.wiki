# Plan de pruebas

## Alcance

Endpoint bajo prueba: `POST /register` (único endpoint expuesto por
`registraduria`, ver `RegistryController`). Cubierto por dos scripts con
propósitos distintos:

- `register_person_k6.js`: rendimiento sobre el camino feliz (status 200 +
  cuerpo `VALID`).
- `register_voter_k6.js`: resultado de negocio correcto bajo carga
  (`VALID`/`UNDERAGE`/`DEAD`/`INVALID_AGE`/`DUPLICATED`), usando las 512
  filas de `perf/data/voters.csv` que cubren las 6 clases de equivalencia
  del dominio, incluidos los valores límite (edad 0, 120 y 121).

## SLA/SLO

Definidos como `thresholds` en ambos scripts k6:

| Métrica | Objetivo |
|---|---|
| p95 latencia (`http_req_duration{status:200}`) | ≤ 300 ms |
| p99 latencia | ≤ 800 ms |
| Error rate (`http_req_failed`) | < 1% |
| Resultado de negocio incorrecto (`register_failed`) | < 1% |

## Ambiente

**Importante**: todo este taller se ejecutó en una máquina local (no
staging/cluster), con el servicio y la base H2 en memoria en el mismo
host que el generador de carga (k6). Esto significa:

- No hay latencia de red real entre cliente y servidor.
- La base de datos es en memoria, no una base remota con I/O de disco.
- Los tiempos absolutos (milisegundos) son mucho más bajos de lo que
  serían en producción — pero las **tendencias relativas** entre
  escenarios (cómo escala la latencia con la concurrencia, el efecto del
  pool de conexiones) siguen siendo válidas y comparables.

Software usado: Java 17 (Temurin), Maven 3.9, Spring Boot 2.7.18, k6
v2.2.0 (instalado localmente en `.tools/`, no versionado).

## Calentamiento (warmup)

No se aplicó un warmup explícito separado antes de medir: cada escenario
mide desde el segundo 0. Se observó en los logs que los primeros ~10-20
segundos de `load` (durante el ramp-up de VUs) concentraron los únicos
errores de la corrida pre-fix (5 timeouts) — un indicio de que sí hace
falta una fase de calentamiento antes de medir el SLO en serio. Ver
[Mejoras-propuestas](Mejoras-propuestas).

## Monitoreo

Se usó Spring Boot Actuator (`/actuator/metrics/http.server.requests`,
`/actuator/metrics/jvm.threads.live`) para observar el servidor durante
las corridas de `load` y `stress`, con muestreo cada 10 segundos. No se
usó Prometheus/Grafana en esta sesión (Actuator alcanzó para el
diagnóstico, ver [Resultados](Resultados)).

## Riesgos identificados

- **Estado de prueba entre corridas**: la base H2 vive mientras vive el
  proceso; repetir una corrida sin reiniciar el servicio hace que ids ya
  registrados devuelvan `DUPLICATED` en vez de `VALID`, ensuciando la
  medición. Mitigado reiniciando el servicio entre cada corrida (ver
  [Ejecucion](Ejecucion)).
- **Suspensión del equipo durante corridas largas**: ver nota metodológica
  en `defectos.md` — una pausa real de ~16 minutos del sistema operativo
  durante `baseline` infló el máximo (no el p95) de esa corrida.
- **Modelo cerrado subestima saturación real**: ver
  [Modelos-de-carga](Modelos-de-carga).
