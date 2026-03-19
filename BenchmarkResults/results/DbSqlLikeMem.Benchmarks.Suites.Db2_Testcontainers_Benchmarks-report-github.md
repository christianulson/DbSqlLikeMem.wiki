```

BenchmarkDotNet v0.15.8, Windows 11 (10.0.26200.8037/25H2/2025Update/HudsonValley2)
Intel Core Ultra 9 285H 2.90GHz, 1 CPU, 16 logical and 16 physical cores
.NET SDK 10.0.201
  [Host] : .NET 8.0.25 (8.0.25, 8.0.2526.11203), X64 RyuJIT x86-64-v3

Job=InProcess-PreProvisioned  Toolchain=InProcessNoEmitToolchain  IterationCount=3  
LaunchCount=1  RunStrategy=Throughput  WarmupCount=1  

```
| Method                            | Mean [μs]         | Error [μs]        | StdDev [μs]     | Gen0   | Gen1   | Allocated [B] |
|---------------------------------- |------------------:|------------------:|----------------:|-------:|-------:|--------------:|
| CteSimple                         |   745,096.1333 μs |   436,316.8651 μs |  23,915.9998 μs |      - |      - |       48296 B |
| WindowRowNumber                   |   704,686.0000 μs |   133,078.8150 μs |   7,294.4989 μs |      - |      - |       53176 B |
| WindowLag                         |   614,156.6000 μs |   221,423.5774 μs |  12,136.9735 μs |      - |      - |       53360 B |
| SelectExistsPredicate             | 1,114,739.7667 μs |   419,158.1263 μs |  22,975.4714 μs |      - |      - |       65456 B |
| SelectCorrelatedCount             | 1,125,424.5000 μs | 1,166,982.1276 μs |  63,966.2285 μs |      - |      - |       65320 B |
| GroupByHaving                     | 1,362,502.0000 μs | 2,019,485.3165 μs | 110,694.8051 μs |      - |      - |       65664 B |
| UnionAllProjection                |   834,287.4667 μs |   689,552.1195 μs |  37,796.6786 μs |      - |      - |       51056 B |
| DistinctProjection                |   749,895.8667 μs | 1,272,552.1365 μs |  69,752.8769 μs |      - |      - |       52920 B |
| MultiJoinAggregate                | 1,113,261.9667 μs | 1,240,089.5972 μs |  67,973.4956 μs |      - |      - |       65576 B |
| SelectScalarSubquery              | 1,291,875.0000 μs | 1,129,698.7020 μs |  61,922.5981 μs |      - |      - |       97328 B |
| SelectInSubquery                  | 1,610,440.4333 μs | 1,942,833.0233 μs | 106,493.2342 μs |      - |      - |       65456 B |
| CrossApplyProjection              | 1,385,752.0667 μs | 1,495,148.6504 μs |  81,954.1430 μs |      - |      - |       65648 B |
| OuterApplyProjection              | 1,471,042.5000 μs | 2,114,618.6728 μs | 115,909.3854 μs |      - |      - |       65336 B |
| ParseSimpleSelect                 |         0.2639 μs |         0.1786 μs |       0.0098 μs | 0.0286 |      - |         360 B |
| ParseComplexJoin                  |         0.7045 μs |         0.2077 μs |       0.0114 μs | 0.1736 |      - |        2184 B |
| ParseInsertReturning              |         0.3422 μs |         0.1238 μs |       0.0068 μs | 0.0825 |      - |        1040 B |
| ParseOnConflictDoUpdate           |         0.4878 μs |         0.2733 μs |       0.0150 μs | 0.1287 |      - |        1616 B |
| ParseAutoDialectTopLimitFetch     |         0.3500 μs |         0.1919 μs |       0.0105 μs | 0.0515 |      - |         648 B |
| PivotCount                        |   600,132.9000 μs |   695,687.0490 μs |  38,132.9548 μs |      - |      - |       55248 B |
| ReturningInsert                   |   603,720.5667 μs | 1,834,661.1517 μs | 100,563.9689 μs |      - |      - |       48088 B |
| ReturningUpdate                   |   574,240.7333 μs |   275,010.8174 μs |  15,074.2709 μs |      - |      - |       50760 B |
| MergeBasic                        |   570,110.4333 μs |   537,330.3783 μs |  29,452.8913 μs |      - |      - |       51832 B |
| PartitionPruningSelect            |   670,256.3333 μs |   651,109.0710 μs |  35,689.4854 μs |      - |      - |      100840 B |
| InsertBatch10                     |   576,930.6000 μs |   271,000.9317 μs |  14,854.4756 μs |      - |      - |       70904 B |
| BatchInsert10                     |   564,555.9333 μs | 1,145,582.4482 μs |  62,793.2398 μs |      - |      - |       49864 B |
| BatchInsert100                    |   668,250.8667 μs | 2,372,003.8807 μs | 130,017.5372 μs |      - |      - |       79720 B |
| BatchMixedReadWrite               |   698,278.4333 μs | 4,039,918.4030 μs | 221,441.5607 μs |      - |      - |       53384 B |
| BatchScalar                       |   516,113.1667 μs |   362,059.7968 μs |  19,845.7193 μs |      - |      - |       69840 B |
| BatchNonQuery                     |   666,370.1000 μs | 3,895,661.5603 μs | 213,534.3563 μs |      - |      - |       55352 B |
| BatchReaderMultiResult            |   732,807.2333 μs | 1,017,466.0683 μs |  55,770.7487 μs |      - |      - |       73984 B |
| BatchTransactionControl           |   621,858.7333 μs | 1,595,343.1650 μs |  87,446.1425 μs |      - |      - |       30512 B |
| ParseMultiStatementBatch          |         0.7066 μs |         0.5832 μs |       0.0320 μs | 0.1974 |      - |        2488 B |
| RowCountInBatch                   |   634,634.0333 μs | 1,048,090.7305 μs |  57,449.3898 μs |      - |      - |       54632 B |
| ConnectionOpen                    |     9,140.4487 μs |     8,907.9769 μs |     488.2763 μs |      - |      - |       12173 B |
| CreateSchema                      | 1,255,323.1667 μs | 2,650,196.1362 μs | 145,266.1935 μs |      - |      - |       29056 B |
| InsertSingle                      |   624,951.7000 μs | 1,224,836.6919 μs |  67,137.4324 μs |      - |      - |       52496 B |
| InsertBatch100                    | 1,306,649.5667 μs | 1,245,458.6733 μs |  68,267.7928 μs |      - |      - |      300608 B |
| InsertBatch100Parallel            | 1,192,582.6000 μs | 3,032,465.5434 μs | 166,219.6697 μs |      - |      - |     1759552 B |
| SelectByPk                        |   843,250.9667 μs | 2,526,059.0188 μs | 138,461.8192 μs |      - |      - |       48264 B |
| SelectJoin                        | 1,418,763.9667 μs | 5,674,461.2733 μs | 311,036.3713 μs |      - |      - |       57736 B |
| UpdateByPk                        |   457,575.5667 μs |   368,050.7011 μs |  20,174.1009 μs |      - |      - |       50552 B |
| DeleteByPk                        |   806,349.4000 μs | 2,862,965.9754 μs | 156,928.8264 μs |      - |      - |       53016 B |
| RowCountAfterInsert               |   439,152.9000 μs |   491,225.6833 μs |  26,925.7374 μs |      - |      - |       27880 B |
| RowCountAfterUpdate               |   486,960.3333 μs |   632,186.4411 μs |  34,652.2722 μs |      - |      - |       30368 B |
| RowCountAfterSelect               |   491,367.1000 μs |   976,186.9341 μs |  53,508.1001 μs |      - |      - |       51344 B |
| ExecutionPlan                     |   515,191.0667 μs |   600,787.8741 μs |  32,931.2108 μs |      - |      - |       50424 B |
| ExecutionPlanSelect               |   459,415.3667 μs |   218,283.2239 μs |  11,964.8401 μs |      - |      - |       50424 B |
| ExecutionPlanJoin                 |   947,932.3667 μs |   566,034.5471 μs |  31,026.2636 μs |      - |      - |       57432 B |
| ExecutionPlanDml                  |   478,360.4333 μs |   129,428.6114 μs |   7,094.4190 μs |      - |      - |       30088 B |
| DebugTraceSelect                  |   520,360.2000 μs | 2,354,169.3240 μs | 129,039.9650 μs |      - |      - |       50536 B |
| DebugTraceBatch                   |   456,404.0000 μs | 1,358,452.0739 μs |  74,461.3424 μs |      - |      - |       32856 B |
| DebugTraceJson                    |         0.3544 μs |         0.0335 μs |       0.0018 μs | 0.0367 |      - |         464 B |
| LastExecutionPlansHistory         |   455,986.8333 μs | 1,046,958.8209 μs |  57,387.3460 μs |      - |      - |       69344 B |
| Upsert                            |   453,007.0667 μs |   572,721.6056 μs |  31,392.8039 μs |      - |      - |       51624 B |
| StringAggregate                   |   490,867.4000 μs | 1,368,671.1691 μs |  75,021.4855 μs |      - |      - |       57616 B |
| DateScalar                        |    12,983.4464 μs |    26,868.0018 μs |   1,472.7258 μs |      - |      - |       31429 B |
| StringAggregateOrdered            |   487,625.8333 μs |   899,825.4562 μs |  49,322.4698 μs |      - |      - |       53368 B |
| StringAggregateDistinct           |   388,259.8000 μs |   722,795.5050 μs |  39,618.8608 μs |      - |      - |       53568 B |
| StringAggregateCustomSeparator    |   407,539.2667 μs |   537,992.2198 μs |  29,489.1691 μs |      - |      - |       50648 B |
| StringAggregateLargeGroup         |   614,017.4000 μs |   822,136.2024 μs |  45,064.0596 μs |      - |      - |      174128 B |
| ParseStringAggregateWithinGroup   |         0.3500 μs |         0.1066 μs |       0.0058 μs | 0.0911 |      - |        1144 B |
| SequenceNextValue                 |    46,015.5939 μs |    68,342.5705 μs |   3,746.0869 μs |      - |      - |       36172 B |
| JsonScalarRead                    |    10,792.4495 μs |       722.9862 μs |      39.6293 μs |      - |      - |       31733 B |
| JsonPathRead                      |    12,680.3422 μs |    35,135.2695 μs |   1,925.8827 μs |      - |      - |       31724 B |
| ParseJsonExtract                  |         0.2677 μs |         0.2065 μs |       0.0113 μs | 0.0634 |      - |         800 B |
| JsonInsertCast                    |     9,969.6589 μs |     5,026.2366 μs |     275.5050 μs |      - |      - |       31557 B |
| TempTableCreateAndUse             |   557,909.2000 μs |   867,298.1334 μs |  47,539.5375 μs |      - |      - |       47856 B |
| TempTableCrossConnectionIsolation |   724,384.1000 μs | 1,790,497.0890 μs |  98,143.1876 μs |      - |      - |       60336 B |
| ResetVolatileData                 |    10,553.3448 μs |     3,653.5078 μs |     200.2611 μs |      - |      - |       12110 B |
| ResetAllVolatileData              |     8,029.7362 μs |    11,523.0012 μs |     631.6146 μs |      - |      - |       12111 B |
| ConnectionReopenAfterClose        |    15,239.2469 μs |    20,127.1147 μs |   1,103.2351 μs |      - |      - |       13760 B |
| FluentSchemaBuild                 |         0.0273 μs |         0.0162 μs |       0.0009 μs | 0.0172 |      - |         216 B |
| FluentSeed100                     |         3.5677 μs |         5.8988 μs |       0.3233 μs | 0.6371 | 0.0153 |        8040 B |
| FluentSeed1000                    |        39.8464 μs |        20.1829 μs |       1.1063 μs | 6.3477 | 1.1597 |       80040 B |
| FluentScenarioCompose             |         0.8564 μs |         0.1114 μs |       0.0061 μs | 0.1049 |      - |        1320 B |
| SchemaSnapshotExport              |     6,743.3038 μs |     3,242.1746 μs |     177.7145 μs |      - |      - |       12091 B |
| SchemaSnapshotToJson              |     9,718.0888 μs |    18,842.5061 μs |   1,032.8213 μs |      - |      - |       12299 B |
| SchemaSnapshotLoadJson            |         0.2271 μs |         0.2753 μs |       0.0151 μs | 0.0291 |      - |         368 B |
| SchemaSnapshotApply               |     7,137.4630 μs |     9,405.7887 μs |     515.5630 μs |      - |      - |       16560 B |
| SchemaSnapshotRoundTrip           |     7,126.5154 μs |     3,390.0853 μs |     185.8220 μs |      - |      - |       12616 B |
| SchemaSnapshotCompare             |     7,190.9354 μs |     7,901.7639 μs |     433.1223 μs |      - |      - |       12726 B |
| TemporalCurrentTimestamp          |     9,244.6531 μs |     7,184.9755 μs |     393.8328 μs |      - |      - |       31428 B |
| TemporalDateAdd                   |    10,004.2432 μs |     9,441.5821 μs |     517.5250 μs |      - |      - |       31485 B |
| TemporalNowWhere                  |   350,269.5333 μs |   232,785.8683 μs |  12,759.7790 μs |      - |      - |       48048 B |
| TemporalNowOrderBy                |   370,381.0333 μs |   127,080.7604 μs |   6,965.7253 μs |      - |      - |       55392 B |
| TransactionCommit                 |   365,460.0667 μs |   267,775.8614 μs |  14,677.6986 μs |      - |      - |       48040 B |
| TransactionRollback               |   359,377.1333 μs |   174,813.9196 μs |   9,582.1409 μs |      - |      - |       48536 B |
| SavepointCreate                   |     9,810.8263 μs |     3,129.9663 μs |     171.5640 μs |      - |      - |       14899 B |
| RollbackToSavepoint               |   348,644.6000 μs |   397,447.4221 μs |  21,785.4344 μs |      - |      - |       55408 B |
| ReleaseSavepoint                  |    10,196.0701 μs |     7,662.8962 μs |     420.0292 μs |      - |      - |       17203 B |
| NestedSavepointFlow               |   370,058.2667 μs |   534,569.5764 μs |  29,301.5624 μs |      - |      - |       62704 B |
| TempTableRollback                 |   341,150.4333 μs |    88,435.7259 μs |   4,847.4606 μs |      - |      - |       30920 B |
