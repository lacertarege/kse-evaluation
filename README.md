# Khipu Semantic Engine (KSE)

**Fred Moya · Khipu Systems** · [Español](#español) · [English](#english) · [LinkedIn](https://www.linkedin.com/in/fred-moya-espinoza/)

## Español

Desarrollé **KSE**, un motor de bases de datos columnar diseñado para ejecutar consultas analíticas sobre grandes volúmenes de datos con mayor rapidez y menor consumo de CPU y memoria.

KSE almacena los datos por columnas en archivos de formato propio (`.kpu`) y permite consultarlos con T-SQL. Puede funcionar junto a los sistemas existentes como motor analítico complementario (*sidecar*) para construir un *data warehouse* o un *data mart*.

**KSE V31 está activo en el entorno de pruebas.** Las 62 consultas devolvieron los resultados esperados antes del despliegue. La tabla resume las pruebas con dos conjuntos de datos públicos.

**Tiempo de las 20 consultas de cada conjunto con la base abierta**

| Fuente de los datos | Registros | KSE V31 | Referencia |
| --- | ---: | ---: | ---: |
| [Criteo · anuncios mostrados](https://huggingface.co/datasets/criteo/CriteoClickLogs) | 4.373.472.329 | **1 min 21 s** | 38 min 16 s |
| [Ciudad de Nueva York · viajes en taxi amarillo](https://www.nyc.gov/site/tlc/about/tlc-trip-record-data.page) | 48.722.602 | **18,0 ms** | 2199,8 ms |

Frente al mismo motor de referencia, KSE usó **un 95,4 % menos de tiempo de CPU y un 99,3 % menos de memoria en el pico** con Criteo. Con los viajes en taxi, las reducciones fueron del **99,8 % y del 88,6 %**, respectivamente.

Las mediciones excluyen la preparación y la apertura. KSE tardó 12,92 s en abrir la base de taxis con proyecciones automáticas. En Criteo, reconstruir los índices y agregados de KSE desde columnas existentes tomó 582,06 s. El motor de referencia ejecutó cada consulta una vez sobre archivos Parquet.

[Resultados y límites de V31](#kse-v31--62-consultas--62-queries) · [Prueba V8 de la ficha de LinkedIn](#measurements--mediciones) · [Evaluar KSE con tus datos y consultas](https://www.linkedin.com/in/fred-moya-espinoza/)

## English

I built **KSE**, a columnar database engine designed to run analytical queries on large datasets faster while using less CPU time and memory.

KSE stores data by column in its own `.kpu` file format and supports T-SQL queries. It can run alongside existing systems as an analytics *sidecar* for a data warehouse or data mart.

**KSE V31 is running in the test environment.** All 62 queries returned the expected results before deployment. The table summarizes the tests on two public datasets.

**Time for 20 queries per dataset with the database open**

| Data source | Records | KSE V31 | Reference |
| --- | ---: | ---: | ---: |
| [Criteo · ad impressions](https://huggingface.co/datasets/criteo/CriteoClickLogs) | 4,373,472,329 | **1 min 21 s** | 38 min 16 s |
| [New York City · yellow taxi trips](https://www.nyc.gov/site/tlc/about/tlc-trip-record-data.page) | 48,722,602 | **18.0 ms** | 2199.8 ms |

Compared with the same reference engine, KSE used **95.4% less CPU time and 99.3% less peak memory** on Criteo. On the taxi data, the reductions were **99.8% and 88.6%**, respectively.

Measurements exclude preparation and opening. KSE took 12.92 s to open the taxi database with automatic projections. Rebuilding KSE’s Criteo indexes and aggregates from existing columns took 582.06 s. The reference engine ran each query once on Parquet files.

[V31 results and limitations](#kse-v31--62-consultas--62-queries) · [V8 test from the LinkedIn fact sheet](#measurements--mediciones) · [Evaluate KSE with your data and queries](https://www.linkedin.com/in/fred-moya-espinoza/)

---

## KSE V31 · 62 consultas / 62 queries

**ES** · Frente a V30, V31 fue más rápida en 34 consultas y más lenta en 28. El tiempo total bajó **un 0,09 %**, pero el tiempo de CPU subió **un 0,67 %** y el pico de memoria aumentó **un 1,27 %**. Estas pequeñas diferencias pueden variar entre ejecuciones.

**EN** · V31 was faster than V30 on 34 queries and slower on 28. Total time fell by **0.09%**, but CPU time rose by **0.67%** and peak memory increased by **1.27%**. These small differences can vary between runs.

<details>
<summary>Método, motores de referencia y resultados por consulta / Method, reference engines and per-query results</summary>

**ES** · La referencia de la tabla inicial es DuckDB 1.4.4. Ambos motores devolvieron los 40 resultados esperados. En Criteo, KSE usó 109,72 s de CPU y alcanzó un pico de 49,30 MiB de memoria residente, frente a 2392,58 s y 7541,18 MiB. La comparación entre tres motores incluye 19 consultas de Criteo porque ClickHouse no completó Q19.

**EN** · The opening table uses DuckDB 1.4.4 as the reference. Both engines returned all 40 expected results. On Criteo, KSE used 109.72 CPU seconds and peaked at 49.30 MiB of resident memory, compared with 2392.58 seconds and 7541.18 MiB. The three-engine comparison covers 19 Criteo queries because ClickHouse did not complete Q19.

**ES** · Frente a V27, la versión activa al inicio de las pruebas, V31 redujo la mediana de tiempo en 45 consultas, la CPU en 45 y el pico de RSS en 52. De las 33 consultas bajo revisión, 26 tardaron menos que en V27. Las tres versiones se midieron de nuevo en orden alternado.

**EN** · Compared with V27, the version active at the start of testing, V31 reduced median latency on 45 queries, CPU time on 45 and peak RSS on 52. Of the 33 queries under review, 26 were faster than on V27. All three versions were measured again in alternating order.

| Comparación / Comparison | Δ ms (%) | Δ CPU (%) | Δ RSS (%) |
| --- | ---: | ---: | ---: |
| V31 vs V27 | -0.63 | -1.68 | -0.18 |
| V31 vs V27 sin / excluding Criteo Q11 | 0.25 | -1.07 | -0.18 |
| V31 vs V30 | -0.09 | 0.67 | 1.27 |

**ES** · Los valores negativos indican una reducción. Frente a V27, Q11 de Criteo explica el ahorro total de tiempo y el pico de memoria de Criteo aumentó un 0,88 %. Frente a V30, las 20 consultas de taxis pasaron de 17,02 a 17,96 ms en total y consumieron un 8,67 % más de tiempo de CPU.

**EN** · Negative values indicate a reduction. Compared with V27, Criteo Q11 accounted for the overall time savings and peak memory on Criteo increased by 0.88%. Compared with V30, the 20 taxi queries took 17.96 ms in total, up from 17.02 ms, and used 8.67% more CPU time.

**Pendientes frente a V27 / Still slower than V27**

| Base / Data | Consulta / Query | V27 ms | V31 ms | Δ ms | Pasadas más lentas / Slower passes |
| --- | ---: | ---: | ---: | ---: | ---: |
| TPC-H SF1 | Q07 | 32.0302 | 32.9987 | 0.9686 | 5/6 |
| TPC-H SF1 | Q16 | 40.8446 | 41.5452 | 0.7005 | 5/6 |
| TPC-H SF1 | Q17 | 18.7596 | 19.0416 | 0.2820 | 5/6 |
| Criteo | Q06 | 1.7623 | 1.8420 | 0.0796 | 3/3 |
| Criteo | Q09 | 2.2560 | 2.2812 | 0.0252 | 2/3 |
| Criteo | Q16 | 0.7611 | 0.8101 | 0.0490 | 2/3 |
| Criteo | Q20 | 666.8735 | 683.6688 | 16.7953 | 3/3 |

**Diagnóstico adicional / Additional diagnostics**

**ES** · En una prueba adicional de las siete pendientes, 504 ejecuciones coincidieron con la referencia. Se alternaron seis pares de procesos, uno por versión en cada par. Cada consulta de TPC-H tuvo su propio proceso. Las cuatro de Criteo compartieron un proceso por versión y pasada. Se midió la primera ejecución de cada consulta y la mediana de las cinco repeticiones siguientes. La tabla muestra las medianas entre procesos y cuántos pares ganó V31 en tiempo. Estas mediciones se mantienen separadas del lote de 62. Q20 de Criteo tardó más en los seis pares en ambas fases. Q16 de TPC-H tardó más en los seis pares al repetir la consulta.

**EN** · All 504 additional runs of the seven remaining queries matched the references. Six pairs of processes alternated version order. Each TPC-H query ran in its own process. The four Criteo queries shared a process per version and pass. Each query ran once followed by five repeats. We report medians across processes for the first run and the median of the repeats. The last column counts pairs with lower elapsed time for V31. These measurements remain separate from the 62-query suite. Criteo Q20 was slower in all six pairs in both phases. TPC-H Q16 was slower in all six pairs on repeated runs.

| Datos / Data | SQL | Fase / Phase | V27 ms | V31 ms | Δ ms (%) | Δ CPU (%) | Δ RSS (%) | V31 más rápida / Faster |
| --- | --- | --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Criteo | Q06 | Inicial / First | 1.8500 | 1.8475 | -0.14 | -0.73 | -0.23 | 4/6 |
| Criteo | Q06 | Repetida / Repeat | 1.0434 | 1.0945 | +4.90 | +4.97 | -0.23 | 3/6 |
| Criteo | Q09 | Inicial / First | 2.1868 | 2.8520 | +30.42 | +34.19 | -0.23 | 1/6 |
| Criteo | Q09 | Repetida / Repeat | 1.8219 | 1.8623 | +2.21 | +3.42 | -0.23 | 2/6 |
| Criteo | Q16 | Inicial / First | 0.7295 | 0.7293 | -0.03 | -1.98 | -0.43 | 3/6 |
| Criteo | Q16 | Repetida / Repeat | 0.6200 | 0.5859 | -5.50 | -2.45 | -0.43 | 3/6 |
| Criteo | Q20 | Inicial / First | 859.4059 | 877.8691 | +2.15 | +2.43 | -0.17 | 0/6 |
| Criteo | Q20 | Repetida / Repeat | 628.5899 | 645.4276 | +2.68 | +2.65 | -0.26 | 0/6 |
| TPC-H | Q07 | Inicial / First | 72.0799 | 67.7446 | -6.01 | -5.90 | -7.59 | 6/6 |
| TPC-H | Q07 | Repetida / Repeat | 31.6543 | 31.7107 | +0.18 | +0.41 | -7.59 | 2/6 |
| TPC-H | Q16 | Inicial / First | 56.1925 | 56.0773 | -0.20 | +1.22 | -0.10 | 2/6 |
| TPC-H | Q16 | Repetida / Repeat | 43.2361 | 44.0726 | +1.93 | +3.33 | -0.10 | 0/6 |
| TPC-H | Q17 | Inicial / First | 17.0170 | 17.1370 | +0.70 | +1.11 | +0.00 | 3/6 |
| TPC-H | Q17 | Repetida / Repeat | 14.0302 | 13.9891 | -0.29 | -0.09 | +0.00 | 4/6 |

**Más lentas en todas las pasadas frente a V30 / Slower on every pass than V30** · TPC-H SF1 Q03, Q04, Q05, Q13, Q20 · Criteo Q08, Q12, Q13, Q20

**ES** · Cada ronda incluye las 62 consultas exactas y una nueva medición de la versión de referencia. Las tres rondas comparten las mediciones de ClickHouse y DuckDB en la misma sesión. Los tiempos excluyen preparación y apertura.

**EN** · Each round includes all 62 correct results and a fresh baseline. All three rounds share ClickHouse and DuckDB measurements from the same session. Timings exclude preparation and opening.

| Ronda / Round | KSE | ms | CPU ms | RSS MiB |
| --- | ---: | ---: | ---: | ---: |
| V27 → V29 | V27 | 82063.280 | 112097.534 | 239.324 |
| V27 → V29 | V29 | 81585.200 | 109196.654 | 251.295 |
| V27 → V30 | V27 | 82048.692 | 112286.565 | 239.086 |
| V27 → V30 | V30 | 81630.560 | 109603.230 | 235.805 |
| V30 → V31 | V30 | 81636.051 | 110077.737 | 235.803 |
| V30 → V31 | V31 | 81561.342 | 110816.529 | 238.789 |

**ES** · Consultas en las que KSE registró menos tiempo, CPU y RSS a la vez, entre las que coincidieron con la referencia en ambos motores.

**EN** · Queries where KSE recorded lower latency, CPU time and RSS together, among those matching the reference on both engines.

**ClickHouse 25.8.33.6 56/56 · DuckDB 1.4.4 57/57**

**ES** · Las cinco discrepancias de ambos rivales en TPC-H corresponden a Q01, Q08, Q14, Q17 y Q18. Se mantienen en las tablas con la marca †.

**EN** · Both competitors differed from the TPC-H references on Q01, Q08, Q14, Q17 and Q18. The tables retain those rows with a † marker.

**ES** · Solo se suman las consultas con resultados equivalentes en los tres motores. Se excluyen cinco resultados de cada rival en SF1 por diferencias en decimales o encabezados y Q19 de Criteo por un error de ClickHouse. Los totales suman medianas por consulta. El RSS es el mayor de los picos medianos del proceso y puede incluir memoria de consultas anteriores.

**EN** · Totals cover matching results across all three engines. Five SF1 results per competitor differed in decimals or headers. ClickHouse failed on Criteo Q19. Times sum per-query medians. RSS is the maximum of median process peaks and may include memory from earlier queries.

| Datos / Data | Motor / Engine | Exactas / Exact | Comparadas / Compared | ms | CPU ms | RSS MiB |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| TPC-H SF1 | KSE V27 | 22/22 | 17 | 791.6785 | 898.1928 | 239.2148 |
| TPC-H SF1 | KSE V30 | 22/22 | 17 | 778.1681 | 880.9776 | 235.8027 |
| TPC-H SF1 | KSE V31 | 22/22 | 17 | 770.2820 | 877.1550 | 238.7891 |
| TPC-H SF1 | ClickHouse 25.8.33.6 | 17/22 | 17 | 8964.8543 | 32850.1726 | 4976.3828 |
| TPC-H SF1 | DuckDB 1.4.4 | 17/22 | 17 | 1211.5726 | 3637.7369 | 387.9141 |
| NYC | KSE V27 | 20/20 | 20 | 18.0411 | 14.6938 | 30.6953 |
| NYC | KSE V30 | 20/20 | 20 | 17.0172 | 13.4914 | 30.4453 |
| NYC | KSE V31 | 20/20 | 20 | 17.9567 | 14.6606 | 30.3223 |
| NYC | ClickHouse 25.8.33.6 | 20/20 | 20 | 2502.7314 | 8849.7775 | 786.9766 |
| NYC | DuckDB 1.4.4 | 20/20 | 20 | 2199.8139 | 7756.3475 | 265.7148 |
| Criteo | KSE V27 | 20/20 | 19 | 81099.6591 | 111567.7414 | 48.8672 |
| Criteo | KSE V30 | 20/20 | 19 | 80676.8396 | 108965.7734 | 49.3320 |
| Criteo | KSE V31 | 20/20 | 19 | 80608.9251 | 109706.1291 | 49.2969 |
| Criteo | ClickHouse 25.8.33.6 | 19/20 | 19 | 903299.2391 | 2249318.6366 | 4583.5078 |
| Criteo | DuckDB 1.4.4 | 20/20 | 19 | 2282512.2546 | 2386793.8121 | 7541.1797 |

**Criteo sin Q09 / excluding Q09** · KSE V27 81097.4030 ms · KSE V30 80674.5446 ms · KSE V31 80606.6438 ms · ClickHouse 25.8.33.6 474004.6718 ms · DuckDB 1.4.4 1807111.6467 ms

**Apertura / Opening** · ms / CPU ms / RSS MiB

| Datos / Data | KSE V27 | KSE V30 | KSE V31 | ClickHouse 25.8.33.6 | DuckDB 1.4.4 |
| --- | ---: | ---: | ---: | ---: | ---: |
| TPC-H SF1 | 2322.2486 / 2193.5575 / 203.0605 | 2322.3023 / 2257.7455 / 203.0410 | 2321.5641 / 2210.7540 / 202.9766 | 441.8911 / 513.0440 / 704.1719 | 23.9087 / 19.6926 / 38.2695 |
| NYC | 12930.3618 / 22106.0395 / 108.9141 | 12981.3967 / 22442.4880 / 108.7852 | 12920.0908 / 22276.2200 / 108.8535 | 464.4095 / 578.6840 / 714.2852 | 21.0570 / 17.3963 / 38.1445 |
| Criteo | 171.0267 / 97.7120 / 29.1172 | 171.1593 / 97.0600 / 29.1133 | 170.4622 / 96.8570 / 28.9883 | — / 8171.0760 / 872.8164 | 17.4266 / 16.1813 / 37.8711 |

**ES** · La apertura incluye el arranque del servidor de KSE o ClickHouse. DuckDB abre el catálogo mediante su API C. En Criteo medí la CPU y la memoria de ClickHouse antes de iniciar el cliente, sin registrar el instante de disponibilidad. En Taxis, las tres versiones de KSE usan proyecciones automáticas en esta tabla.

**EN** · Opening includes starting the KSE or ClickHouse server. DuckDB opens the catalog through its C API. For ClickHouse on Criteo, I measured CPU and memory before starting the client, without timing readiness. For NYC taxis, all three KSE versions in this table use automatic projections.

**ES** · Con las cuatro proyecciones fijas del despliegue, la mediana de apertura de Taxis fue de 13,411 s en V30 y 13,417 s en V31. La CPU pasó de 9,33 a 9,35 s. Seis aperturas por versión y 240 resultados exactos.

**EN** · With the four fixed projections used by the deployment, median taxi opening took 13.411 s on V30 and 13.417 s on V31. CPU time went from 9.33 to 9.35 s. Six openings per version and 240 correct results.

**Reconstrucción de índices de Criteo / Criteo index rebuild** · 582.06 s · CPU 552.98 s · RSS 1300.54 MiB

**ES** · Prueba interna en Oracle Linux 9.8 con un AMD EPYC 7J13 y 30,9 GiB de RAM visible para el sistema. Procesos nativos sin contenedores, con cuatro CPU lógicas en dos núcleos y un límite de 12 GiB por proceso de prueba. En SF1 y taxis se hicieron seis pasadas por versión de KSE y tres por rival con tablas nativas. En Criteo se hicieron tres por versión de KSE con archivos preparados y una por rival con MergeTree en ClickHouse y Parquet en DuckDB. El coste de reconstrucción parte de columnas existentes. La medición comenzó después de abrir la base. Los formatos y el número de pasadas limitan la comparación. ClickHouse rechazó Q19 de Criteo con el código 48. Para SF1 se usaron las variantes de SQL de cada motor y resultados guardados de SQL Server. Prueba derivada de TPC-H sin certificación del TPC.

**EN** · Internal test on Oracle Linux 9.8 with an AMD EPYC 7J13 and 30.9 GiB of RAM visible to the OS. Native processes ran without containers on four logical CPUs across two cores with a 12 GiB limit per test process. SF1 and NYC used six passes per KSE version and three per competitor with native tables. Criteo used three passes per KSE version with prepared files and one per competitor with MergeTree on ClickHouse and Parquet on DuckDB. Rebuild costs start from existing columns. Timing began after opening. Formats and pass counts limit comparability. ClickHouse rejected Criteo Q19 with error 48. SF1 used engine-specific SQL variants and saved SQL Server results. This TPC-H-derived workload is not TPC certified.

**ms / CPU ms / RSS MiB** · † Diferencia de resultado o encabezado / Output or header mismatch · — Error de ejecución / Execution error

**ES** · Validación de V31 tras la activación en el servidor de pruebas. La huella del ejecutable coincide con la versión evaluada. Pasaron 22 consultas de TPC-H, 80 de los conjuntos de compatibilidad y 2.228 verificaciones adicionales. Antes del despliegue también se probaron 12 consultas reservadas y 48 variantes de parámetros.

**EN** · Post-deployment verification of V31 on the test server. The active executable matched the evaluated binary. All 22 TPC-H queries, 80 existing suite queries and 2,228 additional checks passed. Pre-deployment testing included 12 held-out statements and 48 parameter variants.

| TPC-H SF1 | KSE V27 | KSE V30 | KSE V31 | ClickHouse 25.8.33.6 | DuckDB 1.4.4 |
| --- | ---: | ---: | ---: | ---: | ---: |
| Q01 | 71.7758 / 132.0882 / 120.7617 | 69.1018 / 127.6799 / 120.6973 | 71.1791 / 130.9012 / 120.6387 | 222.6616 / 831.1548 / 739.5273 † | 194.8144 / 373.0480 / 127.6680 † |
| Q02 | 22.7304 / 22.0238 / 128.8984 | 22.3034 / 21.6655 / 128.4746 | 21.8317 / 21.1107 / 128.4727 | 80.7284 / 224.4942 / 864.4336 | 35.7152 / 65.7941 / 173.5391 |
| Q03 | 67.5244 / 66.6361 / 150.8867 | 57.9138 / 57.0436 / 136.3965 | 59.6082 / 58.7920 / 136.3945 | 198.4268 / 712.1718 / 1161.0312 | 77.8163 / 167.4485 / 183.7500 |
| Q04 | 15.1864 / 14.7538 / 150.9492 | 13.7897 / 13.3509 / 136.3965 | 13.9804 / 13.5397 / 136.3945 | 119.5919 / 449.2761 / 1249.0430 | 86.5997 / 180.2205 / 212.7422 |
| Q05 | 36.6302 / 36.0962 / 162.3945 | 33.7171 / 33.1811 / 147.8457 | 34.3114 / 33.7727 / 147.8438 | 353.9231 / 1281.1672 / 1532.4609 | 56.9649 / 166.2268 / 220.9609 |
| Q06 | 8.3888 / 8.0674 / 162.3945 | 10.0703 / 9.7380 / 147.8457 | 8.0601 / 7.7577 / 147.8438 | 59.1301 / 221.4015 / 1534.5039 | 17.1695 / 63.6382 / 221.0430 |
| Q07 | 32.0302 / 31.5333 / 162.4570 | 33.5319 / 32.9758 / 147.9707 | 32.9987 / 32.4978 / 147.9062 | 493.4249 / 1569.4416 / 1592.2070 | 52.3906 / 172.9937 / 228.3281 |
| Q08 | 25.8219 / 25.3429 / 162.4570 | 22.8275 / 22.4026 / 147.9707 | 22.0783 / 21.6505 / 147.9062 | 555.3163 / 2128.4460 / 1669.7656 † | 54.2845 / 155.4914 / 242.4453 † |
| Q09 | 106.8866 / 105.7257 / 169.4688 | 103.3076 / 102.2856 / 157.8418 | 104.6833 / 103.5634 / 157.7773 | 853.4318 / 3276.7823 / 1962.0312 | 156.4444 / 557.9088 / 365.3750 |
| Q10 | 85.3698 / 139.5247 / 221.1836 | 85.7635 / 138.6382 / 204.9785 | 83.3028 / 136.5907 / 204.9141 | 174.0710 / 658.4685 / 1951.7344 | 106.4702 / 300.2548 / 368.9570 |
| Q11 | 11.2775 / 10.5103 / 221.1562 | 11.0474 / 10.2315 / 204.9785 | 10.7605 / 9.9724 / 204.9141 | 35.3851 / 103.1392 / 1762.9961 | 18.0763 / 45.6425 / 369.1367 |
| Q12 | 36.7715 / 36.1298 / 221.1562 | 31.4119 / 30.7745 / 208.3457 | 30.6872 / 30.0895 / 208.2812 | 94.7962 / 345.5159 / 1691.5117 | 43.4925 / 158.3029 / 369.2109 |
| Q13 | 139.3340 / 210.5442 / 231.5645 | 132.2729 / 200.7686 / 222.4590 | 136.1299 / 208.6995 / 222.3711 | 418.0578 / 1271.0616 / 1665.2461 | 183.2692 / 605.5795 / 373.7500 |
| Q14 | 20.6550 / 20.2336 / 231.5645 | 17.6145 / 17.2006 / 212.8379 | 16.7672 / 16.3743 / 212.7734 | 57.3993 / 203.5893 / 1579.3711 † | 28.2715 / 84.9708 / 374.2188 † |
| Q15 | 15.6114 / 15.2242 / 231.5645 | 24.3319 / 23.8903 / 214.1074 | 11.3376 / 11.0040 / 212.7734 | 101.1830 / 362.7104 / 1575.5742 | 26.2134 / 94.8268 / 374.2383 |
| Q16 | 40.8446 / 30.8450 / 231.5645 | 44.8346 / 34.9624 / 218.0215 | 41.5452 / 31.2330 / 212.7734 | 55.6150 / 95.8498 / 1470.7500 | 59.4961 / 132.6244 / 385.8789 |
| Q17 | 18.7596 / 16.0223 / 231.5645 | 18.8462 / 16.1534 / 218.0215 | 19.0416 / 16.2583 / 212.7734 | 190.5469 / 712.9240 / 1342.7969 † | 45.3158 / 163.1796 / 385.6641 † |
| Q18 | 24.8042 / 24.2838 / 236.2910 | 25.1624 / 24.6074 / 222.8535 | 24.3983 / 23.8827 / 214.6094 | 132.0377 / 440.9509 / 1334.3281 † | 192.3147 / 734.1118 / 393.0273 † |
| Q19 | 20.6704 / 20.2021 / 238.2910 | 25.1136 / 24.6287 / 235.2754 | 23.3582 / 22.8686 / 226.0586 | 171.6607 / 651.6965 / 1301.9883 | 64.2341 / 202.8673 / 387.9141 |
| Q20 | 31.2125 / 30.6132 / 238.2910 | 31.1507 / 30.5969 / 235.8027 | 39.4185 / 38.7738 / 238.7891 | 59.6927 / 186.0957 / 1257.0938 | 45.9586 / 150.3822 / 370.2812 |
| Q21 | 103.9987 / 102.9749 / 236.7422 | 101.8710 / 100.9042 / 235.8027 | 102.4456 / 101.4591 / 238.7891 | 5625.3786 / 21229.5837 / 4976.3828 | 144.5298 / 480.6397 / 362.4492 |
| Q22 | 17.2110 / 16.7882 / 239.2148 | 15.7368 / 15.3417 / 235.8027 | 15.8227 / 15.4304 / 238.7891 | 70.3573 / 211.3165 / 4976.1602 | 36.7319 / 92.3863 / 350.3242 |

| NYC | KSE V27 | KSE V30 | KSE V31 | ClickHouse 25.8.33.6 | DuckDB 1.4.4 |
| --- | ---: | ---: | ---: | ---: | ---: |
| Q01 | 0.5188 / 0.2721 / 28.9102 | 0.5263 / 0.2721 / 28.9141 | 0.5140 / 0.2538 / 28.8496 | 1.7282 / 2.0933 / 720.1797 | 3.1618 / 3.7883 / 43.6289 |
| Q02 | 0.2982 / 0.1313 / 28.9121 | 0.2872 / 0.1272 / 28.9180 | 0.2878 / 0.1159 / 28.8516 | 329.0586 / 660.7137 / 728.6406 | 286.4332 / 398.9040 / 214.2578 |
| Q03 | 0.2874 / 0.1354 / 28.9141 | 0.2871 / 0.1373 / 28.9180 | 0.2687 / 0.1273 / 28.8535 | 117.9784 / 450.4942 / 734.8438 | 89.9305 / 348.7994 / 219.0859 |
| Q04 | 0.3012 / 0.1543 / 28.9258 | 0.3085 / 0.1589 / 28.9297 | 0.2957 / 0.1517 / 28.8672 | 52.2987 / 189.8779 / 737.7031 | 236.6994 / 811.1323 / 263.0117 |
| Q05 | 0.2552 / 0.1176 / 28.9883 | 0.2685 / 0.1173 / 28.9297 | 0.2221 / 0.0959 / 28.8672 | 66.7175 / 245.8833 / 751.4297 | 20.8901 / 79.8694 / 263.5352 |
| Q06 | 0.6462 / 0.5129 / 28.9883 | 0.6464 / 0.4889 / 28.9297 | 0.6097 / 0.4675 / 28.8672 | 110.7934 / 427.0457 / 754.2852 | 48.9576 / 190.9051 / 263.6992 |
| Q07 | 0.2234 / 0.0919 / 28.9883 | 0.2604 / 0.1037 / 28.9297 | 0.2415 / 0.1042 / 28.8672 | 145.5380 / 553.7359 / 756.9766 | 12.0249 / 44.8706 / 264.3398 |
| Q08 | 5.1123 / 4.9266 / 28.9883 | 4.3174 / 4.1183 / 28.9297 | 5.3310 / 5.1396 / 28.8672 | 95.2833 / 249.5170 / 767.1641 | 201.0013 / 791.4600 / 264.3438 |
| Q09 | 0.5778 / 0.4188 / 28.9883 | 0.5753 / 0.4270 / 28.9297 | 0.5912 / 0.4312 / 28.8672 | 7.5026 / 14.7859 / 769.3008 | 5.8873 / 19.8415 / 262.3555 |
| Q10 | 0.2795 / 0.1322 / 29.0508 | 0.2881 / 0.1328 / 28.9922 | 0.2646 / 0.1189 / 28.8672 | 159.1571 / 593.5468 / 772.0508 | 229.3752 / 902.0033 / 264.0156 |
| Q11 | 0.2582 / 0.1113 / 29.0508 | 0.2690 / 0.1167 / 28.9922 | 0.2473 / 0.1042 / 28.8672 | 176.1185 / 684.3180 / 775.7773 | 162.6567 / 640.0158 / 264.1562 |
| Q12 | 0.2705 / 0.1186 / 29.0508 | 0.2725 / 0.1220 / 28.9922 | 0.2465 / 0.1043 / 28.8672 | 163.0516 / 635.7690 / 776.3516 | 128.5637 / 504.0719 / 264.1797 |
| Q13 | 0.3837 / 0.2403 / 29.1250 | 0.4056 / 0.2445 / 29.0508 | 0.3657 / 0.2258 / 28.9258 | 175.9327 / 686.6380 / 778.8047 | 140.1431 / 551.0508 / 264.2148 |
| Q14 | 0.2503 / 0.1040 / 29.1250 | 0.2674 / 0.1192 / 29.0508 | 0.2328 / 0.1049 / 28.9258 | 301.8780 / 1177.0624 / 785.4336 | 118.7670 / 466.1585 / 264.2188 |
| Q15 | 0.6931 / 0.4138 / 29.1758 | 0.6947 / 0.3988 / 29.1211 | 0.6379 / 0.3722 / 28.9883 | 231.0035 / 901.3390 / 786.0195 | 152.9525 / 596.5724 / 264.0078 |
| Q16 | 4.1222 / 3.9071 / 30.6953 | 3.9806 / 3.7567 / 30.4453 | 4.0067 / 3.7926 / 30.3223 | 14.7082 / 47.1514 / 786.3984 | 91.1649 / 350.3290 / 264.5508 |
| Q17 | 0.4031 / 0.2409 / 30.6953 | 0.3952 / 0.2235 / 30.4453 | 0.3869 / 0.2158 / 30.3223 | 173.3069 / 657.0873 / 786.5117 | 141.1225 / 554.8994 / 264.6523 |
| Q18 | 0.8775 / 0.7196 / 30.6953 | 0.8273 / 0.6564 / 30.4453 | 0.8965 / 0.7528 / 30.3223 | 155.3040 / 600.7492 / 782.8164 | 59.4427 / 232.0472 / 264.7383 |
| Q19 | 2.0103 / 1.8248 / 30.6953 | 1.8489 / 1.6460 / 30.4453 | 2.0409 / 1.8637 / 30.3223 | 15.2517 / 45.1599 / 786.2383 | 65.2572 / 253.0696 / 265.7148 |
| Q20 | 0.2721 / 0.1204 / 30.6953 | 0.2909 / 0.1241 / 30.4453 | 0.2691 / 0.1182 / 30.3223 | 10.1205 / 26.8097 / 786.9766 | 5.3822 / 16.5590 / 265.5625 |

| Criteo | KSE V27 | KSE V30 | KSE V31 | ClickHouse 25.8.33.6 | DuckDB 1.4.4 |
| --- | ---: | ---: | ---: | ---: | ---: |
| Q01 | 0.6771 / 0.4214 / 29.7891 | 0.6540 / 0.4058 / 29.7852 | 0.6589 / 0.4167 / 29.7227 | 238.5578 / 241.8497 / 883.5469 | 1513.3372 / 5344.9101 / 166.0820 |
| Q02 | 4.1205 / 3.9121 / 29.9297 | 4.0478 / 3.8523 / 29.9258 | 3.9944 / 3.7920 / 29.9258 | 7691.9272 / 27425.5133 / 927.3086 | 23215.2487 / 88538.8368 / 273.9844 |
| Q03 | 0.7554 / 0.5819 / 30.0703 | 0.7263 / 0.5526 / 30.0664 | 0.7248 / 0.5682 / 30.0664 | 13724.8554 / 52187.1298 / 965.4258 | 9423.6777 / 37039.3328 / 280.7812 |
| Q04 | 1.9896 / 1.7881 / 30.0859 | 1.9381 / 1.7681 / 30.1445 | 2.0526 / 1.8618 / 30.0820 | 180.1161 / 373.1046 / 965.5625 | 4175.7740 / 2853.7634 / 291.8516 |
| Q05 | 17780.5362 / 7822.7242 / 31.9648 | 17791.1630 / 7847.3189 / 32.1094 | 17782.4890 / 7789.2150 / 31.8906 | 34903.3504 / 41090.7246 / 968.3945 | 104815.4902 / 27988.2496 / 360.3438 |
| Q06 | 1.7623 / 1.5091 / 31.6836 | 1.7725 / 1.5088 / 31.7383 | 1.8420 / 1.5695 / 31.6836 | 33132.6302 / 118973.1744 / 981.8789 | 319324.8268 / 189690.9998 / 754.9727 |
| Q07 | 13785.8266 / 11964.6960 / 31.9375 | 13786.0280 / 11790.4142 / 32.0781 | 13782.8838 / 11948.4943 / 31.9531 | 84600.7838 / 115657.5491 / 1006.3047 | 261002.6560 / 167181.8585 / 1025.3516 |
| Q08 | 3330.3543 / 2541.3259 / 34.1602 | 3305.2572 / 2516.9307 / 34.1953 | 3318.5307 / 2533.1437 / 34.0703 | 6936.9781 / 15869.1024 / 1016.8984 | 327176.5113 / 121217.1942 / 1352.1211 |
| Q09 | 2.2560 / 1.9982 / 33.1133 | 2.2950 / 2.0165 / 33.1680 | 2.2812 / 2.0133 / 33.1133 | 429294.5673 / 787846.8308 / 1083.2031 | 475400.6079 / 801867.1647 / 2405.5117 |
| Q10 | 13732.0667 / 28651.2114 / 36.6562 | 13794.3000 / 28835.7579 / 36.7734 | 13731.5625 / 28843.9667 / 36.6562 | 67236.1910 / 256380.3894 / 1129.2695 | 79712.8336 / 165821.9337 / 2811.1836 |
| Q11 | 2579.6092 / 2524.2335 / 36.6562 | 1931.2720 / 1882.3960 / 36.7734 | 1863.6405 / 1816.0331 / 36.6562 | 37539.2782 / 112265.3155 / 1126.6797 | 177360.8658 / 205443.0012 / 2816.3320 |
| Q12 | 612.3419 / 607.6063 / 36.6562 | 593.3574 / 589.0124 / 36.7734 | 604.8011 / 600.3650 / 36.6562 | 14989.7742 / 51636.1875 / 4583.5078 | 24754.2229 / 59006.2370 / 7495.3242 |
| Q13 | 300.7911 / 298.4010 / 36.6562 | 296.6027 / 294.1898 / 36.7734 | 299.2373 / 296.8391 / 36.6562 | 7368.6634 / 28670.6797 / 4342.1094 | 12157.0675 / 39632.0019 / 7541.1797 |
| Q14 | 28088.1433 / 56286.2936 / 42.3711 | 28286.4994 / 54334.1643 / 42.4297 | 28320.1668 / 54991.0153 / 42.3477 | 84542.4293 / 326344.2652 / 2800.5352 | 167713.0486 / 199804.8992 / 5524.5781 |
| Q15 | 137.4395 / 136.1567 / 42.4961 | 136.2773 / 135.1696 / 42.4922 | 136.9648 / 135.7542 / 42.4102 | 55798.9556 / 219052.5818 / 1230.4102 | 87242.7015 / 109572.4957 / 3870.5508 |
| Q16 | 0.7611 / 0.5501 / 42.4961 | 0.7828 / 0.5576 / 42.4922 | 0.8101 / 0.5589 / 42.4102 | 8252.0564 / 32319.7316 / 1180.2109 | 9721.6828 / 37387.9085 / 2857.3086 |
| Q17 | 68.8316 / 68.1289 / 42.4961 | 67.8478 / 67.1252 / 42.4922 | 68.4272 / 67.6857 / 42.4102 | 9769.4880 / 38244.3296 / 1204.9570 | 26753.9706 / 47089.4864 / 2859.4648 |
| Q18 | 4.5231 / 2.6841 / 42.5000 | 4.6176 / 2.5831 / 42.4961 | 4.1887 / 2.4568 / 42.4141 | 4557.9746 / 17309.3219 / 1189.4453 | 12677.8546 / 13861.6208 / 2879.2188 |
| Q19 | 10.8100 / 9.6429 / 42.9727 | 10.4737 / 9.4504 / 42.9648 | 10.7141 / 9.5170 / 42.8828 | — | 13150.8745 / 5790.1479 / 3058.9961 |
| Q20 | 666.8735 / 653.5188 / 48.8672 | 671.4007 / 660.0496 / 49.3320 | 683.6688 / 670.3797 / 49.2969 | 2540.6621 / 7430.8558 / 1194.6641 | 158369.8770 / 67451.9178 / 3059.0273 |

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
