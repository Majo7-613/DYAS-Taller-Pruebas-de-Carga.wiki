# Conclusiones técnicas

## Hallazgo principal

El cuello de botella real no era "el código de negocio" ni la base de
datos en sí, sino **cómo se accedía** a ella: una conexión JDBC nueva por
cada operación (`existsById` + `save`, dos por registro), sin pool. Es
exactamente el tipo de defecto que:

- una prueba unitaria no detecta (funciona perfecto con un solo hilo),
- una prueba de integración no detecta (también funciona),
- una prueba de carga sí detecta, pero solo reporta el síntoma (p95 sube
  con la concurrencia),
- y solo la observabilidad (Actuator: `jvm.threads.live`,
  `http.server.requests`) explica.

Esa cadena —síntoma con k6, causa con Actuator, corrección con código, y
remedición para confirmar— fue el ejercicio central de este taller.

## Trade-offs encontrados

1. **HikariCP no es gratis a baja concurrencia.** En `baseline` (20 VUs,
   sin contención real) el p95 subió de 3.00ms a 7.52ms tras el fix: el
   costo fijo de tomar una conexión prestada de un pool (sincronización
   interna) pesa más que el ahorro cuando casi no hay contención que
   evitar. El pool gana donde importa (concurrencia real), no en todos los
   escenarios — un recordatorio de que "más ingeniería" no es
   automáticamente "más rápido" en todos los casos.

2. **El modelo cerrado esconde parte del problema.** Como se explica en
   [Modelos-de-carga](Modelos-de-carga), el throughput bajó de baseline a
   load a pesar de tener 10x más VUs, porque el propio modelo de carga
   manda menos tráfico cuando el sistema responde más lento. Un modelo
   abierto (`arrival`) probablemente habría mostrado una degradación más
   severa, con la cola creciendo sin control.

3. **Arreglar un cuello de botella revela el siguiente.** Después del fix
   de HikariCP, la brecha cliente/servidor bajo `load` bajó de ~44.9ms a
   ~13.6ms, pero no desapareció: el límite de 200 hilos de Tomcat
   (PERF-02) sigue ahí, sin tocar. Es un patrón típico de tuning de
   rendimiento: cada capa que se optimiza expone la siguiente capa que ya
   estaba ahí, solo que oculta detrás de la primera.

## Por qué este defecto no aparece en los otros tres talleres del curso

(Actividad 4 de la sección Observabilidad del README.) Los talleres de
pruebas unitarias, de integración y funcionales validan **una petición a
la vez**, con un solo hilo ejecutando el caso de prueba. `DriverManager.
getConnection()` a una base H2 en memoria, ejecutado secuencialmente, es
tan barato que el defecto es invisible: no hay contención que crear ni
hilos que saturar. El defecto solo se manifiesta cuando **cientos de
peticiones intentan abrir una conexión al mismo tiempo** — una condición
que, por diseño, ningún test unitario ni de integración genera. Es
estructuralmente imposible detectarlo sin una prueba de carga real.
