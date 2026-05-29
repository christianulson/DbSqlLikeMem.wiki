```

BenchmarkDotNet v0.15.8, Windows 11 (10.0.26200.8524/25H2/2025Update/HudsonValley2)
Intel Core Ultra 9 285H 2.90GHz, 1 CPU, 16 logical and 16 physical cores
.NET SDK 10.0.300
  [Host]              : .NET 8.0.27 (8.0.27, 8.0.2726.22922), X64 RyuJIT x86-64-v3
  Full-PreProvisioned : .NET 8.0.27 (8.0.27, 8.0.2726.22922), X64 RyuJIT x86-64-v3

Job=Full-PreProvisioned  InvocationCount=1  IterationCount=5  
LaunchCount=1  RunStrategy=Throughput  UnrollFactor=1  
WarmupCount=1  

```
| Method                                  | Mean [μs]     | Error [μs]    | StdDev [μs]   | Median [μs]   | Allocated [B] |
|---------------------------------------- |--------------:|--------------:|--------------:|--------------:|--------------:|
| CteSimple                               |    556.680 μs |   167.0590 μs |    43.3847 μs |    565.700 μs |       58496 B |
| SelectCteSimple                         |    539.860 μs |   239.1390 μs |    62.1036 μs |    509.300 μs |       58496 B |
| WindowRowNumber                         |    400.525 μs |   165.3717 μs |    25.5915 μs |    410.600 μs |       73696 B |
| WindowLag                               |    514.260 μs |   153.3544 μs |    39.8257 μs |    522.500 μs |       85512 B |
| SelectExistsPredicate                   |    673.980 μs |   303.4177 μs |    78.7966 μs |    682.400 μs |      157720 B |
| SelectNotExistsPredicate                |    701.930 μs |   475.9221 μs |   123.5955 μs |    699.850 μs |      149824 B |
| SelectLeftJoinAntiJoin                  |    739.060 μs |   286.2560 μs |    74.3398 μs |    778.400 μs |      216048 B |
| SelectCorrelatedCount                   |  1,175.960 μs |   413.5408 μs |   107.3952 μs |  1,201.300 μs |      220208 B |
| SelectScalarCaseMatrix                  |  1,504.275 μs |   306.5542 μs |    47.4396 μs |  1,504.950 μs |      423000 B |
| GroupByHaving                           |    513.650 μs |   333.8202 μs |    51.6590 μs |    511.750 μs |      216904 B |
| SelectGroupByHaving                     |    476.975 μs |   336.6101 μs |    52.0908 μs |    477.600 μs |      216904 B |
| UnionAllProjection                      |    475.960 μs |   195.0969 μs |    50.6660 μs |    468.500 μs |       96696 B |
| SelectUnionAllProjection                |    446.200 μs |   145.5197 μs |    37.7910 μs |    430.800 μs |       96696 B |
| UnionDistinctProjection                 |    599.300 μs |   251.2221 μs |    65.2416 μs |    615.400 μs |      120432 B |
| SelectUnionDistinctProjection           |    519.900 μs |   154.6991 μs |    40.1749 μs |    507.900 μs |      120432 B |
| DistinctProjection                      |    249.760 μs |    88.2023 μs |    22.9059 μs |    248.100 μs |       61736 B |
| SelectDistinctProjection                |    256.425 μs |   101.5998 μs |    15.7227 μs |    257.650 μs |       61736 B |
| MultiJoinAggregate                      |    670.700 μs |   104.3420 μs |    16.1470 μs |    669.250 μs |      284800 B |
| SelectMultiJoinAggregate                |    751.975 μs |   236.3383 μs |    36.5736 μs |    744.150 μs |      284800 B |
| SelectScalarSubquery                    |    402.160 μs |   240.0571 μs |    62.3421 μs |    397.500 μs |       54600 B |
| SelectInSubquery                        |    567.875 μs |   257.6200 μs |    39.8670 μs |    577.650 μs |      131064 B |
| SelectNotInSubquery                     |    698.250 μs |   162.7468 μs |    25.1852 μs |    706.400 μs |      131920 B |
| SelectBetweenLikeOrderByMatrix          |    420.875 μs |   183.8527 μs |    28.4514 μs |    411.850 μs |       92464 B |
| CrossApplyProjection                    |    750.925 μs |   164.3230 μs |    25.4292 μs |    746.650 μs |      308376 B |
| SelectCrossApplyProjection              |    695.775 μs |   164.2891 μs |    25.4239 μs |    685.250 μs |      308376 B |
| OuterApplyProjection                    |    843.925 μs |   226.7267 μs |    35.0862 μs |    839.750 μs |      332456 B |
| SelectOuterApplyProjection              |    862.810 μs |   439.4772 μs |   114.1308 μs |    825.150 μs |      332456 B |
| PagedNameProjection                     |    300.300 μs |   170.1059 μs |    44.1760 μs |    281.500 μs |       80896 B |
| SelectPagedNameProjection               |    311.900 μs |   283.5132 μs |    73.6275 μs |    284.000 μs |       80896 B |
| ParseSimpleSelect                       |      5.850 μs |    10.5590 μs |     1.6340 μs |      6.650 μs |         360 B |
| ParseComplexJoin                        |      8.925 μs |    17.8720 μs |     2.7657 μs |      9.800 μs |        2184 B |
| ParseInsertReturning                    |      7.680 μs |     7.8036 μs |     2.0266 μs |      7.100 μs |        1040 B |
| ParseOnConflictDoUpdate                 |      8.125 μs |    16.1711 μs |     2.5025 μs |      8.800 μs |        1616 B |
| ParseAutoDialectTopLimitFetch           |      4.575 μs |    16.5875 μs |     2.5669 μs |      4.250 μs |         648 B |
| PivotCount                              |    333.150 μs |   135.0133 μs |    20.8935 μs |    334.050 μs |       62152 B |
| SelectPivotCount                        |    278.050 μs |    48.1393 μs |     7.4496 μs |    276.350 μs |       62152 B |
| ReturningInsert                         |    924.200 μs |    90.3863 μs |    13.9874 μs |    923.850 μs |      227328 B |
| BatchReturningInsert                    |    918.670 μs |   142.4859 μs |    37.0031 μs |    916.650 μs |      227288 B |
| ReturningUpdate                         |  1,155.780 μs |   371.6258 μs |    96.5100 μs |  1,130.800 μs |      277736 B |
| MergeBasic                              |  1,148.950 μs |   243.4495 μs |    37.6741 μs |  1,149.500 μs |      294856 B |
| RelationalComposite                     |  7,583.860 μs | 3,334.0043 μs |   865.8303 μs |  7,018.300 μs |     3095984 B |
| SelectRelationalComposite               |  8,099.240 μs | 3,024.8179 μs |   785.5356 μs |  7,683.200 μs |     3095984 B |
| SelectApplyProjection                   |  1,440.975 μs |   506.1707 μs |    78.3305 μs |  1,462.850 μs |      638232 B |
| SelectWindowFunctions                   |    949.680 μs |   411.8318 μs |   106.9514 μs |    901.300 μs |      242736 B |
| SelectScalarSubqueryCaseMatrix          |  1,227.575 μs |   314.0289 μs |    48.5963 μs |  1,223.550 μs |      423000 B |
| SelectRangeAndPivot                     |  2,082.850 μs |   236.5112 μs |    36.6004 μs |  2,094.850 μs |      672120 B |
| InListPredicate                         |    402.500 μs |   233.5531 μs |    60.6530 μs |    379.300 μs |       73152 B |
| BetweenPredicate                        |    343.800 μs |   212.9987 μs |    55.3151 μs |    312.100 μs |       72408 B |
| LikePredicate                           |    442.440 μs |   262.2352 μs |    68.1016 μs |    463.400 μs |       79248 B |
| NotLikePredicate                        |    319.050 μs |   162.5401 μs |    25.1533 μs |    326.750 μs |       81960 B |
| NotEqualPredicate                       |    310.325 μs |   142.3344 μs |    22.0264 μs |    306.700 μs |       81240 B |
| EqualPredicate                          |    351.775 μs |   344.6373 μs |    53.3330 μs |    353.500 μs |       79984 B |
| GreaterThanPredicate                    |    354.800 μs |   106.6026 μs |    16.4969 μs |    355.300 μs |       72232 B |
| LessThanPredicate                       |    278.725 μs |   237.6334 μs |    36.7740 μs |    277.600 μs |       72232 B |
| GreaterThanOrEqualPredicate             |    351.025 μs |   288.7974 μs |    44.6917 μs |    367.400 μs |       72640 B |
| LessThanOrEqualPredicate                |    366.730 μs |   257.0062 μs |    66.7437 μs |    338.750 μs |       72640 B |
| NotInSubqueryNull                       |    828.960 μs |   235.4061 μs |    61.1342 μs |    826.400 μs |      303784 B |
| SelectInListPredicate                   |    355.280 μs |   238.9506 μs |    62.0547 μs |    335.800 μs |       73152 B |
| SelectBetweenPredicate                  |    295.360 μs |    84.7678 μs |    22.0139 μs |    300.300 μs |       72408 B |
| SelectLikePredicate                     |    428.240 μs |   250.7582 μs |    65.1211 μs |    442.400 μs |       79248 B |
| SelectNotLikePredicate                  |    318.800 μs |   217.3589 μs |    56.4474 μs |    284.700 μs |       81960 B |
| SelectNotEqualPredicate                 |    362.025 μs |   209.8355 μs |    32.4723 μs |    362.050 μs |       81240 B |
| SelectEqualPredicate                    |    351.625 μs |   270.8991 μs |    41.9219 μs |    358.350 μs |       79984 B |
| SelectGreaterThanPredicate              |    287.450 μs |   117.4620 μs |    18.1774 μs |    285.100 μs |       72232 B |
| SelectLessThanPredicate                 |    377.720 μs |   348.9637 μs |    90.6248 μs |    405.200 μs |       72232 B |
| SelectGreaterThanOrEqualPredicate       |    452.320 μs |   230.9008 μs |    59.9642 μs |    457.800 μs |       72640 B |
| SelectLessThanOrEqualPredicate          |    425.500 μs |   344.0441 μs |    89.3472 μs |    464.400 μs |       72640 B |
| SelectNotInSubqueryNull                 |    841.725 μs |   263.6652 μs |    40.8025 μs |    829.200 μs |      303784 B |
| SelectBetweenLikeOrderBy                |    335.525 μs |   108.0736 μs |    16.7245 μs |    335.800 μs |       92464 B |
| CteMaterializedHint                     |      2.700 μs |     3.1214 μs |     0.4830 μs |      2.850 μs |             - |
| SelectCteMaterializedHint               |      2.400 μs |     5.0647 μs |     1.3153 μs |      3.100 μs |             - |
| DistinctOnProjection                    |      2.700 μs |     6.9797 μs |     1.0801 μs |      2.950 μs |             - |
| SelectDistinctOnProjection              |      3.220 μs |     5.5495 μs |     1.4412 μs |      3.500 μs |             - |
| OrderByNameMatrix                       |    297.600 μs |   199.3606 μs |    51.7733 μs |    290.300 μs |       71240 B |
| SelectOrderByName                       |    387.520 μs |   278.2158 μs |    72.2518 μs |    388.500 μs |       71240 B |
| SelectOrderByNameMatrix                 |    345.540 μs |   330.7732 μs |    85.9007 μs |    299.700 μs |       71240 B |
| OrderByOrdinalMatrix                    |    315.250 μs |   177.9200 μs |    27.5333 μs |    305.250 μs |       77688 B |
| SelectOrderByOrdinal                    |    307.900 μs |   253.6197 μs |    39.2479 μs |    318.300 μs |       77688 B |
| SelectOrderByOrdinalMatrix              |    259.675 μs |   146.5418 μs |    22.6775 μs |    251.100 μs |       77688 B |
| OrderByNameDescendingMatrix             |    383.800 μs |   248.7340 μs |    64.5954 μs |    373.700 μs |       71896 B |
| SelectOrderByNameDescending             |    293.740 μs |   130.5041 μs |    33.8915 μs |    275.500 μs |       71896 B |
| SelectOrderByNameDescendingMatrix       |    303.375 μs |   167.5375 μs |    25.9266 μs |    300.300 μs |       71896 B |
| NamePaginationMatrix                    |    495.000 μs |   232.6622 μs |    60.4216 μs |    462.400 μs |      113928 B |
| SelectNamePaginationMatrix              |    578.940 μs |   226.3824 μs |    58.7908 μs |    553.400 μs |      113928 B |
| GroupByNameInitialMatrix                |  1,751.420 μs |   497.8662 μs |   129.2943 μs |  1,687.800 μs |      369528 B |
| SelectGroupByNameInitialMatrix          |  1,552.140 μs |   503.5777 μs |   130.7775 μs |  1,473.300 μs |      369528 B |
| GroupByNameHavingMatrix                 |    579.080 μs |   426.4149 μs |   110.7386 μs |    518.500 μs |      110512 B |
| SelectGroupByNameHaving                 |    653.040 μs |   254.6903 μs |    66.1423 μs |    635.700 μs |      110512 B |
| SelectGroupByNameHavingMatrix           |    457.775 μs |   253.3739 μs |    39.2099 μs |    468.450 μs |      110512 B |
| GroupByOrdinalMatrix                    |      4.075 μs |     7.2990 μs |     1.1295 μs |      4.550 μs |             - |
| SelectGroupByOrdinal                    |      3.675 μs |     9.1443 μs |     1.4151 μs |      4.150 μs |             - |
| SelectGroupByOrdinalMatrix              |      3.020 μs |     7.9914 μs |     2.0753 μs |      3.300 μs |             - |
| DistinctOrderByOrdinalMatrix            |    349.680 μs |   230.2779 μs |    59.8024 μs |    344.900 μs |       84920 B |
| SelectDistinctOrderByOrdinal            |    306.250 μs |   236.1512 μs |    61.3277 μs |    295.750 μs |       84920 B |
| SelectDistinctOrderByOrdinalMatrix      |    284.925 μs |   244.8513 μs |    37.8910 μs |    282.350 μs |       84920 B |
| DistinctLikeOrderByOrdinalMatrix        |    496.560 μs |   327.2235 μs |    84.9789 μs |    460.200 μs |       97376 B |
| SelectDistinctLikeOrderByOrdinal        |    335.550 μs |    69.1372 μs |    10.6991 μs |    332.300 μs |       97376 B |
| SelectDistinctLikeOrderByOrdinalMatrix  |    349.125 μs |   176.0465 μs |    27.2434 μs |    353.200 μs |       97376 B |
| JoinTypedExpressionMatrix               |  1,584.475 μs |   269.7122 μs |    41.7383 μs |  1,600.550 μs |      462120 B |
| JoinNullAggregateMatrix                 |  1,700.675 μs |   563.5604 μs |    87.2116 μs |  1,707.200 μs |      486208 B |
| JoinCastNullMatrix                      |  1,746.960 μs |   967.6944 μs |   251.3072 μs |  1,719.000 μs |      453192 B |
| JoinCastTextComparisonMatrix            |  1,590.050 μs |   148.6581 μs |    23.0050 μs |  1,592.550 μs |      491552 B |
| JoinHavingCastMatrix                    |  1,700.475 μs |   293.5030 μs |    45.4199 μs |  1,711.000 μs |      449200 B |
| JoinLengthNumericMatrix                 |  1,538.440 μs |   535.5519 μs |   139.0811 μs |  1,451.600 μs |      524912 B |
| JoinTextCaseLengthMatrix                |  1,434.450 μs |   339.8705 μs |    52.5953 μs |  1,433.500 μs |      497976 B |
| JoinDistinctCaseMatrix                  |    978.675 μs |   250.9967 μs |    38.8420 μs |    978.200 μs |      403000 B |
| JoinDistinctHavingMatrix                |  1,350.275 μs |   370.8692 μs |    57.3924 μs |  1,339.400 μs |      461240 B |
| SelectJoinTypedExpressionMatrix         |  1,531.150 μs |   190.6353 μs |    29.5010 μs |  1,537.950 μs |      462120 B |
| SelectJoinNullAggregateMatrix           |  1,857.050 μs |   732.8394 μs |   190.3161 μs |  1,755.450 μs |      486208 B |
| SelectJoinCastNullMatrix                |  1,394.775 μs |   235.8867 μs |    36.5037 μs |  1,403.350 μs |      453192 B |
| SelectJoinCastTextComparisonMatrix      |  1,446.900 μs |   420.6442 μs |    65.0952 μs |  1,420.750 μs |      491552 B |
| SelectJoinHavingCastMatrix              |  1,763.570 μs |   423.1219 μs |   109.8834 μs |  1,762.650 μs |      449200 B |
| SelectJoinLengthNumericMatrix           |  1,491.025 μs |   402.5318 μs |    62.2922 μs |  1,493.900 μs |      524912 B |
| SelectJoinTextCaseLengthMatrix          |  1,431.150 μs |   219.9638 μs |    34.0396 μs |  1,432.600 μs |      497976 B |
| SelectJoinDistinctCaseMatrix            |    815.100 μs |   124.4969 μs |    19.2660 μs |    809.500 μs |      403000 B |
| SelectJoinDistinctHavingMatrix          |  1,320.675 μs |   356.8611 μs |    55.2247 μs |  1,323.950 μs |      461240 B |
| SelectJoinTemporalMatrix                |  1,404.420 μs |   686.6097 μs |   178.3104 μs |  1,409.400 μs |      412192 B |
| SelectJoinWindowMatrix                  |    866.525 μs |   290.2430 μs |    44.9154 μs |    857.450 μs |      347720 B |
| SelectJoinWindowTemporalMatrix          |  1,177.400 μs |   336.3394 μs |    52.0489 μs |  1,163.350 μs |      420392 B |
| SelectJoinWindowAggregateTemporalMatrix |  1,972.875 μs |    91.9260 μs |    14.2257 μs |  1,975.750 μs |      553608 B |
| StringSplitProjection                   |      2.420 μs |     4.6956 μs |     1.2194 μs |      2.500 μs |             - |
| SelectStringSplitFunction               |      3.140 μs |     4.0349 μs |     1.0479 μs |      3.200 μs |             - |
| ForJsonPathProjection                   |      2.800 μs |     1.9060 μs |     0.4950 μs |      2.800 μs |             - |
| SelectForJsonPath                       |      2.900 μs |     2.6381 μs |     0.4082 μs |      2.900 μs |             - |
| JoinWindowTemporalMatrix                |  1,272.900 μs |   295.6081 μs |    45.7457 μs |  1,280.700 μs |      420392 B |
| JoinTemporalMatrix                      |  1,491.000 μs |   570.6034 μs |    88.3015 μs |  1,497.550 μs |      412192 B |
| JoinWindowMatrix                        |    803.975 μs |    91.7077 μs |    14.1919 μs |    799.450 μs |      347720 B |
| JoinWindowAggregateTemporalMatrix       |  1,996.875 μs |   150.5106 μs |    23.2917 μs |  2,004.700 μs |      553608 B |
| ApplyTemporalComposite                  |  2,371.500 μs |   376.2376 μs |    58.2232 μs |  2,381.050 μs |     1049128 B |
| SelectApplyTemporalComposite            |  2,504.960 μs | 1,252.5867 μs |   325.2928 μs |  2,317.200 μs |     1049128 B |
| ApplyWindowTemporalComposite            |  2,921.625 μs |   278.5666 μs |    43.1085 μs |  2,918.900 μs |     1402704 B |
| SelectApplyWindowTemporalComposite      |  3,666.600 μs | 1,306.3475 μs |   339.2543 μs |  3,684.600 μs |     1402704 B |
| PartitionPruningSelect                  |    437.780 μs |   240.6548 μs |    62.4973 μs |    416.000 μs |      139272 B |
| SelectPartitionPruning                  |    347.620 μs |   172.9195 μs |    44.9066 μs |    336.000 μs |      139272 B |
| WindowLead                              |    375.325 μs |   148.3693 μs |    22.9603 μs |    371.950 μs |       85544 B |
| WindowRankDenseRank                     |    835.500 μs |   197.7830 μs |    51.3636 μs |    835.700 μs |      201584 B |
| WindowFirstLastValue                    |    614.480 μs |   158.7872 μs |    41.2365 μs |    593.500 μs |      146568 B |
| WindowNtile                             |    397.775 μs |   165.7483 μs |    25.6497 μs |    395.650 μs |      108424 B |
| WindowPercentRankCumeDist               |    752.250 μs |   310.7034 μs |    48.0817 μs |    758.900 μs |      160856 B |
| WindowNthValue                          |    393.325 μs |   141.3757 μs |    21.8781 μs |    401.250 μs |      120720 B |
| SelectWindowRankDenseRank               |    896.020 μs |   294.8980 μs |    76.5841 μs |    895.700 μs |      201584 B |
| SelectWindowFirstLastValue              |    492.925 μs |   130.7308 μs |    20.2307 μs |    485.450 μs |      146568 B |
| SelectWindowNtile                       |    381.240 μs |   192.4871 μs |    49.9883 μs |    365.500 μs |      108424 B |
| SelectWindowPercentRankCumeDist         |    679.200 μs |   139.0604 μs |    21.5198 μs |    680.750 μs |      160856 B |
| SelectWindowNthValue                    |    441.800 μs |   112.8125 μs |    17.4579 μs |    436.300 μs |      120720 B |
| InsertBatch10                           |  1,712.050 μs |   214.6538 μs |    33.2179 μs |  1,717.650 μs |      527104 B |
| BatchInsert10                           |  1,210.780 μs |   188.5187 μs |    48.9577 μs |  1,214.400 μs |      285336 B |
| BatchInsert100                          |  5,538.000 μs | 8,764.8506 μs | 2,276.2039 μs |  4,108.600 μs |     1297352 B |
| BatchMixedReadWrite                     |  1,165.120 μs |   433.9038 μs |   112.6834 μs |  1,197.600 μs |      280944 B |
| BatchScalar                             |  1,278.660 μs |   404.7982 μs |   105.1248 μs |  1,312.600 μs |      266472 B |
| BatchNonQuery                           |    964.525 μs |   304.7710 μs |    47.1636 μs |    951.200 μs |      259040 B |
| BatchReaderMultiResult                  |  1,239.140 μs |   373.6313 μs |    97.0309 μs |  1,242.100 μs |      264800 B |
| BatchTransactionControl                 |    967.660 μs |   152.7771 μs |    39.6757 μs |    993.200 μs |      202208 B |
| ParseMultiStatementBatch                |      7.200 μs |    19.6923 μs |     3.0474 μs |      6.800 μs |        2488 B |
| RowCountInBatch                         |    850.300 μs |   222.0567 μs |    57.6674 μs |    853.400 μs |      212120 B |
| BatchRowCountInBatch                    |    894.675 μs |   190.5256 μs |    29.4840 μs |    899.350 μs |      212120 B |
| RowCountAfterInsert                     |    665.060 μs |   213.3946 μs |    55.4179 μs |    642.300 μs |      172744 B |
| RowCountAfterUpdate                     |    956.580 μs |   247.7880 μs |    64.3498 μs |    966.400 μs |      225080 B |
| RowCountAfterSelect                     |    282.560 μs |   320.5210 μs |    83.2383 μs |    266.800 μs |       45488 B |
| ConnectionOpen                          |     42.325 μs |    66.3865 μs |    10.2734 μs |     44.300 μs |       19064 B |
| CreateSchema                            |    578.280 μs |   405.9603 μs |   105.4266 μs |    536.000 μs |      119288 B |
| CreateTable                             |    443.950 μs |    85.4173 μs |    13.2184 μs |    438.600 μs |      119288 B |
| InsertSingle                            |  1,078.800 μs |   311.8804 μs |    80.9944 μs |  1,103.200 μs |      227328 B |
| InsertCustomStartId                     |  1,259.020 μs |   247.9685 μs |    64.3966 μs |  1,249.600 μs |      337872 B |
| InsertDefaultColumns                    |  1,235.300 μs |   157.6264 μs |    40.9351 μs |  1,223.400 μs |      245480 B |
| InsertNullableColumns                   |    860.170 μs |   226.0138 μs |    58.6951 μs |    858.350 μs |      139304 B |
| InsertNotNullWithoutDefault             |    371.780 μs |   215.5569 μs |    55.9794 μs |    357.500 μs |       65024 B |
| CheckConstraintsValidInsert             |  1,163.740 μs |   474.8213 μs |   123.3096 μs |  1,152.300 μs |      187800 B |
| CheckConstraintsInvalidInsert           |    725.140 μs |   279.3228 μs |    72.5393 μs |    688.000 μs |      121616 B |
| CheckConstraintsInvalidUpdate           |  1,383.490 μs |   498.5103 μs |   129.4616 μs |  1,360.450 μs |      210960 B |
| InsertBatch100                          |  8,910.500 μs |   805.6557 μs |   124.6761 μs |  8,901.300 μs |     3542176 B |
| InsertBatch100Parallel                  | 10,752.875 μs | 1,627.7855 μs |   251.9016 μs | 10,829.950 μs |     5536776 B |
| SelectByPk                              |    177.450 μs |    77.8386 μs |    12.0456 μs |    173.300 μs |       46344 B |
| SelectJoin                              |    426.100 μs |   159.5359 μs |    41.4310 μs |    409.000 μs |       98504 B |
| SelectJoinCount                         |    331.200 μs |   110.8942 μs |    17.1610 μs |    337.300 μs |       98504 B |
| AllRowsCount                            |    372.660 μs |   209.0635 μs |    54.2931 μs |    365.300 μs |       86440 B |
| SelectAllRowsCount                      |    317.875 μs |    48.0202 μs |     7.4312 μs |    317.850 μs |       86440 B |
| AllRowsSnapshot                         |    412.050 μs |    92.1251 μs |    14.2565 μs |    414.350 μs |       93920 B |
| SelectAllRowsSnapshot                   |    329.975 μs |   116.9857 μs |    18.1037 μs |    325.150 μs |       93920 B |
| UpdateByPk                              |  1,039.150 μs |   168.7775 μs |    26.1185 μs |  1,031.700 μs |      277736 B |
| UpdateDeleteRoundTrip                   |  1,352.425 μs |   302.2845 μs |    46.7789 μs |  1,353.650 μs |      308000 B |
| ParameterUpdateDeleteRoundTrip          |  1,575.940 μs |   497.0238 μs |   129.0755 μs |  1,594.800 μs |      308000 B |
| DeleteByPk                              |  1,006.800 μs |   216.1713 μs |    33.4528 μs |    992.650 μs |      270080 B |
| ParameterProjection                     |  1,944.220 μs |   174.5772 μs |    45.3371 μs |  1,928.400 μs |      405344 B |
| ParameterInsertSingle                   |  1,112.990 μs |   224.1863 μs |    58.2205 μs |  1,125.150 μs |      230088 B |
| ParameterInsertRoundTrip                |  2,409.900 μs |   274.9810 μs |    71.4117 μs |  2,420.700 μs |      485376 B |
| ParameterInsertNullRoundTrip            |  2,549.360 μs |   398.5264 μs |   103.4961 μs |  2,511.900 μs |      301048 B |
| ParameterSelectByNameMatrix             |    393.280 μs |   197.8308 μs |    51.3760 μs |    399.000 μs |       79896 B |
| ParameterSelectByIdMatrix               |    335.660 μs |   218.7973 μs |    56.8210 μs |    300.300 μs |       54576 B |
| ParameterRoundTripMatrix                |  1,535.850 μs |   198.6439 μs |    30.7404 μs |  1,538.600 μs |      301696 B |
| ParameterTypeMatrix                     |  1,808.420 μs |   471.3231 μs |   122.4011 μs |  1,865.400 μs |      406432 B |
| ParameterDateCurrencyMatrix             |  1,723.470 μs |   485.3622 μs |   126.0470 μs |  1,658.750 μs |      212304 B |
| SelectParameterByName                   |    559.200 μs |   177.2112 μs |    46.0212 μs |    554.700 μs |       79896 B |
| SelectParameterById                     |    519.270 μs |   273.9285 μs |    71.1384 μs |    528.550 μs |       54576 B |
| SelectParameterRoundTripMatrix          |  1,840.180 μs |   538.5207 μs |   139.8521 μs |  1,872.500 μs |      301704 B |
| SelectParameterTypeMatrix               |  1,755.800 μs |   348.4924 μs |    90.5024 μs |  1,733.200 μs |      406432 B |
| SelectParameterDateCurrencyMatrix       |  1,123.300 μs |   201.1557 μs |    52.2395 μs |  1,110.500 μs |      212304 B |
| TypedFieldStorageMatrix                 |  4,052.220 μs |   674.2429 μs |   175.0987 μs |  4,109.100 μs |      686488 B |
| TypedFieldFunctionMatrix                |  2,831.900 μs |   858.6276 μs |   132.8736 μs |  2,817.100 μs |      585520 B |
| TypedFieldCalculationMatrix             |  3,462.840 μs |   876.9069 μs |   227.7299 μs |  3,458.000 μs |      630208 B |
| TypedFieldAndFunctionBlend              |  4,187.880 μs | 1,031.2553 μs |   267.8137 μs |  4,085.000 μs |     1002776 B |
| TypedFieldCompoundPredicateMatrix       |  1,726.020 μs |   397.6881 μs |   103.2783 μs |  1,678.900 μs |      341920 B |
| TypedFieldCastCalculationMatrix         |  2,760.675 μs |   377.8849 μs |    58.4781 μs |  2,769.800 μs |      682608 B |
| CastCalculationMatrix                   |  3,333.600 μs |   213.5828 μs |    33.0522 μs |  3,335.900 μs |      682624 B |
| TypedFieldNullComparisonMatrix          |  2,655.875 μs |   611.9567 μs |    94.7010 μs |  2,655.400 μs |      695024 B |
| NullComparisonMatrix                    |  3,621.720 μs |   634.7544 μs |   164.8437 μs |  3,603.000 μs |      695024 B |
| TypedFieldTextLengthMatrix              |  3,830.250 μs |   312.5047 μs |    48.3605 μs |  3,843.450 μs |      741040 B |
| TextLengthMatrix                        |  3,262.050 μs |   430.2724 μs |    66.5851 μs |  3,291.850 μs |      741040 B |
| TypedFieldTextCaseMatrix                |  3,386.250 μs |   374.4998 μs |    57.9543 μs |  3,383.600 μs |      655480 B |
| TextCaseMatrix                          |  3,197.140 μs |   844.4073 μs |   219.2899 μs |  3,143.400 μs |      655480 B |
| TypedFieldPredicateMatrix               |  2,275.360 μs |   458.3990 μs |   119.0448 μs |  2,268.500 μs |      532440 B |
| StoredProcedureCall                     |    305.320 μs |   189.8718 μs |    49.3091 μs |    286.500 μs |       13496 B |
| SequenceNextValue                       |    157.125 μs |    23.5922 μs |     3.6509 μs |    156.350 μs |       22672 B |
| SequenceNextValues                      |    184.880 μs |   138.8443 μs |    36.0574 μs |    179.300 μs |       22672 B |
| SequenceCurrentValue                    |    191.600 μs |    89.7310 μs |    13.8860 μs |    194.350 μs |       29544 B |
| SequenceInsertRoundTrip                 |  2,137.880 μs |   313.5534 μs |    81.4288 μs |  2,170.600 μs |      300608 B |
| SequenceInsertExpression                |  1,400.775 μs |   200.8923 μs |    31.0883 μs |  1,389.350 μs |      288112 B |
| SequenceSelectProjection                |    360.440 μs |   127.7470 μs |    33.1755 μs |    362.600 μs |       57416 B |
| SequenceExpressionFilter                |  1,533.140 μs |   673.5401 μs |   174.9162 μs |  1,432.500 μs |      299504 B |
| SequenceCaseWhereMatrix                 |    959.450 μs |   324.2822 μs |    50.1830 μs |    953.150 μs |      187624 B |
| SequenceTemporalMatrix                  |    566.925 μs |   327.2819 μs |    50.6472 μs |    570.900 μs |      128816 B |
| SequenceJoinAggregate                   |  3,322.520 μs | 1,057.4034 μs |   274.6043 μs |  3,205.000 μs |     1058288 B |
| ExecutionPlan                           |    196.775 μs |    90.5853 μs |    14.0182 μs |    202.400 μs |       45792 B |
| ExecutionPlanSelect                     |    218.750 μs |    39.1950 μs |     6.0655 μs |    219.850 μs |       45792 B |
| ExecutionPlanJoin                       |    380.440 μs |   178.3604 μs |    46.3196 μs |    365.600 μs |       83624 B |
| ExecutionPlanDml                        |    135.775 μs |   213.4990 μs |    33.0392 μs |    127.400 μs |       29912 B |
| DebugTraceSelect                        |    247.100 μs |   242.8928 μs |    63.0785 μs |    280.900 μs |       45888 B |
| DebugTraceBatch                         |    385.000 μs |   202.8078 μs |    52.6685 μs |    358.800 μs |       81960 B |
| DebugTraceJson                          |     28.540 μs |    49.9995 μs |    12.9847 μs |     33.400 μs |       17360 B |
| LastExecutionPlansHistory               |    289.360 μs |    61.7507 μs |    16.0365 μs |    285.700 μs |       55608 B |
| ParseStringAggregateWithinGroup         |      5.090 μs |     6.5608 μs |     1.7038 μs |      5.050 μs |        1144 B |
| Upsert                                  |  1,236.280 μs |   341.1255 μs |    88.5892 μs |  1,203.000 μs |      294888 B |
| MergeInsertThenUpdate                   |      3.060 μs |     4.0806 μs |     1.0597 μs |      3.400 μs |             - |
| UpsertInsertThenUpdate                  |  1,377.375 μs |   266.9161 μs |    41.3056 μs |  1,365.900 μs |      330792 B |
| StringAggregate                         |    465.875 μs |   166.2690 μs |    25.7303 μs |    464.350 μs |       76720 B |
| DateScalar                              |    149.825 μs |   127.5446 μs |    19.7377 μs |    148.300 μs |       30144 B |
| ScalarTemporalMatrix                    |    655.300 μs |   297.3623 μs |    77.2241 μs |    643.900 μs |      157008 B |
| MathFunctions                           |    887.875 μs |   208.9768 μs |    32.3394 μs |    883.050 μs |      374864 B |
| MathLogBaseFunction                     |      2.360 μs |     4.2671 μs |     1.1082 μs |      2.700 μs |             - |
| MathLog2Function                        |      2.000 μs |     4.2182 μs |     1.0954 μs |      1.900 μs |             - |
| MathPiFunction                          |      2.860 μs |     9.4345 μs |     2.4501 μs |      2.400 μs |             - |
| MathRandFunction                        |    232.175 μs |   191.4046 μs |    29.6201 μs |    232.500 μs |       30920 B |
| MathRemainderFunction                   |      2.550 μs |     0.8342 μs |     0.1291 μs |      2.550 μs |             - |
| MathTruncFunction                       |      2.680 μs |     6.4972 μs |     1.6873 μs |      2.300 μs |             - |
| MathCotFunction                         |    197.960 μs |   102.9191 μs |    26.7278 μs |    186.400 μs |       30576 B |
| MySqlUtilityMathFunctions               |      2.250 μs |     2.3264 μs |     0.6042 μs |      2.350 μs |             - |
| GreatestLeastModFunctions               |      3.200 μs |     6.0334 μs |     1.5668 μs |      3.300 μs |             - |
| Db2AliasMathFunctions                   |    404.375 μs |    89.9624 μs |    13.9218 μs |    404.450 μs |      124104 B |
| FirebirdAliasMathFunctions              |      2.780 μs |     2.2683 μs |     0.5891 μs |      2.700 μs |             - |
| MathTranscendentalFunctions             |    549.175 μs |   226.9844 μs |    35.1261 μs |    534.500 μs |      245552 B |
| SqlServerMetadataFunctions              |    165.520 μs |   140.4798 μs |    36.4821 μs |    159.100 μs |       25136 B |
| ScopeIdentity                           |    144.625 μs |    87.6092 μs |    13.5576 μs |    147.150 μs |       24720 B |
| SqlServerSystemFunctions                |    187.320 μs |   141.3846 μs |    36.7171 μs |    191.800 μs |       25048 B |
| SqlServerSpecialFunctions               |    197.700 μs |   167.7723 μs |    43.5699 μs |    183.000 μs |       24792 B |
| SqlServerContextFunctions               |    181.950 μs |    70.5778 μs |    10.9220 μs |    181.900 μs |       24824 B |
| SqlServerTransactionStateFunctions      |    169.925 μs |   146.2861 μs |    22.6379 μs |    171.050 μs |       24864 B |
| SqlServerSessionFunctions               |    166.900 μs |    84.3184 μs |    13.0484 μs |    171.600 μs |       24888 B |
| StringBasicFunctions                    |    169.500 μs |   124.4568 μs |    32.3210 μs |    163.200 μs |       24744 B |
| StringUtilityFunctions                  |    185.000 μs |   156.3041 μs |    40.5917 μs |    164.000 μs |       24832 B |
| StringMetadataFunctions                 |    158.640 μs |   140.4708 μs |    36.4798 μs |    135.600 μs |       24256 B |
| StringEscape                            |      3.550 μs |     3.2310 μs |     0.5000 μs |      3.600 μs |             - |
| Translate                               |      3.620 μs |     2.8086 μs |     0.7294 μs |      3.200 μs |             - |
| FormatMessage                           |      3.320 μs |     2.5455 μs |     0.6611 μs |      3.300 μs |             - |
| IsJson                                  |      3.280 μs |     2.0985 μs |     0.5450 μs |      3.000 μs |             - |
| Format                                  |      3.250 μs |     2.0091 μs |     0.3109 μs |      3.250 μs |             - |
| ParseFamily                             |    131.680 μs |    73.2009 μs |    19.0100 μs |    134.700 μs |       24160 B |
| Soundex                                 |    147.620 μs |   131.8016 μs |    34.2285 μs |    163.700 μs |       24128 B |
| Compression                             |    117.280 μs |   149.2743 μs |    38.7661 μs |    113.600 μs |       24168 B |
| ApproxCountDistinct                     |    139.450 μs |    60.9817 μs |     9.4370 μs |    139.450 μs |       24240 B |
| PercentileAggregateFunctions            |      3.550 μs |     2.2694 μs |     0.3512 μs |      3.550 μs |             - |
| SqlServerAggregateFunctions             |    115.320 μs |   122.6264 μs |    31.8457 μs |    101.500 μs |       24368 B |
| StringAggregateOrdered                  |    473.760 μs |   144.6850 μs |    37.5742 μs |    449.800 μs |       76720 B |
| StringAggregateDistinct                 |    493.860 μs |   263.4400 μs |    68.4145 μs |    459.500 μs |       90056 B |
| StringAggregateCustomSeparator          |    563.540 μs |   202.5332 μs |    52.5972 μs |    533.700 μs |       76720 B |
| StringAggregateLargeGroup               |    458.250 μs |   129.0442 μs |    19.9697 μs |    449.450 μs |       85792 B |
| StringAggregateSummaryMatrix            |    886.720 μs |   118.8666 μs |    30.8693 μs |    875.100 μs |      215408 B |
| StringAggregateGroupCaseMatrix          |  2,153.990 μs | 1,318.0253 μs |   342.2870 μs |  1,947.950 μs |      595216 B |
| StringAggregationSummaryMatrix          |    922.280 μs |   311.7047 μs |    80.9487 μs |    923.100 μs |      215408 B |
| StringAggregationGroupCaseMatrix        |  2,654.180 μs | 1,909.0344 μs |   495.7702 μs |  2,394.800 μs |      596504 B |
| StringAggregationVariants               |  1,868.825 μs |   114.3746 μs |    17.6996 μs |  1,862.150 μs |      403864 B |
| SequenceNextValue                       |    148.800 μs |   166.8070 μs |    25.8136 μs |    154.450 μs |       22672 B |
| ParseJsonExtract                        |      6.400 μs |    15.2234 μs |     2.3558 μs |      6.650 μs |         800 B |
| JsonInsertCast                          |    221.900 μs |   171.9697 μs |    44.6600 μs |    194.700 μs |       36720 B |
| JsonInsertCastReturnsNull               |    186.300 μs |   142.7543 μs |    37.0728 μs |    163.900 μs |       36720 B |
| JsonScalarRead                          |    240.300 μs |   174.9064 μs |    27.0670 μs |    247.100 μs |       36712 B |
| JsonPathRead                            |    237.280 μs |   119.0507 μs |    30.9171 μs |    233.100 μs |       38152 B |
| JsonMissingPathRead                     |    221.825 μs |    86.9009 μs |    13.4480 μs |    222.900 μs |       36096 B |
| JsonMissingPathReturnsNull              |    208.140 μs |    47.5314 μs |    12.3437 μs |    202.500 μs |       36096 B |
| JsonQueryRootFragment                   |    199.650 μs |    81.0853 μs |    12.5480 μs |    202.350 μs |       37256 B |
| JsonModifyReplace                       |      2.275 μs |     4.7596 μs |     0.7365 μs |      2.550 μs |             - |
| JsonTypedFieldMatrix                    |  2,946.190 μs |   257.7730 μs |    66.9428 μs |  2,950.650 μs |      610256 B |
| JsonEachFromArray                       |      2.220 μs |     3.4377 μs |     0.8927 μs |      2.400 μs |             - |
| JsonEachFromObject                      |      2.670 μs |     2.3955 μs |     0.6221 μs |      2.650 μs |             - |
| JsonTreeStructure                       |      2.680 μs |     4.4022 μs |     1.1432 μs |      3.000 μs |             - |
| OpenJsonArray                           |      3.200 μs |     2.4179 μs |     0.3742 μs |      3.250 μs |             - |
| CreateTableWithFK                       |    768.000 μs |   168.6179 μs |    26.0938 μs |    762.550 μs |      231888 B |
| CreateTableWithFKInsert                 |    880.225 μs |    29.4588 μs |     4.5588 μs |    879.550 μs |      232000 B |
| InsertInTableWithFK                     |    714.480 μs |   226.8973 μs |    58.9245 μs |    673.800 μs |      232000 B |
| DropTable                               |    475.760 μs |   162.0793 μs |    42.0915 μs |    459.500 μs |      119288 B |
| TempTableCreateAndUse                   |  1,199.150 μs |   202.1963 μs |    31.2901 μs |  1,203.450 μs |      274392 B |
| TempTableCrossConnectionIsolation       |    696.100 μs |   199.6458 μs |    30.8954 μs |    703.450 μs |      160376 B |
| ResetVolatileData                       |     43.040 μs |    91.6533 μs |    23.8021 μs |     33.900 μs |       20576 B |
| ResetAllVolatileData                    |     38.900 μs |    56.7773 μs |     8.7864 μs |     37.500 μs |       22344 B |
| ConnectionReopenAfterClose              |     40.500 μs |    50.7640 μs |     7.8558 μs |     42.150 μs |       19576 B |
| FluentSchemaBuild                       |      3.280 μs |     6.0603 μs |     1.5738 μs |      3.700 μs |         216 B |
| FluentSeed100                           |     11.000 μs |    13.8895 μs |     2.1494 μs |     11.800 μs |        8040 B |
| FluentSeed1000                          |     46.900 μs |    38.9117 μs |     6.0216 μs |     46.550 μs |       80040 B |
| FluentScenarioCompose                   |      9.950 μs |     5.6458 μs |     0.8737 μs |      9.950 μs |        1320 B |
| SchemaSnapshotExport                    |     30.130 μs |    35.8683 μs |     9.3149 μs |     33.850 μs |        5192 B |
| SchemaSnapshotToJson                    |     21.660 μs |    31.9436 μs |     8.2957 μs |     22.200 μs |       16680 B |
| SchemaSnapshotLoadJson                  |     14.175 μs |     3.5147 μs |     0.5439 μs |     14.250 μs |         368 B |
| SchemaSnapshotApply                     |     34.850 μs |    34.8888 μs |     5.3991 μs |     34.950 μs |        5192 B |
| SchemaSnapshotRoundTrip                 |    118.360 μs |   140.1112 μs |    36.3864 μs |    108.400 μs |       11480 B |
| SchemaSnapshotCompare                   |     55.225 μs |    46.6201 μs |     7.2145 μs |     52.750 μs |       33376 B |
| TemporalCurrentTimestamp                |    191.175 μs |    64.8980 μs |    10.0430 μs |    191.450 μs |       30144 B |
| TemporalDateAdd                         |    194.400 μs |    78.3741 μs |    12.1285 μs |    192.200 μs |       34568 B |
| TemporalNowWhere                        |    105.500 μs |   112.9125 μs |    29.3230 μs |     87.700 μs |       15624 B |
| TemporalNowOrderBy                      |    160.550 μs |    37.4219 μs |     5.7911 μs |    161.350 μs |       48672 B |
| TemporalFieldMatrix                     |  2,352.650 μs |   611.6264 μs |    94.6499 μs |  2,311.200 μs |      589976 B |
| TemporalComparisonMatrix                |  2,919.440 μs |   711.2550 μs |   184.7107 μs |  2,968.100 μs |      547112 B |
| TemporalArithmeticMatrix                |  2,476.525 μs |   135.2563 μs |    20.9311 μs |  2,472.100 μs |      634520 B |
| TemporalDateTrunc                       |      2.840 μs |     1.8587 μs |     0.4827 μs |      3.000 μs |             - |
| TemporalTimeZoneOffset                  |      3.380 μs |     7.4885 μs |     1.9447 μs |      4.200 μs |             - |
| TemporalFromParts                       |      3.180 μs |     2.5745 μs |     0.6686 μs |      3.100 μs |             - |
| TemporalEndOfMonth                      |      2.280 μs |     5.4687 μs |     1.4202 μs |      3.000 μs |             - |
| TemporalDateDiffBig                     |      3.300 μs |     6.4606 μs |     1.6778 μs |      3.500 μs |             - |
| SavepointCreate                         |     40.100 μs |    66.3133 μs |    17.2214 μs |     51.100 μs |        4024 B |
| RollbackToSavepoint                     |  1,161.210 μs |   194.5442 μs |    50.5225 μs |  1,169.150 μs |      221832 B |
| ReleaseSavepoint                        |     70.520 μs |    72.7519 μs |    18.8934 μs |     67.000 μs |        6312 B |
| NestedSavepointFlow                     |  1,298.125 μs |   181.7519 μs |    28.1263 μs |  1,303.700 μs |      255776 B |
| TransactionCommit                       |  1,888.280 μs |   437.8971 μs |   113.7205 μs |  1,840.000 μs |      187928 B |
| TransactionRollback                     |  1,941.100 μs |   478.2540 μs |   124.2010 μs |  1,994.100 μs |      187928 B |
| TransactionalUpdateDeleteCommit         |  2,375.280 μs |   472.5750 μs |   122.7262 μs |  2,303.600 μs |      311080 B |
| ParameterTransactionCommit              |  4,528.740 μs | 1,876.5674 μs |   487.3386 μs |  4,636.700 μs |      486456 B |
| ParameterTransactionRollback            |  1,603.270 μs |   294.1392 μs |    76.3870 μs |  1,637.850 μs |      255248 B |
| TempTableRollback                       |    659.660 μs |   206.0632 μs |    53.5140 μs |    659.800 μs |      130584 B |
