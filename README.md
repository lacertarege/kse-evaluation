# Khipu Semantic Engine (KSE)

**Fred Moya · Khipu Systems** · [Español](#español) · [English](#english) · [LinkedIn](https://www.linkedin.com/in/fred-moya-espinoza/)

## Español

Desarrollé **KSE**, un motor de bases de datos columnar diseñado para ejecutar consultas analíticas sobre grandes volúmenes de datos con mayor rapidez y menor consumo de CPU y memoria.

KSE almacena los datos por columnas en archivos de formato propio (`.kpu`) y permite consultarlos con T-SQL. Puede funcionar junto a los sistemas existentes como motor analítico complementario (*sidecar*) para construir un *data warehouse* o un *data mart*.

**KSE V21 está activo en el entorno de pruebas.** En la evaluación interna, sus 62 consultas dieron los resultados esperados. Para 40 de ellas usé datos públicos descargados de Criteo y de la ciudad de Nueva York. KSE y el motor de referencia coincidieron en las 40.

**Tiempo de las 20 consultas de cada conjunto con la base abierta**

| Fuente de los datos | Registros | KSE V21 | Referencia |
|---|---:|---:|---:|
| [Criteo · anuncios mostrados](https://huggingface.co/datasets/criteo/CriteoClickLogs) | 4.373.472.329 | **1 min 28 s** | 35 min 5 s |
| [Ciudad de Nueva York · viajes en taxi amarillo](https://www.nyc.gov/site/tlc/about/tlc-trip-record-data.page) | 48.722.602 | **27,7 ms** | 2.232 ms |

Frente al mismo motor de referencia, KSE redujo **el tiempo de CPU en un 94,9 % y el pico de memoria en un 99,3 %** con Criteo. Con taxis, las reducciones fueron del **99,7 % y del 87,4 %**, respectivamente.

Estos tiempos excluyen la preparación y la apertura. KSE tardó **20 segundos en abrir la base de taxis**. En Criteo, KSE usó índices y cálculos previos que tardaron 9 minutos en reconstruirse. El motor de referencia ejecutó cada consulta una vez sobre archivos Parquet.

[Resultados y límites de V21](#kse-v21--62-consultas--62-queries) · [Prueba V8 de la ficha de LinkedIn](#measurements--mediciones) · [Evaluar KSE con tus datos y consultas](https://www.linkedin.com/in/fred-moya-espinoza/)

## English

I built **KSE**, a columnar database engine designed to run analytical queries on large datasets faster while using less CPU time and memory.

KSE stores data by column in its own `.kpu` file format and supports T-SQL queries. It can run alongside existing systems as an analytics *sidecar* for a data warehouse or data mart.

**KSE V21 is running in the test environment.** All 62 queries returned the expected results in our internal evaluation. For 40 of them I used public data downloaded from Criteo and the City of New York. KSE and the reference engine agreed on all 40.

**Time for 20 queries per dataset with the database open**

| Data source | Records | KSE V21 | Reference |
|---|---:|---:|---:|
| [Criteo · ad impressions](https://huggingface.co/datasets/criteo/CriteoClickLogs) | 4,373,472,329 | **1 min 28 s** | 35 min 5 s |
| [New York City · yellow taxi trips](https://www.nyc.gov/site/tlc/about/tlc-trip-record-data.page) | 48,722,602 | **27.7 ms** | 2,232 ms |

Compared with the same reference engine, KSE used **94.9% less CPU time and 99.3% less peak memory** on Criteo. On NYC taxi data, the reductions were **99.7% and 87.4%**, respectively.

These times exclude preparation and opening. KSE took **20 seconds to open the taxi database**. On Criteo, KSE used indexes and precomputed aggregates that took 9 minutes to rebuild. The reference engine ran each query once on Parquet files.

[V21 results and limitations](#kse-v21--62-consultas--62-queries) · [V8 test from the LinkedIn fact sheet](#measurements--mediciones) · [Evaluate KSE with your data and queries](https://www.linkedin.com/in/fred-moya-espinoza/)

---

## KSE V21 · 62 consultas / 62 queries

**ES** · Frente a V19, V21 respondió más rápido en 36 consultas y más lento en 26. En taxis, el tiempo total bajó de 36,02 a 27,73 ms y el pico de memoria subió de 33,82 a 33,90 MiB. Tras el despliegue verifiqué el ejecutable activo y repetí con éxito las 40 consultas de datos públicos y las 22 derivadas de TPC-H. Los tiempos son de la evaluación previa.

**EN** · V21 was faster than V19 on 36 queries and slower on 26. On NYC taxis, total query time fell from 36.02 to 27.73 ms and peak memory rose from 33.82 to 33.90 MiB. After deployment, I verified that the active executable matched the tested build and successfully reran the 40 public-data queries and the 22 queries derived from TPC-H. Timings come from the pre-deployment evaluation.

<details>
<summary>Método, motores de referencia y resultados por consulta / Method, reference engines and per-query results</summary>

**ES** · La tabla inicial compara V21 con DuckDB 1.4.4 en las 20 consultas de cada conjunto. En Criteo, la suma de las medianas de V21 fue 87,825 s frente a 2.105,165 s en la única ejecución de DuckDB. El tiempo de CPU fue de 127,333 frente a 2.476,421 s y el pico de memoria de 49,82 frente a 7.546,32 MiB. La tabla de tres motores excluye Q19 de Criteo porque ClickHouse no pudo ejecutarla.

**EN** · The opening table compares V21 with DuckDB 1.4.4 on all 20 queries per dataset. On Criteo, the sum of V21 query medians was 87.825 s versus 2,105.165 s for DuckDB’s single run. CPU time was 127.333 versus 2,476.421 s and peak memory was 49.82 versus 7,546.32 MiB. The three-engine table excludes Criteo Q19 because ClickHouse could not run it.

**ES** · En las consultas con salida equivalente, V21 registró menor tiempo, CPU y pico de memoria en 56 de 56 frente a ClickHouse y en 57 de 57 frente a DuckDB. En SF1, cuatro consultas de ambos motores difirieron en los decimales y una en el encabezado. Frente a V19, V21 redujo el tiempo de CPU en 38 consultas y el pico de memoria en 27.

**EN** · Among matching outputs, V21 used less elapsed time, CPU time and peak memory on 56 of 56 queries against ClickHouse and 57 of 57 against DuckDB. For both competitors, four SF1 queries differed in decimal results and one in column names. Compared with V19, V21 reduced CPU time on 38 queries and peak memory on 27.

**ES** · En las 33 consultas que antes empeoraron frente a V16, 21 recuperaron el tiempo de V16 o lo mejoraron. Solo 17 pérdidas se repitieron en V19 y V21 recuperó 10 de esas 17. La consulta Q11 de Criteo tardó 2,67 s en V19, 10,12 s en la candidata V20 y 2,56 s en V21. En Q20 de TPC-H, la mediana bajó de 44,47 ms en V19 a 31,81 ms en V21.

**EN** · Of the 33 queries that had slowed down relative to V16, 21 matched or beat V16. Only 17 slowdowns recurred on V19 and V21 recovered 10 of those 17. Criteo Q11 took 2.67 s on V19, 10.12 s on the V20 candidate and 2.56 s on V21. For TPC-H Q20, the median fell from 44.47 ms on V19 to 31.81 ms on V21.

**ES** · La tabla siguiente suma las medianas de tiempo y CPU por consulta y muestra el mayor pico de memoria residente entre las medianas por consulta. Solo incluye las consultas en las que los tres motores coincidieron con la referencia. La exactitud se calcula sobre el conjunto completo.

**EN** · The table below sums median elapsed and CPU times per query and reports the highest per-query median peak resident memory. Totals include only queries where all three engines matched the reference. Accuracy covers the full set.

| Data | Motor / Engine | Exactas / Exact | Comparadas / Compared | ms | CPU ms | RSS MiB |
|---|---|---:|---:|---:|---:|---:|
| SF1 | KSE V19 | 22/22 | 17 | 881.485 | 982.5213 | 260.8691 |
| SF1 | KSE V21 | 22/22 | 17 | 884.9043 | 1005.7625 | 264.9785 |
| SF1 | ClickHouse 25.8.33.6 | 17/22 | 17 | 8722.2627 | 32004.8493 | 4955.8555 |
| SF1 | DuckDB 1.4.4 | 17/22 | 17 | 1223.3965 | 3657.5674 | 393.5391 |
| NYC | KSE V19 | 20/20 | 20 | 36.0163 | 32.5258 | 33.8184 |
| NYC | KSE V21 | 20/20 | 20 | 27.7271 | 24.1446 | 33.8984 |
| NYC | ClickHouse 25.8.33.6 | 20/20 | 20 | 2524.5834 | 8884.7163 | 754.2891 |
| NYC | DuckDB 1.4.4 | 20/20 | 20 | 2232.1594 | 7785.6401 | 269.7031 |
| Criteo | KSE V19 | 20/20 | 19 | 88552.3684 | 130583.005 | 52.5547 |
| Criteo | KSE V21 | 20/20 | 19 | 87812.551 | 127322.8053 | 49.8164 |
| Criteo | ClickHouse 25.8.33.6 | 19/20 | 19 | 905312.0288 | 2239162.0774 | 4870.1602 |
| Criteo | DuckDB 1.4.4 | 20/20 | 19 | 2092131.4913 | 2470528.823 | 7546.3242 |

**Criteo sin Q09 / excluding Q09** · 18 SQL · KSE V19 88548.9985 ms · KSE V21 87808.7124 ms · ClickHouse 25.8.33.6 476250.2784 ms · DuckDB 1.4.4 1659219.5989 ms

**Apertura / Opening · KSE V21** · SF1 2637.3783 ms · NYC 20043.8798 ms · Criteo 173.3557 ms

**Reconstrucción de índices de Criteo / Criteo index rebuild** · 540.4 s · CPU 595.99 s · RSS 1302.207 MiB · KPU 109.32 GB

**ES** · Prueba interna en Oracle Linux 9.8, AMD EPYC 7J13, 32 GiB de RAM, procesos nativos con cuatro CPU lógicas en dos núcleos y límite de 12 GiB por proceso de prueba. SF1 y NYC usaron seis pasadas por versión de KSE y tres por rival, con tablas nativas en los otros motores. En Criteo se hicieron tres pasadas con KSE y una por rival, con MergeTree en ClickHouse y Parquet en DuckDB. Se rotó el orden de V16, V19 y V20 y luego se midió V21. También se alternaron V20 y V21 en SF1. Cada lote empezó después de abrir la base. Se usaron las sentencias originales de Criteo. ClickHouse rechazó Q19 con el código 48. KSE utilizó estructuras preparadas. La reconstrucción parte de columnas existentes. Los formatos, la apertura, la fragmentación y el número de pasadas limitan la comparación. Las consultas derivadas de TPC-H se validaron con resultados guardados de SQL Server. Prueba sin certificación del TPC.

**EN** · Internal test on Oracle Linux 9.8, AMD EPYC 7J13 and 32 GiB RAM, with native processes on four logical CPUs across two cores and a 12 GiB limit per test process. SF1 and NYC used six passes per KSE version and three per competitor using native tables. Criteo used three passes for KSE and one each for ClickHouse on MergeTree and DuckDB on Parquet. V16, V19 and V20 ran in rotating order, followed by V21. SF1 also alternated V20 and V21. Timing started after opening. ClickHouse rejected the original Criteo Q19 with error 48. KSE used prepared structures. Rebuild costs start from existing columns. Formats, opening costs, fragmentation and repetition counts limit comparability. The TPC-H-derived queries were checked against saved SQL Server results. This is an unofficial workload.

**ms / CPU ms / RSS MiB** · † Diferencia de resultado o encabezado / Output or header mismatch · — Error de ejecución / Execution error

| SF1 | KSE V19 | KSE V21 | ClickHouse 25.8.33.6 | DuckDB 1.4.4 |
|---|---:|---:|---:|---:|
| Q01 | 70.1119 / 128.6471 / 120.6836 | 70.7248 / 130.1174 / 120.5742 | 214.0014 / 817.4372 / 708.9609 † | 189.303 / 372.9407 / 124.0586 † |
| Q02 | 22.0666 / 21.4587 / 128.8418 | 22.8394 / 22.1273 / 128.6484 | 84.7041 / 239.2864 / 840.9805 | 34.7162 / 68.6266 / 173.5352 |
| Q03 | 70.2195 / 69.3798 / 150.7715 | 74.1575 / 73.2846 / 150.6367 | 195.1076 / 683.481 / 1151.5664 | 75.9501 / 164.889 / 187.1367 |
| Q04 | 38.2641 / 37.6058 / 165.0762 | 50.1383 / 49.3529 / 164.9512 | 124.9233 / 466.9968 / 1133.375 | 84.68 / 174.0328 / 210.832 |
| Q05 | 36.2097 / 35.6928 / 176.5254 | 41.5168 / 40.9327 / 176.4004 | 287.5236 / 1066.02 / 1489.1484 | 57.7081 / 166.8124 / 217.2617 |
| Q06 | 9.0072 / 8.7005 / 176.5254 | 8.8201 / 8.4925 / 176.4004 | 60.5746 / 223.2991 / 1479.5352 | 17.56 / 65.5429 / 215.6641 |
| Q07 | 33.8763 / 33.396 / 176.5879 | 31.292 / 30.819 / 176.4629 | 430.8348 / 1366.1906 / 1612.4648 | 50.8737 / 172.4315 / 225.1016 |
| Q08 | 45.5762 / 44.9849 / 176.5879 | 25.1934 / 24.7621 / 176.4629 | 569.6434 / 2172.765 / 1741.9492 † | 55.0382 / 153.7565 / 235.9688 † |
| Q09 | 129.2535 / 127.9888 / 183.5957 | 117.8187 / 116.6202 / 183.4707 | 833.5557 / 3169.6489 / 1948.5898 | 160.4297 / 558.9227 / 366.707 |
| Q10 | 82.2496 / 134.7801 / 235.3105 | 86.6382 / 149.131 / 234.7246 | 175.3044 / 649.1164 / 1908.6719 | 111.2986 / 295.6153 / 365.9219 |
| Q11 | 11.1122 / 10.3492 / 235.3105 | 11.2555 / 10.5007 / 234.7246 | 36.1839 / 106.341 / 1870.7734 | 18.0393 / 47.1852 / 363.0859 |
| Q12 | 32.8091 / 32.1807 / 235.3105 | 33.3347 / 32.6656 / 234.7246 | 95.542 / 348.3016 / 1818.3633 | 44.6705 / 160.7423 / 362.8281 |
| Q13 | 128.2853 / 195.898 / 259.873 | 145.1542 / 222.7534 / 261.3418 | 383.8189 / 1174.943 / 1793.2344 | 185.9774 / 622.2048 / 388.0195 |
| Q14 | 24.5977 / 24.1406 / 259.873 | 21.8402 / 21.4006 / 261.3418 | 54.3441 / 189.5679 / 1693.4258 † | 27.8867 / 84.9063 / 388.0195 † |
| Q15 | 20.6988 / 20.2745 / 259.873 | 20.5043 / 20.0597 / 261.3418 | 102.271 / 372.0509 / 1685.9219 | 27.5838 / 96.0144 / 388.082 |
| Q16 | 40.8794 / 31.1264 / 259.873 | 40.5369 / 30.791 / 261.3418 | 53.973 / 92.8075 / 1613.7148 | 56.323 / 125.9837 / 393.5391 |
| Q17 | 39.6996 / 36.6729 / 259.873 | 18.2649 / 15.5619 / 261.3418 | 189.884 / 703.7035 / 1472.832 † | 46.3488 / 162.9506 / 397.8398 † |
| Q18 | 26.5982 / 26.036 / 259.873 | 26.7967 / 26.2867 / 261.3418 | 129.4736 / 434.9162 / 1443.1055 † | 193.6039 / 743.849 / 413.875 † |
| Q19 | 27.7235 / 27.2565 / 260.8691 | 21.6421 / 21.1819 / 264.9785 | 172.5195 / 645.713 / 1362.9102 | 67.5733 / 205.5286 / 386.2305 |
| Q20 | 44.4678 / 43.7491 / 260.8691 | 31.8115 / 31.1731 / 263.334 | 60.466 / 186.868 / 1304.6484 | 44.6799 / 150.3601 / 383.2305 |
| Q21 | 127.3251 / 126.2175 / 260.8691 | 130.3157 / 129.1451 / 263.334 | 5556.1174 / 21001.2101 / 4952.6484 | 148.8574 / 495.3807 / 373.3164 |
| Q22 | 27.0372 / 26.4669 / 260.8691 | 17.1285 / 16.7317 / 263.334 | 68.843 / 212.575 / 4955.8555 | 36.4756 / 87.2944 / 339.4297 |

| NYC | KSE V19 | KSE V21 | ClickHouse 25.8.33.6 | DuckDB 1.4.4 |
|---|---:|---:|---:|---:|
| Q01 | 0.608 / 0.3714 / 32.5977 | 0.6518 / 0.4057 / 32.709 | 1.7447 / 1.9978 / 693.8281 | 3.4213 / 4.0728 / 43.6133 |
| Q02 | 0.4306 / 0.2817 / 32.5977 | 0.4228 / 0.2649 / 32.709 | 337.8428 / 666.4498 / 704.7461 | 306.275 / 410.7166 / 216.2656 |
| Q03 | 0.5106 / 0.3419 / 32.5977 | 0.4982 / 0.3494 / 32.7109 | 118.9684 / 453.6363 / 708.3789 | 89.7425 / 349.5571 / 217.0703 |
| Q04 | 1.1823 / 1.0443 / 32.5977 | 1.1926 / 1.0406 / 32.7109 | 53.2721 / 189.6997 / 714.4492 | 235.9664 / 804.6937 / 262.9141 |
| Q05 | 0.3742 / 0.2244 / 32.5977 | 0.3665 / 0.2126 / 32.7109 | 67.8958 / 250.5534 / 725.668 | 20.8379 / 79.7256 / 263.4102 |
| Q06 | 0.9963 / 0.8555 / 32.5977 | 1.0257 / 0.8816 / 32.7109 | 110.7067 / 428.0492 / 726.8555 | 49.4546 / 192.9149 / 263.5625 |
| Q07 | 0.308 / 0.1693 / 32.5977 | 0.27 / 0.122 / 32.7109 | 149.1939 / 558.0519 / 728.1836 | 12.1032 / 45.0466 / 264.1953 |
| Q08 | 8.3041 / 8.0919 / 32.5977 | 8.3012 / 8.0809 / 32.7109 | 94.8362 / 249.8398 / 742.0508 | 203.9032 / 795.9449 / 264.2969 |
| Q09 | 3.9982 / 3.8109 / 32.5977 | 0.9701 / 0.8018 / 32.7109 | 6.8919 / 15.2874 / 742.1797 | 5.6233 / 19.6394 / 264.0352 |
| Q10 | 0.8456 / 0.6948 / 32.6602 | 0.8195 / 0.664 / 32.7109 | 160.4993 / 598.0772 / 744.8398 | 231.4735 / 905.0599 / 265.3672 |
| Q11 | 0.4011 / 0.2475 / 32.6602 | 0.3909 / 0.2391 / 32.7109 | 172.9531 / 671.5854 / 744.2383 | 163.3973 / 641.6205 / 265.5 |
| Q12 | 0.4031 / 0.2595 / 32.6602 | 0.4062 / 0.2512 / 32.7109 | 163.3766 / 633.3318 / 744.1445 | 128.2176 / 503.3629 / 265.5547 |
| Q13 | 1.4878 / 1.33 / 32.6602 | 1.5137 / 1.3443 / 32.7109 | 179.4198 / 693.8291 / 745.6523 | 143.2466 / 557.6263 / 265.5977 |
| Q14 | 0.425 / 0.2722 / 32.6602 | 0.4229 / 0.2701 / 32.7109 | 301.8937 / 1179.6781 / 750.3945 | 119.5223 / 465.9887 / 265.625 |
| Q15 | 0.7675 / 0.493 / 32.6602 | 0.764 / 0.4987 / 32.7109 | 233.0696 / 906.4129 / 753.8125 | 151.6455 / 592.7819 / 265.6797 |
| Q16 | 8.0905 / 7.8386 / 33.8184 | 4.9742 / 4.73 / 33.8984 | 15.2251 / 48.2536 / 754.2891 | 94.7085 / 352.8568 / 269.2031 |
| Q17 | 1.5094 / 1.3429 / 33.8184 | 1.5563 / 1.3667 / 33.8984 | 173.371 / 659.6069 / 751.7305 | 142.4148 / 560.0682 / 269.2852 |
| Q18 | 1.0424 / 0.8921 / 33.8184 | 0.8581 / 0.6901 / 33.8984 | 156.9325 / 605.1396 / 752.7148 | 59.4502 / 231.9171 / 269.3516 |
| Q19 | 3.98 / 3.7608 / 33.8184 | 1.9543 / 1.7294 / 33.8984 | 14.7937 / 46.5307 / 751.8828 | 65.2537 / 254.0632 / 269.7031 |
| Q20 | 0.3518 / 0.203 / 33.8184 | 0.3679 / 0.2015 / 33.8984 | 11.6966 / 28.7057 / 751.3047 | 5.5019 / 17.983 / 267.4062 |

| Criteo | KSE V19 | KSE V21 | ClickHouse 25.8.33.6 | DuckDB 1.4.4 |
|---|---:|---:|---:|---:|
| Q01 | 1.4451 / 1.2176 / 29.7891 | 0.6934 / 0.4215 / 29.6875 | 248.0192 / 255.5477 / 809.6797 | 1522.4059 / 5347.8502 / 163.5312 |
| Q02 | 3.9151 / 3.7195 / 29.8672 | 3.9404 / 3.7378 / 29.8281 | 7717.0578 / 27773.0635 / 855.2188 | 23134.0437 / 89015.8417 / 269.9336 |
| Q03 | 3.2215 / 3.0288 / 30.0117 | 3.4917 / 3.2552 / 29.9727 | 13781.036 / 52548.3847 / 893.8242 | 9519.4925 / 37423.1866 / 276.8281 |
| Q04 | 1.7417 / 1.555 / 30.0117 | 1.9086 / 1.7042 / 29.9727 | 175.8268 / 367.5855 / 887.3086 | 3480.5037 / 3001.7653 / 287.625 |
| Q05 | 17757.3155 / 7945.5887 / 32.3164 | 17719.4064 / 7930.3762 / 32.2344 | 35385.2233 / 40083.8804 / 897.0586 | 90558.2576 / 28751.3826 / 353.3164 |
| Q06 | 3.9502 / 3.7094 / 31.5234 | 4.3166 / 3.9893 / 31.4688 | 33226.2884 / 119642.8322 / 919.6914 | 282479.82 / 192261.3976 / 750.8945 |
| Q07 | 13781.1311 / 11836.5698 / 32.0977 | 13780.5886 / 11723.0584 / 32.0469 | 84820.144 / 113233.3267 / 951.5469 | 219071.8278 / 178525.0509 / 1018.8281 |
| Q08 | 3421.4188 / 2564.8874 / 35.5117 | 3280.2053 / 2503.014 / 34.4727 | 6899.1581 / 15886.3814 / 960.9922 | 307495.2805 / 122592.4404 / 1350.8008 |
| Q09 | 3.3699 / 3.0585 / 35.5117 | 3.8385 / 3.5276 / 33.5352 | 429061.7504 / 777509.4658 / 1028.5195 | 432911.8924 / 846633.3349 / 2384.9258 |
| Q10 | 13616.4086 / 29073.6216 / 41.293 | 13821.4653 / 27369.7004 / 37.0703 | 67601.6479 / 257772.8761 / 1094.2812 | 75863.554 / 169636.708 / 2795.7812 |
| Q11 | 2668.3504 / 2597.0938 / 41.293 | 2561.9191 / 2504.748 / 37.0703 | 37947.4369 / 111508.8628 / 1069.9961 | 167806.4339 / 211139.8729 / 2802.4023 |
| Q12 | 811.6473 / 805.4143 / 41.293 | 800.7501 / 794.591 / 37.0703 | 15916.8893 / 54232.5848 / 4821.4961 | 21980.6818 / 62026.544 / 7478.3867 |
| Q13 | 859.0896 / 852.4498 / 41.293 | 832.4431 / 826.3471 / 37.0703 | 8072.9508 / 31424.8382 / 4870.1602 | 10793.5597 / 41251.5416 / 7546.3242 |
| Q14 | 34736.5008 / 74024.0732 / 52.5547 | 34128.6783 / 72801.3035 / 49.3477 | 83366.6667 / 321868.9871 / 2697.8828 | 163325.4848 / 203864.7089 / 4921.2305 |
| Q15 | 136.3966 / 135.179 / 49.0586 | 135.7684 / 134.497 / 49.3477 | 55876.4444 / 219519.2632 / 1147.5547 | 83422.8855 / 111778.4728 / 3856.2422 |
| Q16 | 3.4124 / 3.145 / 49.0586 | 3.3632 / 3.112 / 49.3477 | 8247.0673 / 32333.1662 / 1139.5898 | 9900.321 / 37905.3647 / 2841.1055 |
| Q17 | 71.7611 / 70.9991 / 49.0586 | 70.7526 / 70.0435 / 49.3477 | 9800.2185 / 38402.6114 / 1142.5586 | 28043.1953 / 47491.911 / 2842.6328 |
| Q18 | 6.2502 / 4.2955 / 49.0586 | 6.2919 / 4.3698 / 49.3477 | 4621.6259 / 17525.5686 / 1129.6875 | 12802.2389 / 13676.4055 / 2865.2188 |
| Q19 | 11.6238 / 9.6737 / 49.0586 | 11.9608 / 9.9971 / 49.3555 | — | 13033.3887 / 5892.5835 / 3042.9648 |
| Q20 | 665.0425 / 653.399 / 51.5469 | 652.7296 / 641.0086 / 49.8164 | 2546.5773 / 7272.8512 / 1138.5664 | 148019.612 / 68205.0432 / 3034.3906 |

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
