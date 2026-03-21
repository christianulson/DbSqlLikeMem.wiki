```

BenchmarkDotNet v0.15.8, Windows 11 (10.0.26200.8037/25H2/2025Update/HudsonValley2)
Intel Core Ultra 9 285H 2.90GHz, 1 CPU, 16 logical and 16 physical cores
.NET SDK 10.0.201
  [Host] : .NET 8.0.25 (8.0.25, 8.0.2526.11203), X64 RyuJIT x86-64-v3

Job=InProcess-PreProvisioned  Toolchain=InProcessNoEmitToolchain  IterationCount=3  
LaunchCount=1  RunStrategy=Throughput  WarmupCount=1  

```
| Method                            | Mean [μs]     | Error [μs]    | StdDev [μs] | Gen0     | Gen1     | Allocated [B] |
|---------------------------------- |--------------:|--------------:|------------:|---------:|---------:|--------------:|
| CteSimple                         |   154.7231 μs |   614.1471 μs |  33.6635 μs |   9.7656 |   4.8828 |      122657 B |
| WindowRowNumber                   |   119.0646 μs |    38.8726 μs |   2.1307 μs |  15.1367 |   7.5684 |      191495 B |
| WindowLag                         |   120.5823 μs |   101.3109 μs |   5.5532 μs |  14.7705 |   7.3242 |      186534 B |
| SelectExistsPredicate             |   176.9629 μs |    94.5779 μs |   5.1841 μs |  21.7285 |        - |      275005 B |
| SelectCorrelatedCount             |   184.6439 μs |    73.6921 μs |   4.0393 μs |  22.7051 |  11.2305 |      287530 B |
| GroupByHaving                     |   196.2688 μs |    54.8840 μs |   3.0084 μs |  23.9258 |  11.9629 |      300493 B |
| UnionAllProjection                |    76.6538 μs |    28.5268 μs |   1.5637 μs |  10.4980 |   5.2490 |      132748 B |
| DistinctProjection                |    98.2392 μs |    51.2080 μs |   2.8069 μs |  12.9395 |   6.4697 |      163464 B |
| MultiJoinAggregate                |   197.3532 μs |   134.9958 μs |   7.3996 μs |  24.1699 |  11.9629 |      304661 B |
| SelectScalarSubquery              |   789.6271 μs |   729.5268 μs |  39.9878 μs |  17.5781 |   7.8125 |      235486 B |
| SelectInSubquery                  |   264.4616 μs |   152.7137 μs |   8.3708 μs |  23.9258 |   5.8594 |      307429 B |
| CrossApplyProjection              |   247.2044 μs |   204.9849 μs |  11.2359 μs |  28.3203 |  14.1602 |      360656 B |
| OuterApplyProjection              |   231.7693 μs |    36.3371 μs |   1.9918 μs |  28.8086 |  14.4043 |      362547 B |
| ParseSimpleSelect                 |     0.1325 μs |     0.0464 μs |   0.0025 μs |   0.0286 |        - |         360 B |
| ParseComplexJoin                  |     0.6266 μs |     1.2128 μs |   0.0665 μs |   0.1736 |        - |        2184 B |
| ParseInsertReturning              |     0.3432 μs |     0.2790 μs |   0.0153 μs |   0.0825 |        - |        1040 B |
| ParseOnConflictDoUpdate           |     0.4642 μs |     0.2619 μs |   0.0144 μs |   0.1287 |        - |        1616 B |
| ParseAutoDialectTopLimitFetch     |     0.3243 μs |     0.1028 μs |   0.0056 μs |   0.0515 |        - |         648 B |
| PivotCount                        |   191.3606 μs |   405.3640 μs |  22.2194 μs |  15.8691 |   7.8125 |      199695 B |
| ReturningInsert                   |    49.1255 μs |    50.6719 μs |   2.7775 μs |   4.8218 |   2.3804 |       60752 B |
| ReturningUpdate                   |   126.1597 μs |   263.7177 μs |  14.4553 μs |  11.2305 |   5.6152 |      141672 B |
| MergeBasic                        |   189.8219 μs |     5.5170 μs |   0.3024 μs |  14.8926 |   7.3242 |      188945 B |
| PartitionPruningSelect            |   515.8406 μs |   224.6161 μs |  12.3120 μs |  46.8750 |  23.4375 |      595009 B |
| InsertBatch10                     |   209.7075 μs |   100.8867 μs |   5.5299 μs |  20.7520 |  10.2539 |      261056 B |
| BatchInsert10                     |   123.0050 μs |    17.1519 μs |   0.9402 μs |   7.0801 |   6.8359 |      145888 B |
| BatchInsert100                    | 1,049.5429 μs |   233.9749 μs |  12.8250 μs |  19.5313 |   5.8594 |      978513 B |
| BatchMixedReadWrite               |   164.6722 μs |    42.3434 μs |   2.3210 μs |  13.1836 |   6.5918 |      167945 B |
| BatchScalar                       |   101.5314 μs |   137.8610 μs |   7.5566 μs |  10.3760 |   5.1270 |      131216 B |
| BatchNonQuery                     |   131.5514 μs |   238.9791 μs |  13.0992 μs |  13.4277 |   6.5918 |      169080 B |
| BatchReaderMultiResult            |   103.4616 μs |    24.2846 μs |   1.3311 μs |  10.1318 |   5.0049 |      127888 B |
| BatchTransactionControl           |    63.3460 μs |    26.8918 μs |   1.4740 μs |   6.1035 |   3.0518 |       77070 B |
| ParseMultiStatementBatch          |     0.6204 μs |     1.1115 μs |   0.0609 μs |   0.1974 |        - |        2488 B |
| RowCountInBatch                   |    63.4015 μs |    22.3466 μs |   1.2249 μs |   6.5308 |   3.2349 |       82656 B |
| ConnectionOpen                    |     3.7893 μs |     4.1976 μs |   0.2301 μs |   1.4114 |   0.0725 |       17752 B |
| CreateSchema                      |    23.2698 μs |    35.7492 μs |   1.9595 μs |   3.2349 |   0.7935 |       40764 B |
| InsertSingle                      |    46.9122 μs |    20.4980 μs |   1.1236 μs |   4.8218 |   2.3804 |       60752 B |
| InsertBatch100                    | 1,885.4514 μs |   865.5363 μs |  47.4430 μs | 179.6875 |  89.8438 |     2273323 B |
| InsertBatch100Parallel            | 2,994.2763 μs | 1,624.2256 μs |  89.0293 μs | 281.2500 | 187.5000 |     4095117 B |
| SelectByPk                        |    77.6020 μs |    33.3985 μs |   1.8307 μs |   7.6904 |   3.7842 |       97328 B |
| SelectJoin                        |   191.3017 μs |   106.9486 μs |   5.8622 μs |  15.6250 |   7.8125 |      197065 B |
| UpdateByPk                        |   144.2957 μs |    33.6023 μs |   1.8419 μs |  11.2305 |   5.6152 |      141672 B |
| DeleteByPk                        |   108.3540 μs |    16.4709 μs |   0.9028 μs |   9.3994 |   4.6387 |      119248 B |
| RowCountAfterInsert               |    37.8277 μs |    11.5134 μs |   0.6311 μs |   4.1504 |   2.0752 |       52096 B |
| RowCountAfterUpdate               |    86.4020 μs |   165.7438 μs |   9.0850 μs |   7.5684 |   3.7842 |       96430 B |
| RowCountAfterSelect               |    72.1287 μs |   207.4759 μs |  11.3725 μs |   8.4229 |   4.1504 |      106312 B |
| ExecutionPlan                     |    71.5998 μs |   205.3593 μs |  11.2564 μs |   7.6904 |   3.7842 |       97330 B |
| ExecutionPlanSelect               |    75.8444 μs |   185.6503 μs |  10.1761 μs |   7.6904 |   3.7842 |       97330 B |
| ExecutionPlanJoin                 |   154.4239 μs |   166.4145 μs |   9.1217 μs |  12.2070 |   6.1035 |      154628 B |
| ExecutionPlanDml                  |    34.0711 μs |    96.0319 μs |   5.2638 μs |   4.1504 |   2.0752 |       52099 B |
| DebugTraceSelect                  |    71.4300 μs |   148.1753 μs |   8.1220 μs |   7.7515 |   3.8452 |       97438 B |
| DebugTraceBatch                   |    53.8602 μs |    65.1161 μs |   3.5692 μs |   5.9204 |   2.9297 |       74501 B |
| DebugTraceJson                    |     0.4067 μs |     0.7952 μs |   0.0436 μs |   0.0362 |        - |         456 B |
| LastExecutionPlansHistory         |    80.7476 μs |   373.4874 μs |  20.4721 μs |   8.4229 |   4.1504 |      105996 B |
| Upsert                            |   180.8965 μs |   378.2910 μs |  20.7354 μs |  14.8926 |   7.3242 |      188945 B |
| StringAggregate                   |   179.0554 μs |   195.1409 μs |  10.6963 μs |  15.8691 |   7.8125 |      201193 B |
| DateScalar                        |   491.2734 μs |   551.4909 μs |  30.2291 μs |   2.9297 |        - |       43815 B |
| StringAggregateOrdered            |   178.1286 μs |   315.9855 μs |  17.3202 μs |  15.8691 |   7.8125 |      201193 B |
| StringAggregateDistinct           |   210.4399 μs |    58.1653 μs |   3.1882 μs |  17.8223 |   8.7891 |      225968 B |
| StringAggregateCustomSeparator    |   177.7028 μs |   271.7451 μs |  14.8953 μs |  13.9160 |   6.8359 |      176312 B |
| StringAggregateLargeGroup         | 1,107.4979 μs | 1,145.5188 μs |  62.7898 μs | 103.5156 |  50.7813 |     1305596 B |
| ParseStringAggregateWithinGroup   |     0.3839 μs |     0.0722 μs |   0.0040 μs |   0.0911 |        - |        1144 B |
| SequenceNextValue                 |    11.7189 μs |    13.9289 μs |   0.7635 μs |   2.3499 |   0.7782 |       29482 B |
| JsonScalarRead                    |   470.4028 μs |   118.6702 μs |   6.5047 μs |   3.4180 |        - |       44231 B |
| JsonPathRead                      |   468.6501 μs |    41.5682 μs |   2.2785 μs |   3.4180 |        - |       44769 B |
| ParseJsonExtract                  |     0.2441 μs |     0.3069 μs |   0.0168 μs |   0.0637 |        - |         800 B |
| JsonInsertCast                    |   461.5246 μs |    32.2626 μs |   1.7684 μs |   3.4180 |        - |       44620 B |
| TempTableCreateAndUse             |    33.9594 μs |     9.5323 μs |   0.5225 μs |   3.9063 |   1.9531 |       49706 B |
| TempTableCrossConnectionIsolation |    34.3859 μs |    12.9068 μs |   0.7075 μs |   4.6997 |   2.3193 |       59168 B |
| ResetVolatileData                 |     3.3388 μs |     5.7795 μs |   0.3168 μs |   1.4114 |   0.0725 |       17753 B |
| ResetAllVolatileData              |     4.8613 μs |    16.9489 μs |   0.9290 μs |   1.4191 |   0.0763 |       17808 B |
| ConnectionReopenAfterClose        |     4.6791 μs |     4.5486 μs |   0.2493 μs |   1.4114 |   0.0687 |       17800 B |
| FluentSchemaBuild                 |     0.0278 μs |     0.0308 μs |   0.0017 μs |   0.0172 |        - |         216 B |
| FluentSeed100                     |     3.5927 μs |     1.5975 μs |   0.0876 μs |   0.6371 |   0.0153 |        8040 B |
| FluentSeed1000                    |    38.5491 μs |   156.3941 μs |   8.5725 μs |   6.3477 |   1.1597 |       80040 B |
| FluentScenarioCompose             |     0.7545 μs |     0.3414 μs |   0.0187 μs |   0.1049 |        - |        1320 B |
| SchemaSnapshotExport              |     3.9764 μs |    11.3430 μs |   0.6217 μs |   1.5335 |   0.0763 |       19288 B |
| SchemaSnapshotToJson              |     6.0060 μs |     2.4831 μs |   0.1361 μs |   1.5869 |   0.0763 |       19912 B |
| SchemaSnapshotLoadJson            |     0.1653 μs |     0.0929 μs |   0.0051 μs |   0.0293 |        - |         368 B |
| SchemaSnapshotApply               |     5.2546 μs |     4.2676 μs |   0.2339 μs |   1.7242 |   0.0916 |       21706 B |
| SchemaSnapshotRoundTrip           |     5.9057 μs |    12.1178 μs |   0.6642 μs |   1.6403 |   0.0839 |       20672 B |
| SchemaSnapshotCompare             |     6.0949 μs |     3.5829 μs |   0.1964 μs |   1.7548 |   0.0839 |       22096 B |
| TemporalCurrentTimestamp          |   478.1895 μs |   326.6922 μs |  17.9071 μs |   2.9297 |        - |       43888 B |
| TemporalDateAdd                   |   505.2936 μs |   759.3308 μs |  41.6215 μs |   2.9297 |        - |       44240 B |
| TemporalNowWhere                  |    40.5172 μs |    16.3876 μs |   0.8983 μs |   5.5542 |   2.7466 |       70247 B |
| TemporalNowOrderBy                |    79.6136 μs |    27.4094 μs |   1.5024 μs |  10.3760 |   5.1270 |      130310 B |
| TransactionCommit                 |    34.2631 μs |    15.1913 μs |   0.8327 μs |   5.0049 |   2.5024 |       62960 B |
| TransactionRollback               |    35.6777 μs |    18.8400 μs |   1.0327 μs |   5.0049 |   2.5024 |       63168 B |
| SavepointCreate                   |     4.1536 μs |     2.9442 μs |   0.1614 μs |   1.5717 |   0.0839 |       19741 B |
| RollbackToSavepoint               |    51.9718 μs |    22.1594 μs |   1.2146 μs |   7.0801 |   3.5400 |       89056 B |
| ReleaseSavepoint                  |     4.7247 μs |     2.8782 μs |   0.1578 μs |   1.6708 |   0.0916 |       20976 B |
| NestedSavepointFlow               |    72.8068 μs |     5.9330 μs |   0.3252 μs |   9.1553 |   4.5166 |      114960 B |
| TempTableRollback                 |    41.1549 μs |    16.0223 μs |   0.8782 μs |   5.9204 |   2.9297 |       74829 B |
