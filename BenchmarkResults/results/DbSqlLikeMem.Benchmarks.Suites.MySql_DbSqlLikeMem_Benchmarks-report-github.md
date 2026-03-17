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
| CteSimple                         |    48.6992 μs |    18.1248 μs |   0.9935 μs |   8.3618 |   4.1504 |      - |      105004 B |
| WindowRowNumber                   |    83.2249 μs |    30.4937 μs |   1.6715 μs |  12.5732 |   6.2256 |      - |      158166 B |
| WindowLag                         |    82.1444 μs |    29.2768 μs |   1.6048 μs |  12.5732 |   6.2256 |      - |      158038 B |
| ParseSimpleSelect                 |     0.1182 μs |     0.0136 μs |   0.0007 μs |   0.0286 |        - |      - |         360 B |
| ParseComplexJoin                  |     0.4280 μs |     0.1427 μs |   0.0078 μs |   0.1740 |        - |      - |        2184 B |
| ParseInsertReturning              |     0.2314 μs |     0.0699 μs |   0.0038 μs |   0.0827 |        - |      - |        1040 B |
| ParseOnConflictDoUpdate           |     0.3479 μs |     0.0522 μs |   0.0029 μs |   0.1287 |        - |      - |        1616 B |
| ParseAutoDialectTopLimitFetch     |     0.2061 μs |     0.0981 μs |   0.0054 μs |   0.0515 |        - |      - |         648 B |
| PivotCount                        |    76.5228 μs |    32.2044 μs |   1.7652 μs |  11.7188 |   5.7373 |      - |      148478 B |
| ReturningInsert                   |    39.3406 μs |    43.7969 μs |   2.4007 μs |   6.5308 |   2.1362 |      - |       82641 B |
| ReturningUpdate                   |    59.5840 μs |    47.8937 μs |   2.6252 μs |   8.6670 |   4.2725 |      - |      108787 B |
| MergeBasic                        |    52.8463 μs |    15.5943 μs |   0.8548 μs |   8.1177 |   4.0283 |      - |      102226 B |
| PartitionPruningSelect            |   265.5552 μs |   148.7560 μs |   8.1538 μs |  39.5508 |  19.5313 |      - |      501391 B |
| InsertBatch10                     |   139.9266 μs |    33.3187 μs |   1.8263 μs |  21.4844 |  10.7422 |      - |      271818 B |
| BatchInsert10                     |    97.9474 μs |    30.5193 μs |   1.6729 μs |  12.0850 |   1.8311 | 0.3662 |      177437 B |
| BatchInsert100                    |   764.4574 μs |   207.5794 μs |  11.3781 μs |  78.1250 |   6.8359 | 3.9063 |     1229009 B |
| BatchMixedReadWrite               |    73.2637 μs |    31.8662 μs |   1.7467 μs |  10.4980 |   5.2490 |      - |      131827 B |
| BatchScalar                       |    73.7992 μs |    12.3734 μs |   0.6782 μs |  10.7422 |        - |      - |      136003 B |
| BatchNonQuery                     |   100.1579 μs |    51.2587 μs |   2.8097 μs |  13.7939 |   6.8359 |      - |      173365 B |
| BatchReaderMultiResult            |    61.6934 μs |    23.4700 μs |   1.2865 μs |  10.6201 |   5.2490 |      - |      133997 B |
| BatchTransactionControl           |    31.1745 μs |    34.7047 μs |   1.9023 μs |   4.9438 |   2.4414 |      - |       62728 B |
| ParseMultiStatementBatch          |     0.4348 μs |     0.3072 μs |   0.0168 μs |   0.1979 |   0.0005 |      - |        2488 B |
| RowCountInBatch                   |    49.6565 μs |    12.0981 μs |   0.6631 μs |   8.1787 |   4.0894 |      - |      103172 B |
| RowCountAfterInsert               |    20.1196 μs |     1.1665 μs |   0.0639 μs |   3.3875 |   1.6785 |      - |       42534 B |
| RowCountAfterUpdate               |    43.5846 μs |     9.4872 μs |   0.5200 μs |   6.2866 |   3.1128 |      - |       79102 B |
| RowCountAfterSelect               |    41.7744 μs |    24.5969 μs |   1.3482 μs |   6.9580 |   3.4790 |      - |       87904 B |
| ConnectionOpen                    |     2.1685 μs |     1.7022 μs |   0.0933 μs |   1.1597 |   0.0458 |      - |       14592 B |
| CreateSchema                      |    13.8536 μs |     1.4373 μs |   0.0788 μs |   2.5635 |   0.1221 |      - |       32168 B |
| InsertSingle                      |    40.5435 μs |    30.3934 μs |   1.6660 μs |   6.5308 |   2.1362 |      - |       82651 B |
| InsertBatch100                    | 1,284.4655 μs |   230.8157 μs |  12.6518 μs | 181.6406 |  89.8438 |      - |     2300007 B |
| InsertBatch100Parallel            | 2,077.4628 μs | 3,314.2252 μs | 181.6639 μs | 304.6875 | 152.3438 |      - |     3796423 B |
| SelectByPk                        |    34.5748 μs |     8.5502 μs |   0.4687 μs |   5.7373 |   2.8076 |      - |       72227 B |
| SelectJoin                        |    98.0812 μs |    59.5740 μs |   3.2655 μs |  13.5498 |   6.7139 |      - |      171062 B |
| UpdateByPk                        |    64.1885 μs |    85.9827 μs |   4.7130 μs |   8.6670 |   4.3335 |      - |      108796 B |
| DeleteByPk                        |    74.8483 μs |    19.9369 μs |   1.0928 μs |  10.6201 |   5.2490 |      - |      134453 B |
| ExecutionPlan                     |    34.9195 μs |    32.2858 μs |   1.7697 μs |   5.7373 |   2.8076 |      - |       72235 B |
| ExecutionPlanSelect               |    34.6141 μs |    12.1808 μs |   0.6677 μs |   5.7373 |   2.8076 |      - |       72235 B |
| ExecutionPlanJoin                 |    72.9926 μs |    62.3554 μs |   3.4179 μs |  10.4980 |   5.1270 |      - |      131922 B |
| ExecutionPlanDml                  |    20.1645 μs |    16.7854 μs |   0.9201 μs |   3.3875 |   1.6785 |      - |       42541 B |
| DebugTraceSelect                  |    33.9123 μs |    17.1135 μs |   0.9380 μs |   5.7373 |   2.8076 |      - |       72344 B |
| DebugTraceBatch                   |    33.2770 μs |    21.7499 μs |   1.1922 μs |   4.9438 |   2.4414 |      - |       62517 B |
| DebugTraceJson                    |     0.2687 μs |     0.0141 μs |   0.0008 μs |   0.0367 |        - |      - |         464 B |
| LastExecutionPlansHistory         |    93.2784 μs |    94.8209 μs |   5.1975 μs |   8.9111 |   0.1221 |      - |      112261 B |
| StringAggregateOrdered            |    94.4662 μs |   408.7186 μs |  22.4032 μs |  10.9863 |   5.3711 |      - |      140870 B |
| StringAggregateDistinct           |    84.1776 μs |    46.9164 μs |   2.5716 μs |  12.4512 |   6.2256 |      - |      157662 B |
| StringAggregateCustomSeparator    |    58.2922 μs |    46.1464 μs |   2.5294 μs |   9.3384 |   4.6387 |      - |      117748 B |
| StringAggregateLargeGroup         |   877.9538 μs | 2,803.5796 μs | 153.6737 μs |  94.7266 |  46.8750 |      - |     1190086 B |
| ParseStringAggregateWithinGroup   |     0.3193 μs |     0.3212 μs |   0.0176 μs |   0.0911 |        - |      - |        1144 B |
| Upsert                            |    80.6778 μs |    23.7925 μs |   1.3041 μs |   8.0566 |   4.0283 |      - |      102228 B |
| StringAggregate                   |   114.6764 μs |   192.3587 μs |  10.5438 μs |  10.4980 |   5.1270 |      - |      131717 B |
| DateScalar                        |    18.4599 μs |     8.4750 μs |   0.4645 μs |   3.2349 |   0.1526 |      - |       40834 B |
| JsonScalarRead                    |    50.9685 μs |    17.8443 μs |   0.9781 μs |  10.4980 |   0.6714 |      - |      132021 B |
| JsonPathRead                      |    55.1880 μs |    81.5644 μs |   4.4708 μs |  10.5591 |   0.6714 |      - |      132973 B |
| ParseJsonExtract                  |     0.2239 μs |     0.0772 μs |   0.0042 μs |   0.0637 |        - |      - |         800 B |
| JsonInsertCast                    |    51.5825 μs |    33.2030 μs |   1.8200 μs |  10.4980 |   0.6714 |      - |      132085 B |
| TempTableCreateAndUse             |    50.8488 μs |    29.7577 μs |   1.6311 μs |   5.8594 |   2.8687 |      - |       73571 B |
| TempTableCrossConnectionIsolation |    22.3060 μs |     7.0911 μs |   0.3887 μs |   3.8757 |   1.9226 |      - |       48712 B |
| ResetVolatileData                 |     2.6170 μs |     1.3886 μs |   0.0761 μs |   1.1597 |   0.0458 |      - |       14592 B |
| ResetAllVolatileData              |     2.7198 μs |     3.4382 μs |   0.1885 μs |   1.1635 |   0.0496 |      - |       14616 B |
| ConnectionReopenAfterClose        |     2.6646 μs |     1.2417 μs |   0.0681 μs |   1.1635 |   0.0458 |      - |       14616 B |
| FluentSchemaBuild                 |     0.0241 μs |     0.0191 μs |   0.0010 μs |   0.0172 |        - |      - |         216 B |
| FluentSeed100                     |     3.2682 μs |     5.5971 μs |   0.3068 μs |   0.6371 |   0.0153 |      - |        8040 B |
| FluentSeed1000                    |    32.6271 μs |    13.9750 μs |   0.7660 μs |   6.3477 |   1.1597 |      - |       80040 B |
| FluentScenarioCompose             |     0.7618 μs |     0.1875 μs |   0.0103 μs |   0.1049 |        - |      - |        1320 B |
| SchemaSnapshotExport              |     3.1738 μs |     2.7112 μs |   0.1486 μs |   1.2360 |   0.0534 |      - |       15536 B |
| SchemaSnapshotToJson              |     4.6816 μs |     4.2394 μs |   0.2324 μs |   1.2817 |   0.0534 |      - |       16160 B |
| SchemaSnapshotLoadJson            |     0.1826 μs |     0.0655 μs |   0.0036 μs |   0.0293 |        - |      - |         368 B |
| SchemaSnapshotApply               |     5.0746 μs |     2.8463 μs |   0.1560 μs |   1.4114 |   0.0610 |      - |       17801 B |
| SchemaSnapshotRoundTrip           |     5.4141 μs |     4.4018 μs |   0.2413 μs |   1.3428 |   0.0534 |      - |       16920 B |
| SchemaSnapshotCompare             |     5.5948 μs |     2.9734 μs |   0.1630 μs |   1.4114 |   0.0534 |      - |       17752 B |
| TemporalCurrentTimestamp          |    18.0969 μs |     9.6145 μs |   0.5270 μs |   3.2349 |   0.1831 |      - |       40834 B |
| TemporalDateAdd                   |    33.2777 μs |    31.9445 μs |   1.7510 μs |   5.7983 |   0.3662 |      - |       73347 B |
| TemporalNowWhere                  |    69.4143 μs |    14.5669 μs |   0.7985 μs |   6.9580 |   2.1973 |      - |       88187 B |
| TemporalNowOrderBy                |    72.3490 μs |    42.8045 μs |   2.3463 μs |   7.9346 |   3.9063 |      - |       99876 B |
| SavepointCreate                   |     3.7192 μs |     2.1125 μs |   0.1158 μs |   1.3199 |   0.0572 |      - |       16584 B |
| RollbackToSavepoint               |    83.6840 μs |    49.9471 μs |   2.7378 μs |   8.6670 |   4.2725 |      - |      108788 B |
| ReleaseSavepoint                  |     4.0375 μs |     5.1307 μs |   0.2812 μs |   1.3962 |   0.0610 |      - |       17536 B |
| NestedSavepointFlow               |   100.7828 μs |   151.9877 μs |   8.3310 μs |  10.6201 |   5.2490 |      - |      134285 B |
| TempTableRollback                 |    55.0392 μs |     4.9896 μs |   0.2735 μs |   6.2866 |   3.1128 |      - |       79155 B |
| TransactionCommit                 |    65.0319 μs |     9.6645 μs |   0.5297 μs |   6.7139 |   2.1973 |      - |       84667 B |
| TransactionRollback               |    51.3362 μs |    21.4827 μs |   1.1775 μs |   5.4321 |   2.6855 |      - |       68459 B |
