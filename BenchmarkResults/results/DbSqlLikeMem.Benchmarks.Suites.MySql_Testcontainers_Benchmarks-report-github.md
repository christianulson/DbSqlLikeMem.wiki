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
| Method                                  | Mean [μs]        | Error [μs]     | StdDev [μs]     | Median [μs]      | Allocated [B] |
|---------------------------------------- |-----------------:|---------------:|----------------:|-----------------:|--------------:|
| CteSimple                               |     3,157.310 μs |   2,336.283 μs |     606.7253 μs |     2,817.550 μs |        3520 B |
| SelectCteSimple                         |     1,838.620 μs |     922.196 μs |     239.4915 μs |     1,708.900 μs |        3520 B |
| WindowRowNumber                         |     2,286.210 μs |   1,161.032 μs |     301.5163 μs |     2,251.850 μs |        4752 B |
| WindowLag                               |     2,149.720 μs |     660.665 μs |     171.5725 μs |     2,197.100 μs |        4080 B |
| SelectExistsPredicate                   |     1,887.950 μs |     330.660 μs |      51.1701 μs |     1,885.500 μs |        4736 B |
| SelectNotExistsPredicate                |     1,849.650 μs |     708.548 μs |     109.6485 μs |     1,808.250 μs |        4592 B |
| SelectLeftJoinAntiJoin                  |     1,997.490 μs |     542.827 μs |     140.9706 μs |     2,061.550 μs |        4296 B |
| SelectCorrelatedCount                   |     2,295.775 μs |     688.787 μs |     106.5906 μs |     2,275.200 μs |        5200 B |
| SelectScalarCaseMatrix                  |     1,459.275 μs |     781.829 μs |     120.9889 μs |     1,423.300 μs |       30552 B |
| GroupByHaving                           |     2,465.240 μs |     866.239 μs |     224.9596 μs |     2,412.000 μs |        4112 B |
| SelectGroupByHaving                     |     1,891.740 μs |     715.696 μs |     185.8641 μs |     1,931.000 μs |        4112 B |
| UnionAllProjection                      |     2,569.300 μs |     559.161 μs |     145.2123 μs |     2,645.300 μs |        4104 B |
| SelectUnionAllProjection                |     3,127.580 μs |   1,547.753 μs |     401.9465 μs |     3,164.500 μs |        3808 B |
| UnionDistinctProjection                 |     2,135.760 μs |     735.405 μs |     190.9823 μs |     2,072.100 μs |        3928 B |
| SelectUnionDistinctProjection           |     2,939.960 μs |     801.682 μs |     208.1943 μs |     2,881.700 μs |        3928 B |
| DistinctProjection                      |     2,557.760 μs |     681.243 μs |     176.9166 μs |     2,463.400 μs |        4000 B |
| SelectDistinctProjection                |     2,137.030 μs |   1,300.808 μs |     337.8156 μs |     2,070.850 μs |        4000 B |
| MultiJoinAggregate                      |     2,380.440 μs |   1,366.559 μs |     354.8910 μs |     2,428.200 μs |        5992 B |
| SelectMultiJoinAggregate                |     1,975.325 μs |     922.501 μs |     142.7580 μs |     1,980.250 μs |        5696 B |
| SelectScalarSubquery                    |     2,532.400 μs |     834.864 μs |     216.8114 μs |     2,533.100 μs |        3312 B |
| SelectInSubquery                        |     2,641.775 μs |   1,985.764 μs |     307.2992 μs |     2,680.350 μs |        4744 B |
| SelectNotInSubquery                     |     1,827.120 μs |     731.450 μs |     189.9552 μs |     1,845.400 μs |        4600 B |
| SelectBetweenLikeOrderByMatrix          |     2,109.150 μs |   1,703.221 μs |     442.3211 μs |     2,166.550 μs |       11248 B |
| CrossApplyProjection                    |     1,934.250 μs |     420.629 μs |     109.2359 μs |     1,929.050 μs |        5096 B |
| SelectCrossApplyProjection              |     2,093.175 μs |     671.866 μs |     103.9720 μs |     2,125.150 μs |        5096 B |
| OuterApplyProjection                    |     1,445.675 μs |     350.891 μs |      54.3007 μs |     1,437.350 μs |        5264 B |
| SelectOuterApplyProjection              |     2,330.320 μs |   1,428.601 μs |     371.0030 μs |     2,253.300 μs |        5560 B |
| PagedNameProjection                     |     2,151.975 μs |     367.177 μs |      56.8210 μs |     2,170.550 μs |       11080 B |
| SelectPagedNameProjection               |     1,944.175 μs |   1,931.036 μs |     298.8300 μs |     1,842.400 μs |       11376 B |
| ParseSimpleSelect                       |        15.220 μs |      15.205 μs |       3.9487 μs |        15.000 μs |         360 B |
| ParseComplexJoin                        |        11.140 μs |      16.045 μs |       4.1669 μs |        10.500 μs |        2184 B |
| ParseInsertReturning                    |        14.100 μs |      22.673 μs |       5.8881 μs |        16.400 μs |        1040 B |
| ParseOnConflictDoUpdate                 |        17.480 μs |      17.814 μs |       4.6262 μs |        18.300 μs |        1616 B |
| ParseAutoDialectTopLimitFetch           |         9.620 μs |       8.051 μs |       2.0909 μs |         8.700 μs |         648 B |
| PivotCount                              |     2,243.000 μs |   1,171.894 μs |     304.3372 μs |     2,161.200 μs |        3336 B |
| SelectPivotCount                        |     5,720.600 μs |   1,885.901 μs |     291.8452 μs |     5,792.300 μs |        3336 B |
| ReturningInsert                         |   135,584.820 μs |  55,024.766 μs |  14,289.7571 μs |   133,744.100 μs |       14704 B |
| BatchReturningInsert                    |   121,573.460 μs |  34,757.328 μs |   9,026.3676 μs |   118,779.400 μs |       14704 B |
| ReturningUpdate                         |   165,284.280 μs |  54,776.217 μs |  14,225.2096 μs |   162,855.300 μs |       19144 B |
| MergeBasic                              |   194,646.540 μs |  83,511.120 μs |  21,687.5728 μs |   185,933.400 μs |       19472 B |
| RelationalComposite                     |    37,048.440 μs |   8,802.719 μs |   2,286.0382 μs |    36,615.000 μs |      106232 B |
| SelectRelationalComposite               |    38,690.625 μs |  14,215.788 μs |   2,199.9089 μs |    38,246.950 μs |      105640 B |
| SelectApplyProjection                   |     2,835.575 μs |     808.473 μs |     125.1121 μs |     2,836.150 μs |       10200 B |
| SelectWindowFunctions                   |     4,350.110 μs |   1,336.856 μs |     347.1774 μs |     4,350.050 μs |       12136 B |
| SelectScalarSubqueryCaseMatrix          |     2,326.650 μs |     849.966 μs |     131.5332 μs |     2,359.250 μs |       30256 B |
| SelectRangeAndPivot                     |   730,983.720 μs | 391,021.712 μs | 101,547.0972 μs |   728,860.700 μs |       63672 B |
| InListPredicate                         |     1,373.275 μs |     211.849 μs |      32.7839 μs |     1,375.550 μs |        4296 B |
| BetweenPredicate                        |     1,813.130 μs |     846.377 μs |     219.8013 μs |     1,663.750 μs |        4760 B |
| LikePredicate                           |     1,639.450 μs |   1,257.118 μs |     194.5404 μs |     1,560.400 μs |        4144 B |
| NotLikePredicate                        |     2,798.800 μs |   1,275.974 μs |     331.3664 μs |     2,804.500 μs |        4616 B |
| NotEqualPredicate                       |     2,571.980 μs |   1,372.293 μs |     356.3802 μs |     2,612.400 μs |        4904 B |
| EqualPredicate                          |     1,311.550 μs |     387.304 μs |      59.9357 μs |     1,320.750 μs |        4136 B |
| GreaterThanPredicate                    |     1,846.425 μs |   1,019.954 μs |     157.8390 μs |     1,878.850 μs |        4280 B |
| LessThanPredicate                       |     1,801.100 μs |     686.476 μs |     178.2757 μs |     1,855.800 μs |        4280 B |
| GreaterThanOrEqualPredicate             |     1,696.725 μs |   1,067.876 μs |     165.2550 μs |     1,701.950 μs |        4736 B |
| LessThanOrEqualPredicate                |     3,014.380 μs |   1,428.743 μs |     371.0399 μs |     2,851.200 μs |        4736 B |
| NotInSubqueryNull                       |     3,246.500 μs |     800.316 μs |     207.8394 μs |     3,250.000 μs |        4120 B |
| SelectInListPredicate                   |     3,228.150 μs |     941.280 μs |     145.6641 μs |     3,214.600 μs |        4592 B |
| SelectBetweenPredicate                  |     2,164.980 μs |     488.427 μs |     126.8429 μs |     2,158.000 μs |        4464 B |
| SelectLikePredicate                     |     1,467.925 μs |     298.211 μs |      46.1486 μs |     1,479.950 μs |        4144 B |
| SelectNotLikePredicate                  |     1,992.600 μs |   1,447.953 μs |     224.0724 μs |     2,090.150 μs |        4616 B |
| SelectNotEqualPredicate                 |     1,962.550 μs |     427.292 μs |      66.1239 μs |     1,947.650 μs |        4608 B |
| SelectEqualPredicate                    |     2,767.900 μs |   1,609.364 μs |     417.9466 μs |     2,763.200 μs |        4136 B |
| SelectGreaterThanPredicate              |     2,983.220 μs |   1,521.730 μs |     395.1884 μs |     2,885.300 μs |        4576 B |
| SelectLessThanPredicate                 |     2,409.200 μs |   1,254.734 μs |     325.8505 μs |     2,509.100 μs |        4280 B |
| SelectGreaterThanOrEqualPredicate       |     2,277.370 μs |     872.809 μs |     226.6658 μs |     2,198.250 μs |        4440 B |
| SelectLessThanOrEqualPredicate          |     1,629.925 μs |     396.369 μs |      61.3385 μs |     1,627.200 μs |        4440 B |
| SelectNotInSubqueryNull                 |     1,823.660 μs |     673.805 μs |     174.9851 μs |     1,853.400 μs |        4120 B |
| SelectBetweenLikeOrderBy                |     2,369.480 μs |   1,319.144 μs |     342.5776 μs |     2,339.200 μs |       10952 B |
| CteMaterializedHint                     |         5.520 μs |      10.920 μs |       2.8358 μs |         5.300 μs |             - |
| SelectCteMaterializedHint               |         5.980 μs |      13.954 μs |       3.6238 μs |         7.000 μs |             - |
| DistinctOnProjection                    |         9.780 μs |      10.398 μs |       2.7004 μs |         9.700 μs |             - |
| SelectDistinctOnProjection              |         7.040 μs |       4.421 μs |       1.1480 μs |         7.300 μs |             - |
| OrderByNameMatrix                       |     1,837.700 μs |   1,315.408 μs |     341.6072 μs |     1,719.300 μs |       14568 B |
| SelectOrderByName                       |     1,858.780 μs |     591.711 μs |     153.6654 μs |     1,812.200 μs |       14272 B |
| SelectOrderByNameMatrix                 |     1,914.930 μs |   1,265.074 μs |     328.5358 μs |     1,928.450 μs |       14568 B |
| OrderByOrdinalMatrix                    |     2,829.160 μs |     793.619 μs |     206.1003 μs |     2,770.100 μs |       18648 B |
| SelectOrderByOrdinal                    |     2,059.370 μs |     606.069 μs |     157.3941 μs |     2,099.550 μs |       18648 B |
| SelectOrderByOrdinalMatrix              |     1,713.200 μs |     276.516 μs |      71.8104 μs |     1,703.700 μs |       18352 B |
| OrderByNameDescendingMatrix             |     2,015.060 μs |     517.466 μs |     134.3843 μs |     1,995.100 μs |       14576 B |
| SelectOrderByNameDescending             |     2,073.860 μs |     667.376 μs |     173.3155 μs |     1,992.600 μs |       14280 B |
| SelectOrderByNameDescendingMatrix       |     2,317.700 μs |     741.642 μs |     192.6020 μs |     2,229.300 μs |       14576 B |
| NamePaginationMatrix                    |     1,918.720 μs |     711.273 μs |     184.7154 μs |     1,913.100 μs |       14864 B |
| SelectNamePaginationMatrix              |     2,683.525 μs |     650.375 μs |     100.6463 μs |     2,729.400 μs |       14568 B |
| GroupByNameInitialMatrix                |     3,389.375 μs |   3,490.751 μs |     540.1976 μs |     3,149.550 μs |       47432 B |
| SelectGroupByNameInitialMatrix          |     2,150.900 μs |     986.821 μs |     256.2744 μs |     2,282.000 μs |       47728 B |
| GroupByNameHavingMatrix                 |     2,244.800 μs |   1,892.105 μs |     292.8053 μs |     2,254.500 μs |       13976 B |
| SelectGroupByNameHaving                 |     1,845.425 μs |     356.126 μs |      55.1109 μs |     1,833.000 μs |       13976 B |
| SelectGroupByNameHavingMatrix           |     2,444.520 μs |   1,714.737 μs |     445.3118 μs |     2,310.100 μs |       13680 B |
| GroupByOrdinalMatrix                    |     2,999.850 μs |   2,830.607 μs |     438.0396 μs |     3,007.200 μs |       17960 B |
| SelectGroupByOrdinal                    |     1,654.100 μs |     662.721 μs |     102.5569 μs |     1,639.050 μs |       17664 B |
| SelectGroupByOrdinalMatrix              |     2,541.970 μs |   1,432.051 μs |     371.8990 μs |     2,405.150 μs |       17664 B |
| DistinctOrderByOrdinalMatrix            |     2,045.600 μs |   1,293.765 μs |     335.9867 μs |     1,951.400 μs |       17680 B |
| SelectDistinctOrderByOrdinal            |     1,615.125 μs |     446.166 μs |      69.0447 μs |     1,628.100 μs |       17976 B |
| SelectDistinctOrderByOrdinalMatrix      |     2,317.525 μs |     997.405 μs |     154.3495 μs |     2,274.950 μs |       17680 B |
| DistinctLikeOrderByOrdinalMatrix        |     2,214.030 μs |   1,350.029 μs |     350.5983 μs |     2,086.350 μs |       14376 B |
| SelectDistinctLikeOrderByOrdinal        |     3,773.440 μs |   2,359.722 μs |     612.8123 μs |     3,484.300 μs |       14672 B |
| SelectDistinctLikeOrderByOrdinalMatrix  |     1,721.160 μs |     667.738 μs |     173.4095 μs |     1,761.400 μs |       14672 B |
| JoinTypedExpressionMatrix               |     2,912.100 μs |     812.020 μs |     210.8791 μs |     2,874.600 μs |       44752 B |
| JoinNullAggregateMatrix                 |     3,118.820 μs |   1,243.969 μs |     323.0548 μs |     3,162.200 μs |       48808 B |
| JoinCastNullMatrix                      |     2,316.170 μs |     638.282 μs |     165.7599 μs |     2,246.950 μs |       55128 B |
| JoinCastTextComparisonMatrix            |     2,978.275 μs |   1,391.580 μs |     215.3485 μs |     2,998.600 μs |       55568 B |
| JoinHavingCastMatrix                    |     1,867.750 μs |   1,258.109 μs |     194.6938 μs |     1,899.400 μs |       22064 B |
| JoinLengthNumericMatrix                 |     2,243.780 μs |     306.283 μs |      79.5406 μs |     2,295.100 μs |       62240 B |
| JoinTextCaseLengthMatrix                |     2,052.720 μs |   1,129.676 μs |     293.3732 μs |     1,951.600 μs |       66056 B |
| JoinDistinctCaseMatrix                  |     1,945.040 μs |     890.359 μs |     231.2233 μs |     1,923.900 μs |       30696 B |
| JoinDistinctHavingMatrix                |     2,480.540 μs |   1,377.603 μs |     357.7591 μs |     2,321.900 μs |       22984 B |
| SelectJoinTypedExpressionMatrix         |     2,724.900 μs |   1,214.600 μs |     187.9608 μs |     2,793.850 μs |       44752 B |
| SelectJoinNullAggregateMatrix           |     3,577.900 μs |   2,209.719 μs |     573.8571 μs |     3,292.300 μs |       48808 B |
| SelectJoinCastNullMatrix                |     2,535.380 μs |   2,297.371 μs |     596.6199 μs |     2,505.800 μs |       55128 B |
| SelectJoinCastTextComparisonMatrix      |     2,378.130 μs |     699.144 μs |     181.5656 μs |     2,391.150 μs |       55272 B |
| SelectJoinHavingCastMatrix              |     2,063.070 μs |   1,189.458 μs |     308.8985 μs |     2,009.650 μs |       22064 B |
| SelectJoinLengthNumericMatrix           |     1,816.700 μs |     906.459 μs |     235.4046 μs |     1,861.200 μs |       62536 B |
| SelectJoinTextCaseLengthMatrix          |     2,131.890 μs |     991.135 μs |     257.3946 μs |     2,128.250 μs |       65760 B |
| SelectJoinDistinctCaseMatrix            |     2,462.750 μs |     781.793 μs |     203.0292 μs |     2,436.050 μs |       30992 B |
| SelectJoinDistinctHavingMatrix          |     2,881.390 μs |   1,564.026 μs |     406.1726 μs |     2,698.150 μs |       22688 B |
| SelectJoinTemporalMatrix                |     2,481.260 μs |   1,121.966 μs |     291.3709 μs |     2,559.100 μs |       35136 B |
| SelectJoinWindowMatrix                  |     2,732.820 μs |     928.797 μs |     241.2055 μs |     2,800.200 μs |       27360 B |
| SelectJoinWindowTemporalMatrix          |     2,564.260 μs |   1,467.590 μs |     381.1284 μs |     2,684.700 μs |       39048 B |
| SelectJoinWindowAggregateTemporalMatrix |     3,251.275 μs |   2,051.168 μs |     317.4205 μs |     3,300.350 μs |       47128 B |
| StringSplitProjection                   |         7.760 μs |      14.910 μs |       3.8721 μs |         8.500 μs |             - |
| SelectStringSplitFunction               |         8.875 μs |      26.666 μs |       4.1266 μs |        10.350 μs |             - |
| ForJsonPathProjection                   |         5.050 μs |      21.681 μs |       3.3551 μs |         4.200 μs |             - |
| SelectForJsonPath                       |         7.425 μs |      10.675 μs |       1.6520 μs |         7.550 μs |             - |
| JoinWindowTemporalMatrix                |     2,821.400 μs |     383.943 μs |      59.4157 μs |     2,809.650 μs |       38752 B |
| JoinTemporalMatrix                      |     2,424.075 μs |     657.922 μs |     101.8142 μs |     2,471.950 μs |       34840 B |
| JoinWindowMatrix                        |     2,733.440 μs |   1,047.573 μs |     272.0514 μs |     2,727.500 μs |       27360 B |
| JoinWindowAggregateTemporalMatrix       |     3,100.875 μs |   1,370.050 μs |     212.0167 μs |     3,125.650 μs |       46832 B |
| ApplyTemporalComposite                  |     5,993.550 μs |   2,118.850 μs |     327.8943 μs |     6,048.600 μs |       45424 B |
| SelectApplyTemporalComposite            |     6,704.070 μs |   1,888.232 μs |     490.3678 μs |     6,832.650 μs |       45424 B |
| ApplyWindowTemporalComposite            |    11,822.350 μs |   5,926.726 μs |   1,539.1518 μs |    11,838.550 μs |       75616 B |
| SelectApplyWindowTemporalComposite      |    10,841.125 μs |   1,368.345 μs |     211.7529 μs |    10,880.150 μs |       75184 B |
| PartitionPruningSelect                  |     1,606.350 μs |     948.726 μs |     146.8164 μs |     1,665.350 μs |        4312 B |
| SelectPartitionPruning                  |     1,444.320 μs |     463.434 μs |     120.3523 μs |     1,452.900 μs |        4016 B |
| WindowLead                              |     1,789.760 μs |     551.240 μs |     143.1553 μs |     1,813.900 μs |        4096 B |
| WindowRankDenseRank                     |       203.940 μs |     175.397 μs |      45.5501 μs |       204.800 μs |        7864 B |
| WindowFirstLastValue                    |       198.840 μs |     205.486 μs |      53.3640 μs |       193.600 μs |        4048 B |
| WindowNtile                             |       270.675 μs |     164.834 μs |      25.5082 μs |       277.350 μs |        3184 B |
| WindowPercentRankCumeDist               |       206.960 μs |     174.795 μs |      45.3936 μs |       199.100 μs |        3368 B |
| WindowNthValue                          |       243.100 μs |     136.020 μs |      21.0493 μs |       241.450 μs |        3288 B |
| SelectWindowRankDenseRank               |       199.760 μs |      88.293 μs |      22.9294 μs |       189.100 μs |        8416 B |
| SelectWindowFirstLastValue              |       240.540 μs |     201.366 μs |      52.2942 μs |       261.300 μs |        4048 B |
| SelectWindowNtile                       |       203.425 μs |      51.586 μs |       7.9831 μs |       205.900 μs |        2888 B |
| SelectWindowPercentRankCumeDist         |       447.300 μs |     613.671 μs |     159.3685 μs |       376.000 μs |        3368 B |
| SelectWindowNthValue                    |       299.380 μs |     203.837 μs |      52.9358 μs |       269.900 μs |        3288 B |
| InsertBatch10                           |   541,486.120 μs | 300,671.035 μs |  78,083.3130 μs |   535,486.100 μs |       38464 B |
| BatchInsert10                           |   197,625.880 μs | 119,158.541 μs |  30,945.0947 μs |   193,986.100 μs |       17776 B |
| BatchInsert100                          |   243,731.070 μs | 188,775.413 μs |  49,024.3753 μs |   239,555.950 μs |       50840 B |
| BatchMixedReadWrite                     |   166,542.220 μs | 133,585.745 μs |  34,691.7938 μs |   156,170.400 μs |       19168 B |
| BatchScalar                             |   172,801.820 μs |  41,121.055 μs |  10,679.0074 μs |   173,363.300 μs |       19376 B |
| BatchNonQuery                           |   237,209.760 μs | 313,881.470 μs |  81,514.0212 μs |   186,465.200 μs |       21848 B |
| BatchReaderMultiResult                  |   182,409.320 μs |  98,456.151 μs |  25,568.7499 μs |   187,499.100 μs |       18712 B |
| BatchTransactionControl                 |   160,968.100 μs |  36,746.243 μs |   9,542.8826 μs |   162,863.300 μs |       14336 B |
| ParseMultiStatementBatch                |        11.390 μs |      19.978 μs |       5.1883 μs |         8.050 μs |        2488 B |
| RowCountInBatch                         |   219,603.925 μs | 268,851.101 μs |  41,605.0055 μs |   234,288.000 μs |       16288 B |
| BatchRowCountInBatch                    |   195,668.220 μs | 182,293.402 μs |  47,341.0177 μs |   199,825.400 μs |       16288 B |
| RowCountAfterInsert                     |   166,838.000 μs |  72,075.606 μs |  18,717.8061 μs |   154,180.600 μs |       11672 B |
| RowCountAfterUpdate                     |   195,881.650 μs |  81,083.565 μs |  12,547.7715 μs |   199,278.400 μs |       16736 B |
| RowCountAfterSelect                     |     1,999.100 μs |     699.443 μs |     108.2396 μs |     1,979.300 μs |        3304 B |
| ConnectionOpen                          |    15,147.080 μs |   1,506.619 μs |     391.2641 μs |    15,129.200 μs |       50128 B |
| CreateSchema                            |   145,106.175 μs | 132,196.404 μs |  20,457.5398 μs |   151,529.400 μs |        6904 B |
| CreateTable                             |   146,019.100 μs |  71,124.966 μs |  18,470.9278 μs |   143,781.500 μs |        6904 B |
| InsertSingle                            |   158,140.540 μs |  80,062.004 μs |  20,791.8482 μs |   168,128.400 μs |       14704 B |
| InsertCustomStartId                     |   202,887.410 μs |  48,374.178 μs |  12,562.6205 μs |   205,056.450 μs |       21736 B |
| InsertDefaultColumns                    |   184,942.360 μs | 143,414.153 μs |  37,244.2003 μs |   201,302.200 μs |       28832 B |
| InsertNullableColumns                   |   132,467.780 μs |  40,219.415 μs |  10,444.8544 μs |   137,444.500 μs |       26736 B |
| InsertNotNullWithoutDefault             |   109,950.700 μs |  33,788.693 μs |   5,228.8376 μs |   111,877.900 μs |       27096 B |
| CheckConstraintsValidInsert             |   241,309.590 μs | 369,403.072 μs |  95,932.8050 μs |   233,746.550 μs |       26016 B |
| CheckConstraintsInvalidInsert           |   162,811.200 μs |  68,224.426 μs |  10,557.8055 μs |   159,567.350 μs |       36920 B |
| CheckConstraintsInvalidUpdate           |   187,528.060 μs | 167,862.745 μs |  43,593.4219 μs |   196,703.000 μs |       43056 B |
| InsertBatch100                          | 2,004,727.250 μs | 747,579.481 μs | 115,688.7521 μs | 2,014,861.600 μs |      274760 B |
| InsertBatch100Parallel                  |   437,433.440 μs | 182,395.318 μs |  47,367.4851 μs |   432,601.800 μs |     6155784 B |
| SelectByPk                              |     2,260.690 μs |     796.191 μs |     206.7682 μs |     2,349.750 μs |        3568 B |
| SelectJoin                              |     2,583.360 μs |     798.016 μs |     207.2422 μs |     2,525.700 μs |        3416 B |
| SelectJoinCount                         |     1,720.300 μs |     759.299 μs |     117.5023 μs |     1,724.050 μs |        3120 B |
| AllRowsCount                            |    53,049.100 μs |  20,643.686 μs |   3,194.6332 μs |    51,835.650 μs |        8096 B |
| SelectAllRowsCount                      |    45,958.100 μs |  30,459.349 μs |   7,910.1963 μs |    50,266.700 μs |        8984 B |
| AllRowsSnapshot                         |    71,088.640 μs |  78,429.625 μs |  20,367.9245 μs |    74,507.700 μs |        8968 B |
| SelectAllRowsSnapshot                   |    50,071.600 μs |  71,241.216 μs |  18,501.1175 μs |    42,834.600 μs |        8672 B |
| UpdateByPk                              |   307,588.875 μs | 143,250.483 μs |  22,168.1707 μs |   312,694.800 μs |       19440 B |
| UpdateDeleteRoundTrip                   |   311,906.780 μs |  37,768.677 μs |   9,808.4055 μs |   309,040.400 μs |       24256 B |
| ParameterUpdateDeleteRoundTrip          |   275,853.300 μs | 116,707.479 μs |  18,060.6115 μs |   271,673.350 μs |       24256 B |
| DeleteByPk                              |   269,361.620 μs | 201,904.583 μs |  52,433.9792 μs |   254,815.900 μs |       19552 B |
| ParameterProjection                     |   161,794.500 μs |  58,564.881 μs |   9,062.9801 μs |   161,608.450 μs |       30488 B |
| ParameterInsertSingle                   |   188,599.100 μs |  64,233.711 μs |   9,940.2378 μs |   191,569.450 μs |       23504 B |
| ParameterInsertRoundTrip                |   259,574.030 μs | 212,993.562 μs |  55,313.7518 μs |   241,635.450 μs |       87184 B |
| ParameterInsertNullRoundTrip            |   224,848.300 μs | 115,700.012 μs |  30,046.9256 μs |   215,428.200 μs |       42112 B |
| ParameterSelectByNameMatrix             |     2,420.300 μs |     953.848 μs |     147.6091 μs |     2,407.600 μs |        9176 B |
| ParameterSelectByIdMatrix               |     2,047.050 μs |     295.084 μs |      45.6646 μs |     2,063.350 μs |        8872 B |
| ParameterRoundTripMatrix                |   235,632.850 μs | 126,375.786 μs |  32,819.3903 μs |   230,192.350 μs |       41600 B |
| ParameterTypeMatrix                     |   199,137.780 μs | 127,898.044 μs |  33,214.7161 μs |   186,783.700 μs |       60056 B |
| ParameterDateCurrencyMatrix             |   201,431.975 μs | 175,621.721 μs |  27,177.6556 μs |   202,313.700 μs |       23984 B |
| SelectParameterByName                   |     3,074.540 μs |   1,274.902 μs |     331.0880 μs |     3,027.000 μs |        9176 B |
| SelectParameterById                     |     1,520.440 μs |     815.233 μs |     211.7134 μs |     1,414.000 μs |        8872 B |
| SelectParameterRoundTripMatrix          |   192,678.350 μs |  62,757.846 μs |   9,711.8461 μs |   191,900.200 μs |       41304 B |
| SelectParameterTypeMatrix               |   235,111.720 μs | 313,616.913 μs |  81,445.3164 μs |   193,208.300 μs |       59760 B |
| SelectParameterDateCurrencyMatrix       |   182,221.825 μs |  32,620.595 μs |   5,048.0732 μs |   180,757.650 μs |       24280 B |
| TypedFieldStorageMatrix                 |   344,408.480 μs | 173,746.147 μs |  45,121.3228 μs |   365,946.100 μs |      209368 B |
| TypedFieldFunctionMatrix                |   296,705.320 μs |  52,700.760 μs |  13,686.2201 μs |   301,658.700 μs |       89120 B |
| TypedFieldCalculationMatrix             |   360,344.240 μs | 289,075.057 μs |  75,071.8746 μs |   319,600.700 μs |       80448 B |
| TypedFieldAndFunctionBlend              |   342,544.780 μs | 168,976.513 μs |  43,882.6639 μs |   326,015.800 μs |       48160 B |
| TypedFieldCompoundPredicateMatrix       |   280,554.020 μs | 148,884.477 μs |  38,664.8259 μs |   292,918.100 μs |       20408 B |
| TypedFieldCastCalculationMatrix         |   250,389.540 μs | 195,945.034 μs |  50,886.3033 μs |   225,523.100 μs |       88152 B |
| CastCalculationMatrix                   |   234,704.620 μs | 212,449.745 μs |  55,172.5243 μs |   220,454.500 μs |       88152 B |
| TypedFieldNullComparisonMatrix          |   237,067.950 μs |  15,734.083 μs |   2,434.8668 μs |   237,887.800 μs |       72568 B |
| NullComparisonMatrix                    |   240,720.125 μs | 361,537.635 μs |  55,948.3492 μs |   225,747.750 μs |       72568 B |
| TypedFieldTextLengthMatrix              |   242,712.760 μs | 125,782.828 μs |  32,665.4011 μs |   243,905.500 μs |       77336 B |
| TextLengthMatrix                        |   214,926.920 μs |  82,236.297 μs |  21,356.5051 μs |   203,385.300 μs |       77336 B |
| TypedFieldTextCaseMatrix                |   277,350.625 μs | 517,084.775 μs |  80,019.4411 μs |   254,102.300 μs |       94616 B |
| TextCaseMatrix                          |   233,079.340 μs | 185,682.746 μs |  48,221.2195 μs |   249,441.900 μs |       94616 B |
| TypedFieldPredicateMatrix               |   251,650.630 μs | 329,232.875 μs |  85,500.7323 μs |   214,295.250 μs |       61152 B |
| StoredProcedureCall                     |         6.425 μs |      21.648 μs |       3.3500 μs |         7.200 μs |             - |
| ExecutionPlan                           |     1,314.360 μs |     300.751 μs |      78.1041 μs |     1,291.500 μs |        2816 B |
| ExecutionPlanSelect                     |     1,870.600 μs |     862.284 μs |     223.9324 μs |     1,851.600 μs |        3112 B |
| ExecutionPlanJoin                       |     1,893.840 μs |     929.755 μs |     241.4545 μs |     1,818.000 μs |        3408 B |
| ExecutionPlanDml                        |    14,812.600 μs |   3,467.939 μs |     536.6674 μs |    14,954.350 μs |        3144 B |
| DebugTraceSelect                        |     1,596.400 μs |     440.839 μs |      68.2204 μs |     1,600.250 μs |        3480 B |
| DebugTraceBatch                         |    62,795.250 μs |  27,467.946 μs |   4,250.6951 μs |    61,635.700 μs |       10376 B |
| DebugTraceJson                          |        62.050 μs |      37.125 μs |       5.7451 μs |        64.150 μs |         960 B |
| LastExecutionPlansHistory               |     4,253.240 μs |     947.845 μs |     246.1524 μs |     4,095.400 μs |        5608 B |
| ParseStringAggregateWithinGroup         |        11.660 μs |      36.623 μs |       9.5109 μs |         7.400 μs |        1144 B |
| Upsert                                  |   156,599.200 μs |  34,946.706 μs |   5,408.0415 μs |   158,472.500 μs |       19176 B |
| MergeInsertThenUpdate                   |         6.600 μs |      10.478 μs |       2.7212 μs |         7.600 μs |             - |
| UpsertInsertThenUpdate                  |   130,901.600 μs |  52,783.560 μs |   8,168.3144 μs |   131,233.600 μs |       21744 B |
| StringAggregate                         |     2,448.220 μs |     988.979 μs |     256.8347 μs |     2,359.100 μs |        3304 B |
| DateScalar                              |     2,043.925 μs |   1,826.633 μs |     282.6735 μs |     2,094.950 μs |        2656 B |
| ScalarTemporalMatrix                    |     8,104.480 μs |   1,587.723 μs |     412.3267 μs |     7,966.300 μs |       15008 B |
| MathFunctions                           |    22,639.910 μs |  11,824.694 μs |   3,070.8354 μs |    23,309.850 μs |       29728 B |
| MathLogBaseFunction                     |     1,449.725 μs |     931.496 μs |     144.1501 μs |     1,471.500 μs |        2744 B |
| MathLog2Function                        |     1,555.125 μs |   1,866.540 μs |     288.8492 μs |     1,479.000 μs |        2632 B |
| MathPiFunction                          |     1,813.875 μs |     976.400 μs |     151.0990 μs |     1,825.150 μs |        2696 B |
| MathRandFunction                        |     1,876.300 μs |   1,755.066 μs |     271.5984 μs |     1,890.800 μs |        2728 B |
| MathRemainderFunction                   |         5.800 μs |      12.596 μs |       3.2711 μs |         6.500 μs |             - |
| MathTruncFunction                       |         7.950 μs |       4.921 μs |       0.7616 μs |         8.200 μs |             - |
| MathCotFunction                         |     1,389.325 μs |   1,215.785 μs |     188.1440 μs |     1,336.150 μs |        2720 B |
| MySqlUtilityMathFunctions               |    10,591.680 μs |   2,637.092 μs |     684.8444 μs |    10,389.400 μs |       16528 B |
| GreatestLeastModFunctions               |         4.400 μs |       7.629 μs |       1.9812 μs |         5.200 μs |             - |
| Db2AliasMathFunctions                   |         7.050 μs |       3.274 μs |       0.5066 μs |         7.150 μs |             - |
| FirebirdAliasMathFunctions              |         5.225 μs |      15.241 μs |       2.3585 μs |         5.950 μs |             - |
| MathTranscendentalFunctions             |    11,278.920 μs |   5,565.648 μs |   1,445.3812 μs |    11,507.300 μs |       19568 B |
| SqlServerMetadataFunctions              |       237.650 μs |      69.822 μs |      10.8051 μs |       240.250 μs |       24616 B |
| ScopeIdentity                           |       483.150 μs |     402.622 μs |      62.3063 μs |       479.950 μs |       24208 B |
| SqlServerSystemFunctions                |       298.275 μs |     308.990 μs |      47.8166 μs |       293.950 μs |       24536 B |
| SqlServerSpecialFunctions               |       559.580 μs |     224.651 μs |      58.3411 μs |       563.400 μs |       24280 B |
| SqlServerContextFunctions               |       240.500 μs |     175.566 μs |      27.1690 μs |       239.550 μs |       24312 B |
| SqlServerTransactionStateFunctions      |       248.775 μs |     164.108 μs |      25.3958 μs |       251.700 μs |       24352 B |
| SqlServerSessionFunctions               |       264.340 μs |     248.170 μs |      64.4490 μs |       259.500 μs |       24472 B |
| StringBasicFunctions                    |       545.025 μs |     120.087 μs |      18.5836 μs |       545.150 μs |       24224 B |
| StringUtilityFunctions                  |       318.425 μs |     121.555 μs |      18.8107 μs |       322.950 μs |       24320 B |
| StringMetadataFunctions                 |       194.425 μs |      96.569 μs |      14.9442 μs |       196.050 μs |       24272 B |
| StringEscape                            |         6.550 μs |       3.749 μs |       0.5802 μs |         6.550 μs |             - |
| Translate                               |         5.340 μs |       9.045 μs |       2.3490 μs |         6.200 μs |             - |
| FormatMessage                           |         8.075 μs |       2.000 μs |       0.3096 μs |         8.000 μs |             - |
| IsJson                                  |         3.960 μs |       9.107 μs |       2.3650 μs |         5.200 μs |             - |
| Format                                  |         4.140 μs |      11.065 μs |       2.8737 μs |         3.500 μs |             - |
| ParseFamily                             |       232.560 μs |     235.721 μs |      61.2161 μs |       200.200 μs |       24192 B |
| Soundex                                 |       231.580 μs |     100.352 μs |      26.0610 μs |       219.300 μs |       24144 B |
| Compression                             |       172.575 μs |      66.921 μs |      10.3561 μs |       170.500 μs |       24184 B |
| ApproxCountDistinct                     |       409.460 μs |     531.007 μs |     137.9009 μs |       357.800 μs |       24368 B |
| PercentileAggregateFunctions            |         7.100 μs |       5.458 μs |       0.8446 μs |         7.250 μs |             - |
| SqlServerAggregateFunctions             |       325.430 μs |     484.826 μs |     125.9077 μs |       329.550 μs |       24496 B |
| StringAggregateOrdered                  |     5,517.290 μs |   5,050.095 μs |   1,311.4936 μs |     5,727.550 μs |        3032 B |
| StringAggregateDistinct                 |     5,270.460 μs |   2,752.740 μs |     714.8779 μs |     5,110.700 μs |        3392 B |
| StringAggregateCustomSeparator          |     2,298.400 μs |   1,291.999 μs |     335.5279 μs |     2,253.100 μs |        3032 B |
| StringAggregateLargeGroup               |     3,242.440 μs |   1,347.328 μs |     349.8968 μs |     3,117.300 μs |        3088 B |
| StringAggregateSummaryMatrix            |     9,674.860 μs |   3,121.423 μs |     810.6237 μs |     9,288.400 μs |       10880 B |
| StringAggregateGroupCaseMatrix          |     1,905.825 μs |     569.305 μs |      88.1006 μs |     1,878.950 μs |       25984 B |
| StringAggregationSummaryMatrix          |    13,046.460 μs |   8,691.517 μs |   2,257.1593 μs |    13,089.500 μs |       10880 B |
| StringAggregationGroupCaseMatrix        |     1,714.600 μs |     992.244 μs |     257.6826 μs |     1,617.500 μs |       25984 B |
| StringAggregationVariants               |    10,053.760 μs |   5,799.042 μs |   1,505.9929 μs |    10,265.900 μs |       15848 B |
| ParseJsonExtract                        |         9.580 μs |      26.655 μs |       6.9222 μs |         7.700 μs |         800 B |
| JsonInsertCast                          |     1,900.675 μs |   1,352.848 μs |     209.3547 μs |     1,908.000 μs |        3032 B |
| JsonInsertCastReturnsNull               |     1,568.900 μs |     767.889 μs |     118.8316 μs |     1,613.550 μs |        3032 B |
| JsonScalarRead                          |     1,335.200 μs |   1,442.429 μs |     223.2175 μs |     1,340.850 μs |        3040 B |
| JsonPathRead                            |     1,975.050 μs |   1,108.117 μs |     171.4824 μs |     2,013.200 μs |        2768 B |
| JsonMissingPathRead                     |     1,805.325 μs |   1,182.027 μs |     182.9200 μs |     1,748.600 μs |        3008 B |
| JsonMissingPathReturnsNull              |     1,511.100 μs |     508.051 μs |      78.6215 μs |     1,498.150 μs |        2712 B |
| JsonQueryRootFragment                   |         6.460 μs |      10.399 μs |       2.7006 μs |         6.400 μs |             - |
| JsonModifyReplace                       |         4.090 μs |      12.946 μs |       3.3620 μs |         2.050 μs |             - |
| JsonTypedFieldMatrix                    |   162,020.000 μs |  45,295.930 μs |  11,763.2092 μs |   157,530.900 μs |       85448 B |
| JsonEachFromArray                       |         6.780 μs |      11.290 μs |       2.9321 μs |         5.700 μs |             - |
| JsonEachFromObject                      |         6.400 μs |      10.184 μs |       2.6448 μs |         8.200 μs |             - |
| JsonTreeStructure                       |         5.500 μs |      12.002 μs |       3.1169 μs |         6.200 μs |             - |
| OpenJsonArray                           |         1.775 μs |       3.670 μs |       0.5679 μs |         1.550 μs |             - |
| CreateTableWithFK                       |   291,961.240 μs |  54,909.330 μs |  14,259.7787 μs |   282,043.600 μs |       14256 B |
| CreateTableWithFKInsert                 |   240,621.240 μs |  53,234.389 μs |  13,824.8019 μs |   244,897.600 μs |       14664 B |
| InsertInTableWithFK                     |   245,577.325 μs |  38,254.279 μs |   5,919.8920 μs |   246,106.800 μs |       48360 B |
| DropTable                               |   106,593.340 μs |  20,936.008 μs |   5,437.0149 μs |   110,074.400 μs |        6208 B |
| TempTableCreateAndUse                   |    17,828.300 μs |   2,324.617 μs |     359.7370 μs |    17,842.350 μs |       10096 B |
| TempTableCrossConnectionIsolation       |    21,298.900 μs |   4,949.004 μs |   1,285.2405 μs |    21,506.600 μs |       76768 B |
| ResetVolatileData                       |    31,604.060 μs |   2,205.032 μs |     572.6398 μs |    31,472.000 μs |       91232 B |
| ResetAllVolatileData                    |    25,991.560 μs |  12,769.561 μs |   3,316.2144 μs |    23,972.900 μs |       91232 B |
| ConnectionReopenAfterClose              |    33,433.300 μs |   3,729.172 μs |     577.0935 μs |    33,594.250 μs |       90224 B |
| FluentSchemaBuild                       |         3.500 μs |      27.007 μs |       4.1793 μs |         1.700 μs |         216 B |
| FluentSeed100                           |        29.825 μs |      20.424 μs |       3.1606 μs |        29.900 μs |        8040 B |
| FluentSeed1000                          |       126.475 μs |      41.646 μs |       6.4448 μs |       123.550 μs |       80040 B |
| FluentScenarioCompose                   |        24.360 μs |      23.921 μs |       6.2123 μs |        27.400 μs |        1320 B |
| SchemaSnapshotExport                    |        15.780 μs |      19.556 μs |       5.0786 μs |        18.000 μs |         192 B |
| SchemaSnapshotToJson                    |        36.480 μs |      45.538 μs |      11.8261 μs |        41.600 μs |         280 B |
| SchemaSnapshotLoadJson                  |        27.400 μs |      68.620 μs |      10.6190 μs |        32.150 μs |         368 B |
| SchemaSnapshotApply                     |        21.520 μs |      53.699 μs |      13.9455 μs |        13.300 μs |         192 B |
| SchemaSnapshotRoundTrip                 |        75.750 μs |      80.341 μs |      12.4329 μs |        74.850 μs |        1040 B |
| SchemaSnapshotCompare                   |        43.475 μs |      32.913 μs |       5.0934 μs |        41.350 μs |        4816 B |
| TemporalCurrentTimestamp                |     2,676.030 μs |     664.250 μs |     172.5035 μs |     2,660.550 μs |        2952 B |
| TemporalDateAdd                         |     1,509.325 μs |   1,309.315 μs |     202.6180 μs |     1,451.200 μs |        2952 B |
| TemporalNowWhere                        |     2,538.580 μs |     698.369 μs |     181.3641 μs |     2,604.800 μs |        3184 B |
| TemporalNowOrderBy                      |     1,735.875 μs |     398.959 μs |      61.7394 μs |     1,720.750 μs |        2968 B |
| TemporalFieldMatrix                     |   167,272.920 μs |  48,171.250 μs |  12,509.9206 μs |   170,169.200 μs |       74376 B |
| TemporalComparisonMatrix                |   144,611.600 μs |  30,080.550 μs |   7,811.8232 μs |   144,873.800 μs |       54432 B |
| TemporalArithmeticMatrix                |   160,139.940 μs |  38,009.442 μs |   9,870.9314 μs |   160,609.300 μs |       62200 B |
| TemporalDateTrunc                       |         4.940 μs |       8.148 μs |       2.1161 μs |         5.800 μs |             - |
| TemporalTimeZoneOffset                  |         9.630 μs |      10.236 μs |       2.6584 μs |         7.950 μs |             - |
| TemporalFromParts                       |         6.840 μs |      19.419 μs |       5.0431 μs |         5.400 μs |             - |
| TemporalEndOfMonth                      |         5.840 μs |      14.121 μs |       3.6672 μs |         7.900 μs |             - |
| TemporalDateDiffBig                     |         5.800 μs |       4.188 μs |       0.6481 μs |         5.950 μs |             - |
| SavepointCreate                         |     3,356.230 μs |     750.266 μs |     194.8416 μs |     3,445.350 μs |        1200 B |
| RollbackToSavepoint                     |   134,854.875 μs |  31,856.347 μs |   4,929.8050 μs |   136,124.300 μs |       16040 B |
| ReleaseSavepoint                        |     3,757.760 μs |   1,452.673 μs |     377.2546 μs |     3,823.700 μs |        1720 B |
| NestedSavepointFlow                     |   163,732.525 μs |  36,505.989 μs |   5,649.3422 μs |   164,892.200 μs |       17968 B |
| TransactionCommit                       |   132,644.325 μs |  28,182.115 μs |   4,361.2135 μs |   133,073.900 μs |       14112 B |
| TransactionRollback                     |   121,066.850 μs |  35,524.204 μs |   5,497.4099 μs |   121,741.250 μs |       14112 B |
| TransactionalUpdateDeleteCommit         |   160,142.660 μs |  27,728.491 μs |   7,201.0011 μs |   159,610.300 μs |       24368 B |
| ParameterTransactionCommit              |   133,765.110 μs |  29,523.619 μs |   7,667.1901 μs |   135,841.750 μs |       87376 B |
| ParameterTransactionRollback            |   153,349.260 μs |  75,959.133 μs |  19,726.3457 μs |   155,129.700 μs |       39688 B |
| TempTableRollback                       |    12,804.800 μs |   6,433.671 μs |   1,670.8038 μs |    12,030.800 μs |        8032 B |
