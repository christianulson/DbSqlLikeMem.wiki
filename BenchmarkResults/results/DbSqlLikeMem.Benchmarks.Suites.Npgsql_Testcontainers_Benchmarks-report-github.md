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
| Method                                  | Mean [μs]        | Error [μs]       | StdDev [μs]     | Median [μs]    | Gen0      | Allocated [B] |
|---------------------------------------- |-----------------:|-----------------:|----------------:|---------------:|----------:|--------------:|
| CteSimple                               |     3,015.140 μs |       861.764 μs |     223.7974 μs |   3,011.700 μs |         - |        3088 B |
| SelectCteSimple                         |     2,156.020 μs |       973.593 μs |     252.8391 μs |   2,061.100 μs |         - |        3088 B |
| WindowRowNumber                         |     1,629.880 μs |       634.195 μs |     164.6984 μs |   1,597.600 μs |         - |        3600 B |
| WindowLag                               |     2,030.360 μs |       629.439 μs |     163.4633 μs |   2,008.400 μs |         - |        3240 B |
| SelectExistsPredicate                   |     1,772.725 μs |       567.764 μs |      87.8621 μs |   1,773.800 μs |         - |        4400 B |
| SelectNotExistsPredicate                |     2,278.200 μs |     1,072.907 μs |     278.6306 μs |   2,318.200 μs |         - |        4208 B |
| SelectLeftJoinAntiJoin                  |     1,942.070 μs |       470.033 μs |     122.0662 μs |   1,996.150 μs |         - |        4208 B |
| SelectCorrelatedCount                   |     3,078.300 μs |       736.067 μs |     191.1543 μs |   3,078.700 μs |         - |        5112 B |
| SelectScalarCaseMatrix                  |     3,094.900 μs |     1,093.728 μs |     169.2556 μs |   3,098.250 μs |         - |       30648 B |
| GroupByHaving                           |    11,359.160 μs |     7,963.578 μs |   2,068.1159 μs |  11,070.700 μs |         - |        4144 B |
| SelectGroupByHaving                     |     2,258.460 μs |     1,268.400 μs |     329.3993 μs |   2,247.600 μs |         - |        3832 B |
| UnionAllProjection                      |     1,918.180 μs |     1,155.444 μs |     300.0650 μs |   1,909.000 μs |         - |        3672 B |
| SelectUnionAllProjection                |     1,840.000 μs |     1,023.380 μs |     265.7685 μs |   1,731.200 μs |         - |        3672 B |
| UnionDistinctProjection                 |     2,598.675 μs |       101.785 μs |      15.7513 μs |   2,600.050 μs |         - |        4152 B |
| SelectUnionDistinctProjection           |     1,860.880 μs |     1,260.458 μs |     327.3370 μs |   1,720.300 μs |         - |        3840 B |
| DistinctProjection                      |     2,470.675 μs |     2,357.308 μs |     364.7960 μs |   2,593.400 μs |         - |        2904 B |
| SelectDistinctProjection                |     1,729.900 μs |       604.669 μs |     157.0307 μs |   1,681.500 μs |         - |        2904 B |
| MultiJoinAggregate                      |     2,397.280 μs |     1,081.940 μs |     280.9764 μs |   2,271.000 μs |         - |        5224 B |
| SelectMultiJoinAggregate                |     2,852.180 μs |     1,043.985 μs |     271.1196 μs |   2,836.900 μs |         - |        5224 B |
| SelectScalarSubquery                    |     2,919.910 μs |     1,386.152 μs |     359.9793 μs |   2,862.050 μs |         - |        3584 B |
| SelectInSubquery                        |     2,200.140 μs |     1,327.059 μs |     344.6331 μs |   2,031.800 μs |         - |        4032 B |
| SelectNotInSubquery                     |     3,305.320 μs |     2,128.398 μs |     552.7381 μs |   3,293.700 μs |         - |        3840 B |
| SelectBetweenLikeOrderByMatrix          |     2,280.200 μs |     1,065.061 μs |     164.8193 μs |   2,281.400 μs |         - |       10624 B |
| CrossApplyProjection                    |     2,555.160 μs |       597.686 μs |     155.2172 μs |   2,581.600 μs |         - |        4776 B |
| SelectCrossApplyProjection              |     2,255.700 μs |       641.249 μs |      99.2339 μs |   2,289.050 μs |         - |        4464 B |
| OuterApplyProjection                    |     3,730.460 μs |     1,228.138 μs |     318.9435 μs |   3,627.900 μs |         - |        4992 B |
| SelectOuterApplyProjection              |     4,566.960 μs |     1,327.220 μs |     344.6748 μs |   4,357.100 μs |         - |        4680 B |
| PagedNameProjection                     |     2,560.000 μs |       749.417 μs |     194.6213 μs |   2,514.300 μs |         - |       10936 B |
| SelectPagedNameProjection               |     1,709.500 μs |       342.510 μs |      53.0038 μs |   1,696.400 μs |         - |       10936 B |
| ParseSimpleSelect                       |        18.500 μs |        38.355 μs |       9.9607 μs |      15.700 μs |         - |         360 B |
| ParseComplexJoin                        |        20.225 μs |        22.696 μs |       3.5122 μs |      21.700 μs |         - |        2184 B |
| ParseInsertReturning                    |        16.660 μs |        12.239 μs |       3.1785 μs |      18.000 μs |         - |        1040 B |
| ParseOnConflictDoUpdate                 |        16.870 μs |        25.051 μs |       6.5055 μs |      17.650 μs |         - |        1616 B |
| ParseAutoDialectTopLimitFetch           |        15.860 μs |         7.485 μs |       1.9437 μs |      16.000 μs |         - |         648 B |
| PivotCount                              |     1,895.690 μs |     1,057.817 μs |     274.7117 μs |   1,875.250 μs |         - |        2680 B |
| SelectPivotCount                        |     2,676.560 μs |       493.681 μs |     128.2074 μs |   2,638.000 μs |         - |        2992 B |
| ReturningInsert                         |    27,100.775 μs |     2,312.048 μs |     357.7920 μs |  27,029.550 μs |         - |       12024 B |
| BatchReturningInsert                    |    82,836.820 μs |    52,379.229 μs |  13,602.7194 μs |  85,750.000 μs |         - |       12024 B |
| ReturningUpdate                         |    33,155.740 μs |     4,473.625 μs |   1,161.7863 μs |  33,109.800 μs |         - |       14856 B |
| MergeBasic                              |    33,844.240 μs |     5,186.573 μs |   1,346.9365 μs |  33,201.900 μs |         - |       14656 B |
| RelationalComposite                     |    34,472.990 μs |     3,254.760 μs |     845.2507 μs |  34,345.250 μs |         - |       83888 B |
| SelectRelationalComposite               |    67,464.380 μs |    42,782.837 μs |  11,110.5668 μs |  73,270.600 μs |         - |       82328 B |
| SelectApplyProjection                   |     2,750.700 μs |     1,467.119 μs |     381.0061 μs |   2,649.400 μs |         - |        7816 B |
| SelectWindowFunctions                   |     4,450.940 μs |     2,205.501 μs |     572.7617 μs |   4,210.700 μs |         - |        9240 B |
| SelectScalarSubqueryCaseMatrix          |     2,227.650 μs |       738.277 μs |     114.2492 μs |   2,217.450 μs |         - |       30648 B |
| SelectRangeAndPivot                     |   104,354.450 μs |    22,410.436 μs |   3,468.0398 μs | 105,880.300 μs |         - |       41328 B |
| InListPredicate                         |     1,619.175 μs |       351.807 μs |      54.4425 μs |   1,596.250 μs |         - |        3656 B |
| BetweenPredicate                        |     2,117.620 μs |       863.062 μs |     224.1344 μs |   2,031.600 μs |         - |        3872 B |
| LikePredicate                           |     2,071.960 μs |     1,287.229 μs |     334.2894 μs |   2,061.800 μs |         - |        3144 B |
| NotLikePredicate                        |     1,892.380 μs |       970.673 μs |     252.0806 μs |   1,769.000 μs |         - |        4072 B |
| NotEqualPredicate                       |     2,109.975 μs |       549.610 μs |      85.0527 μs |   2,127.850 μs |         - |        3752 B |
| EqualPredicate                          |     2,275.630 μs |     1,114.097 μs |     289.3276 μs |   2,131.250 μs |         - |        3448 B |
| GreaterThanPredicate                    |     3,048.275 μs |       737.381 μs |     114.1105 μs |   3,043.550 μs |         - |        3640 B |
| LessThanPredicate                       |     2,124.500 μs |       870.047 μs |     225.9485 μs |   2,265.200 μs |         - |        3640 B |
| GreaterThanOrEqualPredicate             |     2,237.900 μs |     1,071.796 μs |     278.3421 μs |   2,237.200 μs |         - |        3848 B |
| LessThanOrEqualPredicate                |     2,093.160 μs |       872.808 μs |     226.6656 μs |   2,026.700 μs |         - |        3848 B |
| NotInSubqueryNull                       |     2,792.520 μs |     1,145.359 μs |     297.4462 μs |   2,853.100 μs |         - |        3456 B |
| SelectInListPredicate                   |     2,012.260 μs |       931.125 μs |     241.8103 μs |   1,982.000 μs |         - |        3344 B |
| SelectBetweenPredicate                  |     3,432.710 μs |     3,026.930 μs |     786.0841 μs |   3,261.250 μs |         - |        3560 B |
| SelectLikePredicate                     |     2,546.200 μs |     1,449.434 μs |     376.4135 μs |   2,330.900 μs |         - |        3144 B |
| SelectNotLikePredicate                  |     2,065.700 μs |       288.915 μs |      44.7100 μs |   2,064.850 μs |         - |        3760 B |
| SelectNotEqualPredicate                 |     2,020.225 μs |     1,189.529 μs |     184.0810 μs |   2,000.100 μs |         - |        4064 B |
| SelectEqualPredicate                    |     2,261.250 μs |       709.620 μs |     109.8145 μs |   2,277.650 μs |         - |        3448 B |
| SelectGreaterThanPredicate              |     2,739.560 μs |     1,009.862 μs |     262.2579 μs |   2,721.700 μs |         - |        3328 B |
| SelectLessThanPredicate                 |     1,833.900 μs |       585.609 μs |      90.6236 μs |   1,807.000 μs |         - |        3640 B |
| SelectGreaterThanOrEqualPredicate       |     2,872.200 μs |     1,002.838 μs |     155.1902 μs |   2,879.000 μs |         - |        3848 B |
| SelectLessThanOrEqualPredicate          |     2,662.330 μs |     1,001.723 μs |     260.1443 μs |   2,808.050 μs |         - |        3848 B |
| SelectNotInSubqueryNull                 |     4,724.850 μs |     3,337.753 μs |     516.5210 μs |   4,712.900 μs |         - |        3768 B |
| SelectBetweenLikeOrderBy                |     2,768.460 μs |     1,383.232 μs |     359.2209 μs |   2,689.200 μs |         - |       10624 B |
| CteMaterializedHint                     |     1,642.420 μs |       723.380 μs |     187.8595 μs |   1,530.300 μs |         - |        3080 B |
| SelectCteMaterializedHint               |     2,119.360 μs |     1,279.843 μs |     332.3711 μs |   2,050.700 μs |         - |        3080 B |
| DistinctOnProjection                    |     1,570.975 μs |       391.416 μs |      60.5720 μs |   1,563.350 μs |         - |        4832 B |
| SelectDistinctOnProjection              |     1,313.600 μs |       200.681 μs |      31.0555 μs |   1,314.700 μs |         - |        4832 B |
| OrderByNameMatrix                       |     2,083.860 μs |     1,567.910 μs |     407.1813 μs |   2,346.100 μs |         - |       13912 B |
| SelectOrderByName                       |     1,494.180 μs |       494.872 μs |     128.5166 μs |   1,492.500 μs |         - |       13912 B |
| SelectOrderByNameMatrix                 |     1,642.920 μs |       801.404 μs |     208.1220 μs |   1,602.300 μs |         - |       13600 B |
| OrderByOrdinalMatrix                    |     1,870.700 μs |     1,125.878 μs |     292.3870 μs |   1,696.900 μs |         - |       17880 B |
| SelectOrderByOrdinal                    |     1,815.050 μs |     1,408.844 μs |     365.8723 μs |   1,702.050 μs |         - |       17568 B |
| SelectOrderByOrdinalMatrix              |     1,957.780 μs |     1,300.543 μs |     337.7468 μs |   1,988.500 μs |         - |       17568 B |
| OrderByNameDescendingMatrix             |     1,719.050 μs |       535.400 μs |      82.8537 μs |   1,711.600 μs |         - |       13920 B |
| SelectOrderByNameDescending             |     1,778.020 μs |       577.888 μs |     150.0757 μs |   1,812.100 μs |         - |       13920 B |
| SelectOrderByNameDescendingMatrix       |     1,874.525 μs |       760.038 μs |     117.6167 μs |   1,888.950 μs |         - |       13608 B |
| NamePaginationMatrix                    |     2,249.500 μs |       485.631 μs |      75.1520 μs |   2,242.650 μs |         - |       13928 B |
| SelectNamePaginationMatrix              |     1,815.620 μs |       835.187 μs |     216.8953 μs |   1,795.100 μs |         - |       14240 B |
| GroupByNameInitialMatrix                |     3,536.720 μs |     1,135.431 μs |     294.8677 μs |   3,529.300 μs |         - |       50544 B |
| SelectGroupByNameInitialMatrix          |     1,918.940 μs |       872.131 μs |     226.4895 μs |   1,919.200 μs |         - |       50544 B |
| GroupByNameHavingMatrix                 |     1,926.980 μs |       483.660 μs |     125.6050 μs |   1,973.100 μs |         - |       12968 B |
| SelectGroupByNameHaving                 |     1,757.840 μs |       968.523 μs |     251.5224 μs |   1,672.800 μs |         - |       12968 B |
| SelectGroupByNameHavingMatrix           |     2,486.000 μs |     1,045.098 μs |     271.4087 μs |   2,437.400 μs |         - |       13280 B |
| GroupByOrdinalMatrix                    |     1,566.100 μs |       448.336 μs |      69.3805 μs |   1,578.100 μs |         - |       18000 B |
| SelectGroupByOrdinal                    |     1,927.040 μs |       657.006 μs |     170.6223 μs |   1,921.200 μs |         - |       18000 B |
| SelectGroupByOrdinalMatrix              |     1,548.920 μs |       706.804 μs |     183.5548 μs |   1,478.600 μs |         - |       18000 B |
| DistinctOrderByOrdinalMatrix            |     1,541.025 μs |       535.831 μs |      82.9204 μs |   1,561.950 μs |         - |       17368 B |
| SelectDistinctOrderByOrdinal            |     1,986.380 μs |       984.971 μs |     255.7938 μs |   1,973.300 μs |         - |       17056 B |
| SelectDistinctOrderByOrdinalMatrix      |     2,438.660 μs |     1,679.137 μs |     436.0664 μs |   2,504.900 μs |         - |       17056 B |
| DistinctLikeOrderByOrdinalMatrix        |     2,426.140 μs |       993.657 μs |     258.0495 μs |   2,456.400 μs |         - |       13840 B |
| SelectDistinctLikeOrderByOrdinal        |     1,748.480 μs |     1,005.471 μs |     261.1175 μs |   1,699.000 μs |         - |       14152 B |
| SelectDistinctLikeOrderByOrdinalMatrix  |     2,004.120 μs |       965.540 μs |     250.7476 μs |   2,067.200 μs |         - |       14152 B |
| JoinTypedExpressionMatrix               |     2,309.900 μs |       693.025 μs |     107.2464 μs |   2,322.850 μs |         - |       46448 B |
| JoinNullAggregateMatrix                 |     3,595.800 μs |     1,026.948 μs |     266.6950 μs |   3,697.000 μs |         - |       50656 B |
| JoinCastNullMatrix                      |     2,074.020 μs |       654.171 μs |     169.8862 μs |   2,072.000 μs |         - |       56360 B |
| JoinCastTextComparisonMatrix            |     2,867.770 μs |       880.337 μs |     228.6207 μs |   2,774.550 μs |         - |       56432 B |
| JoinHavingCastMatrix                    |     2,312.325 μs |       488.358 μs |      75.5740 μs |   2,294.200 μs |         - |       22936 B |
| JoinLengthNumericMatrix                 |     2,892.720 μs |     1,178.239 μs |     305.9849 μs |   3,034.300 μs |         - |       63664 B |
| JoinTextCaseLengthMatrix                |     2,069.700 μs |       382.261 μs |      99.2720 μs |   2,112.200 μs |         - |       66128 B |
| JoinDistinctCaseMatrix                  |     2,469.675 μs |     1,929.831 μs |     298.6435 μs |   2,534.500 μs |         - |       30928 B |
| JoinDistinctHavingMatrix                |     2,033.575 μs |       586.182 μs |      90.7123 μs |   2,044.200 μs |         - |       23912 B |
| SelectJoinTypedExpressionMatrix         |     2,433.525 μs |       318.640 μs |      49.3099 μs |   2,434.400 μs |         - |       46448 B |
| SelectJoinNullAggregateMatrix           |     2,706.475 μs |       929.259 μs |     143.8039 μs |   2,704.350 μs |         - |       50656 B |
| SelectJoinCastNullMatrix                |     2,814.080 μs |       943.833 μs |     245.1105 μs |   2,868.100 μs |         - |       56048 B |
| SelectJoinCastTextComparisonMatrix      |     2,680.590 μs |       930.085 μs |     241.5401 μs |   2,833.750 μs |         - |       56432 B |
| SelectJoinHavingCastMatrix              |     2,345.200 μs |       918.554 μs |     238.5455 μs |   2,302.200 μs |         - |       22936 B |
| SelectJoinLengthNumericMatrix           |     2,985.710 μs |     1,250.301 μs |     324.6992 μs |   2,980.650 μs |         - |       63664 B |
| SelectJoinTextCaseLengthMatrix          |     2,254.600 μs |       789.345 μs |     204.9903 μs |   2,172.700 μs |         - |       66128 B |
| SelectJoinDistinctCaseMatrix            |     2,261.700 μs |       418.564 μs |      64.7732 μs |   2,261.600 μs |         - |       30928 B |
| SelectJoinDistinctHavingMatrix          |     2,627.920 μs |       971.200 μs |     252.2176 μs |   2,589.200 μs |         - |       23600 B |
| SelectJoinTemporalMatrix                |     2,843.825 μs |     1,214.030 μs |     187.8725 μs |   2,853.700 μs |         - |       35968 B |
| SelectJoinWindowMatrix                  |     1,672.710 μs |       802.571 μs |     208.4252 μs |   1,685.250 μs |         - |       27016 B |
| SelectJoinWindowTemporalMatrix          |     2,635.075 μs |       689.489 μs |     106.6992 μs |   2,636.250 μs |         - |       39152 B |
| SelectJoinWindowAggregateTemporalMatrix |     2,690.520 μs |     1,225.556 μs |     318.2729 μs |   2,741.900 μs |         - |       46992 B |
| StringSplitProjection                   |         5.480 μs |         5.324 μs |       1.3828 μs |       5.700 μs |         - |             - |
| SelectStringSplitFunction               |         6.520 μs |         7.912 μs |       2.0548 μs |       6.300 μs |         - |             - |
| ForJsonPathProjection                   |         7.930 μs |         5.536 μs |       1.4377 μs |       8.050 μs |         - |             - |
| SelectForJsonPath                       |         4.060 μs |        10.729 μs |       2.7862 μs |       4.000 μs |         - |             - |
| JoinWindowTemporalMatrix                |     1,986.780 μs |       745.700 μs |     193.6559 μs |   1,960.900 μs |         - |       39464 B |
| JoinTemporalMatrix                      |     2,413.140 μs |       715.747 μs |     185.8772 μs |   2,404.800 μs |         - |       35656 B |
| JoinWindowMatrix                        |     2,407.160 μs |       644.236 μs |     167.3060 μs |   2,360.900 μs |         - |       27016 B |
| JoinWindowAggregateTemporalMatrix       |     3,016.080 μs |     1,290.427 μs |     335.1198 μs |   3,130.300 μs |         - |       47304 B |
| ApplyTemporalComposite                  |    10,307.080 μs |     6,238.506 μs |   1,620.1202 μs |   9,581.900 μs |         - |       42912 B |
| SelectApplyTemporalComposite            |     5,212.760 μs |     1,759.108 μs |     456.8348 μs |   5,213.200 μs |         - |       42912 B |
| ApplyWindowTemporalComposite            |     7,995.650 μs |     2,235.177 μs |     345.8961 μs |   8,036.650 μs |         - |       72344 B |
| SelectApplyWindowTemporalComposite      |     6,850.060 μs |     1,400.351 μs |     363.6667 μs |   6,928.900 μs |         - |       71720 B |
| PartitionPruningSelect                  |     1,653.400 μs |       437.561 μs |      67.7130 μs |   1,662.800 μs |         - |        4584 B |
| SelectPartitionPruning                  |     1,884.800 μs |       893.170 μs |     231.9535 μs |   1,895.900 μs |         - |        4272 B |
| WindowLead                              |     1,544.350 μs |       615.909 μs |     159.9495 μs |   1,609.850 μs |         - |        3256 B |
| WindowRankDenseRank                     |       224.080 μs |       320.972 μs |      83.3554 μs |     215.600 μs |         - |        7352 B |
| WindowFirstLastValue                    |       176.850 μs |        50.522 μs |       7.8184 μs |     174.450 μs |         - |        9104 B |
| WindowNtile                             |       189.660 μs |        83.947 μs |      21.8009 μs |     184.600 μs |         - |        6904 B |
| WindowPercentRankCumeDist               |       198.325 μs |       218.314 μs |      33.7844 μs |     210.300 μs |         - |        7936 B |
| WindowNthValue                          |       173.460 μs |        69.608 μs |      18.0769 μs |     168.200 μs |         - |        7304 B |
| SelectWindowRankDenseRank               |       169.300 μs |        99.612 μs |      15.4151 μs |     170.200 μs |         - |        7416 B |
| SelectWindowFirstLastValue              |       180.625 μs |        80.583 μs |      12.4703 μs |     180.250 μs |         - |        8072 B |
| SelectWindowNtile                       |       184.240 μs |        85.737 μs |      22.2655 μs |     181.400 μs |         - |        6872 B |
| SelectWindowPercentRankCumeDist         |       197.890 μs |       206.938 μs |      53.7411 μs |     197.450 μs |         - |        7808 B |
| SelectWindowNthValue                    |       160.400 μs |        52.920 μs |      13.7432 μs |     157.300 μs |         - |        7032 B |
| InsertBatch10                           |    76,149.675 μs |    19,893.196 μs |   3,078.4940 μs |  76,715.150 μs |         - |       27120 B |
| BatchInsert10                           |    24,972.875 μs |     1,727.525 μs |     267.3363 μs |  24,918.950 μs |         - |       15824 B |
| BatchInsert100                          |    25,235.080 μs |     8,805.353 μs |   2,286.7223 μs |  24,052.600 μs |         - |       79408 B |
| BatchMixedReadWrite                     |    25,527.920 μs |     3,682.611 μs |     956.3624 μs |  25,539.900 μs |         - |       14448 B |
| BatchScalar                             |    24,063.620 μs |     3,634.332 μs |     943.8246 μs |  23,954.800 μs |         - |       14520 B |
| BatchNonQuery                           |    27,238.560 μs |     7,161.649 μs |   1,859.8574 μs |  26,370.100 μs |         - |       15856 B |
| BatchReaderMultiResult                  |    26,794.720 μs |     5,646.103 μs |   1,466.2751 μs |  26,523.500 μs |         - |       14520 B |
| BatchTransactionControl                 |    27,683.980 μs |    16,064.129 μs |   4,171.8034 μs |  29,332.200 μs |         - |       10704 B |
| ParseMultiStatementBatch                |        11.725 μs |        26.314 μs |       4.0722 μs |      10.500 μs |         - |        2488 B |
| RowCountInBatch                         |    24,198.100 μs |     3,456.683 μs |     897.6896 μs |  24,341.700 μs |         - |       12728 B |
| BatchRowCountInBatch                    |    26,574.660 μs |     4,029.590 μs |   1,046.4717 μs |  27,042.100 μs |         - |       12728 B |
| RowCountAfterInsert                     |    16,520.210 μs |     1,442.920 μs |     374.7218 μs |  16,429.050 μs |         - |        9384 B |
| RowCountAfterUpdate                     |    29,592.340 μs |     4,320.149 μs |   1,121.9289 μs |  29,742.200 μs |         - |       12416 B |
| RowCountAfterSelect                     |     1,833.540 μs |       577.674 μs |     150.0201 μs |   1,908.400 μs |         - |        4096 B |
| ConnectionOpen                          |    16,454.920 μs |     2,502.767 μs |     649.9607 μs |  16,696.200 μs |         - |      104472 B |
| CreateSchema                            |    16,097.620 μs |     5,851.571 μs |   1,519.6345 μs |  15,917.600 μs |         - |        4448 B |
| CreateTable                             |    12,675.860 μs |     2,318.195 μs |     602.0279 μs |  12,764.400 μs |         - |        5072 B |
| InsertSingle                            |    18,027.750 μs |     3,267.879 μs |     505.7080 μs |  18,146.150 μs |         - |       12024 B |
| InsertCustomStartId                     |    35,862.260 μs |     7,055.090 μs |   1,832.1844 μs |  36,094.900 μs |         - |       16272 B |
| InsertDefaultColumns                    |    20,692.750 μs |     4,939.811 μs |   1,282.8533 μs |  21,440.850 μs |         - |       26328 B |
| InsertNullableColumns                   |    21,278.040 μs |     8,095.361 μs |   2,102.3396 μs |  21,911.600 μs |         - |       24432 B |
| InsertNotNullWithoutDefault             |    17,114.940 μs |     5,514.731 μs |   1,432.1581 μs |  16,474.700 μs |         - |       29880 B |
| CheckConstraintsValidInsert             |    25,095.575 μs |     3,048.249 μs |     471.7199 μs |  25,058.850 μs |         - |       24288 B |
| CheckConstraintsInvalidInsert           |    14,949.880 μs |     1,608.767 μs |     417.7916 μs |  14,891.100 μs |         - |       39440 B |
| CheckConstraintsInvalidUpdate           |    23,054.030 μs |     3,203.304 μs |     831.8879 μs |  22,658.350 μs |         - |       44656 B |
| InsertBatch100                          |   468,938.180 μs |   191,399.077 μs |  49,705.7326 μs | 482,156.800 μs |         - |      180192 B |
| InsertBatch100Parallel                  | 1,116,952.930 μs | 2,110,938.495 μs | 548,204.0247 μs | 836,038.850 μs | 1000.0000 |    11185120 B |
| SelectByPk                              |     1,021.100 μs |       415.014 μs |      64.2238 μs |   1,016.900 μs |         - |        3648 B |
| SelectJoin                              |     1,455.725 μs |       246.868 μs |      38.2031 μs |   1,463.150 μs |         - |        3688 B |
| SelectJoinCount                         |     1,050.000 μs |       454.652 μs |     118.0716 μs |     989.400 μs |         - |        3376 B |
| AllRowsCount                            |     9,595.180 μs |     1,072.145 μs |     278.4325 μs |   9,485.500 μs |         - |        8096 B |
| SelectAllRowsCount                      |     9,061.070 μs |       979.770 μs |     254.4432 μs |   9,157.150 μs |         - |        7784 B |
| AllRowsSnapshot                         |    11,605.330 μs |     2,345.168 μs |     609.0327 μs |  11,821.750 μs |         - |        6552 B |
| SelectAllRowsSnapshot                   |    10,212.000 μs |     1,587.046 μs |     412.1508 μs |  10,112.800 μs |         - |        7176 B |
| UpdateByPk                              |    32,574.000 μs |     4,140.954 μs |     640.8173 μs |  32,634.850 μs |         - |       14856 B |
| UpdateDeleteRoundTrip                   |    40,919.480 μs |    11,422.627 μs |   2,966.4200 μs |  41,230.500 μs |         - |       17440 B |
| ParameterUpdateDeleteRoundTrip          |    34,378.750 μs |     7,003.797 μs |   1,818.8638 μs |  33,250.450 μs |         - |       17752 B |
| DeleteByPk                              |    25,610.025 μs |     5,891.187 μs |     911.6676 μs |  25,520.750 μs |         - |       14824 B |
| ParameterProjection                     |    16,473.725 μs |     9,485.710 μs |   1,467.9241 μs |  16,987.050 μs |         - |       33584 B |
| ParameterInsertSingle                   |    22,003.350 μs |     3,454.061 μs |     897.0087 μs |  22,200.150 μs |         - |       20704 B |
| ParameterInsertRoundTrip                |    29,712.800 μs |     4,589.234 μs |   1,191.8096 μs |  29,844.600 μs |         - |      100000 B |
| ParameterInsertNullRoundTrip            |    22,691.620 μs |     4,383.360 μs |   1,138.3446 μs |  22,952.400 μs |         - |       40216 B |
| ParameterSelectByNameMatrix             |     1,717.800 μs |       469.887 μs |      72.7156 μs |   1,735.600 μs |         - |        8816 B |
| ParameterSelectByIdMatrix               |     2,158.660 μs |       645.063 μs |     167.5207 μs |   2,261.700 μs |         - |        8888 B |
| ParameterRoundTripMatrix                |    24,650.860 μs |     3,186.393 μs |     827.4962 μs |  24,480.600 μs |         - |       41192 B |
| ParameterTypeMatrix                     |    15,606.175 μs |     1,792.146 μs |     277.3366 μs |  15,672.300 μs |         - |       62800 B |
| ParameterDateCurrencyMatrix             |    18,209.800 μs |     4,234.933 μs |     655.3606 μs |  18,381.800 μs |         - |       24928 B |
| SelectParameterByName                   |     1,882.475 μs |       894.307 μs |     138.3950 μs |   1,836.100 μs |         - |        8816 B |
| SelectParameterById                     |     1,740.980 μs |       811.758 μs |     210.8109 μs |   1,767.000 μs |         - |       10072 B |
| SelectParameterRoundTripMatrix          |    24,110.450 μs |    13,036.470 μs |   2,017.4082 μs |  24,103.500 μs |         - |       40880 B |
| SelectParameterTypeMatrix               |    15,334.160 μs |     2,429.862 μs |     631.0274 μs |  15,434.800 μs |         - |       62488 B |
| SelectParameterDateCurrencyMatrix       |    19,571.460 μs |     7,374.260 μs |   1,915.0719 μs |  20,465.100 μs |         - |       24616 B |
| TypedFieldStorageMatrix                 |    36,822.740 μs |    13,710.176 μs |   3,560.4892 μs |  35,365.000 μs |         - |      216544 B |
| TypedFieldFunctionMatrix                |    32,730.220 μs |     8,185.722 μs |   2,125.8061 μs |  33,432.800 μs |         - |       83176 B |
| TypedFieldCalculationMatrix             |    30,372.200 μs |     5,782.855 μs |   1,501.7892 μs |  30,153.400 μs |         - |       76808 B |
| TypedFieldAndFunctionBlend              |    45,607.980 μs |     9,246.297 μs |   2,401.2339 μs |  46,483.200 μs |         - |       32936 B |
| TypedFieldCompoundPredicateMatrix       |    25,491.240 μs |     2,417.298 μs |     627.7646 μs |  25,480.700 μs |         - |       15272 B |
| TypedFieldCastCalculationMatrix         |    30,153.600 μs |     6,229.448 μs |   1,617.7679 μs |  30,599.100 μs |         - |       85184 B |
| CastCalculationMatrix                   |    37,947.500 μs |     8,007.400 μs |   2,079.4963 μs |  38,316.500 μs |         - |       84872 B |
| TypedFieldNullComparisonMatrix          |    29,284.800 μs |     2,761.055 μs |     717.0372 μs |  29,331.800 μs |         - |       66648 B |
| NullComparisonMatrix                    |    32,434.975 μs |     5,200.406 μs |     804.7687 μs |  32,450.250 μs |         - |       66336 B |
| TypedFieldTextLengthMatrix              |    42,539.400 μs |    31,573.855 μs |   8,199.6299 μs |  42,137.600 μs |         - |       72904 B |
| TextLengthMatrix                        |    31,995.510 μs |     5,877.402 μs |   1,526.3426 μs |  32,335.650 μs |         - |       73216 B |
| TypedFieldTextCaseMatrix                |    29,302.540 μs |     3,811.636 μs |     989.8699 μs |  29,085.900 μs |         - |       90672 B |
| TextCaseMatrix                          |    30,583.660 μs |     7,434.613 μs |   1,930.7453 μs |  30,394.700 μs |         - |       90672 B |
| TypedFieldPredicateMatrix               |    31,067.800 μs |     3,713.302 μs |     574.6375 μs |  31,269.950 μs |         - |       54944 B |
| StoredProcedureCall                     |         3.980 μs |         9.890 μs |       2.5685 μs |       4.600 μs |         - |             - |
| SequenceNextValue                       |    16,940.475 μs |     5,216.634 μs |     807.2799 μs |  16,830.850 μs |         - |        9360 B |
| SequenceNextValues                      |    17,906.020 μs |     4,176.747 μs |   1,084.6879 μs |  18,055.900 μs |         - |        9672 B |
| SequenceCurrentValue                    |    16,947.325 μs |     2,232.349 μs |     345.4585 μs |  17,047.250 μs |         - |       12248 B |
| SequenceInsertRoundTrip                 |       739.300 μs |       335.860 μs |      51.9747 μs |     751.450 μs |         - |       26512 B |
| SequenceInsertExpression                |               NA |               NA |              NA |             NA |        NA |            NA |
| SequenceSelectProjection                |    13,399.000 μs |     2,332.484 μs |     605.7386 μs |  13,614.100 μs |         - |        8120 B |
| SequenceExpressionFilter                |    39,468.750 μs |     6,575.420 μs |   1,017.5535 μs |  39,266.250 μs |         - |       17064 B |
| SequenceCaseWhereMatrix                 |    16,771.440 μs |     1,670.826 μs |     433.9081 μs |  16,760.000 μs |         - |       14680 B |
| SequenceTemporalMatrix                  |    22,584.400 μs |    11,356.262 μs |   2,949.1852 μs |  22,762.400 μs |         - |       13432 B |
| SequenceJoinAggregate                   |       313.420 μs |       219.223 μs |      56.9316 μs |     301.700 μs |         - |       23784 B |
| ExecutionPlan                           |     1,541.750 μs |       949.938 μs |     147.0040 μs |   1,585.450 μs |         - |        2848 B |
| ExecutionPlanSelect                     |     1,186.200 μs |       376.675 μs |      58.2909 μs |   1,211.550 μs |         - |        3160 B |
| ExecutionPlanJoin                       |     1,612.740 μs |       626.789 μs |     162.7752 μs |   1,675.500 μs |         - |        3680 B |
| ExecutionPlanDml                        |     4,356.900 μs |     1,349.279 μs |     350.4035 μs |   4,252.500 μs |         - |        2408 B |
| DebugTraceSelect                        |     1,562.520 μs |       898.732 μs |     233.3978 μs |   1,486.200 μs |         - |        3976 B |
| DebugTraceBatch                         |    19,447.950 μs |     2,996.474 μs |     463.7077 μs |  19,636.800 μs |         - |        7248 B |
| DebugTraceJson                          |        61.800 μs |       127.524 μs |      33.1176 μs |      58.400 μs |         - |       17400 B |
| LastExecutionPlansHistory               |     3,514.325 μs |     1,536.546 μs |     237.7822 μs |   3,600.850 μs |         - |        4624 B |
| ParseStringAggregateWithinGroup         |        13.620 μs |        20.601 μs |       5.3500 μs |      14.800 μs |         - |        1144 B |
| Upsert                                  |    28,811.400 μs |     2,852.559 μs |     740.8006 μs |  29,173.300 μs |         - |       14656 B |
| MergeInsertThenUpdate                   |    26,851.350 μs |     7,482.989 μs |   1,943.3085 μs |  26,253.650 μs |         - |       19000 B |
| UpsertInsertThenUpdate                  |    27,306.300 μs |     5,217.255 μs |   1,354.9046 μs |  27,883.200 μs |         - |       17584 B |
| StringAggregate                         |     1,760.700 μs |       891.359 μs |     231.4831 μs |   1,752.000 μs |         - |        2952 B |
| DateScalar                              |     1,965.490 μs |     1,838.541 μs |     477.4633 μs |   1,675.750 μs |         - |        2376 B |
| ScalarTemporalMatrix                    |     7,309.825 μs |     3,799.427 μs |     587.9656 μs |   7,567.650 μs |         - |       10344 B |
| MathFunctions                           |    14,047.075 μs |     3,580.936 μs |     554.1538 μs |  13,782.150 μs |         - |       19416 B |
| MathLogBaseFunction                     |     2,174.240 μs |       997.573 μs |     259.0664 μs |   2,107.300 μs |         - |        3448 B |
| MathLog2Function                        |         6.140 μs |         4.479 μs |       1.1632 μs |       6.100 μs |         - |             - |
| MathPiFunction                          |     1,536.900 μs |       944.091 μs |     146.0991 μs |   1,527.650 μs |         - |        2712 B |
| MathRandFunction                        |         1.250 μs |         3.749 μs |       0.5802 μs |       1.350 μs |         - |             - |
| MathRemainderFunction                   |         6.770 μs |         6.727 μs |       1.7470 μs |       7.650 μs |         - |             - |
| MathTruncFunction                       |         5.770 μs |         8.385 μs |       2.1776 μs |       6.150 μs |         - |             - |
| MathCotFunction                         |     4,658.880 μs |     8,460.362 μs |   2,197.1291 μs |   4,619.200 μs |         - |        2752 B |
| MySqlUtilityMathFunctions               |         6.660 μs |        12.173 μs |       3.1612 μs |       7.000 μs |         - |             - |
| GreatestLeastModFunctions               |     4,359.575 μs |     1,230.029 μs |     190.3484 μs |   4,372.350 μs |         - |        5096 B |
| Db2AliasMathFunctions                   |         5.825 μs |         4.789 μs |       0.7411 μs |       5.750 μs |         - |             - |
| FirebirdAliasMathFunctions              |         4.200 μs |         8.696 μs |       2.2583 μs |       5.100 μs |         - |             - |
| MathTranscendentalFunctions             |     6,952.900 μs |     1,531.045 μs |     397.6075 μs |   6,702.300 μs |         - |       13528 B |
| SqlServerMetadataFunctions              |       266.600 μs |       280.790 μs |      72.9203 μs |     285.100 μs |         - |       25264 B |
| ScopeIdentity                           |       313.000 μs |        96.532 μs |      25.0690 μs |     314.900 μs |         - |       24848 B |
| SqlServerSystemFunctions                |       236.425 μs |       232.922 μs |      36.0450 μs |     236.900 μs |         - |       25176 B |
| SqlServerSpecialFunctions               |       376.075 μs |       296.702 μs |      45.9149 μs |     379.850 μs |         - |       24920 B |
| SqlServerContextFunctions               |       228.520 μs |       179.549 μs |      46.6283 μs |     200.500 μs |         - |       24952 B |
| SqlServerTransactionStateFunctions      |       249.320 μs |       262.693 μs |      68.2205 μs |     276.100 μs |         - |       24992 B |
| SqlServerSessionFunctions               |       241.980 μs |       299.171 μs |      77.6937 μs |     191.500 μs |         - |       25016 B |
| StringBasicFunctions                    |       237.780 μs |       189.074 μs |      49.1018 μs |     253.800 μs |         - |       24880 B |
| StringUtilityFunctions                  |       160.350 μs |        65.586 μs |      10.1495 μs |     156.950 μs |         - |       24960 B |
| StringMetadataFunctions                 |       299.350 μs |       211.635 μs |      32.7508 μs |     296.250 μs |         - |       24928 B |
| StringEscape                            |         4.340 μs |         8.980 μs |       2.3320 μs |       5.200 μs |         - |             - |
| Translate                               |         5.200 μs |        14.101 μs |       3.6620 μs |       3.900 μs |         - |             - |
| FormatMessage                           |         3.240 μs |         8.443 μs |       2.1927 μs |       2.000 μs |         - |             - |
| IsJson                                  |         3.940 μs |         9.583 μs |       2.4886 μs |       4.200 μs |         - |             - |
| Format                                  |         3.820 μs |         9.754 μs |       2.5332 μs |       3.300 μs |         - |             - |
| ParseFamily                             |       192.900 μs |       158.450 μs |      24.5203 μs |     195.950 μs |         - |       24824 B |
| Soundex                                 |       246.680 μs |       275.079 μs |      71.4371 μs |     231.200 μs |         - |       24800 B |
| Compression                             |       232.975 μs |       227.055 μs |      35.1370 μs |     244.000 μs |         - |       24840 B |
| ApproxCountDistinct                     |       490.580 μs |       162.741 μs |      42.2633 μs |     502.500 μs |         - |       24904 B |
| PercentileAggregateFunctions            |         7.050 μs |         3.598 μs |       0.5568 μs |       6.950 μs |         - |             - |
| SqlServerAggregateFunctions             |       259.680 μs |       426.248 μs |     110.6953 μs |     217.600 μs |         - |       25032 B |
| StringAggregateOrdered                  |     1,559.120 μs |       857.746 μs |     222.7539 μs |   1,658.700 μs |         - |        2672 B |
| StringAggregateDistinct                 |     1,988.650 μs |     1,388.060 μs |     360.4747 μs |   1,942.850 μs |         - |        2728 B |
| StringAggregateCustomSeparator          |     1,607.160 μs |     1,017.382 μs |     264.2107 μs |   1,563.900 μs |         - |        2984 B |
| StringAggregateLargeGroup               |     1,521.510 μs |       684.925 μs |     177.8729 μs |   1,532.950 μs |         - |        2728 B |
| StringAggregateSummaryMatrix            |     5,700.750 μs |     1,381.784 μs |     358.8449 μs |   5,634.550 μs |         - |        8072 B |
| StringAggregateGroupCaseMatrix          |     4,037.700 μs |     2,528.944 μs |     656.7588 μs |   3,784.200 μs |         - |      475384 B |
| StringAggregationSummaryMatrix          |     6,136.280 μs |     3,749.474 μs |     973.7264 μs |   6,137.400 μs |         - |        7760 B |
| StringAggregationGroupCaseMatrix        |     3,825.910 μs |     3,336.261 μs |     866.4164 μs |   3,267.050 μs |         - |      475072 B |
| StringAggregationVariants               |     9,860.140 μs |     4,837.049 μs |   1,256.1664 μs |   9,967.900 μs |         - |       12032 B |
| SequenceNextValue                       |    16,482.360 μs |     2,556.944 μs |     664.0301 μs |  16,739.900 μs |         - |        9672 B |
| ParseJsonExtract                        |        12.840 μs |        13.673 μs |       3.5508 μs |      12.300 μs |         - |         800 B |
| JsonInsertCast                          |     1,300.840 μs |       828.569 μs |     215.1767 μs |   1,362.500 μs |         - |        2512 B |
| JsonInsertCastReturnsNull               |     1,557.940 μs |     1,190.463 μs |     309.1595 μs |   1,458.700 μs |         - |        2824 B |
| JsonScalarRead                          |     1,468.260 μs |     1,355.627 μs |     352.0521 μs |   1,277.600 μs |         - |        2832 B |
| JsonPathRead                            |     1,528.500 μs |     1,234.716 μs |     191.0737 μs |   1,565.450 μs |         - |        2872 B |
| JsonMissingPathRead                     |     2,600.880 μs |     2,028.631 μs |     526.8290 μs |   2,717.000 μs |         - |        2496 B |
| JsonMissingPathReturnsNull              |     1,580.100 μs |       912.571 μs |     141.2214 μs |   1,574.150 μs |         - |        2808 B |
| JsonQueryRootFragment                   |         5.850 μs |         9.693 μs |       1.5000 μs |       6.100 μs |         - |             - |
| JsonModifyReplace                       |         7.040 μs |         6.600 μs |       1.7141 μs |       6.900 μs |         - |             - |
| JsonTypedFieldMatrix                    |    36,116.780 μs |    10,884.604 μs |   2,826.6970 μs |  35,648.600 μs |         - |       86968 B |
| JsonEachFromArray                       |     1,733.720 μs |     1,536.112 μs |     398.9235 μs |   1,507.500 μs |         - |        3072 B |
| JsonEachFromObject                      |     1,806.125 μs |       560.544 μs |      86.7449 μs |   1,845.150 μs |         - |        3280 B |
| JsonTreeStructure                       |         6.520 μs |         3.874 μs |       1.0060 μs |       6.000 μs |         - |             - |
| OpenJsonArray                           |         5.720 μs |        15.261 μs |       3.9632 μs |       6.600 μs |         - |             - |
| CreateTableWithFK                       |    39,259.000 μs |     6,357.562 μs |   1,651.0387 μs |  39,229.600 μs |         - |       16344 B |
| CreateTableWithFKInsert                 |    49,898.280 μs |    23,403.770 μs |   6,077.8846 μs |  49,470.400 μs |         - |       15832 B |
| InsertInTableWithFK                     |    39,587.800 μs |     6,486.975 μs |   1,684.6468 μs |  38,783.800 μs |         - |       16456 B |
| DropTable                               |    16,033.625 μs |     2,281.436 μs |     353.0548 μs |  16,126.650 μs |         - |        4968 B |
| TempTableCreateAndUse                   |    14,094.000 μs |     2,858.838 μs |     742.4313 μs |  14,128.900 μs |         - |        8264 B |
| TempTableCrossConnectionIsolation       |    25,331.120 μs |     7,043.690 μs |   1,829.2239 μs |  25,929.400 μs |         - |      130840 B |
| ResetVolatileData                       |    47,288.560 μs |     3,781.823 μs |     982.1275 μs |  47,338.400 μs |         - |      209480 B |
| ResetAllVolatileData                    |    39,527.420 μs |     4,098.748 μs |   1,064.4320 μs |  39,185.400 μs |         - |      209480 B |
| ConnectionReopenAfterClose              |    42,141.100 μs |     4,729.008 μs |   1,228.1082 μs |  42,564.900 μs |         - |      208288 B |
| FluentSchemaBuild                       |         8.075 μs |        16.796 μs |       2.5992 μs |       9.200 μs |         - |         216 B |
| FluentSeed100                           |        28.700 μs |        36.718 μs |       5.6821 μs |      28.650 μs |         - |        8576 B |
| FluentSeed1000                          |       123.375 μs |        24.088 μs |       3.7277 μs |     124.500 μs |         - |       80576 B |
| FluentScenarioCompose                   |        21.800 μs |        30.919 μs |       8.0296 μs |      20.400 μs |         - |        1856 B |
| SchemaSnapshotExport                    |        19.250 μs |        34.981 μs |       9.0843 μs |      21.850 μs |         - |         336 B |
| SchemaSnapshotToJson                    |        68.860 μs |        70.436 μs |      18.2919 μs |      73.000 μs |         - |       16840 B |
| SchemaSnapshotLoadJson                  |        31.590 μs |        30.215 μs |       7.8468 μs |      29.250 μs |         - |        1056 B |
| SchemaSnapshotApply                     |        25.240 μs |        31.336 μs |       8.1378 μs |      28.700 μs |         - |         336 B |
| SchemaSnapshotRoundTrip                 |       127.340 μs |        70.153 μs |      18.2185 μs |     122.300 μs |         - |       18136 B |
| SchemaSnapshotCompare                   |       126.840 μs |       264.069 μs |      68.5778 μs |     112.700 μs |         - |       21384 B |
| TemporalCurrentTimestamp                |     2,009.860 μs |     1,562.789 μs |     405.8514 μs |   1,903.900 μs |         - |        2688 B |
| TemporalDateAdd                         |     1,821.360 μs |     1,524.526 μs |     395.9145 μs |   1,765.500 μs |         - |        2360 B |
| TemporalNowWhere                        |     1,880.250 μs |       845.667 μs |     219.6170 μs |   1,899.850 μs |         - |        2944 B |
| TemporalNowOrderBy                      |     1,492.930 μs |       505.573 μs |     131.2956 μs |   1,467.050 μs |         - |        2944 B |
| TemporalFieldMatrix                     |    29,645.000 μs |     4,626.577 μs |   1,201.5073 μs |  29,969.800 μs |         - |       70784 B |
| TemporalComparisonMatrix                |    28,162.460 μs |     6,951.272 μs |   1,805.2234 μs |  29,307.200 μs |         - |       52408 B |
| TemporalArithmeticMatrix                |    28,864.720 μs |     8,203.687 μs |   2,130.4714 μs |  28,874.500 μs |         - |       59056 B |
| TemporalDateTrunc                       |         7.240 μs |         5.793 μs |       1.5043 μs |       7.200 μs |         - |             - |
| TemporalTimeZoneOffset                  |         5.360 μs |         6.504 μs |       1.6891 μs |       5.000 μs |         - |             - |
| TemporalFromParts                       |         5.260 μs |        12.811 μs |       3.3269 μs |       6.600 μs |         - |             - |
| TemporalEndOfMonth                      |         1.950 μs |         6.930 μs |       1.0724 μs |       1.600 μs |         - |             - |
| TemporalDateDiffBig                     |         6.580 μs |         5.169 μs |       1.3424 μs |       6.800 μs |         - |             - |
| SavepointCreate                         |     2,753.560 μs |     1,422.737 μs |     369.4803 μs |   2,915.400 μs |         - |        1432 B |
| RollbackToSavepoint                     |    23,616.900 μs |     5,974.976 μs |     924.6341 μs |  23,773.600 μs |         - |       14336 B |
| ReleaseSavepoint                        |     3,654.060 μs |     1,123.878 μs |     291.8674 μs |   3,554.500 μs |         - |        1848 B |
| NestedSavepointFlow                     |    26,909.840 μs |     5,958.642 μs |   1,547.4404 μs |  27,337.600 μs |         - |       16264 B |
| TransactionCommit                       |    23,067.900 μs |     5,514.774 μs |     853.4174 μs |  23,308.800 μs |         - |       12720 B |
| TransactionRollback                     |    15,711.825 μs |     3,023.411 μs |     467.8762 μs |  15,814.000 μs |         - |       12776 B |
| TransactionalUpdateDeleteCommit         |    35,527.275 μs |    12,705.575 μs |   1,966.2018 μs |  35,897.250 μs |         - |       17680 B |
| ParameterTransactionCommit              |    28,108.920 μs |     5,715.666 μs |   1,484.3404 μs |  28,729.800 μs |         - |       99856 B |
| ParameterTransactionRollback            |    24,075.800 μs |     4,828.561 μs |   1,253.9619 μs |  23,437.500 μs |         - |       35680 B |
| TempTableRollback                       |     6,621.140 μs |     1,720.722 μs |     446.8661 μs |   6,528.900 μs |         - |        6544 B |

Benchmarks with issues:
  Npgsql_Testcontainers_Benchmarks.SequenceInsertExpression: Full-PreProvisioned(InvocationCount=1, IterationCount=5, LaunchCount=1, RunStrategy=Throughput, UnrollFactor=1, WarmupCount=1)
