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
| Method                                  | Mean [μs]      | Error [μs]     | StdDev [μs]    | Median [μs]    | Allocated [B] |
|---------------------------------------- |---------------:|---------------:|---------------:|---------------:|--------------:|
| CteSimple                               |   2,817.250 μs |   2,465.656 μs |    381.5631 μs |   2,741.050 μs |        3504 B |
| SelectCteSimple                         |   2,337.675 μs |   1,045.940 μs |    161.8603 μs |   2,349.900 μs |        3504 B |
| WindowRowNumber                         |   1,487.725 μs |     681.560 μs |    105.4722 μs |   1,497.200 μs |        4408 B |
| WindowLag                               |   2,084.025 μs |   1,725.684 μs |    267.0515 μs |   2,119.200 μs |        4048 B |
| SelectExistsPredicate                   |   2,574.810 μs |   2,540.403 μs |    659.7346 μs |   2,608.650 μs |        4528 B |
| SelectNotExistsPredicate                |   3,487.760 μs |   2,394.567 μs |    621.8614 μs |   3,503.600 μs |        4384 B |
| SelectLeftJoinAntiJoin                  |   1,487.850 μs |     974.045 μs |    150.7345 μs |   1,480.150 μs |        4384 B |
| SelectCorrelatedCount                   |   2,326.350 μs |   2,014.402 μs |    311.7309 μs |   2,343.750 μs |        5288 B |
| SelectScalarCaseMatrix                  |   2,942.150 μs |   1,823.068 μs |    282.1218 μs |   2,847.600 μs |       30344 B |
| GroupByHaving                           |   2,885.660 μs |   1,618.100 μs |    420.2154 μs |   2,946.100 μs |        4080 B |
| SelectGroupByHaving                     |   1,481.260 μs |     811.869 μs |    210.8399 μs |   1,436.200 μs |        4080 B |
| UnionAllProjection                      |   2,038.225 μs |   1,410.788 μs |    218.3210 μs |   2,087.700 μs |        3816 B |
| SelectUnionAllProjection                |   2,236.850 μs |   1,219.762 μs |    316.7684 μs |   2,161.850 μs |        3816 B |
| UnionDistinctProjection                 |   1,441.400 μs |     439.924 μs |    114.2468 μs |   1,422.900 μs |        3936 B |
| SelectUnionDistinctProjection           |   1,902.400 μs |     419.193 μs |     64.8705 μs |   1,900.100 μs |        3936 B |
| DistinctProjection                      |   1,847.200 μs |   2,969.314 μs |    459.5046 μs |   1,668.100 μs |        3712 B |
| SelectDistinctProjection                |   1,299.275 μs |     457.048 μs |     70.7286 μs |   1,309.050 μs |        3712 B |
| MultiJoinAggregate                      |   2,360.600 μs |   1,189.056 μs |    308.7941 μs |   2,309.000 μs |        5704 B |
| SelectMultiJoinAggregate                |   1,890.320 μs |     777.488 μs |    201.9112 μs |   1,938.600 μs |        5704 B |
| SelectScalarSubquery                    |   2,483.780 μs |   1,202.862 μs |    312.3793 μs |   2,607.800 μs |        3024 B |
| SelectInSubquery                        |   1,514.575 μs |     979.967 μs |    151.6510 μs |   1,495.950 μs |        4536 B |
| SelectNotInSubquery                     |   2,178.500 μs |   2,145.391 μs |    332.0016 μs |   2,119.900 μs |        4392 B |
| SelectBetweenLikeOrderByMatrix          |   2,373.810 μs |   1,218.695 μs |    316.4912 μs |   2,389.950 μs |       10960 B |
| CrossApplyProjection                    |   1,562.350 μs |     273.733 μs |     42.3605 μs |   1,577.700 μs |        5136 B |
| SelectCrossApplyProjection              |   3,006.375 μs |   6,582.951 μs |  1,018.7190 μs |   2,659.300 μs |        5136 B |
| OuterApplyProjection                    |   3,689.310 μs |     949.557 μs |    246.5968 μs |   3,776.850 μs |        5096 B |
| SelectOuterApplyProjection              |   2,385.660 μs |     989.109 μs |    256.8684 μs |   2,472.800 μs |        5096 B |
| PagedNameProjection                     |   4,650.520 μs |  11,668.181 μs |  3,030.1896 μs |   4,120.700 μs |       11088 B |
| SelectPagedNameProjection               |   2,109.620 μs |     792.379 μs |    205.7782 μs |   2,151.700 μs |       11088 B |
| ParseSimpleSelect                       |      14.780 μs |      13.558 μs |      3.5209 μs |      15.700 μs |         360 B |
| ParseComplexJoin                        |      16.820 μs |      16.588 μs |      4.3078 μs |      14.600 μs |        2184 B |
| ParseInsertReturning                    |      30.360 μs |      20.639 μs |      5.3599 μs |      31.500 μs |        1040 B |
| ParseOnConflictDoUpdate                 |      20.840 μs |      36.117 μs |      9.3794 μs |      15.800 μs |        1616 B |
| ParseAutoDialectTopLimitFetch           |      12.020 μs |       6.011 μs |      1.5611 μs |      12.600 μs |         648 B |
| PivotCount                              |   1,796.050 μs |     361.743 μs |     55.9801 μs |   1,782.000 μs |        3048 B |
| SelectPivotCount                        |   1,807.800 μs |     932.476 μs |    242.1609 μs |   1,765.700 μs |        3048 B |
| ReturningInsert                         |  66,235.340 μs |  15,513.706 μs |  4,028.8601 μs |  66,669.000 μs |       11976 B |
| BatchReturningInsert                    |  69,292.025 μs |  10,995.289 μs |  1,701.5331 μs |  68,737.350 μs |       12464 B |
| ReturningUpdate                         |  74,417.100 μs |   9,023.647 μs |  2,343.4124 μs |  75,063.400 μs |       19192 B |
| MergeBasic                              |  74,718.875 μs |  11,463.428 μs |  1,773.9781 μs |  75,361.500 μs |       19224 B |
| RelationalComposite                     |  48,638.880 μs |  37,584.871 μs |  9,760.6716 μs |  44,084.800 μs |      104360 B |
| SelectRelationalComposite               |  33,605.100 μs |  10,230.578 μs |  2,656.8487 μs |  33,803.800 μs |      104360 B |
| SelectApplyProjection                   |   3,627.120 μs |   1,234.231 μs |    320.5258 μs |   3,703.200 μs |        9776 B |
| SelectWindowFunctions                   |   5,366.300 μs |     296.005 μs |     45.8071 μs |   5,372.650 μs |       12024 B |
| SelectScalarSubqueryCaseMatrix          |   2,028.725 μs |     838.929 μs |    129.8253 μs |   2,043.300 μs |       30344 B |
| SelectRangeAndPivot                     | 124,368.340 μs |  60,181.395 μs | 15,628.9173 μs | 126,512.500 μs |       60016 B |
| InListPredicate                         |   1,659.900 μs |   1,211.124 μs |    187.4228 μs |   1,688.300 μs |        4384 B |
| BetweenPredicate                        |   2,133.460 μs |   1,147.897 μs |    298.1053 μs |   2,224.200 μs |        4472 B |
| LikePredicate                           |   1,491.500 μs |     475.840 μs |    123.5742 μs |   1,438.400 μs |        4232 B |
| NotLikePredicate                        |   1,296.850 μs |     941.739 μs |    244.5665 μs |   1,333.150 μs |        4704 B |
| NotEqualPredicate                       |   1,796.980 μs |     704.279 μs |    182.8990 μs |   1,860.100 μs |        4696 B |
| EqualPredicate                          |   2,294.540 μs |     925.213 μs |    240.2748 μs |   2,342.500 μs |        4224 B |
| GreaterThanPredicate                    |   1,453.560 μs |     654.248 μs |    169.9062 μs |   1,504.000 μs |        4288 B |
| LessThanPredicate                       |   2,021.240 μs |     632.593 μs |    164.2823 μs |   2,011.900 μs |        4288 B |
| GreaterThanOrEqualPredicate             |   1,663.420 μs |     517.505 μs |    134.3944 μs |   1,717.300 μs |        4448 B |
| LessThanOrEqualPredicate                |   2,007.525 μs |     875.940 μs |    135.5527 μs |   2,010.650 μs |        4448 B |
| NotInSubqueryNull                       |   1,699.540 μs |     944.817 μs |    245.3660 μs |   1,668.100 μs |        3912 B |
| SelectInListPredicate                   |   2,003.375 μs |   1,174.575 μs |    181.7668 μs |   2,014.900 μs |        4384 B |
| SelectBetweenPredicate                  |   2,679.560 μs |   1,487.676 μs |    386.3448 μs |   2,662.000 μs |        4472 B |
| SelectLikePredicate                     |   1,929.825 μs |   1,077.742 μs |    166.7817 μs |   1,964.250 μs |        4232 B |
| SelectNotLikePredicate                  |   1,619.300 μs |   1,084.303 μs |    167.7970 μs |   1,616.850 μs |        4704 B |
| SelectNotEqualPredicate                 |   1,963.375 μs |     731.978 μs |    113.2744 μs |   1,992.600 μs |        4696 B |
| SelectEqualPredicate                    |   2,101.940 μs |     994.288 μs |    258.2135 μs |   2,070.600 μs |        4224 B |
| SelectGreaterThanPredicate              |   1,423.350 μs |     535.504 μs |     82.8698 μs |   1,452.750 μs |        4288 B |
| SelectLessThanPredicate                 |   1,856.380 μs |     707.948 μs |    183.8518 μs |   1,907.900 μs |        4288 B |
| SelectGreaterThanOrEqualPredicate       |   2,620.980 μs |   2,596.219 μs |    674.2298 μs |   2,536.800 μs |        4448 B |
| SelectLessThanOrEqualPredicate          |   1,566.200 μs |   1,028.582 μs |    267.1195 μs |   1,503.400 μs |        4448 B |
| SelectNotInSubqueryNull                 |   2,380.630 μs |   1,032.465 μs |    268.1278 μs |   2,312.150 μs |        3912 B |
| SelectBetweenLikeOrderBy                |   1,708.075 μs |     635.706 μs |     98.3762 μs |   1,737.700 μs |       10960 B |
| CteMaterializedHint                     |       4.860 μs |      12.533 μs |      3.2547 μs |       5.300 μs |             - |
| SelectCteMaterializedHint               |       7.200 μs |       3.895 μs |      0.6028 μs |       7.350 μs |             - |
| DistinctOnProjection                    |       8.620 μs |      10.298 μs |      2.6743 μs |       8.500 μs |             - |
| SelectDistinctOnProjection              |       5.510 μs |      11.685 μs |      3.0345 μs |       7.450 μs |             - |
| OrderByNameMatrix                       |   1,887.100 μs |     721.714 μs |    187.4267 μs |   1,892.200 μs |       14280 B |
| SelectOrderByName                       |   1,601.160 μs |     826.945 μs |    214.7551 μs |   1,524.000 μs |       14280 B |
| SelectOrderByNameMatrix                 |   1,558.340 μs |     765.358 μs |    198.7610 μs |   1,461.500 μs |       14280 B |
| OrderByOrdinalMatrix                    |   1,818.750 μs |   1,023.824 μs |    158.4380 μs |   1,890.600 μs |       18440 B |
| SelectOrderByOrdinal                    |   1,817.290 μs |     681.652 μs |    177.0227 μs |   1,823.750 μs |       18440 B |
| SelectOrderByOrdinalMatrix              |   1,709.540 μs |     741.574 μs |    192.5845 μs |   1,704.300 μs |       18440 B |
| OrderByNameDescendingMatrix             |   2,513.160 μs |   2,312.452 μs |    600.5365 μs |   2,211.100 μs |       14288 B |
| SelectOrderByNameDescending             |   1,711.030 μs |     564.501 μs |    146.5990 μs |   1,749.850 μs |       14288 B |
| SelectOrderByNameDescendingMatrix       |   1,838.750 μs |     319.518 μs |     49.4458 μs |   1,842.900 μs |       14288 B |
| NamePaginationMatrix                    |   2,259.920 μs |   1,299.154 μs |    337.3862 μs |   2,278.300 μs |       14536 B |
| SelectNamePaginationMatrix              |   1,492.525 μs |     510.029 μs |     78.9275 μs |   1,521.800 μs |       14536 B |
| GroupByNameInitialMatrix                |   1,923.710 μs |   1,112.273 μs |    288.8538 μs |   1,846.250 μs |       47648 B |
| SelectGroupByNameInitialMatrix          |   2,391.650 μs |     217.554 μs |     33.6667 μs |   2,404.500 μs |       47648 B |
| GroupByNameHavingMatrix                 |   1,461.520 μs |     642.516 μs |    166.8594 μs |   1,474.200 μs |       13688 B |
| SelectGroupByNameHaving                 |   1,877.070 μs |     569.869 μs |    147.9931 μs |   1,841.850 μs |       13688 B |
| SelectGroupByNameHavingMatrix           |   2,156.500 μs |     759.546 μs |    197.2518 μs |   2,095.100 μs |       13688 B |
| GroupByOrdinalMatrix                    |   1,369.190 μs |     667.509 μs |    173.3500 μs |   1,325.150 μs |       17624 B |
| SelectGroupByOrdinal                    |   2,066.525 μs |     995.476 μs |    154.0510 μs |   2,084.650 μs |       17624 B |
| SelectGroupByOrdinalMatrix              |   2,190.025 μs |   1,444.394 μs |    223.5216 μs |   2,230.300 μs |       17624 B |
| DistinctOrderByOrdinalMatrix            |   1,819.225 μs |     448.679 μs |     69.4336 μs |   1,840.300 μs |       17688 B |
| SelectDistinctOrderByOrdinal            |   1,971.460 μs |   1,002.936 μs |    260.4593 μs |   1,886.000 μs |       17688 B |
| SelectDistinctOrderByOrdinalMatrix      |   1,729.250 μs |   1,028.085 μs |    159.0973 μs |   1,746.800 μs |       17688 B |
| DistinctLikeOrderByOrdinalMatrix        |   1,888.575 μs |     980.418 μs |    151.7207 μs |   1,940.050 μs |       14336 B |
| SelectDistinctLikeOrderByOrdinal        |   2,766.530 μs |   1,069.286 μs |    277.6901 μs |   2,793.750 μs |       14336 B |
| SelectDistinctLikeOrderByOrdinalMatrix  |   2,075.200 μs |   1,390.141 μs |    215.1259 μs |   2,062.000 μs |       14336 B |
| JoinTypedExpressionMatrix               |   4,131.130 μs |     585.245 μs |    151.9862 μs |   4,167.350 μs |       44288 B |
| JoinNullAggregateMatrix                 |   2,509.450 μs |     743.282 μs |    115.0238 μs |   2,531.200 μs |       48776 B |
| JoinCastNullMatrix                      |   2,208.825 μs |     410.726 μs |     63.5603 μs |   2,201.150 μs |       54632 B |
| JoinCastTextComparisonMatrix            |   1,979.760 μs |     931.137 μs |    241.8133 μs |   1,878.700 μs |       55072 B |
| JoinHavingCastMatrix                    |   1,957.220 μs |     246.424 μs |     63.9956 μs |   1,966.100 μs |       21568 B |
| JoinLengthNumericMatrix                 |   2,510.600 μs |     745.398 μs |    115.3511 μs |   2,484.300 μs |       62040 B |
| JoinTextCaseLengthMatrix                |   2,165.490 μs |   1,144.877 μs |    297.3209 μs |   2,198.850 μs |       65320 B |
| JoinDistinctCaseMatrix                  |   2,574.230 μs |   1,345.935 μs |    349.5350 μs |   2,507.750 μs |       30784 B |
| JoinDistinctHavingMatrix                |   2,441.080 μs |     941.888 μs |    244.6052 μs |   2,338.900 μs |       22776 B |
| SelectJoinTypedExpressionMatrix         |   1,663.700 μs |     945.732 μs |    146.3531 μs |   1,613.300 μs |       44288 B |
| SelectJoinNullAggregateMatrix           |   2,094.800 μs |     933.123 μs |    144.4018 μs |   2,150.700 μs |       48776 B |
| SelectJoinCastNullMatrix                |   2,798.600 μs |   1,884.363 μs |    291.6073 μs |   2,842.700 μs |       54632 B |
| SelectJoinCastTextComparisonMatrix      |   2,137.190 μs |   1,245.326 μs |    323.4073 μs |   2,003.650 μs |       55072 B |
| SelectJoinHavingCastMatrix              |   1,720.150 μs |     549.621 μs |    142.7348 μs |   1,639.350 μs |       21568 B |
| SelectJoinLengthNumericMatrix           |   2,572.450 μs |     721.869 μs |    111.7100 μs |   2,590.500 μs |       62040 B |
| SelectJoinTextCaseLengthMatrix          |   2,799.840 μs |   1,032.202 μs |    268.0595 μs |   2,770.100 μs |       65320 B |
| SelectJoinDistinctCaseMatrix            |   2,411.360 μs |     992.932 μs |    257.8613 μs |   2,374.300 μs |       30784 B |
| SelectJoinDistinctHavingMatrix          |   1,748.800 μs |   1,105.260 μs |    171.0402 μs |   1,696.900 μs |       22776 B |
| SelectJoinTemporalMatrix                |   2,718.200 μs |   1,082.636 μs |    281.1572 μs |   2,643.800 μs |       34784 B |
| SelectJoinWindowMatrix                  |   1,665.975 μs |     487.090 μs |     75.3776 μs |   1,696.100 μs |       26712 B |
| SelectJoinWindowTemporalMatrix          |   2,654.140 μs |     501.953 μs |    130.3555 μs |   2,647.000 μs |       38400 B |
| SelectJoinWindowAggregateTemporalMatrix |   1,868.350 μs |     706.775 μs |    109.3743 μs |   1,898.600 μs |       46424 B |
| StringSplitProjection                   |       7.220 μs |      15.952 μs |      4.1427 μs |       6.600 μs |             - |
| SelectStringSplitFunction               |       7.440 μs |       5.490 μs |      1.4258 μs |       6.500 μs |             - |
| ForJsonPathProjection                   |       6.500 μs |      16.262 μs |      4.2232 μs |       8.300 μs |             - |
| SelectForJsonPath                       |       4.820 μs |      11.879 μs |      3.0850 μs |       3.100 μs |             - |
| JoinWindowTemporalMatrix                |   2,454.900 μs |     997.269 μs |    258.9877 μs |   2,437.300 μs |       38400 B |
| JoinTemporalMatrix                      |   2,470.650 μs |     776.669 μs |    201.6985 μs |   2,429.250 μs |       34784 B |
| JoinWindowMatrix                        |   2,076.625 μs |     488.333 μs |     75.5700 μs |   2,052.950 μs |       26712 B |
| JoinWindowAggregateTemporalMatrix       |   2,638.525 μs |   2,181.937 μs |    337.6571 μs |   2,615.450 μs |       46424 B |
| ApplyTemporalComposite                  |   5,954.350 μs |     645.783 μs |     99.9357 μs |   5,967.550 μs |       44352 B |
| SelectApplyTemporalComposite            |  10,967.390 μs |   8,021.211 μs |  2,083.0830 μs |  10,642.450 μs |       44352 B |
| ApplyWindowTemporalComposite            |   9,018.175 μs |   2,574.208 μs |    398.3615 μs |   8,916.500 μs |       74264 B |
| SelectApplyWindowTemporalComposite      |  10,105.240 μs |   1,971.086 μs |    511.8847 μs |  10,082.300 μs |       74264 B |
| PartitionPruningSelect                  |   2,376.625 μs |   1,749.073 μs |    270.6710 μs |   2,347.950 μs |        4024 B |
| SelectPartitionPruning                  |   2,579.650 μs |     504.692 μs |     78.1016 μs |   2,564.550 μs |        4024 B |
| WindowLead                              |   2,100.500 μs |     829.693 μs |    215.4687 μs |   2,105.900 μs |        4064 B |
| WindowRankDenseRank                     |     212.680 μs |     185.600 μs |     48.1997 μs |     219.000 μs |        8008 B |
| WindowFirstLastValue                    |     360.000 μs |     572.204 μs |     88.5492 μs |     333.000 μs |        3224 B |
| WindowNtile                             |     196.175 μs |     149.900 μs |     23.1972 μs |     194.100 μs |        2896 B |
| WindowPercentRankCumeDist               |     209.280 μs |     126.382 μs |     32.8211 μs |     222.800 μs |        3360 B |
| WindowNthValue                          |     181.100 μs |      92.400 μs |     14.2991 μs |     181.250 μs |        3280 B |
| SelectWindowRankDenseRank               |     173.625 μs |     197.860 μs |     30.6191 μs |     174.000 μs |        7960 B |
| SelectWindowFirstLastValue              |     249.125 μs |     152.686 μs |     23.6283 μs |     254.700 μs |        3224 B |
| SelectWindowNtile                       |     239.880 μs |      91.171 μs |     23.6769 μs |     249.000 μs |        2896 B |
| SelectWindowPercentRankCumeDist         |     177.340 μs |     176.755 μs |     45.9026 μs |     162.600 μs |        3360 B |
| SelectWindowNthValue                    |     221.770 μs |     208.652 μs |     54.1862 μs |     190.050 μs |        3000 B |
| InsertBatch10                           | 114,259.880 μs |  36,663.530 μs |  9,521.4024 μs | 110,331.000 μs |       38352 B |
| BatchInsert10                           |  72,541.150 μs |   5,606.223 μs |    867.5691 μs |  72,575.150 μs |       17888 B |
| BatchInsert100                          |  66,701.480 μs |  17,533.155 μs |  4,553.3048 μs |  67,923.700 μs |       50656 B |
| BatchMixedReadWrite                     |  68,915.200 μs |  13,118.226 μs |  3,406.7617 μs |  67,389.900 μs |       19216 B |
| BatchScalar                             |  70,844.380 μs |   9,468.535 μs |  2,458.9484 μs |  69,822.300 μs |       19504 B |
| BatchNonQuery                           |  72,126.620 μs |  10,337.566 μs |  2,684.6331 μs |  73,031.800 μs |       21608 B |
| BatchReaderMultiResult                  |  76,850.610 μs |  14,894.959 μs |  3,868.1737 μs |  75,458.150 μs |       18840 B |
| BatchTransactionControl                 |  66,691.820 μs |  16,461.919 μs |  4,275.1081 μs |  66,148.400 μs |       14368 B |
| ParseMultiStatementBatch                |      14.840 μs |      21.087 μs |      5.4761 μs |      15.100 μs |        2488 B |
| RowCountInBatch                         |  65,727.475 μs |     839.764 μs |    129.9544 μs |  65,752.600 μs |       16408 B |
| BatchRowCountInBatch                    |  72,672.375 μs |  35,006.180 μs |  5,417.2451 μs |  74,543.300 μs |       16408 B |
| RowCountAfterInsert                     |  63,466.270 μs |  13,748.647 μs |  3,570.4800 μs |  63,597.050 μs |       11400 B |
| RowCountAfterUpdate                     |  77,811.190 μs |  24,095.951 μs |  6,257.6420 μs |  77,004.650 μs |       16776 B |
| RowCountAfterSelect                     |   1,851.375 μs |   1,481.194 μs |    229.2164 μs |   1,839.550 μs |        3312 B |
| ConnectionOpen                          |   5,532.800 μs |   1,388.863 μs |    360.6834 μs |   5,664.000 μs |       29080 B |
| CreateSchema                            |  54,428.760 μs |  37,304.352 μs |  9,687.8219 μs |  53,227.700 μs |        6328 B |
| CreateTable                             |  57,287.030 μs |  11,560.578 μs |  3,002.2455 μs |  58,611.950 μs |        6328 B |
| InsertSingle                            |  53,987.775 μs |  20,175.358 μs |  3,122.1590 μs |  54,999.700 μs |       14520 B |
| InsertCustomStartId                     |  76,430.775 μs |  32,069.011 μs |  4,962.7149 μs |  78,135.200 μs |       21496 B |
| InsertDefaultColumns                    |  62,632.525 μs |  18,407.255 μs |  2,848.5431 μs |  63,713.100 μs |       28568 B |
| InsertNullableColumns                   |  55,365.350 μs |  43,850.339 μs |  6,785.8886 μs |  54,892.350 μs |       26472 B |
| InsertNotNullWithoutDefault             |  68,080.900 μs |  24,246.337 μs |  3,752.1476 μs |  68,287.300 μs |       27120 B |
| CheckConstraintsValidInsert             |  70,988.750 μs |  14,931.940 μs |  2,310.7343 μs |  71,676.550 μs |       26048 B |
| CheckConstraintsInvalidInsert           |  57,651.740 μs |  15,615.224 μs |  4,055.2242 μs |  57,863.700 μs |       36800 B |
| CheckConstraintsInvalidUpdate           |  69,413.180 μs |  15,616.668 μs |  4,055.5991 μs |  68,328.000 μs |       43160 B |
| InsertBatch100                          | 556,061.000 μs | 579,165.866 μs | 89,626.5586 μs | 544,295.200 μs |      275664 B |
| InsertBatch100Parallel                  | 149,282.020 μs |  16,350.343 μs |  4,246.1322 μs | 150,188.600 μs |     3644640 B |
| SelectByPk                              |   1,515.380 μs |     846.071 μs |    219.7219 μs |   1,435.100 μs |        3576 B |
| SelectJoin                              |   1,734.090 μs |     790.701 μs |    205.3425 μs |   1,760.650 μs |        3128 B |
| SelectJoinCount                         |   1,919.850 μs |     869.395 μs |    134.5399 μs |   1,910.200 μs |        3128 B |
| AllRowsCount                            |  12,207.940 μs |  11,044.401 μs |  2,868.1958 μs |  10,533.600 μs |        8120 B |
| SelectAllRowsCount                      |  14,762.700 μs |  11,574.825 μs |  1,791.2170 μs |  14,273.650 μs |        8608 B |
| AllRowsSnapshot                         |   9,506.025 μs |     342.948 μs |     53.0716 μs |   9,511.200 μs |        8480 B |
| SelectAllRowsSnapshot                   |  13,911.925 μs |   1,986.115 μs |    307.3535 μs |  13,958.400 μs |        8480 B |
| UpdateByPk                              |  92,121.710 μs |  53,251.657 μs | 13,829.2863 μs |  93,365.450 μs |       19192 B |
| UpdateDeleteRoundTrip                   |  72,877.380 μs |  23,181.911 μs |  6,020.2688 μs |  74,826.400 μs |       24104 B |
| ParameterUpdateDeleteRoundTrip          |  86,326.700 μs |  24,984.671 μs |  3,866.4054 μs |  84,761.050 μs |       24104 B |
| DeleteByPk                              |  69,339.320 μs |  21,059.612 μs |  5,469.1145 μs |  68,539.100 μs |       19600 B |
| ParameterProjection                     |  59,931.950 μs |  13,338.953 μs |  2,064.2177 μs |  60,256.400 μs |       30520 B |
| ParameterInsertSingle                   |  65,037.290 μs |  24,663.795 μs |  6,405.1093 μs |  66,891.050 μs |       23240 B |
| ParameterInsertRoundTrip                |  67,680.250 μs |  30,035.127 μs |  7,800.0270 μs |  70,538.850 μs |       87472 B |
| ParameterInsertNullRoundTrip            |  65,072.790 μs |  19,702.946 μs |  5,116.7925 μs |  65,687.250 μs |       41888 B |
| ParameterSelectByNameMatrix             |   1,490.360 μs |   1,067.918 μs |    277.3350 μs |   1,350.400 μs |        8888 B |
| ParameterSelectByIdMatrix               |   1,741.540 μs |   1,051.421 μs |    273.0506 μs |   1,610.400 μs |        8880 B |
| ParameterRoundTripMatrix                |  56,302.580 μs |  11,594.214 μs |  3,010.9807 μs |  57,717.800 μs |       41376 B |
| ParameterTypeMatrix                     |  64,248.940 μs |  23,844.446 μs |  6,192.3268 μs |  62,925.600 μs |       59840 B |
| ParameterDateCurrencyMatrix             |  50,525.800 μs |  11,770.145 μs |  1,821.4430 μs |  50,970.950 μs |       24008 B |
| SelectParameterByName                   |   2,119.760 μs |   1,017.706 μs |    264.2951 μs |   2,164.500 μs |        8888 B |
| SelectParameterById                     |   1,451.950 μs |     500.416 μs |     77.4399 μs |   1,431.550 μs |        8880 B |
| SelectParameterRoundTripMatrix          |  65,623.225 μs |  49,390.731 μs |  7,643.2703 μs |  68,680.900 μs |       41376 B |
| SelectParameterTypeMatrix               |  54,882.300 μs |  11,613.244 μs |  3,015.9227 μs |  56,785.800 μs |       59840 B |
| SelectParameterDateCurrencyMatrix       |  52,051.925 μs |  11,567.954 μs |  1,790.1537 μs |  52,171.100 μs |       24008 B |
| TypedFieldStorageMatrix                 |  95,327.940 μs |  22,947.513 μs |  5,959.3962 μs |  97,073.100 μs |      209416 B |
| TypedFieldFunctionMatrix                |  78,510.060 μs |  17,199.315 μs |  4,466.6075 μs |  77,662.000 μs |       88840 B |
| TypedFieldCalculationMatrix             |  68,591.650 μs |  21,865.440 μs |  3,383.7010 μs |  70,130.150 μs |       80328 B |
| TypedFieldAndFunctionBlend              |  95,615.680 μs |  16,901.946 μs |  4,389.3818 μs |  95,311.400 μs |       48088 B |
| TypedFieldCompoundPredicateMatrix       |  77,749.300 μs |  10,798.548 μs |  2,804.3485 μs |  79,013.400 μs |       20160 B |
| TypedFieldCastCalculationMatrix         |  76,235.150 μs |  36,731.234 μs |  9,538.9848 μs |  79,988.250 μs |       87984 B |
| CastCalculationMatrix                   |  83,484.880 μs |  44,305.280 μs | 11,505.9406 μs |  82,574.400 μs |       87984 B |
| TypedFieldNullComparisonMatrix          |  73,262.360 μs |   7,539.135 μs |  1,957.8893 μs |  74,067.100 μs |       72488 B |
| NullComparisonMatrix                    |  74,276.280 μs |  13,937.058 μs |  3,619.4097 μs |  73,484.300 μs |       72488 B |
| TypedFieldTextLengthMatrix              |  71,709.850 μs |  30,354.859 μs |  4,697.4480 μs |  73,348.350 μs |       76960 B |
| TextLengthMatrix                        |  72,101.540 μs |  19,883.542 μs |  5,163.6928 μs |  73,744.700 μs |       76960 B |
| TypedFieldTextCaseMatrix                |  83,164.860 μs |  12,748.666 μs |  3,310.7881 μs |  81,451.400 μs |       94240 B |
| TextCaseMatrix                          |  79,418.950 μs |  25,256.959 μs |  3,908.5424 μs |  79,822.250 μs |       94240 B |
| TypedFieldPredicateMatrix               |  74,900.030 μs |  14,439.564 μs |  3,749.9090 μs |  73,658.450 μs |       60776 B |
| StoredProcedureCall                     |       7.430 μs |      13.062 μs |      3.3922 μs |       7.950 μs |             - |
| SequenceNextValue                       |  52,514.140 μs |  20,345.217 μs |  5,283.5883 μs |  55,264.400 μs |       12408 B |
| SequenceNextValues                      |  58,018.125 μs |  27,546.797 μs |  4,262.8973 μs |  59,539.200 μs |       12408 B |
| SequenceCurrentValue                    |  70,657.260 μs |  14,015.644 μs |  3,639.8182 μs |  70,845.800 μs |       17848 B |
| SequenceInsertRoundTrip                 |     852.040 μs |     347.200 μs |     90.1668 μs |     842.400 μs |       21704 B |
| SequenceInsertExpression                |     754.475 μs |     162.921 μs |     25.2122 μs |     764.000 μs |       21768 B |
| SequenceSelectProjection                |  58,662.670 μs |  20,015.535 μs |  5,197.9708 μs |  61,238.250 μs |        9912 B |
| SequenceExpressionFilter                | 116,324.160 μs |  33,690.087 μs |  8,749.2086 μs | 112,811.800 μs |       22328 B |
| SequenceCaseWhereMatrix                 |  59,520.690 μs |   9,634.873 μs |  2,502.1459 μs |  59,587.950 μs |       16360 B |
| SequenceTemporalMatrix                  |  60,021.510 μs |  14,062.605 μs |  3,652.0140 μs |  59,590.750 μs |       15928 B |
| SequenceJoinAggregate                   |     400.575 μs |     155.234 μs |     24.0227 μs |     397.750 μs |       19312 B |
| ExecutionPlan                           |   1,393.600 μs |     785.349 μs |    203.9527 μs |   1,413.100 μs |        2824 B |
| ExecutionPlanSelect                     |   1,502.375 μs |     916.392 μs |    141.8126 μs |   1,525.100 μs |        2824 B |
| ExecutionPlanJoin                       |   1,762.120 μs |   1,648.980 μs |    428.2349 μs |   1,606.900 μs |        3120 B |
| ExecutionPlanDml                        |   5,439.060 μs |   1,961.111 μs |    509.2943 μs |   5,548.800 μs |        2856 B |
| DebugTraceSelect                        |   1,759.600 μs |     851.265 μs |    131.7342 μs |   1,774.450 μs |        3192 B |
| DebugTraceBatch                         |  26,046.725 μs |  15,874.174 μs |  2,456.5460 μs |  26,896.150 μs |       10112 B |
| DebugTraceJson                          |      51.420 μs |     127.912 μs |     33.2184 μs |      33.200 μs |         968 B |
| LastExecutionPlansHistory               |   2,522.240 μs |     426.419 μs |    110.7397 μs |   2,539.600 μs |        5408 B |
| ParseStringAggregateWithinGroup         |      14.575 μs |       2.658 μs |      0.4113 μs |      14.600 μs |        1144 B |
| Upsert                                  |  73,459.775 μs |  18,511.685 μs |  2,864.7038 μs |  73,609.750 μs |       19224 B |
| MergeInsertThenUpdate                   |       7.620 μs |      16.889 μs |      4.3860 μs |       6.500 μs |             - |
| UpsertInsertThenUpdate                  |  65,202.600 μs |  16,991.699 μs |  4,412.6902 μs |  65,496.900 μs |       21792 B |
| StringAggregate                         |   1,809.800 μs |   1,412.760 μs |    366.8894 μs |   1,590.700 μs |        3016 B |
| DateScalar                              |   1,326.000 μs |   1,157.070 μs |    179.0578 μs |   1,247.300 μs |        2664 B |
| ScalarTemporalMatrix                    |   7,636.025 μs |   1,462.479 μs |    226.3203 μs |   7,612.350 μs |       13944 B |
| MathFunctions                           |  11,844.200 μs |   1,317.546 μs |    342.1625 μs |  11,801.000 μs |       29528 B |
| MathLogBaseFunction                     |   1,471.025 μs |   1,509.302 μs |    233.5662 μs |   1,459.850 μs |        2752 B |
| MathLog2Function                        |   2,751.940 μs |   4,005.482 μs |  1,040.2110 μs |   2,279.300 μs |        2640 B |
| MathPiFunction                          |   1,643.600 μs |   1,718.697 μs |    265.9702 μs |   1,623.950 μs |        2704 B |
| MathRandFunction                        |   1,736.890 μs |   1,647.099 μs |    427.7464 μs |   1,568.750 μs |        2736 B |
| MathRemainderFunction                   |       7.040 μs |      17.336 μs |      4.5020 μs |       7.700 μs |             - |
| MathTruncFunction                       |       7.240 μs |       5.463 μs |      1.4188 μs |       7.000 μs |             - |
| MathCotFunction                         |   1,830.900 μs |   2,009.206 μs |    310.9268 μs |   1,810.800 μs |        2728 B |
| MySqlUtilityMathFunctions               |   6,309.120 μs |   1,531.807 μs |    397.8053 μs |   6,141.600 μs |       16584 B |
| GreatestLeastModFunctions               |       7.800 μs |      10.778 μs |      2.7991 μs |       8.400 μs |             - |
| Db2AliasMathFunctions                   |       7.000 μs |      16.318 μs |      2.5252 μs |       8.100 μs |             - |
| FirebirdAliasMathFunctions              |       5.860 μs |      11.370 μs |      2.9526 μs |       6.600 μs |             - |
| MathTranscendentalFunctions             |  10,782.380 μs |   3,804.280 μs |    987.9594 μs |  10,595.700 μs |       19632 B |
| SqlServerMetadataFunctions              |     310.640 μs |     206.270 μs |     53.5676 μs |     285.500 μs |       24656 B |
| ScopeIdentity                           |     602.625 μs |      89.587 μs |     13.8637 μs |     603.850 μs |       24232 B |
| SqlServerSystemFunctions                |     333.000 μs |     155.290 μs |     24.0312 μs |     334.350 μs |       24568 B |
| SqlServerSpecialFunctions               |     535.580 μs |     493.142 μs |    128.0675 μs |     547.500 μs |       24304 B |
| SqlServerContextFunctions               |     323.780 μs |     125.353 μs |     32.5538 μs |     333.000 μs |       24336 B |
| SqlServerTransactionStateFunctions      |     396.140 μs |     292.108 μs |     75.8596 μs |     346.700 μs |       24376 B |
| SqlServerSessionFunctions               |     308.870 μs |     289.365 μs |     75.1471 μs |     302.850 μs |       24496 B |
| StringBasicFunctions                    |     431.200 μs |     360.159 μs |     93.5321 μs |     376.100 μs |       24264 B |
| StringUtilityFunctions                  |     345.725 μs |     170.258 μs |     26.3476 μs |     354.500 μs |       24344 B |
| StringMetadataFunctions                 |     213.000 μs |     131.118 μs |     20.2906 μs |     209.000 μs |       24312 B |
| StringEscape                            |       6.900 μs |      10.864 μs |      2.8213 μs |       7.700 μs |             - |
| Translate                               |       8.200 μs |      38.388 μs |      5.9405 μs |       8.450 μs |             - |
| FormatMessage                           |       8.020 μs |      13.887 μs |      3.6065 μs |       7.500 μs |             - |
| IsJson                                  |       4.750 μs |       9.850 μs |      1.5242 μs |       5.100 μs |             - |
| Format                                  |       4.990 μs |       7.805 μs |      2.0268 μs |       5.650 μs |             - |
| ParseFamily                             |     201.560 μs |     152.739 μs |     39.6660 μs |     189.900 μs |       24208 B |
| Soundex                                 |     274.150 μs |     257.284 μs |     39.8150 μs |     290.100 μs |       24184 B |
| Compression                             |     178.975 μs |      82.220 μs |     12.7236 μs |     177.600 μs |       24224 B |
| ApproxCountDistinct                     |     216.625 μs |     142.732 μs |     22.0879 μs |     211.650 μs |       24384 B |
| PercentileAggregateFunctions            |       7.060 μs |      11.288 μs |      2.9314 μs |       7.600 μs |             - |
| SqlServerAggregateFunctions             |     265.050 μs |     411.641 μs |     63.7019 μs |     244.900 μs |       24512 B |
| StringAggregateOrdered                  |   1,655.420 μs |   1,111.889 μs |    288.7541 μs |   1,641.100 μs |        3040 B |
| StringAggregateDistinct                 |   1,961.675 μs |     945.450 μs |    146.3094 μs |   1,964.600 μs |        3104 B |
| StringAggregateCustomSeparator          |   2,132.375 μs |   1,716.018 μs |    265.5556 μs |   2,230.250 μs |        3040 B |
| StringAggregateLargeGroup               |   1,690.050 μs |     954.436 μs |    147.7001 μs |   1,722.500 μs |        3096 B |
| StringAggregateSummaryMatrix            |   6,414.740 μs |   1,999.412 μs |    519.2409 μs |   6,569.300 μs |       10992 B |
| StringAggregateGroupCaseMatrix          |   2,080.475 μs |   1,478.591 μs |    228.8136 μs |   2,057.900 μs |       25696 B |
| StringAggregationSummaryMatrix          |   5,412.780 μs |   1,133.091 μs |    294.2602 μs |   5,434.400 μs |       10992 B |
| StringAggregationGroupCaseMatrix        |   1,433.650 μs |     702.930 μs |    108.7791 μs |   1,462.850 μs |       25696 B |
| StringAggregationVariants               |   7,169.940 μs |   2,099.331 μs |    545.1897 μs |   7,198.400 μs |       15296 B |
| SequenceNextValue                       |  63,288.775 μs |  14,670.636 μs |  2,270.2972 μs |  63,571.500 μs |       12408 B |
| ParseJsonExtract                        |      15.960 μs |      22.873 μs |      5.9399 μs |      18.900 μs |         800 B |
| JsonInsertCast                          |   2,047.450 μs |   1,014.535 μs |    157.0004 μs |   1,999.800 μs |        2744 B |
| JsonInsertCastReturnsNull               |   1,801.750 μs |   1,668.147 μs |    258.1476 μs |   1,707.400 μs |        2744 B |
| JsonScalarRead                          |   1,712.025 μs |   1,127.845 μs |    174.5352 μs |   1,700.850 μs |        2752 B |
| JsonPathRead                            |   1,710.860 μs |   2,010.205 μs |    522.0437 μs |   1,612.500 μs |        2776 B |
| JsonMissingPathRead                     |   2,182.330 μs |   2,341.743 μs |    608.1433 μs |   1,831.750 μs |        2720 B |
| JsonMissingPathReturnsNull              |   1,998.825 μs |   1,498.388 μs |    231.8772 μs |   2,090.150 μs |        2720 B |
| JsonQueryRootFragment                   |       8.325 μs |       6.318 μs |      0.9777 μs |       8.100 μs |             - |
| JsonModifyReplace                       |       5.640 μs |      11.801 μs |      3.0648 μs |       7.100 μs |             - |
| JsonTypedFieldMatrix                    |  74,606.080 μs |  17,902.203 μs |  4,649.1454 μs |  74,783.100 μs |       85256 B |
| JsonEachFromArray                       |       6.560 μs |       3.364 μs |      0.8735 μs |       6.500 μs |             - |
| JsonEachFromObject                      |      11.800 μs |       9.479 μs |      2.4617 μs |      12.600 μs |             - |
| JsonTreeStructure                       |       5.700 μs |      10.162 μs |      2.6391 μs |       5.700 μs |             - |
| OpenJsonArray                           |       7.600 μs |      20.126 μs |      3.1145 μs |       8.250 μs |             - |
| CreateTableWithFK                       | 123,941.520 μs |  20,436.687 μs |  5,307.3426 μs | 124,870.900 μs |       13696 B |
| CreateTableWithFKInsert                 | 121,744.840 μs |  31,237.948 μs |  8,112.3958 μs | 124,256.400 μs |       13808 B |
| InsertInTableWithFK                     | 138,858.510 μs |  21,653.327 μs |  5,623.3002 μs | 139,921.350 μs |       13808 B |
| DropTable                               |  51,232.640 μs |   7,664.221 μs |  1,990.3738 μs |  51,143.200 μs |        6224 B |
| TempTableCreateAndUse                   |  26,788.540 μs |   2,341.639 μs |    608.1162 μs |  27,035.600 μs |       10128 B |
| TempTableCrossConnectionIsolation       |  13,536.180 μs |   1,183.504 μs |    307.3521 μs |  13,541.600 μs |       54344 B |
| ResetVolatileData                       |  11,703.175 μs |   6,362.740 μs |    984.6410 μs |  11,336.750 μs |       49760 B |
| ResetAllVolatileData                    |  11,261.000 μs |   3,314.447 μs |    512.9144 μs |  11,425.850 μs |       49760 B |
| ConnectionReopenAfterClose              |  10,612.600 μs |   3,788.046 μs |    983.7436 μs |  10,549.900 μs |       48752 B |
| FluentSchemaBuild                       |      11.020 μs |      14.110 μs |      3.6643 μs |       9.300 μs |         216 B |
| FluentSeed100                           |      26.900 μs |      44.352 μs |     11.5180 μs |      21.300 μs |        8040 B |
| FluentSeed1000                          |     100.950 μs |      66.775 μs |     10.3334 μs |     103.150 μs |       80040 B |
| FluentScenarioCompose                   |      21.220 μs |      35.945 μs |      9.3347 μs |      23.400 μs |        1320 B |
| SchemaSnapshotExport                    |      15.200 μs |      18.214 μs |      4.7302 μs |      13.600 μs |         192 B |
| SchemaSnapshotToJson                    |      37.020 μs |      78.954 μs |     20.5041 μs |      46.500 μs |         288 B |
| SchemaSnapshotLoadJson                  |      31.580 μs |      34.917 μs |      9.0679 μs |      35.500 μs |         408 B |
| SchemaSnapshotApply                     |      11.175 μs |      22.074 μs |      3.4160 μs |      11.050 μs |         192 B |
| SchemaSnapshotRoundTrip                 |      70.940 μs |     135.388 μs |     35.1600 μs |      77.300 μs |        1040 B |
| SchemaSnapshotCompare                   |      83.750 μs |     188.213 μs |     48.8784 μs |      55.250 μs |        4816 B |
| TemporalCurrentTimestamp                |   1,430.300 μs |   1,730.524 μs |    267.8005 μs |   1,425.700 μs |        2664 B |
| TemporalDateAdd                         |   1,839.620 μs |   1,985.992 μs |    515.7559 μs |   1,680.400 μs |        2664 B |
| TemporalNowWhere                        |   1,424.480 μs |     418.461 μs |    108.6730 μs |   1,451.900 μs |        2976 B |
| TemporalNowOrderBy                      |   1,529.775 μs |     448.556 μs |     69.4146 μs |   1,544.200 μs |        2976 B |
| TemporalFieldMatrix                     |  75,815.750 μs |  16,118.463 μs |  2,494.3499 μs |  76,123.650 μs |       73968 B |
| TemporalComparisonMatrix                |  84,363.170 μs |  25,974.453 μs |  6,745.4830 μs |  82,386.050 μs |       53976 B |
| TemporalArithmeticMatrix                |  75,763.750 μs |  12,573.852 μs |  1,945.8176 μs |  75,971.350 μs |       61744 B |
| TemporalDateTrunc                       |       7.480 μs |       9.620 μs |      2.4984 μs |       7.300 μs |             - |
| TemporalTimeZoneOffset                  |       6.030 μs |      15.090 μs |      3.9188 μs |       7.350 μs |             - |
| TemporalFromParts                       |       7.040 μs |      11.522 μs |      2.9922 μs |       7.300 μs |             - |
| TemporalEndOfMonth                      |       6.680 μs |       8.547 μs |      2.2197 μs |       7.100 μs |             - |
| TemporalDateDiffBig                     |       6.725 μs |       8.465 μs |      1.3099 μs |       7.250 μs |             - |
| SavepointCreate                         |   5,130.500 μs |   5,447.321 μs |  1,414.6520 μs |   4,611.800 μs |        1200 B |
| RollbackToSavepoint                     |  68,402.900 μs |  10,546.701 μs |  1,632.1136 μs |  68,125.400 μs |       15840 B |
| ReleaseSavepoint                        |   4,665.780 μs |   1,673.971 μs |    434.7250 μs |   4,728.800 μs |        1720 B |
| NestedSavepointFlow                     |  94,408.450 μs |  16,265.163 μs |  4,224.0112 μs |  92,974.750 μs |       17768 B |
| TransactionCommit                       |  70,893.700 μs |  15,788.911 μs |  4,100.3300 μs |  71,611.600 μs |       13912 B |
| TransactionRollback                     |  66,812.300 μs |   7,235.556 μs |  1,119.7103 μs |  66,852.750 μs |       13912 B |
| TransactionalUpdateDeleteCommit         |  76,858.880 μs |  35,442.603 μs |  9,204.3315 μs |  72,155.200 μs |       24512 B |
| ParameterTransactionCommit              |  77,944.800 μs |  12,339.287 μs |  1,909.5183 μs |  78,352.650 μs |       87368 B |
| ParameterTransactionRollback            |  83,089.480 μs |  44,451.503 μs | 11,543.9141 μs |  83,849.000 μs |       39976 B |
| TempTableRollback                       |   7,316.560 μs |   3,178.651 μs |    825.4856 μs |   7,196.700 μs |        9096 B |
