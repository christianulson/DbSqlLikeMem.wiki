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
| CteSimple                         |   367,728.3000 μs |   951,335.9226 μs |  52,145.9323 μs |      - |      - |       43220 B |
| WindowRowNumber                   |   349,280.1000 μs |   178,574.9855 μs |   9,788.2976 μs |      - |      - |       53384 B |
| WindowLag                         |   384,649.2667 μs |   442,588.4717 μs |  24,259.7677 μs |      - |      - |       53408 B |
| ParseSimpleSelect                 |         0.1162 μs |         0.0581 μs |       0.0032 μs | 0.0286 |      - |         360 B |
| ParseComplexJoin                  |         0.4319 μs |         0.4990 μs |       0.0273 μs | 0.1740 |      - |        2184 B |
| ParseInsertReturning              |         0.2349 μs |         0.1734 μs |       0.0095 μs | 0.0825 |      - |        1040 B |
| ParseOnConflictDoUpdate           |         0.3241 μs |         0.0217 μs |       0.0012 μs | 0.1287 |      - |        1616 B |
| ParseAutoDialectTopLimitFetch     |         0.2086 μs |         0.0598 μs |       0.0033 μs | 0.0515 |      - |         648 B |
| PivotCount                        |   337,156.3667 μs |   184,137.9111 μs |  10,093.2203 μs |      - |      - |       50536 B |
| ReturningInsert                   |   411,276.3833 μs | 2,595,598.1572 μs | 142,273.4940 μs |      - |      - |       42292 B |
| ReturningUpdate                   |   330,030.6500 μs |   209,138.2609 μs |  11,463.5738 μs |      - |      - |       45780 B |
| MergeBasic                        |   336,096.5667 μs |   272,959.2627 μs |  14,961.8183 μs |      - |      - |       51624 B |
| PartitionPruningSelect            |   429,780.2667 μs |   210,081.1762 μs |  11,515.2582 μs |      - |      - |       96224 B |
| InsertBatch10                     |   366,988.2667 μs |   368,957.3999 μs |  20,223.8002 μs |      - |      - |       70312 B |
| BatchInsert10                     |   362,500.8333 μs | 1,135,191.2854 μs |  62,223.6651 μs |      - |      - |       50488 B |
| BatchInsert100                    |   600,656.1333 μs | 4,105,504.5798 μs | 225,036.5603 μs |      - |      - |       70016 B |
| BatchMixedReadWrite               |   358,407.1000 μs |   488,191.6576 μs |  26,759.4322 μs |      - |      - |       53152 B |
| BatchScalar                       |   394,464.9333 μs |   772,483.7145 μs |  42,342.4392 μs |      - |      - |       70024 B |
| BatchNonQuery                     |   368,937.1000 μs |   296,798.2394 μs |  16,268.5131 μs |      - |      - |       55352 B |
| BatchReaderMultiResult            |   557,333.3333 μs | 2,769,203.7196 μs | 151,789.4007 μs |      - |      - |       69864 B |
| BatchTransactionControl           |   380,590.0000 μs |   293,741.6885 μs |  16,100.9732 μs |      - |      - |       30304 B |
| ParseMultiStatementBatch          |         0.4116 μs |         0.1611 μs |       0.0088 μs | 0.1979 | 0.0005 |        2488 B |
| RowCountInBatch                   |   396,202.6000 μs | 1,030,013.1840 μs |  56,458.4985 μs |      - |      - |       49680 B |
| RowCountAfterInsert               |   384,462.9333 μs |   729,670.0920 μs |  39,995.6801 μs |      - |      - |       27672 B |
| RowCountAfterUpdate               |   385,905.5333 μs |   440,110.1031 μs |  24,123.9199 μs |      - |      - |       30448 B |
| RowCountAfterSelect               |   377,658.6333 μs |   179,203.5601 μs |   9,822.7519 μs |      - |      - |       51008 B |
| ConnectionOpen                    |     5,668.3674 μs |     5,586.4435 μs |     306.2118 μs |      - |      - |       12044 B |
| CreateSchema                      |   703,074.5667 μs | 1,013,771.3881 μs |  55,568.2308 μs |      - |      - |       29056 B |
| InsertSingle                      |   371,933.0667 μs |   229,351.2770 μs |  12,571.5175 μs |      - |      - |       47832 B |
| InsertBatch100                    | 1,079,836.4667 μs | 4,424,819.7254 μs | 242,539.3010 μs |      - |      - |      300896 B |
| InsertBatch100Parallel            |   843,687.2000 μs | 4,716,352.1462 μs | 258,519.1768 μs |      - |      - |     1726152 B |
| SelectByPk                        |   400,585.6667 μs |   618,141.0123 μs |  33,882.3948 μs |      - |      - |       42560 B |
| SelectJoin                        | 1,037,723.3000 μs | 3,736,768.9691 μs | 204,824.9172 μs |      - |      - |       51984 B |
| UpdateByPk                        |   440,221.9333 μs |   466,680.1928 μs |  25,580.3162 μs |      - |      - |       45344 B |
| DeleteByPk                        |   438,365.4000 μs |   690,891.4527 μs |  37,870.0920 μs |      - |      - |       47312 B |
| ExecutionPlan                     |   418,532.2333 μs |   565,297.5799 μs |  30,985.8680 μs |      - |      - |       44560 B |
| ExecutionPlanSelect               |   345,296.8667 μs |   404,015.3519 μs |  22,145.4448 μs |      - |      - |       44768 B |
| ExecutionPlanJoin                 |   761,256.2000 μs |   463,375.6007 μs |  25,399.1804 μs |      - |      - |       51728 B |
| ExecutionPlanDml                  |   350,567.2333 μs |   592,580.7391 μs |  32,481.3500 μs |      - |      - |       24464 B |
| DebugTraceSelect                  |   356,508.1667 μs |   607,538.3997 μs |  33,301.2299 μs |      - |      - |       44960 B |
| DebugTraceBatch                   |   370,497.4667 μs |   420,245.3413 μs |  23,035.0653 μs |      - |      - |       27312 B |
| DebugTraceJson                    |         0.3107 μs |         0.0373 μs |       0.0020 μs | 0.0367 |      - |         464 B |
| LastExecutionPlansHistory         |   337,837.5167 μs |   212,002.3663 μs |  11,620.5651 μs |      - |      - |       59848 B |
| StringAggregateOrdered            |   398,665.6667 μs | 1,301,461.6911 μs |  71,337.5072 μs |      - |      - |       45416 B |
| StringAggregateDistinct           |   347,626.4667 μs |    92,327.0133 μs |   5,060.7552 μs |      - |      - |       48152 B |
| StringAggregateCustomSeparator    |   343,488.8167 μs |   100,398.4513 μs |   5,503.1779 μs |      - |      - |       42760 B |
| StringAggregateLargeGroup         |   555,893.4333 μs |   788,708.9939 μs |  43,231.8015 μs |      - |      - |      168424 B |
| ParseStringAggregateWithinGroup   |         0.3055 μs |         0.0782 μs |       0.0043 μs | 0.0911 |      - |        1144 B |
| Upsert                            |   362,464.6000 μs |   141,248.0292 μs |   7,742.2811 μs |      - |      - |       46128 B |
| SequenceNextValue                 |    33,705.2178 μs |    40,280.5622 μs |   2,207.9135 μs |      - |      - |       35615 B |
| StringAggregate                   |   359,846.8667 μs |    46,428.2401 μs |   2,544.8885 μs |      - |      - |       47504 B |
| DateScalar                        |     7,459.2430 μs |     6,709.9362 μs |     367.7942 μs |      - |      - |       31346 B |
| JsonScalarRead                    |     7,349.9333 μs |     3,781.1823 μs |     207.2594 μs |      - |      - |       31551 B |
| JsonPathRead                      |     8,961.6365 μs |    14,212.4131 μs |     779.0303 μs |      - |      - |       31623 B |
| ParseJsonExtract                  |         0.2486 μs |         0.1225 μs |       0.0067 μs | 0.0634 |      - |         800 B |
| JsonInsertCast                    |     7,125.0336 μs |    12,744.3863 μs |     698.5628 μs |      - |      - |       31432 B |
| TempTableCreateAndUse             |   372,310.3333 μs | 1,110,577.4682 μs |  60,874.4988 μs |      - |      - |       39464 B |
| TempTableCrossConnectionIsolation |   348,280.8333 μs |   548,316.4239 μs |  30,055.0735 μs |      - |      - |       54240 B |
| ResetVolatileData                 |     4,805.1646 μs |     6,435.4349 μs |     352.7479 μs |      - |      - |       12009 B |
| ResetAllVolatileData              |     4,527.7326 μs |     7,710.8973 μs |     422.6603 μs |      - |      - |       12009 B |
| ConnectionReopenAfterClose        |     8,860.8042 μs |    13,835.7408 μs |     758.3836 μs |      - |      - |       13538 B |
| FluentSchemaBuild                 |         0.0223 μs |         0.0080 μs |       0.0004 μs | 0.0172 |      - |         216 B |
| FluentSeed100                     |         2.4423 μs |         1.1872 μs |       0.0651 μs | 0.6371 | 0.0153 |        8040 B |
| FluentSeed1000                    |        25.1747 μs |         4.7284 μs |       0.2592 μs | 6.3782 | 1.1902 |       80040 B |
| FluentScenarioCompose             |         0.6195 μs |         0.4181 μs |       0.0229 μs | 0.1049 |      - |        1320 B |
| SchemaSnapshotExport              |     4,882.1518 μs |     4,526.4816 μs |     248.1117 μs |      - |      - |       12008 B |
| SchemaSnapshotToJson              |     5,035.1277 μs |     9,270.4579 μs |     508.1451 μs |      - |      - |       12128 B |
| SchemaSnapshotLoadJson            |         0.1425 μs |         0.0447 μs |       0.0025 μs | 0.0293 |      - |         368 B |
| SchemaSnapshotApply               |     4,738.3849 μs |    11,754.3411 μs |     644.2951 μs |      - |      - |       16070 B |
| SchemaSnapshotRoundTrip           |     4,691.5417 μs |     9,755.3445 μs |     534.7234 μs |      - |      - |       12437 B |
| SchemaSnapshotCompare             |     4,780.4563 μs |     9,375.4882 μs |     513.9021 μs |      - |      - |       12352 B |
| TemporalCurrentTimestamp          |     6,173.3482 μs |     1,118.4519 μs |      61.3061 μs |      - |      - |       31303 B |
| TemporalDateAdd                   |     5,888.6335 μs |     2,187.1677 μs |     119.8860 μs |      - |      - |       31359 B |
| TemporalNowWhere                  |   320,597.3000 μs |   171,699.5404 μs |   9,411.4312 μs |      - |      - |       42344 B |
| TemporalNowOrderBy                |   342,079.0167 μs |   606,184.7906 μs |  33,227.0340 μs |      - |      - |       42336 B |
| SavepointCreate                   |     6,295.9387 μs |     8,000.4782 μs |     438.5332 μs |      - |      - |       14796 B |
| RollbackToSavepoint               |   293,015.8333 μs |   337,928.5937 μs |  18,523.0066 μs |      - |      - |       46968 B |
| ReleaseSavepoint                  |     7,047.2281 μs |     7,236.2879 μs |     396.6454 μs |      - |      - |       17102 B |
| NestedSavepointFlow               |   305,696.8000 μs |   163,703.4202 μs |   8,973.1369 μs |      - |      - |       54496 B |
| TempTableRollback                 |   296,235.5667 μs |   367,504.4251 μs |  20,144.1577 μs |      - |      - |       27836 B |
| TransactionCommit                 |   306,936.0000 μs |   106,900.1807 μs |   5,859.5596 μs |      - |      - |       39912 B |
| TransactionRollback               |   273,592.4500 μs |    53,520.4978 μs |   2,933.6391 μs |      - |      - |       39496 B |
