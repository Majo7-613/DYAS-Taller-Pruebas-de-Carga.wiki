# Taller de Pruebas de Carga y Rendimiento — Registraduría

## Dominio del sistema

El sistema bajo prueba (`registraduria/`) es un servicio Spring Boot que
expone `POST /register`: recibe los datos de una persona (`id`, `name`,
`age`, `gender`, `alive`) y aplica las reglas de negocio de un registro
civil/electoral:

| Resultado | Regla |
|---|---|
| `VALID` | persona viva, mayor de edad (18–120), id nuevo |
| `UNDERAGE` | edad entre 0 y 17 |
| `DEAD` | `alive=false` |
| `INVALID_AGE` | edad negativa o mayor de 120 |
| `DUPLICATED` | el id ya estaba registrado |

Persiste en una base H2 en memoria. Es un caso de estudio deliberadamente
simple para poder enfocarse en la metodología de pruebas de carga, no en la
complejidad del dominio.

## Objetivos de rendimiento

- Caracterizar el comportamiento de `POST /register` bajo tres niveles de
  carga (baseline, carga esperada, estrés).
- Verificar que, además de responder rápido, el servicio siga devolviendo
  el resultado de negocio **correcto** bajo carga (no solo un `200 OK`).
- Encontrar y corregir al menos un cuello de botella real, con evidencia de
  antes/después.
- Dejar el pipeline de CI ejecutando el gate de rendimiento en cada PR.

## Resumen ejecutivo

Se encontraron y documentaron dos defectos de rendimiento (ver
[defectos.md](../blob/master/defectos.md) en el repositorio):

- **PERF-01** (Resuelto): `RegistryRepository` abría una conexión JDBC
  nueva por operación. Bajo 200 VUs concurrentes esto se traducía en un p95
  de 103.22ms; con un pool HikariCP bajó a 34.04ms (**-67%**) y el
  throughput subió **+209%**.
- **PERF-02** (Abierto): incluso con el fix, sigue existiendo una brecha
  entre lo que mide el cliente (k6) y el servidor (Actuator) bajo carga,
  causada por el límite de 200 hilos de Tomcat — es una decisión de
  capacidad, no un bug de código.

Ver [Resultados](Resultados) para el detalle de todas las corridas y
[Conclusiones-tecnicas](Conclusiones-tecnicas) para el análisis completo.
