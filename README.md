# Khipu Semantic Engine (KSE)

**Fred Moya · Khipu Systems** · [Español](#español) · [English](#english) · [LinkedIn](https://www.linkedin.com/in/fred-moya-espinoza/)

## Español

Desarrollé **KSE**, un motor de bases de datos columnar diseñado para ejecutar consultas analíticas sobre grandes volúmenes de datos con mayor rapidez y menor consumo de CPU y memoria.

KSE almacena los datos por columnas en archivos de formato propio (`.kpu`) y permite consultarlos con T-SQL. Puede funcionar junto a los sistemas existentes como motor analítico complementario (*sidecar*) para construir un *data warehouse* o un *data mart*.

**KSE V27 está activo en el entorno de pruebas.** Los resultados de las 62 consultas coincidieron con los esperados. La tabla muestra las mediciones previas al despliegue en dos conjuntos de datos públicos.

**Tiempo de las 20 consultas de cada conjunto con la base abierta**

| Fuente de los datos | Registros | KSE V27 | Referencia |
| --- | ---: | ---: | ---: |
| [Criteo · anuncios mostrados](https://huggingface.co/datasets/criteo/CriteoClickLogs) | 4.373.472.329 | **1 min 21 s** | 37 min 39 s |
| [Ciudad de Nueva York · viajes en taxi amarillo](https://www.nyc.gov/site/tlc/about/tlc-trip-record-data.page) | 48.722.602 | **17,8 ms** | 2220,4 ms |

Frente al mismo motor de referencia, KSE usó **un 95,4 % menos de tiempo de CPU y un 99,4 % menos de memoria en el pico** con Criteo. Con los viajes en taxi, las reducciones fueron del **99,8 % y del 88,6 %**, respectivamente.

Las mediciones excluyen la preparación y la apertura. KSE tardó 12,87 s en abrir la base de taxis con proyecciones automáticas. En Criteo, reconstruir los índices y agregados de KSE desde columnas existentes tomó 546,61 s. El motor de referencia ejecutó cada consulta una vez sobre archivos Parquet.

[Resultados y límites de V27](#kse-v27--62-consultas--62-queries) · [Prueba V8 de la ficha de LinkedIn](#measurements--mediciones) · [Evaluar KSE con tus datos y consultas](https://www.linkedin.com/in/fred-moya-espinoza/)

## English

I built **KSE**, a columnar database engine designed to run analytical queries on large datasets faster while using less CPU time and memory.

KSE stores data by column in its own `.kpu` file format and supports T-SQL queries. It can run alongside existing systems as an analytics *sidecar* for a data warehouse or data mart.

**KSE V27 is running in the test environment.** All 62 queries returned the expected results. The table shows measurements taken before deployment on two public datasets.

**Time for 20 queries per dataset with the database open**

| Data source | Records | KSE V27 | Reference |
| --- | ---: | ---: | ---: |
| [Criteo · ad impressions](https://huggingface.co/datasets/criteo/CriteoClickLogs) | 4,373,472,329 | **1 min 21 s** | 37 min 39 s |
| [New York City · yellow taxi trips](https://www.nyc.gov/site/tlc/about/tlc-trip-record-data.page) | 48,722,602 | **17.8 ms** | 2220.4 ms |

Compared with the same reference engine, KSE used **95.4% less CPU time and 99.4% less peak memory** on Criteo. On the taxi data, the reductions were **99.8% and 88.6%**, respectively.

Measurements exclude preparation and opening. KSE took 12.87 s to open the taxi database with automatic projections. Rebuilding KSE’s Criteo indexes and aggregates from existing columns took 546.61 s. The reference engine ran each query once on Parquet files.

[V27 results and limitations](#kse-v27--62-consultas--62-queries) · [V8 test from the LinkedIn fact sheet](#measurements--mediciones) · [Evaluate KSE with your data and queries](https://www.linkedin.com/in/fred-moya-espinoza/)

---

## KSE V27 · 62 consultas / 62 queries

**ES** · Frente a V24, V27 fue más rápida en 29 consultas y más lenta en 33. El tiempo total bajó un 6,61 % gracias a una consulta de Criteo (Q14). Las otras 61 juntas tardaron un 0,08 % más.

**EN** · V27 was faster than V24 on 29 queries and slower on 33. One Criteo query (Q14) drove the 6.61% drop in total time. The other 61 queries together took 0.08% longer.

<details>
<summary>Método, motores de referencia y resultados por consulta / Method, reference engines and per-query results</summary>

**ES** · La referencia de la tabla inicial es DuckDB 1.4.4. Ambos motores devolvieron los 40 resultados esperados. En Criteo, KSE usó 110,40 s de CPU y alcanzó un pico de 48,88 MiB de memoria residente, frente a 2400,87 s y 7543,36 MiB. Los totales que incluyen también a ClickHouse abarcan 19 consultas de Criteo porque ese motor no completó Q19.

**EN** · The opening table uses DuckDB 1.4.4 as the reference. Both engines returned all 40 expected results. On Criteo, KSE used 110.40 CPU seconds and peaked at 48.88 MiB of resident memory, compared with 2400.87 seconds and 7543.36 MiB. Totals that also include ClickHouse cover 19 Criteo queries because that engine did not complete Q19.

**Variantes de KSE / KSE variants** · 62/62 resultados exactos por versión / 62/62 correct results per version

Cada celda compara V24 con la variante de su misma ronda. Solo V27 se activó en el servidor de pruebas. Cada total suma las medianas por consulta.

Each cell compares V24 with the variant tested in the same round. Only V27 of the three variants was activated on the test server. Totals sum per-query medians.

| Variante / Variant | TPC-H SF1 · 22 (ms) | NYC · 20 (ms) | Criteo · 20 (s) |
| --- | ---: | ---: | ---: |
| V24 → V25 | 986.97 → 993.94 | 24.19 → 21.12 | 87.27 → 89.61 |
| V24 → V26 | 1006.85 → 990.41 | 24.12 → 18.42 | 87.42 → 81.02 |
| V24 → V27 | 998.52 → 942.63 | 23.96 → 17.76 | 86.84 → 81.09 |

**ES** · Frente a V24, V27 redujo la mediana de tiempo en 29 consultas, el tiempo de CPU en 27 y el pico de RSS en 58. Tardó más en 33. De las 21 pérdidas históricas frente a V21, se reprodujeron 9 en V24. V27 igualó o superó a V21 en 12 de las 21, incluidas 5 de las que se reprodujeron.

**EN** · Compared with V24, V27 reduced median latency on 29 queries, CPU time on 27 and peak RSS on 58. It took longer on 33. Of the 21 historical slowdowns against V21, 9 recurred on V24. V27 matched or beat V21 on 12 of the 21, including 5 of the recurring slowdowns.

**ES** · De las 21 consultas señaladas, 14 fueron más rápidas frente a V24. El cambio de tiempo total se concentró en Q14 de Criteo. Si se excluye esa consulta, el tiempo de las otras 61 aumentó un 0,077 % y el tiempo de CPU un 1,29 %. Las siete consultas señaladas que siguieron por encima de V24 fueron Q01, Q08, Q10 y Q12 de TPC-H y Q07, Q15 y Q20 de Criteo. Se volvió a comprobar el ejecutable activo después del despliegue. Las tablas muestran las mediciones previas a la activación.

**EN** · Of the 21 queries under review, 14 ran faster than on V24. Criteo Q14 accounted for most of the overall change. Excluding it, elapsed time across the other 61 queries increased by 0.077% and CPU time by 1.29%. Seven flagged queries remained slower than on V24. These were TPC-H Q01, Q08, Q10 and Q12 and Criteo Q07, Q15 and Q20. The active executable was verified after deployment. The tables show measurements taken before activation.

**ES** · Consultas en las que KSE registró menos tiempo, CPU y RSS a la vez, entre las que coincidieron con la referencia en ambos motores.

**EN** · Queries where KSE recorded lower latency, CPU time and RSS together, among those matching the reference on both engines.

**ClickHouse 25.8.33.6 56/56 · DuckDB 1.4.4 57/57**

**ES** · Solo se suman las consultas con resultados equivalentes en los tres motores. Se excluyen cinco resultados de cada rival en SF1 por diferencias en decimales o encabezados y Q19 de Criteo por un error de ClickHouse. Los totales suman medianas por consulta. El RSS es el mayor de los picos medianos del proceso y puede incluir memoria de consultas anteriores.

**EN** · Totals cover matching results across all three engines. Five SF1 results per competitor differed in decimals or headers. ClickHouse failed on Criteo Q19. Times sum per-query medians. RSS is the maximum of median process peaks and may include memory from earlier queries.

| Datos / Data | Motor / Engine | Exactas / Exact | Comparadas / Compared | ms | CPU ms | RSS MiB |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| TPC-H SF1 | KSE V24 | 22/22 | 17 | 833.7229 | 956.5397 | 264.6133 |
| TPC-H SF1 | KSE V27 | 22/22 | 17 | 781.5278 | 884.2438 | 238.0078 |
| TPC-H SF1 | ClickHouse 25.8.33.6 | 17/22 | 17 | 9173.1777 | 33488.3695 | 4966.7500 |
| TPC-H SF1 | DuckDB 1.4.4 | 17/22 | 17 | 1202.6402 | 3618.8559 | 377.5430 |
| NYC | KSE V24 | 20/20 | 20 | 23.9634 | 20.7311 | 36.1641 |
| NYC | KSE V27 | 20/20 | 20 | 17.7583 | 14.3513 | 30.7051 |
| NYC | ClickHouse 25.8.33.6 | 20/20 | 20 | 2531.0679 | 8877.9746 | 768.6289 |
| NYC | DuckDB 1.4.4 | 20/20 | 20 | 2220.4426 | 7781.3141 | 268.6523 |
| Criteo | KSE V24 | 20/20 | 19 | 86825.4863 | 126753.3341 | 49.9688 |
| Criteo | KSE V27 | 20/20 | 19 | 81076.7731 | 110392.3608 | 48.8750 |
| Criteo | ClickHouse 25.8.33.6 | 19/20 | 19 | 902096.9485 | 2261519.3873 | 4658.0586 |
| Criteo | DuckDB 1.4.4 | 20/20 | 19 | 2246249.7970 | 2395044.0762 | 7543.3594 |

**Criteo sin Q09 / excluding Q09** · KSE V24 86823.2694 ms · KSE V27 81074.5069 ms · ClickHouse 25.8.33.6 472857.9794 ms · DuckDB 1.4.4 1785859.3897 ms

**Apertura / Opening** · ms / CPU ms / RSS MiB

| Datos / Data | KSE V24 | KSE V27 | ClickHouse 25.8.33.6 | DuckDB 1.4.4 |
| --- | ---: | ---: | ---: | ---: |
| TPC-H SF1 | 2529.0678 / 2344.3010 / 202.9160 | 2321.8531 / 2243.5865 / 202.9785 | 440.8872 / 522.5840 / 689.6562 | 23.7333 / 19.4817 / 38.2344 |
| NYC | 12947.5352 / 21781.0180 / 120.5195 | 12870.4212 / 22076.4650 / 108.9453 | 445.6452 / 570.7560 / 697.9648 | 21.7702 / 17.9893 / 38.0977 |
| Criteo | 171.6068 / 98.8700 / 29.0547 | 169.5948 / 97.2320 / 29.1133 | — / 8423.5120 / 790.1250 | 17.9314 / 16.2380 / 37.8672 |

**ES** · La apertura incluye el arranque del servidor de KSE o ClickHouse. DuckDB abre el catálogo mediante su API C. En Criteo medí la CPU y la memoria de ClickHouse antes de iniciar el cliente, sin registrar el instante de disponibilidad. En Taxis, las dos versiones de KSE usan proyecciones automáticas en esta tabla.

**EN** · Opening includes starting the KSE or ClickHouse server. DuckDB opens the catalog through its C API. For ClickHouse on Criteo, I measured CPU and memory before starting the client, without timing readiness. For NYC taxis, both KSE versions in this table use automatic projections.

**ES** · Con las cuatro proyecciones fijas del despliegue, la mediana de apertura de Taxis fue de 13,309 s en V24 y 13,415 s en V27. La CPU pasó de 10,22 a 9,23 s. Seis aperturas por versión y 240 resultados exactos.

**EN** · With the four fixed projections used by the deployment, median taxi opening took 13.309 s on V24 and 13.415 s on V27. CPU time went from 10.22 to 9.23 s. Six openings per version and 240 correct results.

**Reconstrucción de índices de Criteo / Criteo index rebuild** · 546.61 s · CPU 555.30 s · RSS 1301.93 MiB

**ES** · Prueba interna en Oracle Linux 9.8 con un AMD EPYC 7J13 y 30,9 GiB de RAM visible para el sistema. Procesos nativos sin contenedores, con cuatro CPU lógicas en dos núcleos y un límite de 12 GiB por proceso de prueba. En SF1 y taxis se hicieron seis pasadas por versión de KSE y tres por rival con tablas nativas. En Criteo se hicieron tres por versión de KSE con archivos preparados y una por rival con MergeTree en ClickHouse y Parquet en DuckDB. El coste de reconstrucción parte de columnas existentes. La medición comenzó después de abrir la base. Los formatos y el número de pasadas limitan la comparación. ClickHouse rechazó Q19 de Criteo con el código 48. Para SF1 se usaron las variantes de SQL de cada motor y resultados guardados de SQL Server. Prueba derivada de TPC-H sin certificación del TPC.

**EN** · Internal test on Oracle Linux 9.8 with an AMD EPYC 7J13 and 30.9 GiB of RAM visible to the OS. Native processes ran without containers on four logical CPUs across two cores with a 12 GiB limit per test process. SF1 and NYC used six passes per KSE version and three per competitor with native tables. Criteo used three passes per KSE version with prepared files and one per competitor with MergeTree on ClickHouse and Parquet on DuckDB. Rebuild costs start from existing columns. Timing began after opening. Formats and pass counts limit comparability. ClickHouse rejected Criteo Q19 with error 48. SF1 used engine-specific SQL variants and saved SQL Server results. This TPC-H-derived workload is not TPC certified.

**ms / CPU ms / RSS MiB** · † Diferencia de resultado o encabezado / Output or header mismatch · — Error de ejecución / Execution error

**ES** · Validación de V27 tras la activación en el servidor de pruebas. La huella del ejecutable coincide con la versión evaluada. Pasaron 22 consultas de TPC-H, 80 de los conjuntos de compatibilidad y 2.228 verificaciones adicionales. Antes del despliegue también se probaron 12 consultas reservadas y 48 variantes de parámetros.

**EN** · Post-deployment verification of V27 on the test server. The active executable matched the evaluated binary. All 22 TPC-H queries, 80 existing suite queries and 2,228 additional checks passed. Pre-deployment testing included 12 held-out statements and 48 parameter variants.

| TPC-H SF1 | KSE V24 | KSE V27 | ClickHouse 25.8.33.6 | DuckDB 1.4.4 |
| --- | ---: | ---: | ---: | ---: |
| Q01 | 70.1564 / 128.9706 / 120.6406 | 70.7646 / 130.4371 / 120.7617 | 221.9930 / 822.6597 / 718.5312 † | 192.4903 / 362.5629 / 124.8633 † |
| Q02 | 22.4413 / 21.7611 / 128.7891 | 22.5346 / 21.8364 / 128.8984 | 83.0008 / 229.9322 / 849.4375 | 37.6430 / 65.2582 / 175.0117 |
| Q03 | 69.6736 / 68.6738 / 150.7773 | 67.7925 / 66.9187 / 150.8867 | 202.4321 / 712.0136 / 1174.9531 | 71.3751 / 162.4145 / 185.8711 |
| Q04 | 32.4055 / 31.7862 / 165.0859 | 15.1560 / 14.7265 / 150.9492 | 129.9095 / 474.0090 / 1172.8633 | 82.8675 / 164.7331 / 213.1992 |
| Q05 | 36.5328 / 35.9840 / 176.5391 | 36.4190 / 35.8555 / 162.3945 | 382.3263 / 1437.5414 / 1497.4453 | 57.6571 / 162.9899 / 218.2266 |
| Q06 | 8.3057 / 7.9673 / 176.5391 | 8.4331 / 8.1310 / 162.3945 | 59.1424 / 221.6558 / 1462.0742 | 17.0430 / 63.5955 / 218.3125 |
| Q07 | 29.7812 / 29.2898 / 176.5391 | 31.5558 / 31.0631 / 162.4570 | 492.5779 / 1571.2405 / 1548.0039 | 51.3573 / 170.3031 / 230.4258 |
| Q08 | 24.7106 / 24.2536 / 176.6016 | 25.9074 / 25.4291 / 162.4570 | 624.6086 / 2370.7092 / 1670.4922 † | 55.6603 / 151.1463 / 238.2500 † |
| Q09 | 104.2574 / 103.1790 / 183.6094 | 106.7487 / 105.6109 / 169.4688 | 902.1687 / 3471.1409 / 1916.1602 | 159.1503 / 566.3914 / 366.3281 |
| Q10 | 84.8352 / 148.4717 / 234.8672 | 87.0999 / 137.7717 / 221.1836 | 191.2092 / 686.4027 / 1904.6562 | 107.0652 / 306.1031 / 362.8281 |
| Q11 | 11.3281 / 10.6284 / 234.8672 | 11.3088 / 10.5209 / 221.1562 | 37.6882 / 107.6032 / 1892.7617 | 16.9950 / 46.2353 / 355.9805 |
| Q12 | 32.9812 / 32.2896 / 234.8672 | 36.2010 / 35.5379 / 221.1562 | 94.3962 / 349.8575 / 1798.0078 | 43.4043 / 159.4500 / 355.5039 |
| Q13 | 147.8819 / 225.9121 / 261.4844 | 130.5643 / 200.8874 / 231.2617 | 458.6668 / 1344.0691 / 1790.1562 | 185.3890 / 611.5015 / 377.5430 |
| Q14 | 24.0227 / 23.5630 / 261.4844 | 20.8290 / 20.3572 / 231.2617 | 56.7395 / 199.2505 / 1724.9102 † | 28.2168 / 85.7538 / 377.0195 † |
| Q15 | 16.9665 / 16.5980 / 261.4844 | 15.9798 / 15.5583 / 231.2617 | 101.0259 / 357.6508 / 1711.4219 | 26.7499 / 96.0696 / 352.6016 |
| Q16 | 39.9325 / 30.1948 / 261.5469 | 40.2624 / 30.8126 / 231.2617 | 56.7749 / 95.2038 / 1657.4023 | 56.7627 / 131.0108 / 358.2305 |
| Q17 | 18.3246 / 15.7397 / 261.5469 | 18.6162 / 15.8471 / 231.2617 | 197.6552 / 738.5669 / 1486.2148 † | 45.5444 / 161.6135 / 362.7734 † |
| Q18 | 27.5875 / 27.0439 / 261.5469 | 24.9880 / 24.4606 / 235.1895 | 137.1792 / 460.6401 / 1455.4414 † | 194.7140 / 745.0805 / 396.4219 † |
| Q19 | 21.2329 / 20.7830 / 264.6133 | 20.2479 / 19.7924 / 236.4785 | 176.7354 / 658.5959 / 1424.9531 | 66.6906 / 202.9041 / 371.5234 |
| Q20 | 31.6778 / 31.0638 / 263.7656 | 31.3582 / 30.7847 / 237.1230 | 60.6235 / 191.0882 / 1335.3594 | 44.1220 / 150.3740 / 360.8203 |
| Q21 | 127.0230 / 125.8900 / 263.5391 | 103.0578 / 102.0796 / 236.4902 | 5685.8987 / 21440.0333 / 4954.1250 | 143.0241 / 480.2297 / 352.1562 |
| Q22 | 16.4664 / 16.0673 / 263.5391 | 16.8082 / 16.3562 / 238.0078 | 58.6013 / 140.3318 / 4966.7500 | 35.3442 / 79.2922 / 351.8203 |

| NYC | KSE V24 | KSE V27 | ClickHouse 25.8.33.6 | DuckDB 1.4.4 |
| --- | ---: | ---: | ---: | ---: |
| Q01 | 0.5139 / 0.2737 / 34.4395 | 0.5387 / 0.2893 / 28.9141 | 1.7814 / 2.1971 / 703.8633 | 2.8997 / 2.9701 / 39.5820 |
| Q02 | 0.2734 / 0.1211 / 34.4414 | 0.2986 / 0.1276 / 28.9141 | 345.2842 / 668.4432 / 711.6992 | 297.2535 / 408.2207 / 218.1875 |
| Q03 | 0.2676 / 0.1293 / 34.4434 | 0.2921 / 0.1418 / 28.9180 | 119.9410 / 454.6068 / 719.7891 | 90.4345 / 353.3925 / 219.0273 |
| Q04 | 0.3066 / 0.1623 / 34.4551 | 0.3038 / 0.1632 / 28.9316 | 52.4937 / 187.6772 / 724.2031 | 240.2400 / 810.5407 / 262.8555 |
| Q05 | 0.2319 / 0.1048 / 34.5176 | 0.2732 / 0.1219 / 28.9941 | 67.0266 / 246.4606 / 727.9414 | 20.8941 / 79.8348 / 263.3555 |
| Q06 | 1.3426 / 1.2085 / 34.5176 | 0.6869 / 0.5445 / 28.9941 | 111.2697 / 429.9237 / 732.9688 | 49.2561 / 192.3221 / 263.4883 |
| Q07 | 0.2445 / 0.0991 / 34.5176 | 0.2437 / 0.1005 / 28.9941 | 145.6370 / 556.0754 / 739.1641 | 12.1353 / 45.3942 / 264.1172 |
| Q08 | 8.6351 / 8.4488 / 34.5176 | 4.5899 / 4.3990 / 28.9941 | 95.8251 / 249.8152 / 752.4844 | 200.5734 / 788.9962 / 264.4609 |
| Q09 | 0.9561 / 0.8048 / 34.5176 | 0.5734 / 0.4186 / 28.9941 | 7.1536 / 15.7365 / 754.5352 | 5.3845 / 18.4381 / 263.8594 |
| Q10 | 0.2671 / 0.1231 / 34.5176 | 0.2911 / 0.1401 / 29.0566 | 159.6667 / 596.4835 / 755.8125 | 229.3237 / 900.9946 / 265.0938 |
| Q11 | 0.2455 / 0.1065 / 34.5176 | 0.2720 / 0.1149 / 29.0566 | 173.2949 / 674.6738 / 759.0625 | 162.8432 / 640.8896 / 265.2383 |
| Q12 | 0.2577 / 0.1179 / 34.5176 | 0.2773 / 0.1247 / 29.0566 | 164.0037 / 633.7592 / 759.0039 | 128.4128 / 504.6358 / 265.2422 |
| Q13 | 0.3933 / 0.2378 / 34.5898 | 0.4051 / 0.2413 / 29.1289 | 180.1802 / 686.7417 / 757.6406 | 142.1652 / 555.3541 / 265.3047 |
| Q14 | 0.2348 / 0.1002 / 34.5898 | 0.2508 / 0.1042 / 29.1289 | 302.2215 / 1176.2902 / 764.3086 | 118.3550 / 464.0061 / 265.3203 |
| Q15 | 0.6386 / 0.3823 / 34.6426 | 0.6878 / 0.4198 / 29.1816 | 234.1381 / 909.2584 / 765.3789 | 152.8678 / 595.2958 / 265.3750 |
| Q16 | 4.7086 / 4.5117 / 36.1641 | 4.0520 / 3.8399 / 30.7051 | 15.1951 / 48.0064 / 766.6445 | 94.2724 / 358.5680 / 268.5039 |
| Q17 | 0.3685 / 0.2169 / 36.1641 | 0.3987 / 0.2236 / 30.7051 | 175.6391 / 664.8060 / 766.6641 | 141.7944 / 554.8560 / 268.5859 |
| Q18 | 0.9778 / 0.8325 / 36.1641 | 0.9068 / 0.7686 / 30.7051 | 155.5995 / 604.4005 / 768.6289 | 59.7269 / 232.7666 / 268.6523 |
| Q19 | 2.8119 / 2.6199 / 36.1641 | 2.1390 / 1.9530 / 30.7051 | 14.5172 / 46.2474 / 766.1211 | 65.9276 / 256.2103 / 268.3477 |
| Q20 | 0.2878 / 0.1298 / 36.1641 | 0.2773 / 0.1147 / 30.7051 | 10.1996 / 26.3717 / 768.5156 | 5.6827 / 17.6278 / 267.7227 |

| Criteo | KSE V24 | KSE V27 | ClickHouse 25.8.33.6 | DuckDB 1.4.4 |
| --- | ---: | ---: | ---: | ---: |
| Q01 | 0.6486 / 0.3953 / 29.7891 | 0.6848 / 0.4259 / 29.7852 | 240.4362 / 242.9678 / 806.5234 | 1514.5416 / 5344.2922 / 163.7891 |
| Q02 | 4.0538 / 3.8461 / 29.9922 | 3.9778 / 3.7895 / 29.9258 | 7783.3314 / 27933.7049 / 852.2266 | 23011.3330 / 87991.5807 / 274.1641 |
| Q03 | 0.7672 / 0.5827 / 30.1328 | 0.7625 / 0.5845 / 30.0664 | 13808.3461 / 52628.8734 / 892.6523 | 9410.4981 / 37057.3410 / 280.7891 |
| Q04 | 2.0131 / 1.8297 / 30.1484 | 1.8826 / 1.7320 / 30.0820 | 177.9569 / 361.8124 / 889.9336 | 2733.1899 / 2994.1348 / 291.1602 |
| Q05 | 17750.3708 / 7931.2747 / 32.4453 | 17740.2539 / 7885.1876 / 31.9961 | 35417.7444 / 41961.3651 / 894.8008 | 107461.7486 / 29630.3858 / 359.1953 |
| Q06 | 1.7650 / 1.5043 / 31.6758 | 1.8006 / 1.5553 / 31.6875 | 33196.5932 / 119866.1980 / 912.2344 | 317324.5653 / 187420.5388 / 754.3477 |
| Q07 | 13782.4038 / 12272.1506 / 32.2539 | 13784.7019 / 11890.6606 / 31.9922 | 84781.6416 / 115499.8397 / 927.3906 | 250416.6502 / 167686.1090 / 1028.3125 |
| Q08 | 3321.5816 / 2522.7601 / 34.7500 | 3300.5304 / 2510.3637 / 34.1094 | 6815.9561 / 15895.6225 / 956.0430 | 317499.2263 / 120815.6011 / 1352.1055 |
| Q09 | 2.2170 / 1.9363 / 33.6875 | 2.2661 / 1.9984 / 33.1172 | 429238.9691 / 798006.9082 / 1155.0156 | 460390.4073 / 810216.0696 / 2383.6758 |
| Q10 | 13730.0086 / 27121.7873 / 37.2305 | 13815.4445 / 28309.1852 / 36.6602 | 67040.3716 / 255748.9127 / 1183.6562 | 79631.3688 / 165100.3258 / 2795.6797 |
| Q11 | 2546.8238 / 2485.8496 / 37.2344 | 2583.4376 / 2527.5047 / 36.6602 | 36688.8057 / 115162.0846 / 1178.1758 | 175825.4678 / 205031.8431 / 2800.3164 |
| Q12 | 602.6128 / 598.2166 / 37.2344 | 604.1235 / 599.6907 / 36.6602 | 15077.0946 / 51518.3708 / 4658.0586 | 24914.5337 / 59090.9702 / 7495.7617 |
| Q13 | 305.3404 / 302.8760 / 37.2344 | 298.5010 / 296.0689 / 36.6602 | 7326.2513 / 28528.9659 / 4624.7656 | 12170.8975 / 40144.0055 / 7543.3594 |
| Q14 | 33914.2666 / 72660.4509 / 49.4961 | 28061.6853 / 55502.4731 / 42.3789 | 83784.0766 / 323592.9745 / 2789.3359 | 167514.3056 / 200108.4786 / 5393.8281 |
| Q15 | 135.0024 / 133.8363 / 49.4961 | 137.2852 / 135.9550 / 42.5039 | 55867.3107 / 220045.0453 / 1179.7188 | 85324.8903 / 110544.5531 / 3856.0078 |
| Q16 | 0.7440 / 0.5325 / 49.4961 | 0.8263 / 0.5966 / 42.5039 | 8173.2154 / 32050.2891 / 1087.0469 | 9830.8062 / 37702.4828 / 2840.9961 |
| Q17 | 70.1396 / 69.3895 / 49.4961 | 68.8403 / 68.1109 / 42.5039 | 9673.0098 / 37956.0694 / 1078.0742 | 24101.2686 / 47393.5331 / 2843.7930 |
| Q18 | 4.3640 / 2.4363 / 49.5000 | 4.5649 / 2.5832 / 42.5078 | 4528.4659 / 17233.8128 / 1049.1641 | 12302.2284 / 13670.0769 / 2867.7188 |
| Q19 | 11.0783 / 9.1714 / 49.5078 | 10.7666 / 9.7140 / 42.9766 | — | 13126.0703 / 5827.2259 / 3044.2539 |
| Q20 | 650.3632 / 641.6793 / 49.9688 | 665.2035 / 653.8949 / 48.8750 | 2477.3718 / 7285.5703 / 1045.4297 | 164871.8697 / 67101.7540 / 3035.5625 |

</details>

---

## Measurements / Mediciones

<details>
<summary>V8 · Prueba anterior de la ficha de LinkedIn / Earlier LinkedIn fact sheet test</summary>

**ES** · La ficha de LinkedIn recoge otra prueba, con V8 en un servidor distinto. Al repetir las 20 consultas de Criteo con la base abierta, KSE tardó 38 s frente a 4 min 4 s de DuckDB 1.4.4. En taxis fueron 27 ms y 286 ms. Al incluir la apertura y la primera ejecución en taxis, DuckDB fue más rápido.

**EN** · The LinkedIn fact sheet covers a separate V8 test on a different server. With the database open, the 20 repeated Criteo queries took 38 s on KSE and 4 min 4 s on DuckDB 1.4.4. The NYC taxi queries took 27 ms and 286 ms. DuckDB was faster on NYC when including opening and the first run.

**ES** · En la prueba de Criteo, KSE fue más rápido en 17 de 20 consultas. DuckDB ganó en Q05, Q08 y Q20. Q09 sumó el 53 % del tiempo de DuckDB. Al excluirla, la relación de tiempos pasa de 6,36 a 2,99 veces a favor de KSE. El motor aprovechó cálculos previos. Preparar esas estructuras en otra máquina añadió 510,14 segundos y aumentó el archivo de 93,03 a 109,32 GB.

**EN** · On Criteo, KSE was faster on 17 of the 20 queries. DuckDB won on Q05, Q08 and Q20. Q09 accounted for 53% of DuckDB’s time. Without it, the time ratio drops from 6.36× to 2.99× in KSE’s favor. KSE used precomputed aggregates. Preparing those structures on another machine added 510.14 seconds and increased the file from 93.03 to 109.32 GB.

**EN** · Each row covers the same 20 statements unless marked **19**. For Criteo, ClickHouse rejected Q19 (correlated subquery with `DISTINCT`, error 48). The two rows marked **19** omit Q19 on both sides. Times include result delivery. Opening is separate from query execution.

**ES** · Cada fila cubre las mismas 20 sentencias salvo las marcadas con **19**. En Criteo, ClickHouse rechazó Q19 (subconsulta correlacionada con `DISTINCT`, error 48). Las dos filas de **19** omiten Q19 en ambos motores. Los tiempos incluyen la entrega de resultados. La apertura se mide por separado.

### Elapsed time / Tiempo transcurrido

| Data | Engine / Motor | SQL | Open / Apertura (ms) | First / Primera (ms) | Open + first / Inicio total (ms) | Repeat / Repetición (ms) |
|---|---|---:|---:|---:|---:|---:|
| NYC | KSE V8 | 20 | 8 296.51 | 31.23 | 8 327.75 | 27.23 |
| NYC | DuckDB | 20 | 20.41 | 568.11 | 588.52 | 285.91 |
| NYC | ClickHouse | 20 | 372.26 | 731.44 | 1 103.70 | 373.93 |
| Criteo | KSE V8 | 20 | 130.94 | 47 582.53 | 47 713.47 | 38 294.12 |
| Criteo | KSE V8 | **19** | 130.94 | 47 573.37 | 47 704.32 | 38 286.43 |
| Criteo | DuckDB | 20 | 60.82 | 570 060.97 | 570 121.80 | 243 585.52 |
| Criteo | ClickHouse | **19** | 364.23 | 317 099.26 | 317 463.49 | 255 646.11 |

### CPU and memory / CPU y memoria

| Data | Engine / Motor | SQL | CPU open / apertura (s) | CPU first / primera (s) | CPU repeat / repetición (s) | RSS open / apertura (MiB) | RSS first / primera (MiB) | RSS repeat / repetición (MiB) |
|---|---|---:|---:|---:|---:|---:|---:|---:|
| NYC | KSE V8 | 20 | 13.8440 | 0.0267 | 0.0248 | 108.57 | 32.77 | 32.79 |
| NYC | DuckDB | 20 | 0.0166 | 7.9056 | 7.8661 | 38.42 | 502.52 | 493.93 |
| NYC | ClickHouse | 20 | 0.4190 | 8.3373 | 8.2736 | 701.07 | 894.85 | 905.68 |
| Criteo | KSE V8 | 20 | 0.0465 | 88.5315 | 83.9115 | 28.97 | 108.09 | 100.44 |
| Criteo | KSE V8 | **19** | 0.0465 | 88.5238 | 83.9040 | 28.97 | 108.09 | 100.44 |
| Criteo | DuckDB | 20 | 0.0566 | 1 674.3990 | 1 550.8205 | 60.15 | 82 509.02 | 83 287.47 |
| Criteo | ClickHouse | **19** | 0.4722 | 1 900.6137 | 1 986.6562 | 768.74 | 6 840.05 | 6 333.33 |

**EN** · CPU seconds add work across threads. RSS measures resident process memory. It excludes parts of the Linux file cache. Opening, preparation and queries have different memory costs. The table reports the largest per-query RSS statistic for each pass and the opening peak separately.

**ES** · Los segundos de CPU suman el trabajo de los hilos. El RSS mide la memoria residente del proceso y deja fuera parte de la caché de archivos de Linux. La preparación, la apertura y las consultas tienen costes de memoria distintos. La tabla muestra el mayor valor de RSS entre las consultas de cada pasada y el pico de apertura por separado.

</details>

<details>
<summary>Descargas y volumen de datos / Downloads and data volume</summary>

| Source / Fuente | Coverage / Cobertura | Rows / Filas | Parquet files / Archivos | Parquet bytes | Columns tested / Columnas evaluadas |
|---|---|---:|---:|---:|---:|
| [NYC TLC · Yellow Taxi Trip Records](https://www.nyc.gov/site/tlc/about/tlc-trip-record-data.page) | 2025-01 → 2025-12 | 48 722 602 | 12 | 829 973 299 | 7 |
| [Criteo · CriteoClickLogs](https://huggingface.co/datasets/criteo/CriteoClickLogs) · [download snapshot / versión descargada](https://huggingface.co/datasets/criteo/CriteoClickLogs/tree/e11d69ae913b16cdd7387706a2133def0fdc6ced) | 2015-02-15 → 2015-03-10 | 4 373 472 329 | 6 027 | 275 914 326 123 | 22 |

**EN** · NYC includes every row in the twelve monthly files, even when the pickup date falls outside the file month. Criteo covers 24 days of anonymized advertising logs. The download audit checked SHA-256 for all 6,027 Parquet files and counted rows from their metadata. These are input sizes. Queries ran on prepared native tables or files. A query can skip data or use aggregates.

**ES** · NYC incluye todas las filas de los doce archivos mensuales, incluso los viajes cuya fecha cae fuera del mes del archivo. Criteo cubre 24 días de registros publicitarios anonimizados. La auditoría de descarga verificó el SHA-256 de los 6.027 archivos Parquet y contó las filas en sus metadatos. Los tamaños corresponden a las fuentes. Las consultas operaron sobre tablas o archivos nativos preparados y podían omitir datos o usar agregados.

<details>
<summary>NYC · Monthly downloads and checksums / Descargas mensuales y huellas</summary>

| Parquet | Rows / Filas | Bytes | SHA-256 |
|---|---:|---:|---|
| [yellow_tripdata_2025-01.parquet](https://d37ci6vzurychx.cloudfront.net/trip-data/yellow_tripdata_2025-01.parquet) | 3 475 226 | 59 158 238 | `9af277e4c0d3f9deb30644da822981e1e7df6af58313170fd3aa8a474485488a` |
| [yellow_tripdata_2025-02.parquet](https://d37ci6vzurychx.cloudfront.net/trip-data/yellow_tripdata_2025-02.parquet) | 3 577 543 | 60 343 086 | `037cba555a73663f3a51a2c27816e40e3feb364769942bdf122b9da31e377bd3` |
| [yellow_tripdata_2025-03.parquet](https://d37ci6vzurychx.cloudfront.net/trip-data/yellow_tripdata_2025-03.parquet) | 4 145 257 | 69 964 745 | `20c4b77cce457b7cfdae77c5069ca7dc91c167f876a41467f4502ab69487a186` |
| [yellow_tripdata_2025-04.parquet](https://d37ci6vzurychx.cloudfront.net/trip-data/yellow_tripdata_2025-04.parquet) | 3 970 553 | 67 352 824 | `6f98938de9380a3f85600533816f0dc0e6d9b5b210e485d623952bac599bbe28` |
| [yellow_tripdata_2025-05.parquet](https://d37ci6vzurychx.cloudfront.net/trip-data/yellow_tripdata_2025-05.parquet) | 4 591 845 | 77 837 865 | `7ef46bcd0fceee7f8c0bb38a532be05bceefabb512d4bb0b32a7727dd862b15c` |
| [yellow_tripdata_2025-06.parquet](https://d37ci6vzurychx.cloudfront.net/trip-data/yellow_tripdata_2025-06.parquet) | 4 322 960 | 73 542 954 | `1bea7f5b09c744414451fa7fef09fbc5a393ffb1621c859be6ba0df23a14e1b6` |
| [yellow_tripdata_2025-07.parquet](https://d37ci6vzurychx.cloudfront.net/trip-data/yellow_tripdata_2025-07.parquet) | 3 898 963 | 66 943 728 | `1efa6a0458dc60341f7f81dcbb5015af731f42d1a109f4e0d594dd46970fd4ef` |
| [yellow_tripdata_2025-08.parquet](https://d37ci6vzurychx.cloudfront.net/trip-data/yellow_tripdata_2025-08.parquet) | 3 574 091 | 62 293 743 | `b982ace703e3564d92e94edae5ec93515f4f1fb07a5b95e7404c32464c1a6a89` |
| [yellow_tripdata_2025-09.parquet](https://d37ci6vzurychx.cloudfront.net/trip-data/yellow_tripdata_2025-09.parquet) | 4 251 015 | 72 432 945 | `cd39b9901f01d1fd752d45cbaec91ee5f68c4dddf9e261e938c1dbab404644c7` |
| [yellow_tripdata_2025-10.parquet](https://d37ci6vzurychx.cloudfront.net/trip-data/yellow_tripdata_2025-10.parquet) | 4 428 699 | 75 267 589 | `e1f63caf331bc6230d9c6f757cb88e55fdc2bddde185fb414d2c947abdc773c3` |
| [yellow_tripdata_2025-11.parquet](https://d37ci6vzurychx.cloudfront.net/trip-data/yellow_tripdata_2025-11.parquet) | 4 181 444 | 71 134 255 | `2cf2f3127f96d4d5dea30f8afe05119cf8e4ba57bd9e60b789d3f296fc8459ab` |
| [yellow_tripdata_2025-12.parquet](https://d37ci6vzurychx.cloudfront.net/trip-data/yellow_tripdata_2025-12.parquet) | 4 305 006 | 73 701 327 | `eaba7ff61ebb6453fc6f673fda43d621380307f869b768b124992e8486c785e1` |

</details>

</details>

<details>
<summary>Servidor, método y límites / Server, method and limitations</summary>

**KSE V8** · Versión experimental en C++ sin réplica independiente. / Experimental C++ build awaiting independent replication.

| Component / Componente | Configuration / Configuración |
|---|---|
| Oracle Cloud Infrastructure | Linux · 16 OCPU · 32 logical CPUs / CPU lógicas · 128 GiB RAM |
| KSE V8 | Local service / Servicio local · 32 workers max · 1 active query / consulta activa · `max_report_memory_mb = 4096` |
| DuckDB 1.4.4 | Native API / API nativa · 32 threads / hilos · `memory_limit = 84 000 000 000 B` |
| ClickHouse 25.8.33.6 | Local service / Servicio local · `max_threads = 32` · `max_memory_usage = 84 000 000 000 B` · `use_query_cache = 0` |
| ClickHouse · Criteo | 70 active parts / partes activas · `cast_keep_nullable = 1` · `allow_experimental_correlated_subqueries = 1` |

**EN** · All three engines could use the same 32 logical CPUs. Actual parallelism varied by operation. KSE capped one reduction step at 16 workers. Memory settings have different scopes. The session record identifies the image as Oracle Linux 9.8. The launcher started native processes under systemd with private networking and a 108 GiB memory limit. Linux reported 125.27 GiB of visible RAM. The exact CPU model, CPU quota and an independent OS version capture were unavailable.

- One query at a time, fixed order. The first pass starts after opening. There was no verified cold-cache reset. Criteo had one further pass. NYC had two, summarized by the median for each query. Totals sum unrounded query statistics. The sample is too small for a statistical guarantee.
- I checked the SQL fingerprints, column names and ordered values against saved reference answers. NYC numbers were compared as decimals. Criteo kept text values, leading zeros and nulls. The 40 statements below use the benchmark dialect, including `LIMIT`. The exercise tests these statements only.
- Loading, building structures and merging parts fall outside these timings. The engines used different physical layouts. The results do not establish an end-to-end cost advantage for frequently refreshed data.

**ES** · Los tres motores podían usar las mismas 32 CPU lógicas. El paralelismo efectivo dependió de la operación. KSE limitó una etapa de reducción a 16 trabajadores. Los ajustes de memoria tienen alcances distintos. El registro de sesión identifica la imagen como Oracle Linux 9.8. El lanzador inició procesos nativos bajo systemd con red privada y un límite de memoria de 108 GiB. Linux reportó 125,27 GiB de RAM visible. No se conservaron el modelo exacto de CPU, la cuota de CPU ni una captura independiente de la versión del sistema.

- Se ejecutó una consulta a la vez, en orden fijo. La primera pasada empieza después de la apertura. No se verificó un vaciado de caché. Criteo tuvo una repetición y NYC dos. Para NYC se tomó la mediana por consulta. Los totales suman las mediciones sin redondear. La muestra es insuficiente para una garantía estadística.
- Verifiqué las huellas del SQL, los nombres de columna y los valores en orden frente a respuestas de referencia guardadas. En NYC comparé los números como decimales. En Criteo conservé el texto, los ceros a la izquierda y los nulos. Las 40 sentencias usan el dialecto de la prueba, incluido `LIMIT`. El alcance se limita a estas consultas.
- La carga, la construcción de estructuras y la consolidación de partes quedan fuera de estos tiempos. Cada motor usó su propia organización física. Para datos con actualizaciones frecuentes queda por medir el coste del ciclo completo.

<details>
<summary>Separate experiment · Another build on 4 logical CPUs / Otra versión con 4 CPU lógicas</summary>

**EN** · A second OCI machine ran Oracle Linux 9.8 on AMD EPYC 7J13 with 4 OCPU and 32 GiB of RAM. It ran native processes under systemd. The NYC test alternated V8 and V9 five times per build on four logical CPUs (two physical cores), with a 12 GiB process limit. Criteo had two passes per build on the same profile. All 280 responses matched. V9 opened NYC slightly faster, but both query batches took slightly longer. V9 was ruled out for deployment.

**ES** · La segunda máquina de OCI usó Oracle Linux 9.8 sobre AMD EPYC 7J13 con 4 OCPU y 32 GiB de RAM. Los procesos se ejecutaron directamente bajo systemd. En NYC alterné V8 y V9 cinco veces por versión con cuatro CPU lógicas (dos núcleos físicos) y un límite de 12 GiB por proceso. En Criteo se hicieron dos pasadas por versión con el mismo perfil. Las 280 respuestas coincidieron. V9 abrió NYC algo más rápido, pero ambos lotes de consultas tardaron un poco más. V9 se descartó para despliegue.

| Data | KSE | Median open / Mediana de apertura (ms) | Sum of query medians / Suma de medianas (ms) | CPU (ms) |
|---|---|---:|---:|---:|
| NYC | V8 | 20 275.31 | 36.83 | 33.41 |
| NYC | V9 | 19 909.80 | 37.44 | 33.87 |
| Criteo | V8 | 170.74 | 90 086.47 | 131 032.99 |
| Criteo | V9 | 171.36 | 90 726.65 | 131 283.77 |

</details>

</details>

## SQL

<details>
<summary>SQL de taxis y Criteo · Tiempos de V8 / NYC and Criteo SQL · V8 timings</summary>

**EN** · Expand either dataset for per-query timings and the executed statements. Explanatory comments are omitted. Time columns are milliseconds. A dash marks the failed query. Output rows count returned records, not input rows scanned.

**ES** · Abre cada conjunto para ver los tiempos por consulta y las sentencias ejecutadas. Se omitieron comentarios explicativos. Los tiempos están en milisegundos. El guion identifica la consulta fallida. Las filas de salida son los registros devueltos, independientemente de cuántas filas se leyeron.

- **NYC** · `taxis_2025` · `source_month` (YYYYMM), `pickup_date` (YYYYMMDD), `pickup_hour`, `pickup_zone`, `passenger_count`, `passenger_missing`, `fare_cents`.
- **Criteo** · `clicks` · `day`, `label`, `integer_feature_1…13`, `categorical_feature_1, 2, 5, 6, 9, 14, 17`.

</details>

<details>
<summary>NYC · 20 queries / 20 consultas · V8 · ms</summary>

| SQL | Rows / Filas | KSE 1 | DuckDB 1 | ClickHouse 1 | KSE ↻ | DuckDB ↻ | ClickHouse ↻ |
|---|---:|---:|---:|---:|---:|---:|---:|
| Q01 · volumen | 1 | 2.321 | 2.058 | 1.497 | 0.235 | 0.340 | 1.439 |
| Q02 · ingresos | 1 | 0.357 | 260.184 | 318.639 | 0.254 | 6.303 | 20.729 |
| Q03 · extremos | 1 | 0.320 | 14.916 | 34.009 | 0.303 | 10.175 | 16.989 |
| Q04 · zonas activas | 1 | 0.795 | 77.810 | 17.861 | 0.796 | 56.357 | 8.229 |
| Q05 · primer semestre | 1 | 0.298 | 3.686 | 15.944 | 0.269 | 3.044 | 11.916 |
| Q06 · tarifas negativas | 1 | 0.737 | 6.179 | 16.923 | 0.726 | 6.219 | 16.499 |
| Q07 · pasajeros faltantes | 1 | 0.224 | 2.173 | 29.909 | 0.216 | 1.885 | 19.844 |
| Q08 · nocturnos | 1 | 6.493 | 23.608 | 45.029 | 6.583 | 23.197 | 15.088 |
| Q09 · zona hora | 1 | 3.471 | 1.696 | 4.871 | 3.453 | 1.702 | 4.988 |
| Q10 · zonas seleccionadas | 5 | 0.685 | 29.601 | 28.519 | 0.672 | 29.140 | 28.964 |
| Q11 · meses | 12 | 0.310 | 19.580 | 25.396 | 0.311 | 19.328 | 37.857 |
| Q12 · hora punta | 24 | 0.318 | 15.094 | 22.779 | 0.313 | 15.176 | 22.819 |
| Q13 · zonas ingresos | 20 | 1.286 | 16.575 | 24.466 | 1.253 | 16.574 | 25.867 |
| Q14 · ocupacion | 10 | 0.343 | 14.619 | 40.645 | 0.311 | 14.509 | 39.896 |
| Q15 · mes hora | 288 | 0.685 | 18.061 | 32.625 | 0.539 | 18.115 | 34.587 |
| Q16 · zona hora punta | 50 | 6.910 | 21.370 | 7.461 | 5.285 | 21.626 | 9.386 |
| Q17 · zonas alta demanda | 61 | 1.282 | 16.749 | 29.322 | 1.310 | 16.785 | 23.643 |
| Q18 · tarifas altas | 1 | 0.805 | 8.343 | 22.849 | 0.818 | 7.632 | 22.737 |
| Q19 · dias por zona | 260 | 3.335 | 13.312 | 6.521 | 3.326 | 15.336 | 6.558 |
| Q20 · fin de ano | 12 | 0.261 | 2.498 | 6.173 | 0.260 | 2.470 | 5.890 |

1 = first / primera · ↻ = repeat / repetición

**Q01 · volumen**

```sql
SELECT COUNT(*) AS n FROM taxis_2025;
```

**Q02 · ingresos**

```sql
SELECT COUNT(*) AS n, SUM(fare_cents) AS centavos, SUM(passenger_count) AS pasajeros FROM taxis_2025;
```

**Q03 · extremos**

```sql
SELECT MIN(pickup_date) AS desde, MAX(pickup_date) AS hasta, MIN(fare_cents) AS minimo, MAX(fare_cents) AS maximo FROM taxis_2025;
```

**Q04 · zonas activas**

```sql
SELECT COUNT(DISTINCT pickup_zone) AS zonas FROM taxis_2025;
```

**Q05 · primer semestre**

```sql
SELECT COUNT(*) AS n, SUM(fare_cents) AS centavos FROM taxis_2025 WHERE source_month BETWEEN 202501 AND 202506;
```

**Q06 · tarifas negativas**

```sql
SELECT COUNT(*) AS n, SUM(fare_cents) AS centavos FROM taxis_2025 WHERE fare_cents < 0;
```

**Q07 · pasajeros faltantes**

```sql
SELECT COUNT(*) AS n, SUM(fare_cents) AS centavos FROM taxis_2025 WHERE passenger_missing = 1;
```

**Q08 · nocturnos**

```sql
SELECT COUNT(*) AS n, SUM(fare_cents) AS centavos FROM taxis_2025 WHERE (pickup_hour >= 22 OR pickup_hour < 5) AND fare_cents > 0;
```

**Q09 · zona hora**

```sql
SELECT COUNT(*) AS n, SUM(fare_cents) AS centavos FROM taxis_2025 WHERE source_month = 202508 AND pickup_zone = 132 AND pickup_hour = 18;
```

**Q10 · zonas seleccionadas**

```sql
SELECT pickup_zone, COUNT(*) AS n, SUM(fare_cents) AS centavos FROM taxis_2025 WHERE pickup_zone IN (1, 48, 132, 138, 237) GROUP BY pickup_zone ORDER BY pickup_zone;
```

**Q11 · meses**

```sql
SELECT source_month, COUNT(*) AS n, SUM(fare_cents) AS centavos, SUM(passenger_missing) AS sin_dato FROM taxis_2025 GROUP BY source_month ORDER BY source_month;
```

**Q12 · hora punta**

```sql
SELECT pickup_hour, COUNT(*) AS n, SUM(fare_cents) AS centavos FROM taxis_2025 GROUP BY pickup_hour ORDER BY n DESC, pickup_hour;
```

**Q13 · zonas ingresos**

```sql
SELECT pickup_zone, SUM(fare_cents) AS centavos, COUNT(*) AS n FROM taxis_2025 GROUP BY pickup_zone ORDER BY centavos DESC, pickup_zone LIMIT 20;
```

**Q14 · ocupacion**

```sql
SELECT passenger_count, COUNT(*) AS n, SUM(fare_cents) AS centavos FROM taxis_2025 WHERE passenger_missing = 0 GROUP BY passenger_count ORDER BY passenger_count;
```

**Q15 · mes hora**

```sql
SELECT source_month, pickup_hour, COUNT(*) AS n, SUM(fare_cents) AS centavos FROM taxis_2025 GROUP BY source_month, pickup_hour ORDER BY source_month, pickup_hour;
```

**Q16 · zona hora punta**

```sql
SELECT pickup_zone, pickup_hour, COUNT(*) AS n FROM taxis_2025 WHERE source_month = 202512 GROUP BY pickup_zone, pickup_hour ORDER BY n DESC, pickup_zone, pickup_hour LIMIT 50;
```

**Q17 · zonas alta demanda**

```sql
SELECT pickup_zone, COUNT(*) AS n, SUM(fare_cents) AS centavos FROM taxis_2025 GROUP BY pickup_zone HAVING COUNT(*) >= 100000 ORDER BY n DESC, pickup_zone;
```

**Q18 · tarifas altas**

```sql
SELECT SUM(CASE WHEN fare_cents >= 5000 THEN 1 ELSE 0 END) AS altos, COUNT(*) AS n FROM taxis_2025 WHERE passenger_missing = 0;
```

**Q19 · dias por zona**

```sql
SELECT pickup_zone, COUNT(DISTINCT pickup_date) AS dias FROM taxis_2025 WHERE source_month = 202503 GROUP BY pickup_zone ORDER BY pickup_zone;
```

**Q20 · fin de ano**

```sql
SELECT pickup_date, COUNT(*) AS n, SUM(fare_cents) AS centavos FROM taxis_2025 WHERE pickup_date BETWEEN 20251220 AND 20251231 GROUP BY pickup_date ORDER BY pickup_date;
```

</details>

<details>
<summary>Criteo · 20 queries / 20 consultas · V8 · ms</summary>

| SQL | Rows / Filas | KSE 1 | DuckDB 1 | ClickHouse 1 | KSE ↻ | DuckDB ↻ | ClickHouse ↻ |
|---|---:|---:|---:|---:|---:|---:|---:|
| Q01 · total | 1 | 2.754 | 198.792 | 7.114 | 1.050 | 2.276 | 1.992 |
| Q02 · clicks | 1 | 3.715 | 660.334 | 771.250 | 3.242 | 561.200 | 767.621 |
| Q03 · daily | 24 | 2.432 | 1 074.425 | 1 455.192 | 2.106 | 1 055.207 | 919.912 |
| Q04 · one day | 1 | 0.755 | 41.136 | 26.678 | 0.730 | 27.621 | 14.006 |
| Q05 · numeric range | 7 | 7 736.686 | 39 892.327 | 16 060.252 | 5 628.534 | 2 424.746 | 3 911.909 |
| Q06 · nulls | 2 | 3.115 | 132 053.411 | 14 118.846 | 2.911 | 32 022.313 | 3 849.345 |
| Q07 · equality | 1 | 10 104.740 | 56 885.202 | 41 168.772 | 9 456.586 | 21 120.854 | 32 898.727 |
| Q08 · many filters | 24 | 3 087.595 | 1 748.858 | 796.330 | 2 093.247 | 570.103 | 277.017 |
| Q09 · wide scan | 2 | 2.784 | 281 948.726 | 197 833.070 | 2.736 | 128 917.849 | 168 205.450 |
| Q10 · low cardinality | 12 | 5 279.954 | 21 447.287 | 9 264.166 | 1 312.721 | 21 015.024 | 9 297.679 |
| Q11 · histogram | 120 | 3 966.649 | 7 626.442 | 4 209.050 | 3 767.986 | 6 952.487 | 6 114.476 |
| Q12 · exact distinct | 2 | 691.564 | 1 795.622 | 4 742.633 | 691.974 | 3 527.685 | 5 339.393 |
| Q13 · top categories | 50 | 703.302 | 1 086.903 | 1 135.030 | 705.052 | 1 128.543 | 1 160.131 |
| Q14 · pairs | 100 | 15 212.948 | 14 214.594 | 13 295.441 | 13 903.975 | 16 655.076 | 10 721.123 |
| Q15 · rank | 120 | 116.270 | 4 050.099 | 8 789.905 | 116.440 | 4 103.436 | 8 768.265 |
| Q16 · rolling | 24 | 1.774 | 1 056.829 | 919.958 | 1.814 | 1 054.759 | 922.853 |
| Q17 · join periods | 61 | 56.410 | 779.201 | 1 094.242 | 56.594 | 785.129 | 1 094.907 |
| Q18 · semi join | 10 | 4.409 | 1 554.213 | 1 180.149 | 2.602 | 1 005.429 | 1 153.392 |
| Q19 · anti join | 1 | 9.154 | 1 478.820 | — | 7.687 | 333.227 | — |
| Q20 · top rows | 100 | 595.518 | 467.751 | 231.183 | 536.134 | 322.559 | 227.916 |

1 = first / primera · ↻ = repeat / repetición

**Q01 · total**

```sql
SELECT COUNT(*) AS impressions
FROM clicks;
```

**Q02 · clicks**

```sql
SELECT COUNT(*) AS impressions,
       SUM(CAST(label AS BIGINT)) AS clicks,
       COUNT(*) - COUNT(CASE WHEN label IN (0, 1) THEN 1 END) AS invalid_labels
FROM clicks;
```

**Q03 · daily**

```sql
SELECT day, COUNT(*) AS impressions, SUM(CAST(label AS BIGINT)) AS clicks
FROM clicks
GROUP BY day
ORDER BY day;
```

**Q04 · one day**

```sql
SELECT COUNT(*) AS clicked, COUNT(integer_feature_1) AS present,
       SUM(CAST(integer_feature_1 AS BIGINT)) AS total_f1
FROM clicks
WHERE day = DATE '2015-02-15' AND label = 1;
```

**Q05 · numeric range**

```sql
SELECT day, COUNT(*) AS impressions, SUM(CAST(label AS BIGINT)) AS clicks
FROM clicks
WHERE day >= DATE '2015-02-15' AND day < DATE '2015-02-22'
  AND integer_feature_2 >= 1600 AND integer_feature_12 < 3000
GROUP BY day
ORDER BY day;
```

**Q06 · nulls**

```sql
SELECT label, COUNT(*) AS impressions,
       COUNT(*) - COUNT(integer_feature_1) AS missing_i1,
       COUNT(*) - COUNT(integer_feature_13) AS missing_i13,
       COUNT(*) - COUNT(categorical_feature_14) AS missing_c14
FROM clicks
GROUP BY label
ORDER BY label;
```

**Q07 · equality**

```sql
SELECT COUNT(*) AS impressions, SUM(CAST(label AS BIGINT)) AS clicks
FROM clicks
WHERE categorical_feature_1 = 'ad98e872';
```

**Q08 · many filters**

```sql
SELECT day, COUNT(*) AS matches
FROM clicks
WHERE categorical_feature_9 IN ('2e4e821f', '7cee8453', '25dd8f9a')
  AND integer_feature_2 >= 1600 AND categorical_feature_14 IS NULL AND label = 1
GROUP BY day
ORDER BY day;
```

**Q09 · wide scan**

```sql
SELECT label,
       SUM(CAST(integer_feature_1 AS BIGINT)) AS sum_i1,
       SUM(CAST(integer_feature_2 AS BIGINT)) AS sum_i2,
       SUM(CAST(integer_feature_3 AS BIGINT)) AS sum_i3,
       SUM(CAST(integer_feature_4 AS BIGINT)) AS sum_i4,
       SUM(CAST(integer_feature_5 AS BIGINT)) AS sum_i5,
       SUM(CAST(integer_feature_6 AS BIGINT)) AS sum_i6,
       SUM(CAST(integer_feature_7 AS BIGINT)) AS sum_i7,
       SUM(CAST(integer_feature_8 AS BIGINT)) AS sum_i8,
       SUM(CAST(integer_feature_9 AS BIGINT)) AS sum_i9,
       SUM(CAST(integer_feature_10 AS BIGINT)) AS sum_i10,
       SUM(CAST(integer_feature_11 AS BIGINT)) AS sum_i11,
       SUM(CAST(integer_feature_12 AS BIGINT)) AS sum_i12,
       SUM(CAST(integer_feature_13 AS BIGINT)) AS sum_i13
FROM clicks
GROUP BY label
ORDER BY label;
```

**Q10 · low cardinality**

```sql
SELECT categorical_feature_6 AS c6, categorical_feature_17 AS c17,
       COUNT(*) AS impressions, SUM(CAST(label AS BIGINT)) AS clicks
FROM clicks
GROUP BY categorical_feature_6, categorical_feature_17
ORDER BY categorical_feature_6 NULLS FIRST, categorical_feature_17 NULLS FIRST;
```

**Q11 · histogram**

```sql
WITH buckets AS (
    SELECT day, label,
           CASE WHEN integer_feature_8 IS NULL THEN -2
                WHEN integer_feature_8 < 0 THEN -1
                WHEN integer_feature_8 = 0 THEN 0
                WHEN integer_feature_8 < 10 THEN 1
                WHEN integer_feature_8 < 100 THEN 2
                ELSE 3 END AS bucket
    FROM clicks
)
SELECT day, bucket, COUNT(*) AS impressions, SUM(CAST(label AS BIGINT)) AS clicks
FROM buckets
GROUP BY day, bucket
ORDER BY day, bucket;
```

**Q12 · exact distinct**

```sql
SELECT day, COUNT(DISTINCT categorical_feature_1) AS categories
FROM clicks
WHERE day >= DATE '2015-03-09' AND day < DATE '2015-03-11'
GROUP BY day
ORDER BY day;
```

**Q13 · top categories**

```sql
SELECT categorical_feature_1 AS c1, COUNT(*) AS impressions,
       SUM(CAST(label AS BIGINT)) AS clicks
FROM clicks
WHERE day = DATE '2015-02-15' AND categorical_feature_1 IS NOT NULL
GROUP BY categorical_feature_1
ORDER BY impressions DESC, c1
LIMIT 50;
```

**Q14 · pairs**

```sql
SELECT categorical_feature_9 AS c9, categorical_feature_14 AS c14,
       COUNT(*) AS impressions, SUM(CAST(label AS BIGINT)) AS clicks
FROM clicks
WHERE categorical_feature_9 IS NOT NULL AND categorical_feature_14 IS NOT NULL
GROUP BY categorical_feature_9, categorical_feature_14
HAVING COUNT(*) >= 1000
ORDER BY clicks DESC, impressions DESC, c9, c14
LIMIT 100;
```

**Q15 · rank**

```sql
WITH daily AS (
    SELECT day, categorical_feature_9 AS c9,
           COUNT(*) AS impressions, SUM(CAST(label AS BIGINT)) AS clicks
    FROM clicks
    WHERE categorical_feature_9 IS NOT NULL
    GROUP BY day, categorical_feature_9
), ranked AS (
    SELECT day, c9, impressions, clicks,
           ROW_NUMBER() OVER (PARTITION BY day ORDER BY clicks DESC, c9) AS position_in_day
    FROM daily
)
SELECT day, position_in_day, c9, impressions, clicks
FROM ranked
WHERE position_in_day <= 5
ORDER BY day, position_in_day;
```

**Q16 · rolling**

```sql
WITH daily AS (
    SELECT day, COUNT(*) AS impressions, SUM(CAST(label AS BIGINT)) AS clicks
    FROM clicks
    GROUP BY day
)
SELECT day,
       SUM(impressions) OVER (ORDER BY day ROWS BETWEEN 2 PRECEDING AND CURRENT ROW) AS impressions_3d,
       SUM(clicks) OVER (ORDER BY day ROWS BETWEEN 2 PRECEDING AND CURRENT ROW) AS clicks_3d
FROM daily
ORDER BY day;
```

**Q17 · join periods**

```sql
WITH early AS (
    SELECT categorical_feature_9 AS c9, COUNT(*) AS impressions,
           SUM(CAST(label AS BIGINT)) AS clicks
    FROM clicks
    WHERE day < DATE '2015-02-22'
    GROUP BY categorical_feature_9
), late AS (
    SELECT categorical_feature_9 AS c9, COUNT(*) AS impressions,
           SUM(CAST(label AS BIGINT)) AS clicks
    FROM clicks
    WHERE day >= DATE '2015-03-04'
    GROUP BY categorical_feature_9
)
SELECT e.c9, e.impressions AS early_n, e.clicks AS early_clicks,
       l.impressions AS late_n, l.clicks AS late_clicks
FROM early e JOIN late l ON e.c9 = l.c9
ORDER BY e.c9;
```

**Q18 · semi join**

```sql
WITH leaders AS (
    SELECT categorical_feature_5 AS c5, COUNT(*) AS impressions
    FROM clicks
    WHERE day = DATE '2015-02-15' AND categorical_feature_5 IS NOT NULL
    GROUP BY categorical_feature_5
    ORDER BY impressions DESC, c5
    LIMIT 10
)
SELECT categorical_feature_5 AS c5, COUNT(*) AS impressions,
       SUM(CAST(label AS BIGINT)) AS clicks
FROM clicks
WHERE day = DATE '2015-03-10'
  AND categorical_feature_5 IN (SELECT c5 FROM leaders)
GROUP BY categorical_feature_5
ORDER BY c5;
```

**Q19 · anti join**

```sql
WITH initial AS (
    SELECT DISTINCT categorical_feature_2 AS c2
    FROM clicks
    WHERE day = DATE '2015-02-15' AND categorical_feature_2 IS NOT NULL
)
SELECT COUNT(*) AS clicked, COUNT(DISTINCT x.categorical_feature_2) AS new_categories
FROM clicks x
WHERE x.day = DATE '2015-03-10' AND x.label = 1
  AND x.categorical_feature_2 IS NOT NULL
  AND NOT EXISTS (SELECT 1 FROM initial i WHERE i.c2 = x.categorical_feature_2);
```

**Q20 · top rows**

```sql
SELECT day, integer_feature_12 AS i12, integer_feature_2 AS i2,
       categorical_feature_1 AS c1, categorical_feature_9 AS c9
FROM clicks
WHERE day >= DATE '2015-03-04' AND label = 1
  AND integer_feature_12 IS NOT NULL AND integer_feature_2 IS NOT NULL
  AND categorical_feature_1 IS NOT NULL AND categorical_feature_9 IS NOT NULL
ORDER BY i12 DESC, i2 DESC, day, c1, c9
LIMIT 100;
```

</details>

## Concurrency / Concurrencia

<details>
<summary>Prueba separada de concurrencia con datos generados / Separate concurrency test with generated data</summary>

**EN** · This separate test used generated taxi-style data with 265 zones and four integer fields. The two successive versions contained 530,000 and 532,650 rows. Each engine returned **46,080 correct responses** across the two scenarios (23,040 per scenario). KSE used less than half the peak container memory and at least 45% less execution CPU time, with higher write volume.

**ES** · Esta prueba de concurrencia usó datos generados con un esquema de taxis, 265 zonas y cuatro campos enteros. Las dos versiones sucesivas contenían 530.000 y 532.650 filas. Cada motor entregó **46.080 respuestas correctas** entre ambos escenarios (23.040 por escenario). KSE usó menos de la mitad de memoria en el pico del contenedor y al menos un 45 % menos de tiempo de CPU en ejecución, con mayor volumen de escritura.

| Metric / Métrica | KSE | DuckDB | KSE + load / con carga | DuckDB + load / con carga |
|---|---:|---:|---:|---:|
| Correct / Correctas | 23 040 | 23 040 | 23 040 | 23 040 |
| Within targets / Dentro de objetivos | 23 031 | 22 998 | 23 026 | 22 970 |
| Peak container memory / Pico del contenedor (MiB) | 190.2 | 460.6 | 150.6 | 368.2 |
| Execution CPU / CPU en ejecución (s) | 66.5 | 127.5 | 66.9 | 122.2 |
| Count latency / Latencia de conteos p95 (ms) | 22.1 | 25.6 | 26.1 | 48.5 |
| Execution writes / Escrituras en ejecución (MiB) | 222.6 | 42.0 | 223.9 | 59.4 |

**EN** · OCI Santiago, Oracle Linux Server 9.8, 4 OCPU and 32 GiB RAM. KSE and DuckDB 1.4.3 ran in separate Podman containers with 2 or 4 CPUs, 8 GiB each and swap disabled. There were 1, 4, 8 or 16 clients, ordered and shuffled rows, and data refreshes during execution. Each scenario per engine included 8,640 counts, 5,760 reports, 5,760 selective filters and 2,880 broad filters. Targets also checked timing and data freshness. The last two columns include extra host load.

**ES** · OCI Santiago, Oracle Linux Server 9.8, 4 OCPU y 32 GiB de RAM. KSE y DuckDB 1.4.3 corrieron en contenedores Podman separados con 2 o 4 CPU, 8 GiB por contenedor y sin intercambio. Se usaron 1, 4, 8 o 16 clientes, filas ordenadas y mezcladas y actualizaciones durante la ejecución. Cada escenario por motor incluyó 8.640 conteos, 5.760 reportes, 5.760 filtros selectivos y 2.880 filtros amplios. Los objetivos también exigían cumplir el tiempo y la vigencia de los datos. Las últimas dos columnas incluyen carga adicional en el servidor.

</details>
