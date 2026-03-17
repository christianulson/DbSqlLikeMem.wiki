```

BenchmarkDotNet v0.15.8, Windows 11 (10.0.26200.8037/25H2/2025Update/HudsonValley2)
Intel Core Ultra 9 285H 2.90GHz, 1 CPU, 16 logical and 16 physical cores
.NET SDK 10.0.200
  [Host] : .NET 8.0.25 (8.0.25, 8.0.2526.11203), X64 RyuJIT x86-64-v3

Job=InProcess-PreProvisioned  Toolchain=InProcessNoEmitToolchain  IterationCount=3  
LaunchCount=1  RunStrategy=Throughput  WarmupCount=1  

```
| Method                            | Mean [μs]         | Error [μs]        | StdDev [μs]     | Gen0   | Gen1   | Allocated [B] |
|---------------------------------- |------------------:|------------------:|----------------:|-------:|-------:|--------------:|
| CteSimple                         |   585,643.8667 μs |   915,976.1432 μs |  50,207.7434 μs |      - |      - |       42432 B |
| WindowRowNumber                   |   630,569.4000 μs |   377,732.7579 μs |  20,704.8071 μs |      - |      - |       47968 B |
| WindowLag                         |   578,878.4000 μs |   901,059.7138 μs |  49,390.1236 μs |      - |      - |       47704 B |
| ParseSimpleSelect                 |         0.1190 μs |         0.1070 μs |       0.0059 μs | 0.0286 |      - |         360 B |
| ParseComplexJoin                  |         0.4339 μs |         0.1921 μs |       0.0105 μs | 0.1740 |      - |        2184 B |
| ParseInsertReturning              |         0.2515 μs |         0.0795 μs |       0.0044 μs | 0.0827 |      - |        1040 B |
| ParseOnConflictDoUpdate           |         0.3342 μs |         0.1241 μs |       0.0068 μs | 0.1287 |      - |        1616 B |
| ParseAutoDialectTopLimitFetch     |         0.2172 μs |         0.0160 μs |       0.0009 μs | 0.0515 |      - |         648 B |
| PivotCount                        |   596,006.4333 μs |   919,345.3759 μs |  50,392.4225 μs |      - |      - |       49784 B |
| ReturningInsert                   |   534,002.1000 μs |   500,992.6634 μs |  27,461.0985 μs |      - |      - |       48088 B |
| ReturningUpdate                   |   550,016.9000 μs |   359,765.8480 μs |  19,719.9802 μs |      - |      - |       49208 B |
| MergeBasic                        |   552,291.5667 μs |   313,208.5973 μs |  17,168.0202 μs |      - |      - |       51624 B |
| PartitionPruningSelect            |   639,606.9000 μs |   691,589.9111 μs |  37,908.3768 μs |      - |      - |       96224 B |
| InsertBatch10                     |   549,411.9333 μs |   279,420.6331 μs |  15,315.9878 μs |      - |      - |       70856 B |
| BatchInsert10                     |   904,417.2000 μs | 7,774,070.8066 μs | 426,123.0551 μs |      - |      - |       50536 B |
| BatchInsert100                    |   744,300.5667 μs | 2,511,113.9829 μs | 137,642.6313 μs |      - |      - |       79224 B |
| BatchMixedReadWrite               |   582,886.7667 μs | 1,462,948.2922 μs |  80,189.1327 μs |      - |      - |       53360 B |
| BatchScalar                       |   587,058.5000 μs |   884,845.3126 μs |  48,501.3576 μs |      - |      - |       68680 B |
| BatchNonQuery                     |   603,900.3000 μs |   988,415.3737 μs |  54,178.3821 μs |      - |      - |       49648 B |
| BatchReaderMultiResult            |   681,370.4667 μs |   910,129.5355 μs |  49,887.2711 μs |      - |      - |       63952 B |
| BatchTransactionControl           |   670,628.9000 μs |   923,698.6973 μs |  50,631.0427 μs |      - |      - |       25096 B |
| ParseMultiStatementBatch          |         0.4439 μs |         0.1525 μs |       0.0084 μs | 0.1979 | 0.0005 |        2488 B |
| RowCountInBatch                   |   544,037.1000 μs | 2,248,931.1559 μs | 123,271.5058 μs |      - |      - |       44472 B |
| RowCountAfterInsert               |   476,079.1667 μs |   700,569.7403 μs |  38,400.5916 μs |      - |      - |       21968 B |
| RowCountAfterUpdate               |   618,194.5667 μs | 4,628,873.0370 μs | 253,724.1516 μs |      - |      - |       23784 B |
| RowCountAfterSelect               |   386,189.7333 μs |   394,118.7538 μs |  21,602.9789 μs |      - |      - |       45352 B |
| ConnectionOpen                    |     5,533.4310 μs |     1,061.5239 μs |      58.1857 μs |      - |      - |       11993 B |
| CreateSchema                      |   680,793.7000 μs |   297,627.0614 μs |  16,313.9436 μs |      - |      - |       23888 B |
| InsertSingle                      |   365,701.1000 μs |   205,175.0308 μs |  11,246.3358 μs |      - |      - |       42336 B |
| InsertBatch100                    |   796,525.7333 μs |   864,245.0383 μs |  47,372.1870 μs |      - |      - |      295192 B |
| InsertBatch100Parallel            |   574,592.0333 μs |   819,069.4590 μs |  44,895.9611 μs |      - |      - |     1555992 B |
| SelectByPk                        |   350,497.0667 μs |   239,754.0097 μs |  13,141.7263 μs |      - |      - |       42224 B |
| SelectJoin                        |   684,400.4000 μs |   719,833.2103 μs |  39,456.4874 μs |      - |      - |       52320 B |
| UpdateByPk                        |   379,390.6667 μs |   162,343.6850 μs |   8,898.6052 μs |      - |      - |       45344 B |
| DeleteByPk                        |   350,737.2667 μs |   254,406.2229 μs |  13,944.8636 μs |      - |      - |       47232 B |
| ExecutionPlan                     |   333,768.2333 μs |   295,916.2380 μs |  16,220.1676 μs |      - |      - |       44560 B |
| ExecutionPlanSelect               |   330,140.5833 μs |   219,185.5652 μs |  12,014.3005 μs |      - |      - |       41536 B |
| ExecutionPlanJoin                 | 1,441,616.6333 μs | 9,173,905.5160 μs | 502,852.7193 μs |      - |      - |       51472 B |
| ExecutionPlanDml                  |   464,723.3333 μs |   517,229.5574 μs |  28,351.0975 μs |      - |      - |       23040 B |
| DebugTraceSelect                  |   481,687.2667 μs |   248,204.8384 μs |  13,604.9448 μs |      - |      - |       44880 B |
| DebugTraceBatch                   |   725,490.9667 μs | 4,459,824.3468 μs | 244,458.0224 μs |      - |      - |       27152 B |
| DebugTraceJson                    |         0.2833 μs |         0.0819 μs |       0.0045 μs | 0.0367 |      - |         464 B |
| LastExecutionPlansHistory         |   600,042.2667 μs |   437,166.0313 μs |  23,962.5454 μs |      - |      - |       63976 B |
| StringAggregateOrdered            |   690,896.8333 μs |   285,601.6931 μs |  15,654.7926 μs |      - |      - |       46368 B |
| StringAggregateDistinct           |   597,135.3667 μs |   529,884.8912 μs |  29,044.7790 μs |      - |      - |       47864 B |
| StringAggregateCustomSeparator    |   621,554.1667 μs |   555,651.8810 μs |  30,457.1547 μs |      - |      - |       44992 B |
| StringAggregateLargeGroup         |   889,890.1000 μs |   705,784.2403 μs |  38,686.4159 μs |      - |      - |      167080 B |
| ParseStringAggregateWithinGroup   |         0.2996 μs |         0.2672 μs |       0.0146 μs | 0.0911 |      - |        1144 B |
| Upsert                            |   463,505.4000 μs |   528,791.1702 μs |  28,984.8285 μs |      - |      - |       44576 B |
| SequenceNextValue                 |    42,941.5452 μs |    93,986.5790 μs |   5,151.7216 μs |      - |      - |       35657 B |
| StringAggregate                   |   448,384.5000 μs |   539,085.0120 μs |  29,549.0687 μs |      - |      - |       47712 B |
| DateScalar                        |     6,874.2266 μs |     2,932.3969 μs |     160.7346 μs |      - |      - |       31311 B |
| JsonScalarRead                    |     7,440.3311 μs |       662.2636 μs |      36.3009 μs |      - |      - |       31538 B |
| JsonPathRead                      |     7,593.1776 μs |     4,268.0365 μs |     233.9455 μs |      - |      - |       31614 B |
| ParseJsonExtract                  |         0.2264 μs |         0.5102 μs |       0.0280 μs | 0.0637 |      - |         800 B |
| JsonInsertCast                    |     7,992.9943 μs |    15,388.9435 μs |     843.5199 μs |      - |      - |       31481 B |
| TempTableCreateAndUse             |   298,436.2833 μs |    62,491.2533 μs |   3,425.3565 μs |      - |      - |       39800 B |
| TempTableCrossConnectionIsolation |   280,931.1167 μs |   656,585.2671 μs |  35,989.6542 μs |      - |      - |       52100 B |
| ResetVolatileData                 |     4,787.8686 μs |     5,992.8489 μs |     328.4883 μs |      - |      - |       12004 B |
| ResetAllVolatileData              |     4,814.6385 μs |     6,026.5903 μs |     330.3378 μs |      - |      - |       11996 B |
| ConnectionReopenAfterClose        |     8,704.6255 μs |    10,462.7731 μs |     573.4999 μs |      - |      - |       13538 B |
| FluentSchemaBuild                 |         0.0227 μs |         0.0151 μs |       0.0008 μs | 0.0172 |      - |         216 B |
| FluentSeed100                     |         2.5644 μs |         1.5505 μs |       0.0850 μs | 0.6371 | 0.0153 |        8040 B |
| FluentSeed1000                    |        25.3129 μs |         6.0784 μs |       0.3332 μs | 6.3782 | 1.1902 |       80040 B |
| FluentScenarioCompose             |         0.6153 μs |         0.0940 μs |       0.0051 μs | 0.1049 |      - |        1320 B |
| SchemaSnapshotExport              |     4,790.6503 μs |     7,790.0649 μs |     426.9997 μs |      - |      - |       12008 B |
| SchemaSnapshotToJson              |     5,006.0007 μs |     1,148.8462 μs |      62.9721 μs |      - |      - |       12130 B |
| SchemaSnapshotLoadJson            |         0.1517 μs |         0.0945 μs |       0.0052 μs | 0.0293 |      - |         368 B |
| SchemaSnapshotApply               |     4,780.5772 μs |     8,068.9928 μs |     442.2887 μs |      - |      - |       16057 B |
| SchemaSnapshotRoundTrip           |     5,002.6085 μs |     2,519.3984 μs |     138.0967 μs |      - |      - |       12438 B |
| SchemaSnapshotCompare             |     5,096.8026 μs |     8,018.7461 μs |     439.5345 μs |      - |      - |       12365 B |
| TemporalCurrentTimestamp          |     6,635.5143 μs |     3,940.9389 μs |     216.0162 μs |      - |      - |       31312 B |
| TemporalDateAdd                   |     6,759.9141 μs |     1,459.1685 μs |      79.9820 μs |      - |      - |       31360 B |
| TemporalNowWhere                  |   157,132.1417 μs |   130,406.9685 μs |   7,148.0460 μs |      - |      - |       38804 B |
| TemporalNowOrderBy                |   156,790.8250 μs |    96,912.7580 μs |   5,312.1153 μs |      - |      - |       41484 B |
| SavepointCreate                   |     6,212.9654 μs |     4,587.5669 μs |     251.4600 μs |      - |      - |       14783 B |
| RollbackToSavepoint               |   159,696.9333 μs |    91,667.3182 μs |   5,024.5950 μs |      - |      - |       46248 B |
| ReleaseSavepoint                  |     7,471.4227 μs |     7,924.6056 μs |     434.3744 μs |      - |      - |       17097 B |
| NestedSavepointFlow               |   227,079.7444 μs |   609,822.5546 μs |  33,426.4321 μs |      - |      - |       53685 B |
| TempTableRollback                 |   305,472.4222 μs |   411,157.5645 μs |  22,536.9336 μs |      - |      - |       27464 B |
| TransactionCommit                 |   350,241.0667 μs |   495,421.2140 μs |  27,155.7086 μs |      - |      - |       41952 B |
| TransactionRollback               |   341,747.9500 μs |   264,271.7716 μs |  14,485.6276 μs |      - |      - |       40248 B |
