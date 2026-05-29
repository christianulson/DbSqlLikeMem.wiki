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
| CteSimple                               |    591.640 μs |    273.690 μs |    71.0765 μs |    578.500 μs |       59024 B |
| SelectCteSimple                         |    631.700 μs |    314.612 μs |    81.7039 μs |    605.600 μs |       59024 B |
| WindowRowNumber                         |    740.375 μs |    334.575 μs |    51.7759 μs |    752.650 μs |       74352 B |
| WindowLag                               |    849.110 μs |    337.299 μs |    87.5956 μs |    827.550 μs |       86448 B |
| SelectExistsPredicate                   |  1,134.590 μs |    382.059 μs |    99.2194 μs |  1,116.450 μs |      161328 B |
| SelectNotExistsPredicate                |  1,198.450 μs |    483.170 μs |    74.7711 μs |  1,207.600 μs |      153416 B |
| SelectLeftJoinAntiJoin                  |  1,038.240 μs |    354.729 μs |    92.1219 μs |    998.100 μs |      225400 B |
| SelectCorrelatedCount                   |  2,032.275 μs |    567.730 μs |    87.8568 μs |  2,060.800 μs |      227200 B |
| SelectScalarCaseMatrix                  |  2,639.275 μs |    446.346 μs |    69.0725 μs |  2,641.450 μs |      432936 B |
| GroupByHaving                           |  1,445.960 μs |    429.964 μs |   111.6602 μs |  1,423.800 μs |      218976 B |
| SelectGroupByHaving                     |    971.680 μs |    436.152 μs |   113.2674 μs |    912.500 μs |      218976 B |
| UnionAllProjection                      |  1,024.470 μs |    212.616 μs |    55.2157 μs |    991.750 μs |       98032 B |
| SelectUnionAllProjection                |    983.040 μs |    368.388 μs |    95.6692 μs |    976.500 μs |       98032 B |
| UnionDistinctProjection                 |  1,174.460 μs |    503.114 μs |   130.6572 μs |  1,158.200 μs |      121192 B |
| SelectUnionDistinctProjection           |  1,033.875 μs |    100.456 μs |    15.5457 μs |  1,034.550 μs |      121192 B |
| DistinctProjection                      |    524.340 μs |    410.915 μs |   106.7132 μs |    490.100 μs |       61824 B |
| SelectDistinctProjection                |    535.825 μs |    296.233 μs |    45.8424 μs |    536.150 μs |       61824 B |
| MultiJoinAggregate                      |  1,355.940 μs |    493.542 μs |   128.1713 μs |  1,369.800 μs |      290616 B |
| SelectMultiJoinAggregate                |  1,680.350 μs |    710.797 μs |   184.5918 μs |  1,570.850 μs |      290616 B |
| SelectScalarSubquery                    |  1,104.220 μs |    748.922 μs |   194.4927 μs |  1,008.800 μs |       68688 B |
| SelectInSubquery                        |  1,093.120 μs |    375.382 μs |    97.4855 μs |  1,052.800 μs |      132464 B |
| SelectNotInSubquery                     |  1,068.600 μs |    304.845 μs |    47.1752 μs |  1,081.950 μs |      133304 B |
| SelectBetweenLikeOrderByMatrix          |    948.630 μs |    413.306 μs |   107.3343 μs |    906.250 μs |       92808 B |
| CrossApplyProjection                    |  1,681.930 μs |    801.655 μs |   208.1872 μs |  1,580.150 μs |      308624 B |
| SelectCrossApplyProjection              |  1,481.650 μs |    216.128 μs |    33.4460 μs |  1,472.400 μs |      308624 B |
| OuterApplyProjection                    |  1,584.100 μs |    400.769 μs |    62.0195 μs |  1,601.600 μs |      332608 B |
| SelectOuterApplyProjection              |  2,051.160 μs |  1,551.097 μs |   402.8150 μs |  2,049.200 μs |      332608 B |
| PagedNameProjection                     |    561.180 μs |    415.718 μs |   107.9606 μs |    533.300 μs |       79848 B |
| SelectPagedNameProjection               |    637.460 μs |    206.149 μs |    53.5362 μs |    638.300 μs |       79848 B |
| ParseSimpleSelect                       |     11.000 μs |     25.872 μs |     4.0037 μs |     12.600 μs |         360 B |
| ParseComplexJoin                        |     12.760 μs |     28.778 μs |     7.4735 μs |      9.000 μs |        2184 B |
| ParseInsertReturning                    |     20.300 μs |      9.062 μs |     1.4024 μs |     20.650 μs |        1040 B |
| ParseOnConflictDoUpdate                 |     14.100 μs |      6.920 μs |     1.7972 μs |     13.400 μs |        1616 B |
| ParseAutoDialectTopLimitFetch           |     11.410 μs |     12.185 μs |     3.1643 μs |     11.150 μs |         648 B |
| PivotCount                              |    735.380 μs |    258.106 μs |    67.0294 μs |    762.900 μs |       62352 B |
| SelectPivotCount                        |    808.820 μs |    333.351 μs |    86.5702 μs |    768.700 μs |       62352 B |
| ReturningInsert                         |  1,840.550 μs |    318.152 μs |    82.6231 μs |  1,805.250 μs |      238648 B |
| BatchReturningInsert                    |  2,349.225 μs |    185.105 μs |    28.6452 μs |  2,350.200 μs |      238648 B |
| ReturningUpdate                         |  3,557.990 μs |  2,425.810 μs |   629.9752 μs |  3,336.150 μs |      289016 B |
| MergeBasic                              |  2,115.525 μs |    123.830 μs |    19.1629 μs |  2,112.150 μs |      295272 B |
| RelationalComposite                     | 17,353.625 μs |  2,245.180 μs |   347.4441 μs | 17,343.250 μs |     3158880 B |
| SelectRelationalComposite               | 13,444.800 μs |  1,853.218 μs |   286.7875 μs | 13,384.650 μs |     3158880 B |
| SelectApplyProjection                   |  2,626.750 μs |    597.550 μs |    92.4715 μs |  2,609.100 μs |      639464 B |
| SelectWindowFunctions                   |  1,923.900 μs |    767.438 μs |   199.3013 μs |  1,842.700 μs |      245256 B |
| SelectScalarSubqueryCaseMatrix          |  2,796.075 μs |    586.434 μs |    90.7514 μs |  2,782.050 μs |      432936 B |
| SelectRangeAndPivot                     |  3,653.450 μs |    480.707 μs |    74.3900 μs |  3,665.650 μs |      672608 B |
| InListPredicate                         |    844.800 μs |    282.309 μs |    73.3149 μs |    810.900 μs |       73992 B |
| BetweenPredicate                        |    677.550 μs |    354.596 μs |    54.8741 μs |    688.450 μs |       72960 B |
| LikePredicate                           |    908.550 μs |    216.092 μs |    56.1183 μs |    893.750 μs |       79816 B |
| NotLikePredicate                        |    745.650 μs |    285.016 μs |    74.0179 μs |    755.950 μs |       82512 B |
| NotEqualPredicate                       |    978.560 μs |    404.244 μs |   104.9809 μs |  1,004.500 μs |       81928 B |
| EqualPredicate                          |    697.240 μs |    284.288 μs |    73.8287 μs |    722.400 μs |       80664 B |
| GreaterThanPredicate                    |    665.625 μs |    116.632 μs |    18.0489 μs |    670.300 μs |       72944 B |
| LessThanPredicate                       |    856.430 μs |    473.009 μs |   122.8390 μs |    861.950 μs |       72944 B |
| GreaterThanOrEqualPredicate             |    972.580 μs |    507.658 μs |   131.8373 μs |    897.200 μs |       73320 B |
| LessThanOrEqualPredicate                |    646.340 μs |    317.054 μs |    82.3380 μs |    616.000 μs |       73320 B |
| NotInSubqueryNull                       |  1,767.525 μs |    223.141 μs |    34.5314 μs |  1,768.350 μs |      304888 B |
| SelectInListPredicate                   |    712.750 μs |    162.717 μs |    25.1806 μs |    714.400 μs |       73992 B |
| SelectBetweenPredicate                  |    577.525 μs |    221.288 μs |    34.2445 μs |    592.250 μs |       72960 B |
| SelectLikePredicate                     |    739.640 μs |    386.074 μs |   100.2622 μs |    723.300 μs |       79816 B |
| SelectNotLikePredicate                  |    923.450 μs |    246.518 μs |    64.0200 μs |    950.950 μs |       82512 B |
| SelectNotEqualPredicate                 |    635.300 μs |    310.218 μs |    80.5626 μs |    640.000 μs |       81928 B |
| SelectEqualPredicate                    |    774.580 μs |    403.187 μs |   104.7064 μs |    741.800 μs |       80664 B |
| SelectGreaterThanPredicate              |    697.720 μs |    288.043 μs |    74.8038 μs |    713.700 μs |       72944 B |
| SelectLessThanPredicate                 |    581.675 μs |    106.203 μs |    16.4350 μs |    575.700 μs |       72944 B |
| SelectGreaterThanOrEqualPredicate       |    660.625 μs |    232.169 μs |    35.9284 μs |    660.050 μs |       73320 B |
| SelectLessThanOrEqualPredicate          |    676.490 μs |    681.291 μs |   176.9291 μs |    562.850 μs |       73320 B |
| SelectNotInSubqueryNull                 |  1,655.650 μs |    655.984 μs |   101.5142 μs |  1,652.900 μs |      304888 B |
| SelectBetweenLikeOrderBy                |    790.940 μs |    433.507 μs |   112.5804 μs |    790.000 μs |       92808 B |
| CteMaterializedHint                     |      8.720 μs |     10.171 μs |     2.6414 μs |      7.800 μs |             - |
| SelectCteMaterializedHint               |      5.575 μs |      5.126 μs |     0.7932 μs |      5.650 μs |             - |
| DistinctOnProjection                    |      5.020 μs |     12.749 μs |     3.3109 μs |      3.400 μs |             - |
| SelectDistinctOnProjection              |      5.140 μs |     10.526 μs |     2.7337 μs |      6.200 μs |             - |
| OrderByNameMatrix                       |    559.150 μs |    267.777 μs |    41.4388 μs |    544.350 μs |       71288 B |
| SelectOrderByName                       |    477.490 μs |    386.502 μs |   100.3733 μs |    417.950 μs |       71288 B |
| SelectOrderByNameMatrix                 |    501.040 μs |    374.555 μs |    97.2706 μs |    446.000 μs |       71288 B |
| OrderByOrdinalMatrix                    |    667.780 μs |    505.402 μs |   131.2514 μs |    666.700 μs |       78208 B |
| SelectOrderByOrdinal                    |    754.950 μs |    360.891 μs |    93.7222 μs |    744.350 μs |       78208 B |
| SelectOrderByOrdinalMatrix              |    593.680 μs |    154.657 μs |    40.1639 μs |    600.800 μs |       78208 B |
| OrderByNameDescendingMatrix             |    566.190 μs |    481.088 μs |   124.9370 μs |    519.450 μs |       71928 B |
| SelectOrderByNameDescending             |    599.180 μs |    428.527 μs |   111.2871 μs |    559.900 μs |       71928 B |
| SelectOrderByNameDescendingMatrix       |  1,069.750 μs |  1,641.410 μs |   254.0100 μs |    992.500 μs |       71928 B |
| NamePaginationMatrix                    |  1,188.900 μs |    486.374 μs |   126.3097 μs |  1,185.200 μs |      115328 B |
| SelectNamePaginationMatrix              |    806.850 μs |    247.101 μs |    38.2391 μs |    803.750 μs |      115328 B |
| GroupByNameInitialMatrix                |  3,220.150 μs |    615.361 μs |    95.2277 μs |  3,236.950 μs |      380616 B |
| SelectGroupByNameInitialMatrix          |  3,418.425 μs |    711.556 μs |   110.1141 μs |  3,405.950 μs |      380616 B |
| GroupByNameHavingMatrix                 |    944.750 μs |    329.818 μs |    51.0398 μs |    934.350 μs |      111680 B |
| SelectGroupByNameHaving                 |    690.010 μs |    404.147 μs |   104.9558 μs |    628.050 μs |      111680 B |
| SelectGroupByNameHavingMatrix           |    850.800 μs |    186.811 μs |    28.9092 μs |    839.850 μs |      111680 B |
| GroupByOrdinalMatrix                    |  1,190.925 μs |    407.828 μs |    63.1118 μs |  1,169.700 μs |      163832 B |
| SelectGroupByOrdinal                    |  1,557.450 μs |    827.897 μs |   128.1179 μs |  1,592.850 μs |      163832 B |
| SelectGroupByOrdinalMatrix              |  1,741.720 μs |    376.550 μs |    97.7887 μs |  1,753.300 μs |      163832 B |
| DistinctOrderByOrdinalMatrix            |    600.120 μs |    437.590 μs |   113.6406 μs |    555.800 μs |       85168 B |
| SelectDistinctOrderByOrdinal            |    533.880 μs |    313.894 μs |    81.5172 μs |    505.000 μs |       85168 B |
| SelectDistinctOrderByOrdinalMatrix      |    533.740 μs |    197.677 μs |    51.3362 μs |    527.700 μs |       85168 B |
| DistinctLikeOrderByOrdinalMatrix        |    857.670 μs |    365.706 μs |    94.9728 μs |    862.350 μs |       97984 B |
| SelectDistinctLikeOrderByOrdinal        |    930.740 μs |    544.724 μs |   141.4632 μs |    958.200 μs |       97984 B |
| SelectDistinctLikeOrderByOrdinalMatrix  |    697.840 μs |    222.942 μs |    57.8973 μs |    671.200 μs |       97984 B |
| JoinTypedExpressionMatrix               |  3,366.450 μs |  1,191.314 μs |   309.3804 μs |  3,265.950 μs |      474688 B |
| JoinNullAggregateMatrix                 |  3,682.700 μs |    872.109 μs |   226.4838 μs |  3,534.000 μs |      503624 B |
| JoinCastNullMatrix                      |  2,824.200 μs |  1,356.386 μs |   352.2493 μs |  2,773.600 μs |      469952 B |
| JoinCastTextComparisonMatrix            |  3,343.480 μs |  1,016.280 μs |   263.9247 μs |  3,182.800 μs |      517088 B |
| JoinHavingCastMatrix                    |  4,180.740 μs |    952.847 μs |   247.4513 μs |  4,081.600 μs |      474864 B |
| JoinLengthNumericMatrix                 |  2,845.400 μs |    362.096 μs |    56.0347 μs |  2,843.700 μs |      546496 B |
| JoinTextCaseLengthMatrix                |  3,208.875 μs |    733.013 μs |   113.4346 μs |  3,235.200 μs |      517120 B |
| JoinDistinctCaseMatrix                  |  2,127.840 μs |    780.710 μs |   202.7479 μs |  2,012.900 μs |      412576 B |
| JoinDistinctHavingMatrix                |  2,882.775 μs |    349.910 μs |    54.1489 μs |  2,886.000 μs |      495064 B |
| SelectJoinTypedExpressionMatrix         |  3,742.350 μs |    434.191 μs |    67.1915 μs |  3,731.350 μs |      474688 B |
| SelectJoinNullAggregateMatrix           |  3,372.125 μs |    473.260 μs |    73.2375 μs |  3,362.500 μs |      503624 B |
| SelectJoinCastNullMatrix                |  2,678.350 μs |    862.203 μs |   133.4268 μs |  2,631.450 μs |      469952 B |
| SelectJoinCastTextComparisonMatrix      |  3,625.100 μs |    418.961 μs |    64.8346 μs |  3,607.050 μs |      517088 B |
| SelectJoinHavingCastMatrix              |  4,434.025 μs |    341.080 μs |    52.7825 μs |  4,446.750 μs |      474864 B |
| SelectJoinLengthNumericMatrix           |  3,663.150 μs |  1,459.838 μs |   379.1153 μs |  3,515.550 μs |      546496 B |
| SelectJoinTextCaseLengthMatrix          |  3,554.240 μs |    862.324 μs |   223.9429 μs |  3,481.000 μs |      517120 B |
| SelectJoinDistinctCaseMatrix            |  1,717.600 μs |     45.628 μs |     7.0609 μs |  1,717.850 μs |      412576 B |
| SelectJoinDistinctHavingMatrix          |  3,795.920 μs |    895.735 μs |   232.6195 μs |  3,710.100 μs |      495064 B |
| SelectJoinTemporalMatrix                |  3,000.075 μs |    822.256 μs |   127.2450 μs |  3,018.000 μs |      437016 B |
| SelectJoinWindowMatrix                  |  1,564.250 μs |    562.199 μs |    87.0010 μs |  1,600.300 μs |      354448 B |
| SelectJoinWindowTemporalMatrix          |  2,444.800 μs |    845.043 μs |   219.4549 μs |  2,335.700 μs |      436424 B |
| SelectJoinWindowAggregateTemporalMatrix |  4,322.725 μs |    814.115 μs |   125.9852 μs |  4,321.850 μs |      585056 B |
| StringSplitProjection                   |      6.170 μs |     10.287 μs |     2.6715 μs |      6.450 μs |             - |
| SelectStringSplitFunction               |      5.320 μs |     10.087 μs |     2.6195 μs |      6.500 μs |             - |
| ForJsonPathProjection                   |      1.875 μs |      5.518 μs |     0.8539 μs |      1.600 μs |             - |
| SelectForJsonPath                       |      5.360 μs |      9.375 μs |     2.4347 μs |      5.300 μs |             - |
| JoinWindowTemporalMatrix                |  2,315.200 μs |    501.084 μs |    77.5433 μs |  2,296.650 μs |      436424 B |
| JoinTemporalMatrix                      |  2,415.800 μs |    640.239 μs |    99.0777 μs |  2,418.600 μs |      437016 B |
| JoinWindowMatrix                        |  1,827.350 μs |    649.023 μs |   100.4370 μs |  1,855.500 μs |      354448 B |
| JoinWindowAggregateTemporalMatrix       |  4,479.400 μs |    359.822 μs |    55.6829 μs |  4,496.100 μs |      585056 B |
| ApplyTemporalComposite                  |  5,698.820 μs |  1,852.417 μs |   481.0669 μs |  5,578.900 μs |     1074976 B |
| SelectApplyTemporalComposite            |  5,650.300 μs |  1,774.026 μs |   460.7090 μs |  5,376.500 μs |     1074976 B |
| ApplyWindowTemporalComposite            |  8,218.525 μs |    633.707 μs |    98.0669 μs |  8,234.650 μs |     1427120 B |
| SelectApplyWindowTemporalComposite      |  7,728.950 μs |  1,246.247 μs |   192.8581 μs |  7,718.400 μs |     1427120 B |
| PartitionPruningSelect                  |    661.300 μs |    297.889 μs |    46.0987 μs |    677.750 μs |      139328 B |
| SelectPartitionPruning                  |    817.680 μs |    433.822 μs |   112.6621 μs |    835.700 μs |      139328 B |
| WindowLead                              |  1,277.650 μs |    746.548 μs |   193.8760 μs |  1,287.350 μs |       86488 B |
| WindowRankDenseRank                     |  1,949.800 μs |    368.550 μs |    57.0335 μs |  1,973.250 μs |      203960 B |
| WindowFirstLastValue                    |  1,264.050 μs |    328.658 μs |    50.8603 μs |  1,269.750 μs |      147928 B |
| WindowNtile                             |    929.270 μs |    285.355 μs |    74.1057 μs |    938.750 μs |      109040 B |
| WindowPercentRankCumeDist               |  1,791.450 μs |    398.089 μs |    61.6047 μs |  1,804.950 μs |      164104 B |
| WindowNthValue                          |  1,351.110 μs |    847.335 μs |   220.0501 μs |  1,333.750 μs |      121632 B |
| SelectWindowRankDenseRank               |  2,425.390 μs |    691.280 μs |   179.5231 μs |  2,446.550 μs |      203960 B |
| SelectWindowFirstLastValue              |  1,447.640 μs |    811.940 μs |   210.8582 μs |  1,361.800 μs |      147928 B |
| SelectWindowNtile                       |  1,232.950 μs |    630.594 μs |    97.5852 μs |  1,267.050 μs |      109040 B |
| SelectWindowPercentRankCumeDist         |  1,941.250 μs |    561.987 μs |   145.9462 μs |  1,880.050 μs |      164104 B |
| SelectWindowNthValue                    |    911.280 μs |    320.651 μs |    83.2720 μs |    855.000 μs |      121632 B |
| InsertBatch10                           |  3,427.300 μs |    625.420 μs |    96.7845 μs |  3,441.700 μs |      543736 B |
| BatchInsert10                           |  2,211.025 μs |    513.358 μs |    79.4427 μs |  2,233.750 μs |      299208 B |
| BatchInsert100                          | 11,682.250 μs | 13,245.702 μs | 2,049.7870 μs | 12,089.750 μs |     1340376 B |
| BatchMixedReadWrite                     |  2,708.380 μs |    903.858 μs |   234.7291 μs |  2,607.000 μs |      292680 B |
| BatchScalar                             |  3,619.660 μs |  2,926.695 μs |   760.0535 μs |  3,236.500 μs |      278240 B |
| BatchNonQuery                           |  2,262.160 μs |    394.466 μs |   102.4416 μs |  2,267.700 μs |      270536 B |
| BatchReaderMultiResult                  |  2,149.425 μs |    267.316 μs |    41.3674 μs |  2,148.050 μs |      276144 B |
| BatchTransactionControl                 |  1,599.500 μs |    392.510 μs |   101.9336 μs |  1,604.200 μs |      213704 B |
| ParseMultiStatementBatch                |     15.020 μs |     21.648 μs |     5.6220 μs |     13.400 μs |        2488 B |
| RowCountInBatch                         |  1,802.175 μs |    482.264 μs |    74.6308 μs |  1,813.500 μs |      223232 B |
| BatchRowCountInBatch                    |  2,065.230 μs |  1,084.900 μs |   281.7450 μs |  1,895.450 μs |      223232 B |
| RowCountAfterInsert                     |  1,618.520 μs |    492.895 μs |   128.0033 μs |  1,658.200 μs |      183240 B |
| RowCountAfterUpdate                     |  2,245.980 μs |    622.040 μs |   161.5418 μs |  2,169.300 μs |      236152 B |
| RowCountAfterSelect                     |    313.600 μs |    292.248 μs |    45.2257 μs |    323.850 μs |       45544 B |
| ConnectionOpen                          |     71.680 μs |    114.322 μs |    29.6892 μs |     69.800 μs |       18528 B |
| CreateSchema                            |  1,035.050 μs |    417.581 μs |   108.4444 μs |  1,034.850 μs |      125544 B |
| CreateTable                             |  1,109.680 μs |    353.984 μs |    91.9285 μs |  1,054.800 μs |      125544 B |
| InsertSingle                            |  2,031.520 μs |    467.597 μs |   121.4334 μs |  1,986.900 μs |      238648 B |
| InsertCustomStartId                     |  3,305.100 μs |    918.430 μs |   238.5133 μs |  3,209.600 μs |      350024 B |
| InsertDefaultColumns                    |  2,437.640 μs |    337.527 μs |    87.6546 μs |  2,404.900 μs |      258408 B |
| InsertNullableColumns                   |  1,698.890 μs |    682.776 μs |   177.3147 μs |  1,707.150 μs |      142176 B |
| InsertNotNullWithoutDefault             |    799.125 μs |    287.979 μs |    44.5650 μs |    820.850 μs |       67744 B |
| CheckConstraintsValidInsert             |  3,080.275 μs |    617.309 μs |    95.5293 μs |  3,116.550 μs |      193560 B |
| CheckConstraintsInvalidInsert           |  1,685.800 μs |    296.850 μs |    77.0909 μs |  1,701.100 μs |      127568 B |
| CheckConstraintsInvalidUpdate           |  3,094.000 μs |  1,166.486 μs |   302.9327 μs |  3,032.700 μs |      219736 B |
| InsertBatch100                          | 20,021.275 μs |  1,800.215 μs |   278.5852 μs | 20,015.200 μs |     3610656 B |
| InsertBatch100Parallel                  | 23,397.275 μs |  2,023.127 μs |   313.0811 μs | 23,448.150 μs |     5601392 B |
| SelectByPk                              |    480.660 μs |    309.666 μs |    80.4192 μs |    456.200 μs |       46680 B |
| SelectJoin                              |    873.160 μs |    374.546 μs |    97.2684 μs |    902.600 μs |      106808 B |
| SelectJoinCount                         |    939.900 μs |    288.114 μs |    74.8223 μs |    935.200 μs |      106808 B |
| AllRowsCount                            |    756.575 μs |    443.229 μs |    68.5903 μs |    757.200 μs |       86536 B |
| SelectAllRowsCount                      |    806.025 μs |    231.643 μs |    35.8470 μs |    809.500 μs |       86536 B |
| AllRowsSnapshot                         |    701.060 μs |    346.614 μs |    90.0146 μs |    642.200 μs |       94192 B |
| SelectAllRowsSnapshot                   |  1,046.960 μs |    716.251 μs |   186.0080 μs |  1,003.200 μs |       94192 B |
| UpdateByPk                              |  2,524.800 μs |    697.482 μs |   107.9362 μs |  2,540.800 μs |      289040 B |
| UpdateDeleteRoundTrip                   |  2,986.220 μs |    895.661 μs |   232.6003 μs |  2,971.000 μs |      319336 B |
| ParameterUpdateDeleteRoundTrip          |  2,949.560 μs |    778.945 μs |   202.2896 μs |  2,931.100 μs |      319344 B |
| DeleteByPk                              |  2,099.000 μs |    187.325 μs |    28.9888 μs |  2,094.000 μs |      282088 B |
| ParameterProjection                     |  2,432.410 μs |    237.386 μs |    61.6485 μs |  2,449.350 μs |      280616 B |
| ParameterInsertSingle                   |  2,468.150 μs |    341.897 μs |    52.9090 μs |  2,469.950 μs |      241392 B |
| ParameterInsertRoundTrip                |  5,282.700 μs |    528.483 μs |   137.2453 μs |  5,326.700 μs |      510904 B |
| ParameterInsertNullRoundTrip            |  3,299.000 μs |    717.692 μs |   186.3824 μs |  3,293.300 μs |      318936 B |
| ParameterSelectByNameMatrix             |    747.170 μs |    181.078 μs |    47.0254 μs |    749.550 μs |       80272 B |
| ParameterSelectByIdMatrix               |    668.090 μs |    249.950 μs |    64.9113 μs |    672.750 μs |       54800 B |
| ParameterRoundTripMatrix                |  3,937.190 μs |  1,587.172 μs |   412.1835 μs |  3,753.550 μs |      319808 B |
| ParameterTypeMatrix                     |  2,491.340 μs |    343.270 μs |    89.1460 μs |  2,522.600 μs |      306120 B |
| ParameterDateCurrencyMatrix             |  2,682.100 μs |    375.889 μs |    58.1692 μs |  2,697.750 μs |      204744 B |
| SelectParameterByName                   |    640.220 μs |    147.006 μs |    38.1769 μs |    624.800 μs |       80272 B |
| SelectParameterById                     |    515.400 μs |    170.308 μs |    44.2286 μs |    521.200 μs |       54800 B |
| SelectParameterRoundTripMatrix          |  3,257.100 μs |    453.829 μs |    70.2306 μs |  3,230.100 μs |      319808 B |
| SelectParameterTypeMatrix               |  1,997.290 μs |    432.757 μs |   112.3855 μs |  1,990.250 μs |      306120 B |
| SelectParameterDateCurrencyMatrix       |  2,282.180 μs |    853.054 μs |   221.5355 μs |  2,357.800 μs |      204712 B |
| TypedFieldStorageMatrix                 |  5,802.250 μs |  1,002.887 μs |   155.1978 μs |  5,756.350 μs |      728520 B |
| TypedFieldFunctionMatrix                |  5,813.950 μs |  1,724.796 μs |   447.9242 μs |  5,609.050 μs |      609552 B |
| TypedFieldCalculationMatrix             |  6,779.800 μs |  1,525.644 μs |   396.2050 μs |  6,593.700 μs |      654280 B |
| TypedFieldAndFunctionBlend              |  7,889.525 μs |  1,496.331 μs |   231.5589 μs |  7,862.500 μs |     1023816 B |
| TypedFieldCompoundPredicateMatrix       |  3,077.580 μs |    840.547 μs |   218.2875 μs |  3,076.800 μs |      356704 B |
| TypedFieldCastCalculationMatrix         |  7,576.060 μs |  1,461.784 μs |   379.6206 μs |  7,459.500 μs |      735512 B |
| CastCalculationMatrix                   |  6,041.825 μs |    999.078 μs |   154.6085 μs |  6,054.950 μs |      735512 B |
| TypedFieldNullComparisonMatrix          |  6,745.110 μs |  2,051.878 μs |   532.8662 μs |  6,904.950 μs |      717664 B |
| NullComparisonMatrix                    |  6,400.575 μs |    882.125 μs |   136.5099 μs |  6,366.800 μs |      717664 B |
| TypedFieldTextLengthMatrix              |  6,423.900 μs |    453.344 μs |    70.1555 μs |  6,436.400 μs |      786872 B |
| TextLengthMatrix                        |  7,525.475 μs |    292.660 μs |    45.2895 μs |  7,530.350 μs |      786872 B |
| TypedFieldTextCaseMatrix                |  6,092.880 μs |  1,334.276 μs |   346.5073 μs |  5,899.000 μs |      686608 B |
| TextCaseMatrix                          |  5,690.875 μs |    936.896 μs |   144.9857 μs |  5,686.100 μs |      686608 B |
| TypedFieldPredicateMatrix               |  5,786.240 μs |  1,100.743 μs |   285.8596 μs |  5,769.700 μs |      549536 B |
| StoredProcedureCall                     |    386.060 μs |    221.118 μs |    57.4236 μs |    377.000 μs |       12632 B |
| ExecutionPlan                           |    498.875 μs |    180.448 μs |    27.9246 μs |    500.300 μs |       46216 B |
| ExecutionPlanSelect                     |    580.520 μs |    423.593 μs |   110.0058 μs |    576.100 μs |       46216 B |
| ExecutionPlanJoin                       |    592.000 μs |    163.919 μs |    42.5692 μs |    591.800 μs |       84568 B |
| ExecutionPlanDml                        |    328.775 μs |    356.054 μs |    55.0998 μs |    334.850 μs |       30504 B |
| DebugTraceSelect                        |    545.610 μs |    190.633 μs |    49.5069 μs |    527.850 μs |       45872 B |
| DebugTraceBatch                         |    719.775 μs |    367.393 μs |    56.8545 μs |    706.900 μs |       82024 B |
| DebugTraceJson                          |     42.840 μs |    115.756 μs |    30.0615 μs |     25.000 μs |       17368 B |
| LastExecutionPlansHistory               |    539.200 μs |    199.035 μs |    30.8009 μs |    547.150 μs |       55432 B |
| ParseStringAggregateWithinGroup         |     12.190 μs |     25.569 μs |     6.6403 μs |     14.250 μs |        1144 B |
| Upsert                                  |  2,869.940 μs |    456.331 μs |   118.5077 μs |  2,835.500 μs |      295272 B |
| MergeInsertThenUpdate                   |      5.450 μs |     13.157 μs |     3.4169 μs |      4.150 μs |             - |
| UpsertInsertThenUpdate                  |  5,314.840 μs |  3,850.335 μs |   999.9198 μs |  5,707.700 μs |      320736 B |
| StringAggregate                         |    718.340 μs |    179.847 μs |    46.7057 μs |    723.400 μs |       60608 B |
| DateScalar                              |    172.680 μs |    137.730 μs |    35.7681 μs |    173.500 μs |        9024 B |
| ScalarTemporalMatrix                    |    924.040 μs |    274.508 μs |    71.2889 μs |    875.000 μs |      120672 B |
| MathFunctions                           |  2,293.830 μs |    799.713 μs |   207.6829 μs |  2,207.750 μs |      374648 B |
| MathLogBaseFunction                     |    393.280 μs |    301.466 μs |    78.2898 μs |    378.100 μs |       32296 B |
| MathLog2Function                        |    389.220 μs |    203.340 μs |    52.8067 μs |    380.600 μs |       30480 B |
| MathPiFunction                          |    503.690 μs |    239.655 μs |    62.2377 μs |    491.450 μs |       36432 B |
| MathRandFunction                        |    394.850 μs |    148.975 μs |    23.0540 μs |    394.600 μs |       30880 B |
| MathRemainderFunction                   |      5.410 μs |      6.961 μs |     1.8078 μs |      5.650 μs |             - |
| MathTruncFunction                       |      4.520 μs |     12.132 μs |     3.1507 μs |      2.800 μs |             - |
| MathCotFunction                         |    354.800 μs |    224.364 μs |    58.2666 μs |    329.400 μs |       30536 B |
| MySqlUtilityMathFunctions               |  1,765.460 μs |  1,302.248 μs |   338.1897 μs |  1,627.200 μs |      221440 B |
| GreatestLeastModFunctions               |      4.310 μs |     10.406 μs |     2.7024 μs |      3.350 μs |             - |
| Db2AliasMathFunctions                   |      4.925 μs |     11.358 μs |     1.7576 μs |      5.150 μs |             - |
| FirebirdAliasMathFunctions              |      6.840 μs |     10.047 μs |     2.6092 μs |      7.600 μs |             - |
| MathTranscendentalFunctions             |  1,221.250 μs |    237.496 μs |    36.7527 μs |  1,216.200 μs |      244496 B |
| SqlServerMetadataFunctions              |    249.800 μs |     88.447 μs |    13.6872 μs |    251.050 μs |       25160 B |
| ScopeIdentity                           |    291.925 μs |    345.813 μs |    53.5149 μs |    313.400 μs |       24744 B |
| SqlServerSystemFunctions                |    425.240 μs |    450.389 μs |   116.9647 μs |    441.400 μs |       25080 B |
| SqlServerSpecialFunctions               |    292.625 μs |    148.120 μs |    22.9217 μs |    299.200 μs |       24816 B |
| SqlServerContextFunctions               |    319.120 μs |    234.173 μs |    60.8139 μs |    337.400 μs |       24848 B |
| SqlServerTransactionStateFunctions      |    319.050 μs |    406.754 μs |   105.6326 μs |    294.250 μs |       24888 B |
| SqlServerSessionFunctions               |    551.130 μs |    448.442 μs |   116.4590 μs |    513.050 μs |       24912 B |
| StringBasicFunctions                    |    305.200 μs |    213.528 μs |    33.0437 μs |    311.850 μs |       24768 B |
| StringUtilityFunctions                  |    304.110 μs |    301.962 μs |    78.4185 μs |    285.250 μs |       24856 B |
| StringMetadataFunctions                 |    433.200 μs |    320.747 μs |    49.6359 μs |    448.350 μs |       24816 B |
| StringEscape                            |      8.630 μs |      2.950 μs |     0.7662 μs |      8.550 μs |             - |
| Translate                               |      9.380 μs |     15.509 μs |     4.0277 μs |      8.200 μs |             - |
| FormatMessage                           |      9.290 μs |     22.218 μs |     5.7700 μs |      7.150 μs |             - |
| IsJson                                  |      5.570 μs |     15.847 μs |     4.1155 μs |      6.450 μs |             - |
| Format                                  |      6.775 μs |      4.520 μs |     0.6994 μs |      6.800 μs |             - |
| ParseFamily                             |    295.940 μs |    298.595 μs |    77.5441 μs |    305.900 μs |       24728 B |
| Soundex                                 |    291.040 μs |    280.273 μs |    72.7860 μs |    260.600 μs |       24688 B |
| Compression                             |    357.600 μs |    157.070 μs |    24.3068 μs |    358.150 μs |       24728 B |
| ApproxCountDistinct                     |    357.020 μs |    237.066 μs |    61.5652 μs |    374.400 μs |       24808 B |
| PercentileAggregateFunctions            |      6.500 μs |      7.059 μs |     1.0924 μs |      6.350 μs |             - |
| SqlServerAggregateFunctions             |    323.425 μs |    136.618 μs |    21.1418 μs |    319.700 μs |       24936 B |
| StringAggregateOrdered                  |  1,025.430 μs |    379.217 μs |    98.4814 μs |  1,013.050 μs |       74064 B |
| StringAggregateDistinct                 |    932.120 μs |    262.400 μs |    68.1445 μs |    962.000 μs |       87720 B |
| StringAggregateCustomSeparator          |    648.360 μs |    226.943 μs |    58.9363 μs |    647.200 μs |       74064 B |
| StringAggregateLargeGroup               |    606.325 μs |    320.719 μs |    49.6317 μs |    609.450 μs |       83136 B |
| StringAggregateSummaryMatrix            |  1,562.030 μs |    529.911 μs |   137.6162 μs |  1,598.150 μs |      213184 B |
| StringAggregateGroupCaseMatrix          |  2,829.380 μs |  2,231.319 μs |   579.4665 μs |  2,529.700 μs |      599128 B |
| StringAggregationSummaryMatrix          |  1,540.350 μs |    290.963 μs |    45.0269 μs |  1,555.800 μs |      213184 B |
| StringAggregationGroupCaseMatrix        |  4,211.920 μs |  2,507.918 μs |   651.2984 μs |  3,859.800 μs |      600416 B |
| StringAggregationVariants               |  4,487.220 μs |  1,898.604 μs |   493.0614 μs |  4,453.200 μs |      377448 B |
| ParseJsonExtract                        |     13.300 μs |     18.641 μs |     4.8410 μs |     14.600 μs |         800 B |
| JsonInsertCast                          |    520.520 μs |    311.214 μs |    80.8212 μs |    544.400 μs |       39576 B |
| JsonInsertCastReturnsNull               |    354.420 μs |    160.538 μs |    41.6912 μs |    351.900 μs |       39576 B |
| JsonScalarRead                          |    324.950 μs |    207.648 μs |    32.1338 μs |    330.300 μs |       38912 B |
| JsonPathRead                            |    290.200 μs |     96.853 μs |    14.9881 μs |    295.750 μs |       39752 B |
| JsonMissingPathRead                     |    532.220 μs |     62.634 μs |    16.2660 μs |    535.400 μs |       38808 B |
| JsonMissingPathReturnsNull              |    681.460 μs |    151.430 μs |    39.3259 μs |    688.800 μs |       38808 B |
| JsonQueryRootFragment                   |      6.110 μs |      1.205 μs |     0.3130 μs |      5.950 μs |             - |
| JsonModifyReplace                       |      6.350 μs |      8.342 μs |     1.2910 μs |      6.850 μs |             - |
| JsonTypedFieldMatrix                    |  6,924.390 μs |    618.913 μs |   160.7297 μs |  6,985.250 μs |      671392 B |
| JsonEachFromArray                       |      5.900 μs |      9.270 μs |     2.4073 μs |      7.100 μs |             - |
| JsonEachFromObject                      |      6.580 μs |      9.473 μs |     2.4601 μs |      7.300 μs |             - |
| JsonTreeStructure                       |      4.625 μs |     17.668 μs |     2.7342 μs |      5.600 μs |             - |
| OpenJsonArray                           |      4.530 μs |     10.971 μs |     2.8490 μs |      3.850 μs |             - |
| CreateTableWithFK                       |  1,840.460 μs |    435.048 μs |   112.9806 μs |  1,839.100 μs |      230640 B |
| CreateTableWithFKInsert                 |  1,574.060 μs |    463.934 μs |   120.4823 μs |  1,614.600 μs |      230752 B |
| InsertInTableWithFK                     |  1,637.275 μs |    483.521 μs |    74.8254 μs |  1,667.050 μs |      230752 B |
| DropTable                               |  1,141.710 μs |    415.878 μs |   108.0022 μs |  1,159.650 μs |      125544 B |
| TempTableCreateAndUse                   |  2,569.625 μs |  3,147.000 μs |   487.0018 μs |  2,377.400 μs |      295880 B |
| TempTableCrossConnectionIsolation       |  1,720.500 μs |    370.479 μs |    96.2123 μs |  1,748.300 μs |      196328 B |
| ResetVolatileData                       |    111.540 μs |    123.995 μs |    32.2012 μs |    122.200 μs |       20040 B |
| ResetAllVolatileData                    |    106.660 μs |    188.114 μs |    48.8525 μs |     92.900 μs |       20072 B |
| ConnectionReopenAfterClose              |     76.280 μs |    150.962 μs |    39.2044 μs |     59.100 μs |       19040 B |
| FluentSchemaBuild                       |      6.700 μs |     15.708 μs |     4.0792 μs |      5.000 μs |         216 B |
| FluentSeed100                           |     32.030 μs |     38.423 μs |     9.9783 μs |     28.550 μs |        8576 B |
| FluentSeed1000                          |     83.450 μs |     52.002 μs |     8.0474 μs |     82.350 μs |       80576 B |
| FluentScenarioCompose                   |     24.050 μs |     13.369 μs |     2.0688 μs |     24.450 μs |        1856 B |
| SchemaSnapshotExport                    |     47.000 μs |     59.083 μs |    15.3436 μs |     52.600 μs |        1960 B |
| SchemaSnapshotToJson                    |     36.660 μs |     73.329 μs |    19.0433 μs |     41.000 μs |       16688 B |
| SchemaSnapshotLoadJson                  |     25.080 μs |     35.409 μs |     9.1955 μs |     30.100 μs |         992 B |
| SchemaSnapshotApply                     |     37.775 μs |     87.727 μs |    13.5758 μs |     40.650 μs |        1960 B |
| SchemaSnapshotRoundTrip                 |     86.550 μs |    131.916 μs |    20.4141 μs |     88.050 μs |       20904 B |
| SchemaSnapshotCompare                   |     59.075 μs |    107.394 μs |    16.6193 μs |     53.450 μs |       24032 B |
| TemporalCurrentTimestamp                |    188.990 μs |    209.968 μs |    54.5279 μs |    188.950 μs |        9024 B |
| TemporalDateAdd                         |    543.925 μs |    202.156 μs |    31.2839 μs |    544.050 μs |       37832 B |
| TemporalNowWhere                        |    243.100 μs |    215.597 μs |    55.9900 μs |    253.700 μs |       15072 B |
| TemporalNowOrderBy                      |    547.450 μs |    197.144 μs |    30.5083 μs |    554.600 μs |       50792 B |
| TemporalFieldMatrix                     |  5,833.925 μs |  1,146.527 μs |   177.4263 μs |  5,869.300 μs |      631464 B |
| TemporalComparisonMatrix                |  5,316.875 μs |    925.159 μs |   143.1693 μs |  5,304.150 μs |      598024 B |
| TemporalArithmeticMatrix                |  4,474.500 μs |    984.033 μs |   255.5503 μs |  4,555.800 μs |      704256 B |
| TemporalDateTrunc                       |      3.300 μs |      9.557 μs |     2.4819 μs |      3.300 μs |             - |
| TemporalTimeZoneOffset                  |      5.350 μs |      8.131 μs |     1.2583 μs |      5.800 μs |             - |
| TemporalFromParts                       |      4.990 μs |      9.399 μs |     2.4409 μs |      6.250 μs |             - |
| TemporalEndOfMonth                      |      5.260 μs |     16.224 μs |     4.2134 μs |      6.100 μs |             - |
| TemporalDateDiffBig                     |      4.320 μs |     12.473 μs |     3.2391 μs |      5.900 μs |             - |
| SavepointCreate                         |     76.620 μs |    167.446 μs |    43.4853 μs |     96.700 μs |        2720 B |
| RollbackToSavepoint                     |  2,402.110 μs |    608.286 μs |   157.9698 μs |  2,365.250 μs |      231824 B |
| ReleaseSavepoint                        |     96.675 μs |     36.780 μs |     5.6917 μs |     97.300 μs |        4640 B |
| NestedSavepointFlow                     |  2,788.490 μs |    348.500 μs |    90.5043 μs |  2,729.750 μs |      264896 B |
| TransactionCommit                       |  2,370.220 μs |    457.317 μs |   118.7638 μs |  2,415.800 μs |      198792 B |
| TransactionRollback                     |  1,868.640 μs |    246.860 μs |    64.1089 μs |  1,836.100 μs |      198792 B |
| TransactionalUpdateDeleteCommit         |  2,835.460 μs |    706.584 μs |   183.4975 μs |  2,883.700 μs |      322808 B |
| ParameterTransactionCommit              |  4,922.960 μs |    932.829 μs |   242.2527 μs |  4,859.900 μs |      512240 B |
| ParameterTransactionRollback            |  3,035.920 μs |    605.958 μs |   157.3654 μs |  3,024.400 μs |      271672 B |
| TempTableRollback                       |  1,314.440 μs |    472.840 μs |   122.7951 μs |  1,266.900 μs |      167024 B |
