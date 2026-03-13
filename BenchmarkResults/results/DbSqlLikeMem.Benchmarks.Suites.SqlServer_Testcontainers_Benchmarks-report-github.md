```

BenchmarkDotNet v0.15.8, Windows 11 (10.0.26200.8037/25H2/2025Update/HudsonValley2)
Intel Core Ultra 9 285H 2.90GHz, 1 CPU, 16 logical and 16 physical cores
.NET SDK 10.0.200
  [Host] : .NET 8.0.25 (8.0.25, 8.0.2526.11203), X64 RyuJIT x86-64-v3

Job=InProcess-PreProvisioned  Toolchain=InProcessNoEmitToolchain  IterationCount=3  
LaunchCount=1  RunStrategy=Throughput  WarmupCount=1  

```
| Method                            | Mean [μs]       | Error [μs]      | StdDev [μs]    | Gen0     | Gen1   | Allocated [B] |
|---------------------------------- |----------------:|----------------:|---------------:|---------:|-------:|--------------:|
| CteSimple                         |  37,256.4154 μs |  10,571.8130 μs |    579.4767 μs |        - |      - |       43106 B |
| WindowRowNumber                   |  47,004.5333 μs |  23,926.5827 μs |  1,311.4967 μs |        - |      - |       44015 B |
| WindowLag                         |  47,881.8028 μs |  13,462.2649 μs |    737.9122 μs |        - |      - |       43969 B |
| ParseSimpleSelect                 |       0.1161 μs |       0.0586 μs |      0.0032 μs |   0.0286 |      - |         360 B |
| ParseComplexJoin                  |       0.4314 μs |       0.3592 μs |      0.0197 μs |   0.1740 |      - |        2184 B |
| ParseInsertReturning              |       0.2353 μs |       0.0384 μs |      0.0021 μs |   0.0827 |      - |        1040 B |
| ParseOnConflictDoUpdate           |       0.4107 μs |       1.2112 μs |      0.0664 μs |   0.1287 |      - |        1616 B |
| ParseAutoDialectTopLimitFetch     |       0.2126 μs |       0.0858 μs |      0.0047 μs |   0.0515 |      - |         648 B |
| PivotCount                        |  38,414.1897 μs |  54,889.9954 μs |  3,008.7059 μs |        - |      - |       43636 B |
| ReturningInsert                   |  35,659.4896 μs |  21,737.7385 μs |  1,191.5188 μs |        - |      - |       42963 B |
| ReturningUpdate                   |  50,482.8000 μs |  16,772.0291 μs |    919.3315 μs |        - |      - |       43575 B |
| MergeBasic                        |  52,826.5700 μs |  46,247.6500 μs |  2,534.9898 μs |        - |      - |       43931 B |
| PartitionPruningSelect            | 163,845.0222 μs | 266,494.0734 μs | 14,607.4395 μs |        - |      - |       52565 B |
| InsertBatch10                     |  96,147.4833 μs |  41,599.9727 μs |  2,280.2349 μs |        - |      - |       47553 B |
| BatchInsert10                     |  35,472.8738 μs |   8,571.1415 μs |    469.8132 μs |        - |      - |       45393 B |
| BatchInsert100                    |  40,626.3179 μs |  27,910.0880 μs |  1,529.8461 μs |        - |      - |       61290 B |
| BatchMixedReadWrite               |  49,476.3636 μs |  18,397.2567 μs |  1,008.4157 μs |        - |      - |       44803 B |
| BatchScalar                       |  50,210.0758 μs | 153,777.6378 μs |  8,429.0713 μs |        - |      - |       45323 B |
| BatchNonQuery                     |  58,184.8600 μs | 130,644.4389 μs |  7,161.0626 μs |        - |      - |       45119 B |
| BatchReaderMultiResult            |  55,065.4100 μs |  43,348.3972 μs |  2,376.0719 μs |        - |      - |       44630 B |
| BatchTransactionControl           |  32,564.0356 μs |  42,856.8780 μs |  2,349.1301 μs |        - |      - |       42636 B |
| ParseMultiStatementBatch          |       0.4521 μs |       0.2689 μs |      0.0147 μs |   0.1979 | 0.0005 |        2488 B |
| RowCountInBatch                   |  46,469.1818 μs |  39,152.1705 μs |  2,146.0626 μs |        - |      - |       43489 B |
| RowCountAfterInsert               |  55,114.7889 μs | 240,276.5208 μs | 13,170.3669 μs |        - |      - |       41535 B |
| RowCountAfterUpdate               |  56,925.8222 μs |  70,371.4958 μs |  3,857.2992 μs |        - |      - |       42044 B |
| RowCountAfterSelect               |  43,712.8967 μs |  43,011.4390 μs |  2,357.6021 μs |        - |      - |       43794 B |
| ConnectionOpen                    |  10,310.8464 μs |  11,282.7481 μs |    618.4455 μs |        - |      - |       39912 B |
| CreateSchema                      |  45,243.2600 μs |   6,227.3854 μs |    341.3440 μs |        - |      - |       42142 B |
| InsertSingle                      |  38,467.5833 μs |  29,103.6633 μs |  1,595.2700 μs |        - |      - |       42874 B |
| InsertBatch100                    | 764,040.5000 μs | 297,523.8480 μs | 16,308.2861 μs |        - |      - |       92024 B |
| InsertBatch100Parallel            | 252,603.4667 μs | 195,021.4794 μs | 10,689.7854 μs | 333.3333 |      - |     4717619 B |
| SelectByPk                        |  48,986.5303 μs |  53,729.4920 μs |  2,945.0948 μs |        - |      - |       43140 B |
| SelectJoin                        |  81,905.4333 μs |  39,480.0600 μs |  2,164.0353 μs |        - |      - |       45320 B |
| UpdateByPk                        |  58,710.5889 μs |  95,980.6812 μs |  5,261.0250 μs |        - |      - |       43614 B |
| DeleteByPk                        |  68,130.8778 μs | 248,973.4149 μs | 13,647.0730 μs |        - |      - |       43927 B |
| ExecutionPlan                     |  45,585.5121 μs |  16,889.5162 μs |    925.7714 μs |        - |      - |       43191 B |
| ExecutionPlanSelect               |  45,973.3833 μs |  65,779.9239 μs |  3,605.6196 μs |        - |      - |       43216 B |
| ExecutionPlanJoin                 |  74,573.7857 μs |  43,118.1765 μs |  2,363.4528 μs |        - |      - |       44962 B |
| ExecutionPlanDml                  |  38,892.0833 μs |  24,477.3058 μs |  1,341.6837 μs |        - |      - |       41590 B |
| DebugTraceSelect                  |  46,698.8515 μs |  40,761.2860 μs |  2,234.2636 μs |        - |      - |       43333 B |
| DebugTraceBatch                   |  42,360.8600 μs |  53,940.8009 μs |  2,956.6773 μs |        - |      - |       42619 B |
| DebugTraceJson                    |       0.2530 μs |       0.1605 μs |      0.0088 μs |   0.0381 |      - |         479 B |
| LastExecutionPlansHistory         |  43,609.9028 μs |   6,847.9500 μs |    375.3592 μs |        - |      - |       44203 B |
| StringAggregateOrdered            |  53,658.0600 μs |  22,703.0086 μs |  1,244.4285 μs |        - |      - |       43890 B |
| StringAggregateDistinct           |  59,049.8111 μs |  46,502.8459 μs |  2,548.9779 μs |        - |      - |       44025 B |
| StringAggregateCustomSeparator    |  45,392.8750 μs |  72,840.6421 μs |  3,992.6414 μs |        - |      - |       43567 B |
| StringAggregateLargeGroup         | 362,789.2333 μs | 226,314.1316 μs | 12,405.0413 μs |        - |      - |       70000 B |
| ParseStringAggregateWithinGroup   |       0.2364 μs |       0.0470 μs |      0.0026 μs |   0.0911 |      - |        1144 B |
| Upsert                            |  52,566.7633 μs |  71,022.2477 μs |  3,892.9691 μs |        - |      - |       43964 B |
| SequenceNextValue                 |  42,655.5641 μs |  23,006.2000 μs |  1,261.0475 μs |        - |      - |       42600 B |
| StringAggregate                   |  47,793.1424 μs |  55,842.4490 μs |  3,060.9131 μs |        - |      - |       43937 B |
| DateScalar                        |  10,232.8359 μs |   8,924.7203 μs |    489.1940 μs |        - |      - |       41361 B |
| JsonScalarRead                    |   9,961.4833 μs |   4,748.4312 μs |    260.2775 μs |        - |      - |       41448 B |
| JsonPathRead                      |  10,151.9083 μs |   6,642.3060 μs |    364.0872 μs |        - |      - |       41392 B |
| ParseJsonExtract                  |       0.1715 μs |       0.0931 μs |      0.0051 μs |   0.0637 |      - |         800 B |
| JsonInsertCast                    |  10,192.9214 μs |  12,910.1161 μs |    707.6470 μs |        - |      - |       41387 B |
| TempTableCreateAndUse             |  32,127.3917 μs |  31,520.8545 μs |  1,727.7644 μs |        - |      - |       42912 B |
| TempTableCrossConnectionIsolation |  45,078.2500 μs |  54,096.3670 μs |  2,965.2044 μs |        - |      - |       82737 B |
| ResetVolatileData                 |   9,372.7281 μs |   1,193.5092 μs |     65.4203 μs |        - |      - |       39822 B |
| ResetAllVolatileData              |   9,640.8271 μs |  11,783.4935 μs |    645.8930 μs |        - |      - |       39807 B |
| ConnectionReopenAfterClose        |  19,602.0255 μs |  32,846.0926 μs |  1,800.4052 μs |        - |      - |       79272 B |
| FluentSchemaBuild                 |       0.0242 μs |       0.0233 μs |      0.0013 μs |   0.0172 |      - |         216 B |
| FluentSeed100                     |       2.4082 μs |       1.7057 μs |      0.0935 μs |   0.6371 | 0.0153 |        8040 B |
| FluentSeed1000                    |      24.6493 μs |       8.4102 μs |      0.4610 μs |   6.3782 | 1.1902 |       80040 B |
| FluentScenarioCompose             |       0.5821 μs |       0.2213 μs |      0.0121 μs |   0.1049 |      - |        1320 B |
| SchemaSnapshotExport              |   9,868.1740 μs |  11,378.7429 μs |    623.7073 μs |        - |      - |       39841 B |
| SchemaSnapshotToJson              |   9,786.3906 μs |  17,630.3070 μs |    966.3766 μs |        - |      - |       39968 B |
| SchemaSnapshotLoadJson            |       0.6604 μs |       0.4431 μs |      0.0243 μs |   0.0324 |      - |         408 B |
| SchemaSnapshotApply               |   9,947.0797 μs |   7,915.1900 μs |    433.8583 μs |        - |      - |       42764 B |
| SchemaSnapshotRoundTrip           |   9,924.6313 μs |  12,424.8168 μs |    681.0461 μs |        - |      - |       40307 B |
| SchemaSnapshotCompare             |   9,684.0005 μs |   9,556.2514 μs |    523.8104 μs |        - |      - |       40221 B |
| TemporalCurrentTimestamp          |  10,584.0115 μs |   6,627.5372 μs |    363.2777 μs |        - |      - |       41260 B |
| TemporalDateAdd                   |  10,494.7563 μs |  10,892.2677 μs |    597.0419 μs |        - |      - |       41250 B |
| TemporalNowWhere                  |  36,971.1381 μs |  36,161.8388 μs |  1,982.1524 μs |        - |      - |       42991 B |
| TemporalNowOrderBy                |  33,990.6458 μs |  25,669.4150 μs |  1,407.0273 μs |        - |      - |       43418 B |
| SavepointCreate                   |  11,076.8841 μs |   6,468.9582 μs |    354.5854 μs |        - |      - |       40920 B |
| RollbackToSavepoint               |  33,167.2578 μs |  64,343.0886 μs |  3,526.8618 μs |        - |      - |       44875 B |
| ReleaseSavepoint                  |  11,242.0406 μs |   8,139.9186 μs |    446.1764 μs |        - |      - |       41532 B |
| NestedSavepointFlow               |  36,750.5583 μs |  91,998.5490 μs |  5,042.7509 μs |        - |      - |       46552 B |
| TempTableRollback                 |  16,433.4906 μs |  13,912.9603 μs |    762.6163 μs |        - |      - |       42869 B |
| TransactionCommit                 |  31,187.4792 μs |  36,745.9854 μs |  2,014.1715 μs |        - |      - |       43383 B |
| TransactionRollback               |  29,865.7917 μs |  23,532.0377 μs |  1,289.8704 μs |        - |      - |       43383 B |
