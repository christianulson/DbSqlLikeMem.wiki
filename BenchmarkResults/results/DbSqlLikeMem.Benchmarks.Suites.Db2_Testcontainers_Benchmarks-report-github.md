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
| CteSimple                               |     1,251.225 μs |     670.165 μs |     103.7087 μs |     1,225.400 μs |       22624 B |
| SelectCteSimple                         |     1,501.175 μs |     442.435 μs |      68.4673 μs |     1,506.050 μs |       22624 B |
| WindowRowNumber                         |     1,070.550 μs |     395.022 μs |      61.1302 μs |     1,059.150 μs |       24728 B |
| WindowLag                               |     2,100.440 μs |   1,032.070 μs |     268.0254 μs |     2,025.500 μs |       24504 B |
| SelectExistsPredicate                   |     1,273.000 μs |     582.683 μs |     151.3209 μs |     1,343.800 μs |       24984 B |
| SelectNotExistsPredicate                |       989.475 μs |     304.990 μs |      47.1975 μs |       989.800 μs |       24472 B |
| SelectLeftJoinAntiJoin                  |     1,242.270 μs |     954.555 μs |     247.8948 μs |     1,233.850 μs |       24464 B |
| SelectCorrelatedCount                   |     1,832.450 μs |   1,038.479 μs |     160.7057 μs |     1,861.600 μs |       26552 B |
| SelectScalarCaseMatrix                  |     1,134.825 μs |     641.515 μs |      99.2752 μs |     1,125.450 μs |       55456 B |
| GroupByHaving                           |     1,462.000 μs |   1,161.544 μs |     179.7503 μs |     1,506.250 μs |       23856 B |
| SelectGroupByHaving                     |     2,263.640 μs |   1,495.728 μs |     388.4359 μs |     2,402.700 μs |       23856 B |
| UnionAllProjection                      |     1,957.840 μs |   1,157.473 μs |     300.5922 μs |     1,918.900 μs |       24096 B |
| SelectUnionAllProjection                |     2,267.750 μs |     296.849 μs |      45.9377 μs |     2,255.550 μs |       24096 B |
| UnionDistinctProjection                 |     1,731.820 μs |   1,159.817 μs |     301.2009 μs |     1,635.700 μs |       24536 B |
| SelectUnionDistinctProjection           |     1,564.850 μs |   1,339.855 μs |     347.9561 μs |     1,375.350 μs |       24536 B |
| DistinctProjection                      |     2,145.340 μs |   1,367.440 μs |     355.1199 μs |     2,143.800 μs |       22944 B |
| SelectDistinctProjection                |     2,393.180 μs |     202.289 μs |      52.5338 μs |     2,417.700 μs |       22944 B |
| MultiJoinAggregate                      |     7,201.980 μs |   6,652.723 μs |   1,727.6911 μs |     6,296.000 μs |       27672 B |
| SelectMultiJoinAggregate                |     2,243.960 μs |   1,232.657 μs |     320.1171 μs |     2,106.300 μs |       27672 B |
| SelectScalarSubquery                    |     1,783.520 μs |     609.244 μs |     158.2187 μs |     1,815.100 μs |       22712 B |
| SelectInSubquery                        |     2,571.170 μs |   1,079.500 μs |     280.3428 μs |     2,403.950 μs |       24816 B |
| SelectNotInSubquery                     |     3,030.680 μs |     509.562 μs |     132.3315 μs |     2,974.100 μs |       24304 B |
| SelectBetweenLikeOrderByMatrix          |     2,926.440 μs |   1,191.588 μs |     309.4516 μs |     3,038.800 μs |       30600 B |
| CrossApplyProjection                    |     2,431.860 μs |   1,010.075 μs |     262.3133 μs |     2,516.000 μs |       27240 B |
| SelectCrossApplyProjection              |     1,714.480 μs |   1,184.691 μs |     307.6606 μs |     1,756.400 μs |       27240 B |
| OuterApplyProjection                    |     2,121.925 μs |     708.661 μs |     109.6661 μs |     2,075.550 μs |       27904 B |
| SelectOuterApplyProjection              |     2,948.820 μs |   1,488.586 μs |     386.5811 μs |     2,723.400 μs |       27904 B |
| PagedNameProjection                     |     1,716.725 μs |   1,141.210 μs |     176.6035 μs |     1,767.300 μs |       31168 B |
| SelectPagedNameProjection               |     1,974.180 μs |     590.530 μs |     153.3587 μs |     2,021.300 μs |       31168 B |
| ParseSimpleSelect                       |         4.620 μs |      10.940 μs |       2.8411 μs |         5.600 μs |         360 B |
| ParseComplexJoin                        |         8.125 μs |      25.628 μs |       3.9660 μs |         7.700 μs |        2184 B |
| ParseInsertReturning                    |         7.200 μs |      17.121 μs |       2.6495 μs |         8.000 μs |        1040 B |
| ParseOnConflictDoUpdate                 |         6.780 μs |       5.727 μs |       1.4873 μs |         6.700 μs |        1616 B |
| ParseAutoDialectTopLimitFetch           |         3.450 μs |       4.171 μs |       0.6455 μs |         3.200 μs |         648 B |
| PivotCount                              |     3,169.390 μs |     489.053 μs |     127.0056 μs |     3,209.250 μs |       21952 B |
| SelectPivotCount                        |     1,867.650 μs |     510.564 μs |      79.0103 μs |     1,873.300 μs |       21952 B |
| ReturningInsert                         |   605,917.850 μs | 370,820.314 μs |  96,300.8582 μs |   552,716.350 μs |       34224 B |
| BatchReturningInsert                    |   519,406.480 μs |  98,290.915 μs |  25,525.8385 μs |   527,027.000 μs |       34432 B |
| ReturningUpdate                         |   546,889.800 μs |  22,634.936 μs |   3,502.7814 μs |   545,323.100 μs |       38736 B |
| MergeBasic                              |   810,404.025 μs | 171,166.825 μs |  26,488.2557 μs |   802,173.350 μs |       39832 B |
| RelationalComposite                     |    34,360.410 μs |   3,663.757 μs |     951.4661 μs |    34,637.250 μs |      433712 B |
| SelectRelationalComposite               |    33,171.560 μs |   9,710.419 μs |   2,521.7651 μs |    33,554.500 μs |      437048 B |
| SelectApplyProjection                   |     7,590.425 μs |   1,946.632 μs |     301.2435 μs |     7,653.650 μs |       51600 B |
| SelectWindowFunctions                   |     6,748.700 μs |   1,870.621 μs |     485.7944 μs |     6,658.400 μs |       69184 B |
| SelectScalarSubqueryCaseMatrix          |     3,144.280 μs |   1,651.099 μs |     428.7851 μs |     3,241.600 μs |       54408 B |
| SelectRangeAndPivot                     |   144,340.300 μs |  26,866.791 μs |   4,157.6656 μs |   142,963.300 μs |      101440 B |
| InListPredicate                         |     2,303.200 μs |   1,075.777 μs |     279.3758 μs |     2,295.700 μs |       24080 B |
| BetweenPredicate                        |     5,032.700 μs |   1,622.119 μs |     421.2593 μs |     5,106.100 μs |       24592 B |
| LikePredicate                           |     3,805.460 μs |   1,446.049 μs |     375.5342 μs |     3,679.300 μs |       23488 B |
| NotLikePredicate                        |     4,083.875 μs |   3,037.266 μs |     470.0202 μs |     4,183.800 μs |       25128 B |
| NotEqualPredicate                       |     3,483.700 μs |     804.585 μs |     208.9482 μs |     3,460.000 μs |       25104 B |
| EqualPredicate                          |     2,618.340 μs |   1,124.808 μs |     292.1092 μs |     2,692.000 μs |       23472 B |
| GreaterThanPredicate                    |     2,479.640 μs |   1,368.183 μs |     355.3128 μs |     2,447.200 μs |       23976 B |
| LessThanPredicate                       |     5,497.630 μs |   1,899.430 μs |     493.2760 μs |     5,386.050 μs |       23976 B |
| GreaterThanOrEqualPredicate             |     3,615.260 μs |     819.648 μs |     212.8599 μs |     3,645.800 μs |       24520 B |
| LessThanOrEqualPredicate                |     6,386.720 μs |   1,596.183 μs |     414.5236 μs |     6,390.700 μs |       24520 B |
| NotInSubqueryNull                       |     3,451.000 μs |   2,833.576 μs |     735.8706 μs |     3,006.300 μs |       23152 B |
| SelectInListPredicate                   |     2,237.720 μs |     972.052 μs |     252.4388 μs |     2,097.600 μs |       24080 B |
| SelectBetweenPredicate                  |     2,271.750 μs |     700.767 μs |     181.9870 μs |     2,279.050 μs |       24592 B |
| SelectLikePredicate                     |     2,779.900 μs |     969.956 μs |     251.8946 μs |     2,829.800 μs |       23488 B |
| SelectNotLikePredicate                  |     6,156.525 μs |   2,276.701 μs |     352.3220 μs |     6,113.550 μs |       25128 B |
| SelectNotEqualPredicate                 |     3,640.825 μs |     313.900 μs |      48.5764 μs |     3,636.100 μs |       25104 B |
| SelectEqualPredicate                    |     3,255.650 μs |   1,517.693 μs |     234.8646 μs |     3,298.100 μs |       23472 B |
| SelectGreaterThanPredicate              |     2,775.880 μs |     930.460 μs |     241.6376 μs |     2,650.400 μs |       23976 B |
| SelectLessThanPredicate                 |     1,842.830 μs |   1,058.147 μs |     274.7974 μs |     1,770.150 μs |       23976 B |
| SelectGreaterThanOrEqualPredicate       |     2,569.850 μs |     735.090 μs |     190.9005 μs |     2,499.850 μs |       24520 B |
| SelectLessThanOrEqualPredicate          |     5,087.340 μs |   1,801.293 μs |     467.7900 μs |     4,961.400 μs |       24520 B |
| SelectNotInSubqueryNull                 |     3,021.600 μs |     735.841 μs |     191.0957 μs |     2,903.900 μs |       23152 B |
| SelectBetweenLikeOrderBy                |     4,277.300 μs |   1,949.631 μs |     506.3129 μs |     3,996.700 μs |       30600 B |
| CteMaterializedHint                     |        10.840 μs |      14.402 μs |       3.7401 μs |        11.300 μs |             - |
| SelectCteMaterializedHint               |         6.900 μs |       3.703 μs |       0.9618 μs |         7.300 μs |             - |
| DistinctOnProjection                    |         4.620 μs |       6.382 μs |       1.6574 μs |         5.100 μs |             - |
| SelectDistinctOnProjection              |         4.640 μs |       2.188 μs |       0.5683 μs |         4.800 μs |             - |
| OrderByNameMatrix                       |     3,104.940 μs |   1,084.820 μs |     281.7243 μs |     3,109.400 μs |       34040 B |
| SelectOrderByName                       |     5,160.040 μs |   1,927.926 μs |     500.6763 μs |     4,937.100 μs |       34040 B |
| SelectOrderByNameMatrix                 |     3,570.475 μs |     912.842 μs |     141.2633 μs |     3,578.000 μs |       34040 B |
| OrderByOrdinalMatrix                    |     4,012.860 μs |   4,025.181 μs |   1,045.3267 μs |     3,636.600 μs |       38928 B |
| SelectOrderByOrdinal                    |     3,590.870 μs |     597.052 μs |     155.0525 μs |     3,667.950 μs |       38928 B |
| SelectOrderByOrdinalMatrix              |     3,023.500 μs |     655.932 μs |     170.3434 μs |     3,044.900 μs |       38928 B |
| OrderByNameDescendingMatrix             |     2,694.075 μs |   1,069.975 μs |     165.5798 μs |     2,674.250 μs |       34064 B |
| SelectOrderByNameDescending             |     5,166.780 μs |   1,893.833 μs |     491.8225 μs |     5,249.500 μs |       34064 B |
| SelectOrderByNameDescendingMatrix       |     3,509.120 μs |   1,577.157 μs |     409.5826 μs |     3,545.800 μs |       34064 B |
| NamePaginationMatrix                    |     4,583.150 μs |   1,398.949 μs |     216.4889 μs |     4,674.750 μs |       34768 B |
| SelectNamePaginationMatrix              |     3,102.600 μs |     352.261 μs |      54.5128 μs |     3,106.050 μs |       34768 B |
| GroupByNameInitialMatrix                |     2,893.500 μs |     796.813 μs |     123.3077 μs |     2,887.000 μs |       79384 B |
| SelectGroupByNameInitialMatrix          |     2,754.570 μs |   1,336.768 μs |     347.1545 μs |     2,704.350 μs |       75728 B |
| GroupByNameHavingMatrix                 |     6,013.000 μs |   1,197.631 μs |     311.0210 μs |     6,112.200 μs |       34040 B |
| SelectGroupByNameHaving                 |     4,201.250 μs |   1,247.670 μs |     193.0782 μs |     4,275.100 μs |       34040 B |
| SelectGroupByNameHavingMatrix           |     4,292.650 μs |   1,988.510 μs |     516.4096 μs |     4,597.350 μs |       34040 B |
| GroupByOrdinalMatrix                    |        12.300 μs |      15.663 μs |       4.0676 μs |        11.700 μs |             - |
| SelectGroupByOrdinal                    |         6.375 μs |       6.598 μs |       1.0210 μs |         6.650 μs |             - |
| SelectGroupByOrdinalMatrix              |         3.900 μs |      12.634 μs |       3.2810 μs |         1.900 μs |             - |
| DistinctOrderByOrdinalMatrix            |     2,730.200 μs |     830.799 μs |     128.5671 μs |     2,719.600 μs |       37896 B |
| SelectDistinctOrderByOrdinal            |     2,922.540 μs |   1,310.160 μs |     340.2445 μs |     3,026.100 μs |       37896 B |
| SelectDistinctOrderByOrdinalMatrix      |     3,585.720 μs |     388.780 μs |     100.9649 μs |     3,606.800 μs |       37896 B |
| DistinctLikeOrderByOrdinalMatrix        |     3,508.540 μs |   1,403.322 μs |     364.4383 μs |     3,453.500 μs |       34464 B |
| SelectDistinctLikeOrderByOrdinal        |     4,108.760 μs |   1,789.726 μs |     464.7860 μs |     4,121.700 μs |       34464 B |
| SelectDistinctLikeOrderByOrdinalMatrix  |     2,337.850 μs |     800.580 μs |     123.8907 μs |     2,309.200 μs |       34464 B |
| JoinTypedExpressionMatrix               |     6,742.200 μs |     779.676 μs |     120.6558 μs |     6,789.650 μs |       75160 B |
| JoinNullAggregateMatrix                 |     4,529.640 μs |   2,189.723 μs |     568.6642 μs |     4,355.400 μs |       78616 B |
| JoinCastNullMatrix                      |     4,342.700 μs |     889.162 μs |     230.9127 μs |     4,414.700 μs |       84128 B |
| JoinCastTextComparisonMatrix            |     4,774.820 μs |   1,218.696 μs |     316.4915 μs |     4,673.700 μs |       84792 B |
| JoinHavingCastMatrix                    |     5,321.020 μs |   1,532.916 μs |     398.0934 μs |     5,186.200 μs |       46352 B |
| JoinLengthNumericMatrix                 |     4,424.840 μs |   1,440.856 μs |     374.1857 μs |     4,417.800 μs |       92728 B |
| JoinTextCaseLengthMatrix                |     4,131.960 μs |   1,735.807 μs |     450.7837 μs |     3,887.200 μs |       96984 B |
| JoinDistinctCaseMatrix                  |     3,777.900 μs |   2,239.334 μs |     581.5479 μs |     3,610.800 μs |       55528 B |
| JoinDistinctHavingMatrix                |     5,230.490 μs |   1,385.383 μs |     359.7795 μs |     5,229.550 μs |       46672 B |
| SelectJoinTypedExpressionMatrix         |     9,932.450 μs |   4,389.476 μs |   1,139.9331 μs |     9,869.350 μs |       75160 B |
| SelectJoinNullAggregateMatrix           |     8,150.200 μs |   1,367.768 μs |     355.2050 μs |     8,048.300 μs |       78616 B |
| SelectJoinCastNullMatrix                |     4,055.060 μs |   1,133.334 μs |     294.3233 μs |     4,069.900 μs |       84128 B |
| SelectJoinCastTextComparisonMatrix      |     4,114.400 μs |   1,320.992 μs |     343.0575 μs |     3,978.300 μs |       84792 B |
| SelectJoinHavingCastMatrix              |     3,930.730 μs |   1,183.682 μs |     307.3985 μs |     3,935.450 μs |       46352 B |
| SelectJoinLengthNumericMatrix           |     4,712.860 μs |   2,284.199 μs |     593.1991 μs |     4,964.700 μs |       92728 B |
| SelectJoinTextCaseLengthMatrix          |     4,791.080 μs |   1,363.112 μs |     353.9960 μs |     4,661.400 μs |       96984 B |
| SelectJoinDistinctCaseMatrix            |     4,007.700 μs |     352.273 μs |      54.5146 μs |     4,016.100 μs |       55528 B |
| SelectJoinDistinctHavingMatrix          |     4,137.300 μs |     923.063 μs |     239.7165 μs |     4,123.400 μs |       46672 B |
| SelectJoinTemporalMatrix                |     4,285.950 μs |     765.616 μs |     198.8281 μs |     4,258.650 μs |       61152 B |
| SelectJoinWindowMatrix                  |     4,362.040 μs |   1,355.931 μs |     352.1310 μs |     4,443.600 μs |       50496 B |
| SelectJoinWindowTemporalMatrix          |     4,468.560 μs |   1,871.515 μs |     486.0266 μs |     4,448.000 μs |       65552 B |
| SelectJoinWindowAggregateTemporalMatrix |     4,511.125 μs |     667.642 μs |     103.3184 μs |     4,524.750 μs |       76752 B |
| StringSplitProjection                   |         9.100 μs |      22.072 μs |       5.7319 μs |         7.800 μs |             - |
| SelectStringSplitFunction               |         8.700 μs |      14.536 μs |       2.2494 μs |         9.400 μs |             - |
| ForJsonPathProjection                   |        12.730 μs |      16.413 μs |       4.2623 μs |        11.050 μs |             - |
| SelectForJsonPath                       |         9.110 μs |      18.584 μs |       4.8263 μs |        10.750 μs |             - |
| JoinWindowTemporalMatrix                |     4,128.560 μs |   1,174.376 μs |     304.9818 μs |     4,257.900 μs |       65552 B |
| JoinTemporalMatrix                      |     4,365.700 μs |   1,048.103 μs |     272.1889 μs |     4,318.900 μs |       61152 B |
| JoinWindowMatrix                        |     4,392.240 μs |     810.898 μs |     210.5876 μs |     4,328.600 μs |       50496 B |
| JoinWindowAggregateTemporalMatrix       |     5,322.640 μs |   2,150.660 μs |     558.5197 μs |     5,339.600 μs |       76752 B |
| ApplyTemporalComposite                  |     8,393.570 μs |   1,301.260 μs |     337.9330 μs |     8,217.550 μs |      109448 B |
| SelectApplyTemporalComposite            |    14,219.310 μs |   6,966.615 μs |   1,809.2077 μs |    14,759.150 μs |      109448 B |
| ApplyWindowTemporalComposite            |    13,603.960 μs |   6,012.064 μs |   1,561.3138 μs |    13,886.900 μs |      161880 B |
| SelectApplyWindowTemporalComposite      |    19,410.550 μs |   6,738.681 μs |   1,750.0140 μs |    19,811.450 μs |      165000 B |
| PartitionPruningSelect                  |     5,810.600 μs |   1,319.934 μs |     204.2612 μs |     5,887.850 μs |       23488 B |
| SelectPartitionPruning                  |     6,533.660 μs |   1,333.230 μs |     346.2355 μs |     6,444.100 μs |       22952 B |
| WindowLead                              |     3,756.420 μs |   2,551.027 μs |     662.4937 μs |     3,667.200 μs |       24528 B |
| WindowRankDenseRank                     |     3,956.625 μs |   1,274.976 μs |     197.3039 μs |     4,009.150 μs |      109144 B |
| WindowFirstLastValue                    |     3,808.560 μs |   1,420.814 μs |     368.9810 μs |     3,777.200 μs |       61608 B |
| WindowNtile                             |     6,138.975 μs |   6,535.059 μs |   1,011.3076 μs |     6,345.050 μs |       44400 B |
| WindowPercentRankCumeDist               |     3,377.125 μs |   1,141.823 μs |     176.6984 μs |     3,343.200 μs |       61816 B |
| WindowNthValue                          |     4,510.780 μs |   2,287.802 μs |     594.1349 μs |     4,284.400 μs |       49600 B |
| SelectWindowRankDenseRank               |     3,886.640 μs |   1,163.145 μs |     302.0650 μs |     3,788.800 μs |      109144 B |
| SelectWindowFirstLastValue              |     2,750.740 μs |   1,358.498 μs |     352.7976 μs |     2,867.000 μs |       61608 B |
| SelectWindowNtile                       |     5,245.525 μs |   1,930.098 μs |     298.6847 μs |     5,302.750 μs |       44400 B |
| SelectWindowPercentRankCumeDist         |     4,286.780 μs |   1,651.105 μs |     428.7868 μs |     4,324.200 μs |       61816 B |
| SelectWindowNthValue                    |     5,151.725 μs |   3,390.732 μs |     524.7195 μs |     5,352.700 μs |       49600 B |
| InsertBatch10                           |   958,141.990 μs | 488,296.374 μs | 126,809.0181 μs |   933,467.350 μs |       65296 B |
| BatchInsert10                           |   571,418.175 μs | 120,612.724 μs |  18,664.9525 μs |   578,541.900 μs |       37960 B |
| BatchInsert100                          |   606,439.325 μs | 308,209.752 μs |  47,695.8002 μs |   607,595.300 μs |      119728 B |
| BatchMixedReadWrite                     |   560,542.050 μs |  26,468.099 μs |   4,095.9675 μs |   559,611.500 μs |       38528 B |
| BatchScalar                             |   600,425.700 μs | 117,023.011 μs |  30,390.5045 μs |   610,303.800 μs |       55400 B |
| BatchNonQuery                           |   528,610.750 μs | 122,135.446 μs |  18,900.5954 μs |   532,233.350 μs |       40952 B |
| BatchReaderMultiResult                  |   655,274.440 μs | 489,997.275 μs | 127,250.7365 μs |   604,856.600 μs |       55192 B |
| BatchTransactionControl                 | 1,036,978.730 μs | 983,799.516 μs | 255,489.6105 μs |   906,589.450 μs |       15792 B |
| ParseMultiStatementBatch                |        35.140 μs |      59.341 μs |      15.4106 μs |        34.200 μs |        2488 B |
| RowCountInBatch                         |   994,136.120 μs | 290,735.175 μs |  75,503.0018 μs | 1,001,635.000 μs |       35688 B |
| BatchRowCountInBatch                    |   891,077.300 μs | 186,365.473 μs |  48,398.5216 μs |   891,474.900 μs |       35688 B |
| RowCountAfterInsert                     |   761,311.000 μs |  38,071.587 μs |   5,891.6202 μs |   761,968.000 μs |       12072 B |
| RowCountAfterUpdate                     |   555,865.100 μs |  66,241.944 μs |  17,202.8225 μs |   565,483.100 μs |       17960 B |
| RowCountAfterSelect                     |     7,465.130 μs |   3,083.079 μs |     800.6659 μs |     7,656.750 μs |       29344 B |
| ConnectionOpen                          |    10,140.120 μs |   1,205.916 μs |     313.1726 μs |    10,268.100 μs |       12960 B |
| CreateSchema                            |   420,126.780 μs | 191,374.282 μs |  49,699.2933 μs |   417,729.600 μs |        6368 B |
| CreateTable                             |   487,259.900 μs | 106,428.621 μs |  27,639.1750 μs |   487,207.900 μs |        6368 B |
| InsertSingle                            |   492,469.900 μs | 130,419.526 μs |  33,869.5369 μs |   478,454.000 μs |       33896 B |
| InsertCustomStartId                     |   504,090.080 μs | 123,788.342 μs |  32,147.4394 μs |   495,513.700 μs |       58592 B |
| InsertDefaultColumns                    |   473,710.420 μs |  71,857.027 μs |  18,661.0418 μs |   464,171.000 μs |       51912 B |
| InsertNullableColumns                   |   295,339.375 μs | 112,830.680 μs |  17,460.6726 μs |   300,554.500 μs |       49520 B |
| InsertNotNullWithoutDefault             |   269,071.640 μs |  59,656.065 μs |  15,492.4907 μs |   263,518.300 μs |       20568 B |
| CheckConstraintsValidInsert             |   365,715.790 μs |  56,000.311 μs |  14,543.1030 μs |   368,889.950 μs |       50968 B |
| CheckConstraintsInvalidInsert           |   354,377.570 μs |  59,281.619 μs |  15,395.2483 μs |   348,003.250 μs |       48576 B |
| CheckConstraintsInvalidUpdate           |   354,913.650 μs |  95,463.456 μs |  24,791.5564 μs |   358,323.850 μs |       61008 B |
| InsertBatch100                          | 1,267,229.630 μs | 274,036.078 μs |  71,166.2993 μs | 1,296,271.950 μs |      379472 B |
| InsertBatch100Parallel                  | 2,528,292.780 μs | 921,643.597 μs | 239,347.9160 μs | 2,414,577.600 μs |     1742104 B |
| SelectByPk                              |     2,959.850 μs |     393.149 μs |      60.8403 μs |     2,960.800 μs |       22512 B |
| SelectJoin                              |     2,800.670 μs |   1,531.785 μs |     397.7998 μs |     2,775.050 μs |       22168 B |
| SelectJoinCount                         |     4,605.300 μs |   8,424.118 μs |   2,187.7166 μs |     5,559.600 μs |       22168 B |
| AllRowsCount                            |    16,071.420 μs |   5,110.296 μs |   1,327.1277 μs |    16,039.000 μs |       34648 B |
| SelectAllRowsCount                      |    12,842.825 μs |   4,509.443 μs |     697.8412 μs |    12,701.600 μs |       34640 B |
| AllRowsSnapshot                         |    13,371.025 μs |   6,047.440 μs |     935.8480 μs |    12,973.750 μs |       28160 B |
| SelectAllRowsSnapshot                   |    18,238.210 μs |  10,886.935 μs |   2,827.3023 μs |    18,289.650 μs |       28160 B |
| UpdateByPk                              |   569,385.770 μs |  51,980.377 μs |  13,499.1390 μs |   562,401.450 μs |       38528 B |
| UpdateDeleteRoundTrip                   |   630,429.200 μs | 302,454.702 μs |  78,546.5258 μs |   609,761.700 μs |       60656 B |
| ParameterUpdateDeleteRoundTrip          |   573,920.700 μs |  87,846.515 μs |  13,594.3454 μs |   572,054.950 μs |       60656 B |
| DeleteByPk                              |   581,926.550 μs |  96,405.444 μs |  14,918.8491 μs |   587,595.300 μs |       39544 B |
| ParameterProjection                     |   640,249.280 μs |  47,375.549 μs |  12,303.2798 μs |   645,597.500 μs |       77168 B |
| ParameterInsertSingle                   |   676,739.930 μs | 167,664.664 μs |  43,541.9810 μs |   655,675.150 μs |       45272 B |
| ParameterInsertRoundTrip                |   581,242.040 μs | 155,359.213 μs |  40,346.2944 μs |   557,064.300 μs |      164472 B |
| ParameterInsertNullRoundTrip            |   558,571.240 μs |  89,304.203 μs |  23,192.0179 μs |   563,904.800 μs |       72976 B |
| ParameterSelectByNameMatrix             |     4,533.620 μs |   1,421.820 μs |     369.2422 μs |     4,526.500 μs |       29432 B |
| ParameterSelectByIdMatrix               |     5,038.100 μs |   1,814.215 μs |     280.7517 μs |     5,136.350 μs |       29648 B |
| ParameterRoundTripMatrix                |   479,425.310 μs | 122,411.447 μs |  31,789.8642 μs |   465,061.450 μs |       73352 B |
| ParameterTypeMatrix                     |   470,487.370 μs |  48,102.445 μs |  12,492.0522 μs |   474,339.650 μs |      101040 B |
| ParameterDateCurrencyMatrix             |   529,596.620 μs |  61,161.334 μs |  15,883.4043 μs |   528,039.800 μs |       45760 B |
| SelectParameterByName                   |     1,948.425 μs |     525.555 μs |      81.3302 μs |     1,967.200 μs |       29432 B |
| SelectParameterById                     |     2,737.650 μs |     405.706 μs |     105.3607 μs |     2,749.950 μs |       29648 B |
| SelectParameterRoundTripMatrix          |   546,539.300 μs | 251,822.801 μs |  38,969.8572 μs |   552,578.500 μs |       73352 B |
| SelectParameterTypeMatrix               |   546,698.660 μs |  54,047.261 μs |  14,035.9020 μs |   554,794.100 μs |      101248 B |
| SelectParameterDateCurrencyMatrix       |   532,119.800 μs | 101,397.667 μs |  15,691.4012 μs |   535,298.850 μs |       45760 B |
| TypedFieldStorageMatrix                 |   548,806.040 μs |  69,995.380 μs |  18,177.5778 μs |   541,652.900 μs |      311696 B |
| TypedFieldFunctionMatrix                |   563,113.600 μs |  72,943.388 μs |  18,943.1663 μs |   561,568.500 μs |      124280 B |
| TypedFieldCalculationMatrix             |   581,996.700 μs |  92,858.677 μs |  24,115.1037 μs |   573,171.800 μs |      116232 B |
| TypedFieldAndFunctionBlend              |   628,306.650 μs | 140,455.229 μs |  36,475.7769 μs |   606,220.650 μs |      254392 B |
| TypedFieldCompoundPredicateMatrix       |   585,500.790 μs |  65,627.096 μs |  17,043.1485 μs |   583,886.050 μs |       40376 B |
| TypedFieldCastCalculationMatrix         |   584,594.890 μs |  59,430.183 μs |  15,433.8299 μs |   584,641.150 μs |      122656 B |
| CastCalculationMatrix                   |   581,015.640 μs |  81,364.196 μs |  21,130.0235 μs |   586,180.100 μs |      122656 B |
| TypedFieldNullComparisonMatrix          |   600,576.560 μs | 133,506.690 μs |  34,671.2634 μs |   590,378.000 μs |      106080 B |
| NullComparisonMatrix                    |   592,007.000 μs | 234,794.012 μs |  36,334.6332 μs |   575,872.150 μs |      106080 B |
| TypedFieldTextLengthMatrix              |   647,243.400 μs | 215,833.109 μs |  33,400.4124 μs |   649,611.150 μs |      109000 B |
| TextLengthMatrix                        |   583,729.925 μs |  68,192.505 μs |  10,552.8656 μs |   584,660.750 μs |      108792 B |
| TypedFieldTextCaseMatrix                |   613,697.890 μs |  52,382.060 μs |  13,603.4546 μs |   610,518.550 μs |      129008 B |
| TextCaseMatrix                          |   563,474.690 μs |  56,213.709 μs |  14,598.5217 μs |   562,464.050 μs |      128800 B |
| TypedFieldPredicateMatrix               |   587,289.340 μs |  42,774.370 μs |  11,108.3680 μs |   586,168.800 μs |       89760 B |
| StoredProcedureCall                     |        16.475 μs |       3.138 μs |       0.4856 μs |        16.550 μs |             - |
| SequenceNextValue                       |    37,861.850 μs |   8,432.113 μs |   2,189.7930 μs |    37,960.250 μs |       47712 B |
| SequenceNextValues                      |    33,848.150 μs |  13,331.704 μs |   2,063.0959 μs |    33,844.050 μs |       47712 B |
| SequenceCurrentValue                    |    28,994.130 μs |   8,916.106 μs |   2,315.4844 μs |    27,866.650 μs |       86480 B |
| SequenceInsertRoundTrip                 |   621,578.760 μs | 181,083.461 μs |  47,026.7999 μs |   600,511.400 μs |       84232 B |
| SequenceInsertExpression                |   590,190.890 μs |  63,874.183 μs |  16,587.9226 μs |   584,691.750 μs |       45032 B |
| SequenceSelectProjection                |    50,021.980 μs |  19,818.285 μs |   5,146.7457 μs |    51,954.100 μs |       28472 B |
| SequenceExpressionFilter                |   633,816.580 μs |  58,814.767 μs |  15,274.0082 μs |   623,886.700 μs |       58008 B |
| SequenceCaseWhereMatrix                 |    52,291.150 μs |  35,252.790 μs |   9,155.0375 μs |    56,153.850 μs |       73424 B |
| SequenceTemporalMatrix                  |    36,241.780 μs |   9,438.441 μs |   2,451.1332 μs |    35,733.300 μs |       72520 B |
| SequenceJoinAggregate                   | 1,336,795.775 μs | 234,141.113 μs |  36,233.5964 μs | 1,346,164.100 μs |      231488 B |
| ExecutionPlan                           |     6,522.850 μs |   1,133.282 μs |     294.3098 μs |     6,663.850 μs |       21720 B |
| ExecutionPlanSelect                     |     5,111.150 μs |   3,554.892 μs |     550.1235 μs |     5,105.050 μs |       21720 B |
| ExecutionPlanJoin                       |     5,845.275 μs |   4,342.376 μs |     671.9874 μs |     5,580.200 μs |       22200 B |
| ExecutionPlanDml                        |    10,309.160 μs |   2,232.472 μs |     579.7660 μs |    10,279.200 μs |        3920 B |
| DebugTraceSelect                        |     4,155.620 μs |     864.346 μs |     224.4679 μs |     4,068.900 μs |       22176 B |
| DebugTraceBatch                         |    19,918.010 μs |   9,869.370 μs |   2,563.0441 μs |    19,420.350 μs |       11968 B |
| DebugTraceJson                          |        59.840 μs |     115.861 μs |      30.0887 μs |        62.000 μs |         960 B |
| LastExecutionPlansHistory               |    10,210.040 μs |  16,160.693 μs |   4,196.8807 μs |     9,619.200 μs |       41224 B |
| ParseStringAggregateWithinGroup         |        10.220 μs |      22.521 μs |       5.8487 μs |         7.100 μs |        1144 B |
| Upsert                                  |   626,339.150 μs |  71,329.832 μs |  11,038.3705 μs |   628,394.500 μs |       39624 B |
| MergeInsertThenUpdate                   |        13.300 μs |      17.902 μs |       4.6492 μs |        13.800 μs |             - |
| UpsertInsertThenUpdate                  |   573,820.950 μs |  82,421.334 μs |  12,754.7927 μs |   576,649.900 μs |       59744 B |
| StringAggregate                         |     2,857.800 μs |     133.155 μs |      20.6058 μs |     2,864.800 μs |       22120 B |
| DateScalar                              |     2,510.050 μs |     856.754 μs |     132.5836 μs |     2,495.300 μs |       21824 B |
| ScalarTemporalMatrix                    |    59,260.500 μs |  52,387.084 μs |  13,604.7593 μs |    52,627.000 μs |      101120 B |
| MathFunctions                           |     7,150.540 μs |   2,036.204 μs |     528.7956 μs |     7,202.200 μs |       70728 B |
| MathLogBaseFunction                     |        10.580 μs |       8.229 μs |       2.1371 μs |        10.300 μs |             - |
| MathLog2Function                        |        13.770 μs |       8.900 μs |       2.3113 μs |        12.550 μs |             - |
| MathPiFunction                          |         8.460 μs |      19.455 μs |       5.0525 μs |         6.400 μs |             - |
| MathRandFunction                        |     4,882.120 μs |   2,167.119 μs |     562.7940 μs |     4,546.300 μs |       70536 B |
| MathRemainderFunction                   |         5.450 μs |      12.107 μs |       1.8735 μs |         6.100 μs |             - |
| MathTruncFunction                       |         8.550 μs |       7.167 μs |       1.1091 μs |         8.050 μs |             - |
| MathCotFunction                         |     4,415.970 μs |   1,976.809 μs |     513.3710 μs |     4,237.250 μs |       70488 B |
| MySqlUtilityMathFunctions               |         2.525 μs |       4.426 μs |       0.6850 μs |         2.200 μs |             - |
| GreatestLeastModFunctions               |        11.360 μs |       3.856 μs |       1.0015 μs |        11.500 μs |             - |
| Db2AliasMathFunctions                   |     7,162.550 μs |   2,658.696 μs |     411.4361 μs |     7,004.300 μs |       70640 B |
| FirebirdAliasMathFunctions              |         2.175 μs |       7.413 μs |       1.1471 μs |         2.000 μs |             - |
| MathTranscendentalFunctions             |    26,028.725 μs |   7,616.426 μs |   1,178.6504 μs |    26,234.500 μs |      157768 B |
| SqlServerMetadataFunctions              |       248.880 μs |     216.424 μs |      56.2046 μs |       245.000 μs |       24600 B |
| ScopeIdentity                           |       162.900 μs |      70.667 μs |      10.9359 μs |       161.000 μs |       24176 B |
| SqlServerSystemFunctions                |       540.820 μs |     480.187 μs |     124.7030 μs |       531.500 μs |       24512 B |
| SqlServerSpecialFunctions               |       332.360 μs |     179.332 μs |      46.5720 μs |       347.200 μs |       24248 B |
| SqlServerContextFunctions               |       543.800 μs |     650.672 μs |     100.6922 μs |       588.800 μs |       24280 B |
| SqlServerTransactionStateFunctions      |       551.990 μs |     508.063 μs |     131.9424 μs |       540.850 μs |       24320 B |
| SqlServerSessionFunctions               |       242.120 μs |     258.221 μs |      67.0591 μs |       235.900 μs |       24344 B |
| StringBasicFunctions                    |       262.730 μs |     190.100 μs |      49.3685 μs |       287.450 μs |       24208 B |
| StringUtilityFunctions                  |       557.860 μs |     405.659 μs |     105.3483 μs |       584.100 μs |       24288 B |
| StringMetadataFunctions                 |       427.400 μs |     221.662 μs |      57.5648 μs |       410.300 μs |       24256 B |
| StringEscape                            |         2.525 μs |       3.182 μs |       0.4924 μs |         2.550 μs |             - |
| Translate                               |         8.525 μs |      19.179 μs |       2.9680 μs |         9.500 μs |             - |
| FormatMessage                           |         8.300 μs |      10.539 μs |       1.6310 μs |         8.550 μs |             - |
| IsJson                                  |         4.300 μs |       8.155 μs |       2.1178 μs |         4.700 μs |             - |
| Format                                  |         5.090 μs |       7.355 μs |       1.9100 μs |         5.150 μs |             - |
| ParseFamily                             |       219.040 μs |     213.071 μs |      55.3337 μs |       229.300 μs |       24152 B |
| Soundex                                 |       235.960 μs |     155.255 μs |      40.3191 μs |       240.100 μs |       24128 B |
| Compression                             |       386.700 μs |     345.546 μs |      89.7371 μs |       329.300 μs |       24168 B |
| ApproxCountDistinct                     |       253.420 μs |     310.869 μs |      80.7317 μs |       219.700 μs |       24232 B |
| PercentileAggregateFunctions            |        10.540 μs |      10.659 μs |       2.7682 μs |        10.100 μs |             - |
| SqlServerAggregateFunctions             |       584.860 μs |     515.109 μs |     133.7722 μs |       506.900 μs |       24360 B |
| StringAggregateOrdered                  |     3,377.130 μs |   1,278.420 μs |     332.0017 μs |     3,222.550 μs |       22120 B |
| StringAggregateDistinct                 |     3,842.100 μs |   1,983.119 μs |     515.0096 μs |     3,741.800 μs |       22288 B |
| StringAggregateCustomSeparator          |     4,171.570 μs |   2,586.021 μs |     671.5815 μs |     3,918.950 μs |       22120 B |
| StringAggregateLargeGroup               |     3,881.110 μs |     345.524 μs |      89.7314 μs |     3,887.550 μs |       22176 B |
| StringAggregateSummaryMatrix            |    10,376.875 μs |     549.837 μs |      85.0878 μs |    10,352.700 μs |       81008 B |
| StringAggregateGroupCaseMatrix          |     7,013.660 μs |   2,866.824 μs |     744.5051 μs |     7,322.200 μs |      480320 B |
| StringAggregationSummaryMatrix          |    12,976.400 μs |   4,814.653 μs |     745.0729 μs |    13,033.050 μs |       81008 B |
| StringAggregationGroupCaseMatrix        |     8,463.160 μs |   5,399.110 μs |   1,402.1318 μs |     8,486.000 μs |      481600 B |
| StringAggregationVariants               |    15,469.340 μs |   7,997.896 μs |   2,077.0283 μs |    15,102.300 μs |      102632 B |
| SequenceNextValue                       |    34,202.275 μs |   7,025.205 μs |   1,087.1583 μs |    34,493.350 μs |       47712 B |
| ParseJsonExtract                        |        30.920 μs |      41.160 μs |      10.6891 μs |        31.800 μs |         800 B |
| JsonInsertCast                          |     4,075.675 μs |   1,157.841 μs |     179.1772 μs |     4,147.250 μs |       21712 B |
| JsonInsertCastReturnsNull               |     2,597.300 μs |     407.696 μs |      63.0914 μs |     2,586.050 μs |       21712 B |
| JsonScalarRead                          |     3,548.440 μs |     320.584 μs |      83.2547 μs |     3,572.100 μs |       21880 B |
| JsonPathRead                            |     3,685.220 μs |     962.369 μs |     249.9243 μs |     3,709.100 μs |       21952 B |
| JsonMissingPathRead                     |     7,913.170 μs |   1,122.968 μs |     291.6311 μs |     7,975.650 μs |       21656 B |
| JsonMissingPathReturnsNull              |     6,343.275 μs |   2,683.942 μs |     415.3430 μs |     6,363.600 μs |       21656 B |
| JsonQueryRootFragment                   |     4,120.575 μs |   2,022.626 μs |     313.0037 μs |     4,159.650 μs |       22048 B |
| JsonModifyReplace                       |         3.580 μs |       8.979 μs |       2.3317 μs |         3.800 μs |             - |
| JsonTypedFieldMatrix                    |   562,709.050 μs |  57,122.732 μs |   8,839.8060 μs |   562,733.900 μs |      135656 B |
| JsonEachFromArray                       |        22.475 μs |      35.980 μs |       5.5680 μs |        24.000 μs |             - |
| JsonEachFromObject                      |         6.900 μs |      14.675 μs |       3.8112 μs |         8.000 μs |             - |
| JsonTreeStructure                       |        15.860 μs |      13.435 μs |       3.4890 μs |        16.300 μs |             - |
| OpenJsonArray                           |         7.070 μs |      19.148 μs |       4.9726 μs |         6.550 μs |             - |
| CreateTableWithFK                       | 1,257,394.950 μs | 105,936.669 μs |  16,393.8168 μs | 1,256,578.800 μs |       18792 B |
| CreateTableWithFKInsert                 | 1,256,019.400 μs |  62,979.182 μs |  16,355.4936 μs | 1,255,203.600 μs |       18904 B |
| InsertInTableWithFK                     | 1,394,328.420 μs |  57,556.974 μs |  14,947.3635 μs | 1,395,293.900 μs |       18696 B |
| DropTable                               |   571,122.630 μs |  75,777.633 μs |  19,679.2108 μs |   570,630.850 μs |        6576 B |
| TempTableCreateAndUse                   |    43,244.300 μs |  32,847.532 μs |   5,083.1919 μs |    43,003.250 μs |       37096 B |
| TempTableCrossConnectionIsolation       |    27,371.250 μs |   7,220.259 μs |   1,117.3431 μs |    27,067.100 μs |       42216 B |
| ResetVolatileData                       |    18,788.550 μs |   2,030.846 μs |     314.2757 μs |    18,926.200 μs |       16000 B |
| ResetAllVolatileData                    |    19,541.575 μs |   1,229.888 μs |     190.3265 μs |    19,504.250 μs |       16000 B |
| ConnectionReopenAfterClose              |    21,474.750 μs |  12,529.509 μs |   1,938.9554 μs |    20,762.400 μs |       14952 B |
| FluentSchemaBuild                       |        10.220 μs |       5.414 μs |       1.4061 μs |        10.500 μs |         216 B |
| FluentSeed100                           |        60.840 μs |     115.315 μs |      29.9469 μs |        71.500 μs |        8040 B |
| FluentSeed1000                          |       140.600 μs |      71.068 μs |      10.9979 μs |       140.450 μs |       80040 B |
| FluentScenarioCompose                   |        32.025 μs |      24.637 μs |       3.8126 μs |        32.450 μs |        1320 B |
| SchemaSnapshotExport                    |        34.840 μs |      51.036 μs |      13.2538 μs |        42.200 μs |         264 B |
| SchemaSnapshotToJson                    |       100.375 μs |      15.735 μs |       2.4350 μs |        99.950 μs |         344 B |
| SchemaSnapshotLoadJson                  |        23.550 μs |      51.171 μs |      13.2889 μs |        15.750 μs |         368 B |
| SchemaSnapshotApply                     |        25.380 μs |      18.035 μs |       4.6837 μs |        26.300 μs |         264 B |
| SchemaSnapshotRoundTrip                 |       103.620 μs |      47.843 μs |      12.4247 μs |        97.700 μs |        1040 B |
| SchemaSnapshotCompare                   |       138.230 μs |     192.418 μs |      49.9705 μs |       122.950 μs |        4856 B |
| TemporalCurrentTimestamp                |     6,870.630 μs |   2,969.411 μs |     771.1467 μs |     7,026.050 μs |       21824 B |
| TemporalDateAdd                         |     3,128.200 μs |     740.692 μs |     114.6230 μs |     3,134.900 μs |       21944 B |
| TemporalNowWhere                        |     3,501.700 μs |   1,815.535 μs |     471.4886 μs |     3,585.000 μs |       21888 B |
| TemporalNowOrderBy                      |     3,650.860 μs |   1,017.644 μs |     264.2790 μs |     3,704.300 μs |       22040 B |
| TemporalFieldMatrix                     |   561,345.160 μs |  26,309.306 μs |   6,832.4431 μs |   559,422.000 μs |      105488 B |
| TemporalComparisonMatrix                |   556,548.190 μs |  48,782.460 μs |  12,668.6499 μs |   553,453.750 μs |       83736 B |
| TemporalArithmeticMatrix                |   562,357.850 μs |  33,219.672 μs |   5,140.7809 μs |   562,391.250 μs |       93912 B |
| TemporalDateTrunc                       |        16.900 μs |      29.690 μs |       7.7104 μs |        19.400 μs |             - |
| TemporalTimeZoneOffset                  |        10.525 μs |       5.206 μs |       0.8057 μs |        10.200 μs |             - |
| TemporalFromParts                       |        11.600 μs |       6.227 μs |       1.6171 μs |        11.000 μs |             - |
| TemporalEndOfMonth                      |        10.320 μs |       6.411 μs |       1.6649 μs |        10.500 μs |             - |
| TemporalDateDiffBig                     |        10.660 μs |      18.392 μs |       4.7763 μs |        10.500 μs |             - |
| SavepointCreate                         |     3,966.375 μs |   1,644.668 μs |     254.5142 μs |     3,868.900 μs |        3680 B |
| RollbackToSavepoint                     |   535,638.160 μs |  77,696.502 μs |  20,177.5349 μs |   537,178.900 μs |       43440 B |
| ReleaseSavepoint                        |     9,973.490 μs |   2,465.831 μs |     640.3684 μs |    10,063.750 μs |        6008 B |
| NestedSavepointFlow                     |   545,666.070 μs |  95,645.691 μs |  24,838.8823 μs |   539,849.050 μs |       51512 B |
| TransactionCommit                       |   592,464.320 μs |  55,298.063 μs |  14,360.7314 μs |   589,445.900 μs |       35576 B |
| TransactionRollback                     |   525,683.975 μs |  93,010.666 μs |  14,393.5034 μs |   529,340.850 μs |       35576 B |
| TransactionalUpdateDeleteCommit         |   604,256.390 μs |  67,341.260 μs |  17,488.3115 μs |   606,741.650 μs |       60608 B |
| ParameterTransactionCommit              |   608,200.180 μs |  81,755.568 μs |  21,231.6614 μs |   616,636.000 μs |      164400 B |
| ParameterTransactionRollback            |   576,598.425 μs |  80,043.682 μs |  12,386.8484 μs |   577,054.800 μs |       91048 B |
| TempTableRollback                       |     5,219.570 μs |   2,364.670 μs |     614.0973 μs |     4,994.750 μs |       27232 B |
