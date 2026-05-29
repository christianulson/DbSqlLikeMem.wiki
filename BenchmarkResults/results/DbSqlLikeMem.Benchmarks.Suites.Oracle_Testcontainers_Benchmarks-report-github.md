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
| Method                                  | Mean [μs]        | Error [μs]       | StdDev [μs]     | Median [μs]       | Gen0      | Gen1      | Allocated [B] |
|---------------------------------------- |-----------------:|-----------------:|----------------:|------------------:|----------:|----------:|--------------:|
| CteSimple                               |     2,001.725 μs |     1,098.387 μs |     169.9766 μs |     1,978.0500 μs |         - |         - |      138960 B |
| SelectCteSimple                         |     1,871.440 μs |     1,924.722 μs |     499.8443 μs |     1,665.4000 μs |         - |         - |      138960 B |
| WindowRowNumber                         |     1,938.540 μs |       690.602 μs |     179.3472 μs |     1,929.5000 μs |         - |         - |      140360 B |
| WindowLag                               |     2,136.510 μs |       772.890 μs |     200.7170 μs |     2,183.3500 μs |         - |         - |      139824 B |
| SelectExistsPredicate                   |     2,166.420 μs |     1,086.806 μs |     282.2400 μs |     1,998.8000 μs |         - |         - |      140760 B |
| SelectNotExistsPredicate                |     3,341.420 μs |     1,657.207 μs |     430.3714 μs |     3,533.1000 μs |         - |         - |      140624 B |
| SelectLeftJoinAntiJoin                  |     2,234.860 μs |     1,068.957 μs |     277.6046 μs |     2,248.2000 μs |         - |         - |      140616 B |
| SelectCorrelatedCount                   |     2,665.440 μs |     1,452.473 μs |     377.2026 μs |     2,722.0000 μs |         - |         - |      142216 B |
| SelectScalarCaseMatrix                  |     2,131.280 μs |     1,131.258 μs |     293.7840 μs |     2,167.6000 μs |         - |         - |      169648 B |
| GroupByHaving                           |     5,833.700 μs |       903.505 μs |     234.6374 μs |     5,878.3000 μs |         - |         - |      140048 B |
| SelectGroupByHaving                     |     2,098.400 μs |       678.780 μs |     176.2771 μs |     2,120.9000 μs |         - |         - |      140048 B |
| UnionAllProjection                      |     1,786.840 μs |     1,210.460 μs |     314.3527 μs |     1,927.5000 μs |         - |         - |      139856 B |
| SelectUnionAllProjection                |     1,559.125 μs |       693.710 μs |     107.3525 μs |     1,573.9000 μs |         - |         - |      139856 B |
| UnionDistinctProjection                 |     3,065.275 μs |     3,418.961 μs |     529.0880 μs |     3,075.5000 μs |         - |         - |      139984 B |
| SelectUnionDistinctProjection           |     5,453.590 μs |     5,497.771 μs |   1,427.7536 μs |     5,784.6500 μs |         - |         - |      139984 B |
| DistinctProjection                      |     2,618.020 μs |     1,021.831 μs |     265.3662 μs |     2,563.9000 μs |         - |         - |      139016 B |
| SelectDistinctProjection                |     3,904.290 μs |     1,678.346 μs |     435.8612 μs |     3,948.6500 μs |         - |         - |      139016 B |
| MultiJoinAggregate                      |     4,405.910 μs |     1,179.923 μs |     306.4222 μs |     4,386.3500 μs |         - |         - |      142696 B |
| SelectMultiJoinAggregate                |     2,508.100 μs |       854.143 μs |     221.8183 μs |     2,575.6000 μs |         - |         - |      142696 B |
| SelectScalarSubquery                    |     1,764.170 μs |       684.823 μs |     177.8463 μs |     1,674.7500 μs |         - |         - |      139760 B |
| SelectInSubquery                        |     1,733.175 μs |       840.359 μs |     130.0465 μs |     1,728.5000 μs |         - |         - |      140680 B |
| SelectNotInSubquery                     |     2,133.800 μs |       480.294 μs |      74.3261 μs |     2,123.2500 μs |         - |         - |      140536 B |
| SelectBetweenLikeOrderByMatrix          |     4,663.000 μs |     1,688.860 μs |     438.5916 μs |     4,562.6000 μs |         - |         - |      147080 B |
| CrossApplyProjection                    |     1,923.440 μs |       777.879 μs |     202.0128 μs |     1,817.2000 μs |         - |         - |      142336 B |
| SelectCrossApplyProjection              |     2,210.460 μs |     1,149.177 μs |     298.4376 μs |     2,094.1000 μs |         - |         - |      142336 B |
| OuterApplyProjection                    |     2,371.680 μs |       450.719 μs |     117.0502 μs |     2,357.3000 μs |         - |         - |      142504 B |
| SelectOuterApplyProjection              |     3,449.900 μs |       940.953 μs |     244.3624 μs |     3,562.0000 μs |         - |         - |      142504 B |
| PagedNameProjection                     |     1,914.050 μs |       550.188 μs |      85.1422 μs |     1,941.5500 μs |         - |         - |      147224 B |
| SelectPagedNameProjection               |     3,285.870 μs |     1,597.243 μs |     414.7990 μs |     3,242.1500 μs |         - |         - |      147224 B |
| ParseSimpleSelect                       |        11.450 μs |        19.015 μs |       4.9381 μs |        10.4500 μs |         - |         - |         360 B |
| ParseComplexJoin                        |        20.010 μs |        24.199 μs |       6.2843 μs |        17.2500 μs |         - |         - |        2184 B |
| ParseInsertReturning                    |        12.600 μs |        19.957 μs |       5.1827 μs |        10.0000 μs |         - |         - |        1040 B |
| ParseOnConflictDoUpdate                 |        11.030 μs |        13.850 μs |       3.5968 μs |         9.3500 μs |         - |         - |        1616 B |
| ParseAutoDialectTopLimitFetch           |         3.825 μs |         6.139 μs |       0.9500 μs |         3.8000 μs |         - |         - |         648 B |
| PivotCount                              |     2,391.070 μs |     1,139.208 μs |     295.8488 μs |     2,540.0500 μs |         - |         - |      139408 B |
| SelectPivotCount                        |     2,692.180 μs |       850.081 μs |     220.7634 μs |     2,650.8000 μs |         - |         - |      139408 B |
| ReturningInsert                         |   213,825.850 μs |   320,004.489 μs |  83,104.1497 μs |   176,836.8500 μs |         - |         - |      159504 B |
| BatchReturningInsert                    |   221,682.060 μs |   366,049.327 μs |  95,061.8481 μs |   159,779.9000 μs |         - |         - |      159504 B |
| ReturningUpdate                         |   208,415.060 μs |   284,066.640 μs |  73,771.2043 μs |   177,524.1000 μs |         - |         - |      166704 B |
| MergeBasic                              |   271,523.920 μs |   493,570.050 μs | 128,178.5748 μs |   201,550.7000 μs |         - |         - |      168544 B |
| RelationalComposite                     |    32,981.200 μs |     6,764.490 μs |   1,756.7165 μs |    33,374.0000 μs |         - |         - |     2549768 B |
| SelectRelationalComposite               |    34,660.000 μs |    14,155.081 μs |   2,190.5145 μs |    35,617.4000 μs |         - |         - |     2549768 B |
| SelectApplyProjection                   |     3,059.980 μs |       875.353 μs |     227.3263 μs |     2,941.3000 μs |         - |         - |      283160 B |
| SelectWindowFunctions                   |     7,846.610 μs |     7,466.448 μs |   1,939.0129 μs |     8,002.2500 μs |         - |         - |      419176 B |
| SelectScalarSubqueryCaseMatrix          |     3,170.500 μs |     1,442.461 μs |     374.6025 μs |     3,030.1000 μs |         - |         - |      169648 B |
| SelectRangeAndPivot                     |   109,080.350 μs |    14,305.879 μs |   2,213.8506 μs |   108,734.8500 μs |         - |         - |      360552 B |
| InListPredicate                         |     2,078.380 μs |       785.505 μs |     203.9932 μs |     2,078.0000 μs |         - |         - |      140392 B |
| BetweenPredicate                        |     3,270.670 μs |     1,939.525 μs |     503.6885 μs |     3,169.3500 μs |         - |         - |      140136 B |
| LikePredicate                           |     2,828.280 μs |     1,595.200 μs |     414.2685 μs |     3,015.7000 μs |         - |         - |      140184 B |
| NotLikePredicate                        |    12,342.300 μs |    15,210.835 μs |   3,950.2055 μs |    11,804.3000 μs |         - |         - |      140680 B |
| NotEqualPredicate                       |     2,199.980 μs |     1,197.668 μs |     311.0305 μs |     2,247.5000 μs |         - |         - |      140648 B |
| EqualPredicate                          |     1,759.075 μs |       875.334 μs |     135.4589 μs |     1,783.6500 μs |         - |         - |      140176 B |
| GreaterThanPredicate                    |     1,829.660 μs |       696.525 μs |     180.8853 μs |     1,763.5000 μs |         - |         - |      139936 B |
| LessThanPredicate                       |     2,554.440 μs |     1,271.480 μs |     330.1993 μs |     2,344.4000 μs |         - |         - |      139936 B |
| GreaterThanOrEqualPredicate             |     2,660.470 μs |       834.913 μs |     216.8242 μs |     2,681.6500 μs |         - |         - |      140096 B |
| LessThanOrEqualPredicate                |     3,259.925 μs |       489.931 μs |      75.8173 μs |     3,238.0500 μs |         - |         - |      140096 B |
| NotInSubqueryNull                       |     2,206.610 μs |     1,038.326 μs |     269.6501 μs |     2,095.3500 μs |         - |         - |        7040 B |
| SelectInListPredicate                   |     2,578.800 μs |     1,825.356 μs |     282.4758 μs |     2,647.1000 μs |         - |         - |      140392 B |
| SelectBetweenPredicate                  |     2,239.920 μs |     1,089.570 μs |     282.9579 μs |     2,247.3000 μs |         - |         - |      140136 B |
| SelectLikePredicate                     |     2,342.760 μs |     1,004.244 μs |     260.7990 μs |     2,244.8000 μs |         - |         - |      140184 B |
| SelectNotLikePredicate                  |     1,911.180 μs |     1,071.911 μs |     278.3718 μs |     1,817.5000 μs |         - |         - |      140680 B |
| SelectNotEqualPredicate                 |     2,599.075 μs |     1,034.472 μs |     160.0857 μs |     2,664.9500 μs |         - |         - |      140648 B |
| SelectEqualPredicate                    |     2,112.220 μs |       322.490 μs |      83.7497 μs |     2,129.5000 μs |         - |         - |      140176 B |
| SelectGreaterThanPredicate              |     2,069.900 μs |       857.761 μs |     222.7579 μs |     1,969.3000 μs |         - |         - |      139936 B |
| SelectLessThanPredicate                 |     2,815.040 μs |     1,179.562 μs |     306.3285 μs |     2,785.5000 μs |         - |         - |      139936 B |
| SelectGreaterThanOrEqualPredicate       |     2,101.340 μs |       530.617 μs |     137.7996 μs |     2,102.8000 μs |         - |         - |      140096 B |
| SelectLessThanOrEqualPredicate          |     2,243.650 μs |     1,164.660 μs |     302.4586 μs |     2,418.1500 μs |         - |         - |      140096 B |
| SelectNotInSubqueryNull                 |     2,490.740 μs |     1,245.660 μs |     323.4940 μs |     2,425.7000 μs |         - |         - |        7040 B |
| SelectBetweenLikeOrderBy                |     1,973.050 μs |       937.403 μs |     145.0642 μs |     1,989.7500 μs |         - |         - |      147080 B |
| CteMaterializedHint                     |         6.760 μs |        12.994 μs |       3.3746 μs |         7.0000 μs |         - |         - |             - |
| SelectCteMaterializedHint               |         6.320 μs |         8.093 μs |       2.1017 μs |         7.2000 μs |         - |         - |             - |
| DistinctOnProjection                    |         8.500 μs |        21.675 μs |       5.6289 μs |         7.5000 μs |         - |         - |             - |
| SelectDistinctOnProjection              |         5.520 μs |         7.273 μs |       1.8887 μs |         4.6000 μs |         - |         - |             - |
| OrderByNameMatrix                       |     2,181.120 μs |     1,100.306 μs |     285.7460 μs |     2,146.9000 μs |         - |         - |      149800 B |
| SelectOrderByName                       |     2,258.175 μs |       962.233 μs |     148.9066 μs |     2,229.5500 μs |         - |         - |      149800 B |
| SelectOrderByNameMatrix                 |     2,162.400 μs |       947.120 μs |     146.5679 μs |     2,224.0000 μs |         - |         - |      149800 B |
| OrderByOrdinalMatrix                    |     2,443.100 μs |       974.272 μs |     150.7697 μs |     2,444.5500 μs |         - |         - |      154288 B |
| SelectOrderByOrdinal                    |     2,170.080 μs |     1,735.072 μs |     450.5928 μs |     1,909.9000 μs |         - |         - |      154288 B |
| SelectOrderByOrdinalMatrix              |     2,599.920 μs |     1,129.767 μs |     293.3969 μs |     2,627.7000 μs |         - |         - |      154288 B |
| OrderByNameDescendingMatrix             |     2,484.000 μs |     1,010.119 μs |     262.3247 μs |     2,453.6000 μs |         - |         - |      149816 B |
| SelectOrderByNameDescending             |     1,891.275 μs |     1,187.114 μs |     183.7072 μs |     1,937.9000 μs |         - |         - |      149816 B |
| SelectOrderByNameDescendingMatrix       |     2,726.160 μs |     1,022.275 μs |     265.4815 μs |     2,716.7000 μs |         - |         - |      149816 B |
| NamePaginationMatrix                    |     2,663.260 μs |     1,175.820 μs |     305.3567 μs |     2,868.7000 μs |         - |         - |      150232 B |
| SelectNamePaginationMatrix              |     2,146.570 μs |     1,016.349 μs |     263.9425 μs |     2,060.7500 μs |         - |         - |      150232 B |
| GroupByNameInitialMatrix                |     3,221.775 μs |     1,026.119 μs |     158.7930 μs |     3,277.6000 μs |         - |         - |      194328 B |
| SelectGroupByNameInitialMatrix          |     2,318.640 μs |       876.500 μs |     227.6241 μs |     2,349.8000 μs |         - |         - |      194328 B |
| GroupByNameHavingMatrix                 |     2,011.150 μs |       505.569 μs |      78.2374 μs |     2,022.3500 μs |         - |         - |      150000 B |
| SelectGroupByNameHaving                 |     2,432.200 μs |     2,049.000 μs |     317.0851 μs |     2,556.0000 μs |         - |         - |      150000 B |
| SelectGroupByNameHavingMatrix           |     2,536.100 μs |     1,115.994 μs |     289.8201 μs |     2,551.6000 μs |         - |         - |      150000 B |
| GroupByOrdinalMatrix                    |         5.525 μs |        13.773 μs |       2.1313 μs |         6.4500 μs |         - |         - |             - |
| SelectGroupByOrdinal                    |        12.020 μs |         7.404 μs |       1.9228 μs |        12.3000 μs |         - |         - |             - |
| SelectGroupByOrdinalMatrix              |         6.540 μs |        16.165 μs |       4.1980 μs |         4.5000 μs |         - |         - |             - |
| DistinctOrderByOrdinalMatrix            |     2,207.875 μs |       884.225 μs |     136.8348 μs |     2,237.4000 μs |         - |         - |      153224 B |
| SelectDistinctOrderByOrdinal            |     2,211.125 μs |       603.269 μs |      93.3565 μs |     2,221.9000 μs |         - |         - |      153224 B |
| SelectDistinctOrderByOrdinalMatrix      |     1,988.340 μs |     1,309.714 μs |     340.1286 μs |     1,951.4000 μs |         - |         - |      153224 B |
| DistinctLikeOrderByOrdinalMatrix        |     2,298.740 μs |     1,844.940 μs |     479.1251 μs |     2,163.2000 μs |         - |         - |      150584 B |
| SelectDistinctLikeOrderByOrdinal        |     2,917.120 μs |     1,915.677 μs |     497.4953 μs |     3,090.0000 μs |         - |         - |      150584 B |
| SelectDistinctLikeOrderByOrdinalMatrix  |     2,334.750 μs |       230.922 μs |      35.7354 μs |     2,338.7000 μs |         - |         - |      150584 B |
| JoinTypedExpressionMatrix               |     3,048.420 μs |     1,397.747 μs |     362.9906 μs |     3,100.1000 μs |         - |         - |      192448 B |
| JoinNullAggregateMatrix                 |     5,092.720 μs |     3,023.914 μs |     785.3009 μs |     4,971.4000 μs |         - |         - |      195400 B |
| JoinCastNullMatrix                      |     2,946.040 μs |       890.878 μs |     231.3581 μs |     2,923.0000 μs |         - |         - |      202912 B |
| JoinCastTextComparisonMatrix            |     3,404.490 μs |     1,018.021 μs |     264.3768 μs |     3,326.0500 μs |         - |         - |      203248 B |
| JoinHavingCastMatrix                    |     3,109.780 μs |       604.125 μs |     156.8893 μs |     3,029.6000 μs |         - |         - |      168608 B |
| JoinLengthNumericMatrix                 |     4,097.450 μs |     4,392.326 μs |     679.7173 μs |     3,881.4000 μs |         - |         - |      209520 B |
| JoinTextCaseLengthMatrix                |     3,496.130 μs |     1,472.389 μs |     382.3747 μs |     3,297.6500 μs |         - |         - |      211080 B |
| JoinDistinctCaseMatrix                  |     1,893.550 μs |       430.347 μs |      66.5967 μs |     1,889.7500 μs |         - |         - |      176416 B |
| JoinDistinctHavingMatrix                |     2,280.400 μs |     1,102.055 μs |     286.2002 μs |     2,232.7000 μs |         - |         - |      167256 B |
| SelectJoinTypedExpressionMatrix         |     9,062.140 μs |     2,746.191 μs |     713.1770 μs |     9,184.4000 μs |         - |         - |      192448 B |
| SelectJoinNullAggregateMatrix           |     3,047.925 μs |       717.826 μs |     111.0844 μs |     3,043.9000 μs |         - |         - |      195400 B |
| SelectJoinCastNullMatrix                |     3,177.925 μs |     1,541.183 μs |     238.4998 μs |     3,166.6500 μs |         - |         - |      202912 B |
| SelectJoinCastTextComparisonMatrix      |     3,087.125 μs |       920.848 μs |     142.5023 μs |     3,117.0500 μs |         - |         - |      203248 B |
| SelectJoinHavingCastMatrix              |     9,710.370 μs |     3,918.510 μs |   1,017.6247 μs |     9,789.6500 μs |         - |         - |      168608 B |
| SelectJoinLengthNumericMatrix           |     3,468.530 μs |       888.235 μs |     230.6718 μs |     3,576.5500 μs |         - |         - |      209520 B |
| SelectJoinTextCaseLengthMatrix          |     2,686.520 μs |     1,098.365 μs |     285.2420 μs |     2,606.9000 μs |         - |         - |      211080 B |
| SelectJoinDistinctCaseMatrix            |     2,408.420 μs |       849.837 μs |     220.7001 μs |     2,490.0000 μs |         - |         - |      176416 B |
| SelectJoinDistinctHavingMatrix          |     2,177.500 μs |       586.273 μs |     152.2533 μs |     2,198.8000 μs |         - |         - |      167256 B |
| SelectJoinTemporalMatrix                |     2,500.060 μs |     1,115.485 μs |     289.6879 μs |     2,448.3000 μs |         - |         - |      178600 B |
| SelectJoinWindowMatrix                  |     2,437.330 μs |     1,208.764 μs |     313.9121 μs |     2,565.3500 μs |         - |         - |      165824 B |
| SelectJoinWindowTemporalMatrix          |     2,491.250 μs |       657.640 μs |     101.7705 μs |     2,462.2000 μs |         - |         - |      181328 B |
| SelectJoinWindowAggregateTemporalMatrix |     3,703.830 μs |       794.320 μs |     206.2825 μs |     3,790.1500 μs |         - |         - |      190576 B |
| StringSplitProjection                   |         1.050 μs |         3.749 μs |       0.5802 μs |         0.8500 μs |         - |         - |             - |
| SelectStringSplitFunction               |         3.020 μs |         8.193 μs |       2.1277 μs |         2.3000 μs |         - |         - |             - |
| ForJsonPathProjection                   |         2.100 μs |         5.074 μs |       0.7853 μs |         1.8000 μs |         - |         - |             - |
| SelectForJsonPath                       |         6.100 μs |        14.538 μs |       3.7756 μs |         6.4000 μs |         - |         - |             - |
| JoinWindowTemporalMatrix                |     4,040.460 μs |     1,223.160 μs |     317.6507 μs |     3,964.5000 μs |         - |         - |      181328 B |
| JoinTemporalMatrix                      |     7,685.020 μs |     3,846.900 μs |     999.0278 μs |     7,949.0000 μs |         - |         - |      178600 B |
| JoinWindowMatrix                        |     2,056.960 μs |       924.345 μs |     240.0494 μs |     2,071.4000 μs |         - |         - |      165824 B |
| JoinWindowAggregateTemporalMatrix       |     2,633.460 μs |       575.686 μs |     149.5039 μs |     2,676.7000 μs |         - |         - |      190576 B |
| ApplyTemporalComposite                  |    20,695.240 μs |    10,759.418 μs |   2,794.1866 μs |    19,390.1000 μs |         - |         - |      461128 B |
| SelectApplyTemporalComposite            |    11,280.750 μs |     2,201.748 μs |     571.7870 μs |    11,409.3500 μs |         - |         - |      461128 B |
| ApplyWindowTemporalComposite            |     7,834.600 μs |     1,885.815 μs |     489.7402 μs |     7,832.9000 μs |         - |         - |      627784 B |
| SelectApplyWindowTemporalComposite      |    16,892.240 μs |     3,891.067 μs |   1,010.4977 μs |    16,722.1000 μs |         - |         - |      627784 B |
| PartitionPruningSelect                  |     1,422.540 μs |     1,203.904 μs |     312.6501 μs |     1,291.5000 μs |         - |         - |      140592 B |
| SelectPartitionPruning                  |     1,850.040 μs |       474.856 μs |     123.3186 μs |     1,881.1000 μs |         - |         - |      140592 B |
| WindowLead                              |     2,063.575 μs |     1,196.395 μs |     185.1434 μs |     2,055.6500 μs |         - |         - |      139840 B |
| WindowRankDenseRank                     |       185.880 μs |       157.997 μs |      41.0314 μs |       164.4000 μs |         - |         - |        8520 B |
| WindowFirstLastValue                    |        98.725 μs |       137.400 μs |      21.2629 μs |       102.0500 μs |         - |         - |        5608 B |
| WindowNtile                             |       150.175 μs |       102.154 μs |      15.8085 μs |       149.8000 μs |         - |         - |        4112 B |
| WindowPercentRankCumeDist               |        69.450 μs |        56.440 μs |       8.7342 μs |        68.2000 μs |         - |         - |        4968 B |
| WindowNthValue                          |       164.300 μs |        48.651 μs |       7.5288 μs |       161.6000 μs |         - |         - |        4248 B |
| SelectWindowRankDenseRank               |       145.030 μs |       214.093 μs |      55.5993 μs |       118.5500 μs |         - |         - |        6224 B |
| SelectWindowFirstLastValue              |       199.775 μs |       237.901 μs |      36.8154 μs |       212.3000 μs |         - |         - |        4584 B |
| SelectWindowNtile                       |       122.275 μs |       142.241 μs |      22.0120 μs |       123.4500 μs |         - |         - |        5712 B |
| SelectWindowPercentRankCumeDist         |       121.150 μs |        49.511 μs |       7.6618 μs |       123.4000 μs |         - |         - |        8320 B |
| SelectWindowNthValue                    |       196.675 μs |       234.419 μs |      36.2766 μs |       195.1500 μs |         - |         - |        5272 B |
| InsertBatch10                           |   306,845.240 μs |   394,907.784 μs | 102,556.2975 μs |   264,555.5000 μs |         - |         - |      196600 B |
| BatchInsert10                           |   271,269.510 μs |   610,318.070 μs | 158,497.6649 μs |   184,277.2500 μs |         - |         - |      161552 B |
| BatchInsert100                          |   362,775.520 μs |   811,035.669 μs | 210,623.3883 μs |   292,353.7000 μs |         - |         - |      190592 B |
| BatchMixedReadWrite                     |   320,119.580 μs |   472,271.641 μs | 122,647.4457 μs |   359,869.8000 μs |         - |         - |      167080 B |
| BatchScalar                             |   326,539.190 μs |   660,270.188 μs | 171,470.0715 μs |   368,547.2500 μs |         - |         - |      301624 B |
| BatchNonQuery                           |   291,208.920 μs |   435,610.012 μs | 113,126.5370 μs |   344,403.3000 μs |         - |         - |      170592 B |
| BatchReaderMultiResult                  |   264,456.790 μs |   384,019.143 μs |  99,728.5522 μs |   319,829.6500 μs |         - |         - |      300528 B |
| BatchTransactionControl                 |   255,592.860 μs |   438,915.990 μs | 113,985.0891 μs |   292,609.4000 μs |         - |         - |       25448 B |
| ParseMultiStatementBatch                |        19.250 μs |        11.192 μs |       1.7321 μs |        19.7500 μs |         - |         - |        2488 B |
| RowCountInBatch                         |   258,494.590 μs |   353,085.390 μs |  91,695.1546 μs |   293,941.9500 μs |         - |         - |      162560 B |
| BatchRowCountInBatch                    |   249,788.340 μs |   343,970.451 μs |  89,328.0340 μs |   285,810.5000 μs |         - |         - |      162560 B |
| RowCountAfterInsert                     |   239,401.760 μs |   385,515.117 μs | 100,117.0519 μs |   282,589.0000 μs |         - |         - |       20576 B |
| RowCountAfterUpdate                     |   211,885.510 μs |   293,739.135 μs |  76,283.1207 μs |   247,597.4500 μs |         - |         - |       28752 B |
| RowCountAfterSelect                     |     4,461.760 μs |     2,470.783 μs |     641.6546 μs |     4,173.8000 μs |         - |         - |       19928 B |
| ConnectionOpen                          |    55,956.750 μs |     7,188.423 μs |   1,112.4165 μs |    55,990.9000 μs |         - |         - |     1284896 B |
| CreateSchema                            |    56,984.850 μs |    15,934.190 μs |   2,465.8336 μs |    56,007.4000 μs |         - |         - |       13496 B |
| CreateTable                             |    55,761.475 μs |     3,051.746 μs |     472.2610 μs |    55,791.9000 μs |         - |         - |       13496 B |
| InsertSingle                            |   221,706.060 μs |   379,113.168 μs |  98,454.4861 μs |   156,676.7000 μs |         - |         - |      159504 B |
| InsertCustomStartId                     |   241,362.580 μs |   307,899.687 μs |  79,960.5711 μs |   202,450.7000 μs |         - |         - |      304736 B |
| InsertDefaultColumns                    |   204,372.080 μs |   305,491.137 μs |  79,335.0784 μs |   176,664.7000 μs |         - |         - |      198176 B |
| InsertNullableColumns                   |    89,330.675 μs |    50,810.106 μs |   7,862.9202 μs |    86,574.3500 μs |         - |         - |      192320 B |
| InsertNotNullWithoutDefault             |    87,512.080 μs |    89,948.633 μs |  23,359.3744 μs |    92,955.0000 μs |         - |         - |      250368 B |
| CheckConstraintsValidInsert             |   115,775.680 μs |   104,066.782 μs |  27,025.8129 μs |   121,263.4000 μs |         - |         - |      193920 B |
| CheckConstraintsInvalidInsert           |   117,455.625 μs |   107,151.478 μs |  16,581.8098 μs |   119,617.3000 μs |         - |         - |      396688 B |
| CheckConstraintsInvalidUpdate           |   126,448.600 μs |    91,719.904 μs |  23,819.3679 μs |   134,503.0000 μs |         - |         - |      426256 B |
| InsertBatch100                          | 1,211,014.200 μs |   874,521.996 μs | 227,110.5856 μs | 1,202,052.2000 μs |         - |         - |      571816 B |
| InsertBatch100Parallel                  | 1,762,220.400 μs | 3,214,173.698 μs | 834,710.7040 μs | 1,414,187.8000 μs | 2000.0000 | 1000.0000 |    61934512 B |
| SelectByPk                              |     1,581.650 μs |       783.205 μs |     121.2019 μs |     1,581.9500 μs |         - |         - |      139464 B |
| SelectJoin                              |     1,769.600 μs |       764.519 μs |     118.3102 μs |     1,781.7000 μs |         - |         - |      139736 B |
| SelectJoinCount                         |     2,183.170 μs |       610.063 μs |     158.4313 μs |     2,213.9500 μs |         - |         - |      139736 B |
| AllRowsCount                            |    13,804.260 μs |     3,319.091 μs |     861.9574 μs |    14,075.9000 μs |         - |         - |       27816 B |
| SelectAllRowsCount                      |    12,467.660 μs |     3,979.402 μs |   1,033.4380 μs |    11,928.0000 μs |         - |         - |       27816 B |
| AllRowsSnapshot                         |    10,582.430 μs |     1,953.606 μs |     507.3453 μs |    10,370.2500 μs |         - |         - |      146832 B |
| SelectAllRowsSnapshot                   |    13,114.380 μs |     6,361.605 μs |   1,652.0887 μs |    12,235.4000 μs |         - |         - |      146832 B |
| UpdateByPk                              |   250,203.040 μs |   375,384.062 μs |  97,486.0491 μs |   306,156.0000 μs |         - |         - |      166704 B |
| UpdateDeleteRoundTrip                   |   314,904.725 μs |   373,164.469 μs |  57,747.6146 μs |   327,886.1500 μs |         - |         - |      308192 B |
| ParameterUpdateDeleteRoundTrip          |   224,644.550 μs |   395,394.062 μs |  61,187.6686 μs |   220,259.8500 μs |         - |         - |      308192 B |
| DeleteByPk                              |   240,490.000 μs |   338,807.874 μs |  87,987.3291 μs |   295,708.3000 μs |         - |         - |      167112 B |
| ParameterProjection                     |    59,781.740 μs |     8,400.735 μs |   2,181.6441 μs |    60,225.8000 μs |         - |         - |      203776 B |
| ParameterInsertSingle                   |   214,179.160 μs |   289,623.201 μs |  75,214.2258 μs |   246,022.3000 μs |         - |         - |      191880 B |
| ParameterInsertRoundTrip                |   226,338.040 μs |   292,675.012 μs |  76,006.7713 μs |   174,081.6000 μs |         - |         - |      307312 B |
| ParameterInsertNullRoundTrip            |   229,793.720 μs |   479,819.003 μs | 124,607.4716 μs |   151,116.8000 μs |         - |         - |       80200 B |
| ParameterSelectByNameMatrix             |     3,104.140 μs |       982.243 μs |     255.0854 μs |     2,972.5000 μs |         - |         - |      158912 B |
| ParameterSelectByIdMatrix               |     3,229.580 μs |       697.307 μs |     181.0884 μs |     3,212.4000 μs |         - |         - |      159096 B |
| ParameterRoundTripMatrix                |   190,717.700 μs |   267,393.362 μs |  69,441.2071 μs |   152,901.4000 μs |         - |         - |       89728 B |
| ParameterTypeMatrix                     |    59,775.560 μs |    26,303.749 μs |   6,831.0000 μs |    57,322.6000 μs |         - |         - |      236328 B |
| ParameterDateCurrencyMatrix             |    54,527.040 μs |    13,946.158 μs |   3,621.7730 μs |    54,401.3000 μs |         - |         - |      182656 B |
| SelectParameterByName                   |     2,019.125 μs |       633.714 μs |      98.0679 μs |     2,013.5500 μs |         - |         - |      158912 B |
| SelectParameterById                     |     2,396.550 μs |       747.173 μs |     194.0386 μs |     2,471.0500 μs |         - |         - |      159096 B |
| SelectParameterRoundTripMatrix          |   220,189.950 μs |   324,511.831 μs |  84,274.6920 μs |   257,881.8500 μs |         - |         - |       89728 B |
| SelectParameterTypeMatrix               |    57,067.740 μs |    20,768.528 μs |   5,393.5207 μs |    56,469.9000 μs |         - |         - |      236328 B |
| SelectParameterDateCurrencyMatrix       |    68,399.780 μs |    38,536.773 μs |  10,007.8776 μs |    62,419.4000 μs |         - |         - |      182656 B |
| TypedFieldStorageMatrix                 |   256,626.660 μs |   326,254.628 μs |  84,727.2909 μs |   210,351.7000 μs |         - |         - |      438528 B |
| TypedFieldFunctionMatrix                |   233,631.400 μs |   310,325.870 μs |  80,590.6431 μs |   215,233.5000 μs |         - |         - |      248344 B |
| TypedFieldCalculationMatrix             |   228,686.980 μs |   275,152.908 μs |  71,456.3366 μs |   200,436.7000 μs |         - |         - |      243672 B |
| TypedFieldAndFunctionBlend              |   341,078.910 μs |   571,808.800 μs | 148,496.9299 μs |   258,685.5500 μs |         - |         - |     1688696 B |
| TypedFieldCompoundPredicateMatrix       |   220,115.620 μs |   324,859.181 μs |  84,364.8979 μs |   178,199.2000 μs |         - |         - |      168896 B |
| TypedFieldCastCalculationMatrix         |   237,338.460 μs |   392,041.430 μs | 101,811.9147 μs |   177,205.6000 μs |         - |         - |      244304 B |
| CastCalculationMatrix                   |   255,098.300 μs |   324,789.914 μs |  84,346.9094 μs |   291,920.8000 μs |         - |         - |      244304 B |
| TypedFieldNullComparisonMatrix          |   205,785.960 μs |   309,770.828 μs |  80,446.5006 μs |   152,766.2000 μs |         - |         - |      233144 B |
| NullComparisonMatrix                    |   230,868.680 μs |   343,124.258 μs |  89,108.2803 μs |   188,841.2000 μs |         - |         - |      233144 B |
| TypedFieldTextLengthMatrix              |   209,224.870 μs |   307,187.722 μs |  79,775.6760 μs |   154,559.8500 μs |         - |         - |      236952 B |
| TextLengthMatrix                        |   220,949.420 μs |   394,418.295 μs | 102,429.1788 μs |   148,488.8000 μs |         - |         - |      236952 B |
| TypedFieldTextCaseMatrix                |   251,225.500 μs |   315,317.920 μs |  81,887.0627 μs |   305,316.6000 μs |         - |         - |      255920 B |
| TextCaseMatrix                          |   214,653.760 μs |   295,433.870 μs |  76,723.2380 μs |   164,465.7000 μs |         - |         - |      255920 B |
| TypedFieldPredicateMatrix               |   240,508.390 μs |   348,027.133 μs |  90,381.5415 μs |   182,073.1500 μs |         - |         - |      216488 B |
| StoredProcedureCall                     |         7.975 μs |         5.071 μs |       0.7848 μs |         7.9000 μs |         - |         - |             - |
| SequenceNextValue                       |    28,961.740 μs |    21,177.459 μs |   5,499.7188 μs |    26,171.9000 μs |         - |         - |      286304 B |
| SequenceNextValues                      |    29,965.425 μs |     5,785.549 μs |     895.3201 μs |    29,872.6000 μs |         - |         - |      286304 B |
| SequenceCurrentValue                    |    33,971.990 μs |     6,395.027 μs |   1,660.7682 μs |    34,309.2500 μs |         - |         - |      563008 B |
| SequenceInsertRoundTrip                 |    39,692.550 μs |    29,207.071 μs |   4,519.8266 μs |    38,007.7000 μs |         - |         - |      454840 B |
| SequenceInsertExpression                |   168,397.320 μs |   673,344.467 μs | 174,865.4202 μs |    59,868.9000 μs |         - |         - |       35096 B |
| SequenceSelectProjection                |    22,443.090 μs |     4,773.334 μs |   1,239.6197 μs |    22,571.6500 μs |         - |         - |      148192 B |
| SequenceExpressionFilter                |   255,924.710 μs |   343,387.442 μs |  89,176.6283 μs |   312,460.1500 μs |         - |         - |      304976 B |
| SequenceCaseWhereMatrix                 |    32,615.840 μs |    10,289.013 μs |   2,672.0241 μs |    32,646.6000 μs |         - |         - |      431968 B |
| SequenceTemporalMatrix                  |    28,920.930 μs |     5,298.320 μs |   1,375.9570 μs |    28,369.0500 μs |         - |         - |      432144 B |
| SequenceJoinAggregate                   |    45,526.025 μs |   143,976.114 μs |  22,280.4630 μs |    45,414.6000 μs |         - |         - |       37128 B |
| ExecutionPlan                           |     2,132.500 μs |       717.325 μs |     186.2870 μs |     2,180.3000 μs |         - |         - |      139056 B |
| ExecutionPlanSelect                     |     2,059.040 μs |       761.125 μs |     197.6618 μs |     2,062.5000 μs |         - |         - |      139056 B |
| ExecutionPlanJoin                       |     2,117.920 μs |     1,042.104 μs |     270.6312 μs |     2,053.5000 μs |         - |         - |      139728 B |
| ExecutionPlanDml                        |     6,804.680 μs |     1,634.991 μs |     424.6021 μs |     6,756.7000 μs |         - |         - |        5288 B |
| DebugTraceSelect                        |     2,923.560 μs |     1,538.089 μs |     399.4368 μs |     2,846.8000 μs |         - |         - |      140224 B |
| DebugTraceBatch                         |    20,995.330 μs |     3,355.764 μs |     871.4812 μs |    21,273.8500 μs |         - |         - |       16696 B |
| DebugTraceJson                          |       101.240 μs |        99.863 μs |      25.9340 μs |        95.7000 μs |         - |         - |       17376 B |
| LastExecutionPlansHistory               |     3,667.580 μs |       524.430 μs |     136.1928 μs |     3,644.3000 μs |         - |         - |      277408 B |
| ParseStringAggregateWithinGroup         |        27.775 μs |         5.442 μs |       0.8421 μs |        27.7500 μs |         - |         - |        1144 B |
| Upsert                                  |   250,452.290 μs |   281,231.123 μs |  73,034.8298 μs |   214,898.1500 μs |         - |         - |      168544 B |
| MergeInsertThenUpdate                   |        11.780 μs |         7.538 μs |       1.9575 μs |        12.6000 μs |         - |         - |             - |
| UpsertInsertThenUpdate                  |   237,168.460 μs |   362,686.083 μs |  94,188.4242 μs |   186,075.1000 μs |         - |         - |      306832 B |
| StringAggregate                         |     1,717.650 μs |       657.897 μs |     101.8103 μs |     1,693.1000 μs |         - |         - |      139464 B |
| DateScalar                              |     1,968.900 μs |     2,045.150 μs |     316.4892 μs |     1,959.5000 μs |         - |         - |      138776 B |
| ScalarTemporalMatrix                    |     8,580.610 μs |     2,003.893 μs |     520.4046 μs |     8,735.0500 μs |         - |         - |      692456 B |
| MathFunctions                           |    13,836.350 μs |    13,843.889 μs |   3,595.2139 μs |    14,180.1500 μs |         - |         - |      939376 B |
| MathLogBaseFunction                     |     2,487.500 μs |     1,962.667 μs |     303.7248 μs |     2,411.0000 μs |         - |         - |      139296 B |
| MathLog2Function                        |         2.100 μs |         9.245 μs |       1.4306 μs |         1.7500 μs |         - |         - |             - |
| MathPiFunction                          |        11.975 μs |        19.878 μs |       3.0761 μs |        12.8500 μs |         - |         - |             - |
| MathRandFunction                        |         4.320 μs |         8.310 μs |       2.1580 μs |         3.7000 μs |         - |         - |             - |
| MathRemainderFunction                   |     1,636.520 μs |     2,544.122 μs |     660.7005 μs |     1,398.7000 μs |         - |         - |      139320 B |
| MathTruncFunction                       |     2,953.680 μs |     1,642.173 μs |     426.4671 μs |     3,085.1000 μs |         - |         - |      276672 B |
| MathCotFunction                         |        10.460 μs |        10.058 μs |       2.6121 μs |        10.3000 μs |         - |         - |             - |
| MySqlUtilityMathFunctions               |         4.350 μs |        13.806 μs |       3.5854 μs |         2.3500 μs |         - |         - |             - |
| GreatestLeastModFunctions               |         8.940 μs |        12.509 μs |       3.2485 μs |         8.5000 μs |         - |         - |             - |
| Db2AliasMathFunctions                   |         8.800 μs |        22.734 μs |       3.5180 μs |        10.3000 μs |         - |         - |             - |
| FirebirdAliasMathFunctions              |         2.075 μs |         7.886 μs |       1.2203 μs |         1.7500 μs |         - |         - |             - |
| MathTranscendentalFunctions             |    13,221.340 μs |     2,187.031 μs |     567.9649 μs |    13,421.6000 μs |         - |         - |     1077416 B |
| SqlServerMetadataFunctions              |       355.520 μs |       134.146 μs |      34.8374 μs |       347.9000 μs |         - |         - |       25160 B |
| ScopeIdentity                           |       537.960 μs |       530.850 μs |     137.8600 μs |       533.4000 μs |         - |         - |       24736 B |
| SqlServerSystemFunctions                |       232.470 μs |       114.967 μs |      29.8566 μs |       247.7500 μs |         - |         - |       25072 B |
| SqlServerSpecialFunctions               |       236.770 μs |       217.356 μs |      56.4466 μs |       250.9500 μs |         - |         - |       24808 B |
| SqlServerContextFunctions               |       289.650 μs |       267.251 μs |      41.3574 μs |       300.7000 μs |         - |         - |       24840 B |
| SqlServerTransactionStateFunctions      |       209.675 μs |       128.838 μs |      19.9378 μs |       208.7000 μs |         - |         - |       24888 B |
| SqlServerSessionFunctions               |       370.720 μs |       319.161 μs |      82.8851 μs |       339.5000 μs |         - |         - |       24904 B |
| StringBasicFunctions                    |       208.150 μs |        88.920 μs |      13.7605 μs |       204.2000 μs |         - |         - |       24768 B |
| StringUtilityFunctions                  |       310.475 μs |       112.732 μs |      17.4454 μs |       308.7500 μs |         - |         - |       24856 B |
| StringMetadataFunctions                 |       275.950 μs |       136.637 μs |      21.1447 μs |       275.8500 μs |         - |         - |       24824 B |
| StringEscape                            |         3.100 μs |         5.609 μs |       0.8679 μs |         3.1500 μs |         - |         - |             - |
| Translate                               |         9.060 μs |        18.757 μs |       4.8711 μs |         9.2000 μs |         - |         - |             - |
| FormatMessage                           |         5.840 μs |         7.899 μs |       2.0513 μs |         5.8000 μs |         - |         - |             - |
| IsJson                                  |         7.180 μs |        14.452 μs |       3.7533 μs |         6.9000 μs |         - |         - |             - |
| Format                                  |        11.420 μs |         6.428 μs |       1.6694 μs |        12.1000 μs |         - |         - |             - |
| ParseFamily                             |       250.910 μs |       386.517 μs |     100.3772 μs |       183.7500 μs |         - |         - |       24728 B |
| Soundex                                 |       313.630 μs |       287.444 μs |      74.6482 μs |       349.0500 μs |         - |         - |       24696 B |
| Compression                             |       552.160 μs |       284.038 μs |      73.7637 μs |       524.9000 μs |         - |         - |       24736 B |
| ApproxCountDistinct                     |       320.600 μs |       287.015 μs |      74.5370 μs |       362.6000 μs |         - |         - |       24808 B |
| PercentileAggregateFunctions            |         7.200 μs |         8.550 μs |       2.2204 μs |         7.1000 μs |         - |         - |             - |
| SqlServerAggregateFunctions             |       263.850 μs |       199.431 μs |      30.8621 μs |       264.1000 μs |         - |         - |       24928 B |
| StringAggregateOrdered                  |     2,412.050 μs |     1,006.733 μs |     155.7931 μs |     2,341.9500 μs |         - |         - |      139464 B |
| StringAggregateDistinct                 |     1,422.520 μs |       873.347 μs |     226.8056 μs |     1,358.4000 μs |         - |         - |      139664 B |
| StringAggregateCustomSeparator          |     1,763.025 μs |     1,032.518 μs |     159.7833 μs |     1,812.5500 μs |         - |         - |      139464 B |
| StringAggregateLargeGroup               |     1,744.850 μs |       831.912 μs |     128.7394 μs |     1,751.6000 μs |         - |         - |      139520 B |
| StringAggregateSummaryMatrix            |     7,342.300 μs |     2,436.332 μs |     632.7078 μs |     7,027.0000 μs |         - |         - |      554536 B |
| StringAggregateGroupCaseMatrix          |     6,564.460 μs |     4,067.342 μs |   1,056.2758 μs |     6,269.8000 μs |         - |         - |      644960 B |
| StringAggregationSummaryMatrix          |    10,329.480 μs |     2,395.531 μs |     622.1117 μs |    10,299.6000 μs |         - |         - |      554536 B |
| StringAggregationGroupCaseMatrix        |     7,110.260 μs |     2,426.383 μs |     630.1240 μs |     6,920.1000 μs |         - |         - |      644968 B |
| StringAggregationVariants               |    12,446.920 μs |     3,009.308 μs |     781.5078 μs |    12,649.8000 μs |         - |         - |      695880 B |
| SequenceNextValue                       |    24,274.700 μs |     6,294.030 μs |   1,634.5397 μs |    23,902.0000 μs |         - |         - |      286304 B |
| ParseJsonExtract                        |         9.900 μs |        12.687 μs |       3.2947 μs |        11.4000 μs |         - |         - |         800 B |
| JsonInsertCast                          |     1,498.150 μs |     1,110.686 μs |     171.8799 μs |     1,494.8500 μs |         - |         - |      139072 B |
| JsonInsertCastReturnsNull               |     2,124.560 μs |     2,511.795 μs |     652.3051 μs |     1,745.3000 μs |         - |         - |      139072 B |
| JsonScalarRead                          |     2,194.850 μs |     1,191.930 μs |     184.4525 μs |     2,226.8000 μs |         - |         - |      139104 B |
| JsonPathRead                            |     1,911.650 μs |     1,052.837 μs |     162.9276 μs |     1,926.3500 μs |         - |         - |      139208 B |
| JsonMissingPathRead                     |     1,501.350 μs |     1,411.640 μs |     218.4529 μs |     1,503.9500 μs |         - |         - |      138984 B |
| JsonMissingPathReturnsNull              |     2,444.470 μs |     2,333.067 μs |     605.8901 μs |     2,351.4500 μs |         - |         - |      138984 B |
| JsonQueryRootFragment                   |     2,957.180 μs |     1,774.753 μs |     460.8978 μs |     2,890.9000 μs |         - |         - |      139328 B |
| JsonModifyReplace                       |         2.760 μs |         8.587 μs |       2.2300 μs |         1.6000 μs |         - |         - |             - |
| JsonTypedFieldMatrix                    |   259,142.720 μs |   368,252.676 μs |  95,634.0508 μs |   295,054.2000 μs |         - |         - |      281240 B |
| JsonEachFromArray                       |         2.725 μs |         6.162 μs |       0.9535 μs |         2.5000 μs |         - |         - |             - |
| JsonEachFromObject                      |         7.550 μs |        10.089 μs |       2.6201 μs |         6.7500 μs |         - |         - |             - |
| JsonTreeStructure                       |         5.080 μs |        11.829 μs |       3.0720 μs |         4.4000 μs |         - |         - |             - |
| OpenJsonArray                           |         3.350 μs |         6.894 μs |       1.7903 μs |         3.2500 μs |         - |         - |             - |
| CreateTableWithFK                       |   115,616.580 μs |    12,986.220 μs |   3,372.4802 μs |   115,505.9000 μs |         - |         - |       23448 B |
| CreateTableWithFKInsert                 |   119,832.580 μs |    16,319.209 μs |   4,238.0468 μs |   118,972.0000 μs |         - |         - |       23560 B |
| InsertInTableWithFK                     |   122,619.600 μs |    16,895.006 μs |   2,614.5209 μs |   122,718.8500 μs |         - |         - |       23560 B |
| DropTable                               |    59,432.850 μs |    23,261.052 μs |   3,599.6735 μs |    58,732.0000 μs |         - |         - |       13392 B |
| TempTableCreateAndUse                   |    98,832.050 μs |    63,360.738 μs |  16,454.5825 μs |    91,663.9500 μs |         - |         - |      436880 B |
| TempTableCrossConnectionIsolation       |    57,072.900 μs |    10,587.214 μs |   2,749.4659 μs |    56,742.6000 μs |         - |         - |     1434400 B |
| ResetVolatileData                       |    98,374.675 μs |    13,560.713 μs |   2,098.5353 μs |    99,066.3000 μs |         - |         - |     2566960 B |
| ResetAllVolatileData                    |   121,850.190 μs |    13,030.247 μs |   3,383.9138 μs |   123,536.3500 μs |         - |         - |     2566936 B |
| ConnectionReopenAfterClose              |   136,498.300 μs |     7,534.453 μs |   1,165.9650 μs |   136,836.7500 μs |         - |         - |     2565952 B |
| FluentSchemaBuild                       |         8.525 μs |         4.299 μs |       0.6652 μs |         8.7000 μs |         - |         - |         216 B |
| FluentSeed100                           |        29.840 μs |        51.750 μs |      13.4394 μs |        26.7000 μs |         - |         - |        8576 B |
| FluentSeed1000                          |       154.870 μs |       217.240 μs |      56.4166 μs |       117.2500 μs |         - |         - |       80576 B |
| FluentScenarioCompose                   |        47.080 μs |        56.037 μs |      14.5526 μs |        41.6000 μs |         - |         - |        1856 B |
| SchemaSnapshotExport                    |        20.780 μs |        39.316 μs |      10.2101 μs |        17.1000 μs |         - |         - |         192 B |
| SchemaSnapshotToJson                    |        53.325 μs |        70.963 μs |      10.9816 μs |        57.1000 μs |         - |         - |       16688 B |
| SchemaSnapshotLoadJson                  |        29.140 μs |        28.188 μs |       7.3204 μs |        28.9000 μs |         - |         - |        1024 B |
| SchemaSnapshotApply                     |        34.980 μs |        46.209 μs |      12.0003 μs |        42.1000 μs |         - |         - |         192 B |
| SchemaSnapshotRoundTrip                 |       106.000 μs |       182.961 μs |      47.5143 μs |       106.8000 μs |         - |         - |       17984 B |
| SchemaSnapshotCompare                   |       237.520 μs |       344.290 μs |      89.4110 μs |       283.7000 μs |         - |         - |       21224 B |
| TemporalCurrentTimestamp                |     1,805.250 μs |       925.373 μs |     143.2025 μs |     1,803.1500 μs |         - |         - |      138776 B |
| TemporalDateAdd                         |     1,797.240 μs |     1,960.178 μs |     509.0521 μs |     1,506.1000 μs |         - |         - |      138688 B |
| TemporalNowWhere                        |     2,361.150 μs |       934.067 μs |     144.5480 μs |     2,399.5000 μs |         - |         - |      138960 B |
| TemporalNowOrderBy                      |     3,382.980 μs |     1,164.162 μs |     302.3293 μs |     3,419.7000 μs |         - |         - |      138952 B |
| TemporalFieldMatrix                     |   278,130.020 μs |   358,028.866 μs |  92,978.9598 μs |   339,261.9000 μs |         - |         - |      233552 B |
| TemporalComparisonMatrix                |   239,369.510 μs |   346,189.636 μs |  89,904.3493 μs |   298,584.7500 μs |         - |         - |      243008 B |
| TemporalArithmeticMatrix                |   416,083.400 μs |   782,180.949 μs | 203,129.9090 μs |   366,549.4000 μs |         - |         - |      251656 B |
| TemporalDateTrunc                       |         2.025 μs |         3.782 μs |       0.5852 μs |         2.0000 μs |         - |         - |             - |
| TemporalTimeZoneOffset                  |         2.050 μs |         4.430 μs |       0.6856 μs |         1.8500 μs |         - |         - |             - |
| TemporalFromParts                       |         7.980 μs |         7.434 μs |       1.9305 μs |         8.4000 μs |         - |         - |             - |
| TemporalEndOfMonth                      |         6.175 μs |        10.701 μs |       1.6560 μs |         6.4500 μs |         - |         - |             - |
| TemporalDateDiffBig                     |         9.730 μs |        14.734 μs |       3.8265 μs |        10.8500 μs |         - |         - |             - |
| SavepointCreate                         |     2,367.340 μs |       788.474 μs |     204.7643 μs |     2,462.1000 μs |         - |         - |        3168 B |
| RollbackToSavepoint                     |   228,905.780 μs |   272,054.055 μs |  70,651.5743 μs |   275,963.2000 μs |         - |         - |      159200 B |
| ReleaseSavepoint                        |         8.200 μs |        11.203 μs |       2.9095 μs |         6.4000 μs |         - |         - |             - |
| NestedSavepointFlow                     |   241,719.840 μs |   286,920.255 μs |  74,512.2791 μs |   283,188.0000 μs |         - |         - |      161112 B |
| TransactionCommit                       |   243,540.320 μs |   333,285.660 μs |  86,553.2277 μs |   287,476.0000 μs |         - |         - |      156720 B |
| TransactionRollback                     |   220,514.500 μs |   312,660.278 μs |  81,196.8815 μs |   269,177.0000 μs |         - |         - |      157216 B |
| TransactionalUpdateDeleteCommit         |   223,080.560 μs |   338,313.565 μs |  87,858.9585 μs |   227,039.2000 μs |         - |         - |      309032 B |
| ParameterTransactionCommit              |   275,800.540 μs |   351,753.764 μs |  91,349.3357 μs |   315,884.1000 μs |         - |         - |      307640 B |
| ParameterTransactionRollback            |   219,995.110 μs |   338,147.705 μs |  87,815.8854 μs |   267,887.3500 μs |         - |         - |      354576 B |
| TempTableRollback                       |     8,812.500 μs |     1,128.716 μs |     174.6700 μs |     8,867.9500 μs |         - |         - |      148856 B |
