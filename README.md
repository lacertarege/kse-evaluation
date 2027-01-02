# Khipu Semantic Engine (KSE)

**Fred Moya · Khipu Systems** · [Español](#español) · [English](#english) · [LinkedIn](https://www.linkedin.com/in/fred-moya-espinoza/)

## Español

Desarrollé **KSE**, un motor de bases de datos columnar diseñado para ejecutar consultas analíticas sobre grandes volúmenes de datos con mayor rapidez y menor consumo de CPU y memoria.

KSE almacena los datos por columnas en archivos de formato propio (`.kpu`) y permite consultarlos con T-SQL. Puede funcionar junto a los sistemas existentes como motor analítico complementario (*sidecar*) para construir un *data warehouse* o un *data mart*.

**KSE V30 está activo en el entorno de pruebas.** Las 62 consultas devolvieron los resultados esperados antes del despliegue. La tabla resume las pruebas con dos conjuntos de datos públicos.

**Tiempo de las 20 consultas de cada conjunto con la base abierta**

| Fuente de los datos | Registros | KSE V30 | Referencia |
| --- | ---: | ---: | ---: |
| [Criteo · anuncios mostrados](https://huggingface.co/datasets/criteo/CriteoClickLogs) | 4.373.472.329 | **1 min 21 s** | 38 min 16 s |
| [Ciudad de Nueva York · viajes en taxi amarillo](https://www.nyc.gov/site/tlc/about/tlc-trip-record-data.page) | 48.722.602 | **17,5 ms** | 2199,8 ms |

Frente al mismo motor de referencia, KSE usó **un 95,5 % menos de tiempo de CPU y un 99,3 % menos de memoria en el pico** con Criteo. Con los viajes en taxi, las reducciones fueron del **99,8 % y del 88,5 %**, respectivamente.

Las mediciones excluyen la preparación y la apertura. KSE tardó 12,87 s en abrir la base de taxis con proyecciones automáticas. En Criteo, reconstruir los índices y agregados de KSE desde columnas existentes tomó 582,06 s. El motor de referencia ejecutó cada consulta una vez sobre archivos Parquet.

[Resultados y límites de V30](#kse-v30--62-consultas--62-queries) · [Prueba V8 de la ficha de LinkedIn](#measurements--mediciones) · [Evaluar KSE con tus datos y consultas](https://www.linkedin.com/in/fred-moya-espinoza/)

## English

I built **KSE**, a columnar database engine designed to run analytical queries on large datasets faster while using less CPU time and memory.

KSE stores data by column in its own `.kpu` file format and supports T-SQL queries. It can run alongside existing systems as an analytics *sidecar* for a data warehouse or data mart.

**KSE V30 is running in the test environment.** All 62 queries returned the expected results before deployment. The table summarizes the tests on two public datasets.

**Time for 20 queries per dataset with the database open**

| Data source | Records | KSE V30 | Reference |
| --- | ---: | ---: | ---: |
| [Criteo · ad impressions](https://huggingface.co/datasets/criteo/CriteoClickLogs) | 4,373,472,329 | **1 min 21 s** | 38 min 16 s |
| [New York City · yellow taxi trips](https://www.nyc.gov/site/tlc/about/tlc-trip-record-data.page) | 48,722,602 | **17.5 ms** | 2199.8 ms |

Compared with the same reference engine, KSE used **95.5% less CPU time and 99.3% less peak memory** on Criteo. On the taxi data, the reductions were **99.8% and 88.5%**, respectively.

Measurements exclude preparation and opening. KSE took 12.87 s to open the taxi database with automatic projections. Rebuilding KSE’s Criteo indexes and aggregates from existing columns took 582.06 s. The reference engine ran each query once on Parquet files.

[V30 results and limitations](#kse-v30--62-consultas--62-queries) · [V8 test from the LinkedIn fact sheet](#measurements--mediciones) · [Evaluate KSE with your data and queries](https://www.linkedin.com/in/fred-moya-espinoza/)

---

## KSE V30 · 62 consultas / 62 queries

**ES** · Frente a V27, V30 fue más rápida en 42 consultas y más lenta en 20. El tiempo total bajó un 0,51 %. El ahorro se concentró en una consulta de Criteo (Q11). Las otras 61 juntas tardaron un 0,25 % más.

**EN** · V30 was faster than V27 on 42 queries and slower on 20. Total time fell by 0.51%. One Criteo query (Q11) accounted for most of the savings. The other 61 queries together took 0.25% longer.

<details>
<summary>Método, motores de referencia y resultados por consulta / Method, reference engines and per-query results</summary>

**ES** · La referencia de la tabla inicial es DuckDB 1.4.4. Ambos motores devolvieron los 40 resultados esperados. En Criteo, KSE usó 108,51 s de CPU y alcanzó un pico de 49,41 MiB de memoria residente, frente a 2392,58 s y 7541,18 MiB. La comparación entre tres motores incluye 19 consultas de Criteo porque ClickHouse no completó Q19.

**EN** · The opening table uses DuckDB 1.4.4 as the reference. Both engines returned all 40 expected results. On Criteo, KSE used 108.51 CPU seconds and peaked at 49.41 MiB of resident memory, compared with 2392.58 seconds and 7541.18 MiB. The three-engine comparison covers 19 Criteo queries because ClickHouse did not complete Q19.

**ES** · Frente a V27, V30 redujo la mediana de tiempo en 42 consultas, el tiempo de CPU en 45 y el pico de RSS en 38. Tardó más en 20. De las 33 regresiones históricas frente a V24, 32 se repitieron en V27. V30 recuperó o mejoró el tiempo de V24 en 13 de ellas.

**EN** · Compared with V27, V30 reduced median latency on 42 queries, CPU time on 45 and peak RSS on 38. It took longer on 20. Of the 33 historical slowdowns against V24, 32 recurred on V27. V30 matched or beat V24 on 13 of those queries.

**ES** · De las 33 consultas bajo revisión, 23 tardaron menos que en V27. En el lote completo, el tiempo bajó un 0,51 %, la CPU un 2,39 % y el mayor pico de RSS un 1,37 %. Q11 de Criteo aportó el mayor ahorro de tiempo. Las otras 61 consultas tardaron un 0,25 % más y usaron un 1,90 % menos de CPU.

**EN** · Of the 33 queries under review, 23 ran faster than on V27. Across all 62, elapsed time fell 0.51%, CPU time fell 2.39% and maximum peak RSS fell 1.37%. Criteo Q11 accounted for the largest time saving. The other 61 queries took 0.25% longer and used 1.90% less CPU.

**Pendientes frente a V27 / Still slower than V27** · TPC-H SF1 Q06, Q07, Q16, Q17 · NYC Q02, Q10 · Criteo Q07, Q09, Q16, Q20

**ES** · Siete consultas de las 62 tardaron más en todas las pasadas frente a V27. El lote de Taxis tardó un 0,11 % más y el mayor pico de RSS de Criteo subió un 1,18 %. Las diferencias muy pequeñas pueden variar entre pasadas.

**EN** · Seven of the 62 queries ran slower on every pass than on V27. The taxi workload took 0.11% longer and Criteo peak RSS increased 1.18%. Very small differences can vary between runs.

**ES** · V29 fue una candidata. V30 se desplegó en el servidor de pruebas. Cada ronda incluye las 62 consultas con resultados exactos y una nueva medición de V27. Las dos rondas comparten las mediciones de ClickHouse y DuckDB en la misma sesión. Los tiempos excluyen preparación y apertura.

**EN** · V29 was a candidate. V30 was deployed on the test server. Each round includes 62 correct results and a fresh V27 baseline. Both rounds share ClickHouse and DuckDB measurements from the same session. Query times exclude preparation and opening.

| Ronda / Round | KSE | ms | CPU ms | RSS MiB |
| --- | ---: | ---: | ---: | ---: |
| V27 → V29 | V27 | 82063.280 | 112097.534 | 239.324 |
| V27 → V29 | V29 | 81585.200 | 109196.654 | 251.295 |
| V27 → V30 | V27 | 82048.692 | 112286.565 | 239.086 |
| V27 → V30 | V30 | 81630.560 | 109603.230 | 235.805 |

**ES** · Consultas en las que KSE registró menos tiempo, CPU y RSS a la vez, entre las que coincidieron con la referencia en ambos motores.

**EN** · Queries where KSE recorded lower latency, CPU time and RSS together, among those matching the reference on both engines.

**ClickHouse 25.8.33.6 56/56 · DuckDB 1.4.4 57/57**

**ES** · Las cinco discrepancias de ambos rivales en TPC-H corresponden a Q01, Q08, Q14, Q17 y Q18. Se mantienen en las tablas con la marca †.

**EN** · Both competitors differed from the TPC-H references on Q01, Q08, Q14, Q17 and Q18. The tables retain those rows with a † marker.

**ES** · Solo se suman las consultas con resultados equivalentes en los tres motores. Se excluyen cinco resultados de cada rival en SF1 por diferencias en decimales o encabezados y Q19 de Criteo por un error de ClickHouse. Los totales suman medianas por consulta. El RSS es el mayor de los picos medianos del proceso y puede incluir memoria de consultas anteriores.

**EN** · Totals cover matching results across all three engines. Five SF1 results per competitor differed in decimals or headers. ClickHouse failed on Criteo Q19. Times sum per-query medians. RSS is the maximum of median process peaks and may include memory from earlier queries.

| Datos / Data | Motor / Engine | Exactas / Exact | Comparadas / Compared | ms | CPU ms | RSS MiB |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| TPC-H SF1 | KSE V27 | 22/22 | 17 | 790.5900 | 892.0038 | 239.0859 |
| TPC-H SF1 | KSE V30 | 22/22 | 17 | 771.2049 | 873.6899 | 235.8047 |
| TPC-H SF1 | ClickHouse 25.8.33.6 | 17/22 | 17 | 8964.8543 | 32850.1726 | 4976.3828 |
| TPC-H SF1 | DuckDB 1.4.4 | 17/22 | 17 | 1211.5726 | 3637.7369 | 387.9141 |
| NYC | KSE V27 | 20/20 | 20 | 17.4820 | 14.1272 | 30.6992 |
| NYC | KSE V30 | 20/20 | 20 | 17.5010 | 14.0971 | 30.4453 |
| NYC | ClickHouse 25.8.33.6 | 20/20 | 20 | 2502.7314 | 8849.7775 | 786.9766 |
| NYC | DuckDB 1.4.4 | 20/20 | 20 | 2199.8139 | 7756.3475 | 265.7148 |
| Criteo | KSE V27 | 20/20 | 19 | 81067.5029 | 111152.8059 | 48.8359 |
| Criteo | KSE V30 | 20/20 | 19 | 80677.7208 | 108499.3498 | 49.4141 |
| Criteo | ClickHouse 25.8.33.6 | 19/20 | 19 | 903299.2391 | 2249318.6366 | 4583.5078 |
| Criteo | DuckDB 1.4.4 | 20/20 | 19 | 2282512.2546 | 2386793.8121 | 7541.1797 |

**Criteo sin Q09 / excluding Q09** · KSE V27 81065.2187 ms · KSE V30 80674.7618 ms · ClickHouse 25.8.33.6 474004.6718 ms · DuckDB 1.4.4 1807111.6467 ms

**Apertura / Opening** · ms / CPU ms / RSS MiB

| Datos / Data | KSE V27 | KSE V30 | ClickHouse 25.8.33.6 | DuckDB 1.4.4 |
| --- | ---: | ---: | ---: | ---: |
| TPC-H SF1 | 2320.2650 / 2183.4425 / 203.0605 | 2321.3559 / 2240.6750 / 203.0234 | 441.8911 / 513.0440 / 704.1719 | 23.9087 / 19.6926 / 38.2695 |
| NYC | 12829.0793 / 22057.1945 / 108.8594 | 12868.5029 / 22422.9210 / 108.8516 | 464.4095 / 578.6840 / 714.2852 | 21.0570 / 17.3963 / 38.1445 |
| Criteo | 171.4877 / 98.6770 / 29.0820 | 170.7554 / 98.2240 / 29.1133 | — / 8171.0760 / 872.8164 | 17.4266 / 16.1813 / 37.8711 |

**ES** · La apertura incluye el arranque del servidor de KSE o ClickHouse. DuckDB abre el catálogo mediante su API C. En Criteo medí la CPU y la memoria de ClickHouse antes de iniciar el cliente, sin registrar el instante de disponibilidad. En Taxis, las dos versiones de KSE usan proyecciones automáticas en esta tabla.

**EN** · Opening includes starting the KSE or ClickHouse server. DuckDB opens the catalog through its C API. For ClickHouse on Criteo, I measured CPU and memory before starting the client, without timing readiness. For NYC taxis, both KSE versions in this table use automatic projections.

**ES** · Con las cuatro proyecciones fijas del despliegue, la mediana de apertura de Taxis fue de 13,418 s en V27 y 13,414 s en V30. La CPU pasó de 9,31 a 9,43 s. Seis aperturas por versión y 240 resultados exactos.

**EN** · With the four fixed projections used by the deployment, median taxi opening took 13.418 s on V27 and 13.414 s on V30. CPU time went from 9.31 to 9.43 s. Six openings per version and 240 correct results.

**Reconstrucción de índices de Criteo / Criteo index rebuild** · 582.06 s · CPU 552.98 s · RSS 1300.54 MiB

**ES** · Prueba interna en Oracle Linux 9.8 con un AMD EPYC 7J13 y 30,9 GiB de RAM visible para el sistema. Procesos nativos sin contenedores, con cuatro CPU lógicas en dos núcleos y un límite de 12 GiB por proceso de prueba. En SF1 y taxis se hicieron seis pasadas por versión de KSE y tres por rival con tablas nativas. En Criteo se hicieron tres por versión de KSE con archivos preparados y una por rival con MergeTree en ClickHouse y Parquet en DuckDB. El coste de reconstrucción parte de columnas existentes. La medición comenzó después de abrir la base. Los formatos y el número de pasadas limitan la comparación. ClickHouse rechazó Q19 de Criteo con el código 48. Para SF1 se usaron las variantes de SQL de cada motor y resultados guardados de SQL Server. Prueba derivada de TPC-H sin certificación del TPC.

**EN** · Internal test on Oracle Linux 9.8 with an AMD EPYC 7J13 and 30.9 GiB of RAM visible to the OS. Native processes ran without containers on four logical CPUs across two cores with a 12 GiB limit per test process. SF1 and NYC used six passes per KSE version and three per competitor with native tables. Criteo used three passes per KSE version with prepared files and one per competitor with MergeTree on ClickHouse and Parquet on DuckDB. Rebuild costs start from existing columns. Timing began after opening. Formats and pass counts limit comparability. ClickHouse rejected Criteo Q19 with error 48. SF1 used engine-specific SQL variants and saved SQL Server results. This TPC-H-derived workload is not TPC certified.

**ms / CPU ms / RSS MiB** · † Diferencia de resultado o encabezado / Output or header mismatch · — Error de ejecución / Execution error

**ES** · Validación de V30 tras la activación en el servidor de pruebas. La huella del ejecutable coincide con la versión evaluada. Pasaron 22 consultas de TPC-H, 80 de los conjuntos de compatibilidad y 2.228 verificaciones adicionales. Antes del despliegue también se probaron 12 consultas reservadas y 48 variantes de parámetros.

**EN** · Post-deployment verification of V30 on the test server. The active executable matched the evaluated binary. All 22 TPC-H queries, 80 existing suite queries and 2,228 additional checks passed. Pre-deployment testing included 12 held-out statements and 48 parameter variants.

| TPC-H SF1 | KSE V27 | KSE V30 | ClickHouse 25.8.33.6 | DuckDB 1.4.4 |
| --- | ---: | ---: | ---: | ---: |
| Q01 | 71.5788 / 131.7718 / 120.7500 | 68.7049 / 126.2424 / 120.6934 | 222.6616 / 831.1548 / 739.5273 † | 194.8144 / 373.0480 / 127.6680 † |
| Q02 | 22.3968 / 21.7558 / 128.9043 | 21.9685 / 21.2979 / 128.4766 | 80.7284 / 224.4942 / 864.4336 | 35.7152 / 65.7941 / 173.5391 |
| Q03 | 67.4340 / 66.5557 / 150.8926 | 57.1757 / 56.4093 / 136.3984 | 198.4268 / 712.1718 / 1161.0312 | 77.8163 / 167.4485 / 183.7500 |
| Q04 | 15.3807 / 14.8332 / 150.9609 | 13.8715 / 13.3941 / 136.3984 | 119.5919 / 449.2761 / 1249.0430 | 86.5997 / 180.2205 / 212.7422 |
| Q05 | 36.5983 / 36.0647 / 162.4062 | 33.5751 / 33.0528 / 147.8477 | 353.9231 / 1281.1672 / 1532.4609 | 56.9649 / 166.2268 / 220.9609 |
| Q06 | 8.6179 / 8.2595 / 162.4062 | 10.3056 / 9.9581 / 147.8477 | 59.1301 / 221.4015 / 1534.5039 | 17.1695 / 63.6382 / 221.0430 |
| Q07 | 32.0350 / 31.4993 / 162.4688 | 33.2972 / 32.8070 / 147.9727 | 493.4249 / 1569.4416 / 1592.2070 | 52.3906 / 172.9937 / 228.3281 |
| Q08 | 25.6706 / 25.2022 / 162.4688 | 22.9156 / 22.4666 / 147.9727 | 555.3163 / 2128.4460 / 1669.7656 † | 54.2845 / 155.4914 / 242.4453 † |
| Q09 | 108.0047 / 106.0445 / 169.4805 | 102.2049 / 101.1872 / 157.8438 | 853.4318 / 3276.7823 / 1962.0312 | 156.4444 / 557.9088 / 365.3750 |
| Q10 | 87.5518 / 138.5853 / 221.1953 | 83.7713 / 136.4102 / 204.9805 | 174.0710 / 658.4685 / 1951.7344 | 106.4702 / 300.2548 / 368.9570 |
| Q11 | 11.0418 / 10.2854 / 221.1680 | 10.9584 / 10.2331 / 204.9805 | 35.3851 / 103.1392 / 1762.9961 | 18.0763 / 45.6425 / 369.1367 |
| Q12 | 36.5721 / 35.9052 / 221.1680 | 30.8869 / 30.2707 / 208.3477 | 94.7962 / 345.5159 / 1691.5117 | 43.4925 / 158.3029 / 369.2109 |
| Q13 | 135.3403 / 205.6129 / 231.1328 | 132.6584 / 200.7792 / 222.4297 | 418.0578 / 1271.0616 / 1665.2461 | 183.2692 / 605.5795 / 373.7500 |
| Q14 | 20.8259 / 20.3975 / 231.1328 | 17.4404 / 17.0484 / 212.8398 | 57.3993 / 203.5893 / 1579.3711 † | 28.2715 / 84.9708 / 374.2188 † |
| Q15 | 15.7546 / 15.3651 / 231.1328 | 23.7695 / 23.3014 / 214.1094 | 101.1830 / 362.7104 / 1575.5742 | 26.2134 / 94.8268 / 374.2383 |
| Q16 | 41.1164 / 31.0424 / 231.1328 | 44.5949 / 34.9178 / 218.0215 | 55.6150 / 95.8498 / 1470.7500 | 59.4961 / 132.6244 / 385.8789 |
| Q17 | 18.7493 / 15.9856 / 231.1328 | 18.8605 / 16.1970 / 218.0215 | 190.5469 / 712.9240 / 1342.7969 † | 45.3158 / 163.1796 / 385.6641 † |
| Q18 | 25.2668 / 24.7212 / 236.0000 | 25.3439 / 24.8151 / 222.8398 | 132.0377 / 440.9509 / 1334.3281 † | 192.3147 / 734.1118 / 393.0273 † |
| Q19 | 20.5230 / 20.0705 / 238.0000 | 25.0949 / 24.6065 / 235.2773 | 171.6607 / 651.6965 / 1301.9883 | 64.2341 / 202.8673 / 387.9141 |
| Q20 | 31.2940 / 30.6640 / 238.0000 | 31.0689 / 30.4029 / 235.8047 | 59.6927 / 186.0957 / 1257.0938 | 45.9586 / 150.3822 / 370.2812 |
| Q21 | 103.7002 / 102.6553 / 236.6191 | 100.5749 / 99.6048 / 235.8047 | 5625.3786 / 21229.5837 / 4976.3828 | 144.5298 / 480.6397 / 362.4492 |
| Q22 | 17.2284 / 16.8051 / 239.0859 | 15.4283 / 15.0566 / 235.8047 | 70.3573 / 211.3165 / 4976.1602 | 36.7319 / 92.3863 / 350.3242 |

| NYC | KSE V27 | KSE V30 | ClickHouse 25.8.33.6 | DuckDB 1.4.4 |
| --- | ---: | ---: | ---: | ---: |
| Q01 | 0.5250 / 0.2751 / 28.9141 | 0.5191 / 0.2692 / 28.9141 | 1.7282 / 2.0933 / 720.1797 | 3.1618 / 3.7883 / 43.6289 |
| Q02 | 0.2934 / 0.1311 / 28.9180 | 0.3176 / 0.1291 / 28.9180 | 329.0586 / 660.7137 / 728.6406 | 286.4332 / 398.9040 / 214.2578 |
| Q03 | 0.2933 / 0.1393 / 28.9180 | 0.2884 / 0.1326 / 28.9180 | 117.9784 / 450.4942 / 734.8438 | 89.9305 / 348.7994 / 219.0859 |
| Q04 | 0.3021 / 0.1636 / 28.9297 | 0.2981 / 0.1606 / 28.9297 | 52.2987 / 189.8779 / 737.7031 | 236.6994 / 811.1323 / 263.0117 |
| Q05 | 0.2573 / 0.1177 / 28.9922 | 0.2529 / 0.1115 / 28.9297 | 66.7175 / 245.8833 / 751.4297 | 20.8901 / 79.8694 / 263.5352 |
| Q06 | 0.6789 / 0.5245 / 28.9922 | 0.6554 / 0.5088 / 28.9297 | 110.7934 / 427.0457 / 754.2852 | 48.9576 / 190.9051 / 263.6992 |
| Q07 | 0.2442 / 0.1030 / 28.9922 | 0.2550 / 0.1147 / 28.9297 | 145.5380 / 553.7359 / 756.9766 | 12.0249 / 44.8706 / 264.3398 |
| Q08 | 4.6413 / 4.4610 / 28.9922 | 4.8921 / 4.6999 / 28.9297 | 95.2833 / 249.5170 / 767.1641 | 201.0013 / 791.4600 / 264.3438 |
| Q09 | 0.5713 / 0.4182 / 28.9922 | 0.5805 / 0.4257 / 28.9297 | 7.5026 / 14.7859 / 769.3008 | 5.8873 / 19.8415 / 262.3555 |
| Q10 | 0.2775 / 0.1359 / 29.0547 | 0.2819 / 0.1299 / 28.9922 | 159.1571 / 593.5468 / 772.0508 | 229.3752 / 902.0033 / 264.0156 |
| Q11 | 0.2705 / 0.1141 / 29.0547 | 0.2612 / 0.1088 / 28.9922 | 176.1185 / 684.3180 / 775.7773 | 162.6567 / 640.0158 / 264.1562 |
| Q12 | 0.2827 / 0.1228 / 29.0547 | 0.2641 / 0.1185 / 28.9922 | 163.0516 / 635.7690 / 776.3516 | 128.5637 / 504.0719 / 264.1797 |
| Q13 | 0.4012 / 0.2534 / 29.1289 | 0.3952 / 0.2406 / 29.0508 | 175.9327 / 686.6380 / 778.8047 | 140.1431 / 551.0508 / 264.2148 |
| Q14 | 0.2586 / 0.1120 / 29.1289 | 0.2567 / 0.1129 / 29.0508 | 301.8780 / 1177.0624 / 785.4336 | 118.7670 / 466.1585 / 264.2188 |
| Q15 | 0.6997 / 0.4235 / 29.1797 | 0.6283 / 0.3706 / 29.1250 | 231.0035 / 901.3390 / 786.0195 | 152.9525 / 596.5724 / 264.0078 |
| Q16 | 4.0178 / 3.8274 / 30.6992 | 3.9522 / 3.7358 / 30.4453 | 14.7082 / 47.1514 / 786.3984 | 91.1649 / 350.3290 / 264.5508 |
| Q17 | 0.3900 / 0.2242 / 30.6992 | 0.3782 / 0.2087 / 30.4453 | 173.3069 / 657.0873 / 786.5117 | 141.1225 / 554.8994 / 264.6523 |
| Q18 | 0.8637 / 0.7075 / 30.6992 | 0.8311 / 0.6769 / 30.4453 | 155.3040 / 600.7492 / 782.8164 | 59.4427 / 232.0472 / 264.7383 |
| Q19 | 1.9295 / 1.7464 / 30.6992 | 1.9085 / 1.7146 / 30.4453 | 15.2517 / 45.1599 / 786.2383 | 65.2572 / 253.0696 / 265.7148 |
| Q20 | 0.2841 / 0.1264 / 30.6992 | 0.2846 / 0.1274 / 30.4453 | 10.1205 / 26.8097 / 786.9766 | 5.3822 / 16.5590 / 265.5625 |

| Criteo | KSE V27 | KSE V30 | ClickHouse 25.8.33.6 | DuckDB 1.4.4 |
| --- | ---: | ---: | ---: | ---: |
| Q01 | 0.7000 / 0.4251 / 29.7539 | 0.6427 / 0.3725 / 29.7852 | 238.5578 / 241.8497 / 883.5469 | 1513.3372 / 5344.9101 / 166.0820 |
| Q02 | 3.9839 / 3.7712 / 29.8945 | 4.0686 / 3.8708 / 29.9258 | 7691.9272 / 27425.5133 / 927.3086 | 23215.2487 / 88538.8368 / 273.9844 |
| Q03 | 0.7560 / 0.5815 / 30.0352 | 0.7337 / 0.5739 / 30.0664 | 13724.8554 / 52187.1298 / 965.4258 | 9423.6777 / 37039.3328 / 280.7812 |
| Q04 | 2.0041 / 1.8282 / 30.0508 | 1.9070 / 1.7494 / 30.1445 | 180.1161 / 373.1046 / 965.5625 | 4175.7740 / 2853.7634 / 291.8516 |
| Q05 | 17733.7912 / 7735.3743 / 31.9883 | 17775.1388 / 7805.0568 / 32.1172 | 34903.3504 / 41090.7246 / 968.3945 | 104815.4902 / 27988.2496 / 360.3438 |
| Q06 | 1.9019 / 1.6276 / 31.6836 | 1.7401 / 1.4793 / 31.7500 | 33132.6302 / 118973.1744 / 981.8789 | 319324.8268 / 189690.9998 / 754.9727 |
| Q07 | 13783.3438 / 11873.8629 / 31.9883 | 13785.4920 / 11716.2756 / 32.0938 | 84600.7838 / 115657.5491 / 1006.3047 | 261002.6560 / 167181.8585 / 1025.3516 |
| Q08 | 3303.1294 / 2516.4165 / 34.1484 | 3290.4579 / 2484.0060 / 34.2344 | 6936.9781 / 15869.1024 / 1016.8984 | 327176.5113 / 121217.1942 / 1352.1211 |
| Q09 | 2.2842 / 2.0115 / 33.1133 | 2.9590 / 2.7049 / 33.1797 | 429294.5673 / 787846.8308 / 1083.2031 | 475400.6079 / 801867.1647 / 2405.5117 |
| Q10 | 13870.2682 / 28709.0744 / 36.6562 | 13796.0954 / 28685.9866 / 36.7852 | 67236.1910 / 256380.3894 / 1129.2695 | 79712.8336 / 165821.9337 / 2811.1836 |
| Q11 | 2562.3800 / 2494.6657 / 36.6562 | 1949.1384 / 1892.9920 / 36.7852 | 37539.2782 / 112265.3155 / 1126.6797 | 177360.8658 / 205443.0012 / 2816.3320 |
| Q12 | 603.3230 / 598.9639 / 36.6562 | 589.5412 / 585.2069 / 36.7852 | 14989.7742 / 51636.1875 / 4583.5078 | 24754.2229 / 59006.2370 / 7495.3242 |
| Q13 | 296.8500 / 294.4747 / 36.6562 | 295.0644 / 292.7021 / 36.7852 | 7368.6634 / 28670.6797 / 4342.1094 | 12157.0675 / 39632.0019 / 7541.1797 |
| Q14 | 28030.1531 / 56065.9216 / 42.3438 | 28309.8446 / 54166.7038 / 42.4727 | 84542.4293 / 326344.2652 / 2800.5352 | 167713.0486 / 199804.8992 / 5524.5781 |
| Q15 | 136.4758 / 135.2570 / 42.4688 | 135.1172 / 133.9379 / 42.5352 | 55798.9556 / 219052.5818 / 1230.4102 | 87242.7015 / 109572.4957 / 3870.5508 |
| Q16 | 0.7882 / 0.5556 / 42.4688 | 0.8372 / 0.5733 / 42.5352 | 8252.0564 / 32319.7316 / 1180.2109 | 9721.6828 / 37387.9085 / 2857.3086 |
| Q17 | 68.1504 / 67.4501 / 42.4688 | 66.9776 / 66.2358 / 42.5352 | 9769.4880 / 38244.3296 / 1204.9570 | 26753.9706 / 47089.4864 / 2859.4648 |
| Q18 | 4.6858 / 2.5603 / 42.4727 | 4.4115 / 2.4769 / 42.5391 | 4557.9746 / 17309.3219 / 1189.4453 | 12677.8546 / 13861.6208 / 2879.2188 |
| Q19 | 11.0254 / 9.5500 / 42.9414 | 10.8683 / 9.3239 / 43.0078 | — | 13150.8745 / 5790.1479 / 3058.9961 |
| Q20 | 662.5339 / 647.9836 / 48.8359 | 667.5535 / 656.4451 / 49.4141 | 2540.6621 / 7430.8558 / 1194.6641 | 158369.8770 / 67451.9178 / 3059.0273 |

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
