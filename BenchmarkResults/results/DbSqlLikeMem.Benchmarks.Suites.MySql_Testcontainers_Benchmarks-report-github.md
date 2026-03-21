```

BenchmarkDotNet v0.15.8, Windows 11 (10.0.26200.8037/25H2/2025Update/HudsonValley2)
Intel Core Ultra 9 285H 2.90GHz, 1 CPU, 16 logical and 16 physical cores
.NET SDK 10.0.201
  [Host] : .NET 8.0.25 (8.0.25, 8.0.2526.11203), X64 RyuJIT x86-64-v3

Job=InProcess-PreProvisioned  Toolchain=InProcessNoEmitToolchain  IterationCount=3  
LaunchCount=1  RunStrategy=Throughput  WarmupCount=1  

```
| Method                            | Mean [μs]         | Error [μs]      | StdDev [μs]    | Gen0   | Gen1   | Allocated [B] |
|---------------------------------- |------------------:|----------------:|---------------:|-------:|-------:|--------------:|
| CteSimple                         |   139,815.2583 μs |  80,125.1337 μs |  4,391.9290 μs |      - |      - |       67204 B |
| WindowRowNumber                   |   163,983.7583 μs | 174,047.0440 μs |  9,540.1058 μs |      - |      - |       68410 B |
| WindowLag                         |   178,809.8222 μs |  71,397.4406 μs |  3,913.5347 μs |      - |      - |       73539 B |
| SelectExistsPredicate             |   299,035.1833 μs | 794,908.6296 μs | 43,571.6245 μs |      - |      - |       86972 B |
| SelectCorrelatedCount             |   253,735.8000 μs | 456,233.3658 μs | 25,007.6904 μs |      - |      - |       76653 B |
| GroupByHaving                     |   191,278.3444 μs | 124,029.6206 μs |  6,798.4820 μs |      - |      - |       76717 B |
| UnionAllProjection                |   129,981.2278 μs | 141,612.0147 μs |  7,762.2324 μs |      - |      - |       62775 B |
| DistinctProjection                |   163,841.3167 μs | 213,886.7776 μs | 11,723.8561 μs |      - |      - |       68458 B |
| MultiJoinAggregate                |   331,261.4667 μs | 208,627.1659 μs | 11,435.5590 μs |      - |      - |      117456 B |
| SelectScalarSubquery              |   337,033.0000 μs | 306,573.3665 μs | 16,804.3208 μs |      - |      - |       86732 B |
| SelectInSubquery                  |   335,434.2167 μs | 209,582.3989 μs | 11,487.9185 μs |      - |      - |       86792 B |
| CrossApplyProjection              |   338,967.4000 μs | 135,469.0374 μs |  7,425.5151 μs |      - |      - |      118080 B |
| OuterApplyProjection              |   295,156.6000 μs | 316,174.1082 μs | 17,330.5698 μs |      - |      - |       87084 B |
| ParseSimpleSelect                 |         0.3089 μs |       0.2441 μs |      0.0134 μs | 0.0286 |      - |         360 B |
| ParseComplexJoin                  |         0.9763 μs |       0.5392 μs |      0.0296 μs | 0.1736 |      - |        2184 B |
| ParseInsertReturning              |         0.5534 μs |       0.0953 μs |      0.0052 μs | 0.0820 |      - |        1040 B |
| ParseOnConflictDoUpdate           |         0.7362 μs |       0.3536 μs |      0.0194 μs | 0.1287 |      - |        1616 B |
| ParseAutoDialectTopLimitFetch     |         0.4690 μs |       0.3272 μs |      0.0179 μs | 0.0515 |      - |         648 B |
| PivotCount                        |   151,962.9500 μs | 223,892.5514 μs | 12,272.3063 μs |      - |      - |       68226 B |
| ReturningInsert                   |   130,587.5417 μs | 116,514.9274 μs |  6,386.5764 μs |      - |      - |       67074 B |
| ReturningUpdate                   |   142,814.0500 μs | 208,390.8808 μs | 11,422.6074 μs |      - |      - |       67754 B |
| MergeBasic                        |   146,794.8917 μs |  87,626.4116 μs |  4,803.0993 μs |      - |      - |       67768 B |
| PartitionPruningSelect            |   417,236.4333 μs | 262,592.9878 μs | 14,393.6078 μs |      - |      - |      125200 B |
| InsertBatch10                     |   280,613.5167 μs | 341,600.6716 μs | 18,724.2856 μs |      - |      - |       88108 B |
| BatchInsert10                     |   137,312.8667 μs |  15,502.5006 μs |    849.7444 μs |      - |      - |       69394 B |
| BatchInsert100                    |   146,500.6667 μs | 228,181.7733 μs | 12,507.4130 μs |      - |      - |       87564 B |
| BatchMixedReadWrite               |   142,779.9500 μs | 120,758.5553 μs |  6,619.1839 μs |      - |      - |       68780 B |
| BatchScalar                       |   139,753.1917 μs |  29,620.1858 μs |  1,623.5823 μs |      - |      - |       68674 B |
| BatchNonQuery                     |   137,782.8250 μs | 116,665.7483 μs |  6,394.8434 μs |      - |      - |       69210 B |
| BatchReaderMultiResult            |   147,186.7417 μs |  58,019.7833 μs |  3,180.2601 μs |      - |      - |       68274 B |
| BatchTransactionControl           |   148,628.3667 μs | 146,254.0384 μs |  8,016.6774 μs |      - |      - |       67236 B |
| ParseMultiStatementBatch          |         1.0178 μs |       1.1975 μs |      0.0656 μs | 0.1965 |      - |        2488 B |
| RowCountInBatch                   |   142,310.3583 μs | 133,382.0772 μs |  7,311.1218 μs |      - |      - |       67714 B |
| ConnectionOpen                    |    18,436.6214 μs |  11,018.4816 μs |    603.9602 μs |      - |      - |       50045 B |
| CreateSchema                      |   223,984.1444 μs |  22,308.8284 μs |  1,222.8222 μs |      - |      - |       71771 B |
| InsertSingle                      |   135,095.1083 μs | 150,655.5220 μs |  8,257.9376 μs |      - |      - |       67082 B |
| InsertBatch100                    | 1,425,554.7000 μs | 666,734.3164 μs | 36,545.9578 μs |      - |      - |      175496 B |
| InsertBatch100Parallel            |   608,867.7333 μs | 140,440.0576 μs |  7,697.9935 μs |      - |      - |     6225520 B |
| SelectByPk                        |   161,848.3917 μs | 428,000.5476 μs | 23,460.1543 μs |      - |      - |       66988 B |
| SelectJoin                        |   285,109.1667 μs | 124,454.7797 μs |  6,821.7865 μs |      - |      - |       84996 B |
| UpdateByPk                        |   149,680.8917 μs |  69,195.1546 μs |  3,792.8199 μs |      - |      - |       67750 B |
| DeleteByPk                        |   152,673.0333 μs |  52,654.9987 μs |  2,886.1982 μs |      - |      - |       68186 B |
| RowCountAfterInsert               |   138,356.2917 μs |  35,481.5918 μs |  1,944.8658 μs |      - |      - |       66282 B |
| RowCountAfterUpdate               |   152,434.9583 μs | 135,009.8661 μs |  7,400.3464 μs |      - |      - |       66838 B |
| RowCountAfterSelect               |   152,934.8583 μs | 144,801.1142 μs |  7,937.0377 μs |      - |      - |       67908 B |
| ExecutionPlan                     |   143,579.9750 μs | 115,099.8245 μs |  6,309.0098 μs |      - |      - |       67366 B |
| ExecutionPlanSelect               |   143,668.3917 μs | 410,408.8804 μs | 22,495.8957 μs |      - |      - |       67378 B |
| ExecutionPlanJoin                 |   259,698.7000 μs | 394,451.8437 μs | 21,621.2367 μs |      - |      - |       74653 B |
| ExecutionPlanDml                  |   149,773.0583 μs | 545,317.1266 μs | 29,890.6719 μs |      - |      - |       66540 B |
| DebugTraceSelect                  |   118,813.8933 μs |  81,648.1755 μs |  4,475.4120 μs |      - |      - |       64406 B |
| DebugTraceBatch                   |   141,067.4000 μs |  72,517.8263 μs |  3,974.9468 μs |      - |      - |       67612 B |
| DebugTraceJson                    |         0.6598 μs |       0.8782 μs |      0.0481 μs | 0.0362 |      - |         464 B |
| LastExecutionPlansHistory         |   116,662.9250 μs | 206,099.4607 μs | 11,297.0069 μs |      - |      - |       68044 B |
| Upsert                            |   128,368.6417 μs |  50,577.2806 μs |  2,772.3114 μs |      - |      - |       67776 B |
| StringAggregate                   |   145,876.0000 μs | 159,617.3742 μs |  8,749.1669 μs |      - |      - |       73525 B |
| DateScalar                        |    17,682.7875 μs |  12,994.8899 μs |    712.2938 μs |      - |      - |       51784 B |
| StringAggregateOrdered            |   134,944.4250 μs |  80,479.5360 μs |  4,411.3549 μs |      - |      - |       68490 B |
| StringAggregateDistinct           |   123,560.6083 μs | 186,695.0677 μs | 10,233.3867 μs |      - |      - |       68450 B |
| StringAggregateCustomSeparator    |   115,041.0833 μs | 174,892.4009 μs |  9,586.4427 μs |      - |      - |       67892 B |
| StringAggregateLargeGroup         |   630,441.2000 μs | 819,368.5761 μs | 44,912.3567 μs |      - |      - |      145168 B |
| ParseStringAggregateWithinGroup   |         0.6969 μs |       0.5122 μs |      0.0281 μs | 0.0906 |      - |        1144 B |
| JsonScalarRead                    |    16,721.1365 μs |  26,127.8224 μs |  1,432.1541 μs |      - |      - |       51909 B |
| JsonPathRead                      |    17,939.8688 μs |   6,873.3440 μs |    376.7512 μs |      - |      - |       51945 B |
| ParseJsonExtract                  |         0.3792 μs |       1.0606 μs |      0.0581 μs | 0.0634 |      - |         800 B |
| JsonInsertCast                    |    19,740.1818 μs |  36,676.2870 μs |  2,010.3511 μs |      - |      - |       50961 B |
| TempTableCreateAndUse             |   140,316.9750 μs | 132,373.2867 μs |  7,255.8265 μs |      - |      - |       67100 B |
| TempTableCrossConnectionIsolation |   138,379.5250 μs | 166,814.0059 μs |  9,143.6386 μs |      - |      - |      116212 B |
| ResetVolatileData                 |    15,844.1156 μs |  13,166.5919 μs |    721.7053 μs |      - |      - |       50051 B |
| ResetAllVolatileData              |    15,808.5646 μs |   9,031.9008 μs |    495.0690 μs |      - |      - |       51014 B |
| ConnectionReopenAfterClose        |    41,032.8848 μs |  85,995.6415 μs |  4,713.7113 μs |      - |      - |       94356 B |
| FluentSchemaBuild                 |         0.0501 μs |       0.0324 μs |      0.0018 μs | 0.0172 |      - |         216 B |
| FluentSeed100                     |         6.6253 μs |       3.5744 μs |      0.1959 μs | 0.6332 | 0.0153 |        8040 B |
| FluentSeed1000                    |        68.7246 μs |     408.8917 μs |     22.4127 μs | 6.3477 | 1.0986 |       80040 B |
| FluentScenarioCompose             |         1.3719 μs |       0.1354 μs |      0.0074 μs | 0.1049 |      - |        1320 B |
| SchemaSnapshotExport              |    14,914.9151 μs |   8,462.4053 μs |    463.8530 μs |      - |      - |       50091 B |
| SchemaSnapshotToJson              |    17,055.4260 μs |   3,931.1376 μs |    215.4789 μs |      - |      - |       50216 B |
| SchemaSnapshotLoadJson            |         1.3618 μs |       0.1551 μs |      0.0085 μs | 0.0286 |      - |         368 B |
| SchemaSnapshotApply               |    14,651.7833 μs |  16,292.1978 μs |    893.0303 μs |      - |      - |       53740 B |
| SchemaSnapshotRoundTrip           |    16,327.0747 μs |  22,149.7381 μs |  1,214.1019 μs |      - |      - |       50523 B |
| SchemaSnapshotCompare             |    16,879.1656 μs |   9,579.1084 μs |    525.0633 μs |      - |      - |       50435 B |
| TemporalCurrentTimestamp          |    17,722.8542 μs |  11,735.5296 μs |    643.2640 μs |      - |      - |       51794 B |
| TemporalDateAdd                   |    17,994.9156 μs |  13,650.3380 μs |    748.2211 μs |      - |      - |       51802 B |
| TemporalNowWhere                  |   130,671.4250 μs |  35,470.6655 μs |  1,944.2669 μs |      - |      - |       67148 B |
| TemporalNowOrderBy                |   146,874.6750 μs |  39,230.2869 μs |  2,150.3444 μs |      - |      - |       67818 B |
| TransactionCommit                 |   135,886.0750 μs |  43,495.2125 μs |  2,384.1194 μs |      - |      - |       67482 B |
| TransactionRollback               |   135,384.9083 μs |  80,389.3404 μs |  4,406.4110 μs |      - |      - |       67482 B |
| SavepointCreate                   |    18,765.3521 μs |  20,626.0227 μs |  1,130.5819 μs |      - |      - |       52018 B |
| RollbackToSavepoint               |   145,132.6917 μs |  81,033.8416 μs |  4,441.7383 μs |      - |      - |       69204 B |
| ReleaseSavepoint                  |    20,968.8438 μs |  39,148.7568 μs |  2,145.8755 μs |      - |      - |       52538 B |
| NestedSavepointFlow               |   144,856.4917 μs | 116,772.9319 μs |  6,400.7185 μs |      - |      - |       71004 B |
| TempTableRollback                 |   163,082.9889 μs | 172,827.1750 μs |  9,473.2407 μs |      - |      - |       72888 B |
