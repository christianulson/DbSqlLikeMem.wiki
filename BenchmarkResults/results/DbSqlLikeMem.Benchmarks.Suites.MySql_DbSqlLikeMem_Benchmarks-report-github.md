```

BenchmarkDotNet v0.15.8, Windows 11 (10.0.26200.8037/25H2/2025Update/HudsonValley2)
Intel Core Ultra 9 285H 2.90GHz, 1 CPU, 16 logical and 16 physical cores
.NET SDK 10.0.201
  [Host] : .NET 8.0.25 (8.0.25, 8.0.2526.11203), X64 RyuJIT x86-64-v3

Job=InProcess-PreProvisioned  Toolchain=InProcessNoEmitToolchain  IterationCount=3  
LaunchCount=1  RunStrategy=Throughput  WarmupCount=1  

```
| Method                            | Mean [μs]     | Error [μs]  | StdDev [μs] | Gen0     | Gen1     | Allocated [B] |
|---------------------------------- |--------------:|------------:|------------:|---------:|---------:|--------------:|
| CteSimple                         |    72.3904 μs |  47.0463 μs |   2.5788 μs |   8.7891 |   4.3945 |      110558 B |
| WindowRowNumber                   |   112.4393 μs |  38.5157 μs |   2.1112 μs |  13.0615 |   6.4697 |      165022 B |
| WindowLag                         |   114.6582 μs |  11.4739 μs |   0.6289 μs |  13.0615 |   6.4697 |      164574 B |
| SelectExistsPredicate             |   177.8001 μs |  95.0703 μs |   5.2111 μs |  20.2637 |  10.0098 |      254405 B |
| SelectCorrelatedCount             |   186.9783 μs | 122.9538 μs |   6.7395 μs |  20.9961 |  10.4980 |      263699 B |
| GroupByHaving                     |   202.3982 μs |  46.2246 μs |   2.5337 μs |  21.9727 |  10.9863 |      276280 B |
| UnionAllProjection                |    78.1447 μs |   5.3649 μs |   0.2941 μs |   9.7656 |   4.8828 |      122808 B |
| DistinctProjection                |   102.6650 μs |  44.8206 μs |   2.4568 μs |  11.7188 |   5.8594 |      147171 B |
| MultiJoinAggregate                |   195.5388 μs |  44.1995 μs |   2.4227 μs |  22.2168 |  10.9863 |      280772 B |
| SelectScalarSubquery              |   293.8510 μs | 403.4898 μs |  22.1166 μs |  21.4844 |   5.3711 |      273513 B |
| SelectInSubquery                  |   341.2525 μs | 687.2934 μs |  37.6729 μs |  24.4141 |   7.8125 |      308391 B |
| CrossApplyProjection              |   244.3297 μs |  99.0669 μs |   5.4302 μs |  26.1230 |  12.9395 |      330479 B |
| OuterApplyProjection              |   249.1619 μs | 242.8865 μs |  13.3134 μs |  26.3672 |  13.1836 |      332335 B |
| ParseSimpleSelect                 |     0.1436 μs |   0.0126 μs |   0.0007 μs |   0.0286 |        - |         360 B |
| ParseComplexJoin                  |     0.4911 μs |   0.1703 μs |   0.0093 μs |   0.1736 |        - |        2184 B |
| ParseInsertReturning              |     0.3024 μs |   0.1397 μs |   0.0077 μs |   0.0825 |        - |        1040 B |
| ParseOnConflictDoUpdate           |     0.3927 μs |   0.1023 μs |   0.0056 μs |   0.1287 |        - |        1616 B |
| ParseAutoDialectTopLimitFetch     |     0.2324 μs |   0.1003 μs |   0.0055 μs |   0.0515 |        - |         648 B |
| PivotCount                        |   123.2917 μs |  53.1046 μs |   2.9108 μs |  12.8174 |   6.3477 |      162112 B |
| ReturningInsert                   |    34.4883 μs |   6.7283 μs |   0.3688 μs |   4.5776 |   2.2583 |       58056 B |
| ReturningUpdate                   |    92.1689 μs |  58.8835 μs |   3.2276 μs |  10.1318 |   5.0049 |      127903 B |
| MergeBasic                        |    73.5326 μs |  24.7585 μs |   1.3571 μs |   9.1553 |   4.5166 |      115983 B |
| PartitionPruningSelect            |   365.7759 μs |  40.4582 μs |   2.2177 μs |  40.0391 |  20.0195 |      508154 B |
| InsertBatch10                     |   156.4269 μs |  53.7345 μs |   2.9454 μs |  19.0430 |   9.5215 |      239552 B |
| BatchInsert10                     |    85.7449 μs |  23.7339 μs |   1.3009 μs |   5.9814 |   5.8594 |      124224 B |
| BatchInsert100                    |   840.6676 μs | 630.3720 μs |  34.5528 μs |   9.7656 |   4.8828 |      766745 B |
| BatchMixedReadWrite               |   110.2901 μs |  37.9077 μs |   2.0778 μs |  12.0850 |   5.9814 |      152094 B |
| BatchScalar                       |    75.1716 μs |  48.3297 μs |   2.6491 μs |   9.3994 |   4.6387 |      118798 B |
| BatchNonQuery                     |   117.3904 μs |  47.5333 μs |   2.6055 μs |  12.5732 |   6.2256 |      158887 B |
| BatchReaderMultiResult            |    69.6780 μs |  22.7558 μs |   1.2473 μs |   9.1553 |   4.5166 |      115470 B |
| BatchTransactionControl           |    42.9809 μs |  11.5777 μs |   0.6346 μs |   5.7983 |   2.8687 |       73232 B |
| ParseMultiStatementBatch          |     0.6046 μs |   0.4275 μs |   0.0234 μs |   0.1974 |        - |        2488 B |
| RowCountInBatch                   |    50.4581 μs |  12.2321 μs |   0.6705 μs |   6.1646 |   3.0518 |       77875 B |
| ConnectionOpen                    |     3.2793 μs |   1.1991 μs |   0.0657 μs |   1.4114 |   0.0725 |       17752 B |
| CreateSchema                      |    23.4199 μs |  13.8753 μs |   0.7606 μs |   3.2654 |   1.0681 |       41292 B |
| InsertSingle                      |    36.7385 μs |  40.9984 μs |   2.2473 μs |   4.5776 |   2.2583 |       58046 B |
| InsertBatch100                    | 1,442.6738 μs | 717.1606 μs |  39.3100 μs | 164.0625 |  82.0313 |     2063882 B |
| InsertBatch100Parallel            | 2,581.1048 μs | 520.5215 μs |  28.5315 μs | 261.7188 | 195.3125 |     3885591 B |
| SelectByPk                        |    53.3186 μs |   9.2927 μs |   0.5094 μs |   6.9580 |   3.4790 |       87918 B |
| SelectJoin                        |   143.0963 μs |  57.6654 μs |   3.1608 μs |  14.4043 |   7.0801 |      182493 B |
| UpdateByPk                        |    95.2269 μs |   4.5633 μs |   0.2501 μs |  10.1318 |        - |      127905 B |
| DeleteByPk                        |    77.2779 μs |  28.4948 μs |   1.5619 μs |   9.0332 |   4.5166 |      113424 B |
| RowCountAfterInsert               |    27.3104 μs |  14.9426 μs |   0.8191 μs |   3.9978 |   1.9836 |       50328 B |
| RowCountAfterUpdate               |    64.6731 μs |  33.6917 μs |   1.8468 μs |   7.0801 |   3.5400 |       90312 B |
| RowCountAfterSelect               |    56.8832 μs |  16.6719 μs |   0.9138 μs |   8.1787 |   4.0894 |      102610 B |
| ExecutionPlan                     |    50.7450 μs |  10.2398 μs |   0.5613 μs |   6.9580 |   3.4790 |       87938 B |
| ExecutionPlanSelect               |    51.9449 μs |   9.8252 μs |   0.5385 μs |   6.9580 |   3.4790 |       87928 B |
| ExecutionPlanJoin                 |   102.1698 μs |  49.9632 μs |   2.7387 μs |  11.3525 |   5.6152 |      143155 B |
| ExecutionPlanDml                  |    28.8158 μs |  21.4085 μs |   1.1735 μs |   3.9978 |   1.9836 |       50328 B |
| DebugTraceSelect                  |    49.6682 μs |  23.2873 μs |   1.2765 μs |   6.9580 |   3.4790 |       88038 B |
| DebugTraceBatch                   |    41.1516 μs |   6.1906 μs |   0.3393 μs |   5.6152 |   2.8076 |       70652 B |
| DebugTraceJson                    |     0.3067 μs |   0.1647 μs |   0.0090 μs |   0.0367 |        - |         464 B |
| LastExecutionPlansHistory         |    57.8077 μs |  39.4807 μs |   2.1641 μs |   7.5684 |   3.7842 |       95667 B |
| Upsert                            |    72.4147 μs |  15.3331 μs |   0.8405 μs |   9.1553 |   4.5166 |      115992 B |
| StringAggregate                   |    79.9935 μs |  35.0251 μs |   1.9198 μs |  10.1318 |   5.0049 |      128120 B |
| DateScalar                        |     5.0176 μs |   6.6582 μs |   0.3650 μs |   1.7624 |   0.0916 |       22160 B |
| StringAggregateOrdered            |    97.6266 μs |  35.1947 μs |   1.9291 μs |  11.4746 |   5.7373 |      145344 B |
| StringAggregateDistinct           |   109.3928 μs |  11.7082 μs |   0.6418 μs |  13.0615 |   6.4697 |      164120 B |
| StringAggregateCustomSeparator    |    80.2851 μs |  30.7488 μs |   1.6854 μs |   9.7656 |   4.8828 |      122560 B |
| StringAggregateLargeGroup         |   787.6796 μs |  25.9866 μs |   1.4244 μs |  90.8203 |  44.9219 |     1151593 B |
| ParseStringAggregateWithinGroup   |     0.2969 μs |   0.1938 μs |   0.0106 μs |   0.0911 |        - |        1144 B |
| JsonScalarRead                    |    58.8873 μs | 225.6597 μs |  12.3692 μs |   4.4556 |   0.3662 |       55944 B |
| JsonPathRead                      |    40.4163 μs |  57.8601 μs |   3.1715 μs |   4.5166 |   0.3662 |       56816 B |
| ParseJsonExtract                  |     0.2719 μs |   0.2070 μs |   0.0113 μs |   0.0634 |        - |         800 B |
| JsonInsertCast                    |    35.5132 μs |  19.3065 μs |   1.0583 μs |   4.3945 |   0.3052 |       55760 B |
| TempTableCreateAndUse             |    33.8414 μs |  14.5607 μs |   0.7981 μs |   3.7231 |   1.8311 |       46712 B |
| TempTableCrossConnectionIsolation |    31.5223 μs |   5.5527 μs |   0.3044 μs |   4.5166 |   2.2583 |       57096 B |
| ResetVolatileData                 |     4.4224 μs |   7.3364 μs |   0.4021 μs |   1.4114 |   0.0687 |       17753 B |
| ResetAllVolatileData              |     5.1346 μs |   2.1527 μs |   0.1180 μs |   1.4191 |   0.0763 |       17808 B |
| ConnectionReopenAfterClose        |     4.5340 μs |   0.4856 μs |   0.0266 μs |   1.4114 |   0.0687 |       17800 B |
| FluentSchemaBuild                 |     0.0381 μs |   0.0373 μs |   0.0020 μs |   0.0172 |        - |         216 B |
| FluentSeed100                     |     5.1201 μs |   5.8580 μs |   0.3211 μs |   0.6332 |   0.0153 |        8040 B |
| FluentSeed1000                    |    43.3656 μs |  32.1063 μs |   1.7599 μs |   6.3477 |   1.1597 |       80040 B |
| FluentScenarioCompose             |     1.0835 μs |   1.3205 μs |   0.0724 μs |   0.1049 |        - |        1320 B |
| SchemaSnapshotExport              |     5.3756 μs |   5.5463 μs |   0.3040 μs |   1.5335 |   0.0763 |       19288 B |
| SchemaSnapshotToJson              |     6.7011 μs |   8.4321 μs |   0.4622 μs |   1.5869 |   0.0839 |       19920 B |
| SchemaSnapshotLoadJson            |     0.2929 μs |   0.3759 μs |   0.0206 μs |   0.0291 |        - |         368 B |
| SchemaSnapshotApply               |     8.0184 μs |   8.5610 μs |   0.4693 μs |   1.7242 |   0.0916 |       21706 B |
| SchemaSnapshotRoundTrip           |     8.5912 μs |   5.8776 μs |   0.3222 μs |   1.6479 |   0.0763 |       20680 B |
| SchemaSnapshotCompare             |     9.7275 μs |   4.9968 μs |   0.2739 μs |   1.7548 |   0.0916 |       22113 B |
| TemporalCurrentTimestamp          |     8.1215 μs |   2.3791 μs |   0.1304 μs |   1.7548 |   0.0916 |       22160 B |
| TemporalDateAdd                   |    32.0430 μs |  15.8898 μs |   0.8710 μs |   4.0283 |   0.3052 |       50808 B |
| TemporalNowWhere                  |    67.0893 μs |  78.8039 μs |   4.3195 μs |   5.0049 |   2.4414 |       63560 B |
| TemporalNowOrderBy                |   109.8462 μs |  43.8442 μs |   2.4032 μs |   9.1553 |   4.5166 |      114920 B |
| TransactionCommit                 |    53.8112 μs |  52.5203 μs |   2.8788 μs |   4.7607 |   2.3804 |       60264 B |
| TransactionRollback               |    69.6197 μs | 107.5860 μs |   5.8972 μs |   4.7607 |   2.3193 |       60472 B |
| SavepointCreate                   |     7.0058 μs |   5.4235 μs |   0.2973 μs |   1.5411 |   0.0763 |       19464 B |
| RollbackToSavepoint               |    94.2773 μs | 129.8712 μs |   7.1187 μs |   6.5918 |   3.2959 |       83936 B |
| ReleaseSavepoint                  |     7.5862 μs |   6.4922 μs |   0.3559 μs |   1.6327 |   0.0763 |       20648 B |
| NestedSavepointFlow               |   119.5497 μs | 142.3508 μs |   7.8027 μs |   8.5449 |   4.1504 |      107417 B |
| TempTableRollback                 |    66.5397 μs |  19.6081 μs |   1.0748 μs |   5.4932 |   2.6855 |       69488 B |
