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
| CteSimple                               |    654.725 μs |    195.177 μs |    30.2038 μs |    662.150 μs |       58512 B |
| SelectCteSimple                         |    793.420 μs |    403.175 μs |   104.7032 μs |    822.800 μs |       58512 B |
| WindowRowNumber                         |    543.460 μs |    195.509 μs |    50.7732 μs |    522.900 μs |       73816 B |
| WindowLag                               |    663.250 μs |    239.580 μs |    37.0752 μs |    671.500 μs |       85928 B |
| SelectExistsPredicate                   |  1,131.850 μs |    456.970 μs |    70.7166 μs |  1,145.550 μs |      160800 B |
| SelectNotExistsPredicate                |  1,195.880 μs |    524.080 μs |   136.1018 μs |  1,117.500 μs |      152888 B |
| SelectLeftJoinAntiJoin                  |  1,083.250 μs |    296.636 μs |    45.9048 μs |  1,079.200 μs |      224880 B |
| SelectCorrelatedCount                   |  1,847.830 μs |    504.408 μs |   130.9932 μs |  1,812.050 μs |      225640 B |
| SelectScalarCaseMatrix                  |  2,702.975 μs |    162.115 μs |    25.0875 μs |  2,701.800 μs |      430344 B |
| GroupByHaving                           |    982.500 μs |    201.982 μs |    31.2569 μs |    993.750 μs |      218464 B |
| SelectGroupByHaving                     |    918.700 μs |    578.566 μs |    89.5338 μs |    895.450 μs |      218464 B |
| UnionAllProjection                      |  1,148.780 μs |    512.353 μs |   133.0566 μs |  1,148.900 μs |       97520 B |
| SelectUnionAllProjection                |    999.190 μs |    375.829 μs |    97.6016 μs |    963.450 μs |       97520 B |
| UnionDistinctProjection                 |  1,230.140 μs |    622.854 μs |   161.7533 μs |  1,159.800 μs |      120680 B |
| SelectUnionDistinctProjection           |  1,392.180 μs |    394.429 μs |   102.4321 μs |  1,368.200 μs |      120680 B |
| DistinctProjection                      |    587.240 μs |    316.851 μs |    82.2851 μs |    573.700 μs |       61288 B |
| SelectDistinctProjection                |    623.770 μs |    343.869 μs |    89.3018 μs |    635.450 μs |       61288 B |
| MultiJoinAggregate                      |  1,526.675 μs |    440.394 μs |    68.1515 μs |  1,531.350 μs |      290096 B |
| SelectMultiJoinAggregate                |  1,852.120 μs |    657.854 μs |   170.8427 μs |  1,893.200 μs |      290096 B |
| SelectScalarSubquery                    |    918.660 μs |    513.333 μs |   133.3109 μs |    947.300 μs |       68168 B |
| SelectInSubquery                        |  1,021.125 μs |    154.737 μs |    23.9457 μs |  1,020.750 μs |      131960 B |
| SelectNotInSubquery                     |  1,105.275 μs |    260.097 μs |    40.2502 μs |  1,117.550 μs |      132800 B |
| SelectBetweenLikeOrderByMatrix          |    787.050 μs |    414.669 μs |    64.1705 μs |    787.700 μs |       92288 B |
| CrossApplyProjection                    |  1,621.260 μs |    420.970 μs |   109.3245 μs |  1,612.200 μs |      222952 B |
| SelectCrossApplyProjection              |  1,736.920 μs |    490.809 μs |   127.4616 μs |  1,737.400 μs |      222952 B |
| OuterApplyProjection                    |  1,675.460 μs |  1,067.382 μs |   277.1957 μs |  1,588.800 μs |      172192 B |
| SelectOuterApplyProjection              |  1,404.660 μs |    556.038 μs |   144.4012 μs |  1,361.300 μs |      172192 B |
| PagedNameProjection                     |    624.610 μs |    177.059 μs |    45.9816 μs |    611.850 μs |       79312 B |
| SelectPagedNameProjection               |    529.225 μs |    321.946 μs |    49.8214 μs |    510.700 μs |       79312 B |
| ParseSimpleSelect                       |     13.000 μs |     38.355 μs |     9.9607 μs |     13.400 μs |         360 B |
| ParseComplexJoin                        |     15.640 μs |     22.394 μs |     5.8158 μs |     16.600 μs |        2184 B |
| ParseInsertReturning                    |     10.280 μs |     21.645 μs |     5.6211 μs |     11.200 μs |        1040 B |
| ParseOnConflictDoUpdate                 |     11.130 μs |     19.267 μs |     5.0037 μs |     12.650 μs |        1616 B |
| ParseAutoDialectTopLimitFetch           |     11.620 μs |     31.682 μs |     8.2278 μs |      9.300 μs |         648 B |
| PivotCount                              |  1,035.220 μs |    654.244 μs |   169.9050 μs |  1,075.100 μs |       61816 B |
| SelectPivotCount                        |    621.170 μs |    189.803 μs |    49.2912 μs |    637.550 μs |       61816 B |
| ReturningInsert                         |  1,685.390 μs |    356.016 μs |    92.4561 μs |  1,714.550 μs |      178920 B |
| BatchReturningInsert                    |  1,577.420 μs |    296.096 μs |    76.8951 μs |  1,574.600 μs |      178920 B |
| ReturningUpdate                         |  3,023.250 μs |    269.893 μs |    41.7662 μs |  3,008.150 μs |      288544 B |
| MergeBasic                              |  2,524.200 μs |    522.577 μs |    80.8693 μs |  2,514.950 μs |      294776 B |
| RelationalComposite                     | 16,966.575 μs |  2,890.864 μs |   447.3643 μs | 16,854.350 μs |     2912128 B |
| SelectRelationalComposite               | 16,654.825 μs |  1,114.912 μs |   172.5339 μs | 16,634.950 μs |     2912128 B |
| SelectApplyProjection                   |  2,423.875 μs |    643.110 μs |    99.5220 μs |  2,389.350 μs |      394208 B |
| SelectWindowFunctions                   |  1,665.720 μs |    541.612 μs |   140.6549 μs |  1,596.400 μs |      244736 B |
| SelectScalarSubqueryCaseMatrix          |  2,330.600 μs |    460.992 μs |    71.3390 μs |  2,303.000 μs |      430344 B |
| SelectRangeAndPivot                     |  3,690.800 μs |    841.348 μs |   130.1995 μs |  3,710.800 μs |      672264 B |
| InListPredicate                         |    750.230 μs |    294.611 μs |    76.5097 μs |    727.950 μs |       73464 B |
| BetweenPredicate                        |    660.970 μs |    175.428 μs |    45.5582 μs |    661.250 μs |       72440 B |
| LikePredicate                           |    720.780 μs |    399.121 μs |   103.6504 μs |    752.900 μs |       79296 B |
| NotLikePredicate                        |    846.470 μs |    445.015 μs |   115.5690 μs |    819.650 μs |       81992 B |
| NotEqualPredicate                       |    738.875 μs |    202.604 μs |    31.3532 μs |    728.800 μs |       81400 B |
| EqualPredicate                          |    803.925 μs |    332.205 μs |    51.4092 μs |    804.150 μs |       80136 B |
| GreaterThanPredicate                    |    830.760 μs |    286.489 μs |    74.4003 μs |    785.700 μs |       72424 B |
| LessThanPredicate                       |    790.880 μs |    423.933 μs |   110.0939 μs |    805.300 μs |       72424 B |
| GreaterThanOrEqualPredicate             |    796.875 μs |    487.316 μs |    75.4126 μs |    785.050 μs |       72800 B |
| LessThanOrEqualPredicate                |    638.400 μs |    180.811 μs |    27.9808 μs |    632.200 μs |       72800 B |
| NotInSubqueryNull                       |  1,646.400 μs |    597.832 μs |    92.5151 μs |  1,652.800 μs |      303328 B |
| SelectInListPredicate                   |    837.420 μs |    487.471 μs |   126.5946 μs |    814.000 μs |       73464 B |
| SelectBetweenPredicate                  |    713.860 μs |    261.912 μs |    68.0177 μs |    718.400 μs |       72440 B |
| SelectLikePredicate                     |    799.580 μs |    570.326 μs |   148.1118 μs |    747.600 μs |       79296 B |
| SelectNotLikePredicate                  |    874.590 μs |    226.070 μs |    58.7096 μs |    840.850 μs |       81992 B |
| SelectNotEqualPredicate                 |    627.250 μs |     59.400 μs |     9.1922 μs |    630.000 μs |       81400 B |
| SelectEqualPredicate                    |    661.175 μs |    310.520 μs |    48.0533 μs |    651.750 μs |       80136 B |
| SelectGreaterThanPredicate              |    851.840 μs |    374.005 μs |    97.1279 μs |    900.600 μs |       72424 B |
| SelectLessThanPredicate                 |    649.425 μs |    314.188 μs |    48.6209 μs |    660.900 μs |       72424 B |
| SelectGreaterThanOrEqualPredicate       |    702.100 μs |    455.357 μs |   118.2549 μs |    640.400 μs |       72800 B |
| SelectLessThanOrEqualPredicate          |    632.100 μs |    423.230 μs |   109.9114 μs |    564.800 μs |       72800 B |
| SelectNotInSubqueryNull                 |  1,780.125 μs |    319.576 μs |    49.4547 μs |  1,799.700 μs |      303328 B |
| SelectBetweenLikeOrderBy                |    952.670 μs |    397.470 μs |   103.2217 μs |    959.950 μs |       92288 B |
| CteMaterializedHint                     |      5.450 μs |     17.032 μs |     4.4232 μs |      2.550 μs |             - |
| SelectCteMaterializedHint               |      3.230 μs |     12.720 μs |     3.3033 μs |      1.350 μs |             - |
| DistinctOnProjection                    |      4.575 μs |     12.809 μs |     1.9822 μs |      5.300 μs |             - |
| SelectDistinctOnProjection              |      9.620 μs |      8.693 μs |     2.2577 μs |      9.200 μs |             - |
| OrderByNameMatrix                       |    630.525 μs |    500.177 μs |    77.4029 μs |    651.550 μs |       70768 B |
| SelectOrderByName                       |    626.850 μs |    428.630 μs |    66.3309 μs |    621.250 μs |       70768 B |
| SelectOrderByNameMatrix                 |    631.500 μs |    437.528 μs |   113.6247 μs |    634.300 μs |       70768 B |
| OrderByOrdinalMatrix                    |    660.460 μs |    454.780 μs |   118.1049 μs |    625.900 μs |       77688 B |
| SelectOrderByOrdinal                    |    558.860 μs |    303.894 μs |    78.9203 μs |    549.400 μs |       77688 B |
| SelectOrderByOrdinalMatrix              |    618.700 μs |    335.342 μs |    51.8945 μs |    622.400 μs |       77688 B |
| OrderByNameDescendingMatrix             |    595.320 μs |    309.717 μs |    80.4325 μs |    593.800 μs |       71400 B |
| SelectOrderByNameDescending             |    538.210 μs |    476.567 μs |   123.7629 μs |    481.950 μs |       71400 B |
| SelectOrderByNameDescendingMatrix       |    603.460 μs |    360.046 μs |    93.5029 μs |    569.500 μs |       71400 B |
| NamePaginationMatrix                    |  1,080.225 μs |    461.828 μs |    71.4683 μs |  1,106.000 μs |      114824 B |
| SelectNamePaginationMatrix              |  1,050.920 μs |    480.870 μs |   124.8803 μs |  1,080.000 μs |      114824 B |
| GroupByNameInitialMatrix                |  3,098.300 μs |  1,031.590 μs |   159.6397 μs |  3,075.900 μs |      376976 B |
| SelectGroupByNameInitialMatrix          |  3,677.400 μs |    548.270 μs |    84.8454 μs |  3,683.000 μs |      376976 B |
| GroupByNameHavingMatrix                 |    783.650 μs |    120.006 μs |    18.5711 μs |    781.200 μs |      111152 B |
| SelectGroupByNameHaving                 |    805.100 μs |    391.618 μs |   101.7020 μs |    794.400 μs |      111152 B |
| SelectGroupByNameHavingMatrix           |    918.680 μs |    489.954 μs |   127.2394 μs |    861.500 μs |      111152 B |
| GroupByOrdinalMatrix                    |  1,261.525 μs |    508.880 μs |    78.7498 μs |  1,267.000 μs |      163312 B |
| SelectGroupByOrdinal                    |  1,554.625 μs |    569.629 μs |    88.1508 μs |  1,547.750 μs |      163312 B |
| SelectGroupByOrdinalMatrix              |  1,515.860 μs |    640.156 μs |   166.2464 μs |  1,504.500 μs |      163312 B |
| DistinctOrderByOrdinalMatrix            |    637.700 μs |    472.549 μs |   122.7194 μs |    613.100 μs |       84640 B |
| SelectDistinctOrderByOrdinal            |    755.925 μs |    324.105 μs |    50.1556 μs |    764.550 μs |       84640 B |
| SelectDistinctOrderByOrdinalMatrix      |    638.225 μs |    214.549 μs |    33.2016 μs |    645.000 μs |       84640 B |
| DistinctLikeOrderByOrdinalMatrix        |    955.600 μs |    447.958 μs |   116.3333 μs |    994.600 μs |       97464 B |
| SelectDistinctLikeOrderByOrdinal        |  1,075.900 μs |    493.104 μs |   128.0575 μs |  1,150.800 μs |       97464 B |
| SelectDistinctLikeOrderByOrdinalMatrix  |    728.700 μs |    274.911 μs |    71.3935 μs |    736.400 μs |       97464 B |
| JoinTypedExpressionMatrix               |  2,882.020 μs |    976.759 μs |   253.6613 μs |  2,785.500 μs |      471056 B |
| JoinNullAggregateMatrix                 |  3,366.075 μs |    544.821 μs |    84.3117 μs |  3,336.600 μs |      499992 B |
| JoinCastNullMatrix                      |  4,259.280 μs |  4,084.939 μs | 1,060.8456 μs |  3,784.600 μs |      467352 B |
| JoinCastTextComparisonMatrix            |  3,047.325 μs |    312.627 μs |    48.3794 μs |  3,042.650 μs |      514488 B |
| JoinHavingCastMatrix                    |  4,911.775 μs |    906.399 μs |   140.2662 μs |  4,869.000 μs |      472264 B |
| JoinLengthNumericMatrix                 |  3,096.775 μs |    644.238 μs |    99.6965 μs |  3,069.950 μs |      543904 B |
| JoinTextCaseLengthMatrix                |  2,961.200 μs |    704.375 μs |   109.0028 μs |  2,940.950 μs |      514520 B |
| JoinDistinctCaseMatrix                  |  2,286.175 μs |    360.893 μs |    55.8486 μs |  2,284.500 μs |      411008 B |
| JoinDistinctHavingMatrix                |  2,711.650 μs |    387.399 μs |    59.9504 μs |  2,709.000 μs |      492472 B |
| SelectJoinTypedExpressionMatrix         |  3,785.800 μs |    964.877 μs |   149.3158 μs |  3,730.200 μs |      471056 B |
| SelectJoinNullAggregateMatrix           |  2,936.200 μs |    187.714 μs |    29.0489 μs |  2,937.400 μs |      499992 B |
| SelectJoinCastNullMatrix                |  3,570.540 μs |  1,604.951 μs |   416.8007 μs |  3,395.100 μs |      467352 B |
| SelectJoinCastTextComparisonMatrix      |  3,152.900 μs |    644.022 μs |    99.6631 μs |  3,130.650 μs |      514488 B |
| SelectJoinHavingCastMatrix              |  4,392.400 μs |    699.713 μs |   108.2813 μs |  4,424.250 μs |      472264 B |
| SelectJoinLengthNumericMatrix           |  3,912.000 μs |    199.687 μs |    30.9018 μs |  3,916.100 μs |      543904 B |
| SelectJoinTextCaseLengthMatrix          |  4,839.940 μs |  1,754.869 μs |   455.7340 μs |  5,131.800 μs |      514520 B |
| SelectJoinDistinctCaseMatrix            |  2,311.325 μs |    383.049 μs |    59.2772 μs |  2,310.700 μs |      411008 B |
| SelectJoinDistinctHavingMatrix          |  3,225.850 μs |  1,058.797 μs |   163.8500 μs |  3,298.600 μs |      492472 B |
| SelectJoinTemporalMatrix                |  3,303.500 μs |    801.264 μs |   123.9965 μs |  3,317.650 μs |      434416 B |
| SelectJoinWindowMatrix                  |  2,114.575 μs |    287.536 μs |    44.4965 μs |  2,111.700 μs |      352880 B |
| SelectJoinWindowTemporalMatrix          |  2,372.775 μs |    336.405 μs |    52.0591 μs |  2,372.450 μs |      433832 B |
| SelectJoinWindowAggregateTemporalMatrix |  4,289.300 μs |    792.915 μs |   122.7044 μs |  4,288.900 μs |      582456 B |
| StringSplitProjection                   |      4.580 μs |     14.767 μs |     3.8350 μs |      2.400 μs |             - |
| SelectStringSplitFunction               |      4.740 μs |      9.785 μs |     2.5413 μs |      5.600 μs |             - |
| ForJsonPathProjection                   |      3.960 μs |     10.349 μs |     2.6876 μs |      5.000 μs |             - |
| SelectForJsonPath                       |      4.725 μs |     13.983 μs |     2.1639 μs |      5.650 μs |             - |
| JoinWindowTemporalMatrix                |  2,847.075 μs |    114.996 μs |    17.7958 μs |  2,840.950 μs |      433832 B |
| JoinTemporalMatrix                      |  2,810.275 μs |    317.940 μs |    49.2015 μs |  2,809.500 μs |      434416 B |
| JoinWindowMatrix                        |  1,923.725 μs |    236.864 μs |    36.6550 μs |  1,915.000 μs |      352880 B |
| JoinWindowAggregateTemporalMatrix       |  5,674.425 μs |    750.237 μs |   116.1000 μs |  5,649.350 μs |      582456 B |
| ApplyTemporalComposite                  |  4,493.800 μs |    366.468 μs |    56.7113 μs |  4,490.050 μs |      828200 B |
| SelectApplyTemporalComposite            |  6,113.700 μs |  1,666.994 μs |   432.9131 μs |  5,951.500 μs |      828200 B |
| ApplyWindowTemporalComposite            |  6,866.820 μs |  2,820.469 μs |   732.4668 μs |  7,082.000 μs |     1179320 B |
| SelectApplyWindowTemporalComposite      |  8,142.400 μs |  1,780.761 μs |   462.4581 μs |  8,134.300 μs |     1179320 B |
| PartitionPruningSelect                  |    796.725 μs |    497.747 μs |    77.0269 μs |    831.400 μs |      138808 B |
| SelectPartitionPruning                  |    838.575 μs |    434.888 μs |    67.2994 μs |    834.000 μs |      138808 B |
| WindowLead                              |    783.790 μs |    293.132 μs |    76.1256 μs |    742.250 μs |       85952 B |
| WindowRankDenseRank                     |  2,398.450 μs |    763.031 μs |   118.0799 μs |  2,394.700 μs |      199320 B |
| WindowFirstLastValue                    |  1,340.670 μs |    246.715 μs |    64.0712 μs |  1,379.750 μs |      147400 B |
| WindowNtile                             |    983.300 μs |    207.537 μs |    32.1166 μs |    980.700 μs |      108520 B |
| WindowPercentRankCumeDist               |  2,081.880 μs |    898.907 μs |   233.4433 μs |  2,002.500 μs |      163576 B |
| WindowNthValue                          |    948.730 μs |    265.770 μs |    69.0196 μs |    946.850 μs |      121112 B |
| SelectWindowRankDenseRank               |  2,172.275 μs |    493.691 μs |    76.3992 μs |  2,203.100 μs |      199320 B |
| SelectWindowFirstLastValue              |  1,574.020 μs |  1,472.517 μs |   382.4081 μs |  1,817.500 μs |      147400 B |
| SelectWindowNtile                       |    941.350 μs |    365.829 μs |    56.6125 μs |    918.900 μs |      108520 B |
| SelectWindowPercentRankCumeDist         |  1,882.110 μs |    825.617 μs |   214.4100 μs |  1,848.650 μs |      163576 B |
| SelectWindowNthValue                    |    872.900 μs |    306.072 μs |    79.4858 μs |    910.300 μs |      121112 B |
| InsertBatch10                           |  3,458.475 μs |  1,069.613 μs |   165.5239 μs |  3,496.300 μs |      543296 B |
| BatchInsert10                           |  2,276.010 μs |    591.962 μs |   153.7307 μs |  2,220.550 μs |      297640 B |
| BatchInsert100                          |  8,374.050 μs |  7,968.718 μs | 1,233.1679 μs |  7,997.350 μs |     1307992 B |
| BatchMixedReadWrite                     |  2,650.400 μs |    411.061 μs |    63.6121 μs |  2,644.900 μs |      292176 B |
| BatchScalar                             |  2,771.975 μs |    834.197 μs |   129.0929 μs |  2,749.600 μs |      277752 B |
| BatchNonQuery                           |  2,517.700 μs |     94.184 μs |    14.5751 μs |  2,518.450 μs |      270032 B |
| BatchReaderMultiResult                  |  2,459.000 μs |    730.444 μs |   189.6939 μs |  2,356.100 μs |      275680 B |
| BatchTransactionControl                 |  2,046.400 μs |    571.422 μs |   148.3964 μs |  1,967.600 μs |      213184 B |
| ParseMultiStatementBatch                |     15.210 μs |     19.339 μs |     5.0223 μs |     16.650 μs |        2488 B |
| RowCountInBatch                         |  1,591.625 μs |    451.630 μs |    69.8903 μs |  1,595.450 μs |      222720 B |
| BatchRowCountInBatch                    |  1,862.300 μs |    208.842 μs |    32.3186 μs |  1,850.650 μs |      222720 B |
| RowCountAfterInsert                     |  1,668.475 μs |    504.808 μs |    78.1197 μs |  1,678.050 μs |      182712 B |
| RowCountAfterUpdate                     |  1,961.625 μs |    562.443 μs |    87.0387 μs |  1,959.850 μs |      235640 B |
| RowCountAfterSelect                     |    394.660 μs |    233.386 μs |    60.6095 μs |    377.600 μs |       45560 B |
| ConnectionOpen                          |     68.300 μs |    157.911 μs |    41.0090 μs |     54.300 μs |       18576 B |
| CreateSchema                            |  1,012.150 μs |    228.621 μs |    35.3793 μs |    995.950 μs |      125552 B |
| CreateTable                             |  1,063.550 μs |    417.771 μs |    64.6506 μs |  1,090.800 μs |      125552 B |
| InsertSingle                            |  2,066.325 μs |    498.784 μs |    77.1873 μs |  2,083.000 μs |      238136 B |
| InsertCustomStartId                     |  2,971.920 μs |    813.517 μs |   211.2678 μs |  3,049.500 μs |      349584 B |
| InsertDefaultColumns                    |  2,701.220 μs |    509.053 μs |   132.1993 μs |  2,709.800 μs |      257928 B |
| InsertNullableColumns                   |  1,976.080 μs |    320.693 μs |    83.2829 μs |  1,975.200 μs |      141680 B |
| InsertNotNullWithoutDefault             |    934.740 μs |    284.762 μs |    73.9518 μs |    946.300 μs |       67232 B |
| CheckConstraintsValidInsert             |  2,732.640 μs |    953.072 μs |   247.5099 μs |  2,657.100 μs |      193056 B |
| CheckConstraintsInvalidInsert           |  2,054.990 μs |    613.614 μs |   159.3536 μs |  2,072.850 μs |      127056 B |
| CheckConstraintsInvalidUpdate           |  2,891.850 μs |    365.002 μs |    56.4845 μs |  2,907.750 μs |      219240 B |
| InsertBatch100                          | 19,615.525 μs |  3,572.821 μs |   552.8981 μs | 19,645.750 μs |     3610944 B |
| InsertBatch100Parallel                  | 29,553.730 μs | 18,221.039 μs | 4,731.9461 μs | 27,882.450 μs |     5606496 B |
| SelectByPk                              |    552.250 μs |    362.711 μs |    56.1299 μs |    554.000 μs |       46160 B |
| SelectJoin                              |    927.550 μs |    501.312 μs |    77.5786 μs |    941.100 μs |      106288 B |
| SelectJoinCount                         |    894.100 μs |    329.450 μs |    50.9828 μs |    882.250 μs |      106288 B |
| AllRowsCount                            |    674.940 μs |    223.336 μs |    57.9996 μs |    659.000 μs |       86032 B |
| SelectAllRowsCount                      |    711.875 μs |    244.906 μs |    37.8995 μs |    718.400 μs |       86032 B |
| AllRowsSnapshot                         |  1,000.140 μs |    134.443 μs |    34.9144 μs |    992.500 μs |       93688 B |
| SelectAllRowsSnapshot                   |    881.475 μs |    309.394 μs |    47.8790 μs |    895.150 μs |       93688 B |
| UpdateByPk                              |  2,573.180 μs |    587.854 μs |   152.6637 μs |  2,522.500 μs |      288552 B |
| UpdateDeleteRoundTrip                   |  2,947.200 μs |    463.051 μs |    71.6577 μs |  2,961.050 μs |      318856 B |
| ParameterUpdateDeleteRoundTrip          |  2,485.220 μs |    524.612 μs |   136.2401 μs |  2,461.200 μs |      318856 B |
| DeleteByPk                              |  2,537.075 μs |    611.629 μs |    94.6502 μs |  2,584.250 μs |      281592 B |
| ParameterProjection                     |  2,674.040 μs |    718.085 μs |   186.4845 μs |  2,651.700 μs |      277008 B |
| ParameterInsertSingle                   |  2,303.250 μs |     68.539 μs |    10.6064 μs |  2,299.050 μs |      240872 B |
| ParameterInsertRoundTrip                |  5,510.150 μs |    611.454 μs |    94.6231 μs |  5,499.750 μs |      492336 B |
| ParameterInsertNullRoundTrip            |  3,774.870 μs |    739.012 μs |   191.9189 μs |  3,660.250 μs |      317376 B |
| ParameterSelectByNameMatrix             |    690.425 μs |    158.394 μs |    24.5117 μs |    684.600 μs |       79736 B |
| ParameterSelectByIdMatrix               |    735.160 μs |    203.758 μs |    52.9153 μs |    749.400 μs |       54264 B |
| ParameterRoundTripMatrix                |  3,527.600 μs |    574.771 μs |   149.2661 μs |  3,496.800 μs |      318248 B |
| ParameterTypeMatrix                     |  2,199.940 μs |    429.513 μs |   111.5433 μs |  2,195.200 μs |      302512 B |
| ParameterDateCurrencyMatrix             |  2,622.100 μs |    394.982 μs |   102.5757 μs |  2,641.500 μs |      204232 B |
| SelectParameterByName                   |    581.500 μs |    337.760 μs |    52.2687 μs |    584.100 μs |       79736 B |
| SelectParameterById                     |    732.100 μs |    259.690 μs |    40.1874 μs |    728.950 μs |       54264 B |
| SelectParameterRoundTripMatrix          |  3,661.440 μs |    458.653 μs |   119.1108 μs |  3,610.100 μs |      318248 B |
| SelectParameterTypeMatrix               |  2,709.680 μs |    572.595 μs |   148.7012 μs |  2,700.300 μs |      302512 B |
| SelectParameterDateCurrencyMatrix       |  1,895.920 μs |    542.436 μs |   140.8690 μs |  1,846.800 μs |      204200 B |
| TypedFieldStorageMatrix                 |  6,214.125 μs |    246.838 μs |    38.1985 μs |  6,199.600 μs |      726112 B |
| TypedFieldFunctionMatrix                |  5,917.775 μs |  1,464.168 μs |   226.5816 μs |  5,917.750 μs |      607008 B |
| TypedFieldCalculationMatrix             |  6,729.950 μs |  2,852.994 μs |   441.5040 μs |  6,583.700 μs |      651696 B |
| TypedFieldAndFunctionBlend              |  8,454.250 μs |  2,676.472 μs |   695.0712 μs |  7,957.350 μs |     1023288 B |
| TypedFieldCompoundPredicateMatrix       |  3,074.880 μs |    883.085 μs |   229.3342 μs |  2,947.000 μs |      356208 B |
| TypedFieldCastCalculationMatrix         |  6,925.650 μs |    536.795 μs |    83.0696 μs |  6,911.350 μs |      731928 B |
| CastCalculationMatrix                   |  7,526.120 μs |  2,582.895 μs |   670.7695 μs |  7,245.700 μs |      731896 B |
| TypedFieldNullComparisonMatrix          |  5,798.025 μs |  1,283.772 μs |   198.6651 μs |  5,786.750 μs |      715088 B |
| NullComparisonMatrix                    |  6,678.775 μs |    698.549 μs |   108.1012 μs |  6,679.450 μs |      715088 B |
| TypedFieldTextLengthMatrix              |  6,676.450 μs |    848.949 μs |   131.3758 μs |  6,630.000 μs |      784288 B |
| TextLengthMatrix                        |  7,605.970 μs |  1,842.075 μs |   478.3811 μs |  7,684.950 μs |      784288 B |
| TypedFieldTextCaseMatrix                |  6,338.550 μs |    951.025 μs |   147.1721 μs |  6,313.450 μs |      684032 B |
| TextCaseMatrix                          |  7,384.550 μs |  1,992.847 μs |   308.3952 μs |  7,328.750 μs |      684032 B |
| TypedFieldPredicateMatrix               |  4,484.150 μs |    465.314 μs |    72.0079 μs |  4,477.250 μs |      547944 B |
| StoredProcedureCall                     |    453.600 μs |    171.724 μs |    44.5962 μs |    437.400 μs |       12632 B |
| SequenceNextValue                       |    570.200 μs |    234.509 μs |    60.9013 μs |    564.300 μs |       41128 B |
| SequenceNextValues                      |    555.920 μs |    147.973 μs |    38.4282 μs |    571.300 μs |       41128 B |
| SequenceCurrentValue                    |    829.080 μs |    152.737 μs |    39.6654 μs |    839.300 μs |       66616 B |
| SequenceInsertRoundTrip                 |  3,810.750 μs |    293.525 μs |    76.2276 μs |  3,845.150 μs |      332320 B |
| SequenceInsertExpression                |  2,825.880 μs |    469.024 μs |   121.8040 μs |  2,781.700 μs |      300752 B |
| SequenceSelectProjection                |    498.600 μs |    134.040 μs |    34.8097 μs |    492.400 μs |       29336 B |
| SequenceExpressionFilter                |  2,793.860 μs |    704.092 μs |   182.8503 μs |  2,754.500 μs |      308672 B |
| SequenceCaseWhereMatrix                 |  2,447.700 μs |    234.233 μs |    36.2478 μs |  2,442.650 μs |      201664 B |
| SequenceTemporalMatrix                  |  1,483.460 μs |    272.268 μs |    70.7070 μs |  1,491.900 μs |      151872 B |
| SequenceJoinAggregate                   |  8,406.600 μs |  1,667.030 μs |   432.9225 μs |  8,147.500 μs |     1103400 B |
| ExecutionPlan                           |    529.375 μs |    321.971 μs |    49.8254 μs |    533.900 μs |       45696 B |
| ExecutionPlanSelect                     |    552.540 μs |    441.276 μs |   114.5980 μs |    497.400 μs |       45696 B |
| ExecutionPlanJoin                       |    798.625 μs |    372.237 μs |    57.6041 μs |    809.500 μs |       84048 B |
| ExecutionPlanDml                        |    387.150 μs |    559.173 μs |    86.5327 μs |    359.700 μs |       29968 B |
| DebugTraceSelect                        |    589.450 μs |    234.169 μs |    36.2379 μs |    598.650 μs |       45352 B |
| DebugTraceBatch                         |    709.020 μs |    182.952 μs |    47.5121 μs |    692.500 μs |       81512 B |
| DebugTraceJson                          |     65.820 μs |     75.735 μs |    19.6680 μs |     70.600 μs |         960 B |
| LastExecutionPlansHistory               |    640.150 μs |    378.517 μs |    58.5759 μs |    654.850 μs |       54920 B |
| ParseStringAggregateWithinGroup         |     16.220 μs |     42.637 μs |    11.0728 μs |      9.500 μs |        1144 B |
| Upsert                                  |  2,867.825 μs |    591.545 μs |    91.5422 μs |  2,837.600 μs |      294776 B |
| MergeInsertThenUpdate                   |      5.740 μs |     12.479 μs |     3.2408 μs |      7.200 μs |             - |
| UpsertInsertThenUpdate                  |  2,828.240 μs |    177.109 μs |    45.9947 μs |  2,826.900 μs |      320216 B |
| StringAggregate                         |    696.860 μs |    272.507 μs |    70.7692 μs |    678.700 μs |       60080 B |
| DateScalar                              |    141.750 μs |    201.095 μs |    31.1197 μs |    149.800 μs |        8496 B |
| ScalarTemporalMatrix                    |  1,252.650 μs |    272.174 μs |    70.6826 μs |  1,284.750 μs |      120176 B |
| MathFunctions                           |  2,442.900 μs |  1,327.580 μs |   344.7682 μs |  2,365.500 μs |      374224 B |
| MathLogBaseFunction                     |    491.220 μs |    357.543 μs |    92.8527 μs |    518.500 μs |       31776 B |
| MathLog2Function                        |    483.240 μs |    442.891 μs |   115.0173 μs |    470.200 μs |       30480 B |
| MathPiFunction                          |    496.900 μs |    363.805 μs |    56.2993 μs |    507.100 μs |       36448 B |
| MathRandFunction                        |    433.300 μs |    279.467 μs |    72.5768 μs |    406.900 μs |       30880 B |
| MathRemainderFunction                   |      6.020 μs |      7.170 μs |     1.8620 μs |      6.200 μs |             - |
| MathTruncFunction                       |      6.160 μs |      9.228 μs |     2.3965 μs |      6.100 μs |             - |
| MathCotFunction                         |    345.075 μs |    158.443 μs |    24.5192 μs |    351.850 μs |       30552 B |
| MySqlUtilityMathFunctions               |  1,461.020 μs |    581.258 μs |   150.9507 μs |  1,404.500 μs |      221536 B |
| GreatestLeastModFunctions               |      5.750 μs |     22.537 μs |     3.4876 μs |      7.100 μs |             - |
| Db2AliasMathFunctions                   |      6.880 μs |     12.428 μs |     3.2275 μs |      9.100 μs |             - |
| FirebirdAliasMathFunctions              |      5.725 μs |      2.069 μs |     0.3202 μs |      5.850 μs |             - |
| MathTranscendentalFunctions             |  1,633.220 μs |    830.704 μs |   215.7312 μs |  1,535.500 μs |      244024 B |
| SqlServerMetadataFunctions              |    296.275 μs |     51.003 μs |     7.8928 μs |    297.850 μs |       24648 B |
| ScopeIdentity                           |    523.650 μs |    181.870 μs |    47.2310 μs |    498.050 μs |       24232 B |
| SqlServerSystemFunctions                |    326.200 μs |    338.375 μs |    52.3639 μs |    309.700 μs |       24560 B |
| SqlServerSpecialFunctions               |    567.900 μs |    160.534 μs |    41.6900 μs |    570.200 μs |       24840 B |
| SqlServerContextFunctions               |    514.750 μs |    566.073 μs |   147.0073 μs |    432.050 μs |       24872 B |
| SqlServerTransactionStateFunctions      |    412.450 μs |    267.782 μs |    41.4396 μs |    404.650 μs |       24912 B |
| SqlServerSessionFunctions               |    528.875 μs |    175.048 μs |    27.0889 μs |    524.400 μs |       24936 B |
| StringBasicFunctions                    |    418.850 μs |    356.359 μs |    55.1470 μs |    427.400 μs |       24792 B |
| StringUtilityFunctions                  |    417.850 μs |    411.127 μs |    63.6224 μs |    440.650 μs |       24880 B |
| StringMetadataFunctions                 |    649.900 μs |    682.152 μs |   177.1528 μs |    570.700 μs |       24840 B |
| StringEscape                            |      9.150 μs |     26.552 μs |     4.1089 μs |     10.200 μs |             - |
| Translate                               |      2.200 μs |     10.433 μs |     1.6145 μs |      1.500 μs |             - |
| FormatMessage                           |     12.700 μs |     16.305 μs |     2.5232 μs |     13.350 μs |             - |
| IsJson                                  |     12.740 μs |     13.156 μs |     3.4166 μs |     12.200 μs |             - |
| Format                                  |      4.700 μs |     15.026 μs |     2.3252 μs |      4.550 μs |             - |
| ParseFamily                             |    499.160 μs |    392.273 μs |   101.8721 μs |    549.100 μs |       24744 B |
| Soundex                                 |    345.060 μs |    361.178 μs |    93.7967 μs |    362.000 μs |       24712 B |
| Compression                             |    468.325 μs |     74.101 μs |    11.4672 μs |    470.200 μs |       24752 B |
| ApproxCountDistinct                     |    240.260 μs |    253.419 μs |    65.8122 μs |    205.100 μs |       24824 B |
| PercentileAggregateFunctions            |      1.925 μs |      3.226 μs |     0.4992 μs |      1.850 μs |             - |
| SqlServerAggregateFunctions             |    412.275 μs |    345.309 μs |    53.4370 μs |    412.750 μs |       24952 B |
| StringAggregateOrdered                  |    834.275 μs |    323.243 μs |    50.0222 μs |    832.400 μs |       74080 B |
| StringAggregateDistinct                 |  1,589.710 μs |  1,177.919 μs |   305.9019 μs |  1,490.950 μs |       87744 B |
| StringAggregateCustomSeparator          |  1,048.660 μs |    192.872 μs |    50.0884 μs |  1,046.200 μs |       74080 B |
| StringAggregateLargeGroup               |    762.650 μs |    273.224 μs |    42.2818 μs |    764.950 μs |       83152 B |
| StringAggregateSummaryMatrix            |  1,669.460 μs |    894.483 μs |   232.2943 μs |  1,565.100 μs |      213224 B |
| StringAggregateGroupCaseMatrix          |  3,624.080 μs |  2,258.496 μs |   586.5242 μs |  3,441.200 μs |      599152 B |
| StringAggregationSummaryMatrix          |  2,489.740 μs |    499.334 μs |   129.6755 μs |  2,483.600 μs |      213224 B |
| StringAggregationGroupCaseMatrix        |  6,806.275 μs |  4,649.507 μs |   719.5164 μs |  6,594.750 μs |      600440 B |
| StringAggregationVariants               |  4,159.430 μs |  2,630.224 μs |   683.0607 μs |  4,388.750 μs |      377528 B |
| SequenceNextValue                       |    475.960 μs |    159.313 μs |    41.3730 μs |    493.100 μs |       41128 B |
| ParseJsonExtract                        |     11.250 μs |     21.435 μs |     3.3171 μs |     12.150 μs |         800 B |
| JsonInsertCast                          |    464.160 μs |    180.189 μs |    46.7944 μs |    474.900 μs |       39576 B |
| JsonInsertCastReturnsNull               |    419.120 μs |    255.090 μs |    66.2460 μs |    403.100 μs |       39576 B |
| JsonScalarRead                          |    626.780 μs |    126.693 μs |    32.9019 μs |    627.800 μs |       38928 B |
| JsonPathRead                            |    560.920 μs |    475.601 μs |   123.5120 μs |    504.400 μs |       39768 B |
| JsonMissingPathRead                     |    725.450 μs |    154.481 μs |    23.9061 μs |    724.050 μs |       38824 B |
| JsonMissingPathReturnsNull              |    501.200 μs |    161.888 μs |    25.0523 μs |    507.900 μs |       38824 B |
| JsonQueryRootFragment                   |      4.000 μs |     11.670 μs |     3.0307 μs |      2.500 μs |             - |
| JsonModifyReplace                       |      1.975 μs |      5.860 μs |     0.9069 μs |      1.650 μs |             - |
| JsonTypedFieldMatrix                    |  7,116.920 μs |    419.822 μs |   109.0264 μs |  7,107.700 μs |      671416 B |
| JsonEachFromArray                       |      6.925 μs |      6.001 μs |     0.9287 μs |      6.800 μs |             - |
| JsonEachFromObject                      |      4.720 μs |     13.326 μs |     3.4608 μs |      4.200 μs |             - |
| JsonTreeStructure                       |      5.730 μs |     11.785 μs |     3.0606 μs |      5.750 μs |             - |
| OpenJsonArray                           |      4.460 μs |     14.960 μs |     3.8850 μs |      2.100 μs |             - |
| CreateTableWithFK                       |  1,831.140 μs |    536.042 μs |   139.2084 μs |  1,843.500 μs |      230664 B |
| CreateTableWithFKInsert                 |  2,085.275 μs |    210.405 μs |    32.5604 μs |  2,076.850 μs |      230776 B |
| InsertInTableWithFK                     |  1,995.580 μs |    441.816 μs |   114.7383 μs |  1,998.200 μs |      230776 B |
| DropTable                               |  1,288.000 μs |    657.285 μs |   101.7155 μs |  1,313.650 μs |      125552 B |
| TempTableCreateAndUse                   |  3,438.025 μs |    463.139 μs |    71.6713 μs |  3,460.300 μs |      296024 B |
| TempTableCrossConnectionIsolation       |  2,502.400 μs |    758.479 μs |   196.9747 μs |  2,528.600 μs |      196488 B |
| ResetVolatileData                       |    110.820 μs |    160.849 μs |    41.7719 μs |    110.600 μs |       20088 B |
| ResetAllVolatileData                    |    159.520 μs |    165.763 μs |    43.0481 μs |    159.200 μs |       20120 B |
| ConnectionReopenAfterClose              |    113.580 μs |     92.792 μs |    24.0979 μs |    115.600 μs |       19088 B |
| FluentSchemaBuild                       |      8.520 μs |     19.937 μs |     5.1775 μs |      6.600 μs |         216 B |
| FluentSeed100                           |     36.400 μs |     14.401 μs |     2.2286 μs |     36.850 μs |        8576 B |
| FluentSeed1000                          |    105.525 μs |     52.461 μs |     8.1184 μs |    101.550 μs |       80576 B |
| FluentScenarioCompose                   |     10.900 μs |     11.017 μs |     1.7049 μs |     10.500 μs |        1856 B |
| SchemaSnapshotExport                    |     46.540 μs |     34.376 μs |     8.9274 μs |     45.400 μs |        1960 B |
| SchemaSnapshotToJson                    |     44.175 μs |     70.065 μs |    10.8426 μs |     44.950 μs |       16696 B |
| SchemaSnapshotLoadJson                  |     33.240 μs |     74.937 μs |    19.4608 μs |     27.800 μs |        1032 B |
| SchemaSnapshotApply                     |     51.860 μs |    170.982 μs |    44.4035 μs |     28.700 μs |        1960 B |
| SchemaSnapshotRoundTrip                 |    161.700 μs |    113.077 μs |    17.4988 μs |    159.750 μs |       20912 B |
| SchemaSnapshotCompare                   |     99.325 μs |    164.189 μs |    25.4084 μs |     88.200 μs |       24048 B |
| TemporalCurrentTimestamp                |    161.490 μs |    244.131 μs |    63.4001 μs |    173.650 μs |        9032 B |
| TemporalDateAdd                         |    398.075 μs |    146.724 μs |    22.7057 μs |    396.100 μs |       37832 B |
| TemporalNowWhere                        |    247.480 μs |    218.444 μs |    56.7291 μs |    252.300 μs |       15080 B |
| TemporalNowOrderBy                      |    574.240 μs |    236.883 μs |    61.5177 μs |    564.800 μs |       50808 B |
| TemporalFieldMatrix                     |  5,719.350 μs |  1,241.299 μs |   192.0924 μs |  5,679.000 μs |      631504 B |
| TemporalComparisonMatrix                |  6,706.900 μs |  2,357.699 μs |   612.2869 μs |  6,564.000 μs |      597976 B |
| TemporalArithmeticMatrix                |  8,856.050 μs |  4,975.719 μs |   769.9981 μs |  8,872.900 μs |      704224 B |
| TemporalDateTrunc                       |      9.460 μs |     13.097 μs |     3.4012 μs |      9.800 μs |             - |
| TemporalTimeZoneOffset                  |     14.740 μs |     31.297 μs |     8.1276 μs |      9.600 μs |             - |
| TemporalFromParts                       |      8.300 μs |     18.700 μs |     4.8564 μs |      7.200 μs |             - |
| TemporalEndOfMonth                      |      5.140 μs |     13.864 μs |     3.6004 μs |      3.500 μs |             - |
| TemporalDateDiffBig                     |      4.640 μs |     13.150 μs |     3.4151 μs |      4.000 μs |             - |
| SavepointCreate                         |     70.510 μs |     78.609 μs |    20.4145 μs |     78.950 μs |        2720 B |
| RollbackToSavepoint                     |  1,837.800 μs |    342.735 μs |    89.0073 μs |  1,792.500 μs |      231848 B |
| ReleaseSavepoint                        |     80.760 μs |     91.290 μs |    23.7077 μs |     82.100 μs |        4640 B |
| NestedSavepointFlow                     |  2,168.060 μs |    418.855 μs |   108.7752 μs |  2,169.200 μs |      264928 B |
| TransactionCommit                       |  1,996.075 μs |     66.424 μs |    10.2792 μs |  1,998.950 μs |      198808 B |
| TransactionRollback                     |  2,104.320 μs |    698.202 μs |   181.3208 μs |  1,998.900 μs |      198808 B |
| TransactionalUpdateDeleteCommit         |  3,049.270 μs |    916.108 μs |   237.9103 μs |  2,936.550 μs |      322864 B |
| ParameterTransactionCommit              |  4,804.740 μs |    766.891 μs |   199.1592 μs |  4,835.100 μs |      512448 B |
| ParameterTransactionRollback            |  2,422.420 μs |    483.374 μs |   125.5306 μs |  2,394.500 μs |      271840 B |
| TempTableRollback                       |  1,455.650 μs |    375.389 μs |    58.0918 μs |  1,468.450 μs |      167136 B |
