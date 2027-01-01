# Khipu Semantic Engine (KSE)

**Fred Moya · Khipu Systems** · [Español](#español) · [English](#english) · [LinkedIn](https://www.linkedin.com/in/fred-moya-espinoza/)

## Español

Desarrollé **KSE**, un motor de bases de datos columnar diseñado para ejecutar consultas analíticas sobre grandes volúmenes de datos con mayor rapidez y menor consumo de CPU y memoria.

KSE almacena los datos por columnas en archivos de formato propio (`.kpu`) y permite consultarlos con T-SQL. Puede funcionar junto a los sistemas existentes como motor analítico complementario (*sidecar*) para construir un *data warehouse* o un *data mart*.

**KSE V24 está activo en el entorno de pruebas.** En la evaluación interna, sus 62 consultas dieron los resultados esperados. Para 40 de ellas usé datos públicos descargados de Criteo y de la ciudad de Nueva York. Al ejecutar esas 40 consultas en el mismo servidor, KSE y el motor de referencia dieron las mismas respuestas.

**Tiempo de las 20 consultas de cada conjunto con la base abierta**

| Fuente de los datos | Registros | KSE V24 | Referencia |
|---|---:|---:|---:|
| [Criteo · anuncios mostrados](https://huggingface.co/datasets/criteo/CriteoClickLogs) | 4.373.472.329 | **1 min 27 s** | 38 min 25 s |
| [Ciudad de Nueva York · viajes en taxi amarillo](https://www.nyc.gov/site/tlc/about/tlc-trip-record-data.page) | 48.722.602 | **24,2 ms** | 2.204 ms |

Frente al mismo motor de referencia, KSE redujo **el tiempo de CPU en un 94,6 % y el pico de memoria en un 99,3 %** con Criteo. Con taxis, las reducciones fueron del **99,7 % y del 86,7 %**, respectivamente.

Los tiempos y el consumo de recursos excluyen la preparación y la apertura. KSE tardó **13 segundos en abrir la base de taxis**. En Criteo, KSE usó índices y cálculos previos que tardaron casi 9 minutos en reconstruirse. El motor de referencia ejecutó cada consulta una vez sobre archivos Parquet.

[Resultados y límites de V24](#kse-v24--62-consultas--62-queries) · [Prueba V8 de la ficha de LinkedIn](#measurements--mediciones) · [Evaluar KSE con tus datos y consultas](https://www.linkedin.com/in/fred-moya-espinoza/)

## English

I built **KSE**, a columnar database engine designed to run analytical queries on large datasets faster while using less CPU time and memory.

KSE stores data by column in its own `.kpu` file format and supports T-SQL queries. It can run alongside existing systems as an analytics *sidecar* for a data warehouse or data mart.

**KSE V24 is running in the test environment.** All 62 queries returned the expected results in our internal evaluation. For 40 of them I used public data downloaded from Criteo and the City of New York. KSE and the reference engine returned the same answers for all 40 on the same server.

**Time for 20 queries per dataset with the database open**

| Data source | Records | KSE V24 | Reference |
|---|---:|---:|---:|
| [Criteo · ad impressions](https://huggingface.co/datasets/criteo/CriteoClickLogs) | 4,373,472,329 | **1 min 27 s** | 38 min 25 s |
| [New York City · yellow taxi trips](https://www.nyc.gov/site/tlc/about/tlc-trip-record-data.page) | 48,722,602 | **24.2 ms** | 2,204 ms |

Compared with the same reference engine, KSE used **94.6% less CPU time and 99.3% less peak memory** on Criteo. On NYC taxi data, the reductions were **99.7% and 86.7%**, respectively.

Time and resource measurements exclude preparation and opening. KSE took **13 seconds to open the taxi database**. On Criteo, KSE used indexes and precomputed aggregates that took nearly 9 minutes to rebuild. The reference engine ran each query once on Parquet files.

[V24 results and limitations](#kse-v24--62-consultas--62-queries) · [V8 test from the LinkedIn fact sheet](#measurements--mediciones) · [Evaluate KSE with your data and queries](https://www.linkedin.com/in/fred-moya-espinoza/)

---

## KSE V24 · 62 consultas / 62 queries

**ES** · La consulta que identifica las 50 categorías más frecuentes en un día de Criteo pasó de 831 a 307 ms. Frente a V21, V24 fue más rápida en 41 consultas y más lenta en 21. La mediana del pico de memoria subió en las 62. Tras el despliegue verifiqué que el ejecutable activo coincidía con el evaluado y que las 62 respuestas seguían siendo correctas. La tabla resume las mediciones previas al despliegue.

**EN** · The query that finds the 50 most frequent categories in one day of Criteo data fell from 831 to 307 ms. Compared with V21, V24 was faster on 41 queries and slower on 21. Median peak memory rose on all 62. After deployment I verified that the active executable matched the tested build and all 62 answers remained correct. The table summarizes the pre-deployment measurements.

<details>
<summary>Método, motores de referencia y resultados por consulta / Method, reference engines and per-query results</summary>

**ES** · El resumen compara V24 con DuckDB 1.4.4 en las 20 consultas de cada conjunto. Para Criteo, el tiempo de las consultas fue de 87,284 frente a 2.305,132 s, el tiempo de CPU de 127,564 frente a 2.380,883 s y el pico de memoria de 49,93 frente a 7.561,72 MiB. La tabla de tres motores excluye Q19 de Criteo porque ClickHouse no pudo ejecutarla.

**EN** · The summary compares V24 with DuckDB 1.4.4 on all 20 queries per dataset. On Criteo, elapsed time was 87.284 versus 2,305.132 s, CPU time was 127.564 versus 2,380.883 s and peak memory was 49.93 versus 7,561.72 MiB. The three-engine table excludes Criteo Q19 because ClickHouse could not run it.

**ES** · Entre los resultados equivalentes, V24 registró menos tiempo, CPU y memoria en 56 de 56 consultas frente a ClickHouse y 57 de 57 frente a DuckDB. En SF1 se excluyeron cinco resultados de cada motor por diferencias en decimales o encabezados. Frente a V21, el tiempo de CPU bajó en 40 consultas. El pico de memoria en las consultas de taxis pasó de 33,89 a 36,17 MiB. Las 12 consultas que habían perdido velocidad frente a V16 fueron más rápidas en V24 que en V16 y V21. Al repetir V21, solo se reprodujeron seis de esas pérdidas.

**EN** · For matching results, V24 used less elapsed time, CPU time and memory on 56 of 56 queries against ClickHouse and 57 of 57 against DuckDB. Five SF1 results per engine were excluded because of decimal or column name differences. Compared with V21, CPU time fell on 40 queries. Peak memory during taxi queries rose from 33.89 to 36.17 MiB. All 12 queries that had slowed down relative to V16 were faster on V24 than on V16 and V21. Only six of those slowdowns recurred when V21 was retested.

**ES** · Con proyecciones automáticas, la mediana de apertura de taxis pasó de 19,99 a 12,97 s frente a V21. Durante la apertura, el tiempo de CPU pasó de 22,14 a 22,04 s y el pico de memoria de 111,08 a 120,52 MiB. Con las cuatro proyecciones fijas del entorno desplegado, las seis aperturas por versión no mostraron una diferencia concluyente (13,416 frente a 13,408 s). El tiempo de CPU subió de 9,00 a 10,32 s. Las 240 respuestas fueron correctas. En otra ronda, la candidata V22 abrió la base en 19,52 s frente a 19,98 s de V21, con mayor consumo de CPU y memoria.

**EN** · With automatic projections, median taxi database opening time fell from 19.99 s on V21 to 12.97 s on V24. During opening, CPU time went from 22.14 to 22.04 s and peak memory from 111.08 to 120.52 MiB. With the four fixed projections used in the deployed environment, six openings per version showed no conclusive difference (13.416 versus 13.408 s). CPU time rose from 9.00 to 10.32 s. All 240 responses were correct. In a separate run, the V22 candidate opened the database in 19.52 s versus 19.98 s for V21, with higher CPU and memory use.

**ES** · Los totales suman las medianas de cada consulta. Para la memoria se toma el mayor de los picos medianos por consulta. La tabla incluye solo resultados coincidentes en los tres motores. La columna de exactitud cubre el conjunto completo.

**EN** · Totals sum per-query medians. Memory is the highest per-query median peak resident memory. Totals include only queries where all three engines matched the reference. Accuracy covers the full set.

| Data | Motor / Engine | Exactas / Exact | Comparadas / Compared | ms | CPU ms | RSS MiB |
|---|---|---:|---:|---:|---:|---:|
| SF1 | KSE V21 | 22/22 | 17 | 835.042 | 939.2415 | 265.6504 |
| SF1 | KSE V24 | 22/22 | 17 | 809.2458 | 910.3369 | 265.8398 |
| SF1 | ClickHouse 25.8.33.6 | 17/22 | 17 | 8740.3624 | 31910.2487 | 4973.4805 |
| SF1 | DuckDB 1.4.4 | 17/22 | 17 | 1213.276 | 3608.4163 | 399.043 |
| NYC | KSE V21 | 20/20 | 20 | 27.8752 | 24.345 | 33.8906 |
| NYC | KSE V24 | 20/20 | 20 | 24.1624 | 20.7638 | 36.168 |
| NYC | ClickHouse 25.8.33.6 | 20/20 | 20 | 2503.7147 | 8837.2388 | 758.4375 |
| NYC | DuckDB 1.4.4 | 20/20 | 20 | 2203.5728 | 7766.5931 | 270.9336 |
| Criteo | KSE V21 | 20/20 | 19 | 87864.819 | 127684.2666 | 49.8398 |
| Criteo | KSE V24 | 20/20 | 19 | 87272.8716 | 127554.5118 | 49.9258 |
| Criteo | ClickHouse 25.8.33.6 | 19/20 | 19 | 900083.6897 | 2246998.5435 | 4879.9453 |
| Criteo | DuckDB 1.4.4 | 20/20 | 19 | 2291983.7387 | 2374924.6933 | 7561.7188 |

**Criteo sin Q09 / excluding Q09** · 18 SQL · KSE V21 87861.4539 ms · KSE V24 87270.62 ms · ClickHouse 25.8.33.6 471493.6833 ms · DuckDB 1.4.4 1810625.3553 ms

**Apertura / Opening** · ms / CPU ms / RSS MiB

| Datos / Data | KSE V21 | KSE V24 | ClickHouse | DuckDB |
|---|---:|---:|---:|---:|
| TPC-H SF1 | 2322.7042 / 2200.5695 / 202.8809 | 2323.1565 / 2264.2535 / 203.0215 | 444.8222 / 520.6820 / 682.0469 | 23.3257 / 19.0271 / 38.2773 |
| NYC | 19994.0420 / 22138.9025 / 111.0801 | 12965.7710 / 22042.0940 / 120.5234 | 442.3674 / 567.6900 / 696.1406 | 21.9113 / 18.3229 / 38.1367 |
| Criteo | 174.7672 / 101.1540 / 28.9102 | 201.8105 / 102.2480 / 29.0547 | — / 7975.1630 / 884.7969 | 17.8720 / 16.4078 / 37.8516 |

**ES** · La apertura incluye el arranque del servidor de KSE o ClickHouse. DuckDB abre el catálogo mediante su API C. En Criteo medí la CPU y la memoria de ClickHouse antes de iniciar el cliente, sin registrar el instante de disponibilidad. En Taxis, las dos versiones de KSE usan proyecciones automáticas en esta tabla.

**EN** · Opening includes starting the KSE or ClickHouse server. DuckDB opens the catalog through its C API. For ClickHouse on Criteo, I measured CPU and memory before starting the client, without timing readiness. For NYC taxis, both KSE versions in this table use automatic projections.

**Reconstrucción de índices de Criteo / Criteo index rebuild** · 535.95 s · CPU 558.50 s · RSS 1305.64 MiB

**ES** · Prueba interna en Oracle Linux 9.8 con un AMD EPYC 7J13 y 30,9 GiB de RAM visible para el sistema. Procesos nativos sin contenedores, con cuatro CPU lógicas en dos núcleos y un límite de 12 GiB por proceso de prueba. En SF1 y taxis se hicieron seis pasadas por versión de KSE y tres por rival con tablas nativas. En Criteo se hicieron tres por versión de KSE con archivos preparados y una por rival con MergeTree en ClickHouse y Parquet en DuckDB. El coste de reconstrucción parte de columnas existentes. La medición comenzó después de abrir la base. Los formatos y el número de pasadas limitan la comparación. ClickHouse rechazó Q19 de Criteo con el código 48. Para SF1 se usaron las variantes de SQL de cada motor y resultados guardados de SQL Server. Prueba derivada de TPC-H sin certificación del TPC.

**EN** · Internal test on Oracle Linux 9.8 with an AMD EPYC 7J13 and 30.9 GiB of RAM visible to the OS. Native processes ran without containers on four logical CPUs across two cores with a 12 GiB limit per test process. SF1 and NYC used six passes per KSE version and three per competitor with native tables. Criteo used three passes per KSE version with prepared files and one per competitor with MergeTree on ClickHouse and Parquet on DuckDB. Rebuild costs start from existing columns. Timing began after opening. Formats and pass counts limit comparability. ClickHouse rejected Criteo Q19 with error 48. SF1 used engine-specific SQL variants and saved SQL Server results. This TPC-H-derived workload is not TPC certified.

**ms / CPU ms / RSS MiB** · † Diferencia de resultado o encabezado / Output or header mismatch · — Error de ejecución / Execution error

| SF1 | KSE V21 | KSE V24 | ClickHouse 25.8.33.6 | DuckDB 1.4.4 |
|---|---:|---:|---:|---:|
| Q01 | 70.1134 / 128.7217 / 120.5625 | 70.2271 / 128.9193 / 120.6133 | 215.5326 / 823.5072 / 719.293 † | 180.0687 / 370.0437 / 124.5508 † |
| Q02 | 22.9437 / 22.3241 / 128.6523 | 22.5705 / 21.8776 / 128.791 | 94.5946 / 242.1391 / 845.7422 | 35.0413 / 66.7572 / 172.2148 |
| Q03 | 67.4755 / 66.5374 / 150.6406 | 67.2613 / 66.3176 / 150.7793 | 200.3956 / 697.8505 / 1156.8633 | 74.0323 / 162.0272 / 185.5938 |
| Q04 | 38.1642 / 37.5157 / 164.9492 | 32.6344 / 31.9704 / 165.0879 | 124.5703 / 446.7663 / 1192.5156 | 90.4638 / 165.432 / 209.9531 |
| Q05 | 35.8463 / 35.2324 / 176.3984 | 36.5167 / 35.9125 / 176.5371 | 279.6968 / 1018.8736 / 1514.8789 | 56.8196 / 163.1941 / 217.2539 |
| Q06 | 8.581 / 8.2229 / 176.3984 | 8.298 / 7.9692 / 176.5371 | 60.346 / 225.494 / 1476.6602 | 17.2998 / 64.36 / 217.332 |
| Q07 | 31.5374 / 31.0567 / 176.4609 | 30.0504 / 29.5788 / 176.5371 | 430.7459 / 1382.5209 / 1510.0977 | 50.8671 / 171.1505 / 227.0312 |
| Q08 | 24.7473 / 24.2925 / 176.4609 | 25.0885 / 24.6629 / 176.5996 | 632.2491 / 2424.6974 / 1729.9023 † | 56.2909 / 151.3592 / 238.7656 † |
| Q09 | 111.9336 / 110.8273 / 183.4688 | 101.782 / 100.6932 / 183.6074 | 837.5249 / 3177.4159 / 1932.9922 | 154.7572 / 559.0963 / 366.832 |
| Q10 | 81.3372 / 134.254 / 235.1797 | 81.9545 / 132.6717 / 235.3184 | 176.5358 / 640.2229 / 1939.8711 | 110.8306 / 289.0784 / 363.9336 |
| Q11 | 11.076 / 10.3414 / 235.1797 | 11.0354 / 10.2771 / 235.3184 | 40.1513 / 110.4775 / 1788.957 | 17.2039 / 47.5624 / 358.6719 |
| Q12 | 32.8791 / 32.2536 / 235.1797 | 32.9043 / 32.3041 / 235.3184 | 94.0119 / 343.5305 / 1729.4102 | 44.775 / 158.6795 / 358.4453 |
| Q13 | 133.4342 / 203.6337 / 261.9219 | 129.9678 / 199.0135 / 262.0605 | 435.216 / 1283.9043 / 1699.0078 | 175.9613 / 599.49 / 360.9883 |
| Q14 | 21.8566 / 21.4118 / 261.9219 | 23.64 / 23.205 / 262.0605 | 55.5721 / 194.5013 / 1602.7109 † | 27.9971 / 85.5351 / 350.8594 † |
| Q15 | 19.3004 / 18.888 / 261.9219 | 17.0144 / 16.6183 / 262.0605 | 98.0576 / 351.2608 / 1510.0938 | 26.3966 / 93.8596 / 350.9219 |
| Q16 | 40.2511 / 30.5395 / 261.9219 | 40.0517 / 30.6496 / 262.123 | 56.091 / 93.4473 / 1471.5508 | 58.3782 / 128.7986 / 358.2656 |
| Q17 | 18.3978 / 15.6892 / 261.9219 | 18.2635 / 15.5106 / 262.123 | 197.0663 / 727.752 / 1365.5156 † | 44.9424 / 160.7722 / 362.875 † |
| Q18 | 26.8116 / 26.2832 / 261.9219 | 27.7431 / 27.1935 / 262.123 | 151.5719 / 471.176 / 1302.7031 † | 191.1474 / 732.744 / 406.625 † |
| Q19 | 21.2668 / 20.8011 / 265.6504 | 21.2003 / 20.7345 / 265.8398 | 169.883 / 637.0856 / 1276.9414 | 68.7791 / 204.8836 / 399.043 |
| Q20 | 31.947 / 31.3381 / 265.6504 | 31.9553 / 31.3123 / 265.8398 | 59.6471 / 187.3987 / 1237.5664 | 48.0614 / 157.3549 / 398.5 |
| Q21 | 130.0655 / 128.9037 / 263.7891 | 127.6852 / 126.4788 / 263.9902 | 5522.869 / 20905.0818 / 4958.1094 | 143.3467 / 488.9446 / 373.2266 |
| Q22 | 17.003 / 16.5719 / 263.7891 | 16.3637 / 15.9576 / 263.9902 | 60.0255 / 166.779 / 4973.4805 | 40.262 / 87.7475 / 350.1133 |

| NYC | KSE V21 | KSE V24 | ClickHouse 25.8.33.6 | DuckDB 1.4.4 |
|---|---:|---:|---:|---:|
| Q01 | 0.6342 / 0.3897 / 32.7305 | 0.5381 / 0.2797 / 34.4453 | 1.7475 / 2.1357 / 700.4336 | 2.85 / 2.9913 / 39.6133 |
| Q02 | 0.4316 / 0.2739 / 32.7305 | 0.2936 / 0.1273 / 34.4492 | 333.3298 / 661.8555 / 707.9102 | 286.5961 / 394.472 / 216.8672 |
| Q03 | 0.5026 / 0.3559 / 32.7344 | 0.281 / 0.135 / 34.4492 | 118.919 / 452.6799 / 712.207 | 89.2329 / 348.3365 / 217.6875 |
| Q04 | 1.3065 / 1.1581 / 32.7344 | 0.2911 / 0.1574 / 34.4609 | 52.4787 / 188.9496 / 712.6758 | 233.9404 / 801.8688 / 263.5234 |
| Q05 | 0.3766 / 0.2183 / 32.7344 | 0.2581 / 0.1147 / 34.5234 | 67.7595 / 248.8761 / 722.9922 | 20.9988 / 80.1254 / 264.0117 |
| Q06 | 1.1109 / 0.9724 / 32.7344 | 1.2346 / 1.0932 / 34.5234 | 111.4848 / 429.943 / 728.7734 | 49.2255 / 192.6428 / 264.1445 |
| Q07 | 0.2893 / 0.1243 / 32.7344 | 0.2521 / 0.1088 / 34.5234 | 145.4381 / 554.0924 / 737.9219 | 12.0432 / 44.9263 / 264.7617 |
| Q08 | 8.6149 / 8.3975 / 32.7344 | 8.6797 / 8.4719 / 34.5234 | 95.3126 / 249.97 / 747.9844 | 202.1791 / 795.7368 / 265.8633 |
| Q09 | 0.9767 / 0.8088 / 32.7344 | 0.9778 / 0.8169 / 34.5234 | 7.5237 / 15.9878 / 749.3633 | 5.4184 / 18.6964 / 264.9297 |
| Q10 | 0.823 / 0.6742 / 32.7344 | 0.2787 / 0.1238 / 34.5234 | 158.8869 / 593.1612 / 752.3242 | 230.4682 / 905.424 / 268.25 |
| Q11 | 0.399 / 0.2445 / 32.7344 | 0.255 / 0.1069 / 34.5234 | 172.487 / 670.5139 / 752.0195 | 162.4109 / 639.1104 / 268.4219 |
| Q12 | 0.3934 / 0.2475 / 32.7344 | 0.2558 / 0.1149 / 34.5234 | 162.6335 / 632.0154 / 751.793 | 128.5536 / 505.4383 / 268.4336 |
| Q13 | 1.4846 / 1.3256 / 32.7344 | 0.3914 / 0.2475 / 34.5938 | 175.8627 / 684.2086 / 755.3242 | 141.3331 / 555.9381 / 268.4492 |
| Q14 | 0.412 / 0.2604 / 32.7344 | 0.2448 / 0.1052 / 34.5938 | 302.5154 / 1180.6814 / 756.5078 | 118.4461 / 464.9324 / 268.4648 |
| Q15 | 0.7453 / 0.463 / 32.7344 | 0.657 / 0.3938 / 34.6484 | 230.682 / 896.6794 / 757.582 | 150.6742 / 592.1817 / 268.5273 |
| Q16 | 4.6575 / 4.4266 / 33.8906 | 4.7309 / 4.499 / 36.168 | 14.9217 / 47.2216 / 758.4375 | 94.3978 / 359.3435 / 269.7969 |
| Q17 | 1.5479 / 1.3633 / 33.8906 | 0.3969 / 0.2291 / 36.168 | 172.7549 / 655.9223 / 758.2227 | 141.4431 / 556.0824 / 269.8906 |
| Q18 | 0.8291 / 0.668 / 33.8906 | 0.9387 / 0.7831 / 36.168 | 154.3178 / 599.6665 / 758.3828 | 60.0292 / 234.3721 / 269.9609 |
| Q19 | 1.9602 / 1.7656 / 33.8906 | 2.9101 / 2.7195 / 36.168 | 14.6891 / 46.1132 / 756.1211 | 67.6739 / 256.134 / 270.9297 |
| Q20 | 0.3799 / 0.2074 / 33.8906 | 0.2969 / 0.1362 / 36.168 | 9.9701 / 26.5651 / 756.707 | 5.6585 / 17.84 / 270.9336 |

| Criteo | KSE V21 | KSE V24 | ClickHouse 25.8.33.6 | DuckDB 1.4.4 |
|---|---:|---:|---:|---:|
| Q01 | 0.7065 / 0.4289 / 29.707 | 0.68 / 0.4172 / 29.7891 | 222.6732 / 227.8097 / 903.082 | 1516.0808 / 5351.0628 / 165.0742 |
| Q02 | 4.0306 / 3.7963 / 29.8477 | 4.0291 / 3.8261 / 29.9922 | 7511.8531 / 27186.4455 / 943.6797 | 23146.1525 / 88265.7012 / 271.2305 |
| Q03 | 3.5704 / 3.345 / 29.9922 | 0.7439 / 0.5659 / 30.1328 | 13758.8517 / 52538.7889 / 981.0273 | 9444.895 / 37129.8022 / 276.2305 |
| Q04 | 2.0281 / 1.8358 / 29.9922 | 1.8374 / 1.662 / 30.1484 | 161.1678 / 334.338 / 983.7383 | 3977.6143 / 2963.6675 / 287.2969 |
| Q05 | 17706.3679 / 7949.4995 / 32.1914 | 17771.3675 / 7932.7355 / 32.4844 | 35494.006 / 41225.1188 / 997.2422 | 112399.9737 / 28802.4331 / 356.1406 |
| Q06 | 4.1259 / 3.8721 / 31.5156 | 1.7425 / 1.5024 / 31.668 | 33154.8806 / 119788.5571 / 985.375 | 321682.9242 / 186148.1477 / 750.4219 |
| Q07 | 13776.1023 / 11731.9104 / 32.0938 | 13789.706 / 12247.8897 / 32.2461 | 84648.0675 / 114352.955 / 1008.957 | 258417.0928 / 163642.6224 / 1020.1523 |
| Q08 | 3291.3702 / 2510.5392 / 34.5781 | 3332.3542 / 2534.5611 / 34.8633 | 6644.4832 / 15602.2381 / 1024.9688 | 302358.129 / 117067.1884 / 1351.3633 |
| Q09 | 3.3652 / 3.0878 / 33.582 | 2.2515 / 1.9782 / 33.6797 | 428590.0064 / 791643.5251 / 1187.4062 | 481358.3834 / 790444.4431 / 2389.1328 |
| Q10 | 13747.7571 / 27365.8682 / 37.1172 | 13712.5757 / 27398.6492 / 37.2227 | 67231.33 / 257079.0334 / 1225.3086 | 80929.2158 / 164558.8441 / 2801.7578 |
| Q11 | 2585.0784 / 2511.4853 / 37.1172 | 2573.7281 / 2515.8606 / 37.2266 | 36885.2331 / 113719.7164 / 1183.6953 | 184659.2763 / 202485.1163 / 2805.1055 |
| Q12 | 798.6384 / 793.06 / 37.1172 | 604.8431 / 600.4567 / 37.2266 | 15516.5108 / 52038.1078 / 4832.457 | 25028.626 / 58409.8531 / 7495.7422 |
| Q13 | 831.3276 / 825.4847 / 37.1172 | 306.7188 / 304.2788 / 37.2266 | 7424.5436 / 28957.172 / 4879.9453 | 12307.0148 / 39436.1381 / 7561.7188 |
| Q14 | 34236.4478 / 73119.6594 / 49.3711 | 34293.8233 / 73149.7966 / 49.4531 | 82284.3911 / 318177.2648 / 2861.6602 | 170952.6768 / 208500.7124 / 5193.1602 |
| Q15 | 135.6909 / 134.4634 / 49.3711 | 136.8148 / 135.4414 / 49.4531 | 55524.116 / 218953.2541 / 1284.8828 | 81455.5361 / 113156.1483 / 3634.5703 |
| Q16 | 3.3372 / 3.0485 / 49.3711 | 0.8378 / 0.6061 / 49.4531 | 8211.339 / 32214.0909 / 1243.2656 | 9889.8936 / 37625.9135 / 2620.8594 |
| Q17 | 69.9299 / 69.2564 / 49.3711 | 71.5831 / 70.8401 / 49.4531 | 9744.7503 / 38246.9382 / 1265.5039 | 20182.0381 / 48375.0298 / 2624.1484 |
| Q18 | 6.009 / 3.7265 / 49.3711 | 4.3556 / 2.508 / 49.457 | 4571.089 / 17410.8063 / 1251.3125 | 12756.8783 / 13265.7044 / 2648.1133 |
| Q19 | 12.1307 / 9.7951 / 49.3789 | 11.2672 / 9.3714 / 49.4648 | — | 13148.2748 / 5957.8846 / 2827.7383 |
| Q20 | 658.9359 / 649.8991 / 49.8398 | 662.8791 / 650.9361 / 49.9258 | 2504.3973 / 7302.3832 / 1235.7891 | 179521.3372 / 69296.1649 / 2825.6055 |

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
