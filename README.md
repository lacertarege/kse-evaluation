# Khipu Semantic Engine (KSE)

**Columnar analytics in C++ · T-SQL · Fred Moya, Khipu Systems**

[English](#english) · [Español](#español) · [Contact / Contacto](https://www.linkedin.com/in/fred-moya-espinoza/)

## English

KSE runs analytical queries against local columnar files. Once the data is loaded, users can run reports without sending each query back to the production database.

### Results

In two internal mixed-workload tests, **KSE and DuckDB each returned 46,080 correct responses**. In both tests KSE used less than half the peak container memory and at least 45% less execution CPU time. KSE also wrote more data to disk.

| Metric | KSE | DuckDB | KSE under load | DuckDB under load |
|---|---:|---:|---:|---:|
| Correct responses | 23,040 | 23,040 | 23,040 | 23,040 |
| Within service targets | 23,031 | 22,998 | 23,026 | 22,970 |
| Peak container memory (MiB) | 190.2 | 460.6 | 150.6 | 368.2 |
| Execution CPU time (s) | 66.5 | 127.5 | 66.9 | 122.2 |
| Count latency, p95 (ms) | 22.1 | 25.6 | 26.1 | 48.5 |
| Execution writes (MiB) | 222.6 | 42.0 | 223.9 | 59.4 |

### How I tested

- **Workload.** A synthetic mix on taxi data. Each engine handled 8,640 counts, 5,760 reports, 5,760 selective filters and 2,880 broad filters per test. I also published updated data during the runs.
- **Conditions.** Native KSE and DuckDB 1.4.3 on the same virtual machine, with 2 and 4 CPU allocations, 1, 4, 8 and 16 clients, and ordered and shuffled data. The first pair of columns shows the baseline. The second pair includes additional server load.
- **Measurement.** I checked each answer against the expected result. Meeting the service target also required satisfying timing and data-version criteria. The 95th percentile describes count requests only. CPU time is cumulative during execution. Peak memory is a container measurement. Bytes written do not measure peak storage space.

### What this tells us

These are internal measurements of a particular engine build and workload. Query shape matters. In a separate test of complex joins, DuckDB was faster. The comparison has not been independently replicated. The engine is proprietary and still in development.

For an evaluation, bring a frequent short query and a long report that compete for resources. We can agree on inputs, reference results and resource limits before running the comparison. [Contact Fred Moya](https://www.linkedin.com/in/fred-moya-espinoza/).

---

## Español

KSE ejecuta consultas analíticas sobre archivos columnares locales. Una vez cargados los datos, los usuarios pueden generar reportes sin volver a consultar la base de producción.

### Avances

En dos pruebas internas con consultas simultáneas, **KSE y DuckDB dieron 46.080 respuestas correctas cada uno**. En ambas, KSE consumió al menos un 45 % menos de tiempo de CPU y su pico de memoria fue inferior a la mitad del de DuckDB. KSE también escribió más datos en disco.

| Métrica | KSE | DuckDB | KSE con carga adicional | DuckDB con carga adicional |
|---|---:|---:|---:|---:|
| Respuestas correctas | 23.040 | 23.040 | 23.040 | 23.040 |
| Dentro de los objetivos de servicio | 23.031 | 22.998 | 23.026 | 22.970 |
| Pico de memoria del contenedor (MiB) | 190,2 | 460,6 | 150,6 | 368,2 |
| Tiempo de CPU en ejecución (s) | 66,5 | 127,5 | 66,9 | 122,2 |
| Latencia de conteos, p95 (ms) | 22,1 | 25,6 | 26,1 | 48,5 |
| Escrituras en ejecución (MiB) | 222,6 | 42,0 | 223,9 | 59,4 |

### Cómo hice la comparación

- **Carga.** Simulé consultas sobre datos de taxis. Por prueba y por motor ejecuté 8.640 conteos, 5.760 reportes, 5.760 filtros selectivos y 2.880 filtros amplios. También publiqué actualizaciones de datos durante la ejecución.
- **Condiciones.** Comparé KSE nativo y DuckDB 1.4.3 en la misma máquina virtual con asignaciones de 2 y 4 CPU, con 1, 4, 8 y 16 clientes, y con datos ordenados y mezclados. Las primeras dos columnas corresponden a la prueba base. Las otras dos incluyen carga adicional en el servidor.
- **Medición.** Contrasté cada respuesta con el resultado esperado. El objetivo de servicio también exige cumplir los criterios de tiempo y versión de los datos. El percentil 95 corresponde solo a los conteos. El tiempo de CPU es acumulado durante la ejecución. El pico de memoria corresponde al contenedor. Los bytes escritos no miden el espacio máximo ocupado en disco.

### Alcance y evaluación

Son mediciones internas de una versión concreta del motor. El resultado depende del tipo de consulta. En otra prueba con uniones complejas, DuckDB fue más rápido. Falta una réplica independiente. KSE es una tecnología propietaria en desarrollo.

Para evaluar KSE con tu equipo, propongo elegir una consulta breve y un reporte largo que compitan por recursos. Podemos acordar los datos de entrada, los resultados de referencia y los límites de recursos antes de medir. [Contactar a Fred Moya](https://www.linkedin.com/in/fred-moya-espinoza/).
