```

BenchmarkDotNet v0.15.8, Windows 11 (10.0.26200.8037/25H2/2025Update/HudsonValley2)
Intel Core Ultra 9 285H 2.90GHz, 1 CPU, 16 logical and 16 physical cores
.NET SDK 10.0.201
  [Host] : .NET 8.0.25 (8.0.25, 8.0.2526.11203), X64 RyuJIT x86-64-v3

Job=InProcess-PreProvisioned  Toolchain=InProcessNoEmitToolchain  IterationCount=3  
LaunchCount=1  RunStrategy=Throughput  WarmupCount=1  

```
| Method                            | Mean [μs]         | Error [μs]         | StdDev [μs]       | Gen0   | Gen1   | Allocated [B] |
|---------------------------------- |------------------:|-------------------:|------------------:|-------:|-------:|--------------:|
| CteSimple                         |   166,882.5444 μs |    281,900.7452 μs |    15,451.9311 μs |      - |      - |       72269 B |
| WindowRowNumber                   |   189,076.5333 μs |    176,043.0865 μs |     9,649.5156 μs |      - |      - |       73557 B |
| WindowLag                         |   236,392.2889 μs |    388,158.7992 μs |    21,276.2937 μs |      - |      - |       73763 B |
| SelectExistsPredicate             |   450,942.7000 μs |    822,416.6222 μs |    45,079.4304 μs |      - |      - |      117704 B |
| SelectCorrelatedCount             |   390,542.7000 μs |  1,524,879.3627 μs |    83,583.7837 μs |      - |      - |      117664 B |
| GroupByHaving                     |   397,520.8000 μs |  1,005,053.0876 μs |    55,090.3514 μs |      - |      - |      117440 B |
| UnionAllProjection                |   197,715.2000 μs |    315,006.3132 μs |    17,266.5590 μs |      - |      - |       73045 B |
| DistinctProjection                |   218,747.2889 μs |    504,484.6299 μs |    27,652.5050 μs |      - |      - |       73629 B |
| MultiJoinAggregate                |   410,715.7333 μs |    684,322.0001 μs |    37,509.9981 μs |      - |      - |      118080 B |
| SelectScalarSubquery              |   372,304.4333 μs |    952,780.7182 μs |    52,225.1264 μs |      - |      - |       86904 B |
| SelectInSubquery                  | 1,656,481.8000 μs | 22,296,808.1549 μs | 1,222,163.2971 μs |      - |      - |      117688 B |
| CrossApplyProjection              |   406,203.4333 μs |    912,986.6141 μs |    50,043.8773 μs |      - |      - |      118104 B |
| OuterApplyProjection              |   430,836.5667 μs |    584,435.2604 μs |    32,034.8688 μs |      - |      - |      118088 B |
| ParseSimpleSelect                 |         0.1599 μs |          0.0250 μs |         0.0014 μs | 0.0286 |      - |         360 B |
| ParseComplexJoin                  |         0.5292 μs |          0.5499 μs |         0.0301 μs | 0.1736 |      - |        2184 B |
| ParseInsertReturning              |         0.2750 μs |          0.0703 μs |         0.0039 μs | 0.0825 |      - |        1040 B |
| ParseOnConflictDoUpdate           |         0.4160 μs |          0.2073 μs |         0.0114 μs | 0.1287 |      - |        1616 B |
| ParseAutoDialectTopLimitFetch     |         0.2755 μs |          0.2003 μs |         0.0110 μs | 0.0515 |      - |         648 B |
| PivotCount                        |   159,601.0333 μs |    267,931.0939 μs |    14,686.2074 μs |      - |      - |       73293 B |
| ReturningInsert                   |   155,394.9667 μs |    484,055.2663 μs |    26,532.7026 μs |      - |      - |       72205 B |
| ReturningUpdate                   |   161,254.4750 μs |    125,173.8294 μs |     6,861.2000 μs |      - |      - |       67742 B |
| MergeBasic                        |   181,817.3222 μs |    396,743.1815 μs |    21,746.8326 μs |      - |      - |       72917 B |
| PartitionPruningSelect            |   368,616.5000 μs |    302,282.9278 μs |    16,569.1473 μs |      - |      - |      125200 B |
| InsertBatch10                     |   307,300.0444 μs |  1,789,184.3694 μs |    98,071.2330 μs |      - |      - |       77813 B |
| BatchInsert10                     |   141,369.2583 μs |    115,922.3701 μs |     6,354.0963 μs |      - |      - |       69386 B |
| BatchInsert100                    |   133,107.4917 μs |    122,243.4735 μs |     6,700.5773 μs |      - |      - |       87486 B |
| BatchMixedReadWrite               |   160,197.6444 μs |    387,923.4689 μs |    21,263.3944 μs |      - |      - |       73909 B |
| BatchScalar                       |   154,186.7667 μs |    251,305.0409 μs |    13,774.8773 μs |      - |      - |       68656 B |
| BatchNonQuery                     |   198,402.5333 μs |  1,168,857.2567 μs |    64,069.0106 μs |      - |      - |       84640 B |
| BatchReaderMultiResult            |   193,291.5222 μs |    433,574.9754 μs |    23,765.7075 μs |      - |      - |       73397 B |
| BatchTransactionControl           |   178,933.2222 μs |     78,782.7467 μs |     4,318.3482 μs |      - |      - |       72405 B |
| ParseMultiStatementBatch          |         0.6214 μs |          0.1100 μs |         0.0060 μs | 0.1974 |      - |        2488 B |
| RowCountInBatch                   |   148,395.7000 μs |    137,629.7010 μs |     7,543.9484 μs |      - |      - |       83216 B |
| ConnectionOpen                    |     8,411.4609 μs |      9,326.4664 μs |       511.2151 μs |      - |      - |       50036 B |
| CreateSchema                      |   202,390.8778 μs |    210,514.1474 μs |    11,538.9908 μs |      - |      - |       71739 B |
| InsertSingle                      |   125,054.7933 μs |     93,535.5726 μs |     5,127.0004 μs |      - |      - |       63994 B |
| InsertBatch100                    | 1,180,179.4667 μs |    535,352.2959 μs |    29,344.4659 μs |      - |      - |      175184 B |
| InsertBatch100Parallel            |   254,166.8167 μs |     85,646.9040 μs |     4,694.5958 μs |      - |      - |     6252388 B |
| SelectByPk                        |   108,343.9800 μs |    103,786.9968 μs |     5,688.9155 μs |      - |      - |       63990 B |
| SelectJoin                        |   241,909.2833 μs |    410,756.5599 μs |    22,514.9532 μs |      - |      - |       85008 B |
| UpdateByPk                        |   165,382.4200 μs |    916,963.8174 μs |    50,261.8812 μs |      - |      - |       64678 B |
| DeleteByPk                        |   177,593.4778 μs |     11,404.1828 μs |       625.1017 μs |      - |      - |       73317 B |
| RowCountAfterInsert               |   163,875.7917 μs |    410,499.0247 μs |    22,500.8368 μs |      - |      - |       66282 B |
| RowCountAfterUpdate               |   174,118.9222 μs |    350,827.2898 μs |    19,230.0276 μs |      - |      - |       71973 B |
| RowCountAfterSelect               |   173,850.8750 μs |    425,757.5326 μs |    23,337.2071 μs |      - |      - |       67980 B |
| ExecutionPlan                     |   138,774.8833 μs |    263,201.2779 μs |    14,426.9502 μs |      - |      - |       67378 B |
| ExecutionPlanSelect               |   127,293.2500 μs |     58,953.8834 μs |     3,231.4613 μs |      - |      - |       67378 B |
| ExecutionPlanJoin                 |   242,710.9889 μs |     24,044.2897 μs |     1,317.9487 μs |      - |      - |       74557 B |
| ExecutionPlanDml                  |   120,231.0800 μs |     64,877.0349 μs |     3,556.1292 μs |      - |      - |       63333 B |
| DebugTraceSelect                  |   165,518.9111 μs |    334,778.6493 μs |    18,350.3475 μs |      - |      - |       72605 B |
| DebugTraceBatch                   |   167,260.0917 μs |    392,411.8618 μs |    21,509.4184 μs |      - |      - |       67540 B |
| DebugTraceJson                    |         0.3927 μs |          0.1334 μs |         0.0073 μs | 0.0367 |      - |         464 B |
| LastExecutionPlansHistory         |   106,299.8333 μs |    131,453.0573 μs |     7,205.3857 μs |      - |      - |       73309 B |
| Upsert                            |   106,882.2467 μs |    150,431.2885 μs |     8,245.6466 μs |      - |      - |       64701 B |
| StringAggregate                   |    98,562.3611 μs |     91,315.8959 μs |     5,005.3324 μs |      - |      - |       63231 B |
| DateScalar                        |     9,802.0245 μs |     15,709.3726 μs |       861.0837 μs |      - |      - |       50828 B |
| StringAggregateOrdered            |   125,601.2267 μs |     75,311.9181 μs |     4,128.1004 μs |      - |      - |       65330 B |
| StringAggregateDistinct           |   139,291.3533 μs |    163,967.1762 μs |     8,987.5942 μs |      - |      - |       65362 B |
| StringAggregateCustomSeparator    |   124,297.7133 μs |    134,912.8355 μs |     7,395.0278 μs |      - |      - |       64790 B |
| StringAggregateLargeGroup         |   645,082.1667 μs |    198,814.9156 μs |    10,897.7164 μs |      - |      - |      144904 B |
| ParseStringAggregateWithinGroup   |         0.3016 μs |          0.2700 μs |         0.0148 μs | 0.0911 |      - |        1144 B |
| JsonScalarRead                    |     8,729.8206 μs |      5,783.9868 μs |       317.0398 μs |      - |      - |       50964 B |
| JsonPathRead                      |     8,722.4062 μs |      6,847.3047 μs |       375.3239 μs |      - |      - |       50988 B |
| ParseJsonExtract                  |         0.1841 μs |          0.0654 μs |         0.0036 μs | 0.0637 |      - |         800 B |
| JsonInsertCast                    |     8,437.1609 μs |     18,241.7489 μs |       999.8918 μs |      - |      - |       50956 B |
| TempTableCreateAndUse             |   156,362.5200 μs |    601,250.6480 μs |    32,956.5770 μs |      - |      - |       64008 B |
| TempTableCrossConnectionIsolation |   128,286.2250 μs |     92,538.3070 μs |     5,072.3369 μs |      - |      - |      116142 B |
| ResetVolatileData                 |     7,889.2867 μs |      4,141.2021 μs |       226.9933 μs |      - |      - |       49569 B |
| ResetAllVolatileData              |     7,973.9034 μs |     12,421.3298 μs |       680.8550 μs |      - |      - |       50050 B |
| ConnectionReopenAfterClose        |    14,379.4742 μs |      5,843.3131 μs |       320.2917 μs |      - |      - |       89748 B |
| FluentSchemaBuild                 |         0.0224 μs |          0.0019 μs |         0.0001 μs | 0.0172 |      - |         216 B |
| FluentSeed100                     |         2.7551 μs |          1.5222 μs |         0.0834 μs | 0.6371 | 0.0153 |        8040 B |
| FluentSeed1000                    |        28.1088 μs |          9.1615 μs |         0.5022 μs | 6.3782 | 1.1902 |       80040 B |
| FluentScenarioCompose             |         0.6536 μs |          0.6058 μs |         0.0332 μs | 0.1049 |      - |        1320 B |
| SchemaSnapshotExport              |     8,312.3901 μs |      5,304.6116 μs |       290.7637 μs |      - |      - |       50095 B |
| SchemaSnapshotToJson              |     8,894.5214 μs |      1,581.5207 μs |        86.6885 μs |      - |      - |       50211 B |
| SchemaSnapshotLoadJson            |         0.7245 μs |          0.1135 μs |         0.0062 μs | 0.0286 |      - |         368 B |
| SchemaSnapshotApply               |     7,722.9438 μs |     11,257.4507 μs |       617.0589 μs |      - |      - |       52390 B |
| SchemaSnapshotRoundTrip           |     7,844.4771 μs |      5,205.7560 μs |       285.3451 μs |      - |      - |       50528 B |
| SchemaSnapshotCompare             |     8,172.0625 μs |      6,095.5776 μs |       334.1192 μs |      - |      - |       50434 B |
| TemporalCurrentTimestamp          |     9,354.0635 μs |      2,714.7153 μs |       148.8027 μs |      - |      - |       50829 B |
| TemporalDateAdd                   |     9,288.4068 μs |      5,905.6906 μs |       323.7108 μs |      - |      - |       50845 B |
| TemporalNowWhere                  |   105,766.7278 μs |     46,980.0358 μs |     2,575.1343 μs |      - |      - |       61947 B |
| TemporalNowOrderBy                |   116,984.4533 μs |    116,721.8558 μs |     6,397.9188 μs |      - |      - |       64725 B |
| TransactionCommit                 |   113,237.1417 μs |     55,483.4098 μs |     3,041.2329 μs |      - |      - |       67484 B |
| TransactionRollback               |   117,727.4333 μs |    127,729.9813 μs |     7,001.3113 μs |      - |      - |       67392 B |
| SavepointCreate                   |     9,352.3849 μs |      5,758.4672 μs |       315.6410 μs |      - |      - |       51052 B |
| RollbackToSavepoint               |   114,795.5800 μs |    112,283.3842 μs |     6,154.6312 μs |      - |      - |       66117 B |
| ReleaseSavepoint                  |    10,879.2547 μs |      7,420.5306 μs |       406.7443 μs |      - |      - |       51577 B |
| NestedSavepointFlow               |   121,454.8400 μs |     28,242.5203 μs |     1,548.0678 μs |      - |      - |       67850 B |
| TempTableRollback                 |   123,289.5667 μs |     35,257.4959 μs |     1,932.5823 μs |      - |      - |       67724 B |
