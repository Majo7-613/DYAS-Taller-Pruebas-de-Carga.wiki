# Mejoras propuestas

En orden de impacto esperado:

1. **Repetir `stress` post-fix.** Se confirmó la mejora en `load`, pero no
   se remidió `stress` (600 VUs) con HikariCP. Es la prueba más exigente y
   la que más se beneficiaría del pool.

2. **Correr el escenario `arrival`** (modelo abierto, 100 req/s) y
   compararlo contra `baseline`, tal como sugiere el propio README. Daría
   una medición más realista del punto de quiebre, sin el efecto de
   auto-limitación del modelo cerrado explicado en
   [Modelos-de-carga](Modelos-de-carga).

3. **Subir o justificar `server.tomcat.max-threads`.** Hoy usa el valor
   por defecto (200) sin que nadie lo haya decidido explícitamente para
   este servicio. PERF-02 queda abierto hasta que se tome esa decisión
   con datos (¿cuánta memoria/CPU cuesta cada hilo adicional? ¿cuál es la
   concurrencia real esperada en producción?).

4. **Agregar warmup explícito antes de medir.** Los únicos errores de todo
   el pre-fix (5 timeouts) ocurrieron en los primeros ~10-20s del
   ramp-up de `load`, antes de que el pool de hilos/conexiones se
   estabilizara. Un warmup de 1-2 minutos antes de empezar a medir
   (ignorando esas métricas) daría un SLO más representativo del estado
   estable.

5. **Instrumentar CPU, memoria y GC**, no solo hilos y latencia HTTP.
   Ayudaría a explicar el pequeño costo adicional de HikariCP en baseline
   (¿es contención de locks, o solo el costo de la validación de
   conexión?) y a preparar el terreno para un escenario `soak` real (2h),
   que esta sesión no llegó a ejecutar.

6. **Ejecutar `soak` (2h) y `spike`.** Quedaron fuera del alcance de esta
   sesión de trabajo por tiempo; son los dos escenarios del catálogo del
   README que no se corrieron ni una vez.

7. **Cerrar el `HikariDataSource` explícitamente en el ciclo de vida de la
   aplicación** (`@PreDestroy` o equivalente). Hoy el pool nunca se cierra
   de forma ordenada; no es un problema funcional (la JVM lo libera al
   salir), pero es una buena práctica pendiente.
