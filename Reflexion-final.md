# Reflexión final

## ¿Qué métrica fue más sensible y por qué?

`jvm.threads.live` (Actuator), no la latencia. La latencia (p95) sube de
forma gradual y podía malinterpretarse como "el servicio simplemente es
así de lento bajo carga". `jvm.threads.live`, en cambio, dio una señal
binaria e inconfundible: pasó de 22 hilos en reposo a **exactamente 212**
en cuanto la concurrencia superó ese número, y se quedó ahí sin moverse ni
un hilo más, tanto con 200 como con 600 VUs. Esa meseta perfectamente
plana es la firma de un límite duro (un pool saturado), muy distinta de
una curva de degradación gradual — y fue la pista que llevó directo a la
causa raíz, mucho antes de tocar una línea de código.

## ¿Cuál fue el principal cuello de botella y cómo lo mitigamos?

`RegistryRepository.getConnection()` abría una conexión JDBC nueva con
`DriverManager` en cada operación (dos por registro), sin ningún pool. Se
mitigó reemplazándolo por un `HikariDataSource` (pool de 5-20 conexiones),
sin cambiar la interfaz pública de la clase. Resultado medido: el p95 de
`load` bajó de 103.22ms a 34.04ms (-67%) y el throughput subió +209%, con
los mismos 200 VUs. Quedó un segundo cuello de botella, ya identificado
pero no corregido: el límite de 200 hilos de Tomcat (PERF-02), que explica
por qué la mejora no fue aún mayor.

## ¿Qué cambiaría del diseño para mejorar el rendimiento?

Dos cosas, en orden de prioridad:

1. **Decidir explícitamente la capacidad de Tomcat** en vez de dejarla en
   el valor por defecto. Hoy `server.tomcat.max-threads` no aparece en
   `application.properties`: nadie lo decidió para este servicio, es
   simplemente lo que trae Spring Boot de fábrica. Con la evidencia de
   `jvm.threads.live` saturándose en 212 hilos, ese es exactamente el tipo
   de parámetro que debería fijarse a propósito, con una razón documentada
   (cuánta memoria cuesta cada hilo adicional, cuál es la concurrencia
   real esperada), no heredarse por omisión.

2. **Medir con un modelo de carga abierto (`arrival`) desde el principio**,
   no solo cerrado. Como se documenta en
   [Modelos-de-carga](Modelos-de-carga), el modelo cerrado que usamos
   subestima el problema porque reduce el tráfico ofrecido cuando el
   sistema se degrada — exactamente al revés de lo que pasaría con tráfico
   real de producción. Si tuviera que rediseñar el plan de pruebas desde
   cero, correría `arrival` en paralelo a cada escenario cerrado desde el
   primer día, no como una mejora pendiente al final.
