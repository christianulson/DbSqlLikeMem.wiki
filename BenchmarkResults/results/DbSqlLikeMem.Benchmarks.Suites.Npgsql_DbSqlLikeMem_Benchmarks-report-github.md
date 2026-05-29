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
| Method                                  | Mean [μs]     | Error [μs]   | StdDev [μs]   | Median [μs]   | Allocated [B] |
|---------------------------------------- |--------------:|-------------:|--------------:|--------------:|--------------:|
| CteSimple                               |    523.060 μs |   264.527 μs |    68.6967 μs |    536.000 μs |       58896 B |
| SelectCteSimple                         |    495.225 μs |   353.588 μs |    54.7181 μs |    502.000 μs |       58896 B |
| WindowRowNumber                         |    877.320 μs |   592.855 μs |   153.9624 μs |    858.700 μs |       74688 B |
| WindowLag                               |    840.750 μs |   261.227 μs |    40.4251 μs |    847.950 μs |       86368 B |
| SelectExistsPredicate                   |  1,108.160 μs |   450.220 μs |   116.9208 μs |  1,133.800 μs |      159424 B |
| SelectNotExistsPredicate                |    924.900 μs |   500.617 μs |   130.0085 μs |    900.600 μs |      151464 B |
| SelectLeftJoinAntiJoin                  |    814.425 μs |   476.016 μs |    73.6640 μs |    780.050 μs |      217336 B |
| SelectCorrelatedCount                   |  1,710.700 μs |   474.126 μs |    73.3716 μs |  1,733.750 μs |      225048 B |
| SelectScalarCaseMatrix                  |  2,910.960 μs |   972.017 μs |   252.4296 μs |  3,053.400 μs |      431440 B |
| GroupByHaving                           |    927.275 μs |   242.393 μs |    37.5107 μs |    914.000 μs |      218496 B |
| SelectGroupByHaving                     |  1,162.170 μs |   713.348 μs |   185.2541 μs |  1,170.850 μs |      218496 B |
| UnionAllProjection                      |  1,013.125 μs |   497.976 μs |    77.0624 μs |  1,041.350 μs |       97320 B |
| SelectUnionAllProjection                |  1,054.600 μs |   334.974 μs |    51.8376 μs |  1,065.350 μs |       97320 B |
| UnionDistinctProjection                 |  1,097.830 μs |   427.719 μs |   111.0773 μs |  1,037.050 μs |      121528 B |
| SelectUnionDistinctProjection           |    977.125 μs |   551.624 μs |    85.3644 μs |  1,001.550 μs |      121528 B |
| DistinctProjection                      |    492.125 μs |    96.305 μs |    14.9033 μs |    490.550 μs |       61784 B |
| SelectDistinctProjection                |    560.800 μs |   415.144 μs |    64.2440 μs |    583.150 μs |       61784 B |
| MultiJoinAggregate                      |  1,469.500 μs |   314.074 μs |    48.6033 μs |  1,466.850 μs |      287504 B |
| SelectMultiJoinAggregate                |  1,682.070 μs |   819.770 μs |   212.8917 μs |  1,651.550 μs |      287504 B |
| SelectScalarSubquery                    |    778.080 μs |   157.178 μs |    40.8186 μs |    775.600 μs |       67928 B |
| SelectInSubquery                        |  1,219.550 μs |   236.180 μs |    36.5492 μs |  1,229.150 μs |      131784 B |
| SelectNotInSubquery                     |  1,358.640 μs |   470.578 μs |   122.2076 μs |  1,378.900 μs |      132576 B |
| SelectBetweenLikeOrderByMatrix          |    877.980 μs |   221.362 μs |    57.4870 μs |    865.100 μs |       92688 B |
| CrossApplyProjection                    |  1,285.875 μs |   297.363 μs |    46.0172 μs |  1,264.250 μs |      307248 B |
| SelectCrossApplyProjection              |  1,752.475 μs |   536.001 μs |    82.9467 μs |  1,771.850 μs |      307248 B |
| OuterApplyProjection                    |  1,841.500 μs |   875.120 μs |   227.2659 μs |  1,745.200 μs |      331424 B |
| SelectOuterApplyProjection              |  1,283.350 μs |   305.519 μs |    47.2793 μs |  1,271.300 μs |      331424 B |
| PagedNameProjection                     |    586.980 μs |   395.395 μs |   102.6827 μs |    531.800 μs |       81000 B |
| SelectPagedNameProjection               |    612.900 μs |   360.088 μs |    93.5137 μs |    649.800 μs |       81000 B |
| ParseSimpleSelect                       |     10.980 μs |    21.369 μs |     5.5495 μs |     12.500 μs |         360 B |
| ParseComplexJoin                        |     19.675 μs |     9.561 μs |     1.4796 μs |     19.650 μs |        2184 B |
| ParseInsertReturning                    |     11.625 μs |    21.068 μs |     3.2602 μs |     11.350 μs |        1040 B |
| ParseOnConflictDoUpdate                 |     14.980 μs |    33.710 μs |     8.7543 μs |     15.500 μs |        1616 B |
| ParseAutoDialectTopLimitFetch           |      7.360 μs |    13.575 μs |     3.5253 μs |      6.700 μs |         648 B |
| PivotCount                              |    643.680 μs |   267.429 μs |    69.4505 μs |    614.400 μs |       61816 B |
| SelectPivotCount                        |    736.700 μs |   342.173 μs |    88.8612 μs |    711.000 μs |       61816 B |
| ReturningInsert                         |  2,363.900 μs |   744.248 μs |   193.2790 μs |  2,301.000 μs |      228200 B |
| BatchReturningInsert                    |  1,877.275 μs |   451.757 μs |    69.9099 μs |  1,876.550 μs |      228192 B |
| ReturningUpdate                         |  2,704.360 μs |   642.767 μs |   166.9245 μs |  2,641.400 μs |      278632 B |
| MergeBasic                              |  2,451.960 μs |   625.616 μs |   162.4705 μs |  2,346.800 μs |      286624 B |
| RelationalComposite                     | 17,902.500 μs | 8,953.599 μs | 2,325.2212 μs | 17,145.400 μs |     3133792 B |
| SelectRelationalComposite               | 13,616.450 μs | 2,236.270 μs |   346.0653 μs | 13,653.100 μs |     3133792 B |
| SelectApplyProjection                   |  2,952.725 μs |   138.897 μs |    21.4944 μs |  2,948.000 μs |      636904 B |
| SelectWindowFunctions                   |  2,644.480 μs | 1,284.696 μs |   333.6315 μs |  2,594.900 μs |      245432 B |
| SelectScalarSubqueryCaseMatrix          |  2,917.275 μs |   638.993 μs |    98.8848 μs |  2,888.550 μs |      431440 B |
| SelectRangeAndPivot                     |  3,634.725 μs |   705.127 μs |   109.1192 μs |  3,606.750 μs |      673488 B |
| InListPredicate                         |    643.175 μs |   194.192 μs |    30.0514 μs |    644.600 μs |       73936 B |
| BetweenPredicate                        |    563.710 μs |   215.416 μs |    55.9429 μs |    551.850 μs |       72912 B |
| LikePredicate                           |    684.340 μs |   242.540 μs |    62.9868 μs |    706.800 μs |       79624 B |
| NotLikePredicate                        |    701.860 μs |   504.084 μs |   130.9090 μs |    680.200 μs |       82528 B |
| NotEqualPredicate                       |    690.680 μs |   356.787 μs |    92.6564 μs |    672.400 μs |       81928 B |
| EqualPredicate                          |    619.625 μs |   243.344 μs |    37.6578 μs |    619.750 μs |       80480 B |
| GreaterThanPredicate                    |    616.875 μs |    91.653 μs |    14.1834 μs |    616.000 μs |       72784 B |
| LessThanPredicate                       |    718.170 μs |   325.198 μs |    84.4529 μs |    694.450 μs |       72784 B |
| GreaterThanOrEqualPredicate             |    672.250 μs |   215.996 μs |    33.4256 μs |    679.700 μs |       73256 B |
| LessThanOrEqualPredicate                |    858.680 μs |   688.613 μs |   178.8307 μs |    767.700 μs |       73256 B |
| NotInSubqueryNull                       |  1,770.510 μs |   590.284 μs |   153.2948 μs |  1,706.950 μs |      304392 B |
| SelectInListPredicate                   |    770.660 μs |   500.108 μs |   129.8764 μs |    781.200 μs |       73936 B |
| SelectBetweenPredicate                  |    629.050 μs |   135.337 μs |    20.9435 μs |    630.250 μs |       72912 B |
| SelectLikePredicate                     |    550.650 μs |   322.278 μs |    49.8728 μs |    563.050 μs |       79624 B |
| SelectNotLikePredicate                  |    625.125 μs |    66.679 μs |    10.3187 μs |    624.900 μs |       82528 B |
| SelectNotEqualPredicate                 |    800.150 μs |   117.695 μs |    18.2134 μs |    798.250 μs |       81928 B |
| SelectEqualPredicate                    |    618.425 μs |   307.110 μs |    47.5257 μs |    623.700 μs |       80480 B |
| SelectGreaterThanPredicate              |    647.980 μs |   351.635 μs |    91.3184 μs |    613.900 μs |       72784 B |
| SelectLessThanPredicate                 |    618.150 μs |    38.126 μs |     5.9000 μs |    617.900 μs |       72784 B |
| SelectGreaterThanOrEqualPredicate       |    674.850 μs |   203.499 μs |    31.4916 μs |    664.200 μs |       73256 B |
| SelectLessThanOrEqualPredicate          |    552.640 μs |   186.759 μs |    48.5008 μs |    549.100 μs |       73256 B |
| SelectNotInSubqueryNull                 |  1,869.525 μs |   588.337 μs |    91.0459 μs |  1,896.950 μs |      304392 B |
| SelectBetweenLikeOrderBy                |  1,109.970 μs |   644.105 μs |   167.2721 μs |  1,042.350 μs |       92688 B |
| CteMaterializedHint                     |    699.260 μs |   567.394 μs |   147.3505 μs |    672.900 μs |       61672 B |
| SelectCteMaterializedHint               |    951.500 μs |   735.273 μs |   190.9480 μs |    874.900 μs |       61672 B |
| DistinctOnProjection                    |  1,707.150 μs |   243.572 μs |    37.6930 μs |  1,710.050 μs |      376384 B |
| SelectDistinctOnProjection              |  1,849.020 μs | 1,617.820 μs |   420.1428 μs |  1,637.400 μs |      376384 B |
| OrderByNameMatrix                       |    647.300 μs |   295.799 μs |    76.8181 μs |    609.300 μs |       71368 B |
| SelectOrderByName                       |    481.860 μs |   204.773 μs |    53.1788 μs |    470.800 μs |       71368 B |
| SelectOrderByNameMatrix                 |    563.825 μs |   511.593 μs |    79.1696 μs |    578.650 μs |       71368 B |
| OrderByOrdinalMatrix                    |    633.940 μs |   372.258 μs |    96.6743 μs |    608.200 μs |       78224 B |
| SelectOrderByOrdinal                    |    631.560 μs |   283.398 μs |    73.5976 μs |    647.000 μs |       78224 B |
| SelectOrderByOrdinalMatrix              |    496.575 μs |   264.727 μs |    40.9668 μs |    477.550 μs |       78224 B |
| OrderByNameDescendingMatrix             |    553.940 μs |   302.385 μs |    78.5285 μs |    534.100 μs |       72032 B |
| SelectOrderByNameDescending             |    584.225 μs |   456.402 μs |    70.6287 μs |    582.350 μs |       72032 B |
| SelectOrderByNameDescendingMatrix       |    595.020 μs |   449.824 μs |   116.8180 μs |    529.300 μs |       72032 B |
| NamePaginationMatrix                    |  1,361.400 μs |   713.802 μs |   185.3720 μs |  1,406.000 μs |      114936 B |
| SelectNamePaginationMatrix              |  1,209.420 μs |   534.368 μs |   138.7737 μs |  1,166.400 μs |      114936 B |
| GroupByNameInitialMatrix                |  3,746.450 μs |   365.474 μs |    56.5575 μs |  3,726.700 μs |      379840 B |
| SelectGroupByNameInitialMatrix          |  3,336.275 μs |   334.250 μs |    51.7255 μs |  3,319.650 μs |      379840 B |
| GroupByNameHavingMatrix                 |  1,387.000 μs |   505.906 μs |   131.3822 μs |  1,421.900 μs |      111816 B |
| SelectGroupByNameHaving                 |    859.450 μs |   215.990 μs |    33.4246 μs |    863.650 μs |      111816 B |
| SelectGroupByNameHavingMatrix           |    790.760 μs |   443.609 μs |   115.2040 μs |    720.400 μs |      111816 B |
| GroupByOrdinalMatrix                    |  1,198.325 μs |   332.151 μs |    51.4007 μs |  1,211.250 μs |      164056 B |
| SelectGroupByOrdinal                    |  1,554.840 μs |   278.941 μs |    72.4401 μs |  1,558.900 μs |      164056 B |
| SelectGroupByOrdinalMatrix              |  1,134.550 μs |   555.737 μs |    86.0010 μs |  1,141.700 μs |      164056 B |
| DistinctOrderByOrdinalMatrix            |    556.960 μs |   240.687 μs |    62.5055 μs |    557.600 μs |       85088 B |
| SelectDistinctOrderByOrdinal            |    592.480 μs |   280.895 μs |    72.9475 μs |    593.100 μs |       85088 B |
| SelectDistinctOrderByOrdinalMatrix      |    585.225 μs |    91.002 μs |    14.0827 μs |    588.200 μs |       85088 B |
| DistinctLikeOrderByOrdinalMatrix        |    491.550 μs |   285.906 μs |    44.2443 μs |    492.300 μs |       98048 B |
| SelectDistinctLikeOrderByOrdinal        |    648.600 μs |   128.426 μs |    19.8741 μs |    644.550 μs |       98048 B |
| SelectDistinctLikeOrderByOrdinalMatrix  |  1,095.460 μs |   415.102 μs |   107.8006 μs |  1,049.800 μs |       98048 B |
| JoinTypedExpressionMatrix               |  3,399.300 μs |   491.649 μs |    76.0832 μs |  3,422.650 μs |      471856 B |
| JoinNullAggregateMatrix                 |  3,037.100 μs |   393.638 μs |    60.9158 μs |  3,019.600 μs |      494864 B |
| JoinCastNullMatrix                      |  3,321.080 μs | 1,424.207 μs |   369.8621 μs |  3,170.400 μs |      460792 B |
| JoinCastTextComparisonMatrix            |  3,273.525 μs |   785.848 μs |   121.6108 μs |  3,247.600 μs |      503424 B |
| JoinHavingCastMatrix                    |  4,581.260 μs | 1,893.807 μs |   491.8157 μs |  4,266.800 μs |      460808 B |
| JoinLengthNumericMatrix                 |  3,939.990 μs | 1,246.454 μs |   323.7002 μs |  3,839.150 μs |      537208 B |
| JoinTextCaseLengthMatrix                |  2,812.525 μs |   464.963 μs |    71.9536 μs |  2,831.900 μs |      506992 B |
| JoinDistinctCaseMatrix                  |  2,376.680 μs | 1,108.857 μs |   287.9665 μs |  2,397.000 μs |      408264 B |
| JoinDistinctHavingMatrix                |  2,889.620 μs |   942.794 μs |   244.8407 μs |  2,768.000 μs |      469128 B |
| SelectJoinTypedExpressionMatrix         |  2,891.950 μs |   599.001 μs |    92.6961 μs |  2,878.200 μs |      471856 B |
| SelectJoinNullAggregateMatrix           |  3,464.175 μs |   497.093 μs |    76.9257 μs |  3,470.500 μs |      494864 B |
| SelectJoinCastNullMatrix                |  2,291.125 μs |   176.627 μs |    27.3333 μs |  2,291.250 μs |      460792 B |
| SelectJoinCastTextComparisonMatrix      |  3,222.275 μs |   525.238 μs |    81.2812 μs |  3,239.900 μs |      503424 B |
| SelectJoinHavingCastMatrix              |  5,237.780 μs |   895.012 μs |   232.4318 μs |  5,340.600 μs |      460808 B |
| SelectJoinLengthNumericMatrix           |  2,510.550 μs |   669.766 μs |   103.6470 μs |  2,503.000 μs |      537208 B |
| SelectJoinTextCaseLengthMatrix          |  2,645.075 μs |   690.713 μs |   106.8886 μs |  2,629.500 μs |      506992 B |
| SelectJoinDistinctCaseMatrix            |  1,922.925 μs |   533.111 μs |    82.4996 μs |  1,904.700 μs |      408264 B |
| SelectJoinDistinctHavingMatrix          |  2,534.425 μs |   176.897 μs |    27.3750 μs |  2,543.600 μs |      469128 B |
| SelectJoinTemporalMatrix                |  2,386.425 μs |   504.115 μs |    78.0124 μs |  2,380.050 μs |      420264 B |
| SelectJoinWindowMatrix                  |  2,115.525 μs |   235.056 μs |    36.3751 μs |  2,122.100 μs |      353024 B |
| SelectJoinWindowTemporalMatrix          |  2,584.570 μs | 1,030.621 μs |   267.6491 μs |  2,646.250 μs |      423536 B |
| SelectJoinWindowAggregateTemporalMatrix |  4,935.900 μs | 1,326.911 μs |   344.5947 μs |  4,903.900 μs |      568192 B |
| StringSplitProjection                   |      1.750 μs |     6.276 μs |     0.9713 μs |      1.300 μs |             - |
| SelectStringSplitFunction               |      4.140 μs |    12.911 μs |     3.3531 μs |      5.400 μs |             - |
| ForJsonPathProjection                   |      4.320 μs |    10.483 μs |     2.7225 μs |      4.300 μs |             - |
| SelectForJsonPath                       |      6.020 μs |     7.577 μs |     1.9677 μs |      6.700 μs |             - |
| JoinWindowTemporalMatrix                |  2,812.000 μs |   564.947 μs |    87.4262 μs |  2,817.800 μs |      423536 B |
| JoinTemporalMatrix                      |  2,393.875 μs |   377.328 μs |    58.3919 μs |  2,411.050 μs |      420264 B |
| JoinWindowMatrix                        |  1,933.250 μs |   507.673 μs |    78.5629 μs |  1,940.150 μs |      353024 B |
| JoinWindowAggregateTemporalMatrix       |  4,564.675 μs |   671.340 μs |   103.8907 μs |  4,559.400 μs |      568192 B |
| ApplyTemporalComposite                  |  6,220.020 μs | 2,944.093 μs |   764.5715 μs |  5,787.600 μs |     1055664 B |
| SelectApplyTemporalComposite            |  3,729.900 μs |   724.839 μs |   112.1697 μs |  3,698.050 μs |     1055664 B |
| ApplyWindowTemporalComposite            |  6,703.625 μs |   606.944 μs |    93.9252 μs |  6,699.150 μs |     1410248 B |
| SelectApplyWindowTemporalComposite      |  7,582.060 μs | 4,704.759 μs | 1,221.8110 μs |  6,963.400 μs |     1410248 B |
| PartitionPruningSelect                  |    757.775 μs |   148.336 μs |    22.9552 μs |    766.600 μs |      138920 B |
| SelectPartitionPruning                  |    752.875 μs |   353.402 μs |    54.6894 μs |    764.950 μs |      138920 B |
| WindowLead                              |    723.725 μs |   271.767 μs |    42.0562 μs |    729.850 μs |       86408 B |
| WindowRankDenseRank                     |  2,174.300 μs |   292.923 μs |    45.3301 μs |  2,162.250 μs |      203528 B |
| WindowFirstLastValue                    |    996.190 μs |   222.659 μs |    57.8238 μs |    974.050 μs |      148352 B |
| WindowNtile                             |    841.430 μs |   418.689 μs |   108.7322 μs |    787.150 μs |      109832 B |
| WindowPercentRankCumeDist               |  1,808.125 μs |   350.426 μs |    54.2289 μs |  1,802.600 μs |      178720 B |
| WindowNthValue                          |    768.050 μs |   326.904 μs |    50.5887 μs |    767.450 μs |      121856 B |
| SelectWindowRankDenseRank               |  2,388.040 μs |   378.727 μs |    98.3541 μs |  2,423.400 μs |      203528 B |
| SelectWindowFirstLastValue              |  1,041.230 μs |   275.892 μs |    71.6484 μs |  1,024.350 μs |      148352 B |
| SelectWindowNtile                       |    963.275 μs |   656.718 μs |   101.6279 μs |  1,006.400 μs |      109832 B |
| SelectWindowPercentRankCumeDist         |  1,466.675 μs |   227.010 μs |    35.1301 μs |  1,473.400 μs |      178720 B |
| SelectWindowNthValue                    |  1,019.525 μs |   448.326 μs |    69.3789 μs |  1,005.700 μs |      121856 B |
| InsertBatch10                           |  3,567.750 μs |   609.410 μs |    94.3068 μs |  3,593.150 μs |      535992 B |
| BatchInsert10                           |  2,294.440 μs |   760.411 μs |   197.4764 μs |  2,304.400 μs |      290600 B |
| BatchInsert100                          | 10,247.400 μs | 9,465.733 μs | 1,464.8327 μs | 10,499.550 μs |     1347256 B |
| BatchMixedReadWrite                     |  2,142.650 μs |   279.414 μs |    43.2396 μs |  2,147.900 μs |      282184 B |
| BatchScalar                             |  2,164.820 μs |   466.834 μs |   121.2354 μs |  2,104.500 μs |      267696 B |
| BatchNonQuery                           |  2,446.640 μs |   743.502 μs |   193.0850 μs |  2,412.700 μs |      260472 B |
| BatchReaderMultiResult                  |  2,048.450 μs |   278.410 μs |    43.0843 μs |  2,054.650 μs |      265632 B |
| BatchTransactionControl                 |  1,710.640 μs |   568.833 μs |   147.7241 μs |  1,744.400 μs |      204056 B |
| ParseMultiStatementBatch                |     11.160 μs |    19.769 μs |     5.1340 μs |      8.900 μs |        2488 B |
| RowCountInBatch                         |  1,935.460 μs |   685.426 μs |   178.0030 μs |  1,875.700 μs |      213440 B |
| BatchRowCountInBatch                    |  1,606.300 μs |   398.382 μs |    61.6500 μs |  1,616.150 μs |      213440 B |
| RowCountAfterInsert                     |  1,446.025 μs |   370.681 μs |    57.3633 μs |  1,463.050 μs |      173336 B |
| RowCountAfterUpdate                     |  1,767.600 μs |   153.798 μs |    23.8004 μs |  1,774.650 μs |      226464 B |
| RowCountAfterSelect                     |    319.600 μs |   346.135 μs |    53.5647 μs |    309.950 μs |       45576 B |
| ConnectionOpen                          |     63.800 μs |    99.681 μs |    25.8869 μs |     80.100 μs |       19072 B |
| CreateSchema                            |    812.500 μs |   487.644 μs |   126.6396 μs |    754.500 μs |      118056 B |
| CreateTable                             |    964.740 μs |   454.079 μs |   117.9230 μs |    958.400 μs |      118056 B |
| InsertSingle                            |  2,195.440 μs |   502.168 μs |   130.4114 μs |  2,209.700 μs |      228200 B |
| InsertCustomStartId                     |  3,131.850 μs |   388.045 μs |    60.0505 μs |  3,124.400 μs |      339296 B |
| InsertDefaultColumns                    |  2,491.420 μs |   477.572 μs |   124.0239 μs |  2,517.200 μs |      247000 B |
| InsertNullableColumns                   |  1,845.025 μs |   532.140 μs |    82.3492 μs |  1,847.050 μs |      142632 B |
| InsertNotNullWithoutDefault             |    885.760 μs |   285.319 μs |    74.0963 μs |    889.400 μs |       68328 B |
| CheckConstraintsValidInsert             |  2,844.380 μs |   273.835 μs |    71.1140 μs |  2,836.900 μs |      194992 B |
| CheckConstraintsInvalidInsert           |  1,830.400 μs |   529.996 μs |   137.6383 μs |  1,877.200 μs |      129240 B |
| CheckConstraintsInvalidUpdate           |  2,392.160 μs |   497.746 μs |   129.2632 μs |  2,437.400 μs |      221264 B |
| InsertBatch100                          | 17,223.875 μs | 2,700.684 μs |   417.9338 μs | 17,095.400 μs |     3631008 B |
| InsertBatch100Parallel                  | 24,355.400 μs | 9,997.095 μs | 1,547.0614 μs | 24,477.700 μs |     5626240 B |
| SelectByPk                              |    511.600 μs |   247.200 μs |    38.2544 μs |    517.300 μs |       46536 B |
| SelectJoin                              |    793.040 μs |   191.279 μs |    49.6745 μs |    768.100 μs |       98504 B |
| SelectJoinCount                         |    949.425 μs |   267.988 μs |    41.4715 μs |    955.600 μs |       98504 B |
| AllRowsCount                            |    899.840 μs |   276.840 μs |    71.8945 μs |    917.700 μs |       86720 B |
| SelectAllRowsCount                      |    630.580 μs |   291.905 μs |    75.8068 μs |    643.700 μs |       86720 B |
| AllRowsSnapshot                         |    891.260 μs |   167.320 μs |    43.4524 μs |    887.500 μs |       94232 B |
| SelectAllRowsSnapshot                   |    821.525 μs |   188.853 μs |    29.2251 μs |    814.250 μs |       94232 B |
| UpdateByPk                              |  2,058.200 μs |   382.536 μs |    59.1979 μs |  2,080.000 μs |      278632 B |
| UpdateDeleteRoundTrip                   |  2,677.775 μs |   421.857 μs |    65.2828 μs |  2,656.800 μs |      308616 B |
| ParameterUpdateDeleteRoundTrip          |  3,140.400 μs | 1,092.429 μs |   169.0546 μs |  3,208.950 μs |      308616 B |
| DeleteByPk                              |  2,344.900 μs |   407.918 μs |   105.9349 μs |  2,294.800 μs |      271760 B |
| ParameterProjection                     |  2,788.080 μs |   751.091 μs |   195.0560 μs |  2,837.500 μs |      274280 B |
| ParameterInsertSingle                   |  2,393.270 μs |   248.949 μs |    64.6513 μs |  2,384.350 μs |      230400 B |
| ParameterInsertRoundTrip                |  4,802.460 μs |   954.986 μs |   248.0067 μs |  4,850.300 μs |      501752 B |
| ParameterInsertNullRoundTrip            |  3,642.400 μs |   402.041 μs |   104.4089 μs |  3,675.100 μs |      309992 B |
| ParameterSelectByNameMatrix             |    655.075 μs |   230.079 μs |    35.6050 μs |    667.900 μs |       79728 B |
| ParameterSelectByIdMatrix               |    614.120 μs |   305.096 μs |    79.2325 μs |    598.700 μs |       54264 B |
| ParameterRoundTripMatrix                |  3,258.240 μs |   207.512 μs |    53.8903 μs |  3,278.200 μs |      310944 B |
| ParameterTypeMatrix                     |  3,159.525 μs |   746.501 μs |   115.5218 μs |  3,197.950 μs |      299560 B |
| ParameterDateCurrencyMatrix             |  1,965.860 μs |   315.095 μs |    81.8293 μs |  1,992.200 μs |      194960 B |
| SelectParameterByName                   |    727.700 μs |   400.649 μs |    62.0009 μs |    743.450 μs |       79728 B |
| SelectParameterById                     |    751.200 μs |   231.882 μs |    60.2191 μs |    776.700 μs |       54264 B |
| SelectParameterRoundTripMatrix          |  3,157.025 μs |   301.481 μs |    46.6545 μs |  3,156.750 μs |      310944 B |
| SelectParameterTypeMatrix               |  2,502.440 μs |   455.450 μs |   118.2788 μs |  2,522.400 μs |      299496 B |
| SelectParameterDateCurrencyMatrix       |  2,101.375 μs |   239.463 μs |    37.0572 μs |  2,098.200 μs |      194960 B |
| TypedFieldStorageMatrix                 |  6,825.440 μs | 2,717.861 μs |   705.8198 μs |  6,553.600 μs |      717272 B |
| TypedFieldFunctionMatrix                |  4,693.750 μs |   310.083 μs |    47.9857 μs |  4,679.150 μs |      599368 B |
| TypedFieldCalculationMatrix             |  6,235.680 μs |   841.069 μs |   218.4228 μs |  6,217.000 μs |      643760 B |
| TypedFieldAndFunctionBlend              | 10,176.320 μs | 5,134.290 μs | 1,333.3588 μs |  9,410.500 μs |     1007384 B |
| TypedFieldCompoundPredicateMatrix       |  3,266.220 μs |   996.237 μs |   258.7197 μs |  3,209.900 μs |      346784 B |
| TypedFieldCastCalculationMatrix         |  6,935.525 μs | 1,156.032 μs |   178.8972 μs |  6,961.550 μs |      699432 B |
| CastCalculationMatrix                   |  8,923.160 μs | 2,589.384 μs |   672.4548 μs |  8,605.800 μs |      699432 B |
| TypedFieldNullComparisonMatrix          |  6,134.390 μs | 1,581.539 μs |   410.7208 μs |  6,107.750 μs |      708352 B |
| NullComparisonMatrix                    |  6,362.580 μs | 1,267.464 μs |   329.1564 μs |  6,367.400 μs |      708352 B |
| TypedFieldTextLengthMatrix              |  6,233.500 μs |   400.765 μs |    62.0188 μs |  6,248.350 μs |      763240 B |
| TextLengthMatrix                        |  7,347.025 μs | 1,371.188 μs |   212.1929 μs |  7,375.200 μs |      763240 B |
| TypedFieldTextCaseMatrix                |  6,435.860 μs | 1,634.901 μs |   424.5787 μs |  6,265.300 μs |      672664 B |
| TextCaseMatrix                          |  5,027.300 μs |   422.736 μs |    65.4189 μs |  5,054.150 μs |      672664 B |
| TypedFieldPredicateMatrix               |  4,072.725 μs |   841.187 μs |   130.1746 μs |  4,059.350 μs |      540032 B |
| StoredProcedureCall                     |    421.130 μs |   105.632 μs |    27.4322 μs |    419.250 μs |       12584 B |
| SequenceNextValue                       |    701.280 μs |   460.960 μs |   119.7099 μs |    673.200 μs |       41736 B |
| SequenceNextValues                      |    509.775 μs |    86.683 μs |    13.4143 μs |    514.000 μs |       41736 B |
| SequenceCurrentValue                    |    804.000 μs |   207.409 μs |    32.0968 μs |    810.550 μs |       63776 B |
| SequenceInsertRoundTrip                 |  4,151.020 μs |   573.632 μs |   148.9704 μs |  4,169.000 μs |      323176 B |
| SequenceInsertExpression                |  3,680.650 μs |   371.200 μs |    57.4436 μs |  3,699.300 μs |      293240 B |
| SequenceSelectProjection                |    478.540 μs |   182.810 μs |    47.4752 μs |    482.700 μs |       31272 B |
| SequenceExpressionFilter                |  2,378.625 μs |   338.140 μs |    52.3275 μs |  2,361.850 μs |      299008 B |
| SequenceCaseWhereMatrix                 |  1,962.125 μs |   488.316 μs |    75.5674 μs |  1,982.050 μs |      205600 B |
| SequenceTemporalMatrix                  |  1,664.130 μs |   899.344 μs |   233.5567 μs |  1,629.550 μs |      147072 B |
| SequenceJoinAggregate                   |  9,601.150 μs | 3,294.498 μs |   855.5706 μs |  9,777.950 μs |     1094008 B |
| ExecutionPlan                           |    466.070 μs |   239.245 μs |    62.1313 μs |    504.850 μs |       46008 B |
| ExecutionPlanSelect                     |    521.075 μs |   196.906 μs |    30.4714 μs |    531.650 μs |       46008 B |
| ExecutionPlanJoin                       |    866.840 μs |   428.458 μs |   111.2691 μs |    866.900 μs |       83672 B |
| ExecutionPlanDml                        |    446.300 μs |   220.817 μs |    34.1716 μs |    455.050 μs |       30808 B |
| DebugTraceSelect                        |    440.075 μs |   341.367 μs |    52.8268 μs |    449.600 μs |       45336 B |
| DebugTraceBatch                         |    677.020 μs |   365.930 μs |    95.0309 μs |    643.200 μs |       82344 B |
| DebugTraceJson                          |     59.480 μs |   102.427 μs |    26.5999 μs |     66.000 μs |       17392 B |
| LastExecutionPlansHistory               |    544.775 μs |   276.771 μs |    42.8305 μs |    553.700 μs |       54720 B |
| ParseStringAggregateWithinGroup         |     12.325 μs |    30.141 μs |     4.6643 μs |     13.450 μs |        1144 B |
| Upsert                                  |  2,516.940 μs |   572.384 μs |   148.6463 μs |  2,424.900 μs |      286656 B |
| MergeInsertThenUpdate                   |  3,125.300 μs |   476.076 μs |   123.6355 μs |  3,063.200 μs |      385400 B |
| UpsertInsertThenUpdate                  |  3,913.220 μs | 1,889.561 μs |   490.7130 μs |  3,658.200 μs |      312904 B |
| StringAggregate                         |    546.350 μs |   321.387 μs |    49.7351 μs |    564.950 μs |       62008 B |
| DateScalar                              |    142.660 μs |   202.101 μs |    52.4849 μs |    150.100 μs |        8848 B |
| ScalarTemporalMatrix                    |  1,078.240 μs |   448.740 μs |   116.5363 μs |  1,106.900 μs |      118368 B |
| MathFunctions                           |  2,106.080 μs |   601.075 μs |   156.0972 μs |  2,145.900 μs |      372264 B |
| MathLogBaseFunction                     |    297.700 μs |   268.804 μs |    41.5978 μs |    314.400 μs |       32096 B |
| MathLog2Function                        |      4.840 μs |     6.956 μs |     1.8064 μs |      5.200 μs |             - |
| MathPiFunction                          |    347.300 μs |   242.846 μs |    37.5808 μs |    363.350 μs |       30304 B |
| MathRandFunction                        |      5.700 μs |     3.723 μs |     0.9670 μs |      5.500 μs |             - |
| MathRemainderFunction                   |      7.880 μs |    12.553 μs |     3.2599 μs |      8.900 μs |             - |
| MathTruncFunction                       |      4.900 μs |    18.866 μs |     4.8995 μs |      2.400 μs |             - |
| MathCotFunction                         |    434.360 μs |   470.219 μs |   122.1144 μs |    397.900 μs |       30344 B |
| MySqlUtilityMathFunctions               |     14.980 μs |    13.251 μs |     3.4412 μs |     13.000 μs |             - |
| GreatestLeastModFunctions               |    964.240 μs |   674.302 μs |   175.1141 μs |    899.700 μs |       97424 B |
| Db2AliasMathFunctions                   |      7.290 μs |     2.745 μs |     0.7127 μs |      7.550 μs |             - |
| FirebirdAliasMathFunctions              |      5.740 μs |     8.690 μs |     2.2568 μs |      5.900 μs |             - |
| MathTranscendentalFunctions             |  1,457.950 μs |   658.969 μs |   171.1322 μs |  1,430.550 μs |      242928 B |
| SqlServerMetadataFunctions              |    245.050 μs |   208.640 μs |    32.2872 μs |    238.900 μs |       25280 B |
| ScopeIdentity                           |    503.660 μs |   288.408 μs |    74.8986 μs |    462.100 μs |       24856 B |
| SqlServerSystemFunctions                |    558.425 μs |   192.553 μs |    29.7978 μs |    546.200 μs |       25192 B |
| SqlServerSpecialFunctions               |    371.325 μs |   228.335 μs |    35.3351 μs |    385.300 μs |       24928 B |
| SqlServerContextFunctions               |    253.000 μs |   262.430 μs |    40.6113 μs |    257.400 μs |       24960 B |
| SqlServerTransactionStateFunctions      |    234.630 μs |   270.271 μs |    70.1886 μs |    199.550 μs |       25008 B |
| SqlServerSessionFunctions               |    368.600 μs |   378.414 μs |    98.2730 μs |    332.700 μs |       25024 B |
| StringBasicFunctions                    |    239.100 μs |   149.409 μs |    23.1213 μs |    241.500 μs |       24888 B |
| StringUtilityFunctions                  |    274.660 μs |   112.043 μs |    29.0972 μs |    269.100 μs |       24976 B |
| StringMetadataFunctions                 |    221.590 μs |   209.256 μs |    54.3432 μs |    226.450 μs |       24936 B |
| StringEscape                            |      4.510 μs |    14.947 μs |     3.8818 μs |      3.050 μs |             - |
| Translate                               |      8.375 μs |    45.373 μs |     7.0216 μs |      7.350 μs |             - |
| FormatMessage                           |      1.250 μs |     2.009 μs |     0.3109 μs |      1.150 μs |             - |
| IsJson                                  |      5.960 μs |    11.255 μs |     2.9228 μs |      6.600 μs |             - |
| Format                                  |      5.600 μs |     6.137 μs |     1.5937 μs |      5.900 μs |             - |
| ParseFamily                             |    175.825 μs |   159.002 μs |    24.6057 μs |    181.650 μs |       24840 B |
| Soundex                                 |    193.070 μs |   167.395 μs |    43.4719 μs |    167.150 μs |       24808 B |
| Compression                             |    141.000 μs |    92.604 μs |    14.3306 μs |    136.000 μs |       24848 B |
| ApproxCountDistinct                     |    569.460 μs |   816.316 μs |   211.9947 μs |    491.500 μs |       24920 B |
| PercentileAggregateFunctions            |      5.500 μs |    11.702 μs |     3.0389 μs |      6.000 μs |             - |
| SqlServerAggregateFunctions             |    231.660 μs |   151.009 μs |    39.2167 μs |    216.500 μs |       25040 B |
| StringAggregateOrdered                  |    853.520 μs |   613.437 μs |   159.3077 μs |    817.700 μs |       74928 B |
| StringAggregateDistinct                 |  2,093.025 μs | 1,637.596 μs |   253.4197 μs |  2,162.150 μs |       88256 B |
| StringAggregateCustomSeparator          |  1,015.100 μs |   335.628 μs |    51.9388 μs |  1,009.450 μs |       74928 B |
| StringAggregateLargeGroup               |  1,625.850 μs |   323.265 μs |    50.0256 μs |  1,614.450 μs |       84000 B |
| StringAggregateSummaryMatrix            |  3,409.120 μs | 1,979.234 μs |   514.0008 μs |  3,451.300 μs |      212864 B |
| StringAggregateGroupCaseMatrix          |  3,396.400 μs | 2,568.062 μs |   666.9176 μs |  3,287.000 μs |      599264 B |
| StringAggregationSummaryMatrix          |  1,407.725 μs |   488.093 μs |    75.5330 μs |  1,390.150 μs |      212864 B |
| StringAggregationGroupCaseMatrix        |  4,080.090 μs | 2,554.844 μs |   663.4848 μs |  3,739.350 μs |      600552 B |
| StringAggregationVariants               |  2,930.225 μs |   777.337 μs |   120.2938 μs |  2,948.100 μs |      381976 B |
| SequenceNextValue                       |    570.125 μs |   648.400 μs |   100.3406 μs |    618.150 μs |       41736 B |
| ParseJsonExtract                        |     15.020 μs |    26.403 μs |     6.8569 μs |     11.900 μs |         800 B |
| JsonInsertCast                          |    389.340 μs |   198.918 μs |    51.6584 μs |    369.300 μs |       41160 B |
| JsonInsertCastReturnsNull               |    363.175 μs |   161.556 μs |    25.0010 μs |    352.300 μs |       41160 B |
| JsonScalarRead                          |    442.920 μs |   321.505 μs |    83.4938 μs |    421.200 μs |       40472 B |
| JsonPathRead                            |    524.920 μs |   315.379 μs |    81.9030 μs |    495.600 μs |       42752 B |
| JsonMissingPathRead                     |    582.510 μs |   165.442 μs |    42.9647 μs |    580.850 μs |       41536 B |
| JsonMissingPathReturnsNull              |    583.700 μs |   345.330 μs |    89.6811 μs |    556.800 μs |       41536 B |
| JsonQueryRootFragment                   |      5.360 μs |    10.399 μs |     2.7006 μs |      6.000 μs |             - |
| JsonModifyReplace                       |      4.340 μs |    11.827 μs |     3.0713 μs |      4.700 μs |             - |
| JsonTypedFieldMatrix                    |  6,398.220 μs |   457.879 μs |   118.9096 μs |  6,370.200 μs |      642360 B |
| JsonEachFromArray                       |    453.220 μs |   208.857 μs |    54.2395 μs |    421.800 μs |       37712 B |
| JsonEachFromObject                      |    533.700 μs |   306.025 μs |    47.3576 μs |    551.100 μs |       38568 B |
| JsonTreeStructure                       |      7.650 μs |     4.850 μs |     0.7506 μs |      7.500 μs |             - |
| OpenJsonArray                           |      5.620 μs |    10.627 μs |     2.7599 μs |      7.500 μs |             - |
| CreateTableWithFK                       |  3,021.860 μs | 1,397.622 μs |   362.9579 μs |  2,989.200 μs |      231024 B |
| CreateTableWithFKInsert                 |  2,294.470 μs |   967.347 μs |   251.2171 μs |  2,197.350 μs |      231136 B |
| InsertInTableWithFK                     |  2,153.800 μs |   785.675 μs |   204.0372 μs |  2,102.900 μs |      231136 B |
| DropTable                               |  1,024.470 μs |   374.258 μs |    97.1936 μs |  1,029.350 μs |      118056 B |
| TempTableCreateAndUse                   |  2,007.500 μs |   574.175 μs |    88.8542 μs |  1,988.050 μs |      251104 B |
| TempTableCrossConnectionIsolation       |  1,315.440 μs |   428.356 μs |   111.2427 μs |  1,379.000 μs |      148136 B |
| ResetVolatileData                       |    105.075 μs |    49.126 μs |     7.6024 μs |    104.200 μs |       20584 B |
| ResetAllVolatileData                    |    112.700 μs |    68.209 μs |    10.5554 μs |    113.950 μs |       20616 B |
| ConnectionReopenAfterClose              |     88.420 μs |   167.760 μs |    43.5669 μs |    103.000 μs |       19584 B |
| FluentSchemaBuild                       |      7.530 μs |     8.689 μs |     2.2565 μs |      7.050 μs |         216 B |
| FluentSeed100                           |     24.100 μs |    55.143 μs |     8.5335 μs |     23.400 μs |        8576 B |
| FluentSeed1000                          |    110.175 μs |    37.836 μs |     5.8551 μs |    110.500 μs |       80576 B |
| FluentScenarioCompose                   |     24.490 μs |    20.954 μs |     5.4418 μs |     26.050 μs |        1856 B |
| SchemaSnapshotExport                    |     47.675 μs |   111.302 μs |    17.2241 μs |     50.500 μs |        1960 B |
| SchemaSnapshotToJson                    |     56.340 μs |    95.271 μs |    24.7416 μs |     57.000 μs |       16696 B |
| SchemaSnapshotLoadJson                  |     26.980 μs |    31.737 μs |     8.2421 μs |     32.000 μs |        1056 B |
| SchemaSnapshotApply                     |     43.700 μs |    55.362 μs |     8.5674 μs |     45.300 μs |        1960 B |
| SchemaSnapshotRoundTrip                 |    122.050 μs |   168.962 μs |    26.1471 μs |    127.850 μs |       20920 B |
| SchemaSnapshotCompare                   |    168.890 μs |   141.028 μs |    36.6244 μs |    166.550 μs |       24080 B |
| TemporalCurrentTimestamp                |    151.080 μs |   265.754 μs |    69.0154 μs |    167.300 μs |        8848 B |
| TemporalDateAdd                         |    341.800 μs |   130.023 μs |    20.1211 μs |    341.550 μs |       33328 B |
| TemporalNowWhere                        |    300.900 μs |   332.316 μs |    86.3015 μs |    318.800 μs |       14744 B |
| TemporalNowOrderBy                      |    457.625 μs |   158.127 μs |    24.4703 μs |    455.750 μs |       54744 B |
| TemporalFieldMatrix                     |  6,566.425 μs |   822.836 μs |   127.3347 μs |  6,582.050 μs |      603912 B |
| TemporalComparisonMatrix                |  6,100.800 μs | 1,241.413 μs |   192.1100 μs |  6,068.200 μs |      564888 B |
| TemporalArithmeticMatrix                |  6,648.870 μs |   958.998 μs |   249.0488 μs |  6,666.850 μs |      659240 B |
| TemporalDateTrunc                       |      6.450 μs |    15.921 μs |     2.4637 μs |      7.400 μs |             - |
| TemporalTimeZoneOffset                  |      5.120 μs |    13.329 μs |     3.4615 μs |      5.700 μs |             - |
| TemporalFromParts                       |      7.325 μs |    17.510 μs |     2.7097 μs |      8.400 μs |             - |
| TemporalEndOfMonth                      |      6.000 μs |    12.412 μs |     3.2234 μs |      6.700 μs |             - |
| TemporalDateDiffBig                     |      5.700 μs |    14.304 μs |     2.2136 μs |      6.350 μs |             - |
| SavepointCreate                         |    110.860 μs |   143.316 μs |    37.2187 μs |     90.200 μs |        2960 B |
| RollbackToSavepoint                     |  2,964.900 μs |   905.002 μs |   235.0262 μs |  2,885.200 μs |      222528 B |
| ReleaseSavepoint                        |    138.500 μs |   146.856 μs |    38.1380 μs |    133.700 μs |        5152 B |
| NestedSavepointFlow                     |  2,877.120 μs |   476.497 μs |   123.7447 μs |  2,848.300 μs |      256400 B |
| TransactionCommit                       |  2,437.850 μs |   210.274 μs |    32.5401 μs |  2,448.650 μs |      188696 B |
| TransactionRollback                     |  2,924.280 μs | 1,066.368 μs |   276.9323 μs |  2,888.400 μs |      188696 B |
| TransactionalUpdateDeleteCommit         |  3,014.975 μs |   638.782 μs |    98.8522 μs |  2,998.400 μs |      312056 B |
| ParameterTransactionCommit              |  5,136.240 μs |   641.095 μs |   166.4903 μs |  5,143.500 μs |      503120 B |
| ParameterTransactionRollback            |  2,920.600 μs |   170.836 μs |    44.3655 μs |  2,925.900 μs |      269376 B |
| TempTableRollback                       |  1,087.120 μs |   348.576 μs |    90.5240 μs |  1,064.300 μs |      118640 B |
