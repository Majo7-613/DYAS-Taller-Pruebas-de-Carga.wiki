# Resultados

Todas las cifras provienen de corridas reales contra `localhost:8080` (ver
[Ejecucion](Ejecucion) para el entorno y la metodología). Los JSON
completos están en `perf/results/` (no versionados en git, ver
`.gitignore`).

## Matriz de pruebas de rendimiento

| Escenario | Modelo | Duración | VUs | SLO | Resultado | Artefactos |
|---|---|---|---|---|---|---|
| Baseline (pre-fix) | cerrado, VUs constantes | 5 min | 20 | p95<300ms, error<1% | **Cumple** — p95=3.00ms | `summary-baseline-prefix.json` |
| Carga / load (pre-fix) | cerrado, rampa | 14 min | 0→200 | p95<300ms, error<1% | **Cumple** (justo) — p95=103.22ms, 5 timeouts | `summary-load-prefix.json` |
| Estrés / stress (pre-fix) | cerrado, rampa | 10 min | 200→600 | p95<300ms, error<1% | **Cumple** (al límite) — p95=252.42ms, 69 fallos (0.0049%) | `summary-stress.json` |
| Baseline (post-fix) | cerrado, VUs constantes | 5 min | 20 | p95<300ms, error<1% | **Cumple** — p95=7.52ms | `summary-baseline.json` |
| Carga / load (post-fix) | cerrado, rampa | 14 min | 0→200 | p95<300ms, error<1% | **Cumple** (holgado) — p95=34.04ms, 0 errores | `summary-load.json` |
| Validación de negocio (voters, baseline) | cerrado, VUs constantes | 5 min | 20 | register_failed<1% | **Cumple** — 0% incorrecto | `summary-voters-baseline.json` |

> Nota: todos los escenarios "cumplieron" el SLO de 300ms en términos
> estrictos, porque el entorno es 100% local (sin red ni DB remota). Lo
> relevante no es el cumplimiento nominal sino la **tendencia**: el p95
> subió 84x de baseline a stress antes del fix, sostenido por una causa
> raíz identificada y corregida (ver PERF-01 en `defectos.md`).

## Latencia p95 por escenario (cliente, k6)

| | Baseline (20 VUs) | Load (200 VUs) | Stress (600 VUs) |
|---|---|---|---|
| **Pre-fix** | 3.00 ms | 103.22 ms | 252.42 ms |
| **Post-fix** | 7.52 ms | 34.04 ms | *(no remedido)* |
| **Δ post vs pre** | +150% (ruido, ver abajo) | **-67%** | — |

## Throughput y errores — load, antes vs después del fix

| Métrica | Pre-fix | Post-fix | Mejora |
|---|---|---|---|
| Peticiones en 14 min | 1,978,264 | 6,113,872 | **+209%** |
| Throughput | ~2,354 req/s | ~7,278 req/s | **+209%** |
| p95 | 103.22 ms | 34.04 ms | **-67%** |
| Errores HTTP | 5 (timeouts en el ramp-up) | 0 | **-100%** |

## Cliente (k6) vs servidor (Actuator) — el diagnóstico de la causa raíz

| Escenario | Promedio cliente | Promedio servidor | Brecha (cola) |
|---|---|---|---|
| Baseline (pre-fix) | 2.03 ms | 2.04 ms | ~0 ms |
| Load (pre-fix) | 47.38 ms | 2.49 ms | **~44.9 ms** |
| Stress (pre-fix) | 98.59 ms | 3.63 ms | **~94.9 ms** |
| Load (post-fix) | 14.44 ms | 0.89 ms | ~13.6 ms |

`jvm.threads.live` (muestreado cada 10s durante toda la corrida) se
mantuvo **clavado en 212** tanto en `load` (200 VUs) como en `stress` (600
VUs) — el límite por defecto de Tomcat (`max-threads=200`). Con 600 VUs
pidiendo a la vez y sólo 200 hilos para atenderlos, el resto hace cola; esa
cola es exactamente la brecha cliente/servidor de la tabla de arriba.

## Validación de negocio (`register_voter_k6.js`)

57,394 peticiones sobre las 512 filas de `voters.csv` (6 clases de
equivalencia, incluidos los límites de edad 0, 120 y 121):
**`register_failed` = 0%**. Ningún defecto de lógica de negocio bajo carga.

## Recursos: lo que no llegamos a medir

No se instrumentó CPU/RAM del proceso ni métricas de GC
(`jvm.gc.pause`) durante las corridas — solo hilos y latencia HTTP del
servidor. Con más tiempo, esa sería la siguiente capa de diagnóstico,
sobre todo para explicar por qué el pool de HikariCP añade ~4.5ms de
latencia en baseline (¿contención de bloqueos internos? ¿costo de
validación de conexión?). Ver [Mejoras-propuestas](Mejoras-propuestas).
