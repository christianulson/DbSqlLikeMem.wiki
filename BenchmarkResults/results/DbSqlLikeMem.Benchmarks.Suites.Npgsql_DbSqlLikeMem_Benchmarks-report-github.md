```

BenchmarkDotNet v0.15.8, Windows 11 (10.0.26200.8037/25H2/2025Update/HudsonValley2)
Intel Core Ultra 9 285H 2.90GHz, 1 CPU, 16 logical and 16 physical cores
.NET SDK 10.0.200
  [Host] : .NET 8.0.25 (8.0.25, 8.0.2526.11203), X64 RyuJIT x86-64-v3

Job=InProcess-PreProvisioned  Toolchain=InProcessNoEmitToolchain  IterationCount=3  
LaunchCount=1  RunStrategy=Throughput  WarmupCount=1  

```
| Method                            | Mean [μs]     | Error [μs]    | StdDev [μs] | Gen0     | Gen1     | Gen2   | Allocated [B] |
|---------------------------------- |--------------:|--------------:|------------:|---------:|---------:|-------:|--------------:|
| CteSimple                         |    85.4168 μs |    56.3617 μs |   3.0894 μs |   8.4229 |   4.1504 |      - |      106444 B |
| WindowRowNumber                   |   127.8227 μs |    24.5936 μs |   1.3481 μs |  12.6953 |   6.3477 |      - |      160126 B |
| WindowLag                         |   126.8948 μs |    73.0956 μs |   4.0066 μs |  12.6953 |   6.3477 |      - |      160022 B |
| ParseSimpleSelect                 |     0.1617 μs |     0.0276 μs |   0.0015 μs |   0.0286 |        - |      - |         360 B |
| ParseComplexJoin                  |     0.5347 μs |     0.3128 μs |   0.0171 μs |   0.1736 |        - |      - |        2184 B |
| ParseInsertReturning              |     0.2733 μs |     0.2031 μs |   0.0111 μs |   0.0825 |        - |      - |        1040 B |
| ParseOnConflictDoUpdate           |     0.4089 μs |     0.1200 μs |   0.0066 μs |   0.1287 |        - |      - |        1616 B |
| ParseAutoDialectTopLimitFetch     |     0.2759 μs |     0.0507 μs |   0.0028 μs |   0.0515 |        - |      - |         648 B |
| PivotCount                        |   114.0228 μs |    46.7363 μs |   2.5618 μs |  11.9629 |   5.6152 |      - |      150302 B |
| ReturningInsert                   |    46.1564 μs |   120.6865 μs |   6.6152 μs |   6.5918 |   2.1973 |      - |       83915 B |
| ReturningUpdate                   |    93.0595 μs |    24.2268 μs |   1.3280 μs |   8.7891 |   4.3945 |      - |      110316 B |
| MergeBasic                        |    77.6271 μs |    42.7845 μs |   2.3452 μs |   8.1787 |   4.0283 |      - |      103428 B |
| PartitionPruningSelect            |   376.1258 μs |   216.3404 μs |  11.8583 μs |  40.0391 |  20.0195 |      - |      507643 B |
| InsertBatch10                     |   200.2309 μs |   112.4146 μs |   6.1618 μs |  21.7285 |  10.7422 |      - |      275330 B |
| BatchInsert10                     |   137.9661 μs |   105.5447 μs |   5.7853 μs |  12.2070 |   1.7090 |      - |      179222 B |
| BatchInsert100                    |   993.7013 μs |   982.2322 μs |  53.8395 μs |  78.1250 |   5.8594 | 2.9297 |     1236560 B |
| BatchMixedReadWrite               |   113.5747 μs |    27.6279 μs |   1.5144 μs |  10.6201 |   5.2490 |      - |      133589 B |
| BatchScalar                       |   105.6092 μs |    42.4639 μs |   2.3276 μs |  10.9863 |   5.3711 |      - |      138045 B |
| BatchNonQuery                     |   158.6441 μs |    41.7249 μs |   2.2871 μs |  13.9160 |   6.8359 |      - |      175277 B |
| BatchReaderMultiResult            |   103.3090 μs |    79.5336 μs |   4.3595 μs |  10.7422 |   5.2490 |      - |      136019 B |
| BatchTransactionControl           |    42.5099 μs |    24.0915 μs |   1.3205 μs |   5.0659 |   2.5024 |      - |       63736 B |
| ParseMultiStatementBatch          |     0.5511 μs |     0.6651 μs |   0.0365 μs |   0.1974 |        - |      - |        2488 B |
| RowCountInBatch                   |    85.1309 μs |   114.9496 μs |   6.3008 μs |   8.3008 |   4.1504 |      - |      104684 B |
| RowCountAfterInsert               |    28.5140 μs |    21.3090 μs |   1.1680 μs |   3.4485 |   1.7090 |      - |       43290 B |
| RowCountAfterUpdate               |    65.3377 μs |    28.1019 μs |   1.5404 μs |   6.3477 |   3.1738 |      - |       80094 B |
| RowCountAfterSelect               |    61.3955 μs |    54.8548 μs |   3.0068 μs |   7.0801 |   3.5400 |      - |       89397 B |
| ConnectionOpen                    |     2.4802 μs |     2.1945 μs |   0.1203 μs |   1.1635 |   0.0496 |      - |       14600 B |
| CreateSchema                      |    18.5141 μs |     7.0163 μs |   0.3846 μs |   2.6245 |   0.1221 |      - |       33263 B |
| InsertSingle                      |    65.6271 μs |    14.2372 μs |   0.7804 μs |   6.5918 |   2.1973 |      - |       83915 B |
| InsertBatch100                    | 1,721.0985 μs |   460.7677 μs |  25.2562 μs | 183.5938 |  91.7969 |      - |     2327257 B |
| InsertBatch100Parallel            | 2,194.2107 μs |   706.3876 μs |  38.7195 μs | 304.6875 | 152.3438 |      - |     3824491 B |
| SelectByPk                        |    52.1797 μs |    21.5386 μs |   1.1806 μs |   5.7983 |   2.8687 |      - |       73502 B |
| SelectJoin                        |   144.3853 μs |    48.0286 μs |   2.6326 μs |  13.6719 |   6.8359 |      - |      173676 B |
| UpdateByPk                        |    94.8635 μs |    30.3943 μs |   1.6660 μs |   8.7891 |   4.3945 |      - |      110307 B |
| DeleteByPk                        |   118.1654 μs |    33.8148 μs |   1.8535 μs |  10.7422 |   5.3711 |      - |      136131 B |
| ExecutionPlan                     |    53.1154 μs |    11.5777 μs |   0.6346 μs |   5.8594 |   2.8687 |      - |       73510 B |
| ExecutionPlanSelect               |    52.9895 μs |     6.0997 μs |   0.3343 μs |   5.8594 |   2.8687 |      - |       73515 B |
| ExecutionPlanJoin                 |   114.2573 μs |    54.3285 μs |   2.9779 μs |  10.6201 |   5.2490 |      - |      134290 B |
| ExecutionPlanDml                  |    26.4720 μs |    70.5300 μs |   3.8660 μs |   3.4485 |   1.7090 |      - |       43301 B |
| DebugTraceSelect                  |    52.1867 μs |    14.4844 μs |   0.7939 μs |   5.8594 |   2.8687 |      - |       73625 B |
| DebugTraceBatch                   |    40.9489 μs |    13.2074 μs |   0.7239 μs |   5.0049 |   2.5024 |      - |       63516 B |
| DebugTraceJson                    |     0.3819 μs |     0.1369 μs |   0.0075 μs |   0.0386 |        - |      - |         488 B |
| LastExecutionPlansHistory         |    86.4469 μs |     2.0882 μs |   0.1145 μs |   9.0332 |   0.1221 |      - |      114035 B |
| StringAggregateOrdered            |   115.5307 μs |     3.8796 μs |   0.2127 μs |  11.4746 |   5.7373 |      - |      144524 B |
| StringAggregateDistinct           |   127.4434 μs |    30.5588 μs |   1.6750 μs |  12.6953 |   6.3477 |      - |      161438 B |
| StringAggregateCustomSeparator    |    96.9207 μs |    34.6776 μs |   1.9008 μs |   9.6436 |   4.7607 |      - |      121144 B |
| StringAggregateLargeGroup         |   835.6279 μs | 1,549.0910 μs |  84.9109 μs |  95.7031 |  47.8516 |      - |     1206046 B |
| ParseStringAggregateWithinGroup   |     0.3069 μs |     0.3551 μs |   0.0195 μs |   0.0911 |        - |      - |        1144 B |
| Upsert                            |    76.7479 μs |    21.9521 μs |   1.2033 μs |   8.1787 |   4.0283 |      - |      103423 B |
| SequenceNextValue                 |    35.1485 μs |    26.3512 μs |   1.4444 μs |   4.9438 |   0.2441 |      - |       62737 B |
| StringAggregate                   |   108.0284 μs |    48.5086 μs |   2.6589 μs |  10.7422 |   5.3711 |      - |      135363 B |
| DateScalar                        |    17.9272 μs |     6.3824 μs |   0.3498 μs |   3.2043 |   0.1831 |      - |       40250 B |
| JsonScalarRead                    |    52.0122 μs |     9.5720 μs |   0.5247 μs |  10.3149 |   0.6714 |      - |      129965 B |
| JsonPathRead                      |    82.6050 μs |    67.1272 μs |   3.6795 μs |  19.2871 |   1.2207 |      - |      243169 B |
| ParseJsonExtract                  |     0.2124 μs |     0.0580 μs |   0.0032 μs |   0.0637 |        - |      - |         800 B |
| JsonInsertCast                    |    52.3323 μs |    40.2787 μs |   2.2078 μs |  10.3760 |   0.6714 |      - |      130557 B |
| TempTableCreateAndUse             |    51.0948 μs |    18.2934 μs |   1.0027 μs |   5.9204 |   2.8076 |      - |       74331 B |
| TempTableCrossConnectionIsolation |    21.7461 μs |     4.9393 μs |   0.2707 μs |   3.8757 |   1.9226 |      - |       48976 B |
| ResetVolatileData                 |     2.8385 μs |     2.3163 μs |   0.1270 μs |   1.1635 |   0.0458 |      - |       14600 B |
| ResetAllVolatileData              |     2.5796 μs |     0.8867 μs |   0.0486 μs |   1.1635 |   0.0496 |      - |       14624 B |
| ConnectionReopenAfterClose        |     2.5779 μs |     2.1949 μs |   0.1203 μs |   1.1635 |   0.0496 |      - |       14624 B |
| FluentSchemaBuild                 |     0.0278 μs |     0.0500 μs |   0.0027 μs |   0.0172 |        - |      - |         216 B |
| FluentSeed100                     |     3.2644 μs |     2.0789 μs |   0.1140 μs |   0.6371 |   0.0153 |      - |        8040 B |
| FluentSeed1000                    |    32.9597 μs |    16.9990 μs |   0.9318 μs |   6.3477 |   1.1597 |      - |       80040 B |
| FluentScenarioCompose             |     0.7528 μs |     0.3351 μs |   0.0184 μs |   0.1049 |        - |      - |        1320 B |
| SchemaSnapshotExport              |     3.2933 μs |     2.6568 μs |   0.1456 μs |   1.2360 |   0.0496 |      - |       15544 B |
| SchemaSnapshotToJson              |     4.2809 μs |     2.7713 μs |   0.1519 μs |   1.2817 |   0.0534 |      - |       16176 B |
| SchemaSnapshotLoadJson            |     0.5486 μs |     0.1188 μs |   0.0065 μs |   0.0343 |        - |      - |         432 B |
| SchemaSnapshotApply               |     4.4738 μs |     5.0505 μs |   0.2768 μs |   1.4191 |   0.0610 |      - |       17809 B |
| SchemaSnapshotRoundTrip           |     5.5626 μs |     1.3698 μs |   0.0751 μs |   1.3580 |   0.0534 |      - |       17064 B |
| SchemaSnapshotCompare             |     5.8914 μs |     2.4664 μs |   0.1352 μs |   1.4114 |   0.0534 |      - |       17776 B |
| TemporalCurrentTimestamp          |    18.3472 μs |    11.6388 μs |   0.6380 μs |   3.2043 |   0.1831 |      - |       40250 B |
| TemporalDateAdd                   |   106.9342 μs |    55.4618 μs |   3.0400 μs |   2.9297 |   0.1221 |      - |       37390 B |
| TemporalNowWhere                  |    70.6008 μs |    14.0687 μs |   0.7712 μs |   7.0801 |   2.3193 |      - |       89068 B |
| TemporalNowOrderBy                |    78.5123 μs |    17.4466 μs |   0.9563 μs |   7.9346 |   3.9063 |      - |      100468 B |
| SavepointCreate                   |     4.6942 μs |     5.3852 μs |   0.2952 μs |   1.3275 |   0.0534 |      - |       16696 B |
| RollbackToSavepoint               |    88.1228 μs |    63.7829 μs |   3.4962 μs |   8.7891 |   4.3945 |      - |      110556 B |
| ReleaseSavepoint                  |     4.4650 μs |     3.4179 μs |   0.1873 μs |   1.4114 |   0.0610 |      - |       17784 B |
| NestedSavepointFlow               |   109.4517 μs |    60.5401 μs |   3.3184 μs |  10.8643 |   5.3711 |      - |      136557 B |
| TempTableRollback                 |    54.2227 μs |    19.7881 μs |   1.0847 μs |   6.3477 |   3.1738 |      - |       80260 B |
| TransactionCommit                 |    67.7323 μs |    30.7632 μs |   1.6862 μs |   6.8359 |   2.1973 |      - |       85926 B |
| TransactionRollback               |    52.7708 μs |    37.3805 μs |   2.0490 μs |   5.5542 |   2.7466 |      - |       69720 B |
