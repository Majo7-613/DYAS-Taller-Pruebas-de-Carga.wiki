# Ejecución

## Comandos usados

Desde la raíz del repositorio, con el servicio ya arriba en
`http://localhost:8080`:

```bash
# Baseline
k6 run --env BASE_URL=http://localhost:8080 --env SCENARIO=baseline \
       perf/scripts/register_person_k6.js

# Carga
k6 run --env BASE_URL=http://localhost:8080 --env SCENARIO=load \
       perf/scripts/register_person_k6.js

# Estrés
k6 run --env BASE_URL=http://localhost:8080 --env SCENARIO=stress \
       perf/scripts/register_person_k6.js

# Validación de negocio
k6 run --env BASE_URL=http://localhost:8080 --env SCENARIO=baseline \
       perf/scripts/register_voter_k6.js
```

## Reinicio del servicio entre corridas

Como cada corrida genera ids nuevos que quedan en la base H2 en memoria, y
el README advierte que repetir una corrida sin reiniciar el servicio causa
`DUPLICATED` en vez de `VALID`, se automatizó todo el ciclo con un script
que, para cada escenario:

1. Levanta el jar (`java -jar target/registraduria-1.0-SNAPSHOT.jar`) en
   segundo plano.
2. Espera a `/actuator/health` (reintentos cada 2s, hasta 60 intentos).
3. Corre el escenario de k6 correspondiente.
4. Captura `/actuator/metrics/http.server.requests` y
   `/actuator/metrics/jvm.threads.live`.
5. Apaga el proceso del servicio (`taskkill /F` en Windows).
6. Repite con el siguiente escenario, con la base H2 completamente limpia.

Para `load` y `stress` además se lanzó un monitor en segundo plano que
consulta `jvm.threads.live` cada 10 segundos durante toda la corrida, no
solo al final.

## Compilación del sistema bajo prueba

```bash
cd registraduria
mvn -DskipTests clean package   # genera target/registraduria-1.0-SNAPSHOT.jar
mvn test                        # valida que el cambio de HikariCP no rompió nada (4/4 OK)
```

## Pipeline de CI

`.github/workflows/perf.yml` (copiado de `perf/ci/github-actions.yml`,
la plantilla versionada — GitHub Actions solo lee de `.github/workflows/`):

- En cada Pull Request: empaqueta el servicio, lo levanta en el runner,
  corre `baseline` acotado a 60s/20 VUs y la verificación de negocio con
  `register_voter_k6.js`. Publica `perf/results/summary-*.json` como
  artefacto de la corrida.
- Con `workflow_dispatch` (manual): además corre `load` y `stress`
  completos (no se ejecutan en cada PR porque duran 14 y 10 minutos y
  bloquearían la revisión).
- El gate es automático: si el p95 supera el SLO o el error rate pasa de
  1%, el `threshold` de k6 hace que el paso termine con código distinto de
  cero y el job falla, sin lógica adicional.

## Artefactos generados

Todos en `perf/results/` (no versionados en git — ver `.gitignore` del
proyecto, que preserva la carpeta pero no el contenido por su peso):

- `summary-baseline.json`, `summary-load.json` — **post-fix** (estado
  final del sistema)
- `summary-baseline-prefix.json`, `summary-load-prefix.json`,
  `summary-stress.json` — **pre-fix** (evidencia de comparación)
- `summary-voters-baseline.json` — validación de negocio
- `actuator-http-person-*.json`, `actuator-threads-person-*.json` —
  métricas del servidor por escenario
- `_run-logs/` — logs completos de cada corrida y del monitor de hilos
