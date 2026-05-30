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
| Method                                  | Mean [μs]      | Error [μs]     | StdDev [μs]     | Median [μs]    | Allocated [B] |
|---------------------------------------- |---------------:|---------------:|----------------:|---------------:|--------------:|
| CteSimple                               |   1,851.840 μs |   1,051.231 μs |     273.0013 μs |   1,743.600 μs |        2112 B |
| SelectCteSimple                         |   2,979.550 μs |   3,340.623 μs |     516.9651 μs |   3,072.900 μs |        2112 B |
| WindowRowNumber                         |   2,380.600 μs |     919.703 μs |     238.8440 μs |   2,376.100 μs |        3248 B |
| WindowLag                               |   1,477.360 μs |     449.972 μs |     116.8564 μs |   1,419.800 μs |        2888 B |
| SelectExistsPredicate                   |   2,106.700 μs |     460.260 μs |     119.5280 μs |   2,024.700 μs |        2888 B |
| SelectNotExistsPredicate                |   2,263.220 μs |     857.812 μs |     222.7710 μs |   2,163.300 μs |        3008 B |
| SelectLeftJoinAntiJoin                  |   1,310.975 μs |     680.546 μs |     105.3152 μs |   1,354.300 μs |        2696 B |
| SelectCorrelatedCount                   |   2,410.800 μs |     665.572 μs |     172.8469 μs |   2,427.300 μs |        3600 B |
| SelectScalarCaseMatrix                  |   2,165.225 μs |     473.831 μs |      73.3258 μs |   2,135.450 μs |       28936 B |
| GroupByHaving                           |   2,438.750 μs |     621.995 μs |      96.2544 μs |   2,443.600 μs |        2944 B |
| SelectGroupByHaving                     |   1,657.875 μs |     440.576 μs |      68.1796 μs |   1,684.600 μs |        2632 B |
| UnionAllProjection                      |   2,540.600 μs |   1,472.039 μs |     227.7997 μs |   2,589.050 μs |        2784 B |
| SelectUnionAllProjection                |   2,109.680 μs |   1,048.418 μs |     272.2709 μs |   2,043.900 μs |        2784 B |
| UnionDistinctProjection                 |   1,612.250 μs |   1,069.373 μs |     277.7127 μs |   1,668.950 μs |        2640 B |
| SelectUnionDistinctProjection           |   1,553.150 μs |     666.269 μs |     103.1059 μs |   1,569.050 μs |        2952 B |
| DistinctProjection                      |   2,319.740 μs |   1,348.603 μs |     350.2279 μs |   2,274.900 μs |        2552 B |
| SelectDistinctProjection                |   2,023.360 μs |   1,002.399 μs |     260.3198 μs |   1,995.100 μs |        2240 B |
| MultiJoinAggregate                      |   2,726.625 μs |     731.817 μs |     113.2495 μs |   2,746.100 μs |        4024 B |
| SelectMultiJoinAggregate                |   2,906.950 μs |   1,507.446 μs |     233.2789 μs |   3,006.000 μs |        4024 B |
| SelectScalarSubquery                    |   1,829.700 μs |     759.303 μs |     197.1885 μs |   1,810.300 μs |        2072 B |
| SelectInSubquery                        |   1,944.340 μs |     759.806 μs |     197.3192 μs |   1,982.400 μs |        2832 B |
| SelectNotInSubquery                     |   1,925.040 μs |     281.673 μs |      73.1496 μs |   1,902.500 μs |        2952 B |
| SelectBetweenLikeOrderByMatrix          |   2,103.430 μs |     945.801 μs |     245.6215 μs |   2,061.050 μs |        9960 B |
| CrossApplyProjection                    |   2,108.480 μs |   1,201.265 μs |     311.9647 μs |   2,226.800 μs |        3576 B |
| SelectCrossApplyProjection              |   2,151.500 μs |   1,040.648 μs |     270.2531 μs |   2,027.100 μs |        3576 B |
| OuterApplyProjection                    |   1,485.250 μs |     506.322 μs |     131.4903 μs |   1,469.750 μs |        3792 B |
| SelectOuterApplyProjection              |   2,146.200 μs |     352.020 μs |      54.4755 μs |   2,137.950 μs |        3480 B |
| PagedNameProjection                     |   1,265.175 μs |     436.893 μs |      67.6097 μs |   1,269.850 μs |       10048 B |
| SelectPagedNameProjection               |   2,365.120 μs |   2,295.583 μs |     596.1556 μs |   2,282.500 μs |       10048 B |
| ParseSimpleSelect                       |      16.140 μs |      30.506 μs |       7.9223 μs |      12.600 μs |         360 B |
| ParseComplexJoin                        |      13.180 μs |      16.372 μs |       4.2517 μs |      15.400 μs |        2184 B |
| ParseInsertReturning                    |      14.300 μs |      22.058 μs |       5.7284 μs |      15.100 μs |        1040 B |
| ParseOnConflictDoUpdate                 |      14.740 μs |      19.117 μs |       4.9647 μs |      15.000 μs |        1616 B |
| ParseAutoDialectTopLimitFetch           |      14.050 μs |       4.237 μs |       0.6557 μs |      14.250 μs |         648 B |
| PivotCount                              |   2,034.520 μs |     570.353 μs |     148.1189 μs |   2,073.000 μs |        2200 B |
| SelectPivotCount                        |   1,591.000 μs |     543.558 μs |      84.1163 μs |   1,591.300 μs |        2016 B |
| ReturningInsert                         |  23,734.425 μs |   5,562.822 μs |     860.8529 μs |  23,676.900 μs |       10824 B |
| BatchReturningInsert                    |  24,780.380 μs |   6,177.586 μs |   1,604.2995 μs |  25,211.900 μs |       10512 B |
| ReturningUpdate                         |  32,407.625 μs |  10,009.439 μs |   1,548.9717 μs |  32,594.150 μs |       13656 B |
| MergeBasic                              |  34,814.440 μs |  10,863.578 μs |   2,821.2367 μs |  35,307.200 μs |       13456 B |
| RelationalComposite                     |  49,354.000 μs |  50,121.644 μs |  13,016.4317 μs |  50,256.400 μs |       81640 B |
| SelectRelationalComposite               |  31,484.050 μs |  10,033.661 μs |   2,605.7098 μs |  31,569.650 μs |       79768 B |
| SelectApplyProjection                   |   2,834.800 μs |     303.690 μs |      46.9963 μs |   2,834.600 μs |        6928 B |
| SelectWindowFunctions                   |   4,217.360 μs |     864.824 μs |     224.5921 μs |   4,296.800 μs |        8264 B |
| SelectScalarSubqueryCaseMatrix          |   2,968.390 μs |   1,028.728 μs |     267.1575 μs |   3,085.750 μs |       28936 B |
| SelectRangeAndPivot                     | 114,268.100 μs |  19,500.986 μs |   3,017.7992 μs | 114,648.500 μs |       39816 B |
| InListPredicate                         |   2,415.010 μs |     809.356 μs |     210.1873 μs |   2,390.050 μs |        2680 B |
| BetweenPredicate                        |   2,111.730 μs |   1,003.253 μs |     260.5415 μs |   2,131.550 μs |        2896 B |
| LikePredicate                           |   3,218.370 μs |     536.628 μs |     139.3605 μs |   3,301.550 μs |        2480 B |
| NotLikePredicate                        |   4,033.060 μs |   1,376.985 μs |     357.5985 μs |   3,945.700 μs |        3096 B |
| NotEqualPredicate                       |   4,071.875 μs |   1,842.490 μs |     285.1273 μs |   4,052.400 μs |        3400 B |
| EqualPredicate                          |   4,116.170 μs |   2,488.755 μs |     646.3218 μs |   3,873.250 μs |        2784 B |
| GreaterThanPredicate                    |   4,968.720 μs |   6,193.807 μs |   1,608.5121 μs |   4,016.700 μs |        2976 B |
| LessThanPredicate                       |   5,595.200 μs |  16,441.432 μs |   2,544.3297 μs |   4,821.350 μs |        2664 B |
| GreaterThanOrEqualPredicate             |   3,863.150 μs |   1,751.464 μs |     454.8496 μs |   3,934.150 μs |        2872 B |
| LessThanOrEqualPredicate                |   3,385.440 μs |   1,147.027 μs |     297.8792 μs |   3,253.200 μs |        3184 B |
| NotInSubqueryNull                       |   2,788.375 μs |   2,257.371 μs |     349.3306 μs |   2,663.500 μs |        2256 B |
| SelectInListPredicate                   |   3,119.000 μs |     827.591 μs |     214.9228 μs |   3,032.400 μs |        2680 B |
| SelectBetweenPredicate                  |   3,245.830 μs |     451.017 μs |     117.1277 μs |   3,271.250 μs |        3208 B |
| SelectLikePredicate                     |   3,780.810 μs |   1,524.996 μs |     396.0365 μs |   3,817.850 μs |        2480 B |
| SelectNotLikePredicate                  |   1,710.660 μs |   1,155.220 μs |     300.0070 μs |   1,660.900 μs |        3096 B |
| SelectNotEqualPredicate                 |   2,372.225 μs |     883.737 μs |     136.7592 μs |   2,348.800 μs |        3400 B |
| SelectEqualPredicate                    |   1,896.550 μs |     682.667 μs |     105.6434 μs |   1,916.000 μs |        2784 B |
| SelectGreaterThanPredicate              |   1,940.100 μs |     618.562 μs |     160.6386 μs |   2,021.900 μs |        2664 B |
| SelectLessThanPredicate                 |   3,210.350 μs |   7,516.784 μs |   1,163.2306 μs |   2,928.200 μs |        2976 B |
| SelectGreaterThanOrEqualPredicate       |   3,782.860 μs |   3,267.247 μs |     848.4938 μs |   3,367.200 μs |        3184 B |
| SelectLessThanOrEqualPredicate          |   2,915.430 μs |   2,792.441 μs |     725.1880 μs |   2,915.250 μs |        3184 B |
| SelectNotInSubqueryNull                 |   1,994.200 μs |     328.657 μs |      50.8601 μs |   1,990.300 μs |        2256 B |
| SelectBetweenLikeOrderBy                |   1,885.860 μs |   1,330.385 μs |     345.4968 μs |   1,843.700 μs |        9960 B |
| CteMaterializedHint                     |   2,396.400 μs |   2,581.605 μs |     399.5063 μs |   2,313.050 μs |        2104 B |
| SelectCteMaterializedHint               |   1,850.075 μs |     892.540 μs |     138.1215 μs |   1,885.200 μs |        2104 B |
| DistinctOnProjection                    |   2,628.760 μs |     874.604 μs |     227.1320 μs |   2,630.800 μs |        3320 B |
| SelectDistinctOnProjection              |   2,020.560 μs |   1,087.208 μs |     282.3445 μs |   1,903.700 μs |        3632 B |
| OrderByNameMatrix                       |   1,600.080 μs |     836.972 μs |     217.3589 μs |   1,497.500 μs |       12936 B |
| SelectOrderByName                       |   2,846.450 μs |     640.836 μs |      99.1700 μs |   2,857.950 μs |       12936 B |
| SelectOrderByNameMatrix                 |   2,300.850 μs |     805.685 μs |     209.2339 μs |   2,295.150 μs |       13248 B |
| OrderByOrdinalMatrix                    |   1,719.770 μs |   1,061.059 μs |     275.5537 μs |   1,562.550 μs |       17216 B |
| SelectOrderByOrdinal                    |   1,722.800 μs |   1,170.737 μs |     181.1728 μs |   1,765.850 μs |       17216 B |
| SelectOrderByOrdinalMatrix              |   1,957.540 μs |   1,018.983 μs |     264.6267 μs |   1,887.000 μs |       16904 B |
| OrderByNameDescendingMatrix             |   2,442.500 μs |     670.042 μs |     174.0077 μs |   2,412.100 μs |       12944 B |
| SelectOrderByNameDescending             |   2,672.625 μs |     876.548 μs |     135.6468 μs |   2,694.450 μs |       13256 B |
| SelectOrderByNameDescendingMatrix       |   2,767.180 μs |   1,407.937 μs |     365.6368 μs |   2,861.300 μs |       13256 B |
| NamePaginationMatrix                    |   2,982.425 μs |   1,439.922 μs |     222.8295 μs |   2,929.200 μs |       13264 B |
| SelectNamePaginationMatrix              |   1,882.650 μs |     441.176 μs |      68.2725 μs |   1,884.200 μs |       13576 B |
| GroupByNameInitialMatrix                |   2,449.400 μs |   1,396.185 μs |     362.5848 μs |   2,370.700 μs |       46536 B |
| SelectGroupByNameInitialMatrix          |   2,762.270 μs |     801.457 μs |     208.1358 μs |   2,687.050 μs |       46536 B |
| GroupByNameHavingMatrix                 |   3,587.340 μs |   2,640.306 μs |     685.6790 μs |   3,487.400 μs |       12304 B |
| SelectGroupByNameHaving                 |   3,986.200 μs |   2,175.160 μs |     564.8821 μs |   4,131.400 μs |       12616 B |
| SelectGroupByNameHavingMatrix           |   3,481.060 μs |   1,614.518 μs |     419.2851 μs |   3,329.600 μs |       12304 B |
| GroupByOrdinalMatrix                    |   2,346.225 μs |   1,487.097 μs |     230.1299 μs |   2,429.400 μs |       16488 B |
| SelectGroupByOrdinal                    |   2,035.570 μs |     961.441 μs |     249.6832 μs |   1,946.850 μs |       16488 B |
| SelectGroupByOrdinalMatrix              |   2,791.440 μs |   1,788.367 μs |     464.4332 μs |   2,859.700 μs |       16488 B |
| DistinctOrderByOrdinalMatrix            |   2,220.080 μs |   1,280.502 μs |     332.5424 μs |   2,225.700 μs |       16392 B |
| SelectDistinctOrderByOrdinal            |   1,770.775 μs |     389.835 μs |      60.3275 μs |   1,767.650 μs |       16704 B |
| SelectDistinctOrderByOrdinalMatrix      |   2,227.340 μs |     679.425 μs |     176.4446 μs |   2,281.000 μs |       16392 B |
| DistinctLikeOrderByOrdinalMatrix        |   1,788.200 μs |     989.285 μs |     256.9142 μs |   1,825.000 μs |       13176 B |
| SelectDistinctLikeOrderByOrdinal        |   1,755.500 μs |     835.358 μs |     129.2726 μs |   1,773.000 μs |       13176 B |
| SelectDistinctLikeOrderByOrdinalMatrix  |   2,177.100 μs |   1,648.459 μs |     255.1008 μs |   2,206.750 μs |       13176 B |
| JoinTypedExpressionMatrix               |   2,210.180 μs |   1,021.305 μs |     265.2298 μs |   2,366.600 μs |       43176 B |
| JoinNullAggregateMatrix                 |   3,208.200 μs |     789.205 μs |     122.1303 μs |   3,209.250 μs |       47072 B |
| JoinCastNullMatrix                      |   2,265.325 μs |     493.164 μs |      76.3176 μs |   2,282.100 μs |       53088 B |
| JoinCastTextComparisonMatrix            |   2,658.600 μs |   1,248.845 μs |     324.3210 μs |   2,863.100 μs |       53160 B |
| JoinHavingCastMatrix                    |   2,587.060 μs |   1,264.903 μs |     328.4913 μs |   2,536.800 μs |       19664 B |
| JoinLengthNumericMatrix                 |   2,871.500 μs |   1,878.074 μs |     487.7300 μs |   2,628.900 μs |       60208 B |
| JoinTextCaseLengthMatrix                |   2,209.750 μs |     624.382 μs |      96.6238 μs |   2,236.550 μs |       63392 B |
| JoinDistinctCaseMatrix                  |   1,753.150 μs |     526.983 μs |      81.5511 μs |   1,753.050 μs |       29216 B |
| JoinDistinctHavingMatrix                |   1,968.900 μs |     627.314 μs |      97.0775 μs |   1,989.350 μs |       21176 B |
| SelectJoinTypedExpressionMatrix         |   2,780.740 μs |     774.891 μs |     201.2367 μs |   2,692.200 μs |       42864 B |
| SelectJoinNullAggregateMatrix           |   3,137.520 μs |     457.630 μs |     118.8450 μs |   3,172.900 μs |       47072 B |
| SelectJoinCastNullMatrix                |   2,196.960 μs |     496.236 μs |     128.8709 μs |   2,166.900 μs |       52776 B |
| SelectJoinCastTextComparisonMatrix      |   3,869.000 μs |   1,870.494 μs |     289.4610 μs |   3,926.950 μs |       53472 B |
| SelectJoinHavingCastMatrix              |   2,721.020 μs |   1,112.751 μs |     288.9778 μs |   2,660.000 μs |       19976 B |
| SelectJoinLengthNumericMatrix           |   2,679.220 μs |     963.442 μs |     250.2028 μs |   2,580.600 μs |       60392 B |
| SelectJoinTextCaseLengthMatrix          |   2,585.800 μs |   1,220.531 μs |     188.8786 μs |   2,637.850 μs |       63392 B |
| SelectJoinDistinctCaseMatrix            |   2,037.180 μs |     536.449 μs |     139.3140 μs |   2,014.300 μs |       28904 B |
| SelectJoinDistinctHavingMatrix          |   2,796.500 μs |     393.493 μs |     102.1888 μs |   2,766.400 μs |       21176 B |
| SelectJoinTemporalMatrix                |   1,995.710 μs |     650.043 μs |     168.8141 μs |   2,004.050 μs |       33232 B |
| SelectJoinWindowMatrix                  |   2,300.240 μs |     976.262 μs |     253.5322 μs |   2,217.800 μs |       25304 B |
| SelectJoinWindowTemporalMatrix          |   2,391.100 μs |     798.543 μs |     207.3790 μs |   2,362.800 μs |       36416 B |
| SelectJoinWindowAggregateTemporalMatrix |   3,986.900 μs |   4,329.468 μs |   1,124.3490 μs |   3,460.900 μs |       44568 B |
| StringSplitProjection                   |       8.180 μs |      14.782 μs |       3.8389 μs |       9.100 μs |             - |
| SelectStringSplitFunction               |       6.220 μs |      14.089 μs |       3.6588 μs |       7.700 μs |             - |
| ForJsonPathProjection                   |       9.860 μs |      14.176 μs |       3.6814 μs |       8.300 μs |             - |
| SelectForJsonPath                       |       8.200 μs |      16.760 μs |       2.5936 μs |       9.150 μs |             - |
| JoinWindowTemporalMatrix                |   2,396.580 μs |     822.221 μs |     213.5281 μs |   2,336.000 μs |       36728 B |
| JoinTemporalMatrix                      |   1,855.875 μs |     797.748 μs |     123.4524 μs |   1,823.900 μs |       32920 B |
| JoinWindowMatrix                        |   1,946.020 μs |     634.993 μs |     164.9056 μs |   1,898.000 μs |       25304 B |
| JoinWindowAggregateTemporalMatrix       |   2,598.140 μs |   1,297.150 μs |     336.8658 μs |   2,435.400 μs |       44568 B |
| ApplyTemporalComposite                  |   7,315.590 μs |   2,097.701 μs |     544.7662 μs |   7,630.550 μs |       39640 B |
| SelectApplyTemporalComposite            |   4,675.720 μs |   1,539.449 μs |     399.7900 μs |   4,785.000 μs |       39640 B |
| ApplyWindowTemporalComposite            |   6,990.100 μs |     736.041 μs |     191.1476 μs |   7,092.800 μs |       68336 B |
| SelectApplyWindowTemporalComposite      |   8,310.700 μs |   1,187.729 μs |     308.4496 μs |   8,163.900 μs |       67400 B |
| PartitionPruningSelect                  |   1,669.940 μs |     709.889 μs |     184.3558 μs |   1,669.700 μs |        3384 B |
| SelectPartitionPruning                  |   2,006.000 μs |   1,317.978 μs |     342.2747 μs |   2,017.100 μs |        3072 B |
| WindowLead                              |   2,789.200 μs |   2,328.256 μs |     604.6406 μs |   3,038.300 μs |        2904 B |
| WindowRankDenseRank                     |     203.540 μs |      36.644 μs |       9.5165 μs |     206.300 μs |        7472 B |
| WindowFirstLastValue                    |     214.980 μs |     113.709 μs |      29.5299 μs |     206.300 μs |        7472 B |
| WindowNtile                             |     186.120 μs |     118.531 μs |      30.7822 μs |     179.500 μs |        7088 B |
| WindowPercentRankCumeDist               |     111.120 μs |     122.135 μs |      31.7180 μs |     104.400 μs |        7360 B |
| WindowNthValue                          |     162.010 μs |     172.123 μs |      44.6998 μs |     164.350 μs |        7304 B |
| SelectWindowRankDenseRank               |     176.550 μs |     237.527 μs |      36.7575 μs |     189.200 μs |        7352 B |
| SelectWindowFirstLastValue              |     156.380 μs |      52.801 μs |      13.7123 μs |     153.800 μs |        7560 B |
| SelectWindowNtile                       |     206.220 μs |     125.240 μs |      32.5244 μs |     203.000 μs |        6816 B |
| SelectWindowPercentRankCumeDist         |     155.780 μs |     142.515 μs |      37.0107 μs |     168.800 μs |        7360 B |
| SelectWindowNthValue                    |     178.460 μs |     168.587 μs |      43.7816 μs |     186.900 μs |        7088 B |
| InsertBatch10                           |  62,982.600 μs |  29,964.021 μs |   4,636.9654 μs |  60,756.400 μs |       26232 B |
| BatchInsert10                           |  18,544.380 μs |   2,774.535 μs |     720.5380 μs |  18,864.000 μs |       13888 B |
| BatchInsert100                          |  25,543.925 μs |  13,932.349 μs |   2,156.0464 μs |  26,061.400 μs |       46344 B |
| BatchMixedReadWrite                     |  27,072.975 μs |  13,184.137 μs |   2,040.2598 μs |  26,409.900 μs |       13120 B |
| BatchScalar                             |  26,661.925 μs |   4,789.625 μs |     741.1998 μs |  26,566.450 μs |       13632 B |
| BatchNonQuery                           |  32,333.640 μs |  14,175.159 μs |   3,681.2439 μs |  31,704.400 μs |       14472 B |
| BatchReaderMultiResult                  |  29,777.000 μs |   7,193.514 μs |   1,113.2043 μs |  29,362.050 μs |       13320 B |
| BatchTransactionControl                 |  26,606.580 μs |   4,319.997 μs |   1,121.8896 μs |  26,600.300 μs |       10480 B |
| ParseMultiStatementBatch                |      15.300 μs |      21.830 μs |       5.6692 μs |      18.200 μs |        2488 B |
| RowCountInBatch                         |  20,527.300 μs |   1,433.611 μs |     221.8529 μs |  20,525.450 μs |       11840 B |
| BatchRowCountInBatch                    |  22,180.200 μs |   4,677.686 μs |     723.8771 μs |  22,425.000 μs |       11528 B |
| RowCountAfterInsert                     |  18,511.525 μs |   4,854.876 μs |     751.2975 μs |  18,690.700 μs |        8536 B |
| RowCountAfterUpdate                     |  27,895.480 μs |   7,148.305 μs |   1,856.3921 μs |  27,617.800 μs |       11880 B |
| RowCountAfterSelect                     |   1,885.890 μs |     972.488 μs |     252.5521 μs |   1,822.350 μs |        2480 B |
| ConnectionOpen                          |  18,639.225 μs |   7,813.651 μs |   1,209.1711 μs |  18,802.250 μs |      103936 B |
| CreateSchema                            |  14,142.860 μs |   4,987.499 μs |   1,295.2377 μs |  13,660.000 μs |        5072 B |
| CreateTable                             |  15,032.240 μs |   2,599.602 μs |     675.1085 μs |  15,017.800 μs |        5072 B |
| InsertSingle                            |  22,916.400 μs |   4,135.168 μs |     639.9218 μs |  23,107.650 μs |       10824 B |
| InsertCustomStartId                     |  28,159.680 μs |   4,755.200 μs |   1,234.9104 μs |  28,681.000 μs |       15072 B |
| InsertDefaultColumns                    |  22,953.500 μs |   8,567.526 μs |   2,224.9593 μs |  21,522.600 μs |       24816 B |
| InsertNullableColumns                   |  20,884.340 μs |   5,127.077 μs |   1,331.4856 μs |  20,237.700 μs |       23232 B |
| InsertNotNullWithoutDefault             |  17,184.325 μs |   8,700.586 μs |   1,346.4253 μs |  17,471.650 μs |       29344 B |
| CheckConstraintsValidInsert             |  19,029.625 μs |   3,908.890 μs |     604.9051 μs |  19,111.650 μs |       23088 B |
| CheckConstraintsInvalidInsert           |  17,180.900 μs |   2,079.610 μs |     540.0680 μs |  17,356.400 μs |       37928 B |
| CheckConstraintsInvalidUpdate           |  22,225.900 μs |   4,803.562 μs |   1,247.4698 μs |  22,214.900 μs |       43768 B |
| InsertBatch100                          | 645,122.650 μs | 708,573.944 μs | 184,014.4036 μs | 635,572.850 μs |      179304 B |
| InsertBatch100Parallel                  | 571,521.020 μs | 644,435.749 μs | 167,357.9180 μs | 651,935.800 μs |    11166392 B |
| SelectByPk                              |   2,445.260 μs |     556.135 μs |     144.4264 μs |   2,462.200 μs |        2448 B |
| SelectJoin                              |   1,762.500 μs |   1,218.178 μs |     316.3569 μs |   1,577.200 μs |        2488 B |
| SelectJoinCount                         |   2,035.200 μs |   2,113.214 μs |     548.7949 μs |   1,843.800 μs |        2488 B |
| AllRowsCount                            |  12,378.050 μs |   2,360.655 μs |     365.3140 μs |  12,340.400 μs |        5632 B |
| SelectAllRowsCount                      |  10,600.675 μs |   2,108.578 μs |     326.3047 μs |  10,683.950 μs |        6256 B |
| AllRowsSnapshot                         |  13,795.120 μs |   2,843.095 μs |     738.3427 μs |  13,640.000 μs |        5352 B |
| SelectAllRowsSnapshot                   |  12,350.025 μs |   2,850.039 μs |     441.0467 μs |  12,496.050 μs |        5976 B |
| UpdateByPk                              |  29,133.380 μs |   2,955.924 μs |     767.6441 μs |  29,355.800 μs |       13656 B |
| UpdateDeleteRoundTrip                   |  41,705.950 μs |   6,162.220 μs |   1,600.3090 μs |  41,598.750 μs |       16552 B |
| ParameterUpdateDeleteRoundTrip          |  41,610.060 μs |  14,702.078 μs |   3,818.0829 μs |  42,702.800 μs |       16552 B |
| DeleteByPk                              |  34,553.050 μs |   9,405.689 μs |   2,442.6276 μs |  33,738.950 μs |       13936 B |
| ParameterProjection                     |  15,442.625 μs |   4,042.569 μs |     625.5921 μs |  15,246.050 μs |       29488 B |
| ParameterInsertSingle                   |  19,114.025 μs |   1,576.527 μs |     243.9693 μs |  19,109.500 μs |       19632 B |
| ParameterInsertRoundTrip                |  31,143.880 μs |   7,036.732 μs |   1,827.4171 μs |  30,809.400 μs |       80936 B |
| ParameterInsertNullRoundTrip            |  19,199.925 μs |   3,758.337 μs |     581.6068 μs |  19,392.600 μs |       38504 B |
| ParameterSelectByNameMatrix             |   2,159.350 μs |     602.380 μs |     156.4363 μs |   2,114.950 μs |        8152 B |
| ParameterSelectByIdMatrix               |   1,580.400 μs |     147.313 μs |      38.2568 μs |   1,573.800 μs |        7912 B |
| ParameterRoundTripMatrix                |  22,089.880 μs |   3,344.149 μs |     868.4648 μs |  21,657.600 μs |       39480 B |
| ParameterTypeMatrix                     |  19,686.660 μs |   8,079.974 μs |   2,098.3435 μs |  18,439.400 μs |       59016 B |
| ParameterDateCurrencyMatrix             |  15,814.540 μs |   3,050.769 μs |     792.2750 μs |  15,915.800 μs |       23416 B |
| SelectParameterByName                   |   1,686.140 μs |     923.699 μs |     239.8817 μs |   1,743.200 μs |        8152 B |
| SelectParameterById                     |   2,250.540 μs |     772.328 μs |     200.5713 μs |   2,255.800 μs |        8224 B |
| SelectParameterRoundTripMatrix          |  21,524.140 μs |   2,772.699 μs |     720.0611 μs |  21,417.500 μs |       39480 B |
| SelectParameterTypeMatrix               |  15,168.880 μs |   4,294.572 μs |   1,115.2868 μs |  15,527.800 μs |       59016 B |
| SelectParameterDateCurrencyMatrix       |  15,782.150 μs |   1,867.058 μs |     288.9293 μs |  15,734.450 μs |       23416 B |
| TypedFieldStorageMatrix                 |  48,615.620 μs |  17,958.882 μs |   4,663.8646 μs |  47,962.700 μs |      213168 B |
| TypedFieldFunctionMatrix                |  30,823.970 μs |   3,243.198 μs |     842.2483 μs |  30,843.850 μs |       82512 B |
| TypedFieldCalculationMatrix             |  32,421.700 μs |  10,152.301 μs |   1,571.0798 μs |  32,187.200 μs |       73760 B |
| TypedFieldAndFunctionBlend              |  44,306.925 μs |  19,588.276 μs |   3,031.3074 μs |  45,096.450 μs |       31736 B |
| TypedFieldCompoundPredicateMatrix       |  27,076.025 μs |   6,646.450 μs |   1,028.5455 μs |  27,234.500 μs |       14608 B |
| TypedFieldCastCalculationMatrix         |  32,647.080 μs |   8,511.507 μs |   2,210.4114 μs |  32,265.000 μs |       81088 B |
| CastCalculationMatrix                   |  26,415.050 μs |   5,881.800 μs |     910.2150 μs |  26,327.950 μs |       81088 B |
| TypedFieldNullComparisonMatrix          |  41,986.480 μs |  23,267.619 μs |   6,042.5266 μs |  40,565.500 μs |       65984 B |
| NullComparisonMatrix                    |  28,497.975 μs |   4,960.935 μs |     767.7102 μs |  28,772.250 μs |       65672 B |
| TypedFieldTextLengthMatrix              |  34,286.460 μs |   4,705.403 μs |   1,221.9782 μs |  34,809.300 μs |       70168 B |
| TextLengthMatrix                        |  28,655.280 μs |   6,221.853 μs |   1,615.7954 μs |  28,605.400 μs |       70480 B |
| TypedFieldTextCaseMatrix                |  30,295.000 μs |   3,319.932 μs |     513.7631 μs |  30,360.300 μs |       87400 B |
| TextCaseMatrix                          |  26,767.025 μs |   8,346.659 μs |   1,291.6548 μs |  27,090.050 μs |       87712 B |
| TypedFieldPredicateMatrix               |  30,526.810 μs |   5,909.922 μs |   1,534.7880 μs |  30,852.150 μs |       53968 B |
| StoredProcedureCall                     |       6.300 μs |      11.765 μs |       3.0553 μs |       6.500 μs |             - |
| SequenceNextValue                       |  18,262.700 μs |   1,525.903 μs |     396.2721 μs |  18,277.300 μs |        8696 B |
| SequenceNextValues                      |  16,468.220 μs |   4,941.835 μs |   1,283.3788 μs |  16,207.800 μs |        9008 B |
| SequenceCurrentValue                    |  21,907.350 μs |   4,601.520 μs |     712.0903 μs |  22,222.050 μs |       11272 B |
| SequenceInsertRoundTrip                 |     934.225 μs |     489.600 μs |      75.7661 μs |     957.300 μs |       26304 B |
| SequenceInsertExpression                |     890.375 μs |     980.933 μs |     151.8005 μs |     868.000 μs |        8208 B |
| SequenceSelectProjection                |  17,255.290 μs |   4,078.187 μs |   1,059.0923 μs |  16,910.950 μs |        7144 B |
| SequenceExpressionFilter                |  36,698.020 μs |   9,909.801 μs |   2,573.5438 μs |  37,136.600 μs |       15552 B |
| SequenceCaseWhereMatrix                 |  17,497.675 μs |   4,761.625 μs |     736.8668 μs |  17,452.400 μs |       11944 B |
| SequenceTemporalMatrix                  |  19,507.530 μs |   4,296.694 μs |   1,115.8377 μs |  19,572.850 μs |       11408 B |
| SequenceJoinAggregate                   |     311.460 μs |     110.800 μs |      28.7743 μs |     296.800 μs |       15616 B |
| ExecutionPlan                           |   2,033.070 μs |   1,437.654 μs |     373.3543 μs |   1,981.250 μs |        1960 B |
| ExecutionPlanSelect                     |   1,417.225 μs |     790.502 μs |     122.3310 μs |   1,411.750 μs |        1960 B |
| ExecutionPlanJoin                       |   2,046.960 μs |   1,083.374 μs |     281.3487 μs |   1,974.300 μs |        2480 B |
| ExecutionPlanDml                        |   4,612.275 μs |   1,004.953 μs |     155.5177 μs |   4,654.850 μs |        2184 B |
| DebugTraceSelect                        |   1,607.500 μs |   1,021.682 μs |     158.1065 μs |   1,660.350 μs |        2240 B |
| DebugTraceBatch                         |  20,975.125 μs |   3,737.470 μs |     578.3775 μs |  20,915.250 μs |        6488 B |
| DebugTraceJson                          |      65.720 μs |      52.411 μs |      13.6109 μs |      70.600 μs |         992 B |
| LastExecutionPlansHistory               |   3,569.550 μs |   1,660.965 μs |     257.0362 μs |   3,660.650 μs |        3424 B |
| ParseStringAggregateWithinGroup         |      10.480 μs |      19.128 μs |       4.9676 μs |      11.900 μs |        1144 B |
| Upsert                                  |  34,625.250 μs |  18,936.621 μs |   4,917.7802 μs |  32,134.450 μs |       13456 B |
| MergeInsertThenUpdate                   |  23,471.900 μs |   6,906.486 μs |   1,068.7864 μs |  23,552.350 μs |       17488 B |
| UpsertInsertThenUpdate                  |  30,145.360 μs |  11,076.039 μs |   2,876.4122 μs |  29,186.100 μs |       16072 B |
| StringAggregate                         |   1,901.625 μs |     618.532 μs |      95.7185 μs |   1,901.100 μs |        2288 B |
| DateScalar                              |   1,777.025 μs |     976.591 μs |     151.1286 μs |   1,829.200 μs |        2024 B |
| ScalarTemporalMatrix                    |   7,628.940 μs |   1,608.477 μs |     417.7162 μs |   7,480.500 μs |       10304 B |
| MathFunctions                           |  15,928.260 μs |   2,447.407 μs |     635.5839 μs |  15,899.100 μs |       18528 B |
| MathLogBaseFunction                     |   1,160.300 μs |     539.188 μs |      83.4399 μs |   1,160.850 μs |        2248 B |
| MathLog2Function                        |       8.080 μs |      11.349 μs |       2.9474 μs |       7.700 μs |             - |
| MathPiFunction                          |   1,616.880 μs |   1,530.233 μs |     397.3966 μs |   1,418.100 μs |        2048 B |
| MathRandFunction                        |       5.500 μs |      12.498 μs |       3.2458 μs |       7.000 μs |             - |
| MathRemainderFunction                   |       6.220 μs |       8.038 μs |       2.0873 μs |       6.800 μs |             - |
| MathTruncFunction                       |       5.325 μs |      12.333 μs |       1.9085 μs |       6.050 μs |             - |
| MathCotFunction                         |   1,438.125 μs |     552.212 μs |      85.4555 μs |   1,433.100 μs |        1776 B |
| MySqlUtilityMathFunctions               |       5.180 μs |       7.582 μs |       1.9690 μs |       6.200 μs |             - |
| GreatestLeastModFunctions               |   7,623.070 μs |   2,998.557 μs |     778.7156 μs |   7,295.250 μs |        4432 B |
| Db2AliasMathFunctions                   |       6.720 μs |      13.919 μs |       3.6148 μs |       7.600 μs |             - |
| FirebirdAliasMathFunctions              |       6.710 μs |       7.709 μs |       2.0020 μs |       6.750 μs |             - |
| MathTranscendentalFunctions             |   9,939.840 μs |   2,324.094 μs |     603.5599 μs |   9,645.600 μs |       12328 B |
| SqlServerMetadataFunctions              |     217.775 μs |     101.270 μs |      15.6717 μs |     218.300 μs |       24736 B |
| ScopeIdentity                           |     728.275 μs |     392.367 μs |      60.7192 μs |     725.250 μs |       24320 B |
| SqlServerSystemFunctions                |     458.725 μs |     219.280 μs |      33.9339 μs |     471.050 μs |       24648 B |
| SqlServerSpecialFunctions               |     465.475 μs |     267.317 μs |      41.3677 μs |     454.500 μs |       24392 B |
| SqlServerContextFunctions               |     200.460 μs |     150.298 μs |      39.0320 μs |     189.000 μs |       24424 B |
| SqlServerTransactionStateFunctions      |     216.180 μs |     257.563 μs |      66.8884 μs |     181.000 μs |       24464 B |
| SqlServerSessionFunctions               |     289.880 μs |     310.872 μs |      80.7326 μs |     262.600 μs |       24584 B |
| StringBasicFunctions                    |     606.240 μs |     369.006 μs |      95.8297 μs |     655.800 μs |       24352 B |
| StringUtilityFunctions                  |     283.900 μs |     525.558 μs |      81.3306 μs |     275.300 μs |       24432 B |
| StringMetadataFunctions                 |     247.975 μs |     126.437 μs |      19.5662 μs |     256.150 μs |       24400 B |
| StringEscape                            |       5.100 μs |      14.003 μs |       3.6366 μs |       2.900 μs |             - |
| Translate                               |       3.050 μs |      11.205 μs |       1.7340 μs |       3.300 μs |             - |
| FormatMessage                           |       6.875 μs |       2.658 μs |       0.4113 μs |       6.950 μs |             - |
| IsJson                                  |       6.600 μs |       3.581 μs |       0.9301 μs |       6.400 μs |             - |
| Format                                  |       7.540 μs |       5.084 μs |       1.3202 μs |       8.200 μs |             - |
| ParseFamily                             |     153.800 μs |      87.764 μs |      13.5816 μs |     153.400 μs |       24296 B |
| Soundex                                 |     238.260 μs |     143.185 μs |      37.1848 μs |     239.800 μs |       24272 B |
| Compression                             |     257.550 μs |     137.956 μs |      35.8268 μs |     246.850 μs |       24312 B |
| ApproxCountDistinct                     |     223.510 μs |     197.563 μs |      51.3065 μs |     208.250 μs |       24472 B |
| PercentileAggregateFunctions            |       6.220 μs |      15.499 μs |       4.0252 μs |       6.700 μs |             - |
| SqlServerAggregateFunctions             |     395.280 μs |     543.332 μs |     141.1015 μs |     325.000 μs |       24600 B |
| StringAggregateOrdered                  |   2,100.300 μs |     737.307 μs |     114.0990 μs |   2,109.100 μs |        2008 B |
| StringAggregateDistinct                 |  36,691.850 μs | 168,967.002 μs |  26,147.8306 μs |  35,558.900 μs |        2376 B |
| StringAggregateCustomSeparator          |  13,486.650 μs |  53,625.121 μs |   8,298.5468 μs |  10,964.500 μs |        2320 B |
| StringAggregateLargeGroup               |   3,613.020 μs |   2,946.688 μs |     765.2455 μs |   3,700.500 μs |        2064 B |
| StringAggregateSummaryMatrix            |   9,983.275 μs |   1,291.710 μs |     199.8936 μs |   9,920.700 μs |        7096 B |
| StringAggregateGroupCaseMatrix          |   2,438.240 μs |     766.321 μs |     199.0111 μs |   2,348.000 μs |       24880 B |
| StringAggregationSummaryMatrix          |   5,361.820 μs |   1,147.482 μs |     297.9973 μs |   5,407.300 μs |        7408 B |
| StringAggregationGroupCaseMatrix        |   2,442.060 μs |   1,000.094 μs |     259.7213 μs |   2,402.000 μs |       25192 B |
| StringAggregationVariants               |   8,621.070 μs |   3,779.639 μs |     981.5602 μs |   8,090.550 μs |       11056 B |
| SequenceNextValue                       |  18,248.000 μs |   1,523.390 μs |     395.6197 μs |  18,249.600 μs |        8696 B |
| ParseJsonExtract                        |      16.260 μs |       9.204 μs |       2.3902 μs |      17.400 μs |         800 B |
| JsonInsertCast                          |   1,727.680 μs |   1,422.620 μs |     369.4500 μs |   1,638.800 μs |        1848 B |
| JsonInsertCastReturnsNull               |   1,612.725 μs |     873.758 μs |     135.2150 μs |   1,595.800 μs |        2160 B |
| JsonScalarRead                          |   1,817.725 μs |   1,596.080 μs |     246.9951 μs |   1,789.650 μs |        1856 B |
| JsonPathRead                            |   2,380.480 μs |   1,911.829 μs |     496.4959 μs |   2,269.600 μs |        2208 B |
| JsonMissingPathRead                     |   1,492.075 μs |     809.114 μs |     125.2112 μs |   1,454.150 μs |        1832 B |
| JsonMissingPathReturnsNull              |   2,054.875 μs |     815.148 μs |     126.1451 μs |   2,098.800 μs |        2144 B |
| JsonQueryRootFragment                   |       7.275 μs |       5.312 μs |       0.8221 μs |       7.500 μs |             - |
| JsonModifyReplace                       |       6.490 μs |      14.463 μs |       3.7561 μs |       7.250 μs |             - |
| JsonTypedFieldMatrix                    |  27,135.280 μs |   2,973.592 μs |     772.2325 μs |  26,933.600 μs |       83696 B |
| JsonEachFromArray                       |   1,809.550 μs |   1,523.680 μs |     235.7912 μs |   1,766.450 μs |        2408 B |
| JsonEachFromObject                      |   1,569.275 μs |     980.373 μs |     151.7138 μs |   1,555.450 μs |        2304 B |
| JsonTreeStructure                       |       5.420 μs |      10.505 μs |       2.7280 μs |       6.400 μs |             - |
| OpenJsonArray                           |       5.575 μs |      14.327 μs |       2.2172 μs |       6.400 μs |             - |
| CreateTableWithFK                       |  36,288.040 μs |  11,442.737 μs |   2,971.6424 μs |  35,394.000 μs |       13960 B |
| CreateTableWithFKInsert                 |  40,415.400 μs |  14,382.282 μs |   2,225.6740 μs |  40,882.000 μs |       14384 B |
| InsertInTableWithFK                     |  37,000.130 μs |   4,469.664 μs |   1,160.7575 μs |  37,120.150 μs |       14072 B |
| DropTable                               |  12,134.325 μs |   1,941.896 μs |     300.5105 μs |  12,228.450 μs |        4656 B |
| TempTableCreateAndUse                   |  14,996.470 μs |   2,277.511 μs |     591.4624 μs |  14,768.150 μs |        7064 B |
| TempTableCrossConnectionIsolation       |  26,051.800 μs |   2,098.815 μs |     545.0557 μs |  26,311.000 μs |      129456 B |
| ResetVolatileData                       |  34,728.520 μs |   5,653.387 μs |   1,468.1665 μs |  33,927.500 μs |      208944 B |
| ResetAllVolatileData                    |  33,403.600 μs |   5,743.939 μs |     888.8809 μs |  33,548.750 μs |      208944 B |
| ConnectionReopenAfterClose              |  39,896.390 μs |   3,828.788 μs |     994.3241 μs |  40,046.650 μs |      207752 B |
| FluentSchemaBuild                       |      13.925 μs |      23.181 μs |       3.5874 μs |      15.600 μs |         216 B |
| FluentSeed100                           |      26.640 μs |      42.270 μs |      10.9774 μs |      21.400 μs |        8040 B |
| FluentSeed1000                          |     107.475 μs |      50.749 μs |       7.8534 μs |     104.100 μs |       80040 B |
| FluentScenarioCompose                   |      19.260 μs |      22.707 μs |       5.8969 μs |      20.700 μs |        1320 B |
| SchemaSnapshotExport                    |      15.150 μs |      26.596 μs |       6.9069 μs |      16.750 μs |         336 B |
| SchemaSnapshotToJson                    |      70.360 μs |      64.028 μs |      16.6279 μs |      73.300 μs |         432 B |
| SchemaSnapshotLoadJson                  |      27.025 μs |      57.789 μs |       8.9429 μs |      29.350 μs |         432 B |
| SchemaSnapshotApply                     |      19.190 μs |      47.383 μs |      12.3052 μs |      13.450 μs |         336 B |
| SchemaSnapshotRoundTrip                 |     109.270 μs |      64.051 μs |      16.6339 μs |     115.050 μs |        1192 B |
| SchemaSnapshotCompare                   |     172.860 μs |     206.295 μs |      53.5741 μs |     180.900 μs |        4976 B |
| TemporalCurrentTimestamp                |   2,308.625 μs |   1,618.144 μs |     250.4095 μs |   2,419.750 μs |        2024 B |
| TemporalDateAdd                         |   1,788.900 μs |     741.004 μs |     114.6712 μs |   1,831.200 μs |        1696 B |
| TemporalNowWhere                        |   1,406.425 μs |     264.758 μs |      40.9716 μs |   1,397.100 μs |        1968 B |
| TemporalNowOrderBy                      |   1,833.380 μs |   1,031.793 μs |     267.9535 μs |   1,850.600 μs |        2280 B |
| TemporalFieldMatrix                     |  30,943.120 μs |   2,680.299 μs |     696.0651 μs |  31,169.800 μs |       67824 B |
| TemporalComparisonMatrix                |  27,322.020 μs |   4,322.314 μs |   1,122.4913 μs |  27,698.100 μs |       48088 B |
| TemporalArithmeticMatrix                |  30,207.025 μs |   5,712.068 μs |     883.9488 μs |  29,842.800 μs |       55784 B |
| TemporalDateTrunc                       |       6.720 μs |      11.747 μs |       3.0507 μs |       7.200 μs |             - |
| TemporalTimeZoneOffset                  |       6.390 μs |       3.159 μs |       0.8204 μs |       6.350 μs |             - |
| TemporalFromParts                       |       7.475 μs |       3.093 μs |       0.4787 μs |       7.600 μs |             - |
| TemporalEndOfMonth                      |       7.040 μs |       8.144 μs |       2.1149 μs |       7.600 μs |             - |
| TemporalDateDiffBig                     |       5.640 μs |      11.139 μs |       2.8927 μs |       5.900 μs |             - |
| SavepointCreate                         |   2,782.200 μs |   1,598.457 μs |     415.1142 μs |   2,691.900 μs |         896 B |
| RollbackToSavepoint                     |  23,116.170 μs |   1,410.906 μs |     366.4079 μs |  23,264.650 μs |       13448 B |
| ReleaseSavepoint                        |   3,539.200 μs |   1,089.161 μs |     282.8517 μs |   3,553.200 μs |        1312 B |
| NestedSavepointFlow                     |  29,531.980 μs |   2,609.181 μs |     677.5960 μs |  29,594.000 μs |       15064 B |
| TransactionCommit                       |  16,681.275 μs |   1,929.947 μs |     298.6614 μs |  16,702.050 μs |       11832 B |
| TransactionRollback                     |  18,426.075 μs |   4,836.024 μs |     748.3801 μs |  18,631.300 μs |       11576 B |
| TransactionalUpdateDeleteCommit         |  36,108.375 μs |  10,353.777 μs |   1,602.2584 μs |  36,746.350 μs |       16480 B |
| ParameterTransactionCommit              |  30,255.370 μs |   4,540.824 μs |   1,179.2375 μs |  29,958.050 μs |       80296 B |
| ParameterTransactionRollback            |  24,228.750 μs |   5,376.025 μs |     831.9458 μs |  24,341.950 μs |       33784 B |
| TempTableRollback                       |   4,885.840 μs |   1,835.415 μs |     476.6514 μs |   4,881.300 μs |        5120 B |
