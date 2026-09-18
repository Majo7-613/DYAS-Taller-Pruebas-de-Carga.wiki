# Modelos de carga

## VUs (usuarios concurrentes) vs RPS

Los tres escenarios que corrimos (`baseline`, `load`, `stress`) fijan
**usuarios virtuales concurrentes** (VUs), no una tasa de peticiones. Cada
VU ejecuta iteraciones en bucle cerrado, tan rápido como el servidor le
responda, sin `sleep` entre peticiones
(`register_person_k6.js` no define `SLEEP_MS` por defecto).

Esto explica por qué el throughput medido varía tanto entre escenarios:
no lo fijamos nosotros, es una consecuencia de cuántos VUs hay y qué tan
rápido responde el servidor.

| Escenario | VUs | Peticiones totales (pre-fix) | Throughput resultante |
|---|---|---|---|
| baseline | 20 | 2,323,638 | ~7,745 req/s |
| load | 200 | 1,978,264 | ~2,354 req/s |
| stress | 600 | 1,412,093 | ~2,353 req/s |

Nótese algo contraintuitivo: el throughput **baja** de baseline a load a
pesar de tener 10x más VUs. Esto es la firma del modelo cerrado bajo
saturación: cuando el sistema se satura (aquí, por el límite de 200 hilos
de Tomcat + conexiones JDBC sin pool), cada VU pasa más tiempo esperando
por respuesta, así que hace menos iteraciones por segundo — el propio
modelo de carga oculta parte del problema, porque a mayor degradación,
menos tráfico se genera, nunca más.

## Cerrado vs. abierto

> "En el modelo cerrado usted fija cuántos usuarios simultáneos hay; el
> throughput resultante depende de lo rápido que responda el sistema — si
> se degrada, usted le envía menos carga, justo cuando debería enviarle
> más. En el modelo abierto usted fija las peticiones por segundo y la
> cola crece si el sistema no da abasto, que es como se comporta el
> tráfico real." — README del taller

Esto se observa exactamente en la tabla de arriba: el modelo cerrado usado
en `load` y `stress` **subestima** el impacto real de la degradación,
porque el propio modelo reduce la carga ofrecida cuando el sistema
responde más lento. Un ambiente de producción con tráfico real (modelo
abierto, `arrival`) habría seguido recibiendo peticiones a la misma tasa
sin importar qué tan lento respondiera el servicio, y la cola habría
crecido sin límite — el problema se habría visto peor, no igual, bajo un
modelo abierto.

**No llegamos a ejecutar `arrival`** en esta sesión de trabajo (queda como
mejora propuesta en [Mejoras-propuestas](Mejoras-propuestas)), pero es
importante dejar constancia de esta limitación metodológica: los números
de este taller probablemente subestiman el impacto real del cuello de
botella bajo tráfico de producción.
