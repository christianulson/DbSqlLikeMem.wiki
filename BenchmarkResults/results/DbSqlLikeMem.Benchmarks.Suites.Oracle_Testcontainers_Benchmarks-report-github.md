```

BenchmarkDotNet v0.15.8, Windows 11 (10.0.26200.8037/25H2/2025Update/HudsonValley2)
Intel Core Ultra 9 285H 2.90GHz, 1 CPU, 16 logical and 16 physical cores
.NET SDK 10.0.201
  [Host] : .NET 8.0.25 (8.0.25, 8.0.2526.11203), X64 RyuJIT x86-64-v3

Job=InProcess-PreProvisioned  Toolchain=InProcessNoEmitToolchain  IterationCount=3  
LaunchCount=1  RunStrategy=Throughput  WarmupCount=1  

```
| Method                            | Mean [μs]         | Error [μs]         | StdDev [μs]       | Gen0      | Gen1      | Allocated [B] |
|---------------------------------- |------------------:|-------------------:|------------------:|----------:|----------:|--------------:|
| CteSimple                         |   187,357.3111 μs |    110,169.9693 μs |     6,038.7878 μs |         - |         - |     1421581 B |
| WindowRowNumber                   |   192,433.1000 μs |     50,803.2570 μs |     2,784.6980 μs |         - |         - |     1423629 B |
| WindowLag                         |   194,357.4222 μs |     66,457.2656 μs |     3,642.7470 μs |         - |         - |     1423640 B |
| SelectExistsPredicate             |   298,959.5833 μs |    192,380.0143 μs |    10,544.9978 μs |         - |         - |     1428960 B |
| SelectCorrelatedCount             |   318,111.9500 μs |    185,138.8982 μs |    10,148.0878 μs |         - |         - |     1428984 B |
| GroupByHaving                     |   355,709.2000 μs |    412,872.1728 μs |    22,630.9171 μs |         - |         - |     1431120 B |
| UnionAllProjection                |   191,344.5444 μs |    226,357.2199 μs |    12,407.4031 μs |         - |         - |     1422672 B |
| DistinctProjection                |   175,778.6222 μs |    198,334.4568 μs |    10,871.3809 μs |         - |         - |     1423440 B |
| MultiJoinAggregate                |   290,342.9667 μs |    155,540.6768 μs |     8,525.7094 μs |         - |         - |     1429160 B |
| SelectScalarSubquery              |   311,700.1333 μs |    631,813.5153 μs |    34,631.8309 μs |         - |         - |     1428784 B |
| SelectInSubquery                  |   311,670.0500 μs |    367,012.1265 μs |    20,117.1732 μs |         - |         - |     1428836 B |
| CrossApplyProjection              |   291,722.6000 μs |    253,697.8997 μs |    13,906.0380 μs |         - |         - |     1429164 B |
| OuterApplyProjection              |   313,022.4833 μs |    566,012.7609 μs |    31,025.0695 μs |         - |         - |     1429016 B |
| ParseSimpleSelect                 |         0.2416 μs |          0.3270 μs |         0.0179 μs |    0.0286 |         - |         360 B |
| ParseComplexJoin                  |         0.8628 μs |          0.8042 μs |         0.0441 μs |    0.1736 |         - |        2184 B |
| ParseInsertReturning              |         0.5067 μs |          0.3960 μs |         0.0217 μs |    0.0825 |         - |        1040 B |
| ParseOnConflictDoUpdate           |         0.6347 μs |          0.4552 μs |         0.0250 μs |    0.1287 |         - |        1616 B |
| ParseAutoDialectTopLimitFetch     |         0.4023 μs |          0.4439 μs |         0.0243 μs |    0.0515 |         - |         648 B |
| PivotCount                        |   178,328.7222 μs |     16,718.0125 μs |       916.3707 μs |         - |         - |     1423600 B |
| ReturningInsert                   |   158,523.7222 μs |     47,090.5802 μs |     2,581.1936 μs |         - |         - |     1421453 B |
| ReturningUpdate                   |   205,572.0222 μs |    197,201.4943 μs |    10,809.2794 μs |         - |         - |     1422448 B |
| MergeBasic                        |   235,452.5833 μs |    456,055.7779 μs |    24,997.9562 μs |         - |         - |     1424936 B |
| PartitionPruningSelect            |   344,319.8667 μs |    663,767.2438 μs |    36,383.3226 μs |         - |         - |     1441700 B |
| InsertBatch10                     |   230,697.4111 μs |    257,234.3707 μs |    14,099.8839 μs |         - |         - |     1430520 B |
| BatchInsert10                     |   178,112.2778 μs |     52,830.5575 μs |     2,895.8211 μs |         - |         - |     1424312 B |
| BatchInsert100                    |   224,008.8667 μs |    362,143.4001 μs |    19,850.3018 μs |         - |         - |     1448579 B |
| BatchMixedReadWrite               |   210,743.0111 μs |    184,158.8779 μs |    10,094.3696 μs |         - |         - |     1423877 B |
| BatchScalar                       |   248,915.9778 μs |     56,052.8928 μs |     3,072.4482 μs |         - |         - |     1557885 B |
| BatchNonQuery                     |   204,407.6889 μs |    258,797.4030 μs |    14,185.5590 μs |         - |         - |     1424421 B |
| BatchReaderMultiResult            |   223,482.6778 μs |    264,914.0692 μs |    14,520.8341 μs |         - |         - |     1557421 B |
| BatchTransactionControl           |   193,232.3000 μs |    337,027.9938 μs |    18,473.6417 μs |         - |         - |     1287160 B |
| ParseMultiStatementBatch          |         0.8501 μs |          1.4908 μs |         0.0817 μs |    0.1974 |         - |        2488 B |
| RowCountInBatch                   |   206,014.5444 μs |    169,736.3383 μs |     9,303.8215 μs |         - |         - |     1422544 B |
| ConnectionOpen                    |    53,401.6704 μs |     42,249.0409 μs |     2,315.8125 μs |         - |         - |     1281908 B |
| CreateSchema                      |   146,941.8917 μs |    168,720.1639 μs |     9,248.1215 μs |         - |         - |     1285582 B |
| InsertSingle                      |   180,915.3000 μs |     72,053.8442 μs |     3,949.5144 μs |         - |         - |     1421488 B |
| InsertBatch100                    |   733,907.5667 μs |    302,095.4855 μs |    16,558.8730 μs |         - |         - |     1525928 B |
| InsertBatch100Parallel            | 9,107,818.5000 μs | 76,954,732.3493 μs | 4,218,148.5692 μs | 5000.0000 | 2000.0000 |   125605984 B |
| SelectByPk                        |   201,139.9000 μs |    167,074.1486 μs |     9,157.8979 μs |         - |         - |     1223920 B |
| SelectJoin                        |   285,853.9000 μs |    230,945.9508 μs |    12,658.9269 μs |         - |         - |     1228312 B |
| UpdateByPk                        |   206,528.3000 μs |    392,278.7475 μs |    21,502.1219 μs |         - |         - |     1422528 B |
| DeleteByPk                        |   235,037.9000 μs |    269,265.4559 μs |    14,759.3483 μs |         - |         - |     1423117 B |
| RowCountAfterInsert               |   203,220.0000 μs |    586,105.6121 μs |    32,126.4265 μs |         - |         - |     1285648 B |
| RowCountAfterUpdate               |   194,954.3889 μs |     69,059.8907 μs |     3,785.4057 μs |         - |         - |     1286592 B |
| RowCountAfterSelect               |   192,131.7000 μs |    134,753.5385 μs |     7,386.2962 μs |         - |         - |     1422784 B |
| ExecutionPlan                     |   196,331.4111 μs |    256,669.3627 μs |    14,068.9139 μs |         - |         - |     1421421 B |
| ExecutionPlanSelect               |   228,531.9444 μs |    352,057.2440 μs |    19,297.4456 μs |         - |         - |     1421568 B |
| ExecutionPlanJoin                 |   312,170.7000 μs |    403,039.9543 μs |    22,091.9800 μs |         - |         - |     1427176 B |
| ExecutionPlanDml                  |   175,305.6222 μs |     79,608.5769 μs |     4,363.6147 μs |         - |         - |     1285723 B |
| DebugTraceSelect                  |   186,773.2889 μs |     67,600.3505 μs |     3,705.4033 μs |         - |         - |     1421648 B |
| DebugTraceBatch                   |   200,509.7333 μs |    190,426.8345 μs |    10,437.9374 μs |         - |         - |     1287075 B |
| DebugTraceJson                    |         0.5344 μs |          0.2145 μs |         0.0118 μs |    0.0372 |         - |         471 B |
| LastExecutionPlansHistory         |   178,663.9000 μs |    411,441.2054 μs |    22,552.4809 μs |         - |         - |     1556368 B |
| Upsert                            |   213,528.0556 μs |    256,559.6129 μs |    14,062.8982 μs |         - |         - |     1424304 B |
| StringAggregate                   |   192,252.2889 μs |    160,382.2610 μs |     8,791.0929 μs |         - |         - |     1423981 B |
| DateScalar                        |    56,818.3600 μs |     11,712.9685 μs |       642.0273 μs |  100.0000 |         - |     1418238 B |
| StringAggregateOrdered            |   193,627.5222 μs |    138,452.6659 μs |     7,589.0578 μs |         - |         - |     1424096 B |
| StringAggregateDistinct           |   211,612.2556 μs |    275,593.2788 μs |    15,106.1976 μs |         - |         - |     1424184 B |
| StringAggregateCustomSeparator    |   193,230.9667 μs |    120,839.5525 μs |     6,623.6237 μs |         - |         - |     1422992 B |
| StringAggregateLargeGroup         |   467,309.0333 μs |    135,108.2400 μs |     7,405.7386 μs |         - |         - |     1476080 B |
| ParseStringAggregateWithinGroup   |         0.5289 μs |          0.1930 μs |         0.0106 μs |    0.0906 |         - |        1144 B |
| SequenceNextValue                 |    88,391.9333 μs |     28,154.1515 μs |     1,543.2241 μs |         - |         - |     1419615 B |
| JsonScalarRead                    |    55,976.9778 μs |      7,728.2029 μs |       423.6089 μs |         - |         - |     1418501 B |
| JsonPathRead                      |    57,508.6222 μs |     43,039.7640 μs |     2,359.1547 μs |         - |         - |     1418626 B |
| ParseJsonExtract                  |         0.3935 μs |          0.3624 μs |         0.0199 μs |    0.0634 |         - |         800 B |
| JsonInsertCast                    |    57,280.8074 μs |      5,793.4801 μs |       317.5602 μs |         - |         - |     1418281 B |
| TempTableCreateAndUse             |   177,419.0000 μs |    114,942.8233 μs |     6,300.4040 μs |         - |         - |     1421272 B |
| TempTableCrossConnectionIsolation |   255,529.6333 μs |    322,861.3056 μs |    17,697.1177 μs |         - |         - |     2702981 B |
| ResetVolatileData                 |    59,494.8556 μs |     20,259.9119 μs |     1,110.5141 μs |         - |         - |     1281680 B |
| ResetAllVolatileData              |    57,244.7467 μs |     14,936.9735 μs |       818.7459 μs |  100.0000 |         - |     1281680 B |
| ConnectionReopenAfterClose        |   137,647.6750 μs |    134,373.8045 μs |     7,365.4817 μs |         - |         - |     2561024 B |
| FluentSchemaBuild                 |         0.0453 μs |          0.0561 μs |         0.0031 μs |    0.0172 |         - |         216 B |
| FluentSeed100                     |         5.2119 μs |          2.9553 μs |         0.1620 μs |    0.6332 |    0.0153 |        8040 B |
| FluentSeed1000                    |        59.7334 μs |        329.7969 μs |        18.0773 μs |    6.3477 |    1.1597 |       80040 B |
| FluentScenarioCompose             |         1.2843 μs |          1.8351 μs |         0.1006 μs |    0.1049 |         - |        1320 B |
| SchemaSnapshotExport              |    56,036.0567 μs |     19,242.5380 μs |     1,054.7484 μs |  100.0000 |         - |     1281813 B |
| SchemaSnapshotToJson              |    59,599.1417 μs |     81,428.7603 μs |     4,463.3851 μs |         - |         - |     1284029 B |
| SchemaSnapshotLoadJson            |         1.1812 μs |          0.3882 μs |         0.0213 μs |    0.0305 |         - |         400 B |
| SchemaSnapshotApply               |    57,859.9633 μs |     91,798.7558 μs |     5,031.7996 μs |  100.0000 |         - |     1287149 B |
| SchemaSnapshotRoundTrip           |    55,720.3407 μs |     11,451.4637 μs |       627.6934 μs |         - |         - |     1284117 B |
| SchemaSnapshotCompare             |    56,137.9417 μs |     38,860.5571 μs |     2,130.0783 μs |         - |         - |     1284218 B |
| TemporalCurrentTimestamp          |    56,539.8067 μs |     14,963.5976 μs |       820.2053 μs |         - |         - |     1417897 B |
| TemporalDateAdd                   |    60,952.4333 μs |     51,028.2958 μs |     2,797.0331 μs |         - |         - |     1418382 B |
| TemporalNowWhere                  |   191,198.8667 μs |     45,614.8748 μs |     2,500.3052 μs |         - |         - |     1421355 B |
| TemporalNowOrderBy                |   200,618.7778 μs |    127,479.0104 μs |     6,987.5547 μs |         - |         - |     1422461 B |
| TransactionCommit                 |   192,364.6444 μs |    145,698.5585 μs |     7,986.2297 μs |         - |         - |     1421480 B |
| TransactionRollback               |   247,615.2667 μs |     35,213.0696 μs |     1,930.1472 μs |         - |         - |     1421659 B |
| SavepointCreate                   |    67,524.3815 μs |    172,822.4309 μs |     9,472.9806 μs |         - |         - |     1283075 B |
| RollbackToSavepoint               |   217,389.2000 μs |    167,770.2460 μs |     9,196.0533 μs |         - |         - |     1423603 B |
| ReleaseSavepoint                  |    80,330.6083 μs |     23,065.4059 μs |     1,264.2927 μs |         - |         - |     1424826 B |
| NestedSavepointFlow               |   208,292.0667 μs |    326,887.6418 μs |    17,917.8148 μs |         - |         - |     1443832 B |
| TempTableRollback                 |   213,373.5222 μs |    213,213.3271 μs |    11,686.9420 μs |         - |         - |     1287411 B |
