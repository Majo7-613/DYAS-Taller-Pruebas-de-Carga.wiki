# Tipos de pruebas de rendimiento

Los escenarios están implementados en `perf/scripts/register_person_k6.js`
y `perf/scripts/register_voter_k6.js`, seleccionables con
`--env SCENARIO=<nombre>`.

| Tipo | `SCENARIO` | Modelo de carga | Forma | Duración | Para qué | ¿Se ejecutó en este taller? |
|---|---|---|---|---|---|---|
| Baseline | `baseline` | cerrado, VUs constantes | 20 VUs | 5 min | Línea base estable para comparar | Sí (pre-fix y post-fix) |
| Carga | `load` | cerrado, rampa | 0→200 VUs (2min), sostener 10min, bajar 2min | 14 min | Comportamiento en carga esperada | Sí (pre-fix y post-fix) |
| Estrés | `stress` | cerrado, rampa | 200→600 VUs (5min), sostener 3min | 10 min | Encontrar el punto de saturación | Sí (solo pre-fix, ver nota) |
| Picos (spike) | `spike` | cerrado, rampa | 50→300 VUs (1min), volver a 50 | 4 min | Recuperación tras un pico súbito | No ejecutado (fuera del mínimo de 3 escenarios pedido) |
| Resistencia (soak) | `soak` | cerrado, VUs constantes | 100 VUs | 2 h | Fugas de memoria, degradación por GC | No ejecutado (2h no era viable en esta sesión de trabajo) |
| Regresión | `regression` | cerrado, VUs constantes | 20 VUs | 5 min | Comparar dos builds | No ejecutado como tal (baseline pre/post-fix cumplió ese rol) |
| Llegada abierta | `arrival` * | abierto, tasa de llegada | 100 req/s | 5 min | SLO expresado en throughput | No ejecutado |

\* Solo disponible en `register_voter_k6.js`.

## Por qué stress no se repitió post-fix

La Actividad del README pide repetir **la medición de `load`** antes y
después de agregar el pool de conexiones — eso es lo que se hizo. `stress`
sí se ejecutó (una vez, pre-fix) para caracterizar el punto de saturación,
pero no se volvió a correr tras el fix por tiempo: el mecanismo de la
mejora (menos contención al abrir conexiones) es el mismo que en `load`, y
se espera que a mayor concurrencia el beneficio sea igual o mayor, no
menor.

## Cerrado vs. abierto

En el modelo *cerrado* (todos los escenarios que usamos) uno fija cuántos
VUs hay; el throughput resultante depende de qué tan rápido responda el
sistema. En el modelo *abierto* (`arrival`) se fija la tasa de peticiones
por segundo y la cola crece si el sistema no da abasto — así se comporta el
tráfico real. No se llegó a comparar `baseline` con `arrival` en esta
sesión; queda como mejora propuesta.
