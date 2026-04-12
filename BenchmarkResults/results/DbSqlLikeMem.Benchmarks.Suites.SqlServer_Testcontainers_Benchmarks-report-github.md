```

BenchmarkDotNet v0.15.8, Windows 11 (10.0.26200.8117/25H2/2025Update/HudsonValley2)
Intel Core Ultra 9 285H 2.90GHz, 1 CPU, 16 logical and 16 physical cores
.NET SDK 10.0.201
  [Host]         : .NET 8.0.25 (8.0.25, 8.0.2526.11203), X64 RyuJIT x86-64-v3
  PreProvisioned : .NET 8.0.25 (8.0.25, 8.0.2526.11203), X64 RyuJIT x86-64-v3

Job=PreProvisioned  IterationCount=3  LaunchCount=1  
RunStrategy=Throughput  WarmupCount=1  

```
| Method                            | Mean [μs]         | Error [μs]        | StdDev [μs]     | Median [μs]       | Gen0   | Gen1   | Allocated [B] |
|---------------------------------- |------------------:|------------------:|----------------:|------------------:|-------:|-------:|--------------:|
| CteSimple                         |     1,348.9993 μs |     1,447.9968 μs |      79.3696 μs |     1,336.0453 μs |      - |      - |        1624 B |
| WindowRowNumber                   |     2,687.9902 μs |    10,631.6351 μs |     582.7558 μs |     2,974.2260 μs |      - |      - |        1696 B |
| WindowLag                         |     1,518.8939 μs |    16,662.8353 μs |     913.3462 μs |     1,143.9603 μs |      - |      - |        1696 B |
| WindowLead                        |     1,017.1433 μs |     1,493.4268 μs |      81.8598 μs |       973.4064 μs |      - |      - |        1752 B |
| WindowRankDenseRank               |     1,980.3909 μs |     7,602.8089 μs |     416.7356 μs |     2,041.6047 μs | 1.9531 |      - |       30272 B |
| WindowFirstLastValue              |     1,455.4114 μs |     1,890.7970 μs |     103.6410 μs |     1,478.4781 μs | 1.9531 |      - |       35472 B |
| WindowNtile                       |     1,469.8809 μs |     1,539.3924 μs |      84.3793 μs |     1,460.7447 μs |      - |      - |       20504 B |
| WindowPercentRankCumeDist         |     2,405.8223 μs |    16,886.5966 μs |     925.6113 μs |     2,641.1309 μs | 1.9531 |      - |       25657 B |
| WindowNthValue                    |       456.1197 μs |     1,359.8547 μs |      74.5382 μs |       476.7941 μs |      - |      - |        1670 B |
| SelectExistsPredicate             |     1,300.5607 μs |     2,738.8413 μs |     150.1251 μs |     1,214.4754 μs |      - |      - |        2113 B |
| SelectNotExistsPredicate          |     1,624.9863 μs |     2,455.0652 μs |     134.5704 μs |     1,581.2166 μs |      - |      - |        2121 B |
| SelectLeftJoinAntiJoin            |     1,425.5996 μs |     1,659.5128 μs |      90.9635 μs |     1,463.7209 μs |      - |      - |        1849 B |
| SelectCorrelatedCount             |     1,371.9427 μs |       908.7054 μs |      49.8092 μs |     1,385.6014 μs |      - |      - |        2121 B |
| SelectScalarCaseMatrix            |     1,527.7071 μs |     1,939.5208 μs |     106.3117 μs |     1,515.4080 μs | 1.9531 |      - |       28190 B |
| GroupByHaving                     |     1,984.9896 μs |    10,037.7515 μs |     550.2030 μs |     2,207.6193 μs |      - |      - |        2185 B |
| UnionAllProjection                |     2,547.5559 μs |    21,387.9442 μs |   1,172.3454 μs |     2,668.0791 μs |      - |      - |        1777 B |
| UnionDistinctProjection           |     1,146.7182 μs |     1,024.9602 μs |      56.1815 μs |     1,134.9562 μs |      - |      - |        1809 B |
| DistinctProjection                |       979.8537 μs |     1,328.7581 μs |      72.8337 μs |     1,009.6098 μs |      - |      - |        1640 B |
| MultiJoinAggregate                |     1,922.1224 μs |    13,011.6322 μs |     713.2115 μs |     1,565.6854 μs |      - |      - |        2289 B |
| SelectScalarSubquery              |     1,323.0370 μs |     1,329.7939 μs |      72.8905 μs |     1,361.1654 μs |      - |      - |        1953 B |
| SelectInSubquery                  |     1,897.1354 μs |     8,247.2816 μs |     452.0613 μs |     1,775.3845 μs |      - |      - |        2065 B |
| SelectNotInSubquery               |     1,091.6523 μs |     1,879.2635 μs |     103.0088 μs |     1,133.7438 μs |      - |      - |        2073 B |
| SelectBetweenLikeOrderByMatrix    |     1,296.0184 μs |     2,898.4045 μs |     158.8713 μs |     1,262.3355 μs |      - |      - |        1560 B |
| CrossApplyProjection              |     1,370.2404 μs |     1,022.9285 μs |      56.0702 μs |     1,380.7982 μs |      - |      - |        2177 B |
| OuterApplyProjection              |     2,152.0580 μs |     7,345.7411 μs |     402.6449 μs |     1,951.5738 μs |      - |      - |        2177 B |
| PagedNameProjection               |     1,329.9753 μs |     2,008.6332 μs |     110.1000 μs |     1,350.9459 μs |      - |      - |        1585 B |
| ParseSimpleSelect                 |         0.2218 μs |         0.2800 μs |       0.0153 μs |         0.2291 μs | 0.0286 |      - |         360 B |
| ParseComplexJoin                  |         0.9720 μs |         0.0969 μs |       0.0053 μs |         0.9749 μs | 0.1736 |      - |        2184 B |
| ParseInsertReturning              |         0.3591 μs |         0.2131 μs |       0.0117 μs |         0.3569 μs | 0.0825 |      - |        1040 B |
| ParseOnConflictDoUpdate           |         0.6230 μs |         0.3025 μs |       0.0166 μs |         0.6313 μs | 0.1287 |      - |        1616 B |
| ParseAutoDialectTopLimitFetch     |         0.5887 μs |         3.7757 μs |       0.2070 μs |         0.4888 μs | 0.0515 |      - |         648 B |
| PivotCount                        |     1,000.7758 μs |     1,554.3240 μs |      85.1977 μs |       996.2008 μs |      - |      - |        1648 B |
| ReturningInsert                   |    14,667.3927 μs |   116,159.4839 μs |   6,367.0933 μs |    11,799.1250 μs |      - |      - |        2848 B |
| ReturningUpdate                   |    21,715.0854 μs |    56,318.0261 μs |   3,086.9811 μs |    20,428.1969 μs |      - |      - |        3089 B |
| MergeBasic                        |    18,625.2406 μs |    14,568.2757 μs |     798.5364 μs |    18,206.2094 μs |      - |      - |        5217 B |
| PartitionPruningSelect            |     1,161.5724 μs |     1,912.9758 μs |     104.8567 μs |     1,221.7383 μs |      - |      - |        2705 B |
| InsertBatch10                     |    97,494.2833 μs |   237,105.5676 μs |  12,996.5563 μs |    90,663.6167 μs |      - |      - |       16241 B |
| BatchInsert10                     |    10,934.1716 μs |    34,793.2804 μs |   1,907.1371 μs |    11,708.3492 μs |      - |      - |        5268 B |
| BatchInsert100                    |     8,979.5997 μs |     5,493.8225 μs |     301.1350 μs |     9,048.8383 μs |      - |      - |       31077 B |
| BatchMixedReadWrite               |    10,012.9250 μs |    15,295.9993 μs |     838.4253 μs |     9,546.5203 μs |      - |      - |        3916 B |
| BatchScalar                       |     9,042.9557 μs |    29,472.2803 μs |   1,615.4751 μs |     9,022.3484 μs |      - |      - |        4588 B |
| BatchNonQuery                     |    16,206.8620 μs |    95,276.5882 μs |   5,222.4313 μs |    17,590.4938 μs |      - |      - |        4452 B |
| BatchReaderMultiResult            |     9,056.0008 μs |     8,510.4562 μs |     466.4868 μs |     9,075.9133 μs |      - |      - |        4612 B |
| BatchTransactionControl           |    30,207.3396 μs |     4,056.5956 μs |     222.3557 μs |    30,248.5125 μs |      - |      - |        3202 B |
| ParseMultiStatementBatch          |         1.0576 μs |         6.3035 μs |       0.3455 μs |         1.1553 μs | 0.1974 |      - |        2488 B |
| RowCountInBatch                   |     5,791.2581 μs |     2,024.1556 μs |     110.9508 μs |     5,731.9461 μs |      - |      - |        3284 B |
| ConnectionOpen                    |    28,720.9188 μs |   144,579.0241 μs |   7,924.8642 μs |    30,950.7375 μs |      - |      - |       39922 B |
| CreateSchema                      |    32,616.0792 μs |    65,273.5432 μs |   3,577.8632 μs |    33,506.3969 μs |      - |      - |        8201 B |
| InsertSingle                      |    11,960.9698 μs |     4,806.1935 μs |     263.4437 μs |    12,083.5734 μs |      - |      - |        2848 B |
| InsertCustomStartId               |    54,081.1300 μs |    78,547.7529 μs |   4,305.4674 μs |    56,438.1500 μs |      - |      - |        9918 B |
| InsertBatch100                    | 1,422,044.1000 μs | 5,117,117.0080 μs | 280,486.4513 μs | 1,493,881.2000 μs |      - |      - |      149168 B |
| InsertBatch100Parallel            |   976,727.5833 μs | 7,342,238.0430 μs | 402,452.8440 μs |   857,275.5500 μs |      - |      - |     4111536 B |
| SelectByPk                        |     1,168.7592 μs |     2,213.0125 μs |     121.3027 μs |     1,112.9018 μs |      - |      - |        1497 B |
| SelectJoin                        |     1,706.9148 μs |    13,625.2724 μs |     746.8472 μs |     1,328.3152 μs |      - |      - |        1889 B |
| UpdateByPk                        |    23,311.8719 μs |   134,111.9269 μs |   7,351.1273 μs |    19,210.6844 μs |      - |      - |        3089 B |
| UpdateDeleteRoundTrip             |    39,324.4714 μs |    17,691.9869 μs |     969.7575 μs |    39,719.5214 μs |      - |      - |        5942 B |
| DeleteByPk                        |    44,073.0969 μs |   221,671.8015 μs |  12,150.5795 μs |    45,555.5906 μs |      - |      - |        3081 B |
| ParameterProjection               |     2,909.4270 μs |    11,635.7705 μs |     637.7958 μs |     3,009.8416 μs |      - |      - |       16357 B |
| ParameterInsertSingle             |    10,276.7510 μs |    16,970.7114 μs |     930.2220 μs |     9,926.5703 μs |      - |      - |        2220 B |
| ParameterSelectByNameMatrix       |     2,988.8479 μs |    24,578.6101 μs |   1,347.2366 μs |     3,721.6414 μs |      - |      - |        4944 B |
| ParameterSelectByIdMatrix         |     1,609.1385 μs |     6,794.7820 μs |     372.4449 μs |     1,724.9352 μs |      - |      - |        5096 B |
| ParameterRoundTripMatrix          |    42,643.2042 μs |   209,568.4807 μs |  11,487.1556 μs |    47,808.8969 μs |      - |      - |       26482 B |
| ParameterTypeMatrix               |     1,876.5813 μs |     2,236.3137 μs |     122.5799 μs |     1,923.9701 μs | 1.9531 |      - |       44703 B |
| ParameterDateCurrencyMatrix       |     2,915.1856 μs |    11,370.2453 μs |     623.2415 μs |     2,955.0260 μs |      - |      - |        9258 B |
| TypedFieldStorageMatrix           |    83,939.0143 μs |    80,093.6832 μs |   4,390.2051 μs |    84,988.1571 μs |      - |      - |      178647 B |
| TypedFieldFunctionMatrix          |    63,698.8208 μs |    89,115.2586 μs |   4,884.7080 μs |    62,196.2000 μs |      - |      - |       79000 B |
| TypedFieldCalculationMatrix       |    59,489.7889 μs |    56,298.4200 μs |   3,085.9064 μs |    59,228.6500 μs |      - |      - |       71289 B |
| TypedFieldAndFunctionBlend        |    72,034.8429 μs |    64,804.6159 μs |   3,552.1597 μs |    72,783.9143 μs |      - |      - |       21949 B |
| TypedFieldCompoundPredicateMatrix |    61,523.0667 μs |    99,107.6041 μs |   5,432.4222 μs |    61,270.2727 μs |      - |      - |        9185 B |
| TypedFieldCastCalculationMatrix   |    59,068.7889 μs |   144,696.5159 μs |   7,931.3043 μs |    54,797.1778 μs |      - |      - |       79677 B |
| TypedFieldNullComparisonMatrix    |    56,250.0704 μs |    40,197.2986 μs |   2,203.3496 μs |    56,633.0000 μs |      - |      - |       63475 B |
| TypedFieldTextLengthMatrix        |    60,638.2233 μs |   103,413.4601 μs |   5,668.4407 μs |    57,720.2800 μs |      - |      - |       66778 B |
| TypedFieldTextCaseMatrix          |    60,468.2889 μs |   188,691.5914 μs |  10,342.8229 μs |    58,392.4111 μs |      - |      - |       85017 B |
| TypedFieldPredicateMatrix         |    54,699.6741 μs |    27,608.1076 μs |   1,513.2935 μs |    54,673.8111 μs |      - |      - |       50859 B |
| StoredProcedureCall               |         0.0043 μs |         0.0050 μs |       0.0003 μs |         0.0044 μs |      - |      - |             - |
| RowCountAfterInsert               |    10,030.3247 μs |    24,548.5574 μs |   1,345.5893 μs |     9,556.4664 μs |      - |      - |        1660 B |
| RowCountAfterUpdate               |    15,891.5531 μs |    16,190.5566 μs |     887.4590 μs |    16,395.0484 μs |      - |      - |        1832 B |
| RowCountAfterSelect               |     1,217.6236 μs |     2,933.9766 μs |     160.8212 μs |     1,128.3570 μs |      - |      - |        6248 B |
| ExecutionPlan                     |     1,306.1931 μs |     1,441.5462 μs |      79.0160 μs |     1,291.8871 μs |      - |      - |        1521 B |
| ExecutionPlanSelect               |     1,181.5105 μs |       425.3964 μs |      23.3174 μs |     1,168.3408 μs |      - |      - |        1521 B |
| ExecutionPlanJoin                 |     1,928.8144 μs |    12,177.5199 μs |     667.4910 μs |     1,998.9205 μs |      - |      - |        1905 B |
| ExecutionPlanDml                  |     9,353.3492 μs |    14,710.0684 μs |     806.3085 μs |     9,459.5984 μs |      - |      - |        1628 B |
| DebugTraceSelect                  |     1,766.8215 μs |    17,569.9616 μs |     963.0689 μs |     1,294.0350 μs |      - |      - |        1665 B |
| DebugTraceBatch                   |    16,109.4406 μs |       652.0545 μs |      35.7413 μs |    16,121.6531 μs |      - |      - |        4209 B |
| DebugTraceJson                    |         0.6103 μs |         0.4613 μs |       0.0253 μs |         0.6121 μs | 0.0381 |      - |         479 B |
| LastExecutionPlansHistory         |     2,927.4590 μs |     1,181.5200 μs |      64.7631 μs |     2,927.5039 μs |      - |      - |        2730 B |
| Upsert                            |    28,324.3583 μs |    52,925.1711 μs |   2,901.0072 μs |    29,188.0969 μs |      - |      - |        5217 B |
| StringAggregate                   |     1,614.1460 μs |     7,677.9931 μs |     420.8567 μs |     1,492.0449 μs |      - |      - |        1552 B |
| DateScalar                        |     2,348.8868 μs |    18,061.6963 μs |     990.0225 μs |     2,645.0126 μs |      - |      - |        1056 B |
| StringAggregateOrdered            |       719.0978 μs |     1,705.4663 μs |      93.4824 μs |       737.0159 μs |      - |      - |        1608 B |
| StringAggregateDistinct           |       828.3958 μs |     1,840.5655 μs |     100.8876 μs |       863.9005 μs |      - |      - |        1656 B |
| StringAggregateCustomSeparator    |       755.8101 μs |     1,080.8657 μs |      59.2459 μs |       750.1433 μs |      - |      - |        1576 B |
| StringAggregateLargeGroup         |       763.0756 μs |       878.3793 μs |      48.1469 μs |       745.1613 μs |      - |      - |        5113 B |
| ParseStringAggregateWithinGroup   |         0.2560 μs |         0.2077 μs |       0.0114 μs |         0.2618 μs | 0.0911 |      - |        1144 B |
| SequenceNextValue                 |       845.8357 μs |     2,215.4283 μs |     121.4351 μs |       805.0546 μs |      - |      - |        1200 B |
| JsonScalarRead                    |       661.9539 μs |       433.9525 μs |      23.7864 μs |       665.7747 μs |      - |      - |        1184 B |
| JsonPathRead                      |       802.3614 μs |       473.8776 μs |      25.9748 μs |       788.6767 μs |      - |      - |        1208 B |
| JsonTypedFieldMatrix              |    47,151.8485 μs |    31,701.2554 μs |   1,737.6528 μs |    46,378.7182 μs |      - |      - |       71685 B |
| ParseJsonExtract                  |         0.1819 μs |         0.1557 μs |       0.0085 μs |         0.1785 μs | 0.0637 |      - |         800 B |
| JsonInsertCast                    |       785.4428 μs |       899.2942 μs |      49.2933 μs |       805.1979 μs |      - |      - |        1176 B |
| CreateTableWithFK                 |    49,759.0250 μs |    14,428.7001 μs |     790.8857 μs |    49,599.2500 μs |      - |      - |       18675 B |
| CreateTableWithFKInsert           |    79,789.2056 μs |    37,542.6687 μs |   2,057.8404 μs |    80,975.9833 μs |      - |      - |       21675 B |
| DropTable                         |    16,538.0854 μs |     6,703.2354 μs |     367.4270 μs |    16,369.2219 μs |      - |      - |        8641 B |
| TempTableCreateAndUse             |     3,430.9970 μs |     1,085.4653 μs |      59.4980 μs |     3,406.5293 μs |      - |      - |        3826 B |
| TempTableCrossConnectionIsolation |    14,301.5984 μs |     2,079.9648 μs |     114.0099 μs |    14,285.7625 μs |      - |      - |       45394 B |
| ResetVolatileData                 |    11,152.0266 μs |     5,792.3429 μs |     317.4979 μs |    11,101.7719 μs |      - |      - |       40002 B |
| ResetAllVolatileData              |    11,308.7474 μs |     9,461.2950 μs |     518.6055 μs |    11,184.2891 μs |      - |      - |       40002 B |
| ConnectionReopenAfterClose        |    24,270.4896 μs |    26,737.0131 μs |   1,465.5459 μs |    24,905.1625 μs |      - |      - |       79557 B |
| FluentSchemaBuild                 |         0.0259 μs |         0.0317 μs |       0.0017 μs |         0.0253 μs | 0.0172 |      - |         216 B |
| FluentSeed100                     |         3.0135 μs |         0.4854 μs |       0.0266 μs |         3.0161 μs | 0.6371 | 0.0153 |        8040 B |
| FluentSeed1000                    |        33.0285 μs |        55.5379 μs |       3.0442 μs |        31.3117 μs | 6.3477 | 1.5259 |       80040 B |
| FluentScenarioCompose             |         0.7252 μs |         0.5161 μs |       0.0283 μs |         0.7154 μs | 0.1049 |      - |        1320 B |
| SchemaSnapshotExport              |         0.1731 μs |         0.0784 μs |       0.0043 μs |         0.1725 μs | 0.0176 |      - |         224 B |
| SchemaSnapshotToJson              |         0.3004 μs |         0.2992 μs |       0.0164 μs |         0.2964 μs | 0.0257 |      - |         328 B |
| SchemaSnapshotLoadJson            |         0.1733 μs |         0.1082 μs |       0.0059 μs |         0.1699 μs | 0.0324 |      - |         408 B |
| SchemaSnapshotApply               |         0.2039 μs |         0.1454 μs |       0.0080 μs |         0.1995 μs | 0.0176 |      - |         224 B |
| SchemaSnapshotRoundTrip           |         0.6914 μs |         0.4007 μs |       0.0220 μs |         0.6820 μs | 0.0858 |      - |        1080 B |
| SchemaSnapshotCompare             |         2.2382 μs |         2.2876 μs |       0.1254 μs |         2.2389 μs | 0.3662 |      - |        4608 B |
| TemporalCurrentTimestamp          |       746.1436 μs |       412.2150 μs |      22.5949 μs |       736.7386 μs |      - |      - |        1056 B |
| TemporalDateAdd                   |       746.8765 μs |       563.3221 μs |      30.8776 μs |       732.3554 μs |      - |      - |        1056 B |
| TemporalNowWhere                  |       692.0281 μs |     1,265.8298 μs |      69.3844 μs |       724.9401 μs |      - |      - |        1576 B |
| TemporalNowOrderBy                |       753.5525 μs |       814.4126 μs |      44.6407 μs |       773.6915 μs |      - |      - |        1632 B |
| TemporalFieldMatrix               |    37,766.3956 μs |    11,671.9205 μs |     639.7773 μs |    37,589.0867 μs |      - |      - |       63690 B |
| TemporalComparisonMatrix          |    39,297.0750 μs |    33,933.5883 μs |   1,860.0145 μs |    38,634.6417 μs |      - |      - |       36170 B |
| TemporalArithmeticMatrix          |    44,428.7433 μs |    49,621.7919 μs |   2,719.9379 μs |    45,910.9300 μs |      - |      - |       67602 B |
| TransactionCommit                 |    16,152.6490 μs |    52,302.2535 μs |   2,866.8630 μs |    14,846.5312 μs |      - |      - |        3865 B |
| TransactionRollback               |     2,751.3258 μs |     1,403.4084 μs |      76.9256 μs |     2,783.9230 μs |      - |      - |        3346 B |
| TransactionalUpdateDeleteCommit   |    24,910.2458 μs |    26,138.3596 μs |   1,432.7317 μs |    24,423.4656 μs |      - |      - |        6537 B |
| ParameterTransactionCommit        |    26,206.1042 μs |    17,449.8721 μs |     956.4864 μs |    25,929.9000 μs |      - |      - |       63698 B |
| ParameterTransactionRollback      |     3,543.8023 μs |     3,737.2711 μs |     204.8524 μs |     3,616.7734 μs |      - |      - |       13042 B |
| SavepointCreate                   |     1,620.2337 μs |     1,558.9093 μs |      85.4491 μs |     1,669.3072 μs |      - |      - |         894 B |
| RollbackToSavepoint               |    17,584.9208 μs |    12,729.7969 μs |     697.7631 μs |    17,886.9406 μs |      - |      - |        5998 B |
| ReleaseSavepoint                  |         0.0021 μs |         0.0029 μs |       0.0002 μs |         0.0020 μs |      - |      - |             - |
| NestedSavepointFlow               |    27,805.9271 μs |    24,882.9708 μs |   1,363.9196 μs |    27,099.1531 μs |      - |      - |        8310 B |
| TempTableRollback                 |     3,135.2430 μs |     1,561.3913 μs |      85.5851 μs |     3,142.8609 μs |      - |      - |        2720 B |
