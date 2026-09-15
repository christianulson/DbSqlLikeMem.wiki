```

BenchmarkDotNet v0.15.8, Windows 11 (10.0.26200.9457/25H2/2025Update/HudsonValley2)
Intel Core Ultra 9 285H 2.90GHz, 1 CPU, 16 logical and 16 physical cores
.NET SDK 10.0.401
  [Host]              : .NET 8.0.31 (8.0.31, 8.0.3126.42015), X64 RyuJIT x86-64-v3
  Full-PreProvisioned : .NET 8.0.31 (8.0.31, 8.0.3126.42015), X64 RyuJIT x86-64-v3

Job=Full-PreProvisioned  InvocationCount=1  IterationCount=5  
LaunchCount=1  RunStrategy=Throughput  UnrollFactor=1  
WarmupCount=1  

```
| Method                                  | Mean [μs]         | Error [μs]      | StdDev [μs]    | Median [μs]       | Allocated [B] |
|---------------------------------------- |------------------:|----------------:|---------------:|------------------:|--------------:|
| CteSimple                               |     1,336.0500 μs |   1,239.4819 μs |    191.8112 μs |     1,349.1500 μs |        3816 B |
| SelectCteSimple                         |     1,545.1300 μs |     971.3639 μs |    252.2601 μs |     1,467.1500 μs |        3816 B |
| WindowRowNumber                         |     1,488.8000 μs |     862.7652 μs |    224.0574 μs |     1,370.5000 μs |        4456 B |
| WindowLag                               |     1,415.5250 μs |     983.2800 μs |    152.1637 μs |     1,393.9500 μs |        4376 B |
| SelectExistsPredicate                   |     1,590.9000 μs |     545.4126 μs |     84.4032 μs |     1,617.2500 μs |        4600 B |
| SelectNotExistsPredicate                |     1,267.2000 μs |     561.0553 μs |    145.7043 μs |     1,221.7000 μs |        4592 B |
| SelectLeftJoinAntiJoin                  |     1,859.2750 μs |     425.0173 μs |     65.7719 μs |     1,882.8000 μs |        4296 B |
| SelectCorrelatedCount                   |     1,420.2200 μs |   1,024.6980 μs |    266.1108 μs |     1,464.3000 μs |        5496 B |
| SelectScalarCaseMatrix                  |     1,410.7750 μs |   1,021.1758 μs |    158.0281 μs |     1,413.5500 μs |       30552 B |
| GroupByHaving                           |     1,768.2750 μs |     484.1007 μs |     74.9151 μs |     1,783.3500 μs |        4112 B |
| SelectGroupByHaving                     |     1,306.2000 μs |     286.7964 μs |     44.3821 μs |     1,309.3500 μs |        4112 B |
| UnionAllProjection                      |     1,490.6200 μs |     578.4120 μs |    150.2118 μs |     1,496.9000 μs |        3808 B |
| SelectUnionAllProjection                |     1,755.6400 μs |   1,086.3243 μs |    282.1150 μs |     1,715.0000 μs |        3808 B |
| UnionDistinctProjection                 |     1,675.0000 μs |     896.7650 μs |    232.8870 μs |     1,638.7000 μs |        3928 B |
| SelectUnionDistinctProjection           |     1,419.2000 μs |     982.5557 μs |    255.1666 μs |     1,310.3000 μs |        4224 B |
| DistinctProjection                      |     1,849.4200 μs |   1,646.3293 μs |    427.5465 μs |     1,823.9000 μs |        4000 B |
| SelectDistinctProjection                |     1,231.3750 μs |     500.7830 μs |     77.4967 μs |     1,214.5500 μs |        3704 B |
| MultiJoinAggregate                      |     1,413.8100 μs |     978.9150 μs |    254.2211 μs |     1,524.6500 μs |        5696 B |
| SelectMultiJoinAggregate                |     1,854.1000 μs |     520.1487 μs |     80.4936 μs |     1,879.9000 μs |        5992 B |
| SelectScalarSubquery                    |     1,223.6000 μs |     529.8019 μs |    137.5879 μs |     1,273.2000 μs |        3312 B |
| SelectInSubquery                        |     1,352.9400 μs |     703.3228 μs |    182.6507 μs |     1,322.1000 μs |        4448 B |
| SelectNotInSubquery                     |     1,227.1600 μs |     563.7945 μs |    146.4157 μs |     1,246.8000 μs |        4600 B |
| SelectBetweenLikeOrderByMatrix          |     1,696.1800 μs |     370.6686 μs |     96.2615 μs |     1,688.3000 μs |       11248 B |
| CrossApplyProjection                    |     1,860.9000 μs |   1,209.1340 μs |    314.0083 μs |     1,742.7000 μs |        5096 B |
| SelectCrossApplyProjection              |     1,570.5700 μs |     787.2221 μs |    204.4391 μs |     1,645.7500 μs |        5096 B |
| OuterApplyProjection                    |     1,630.5900 μs |   1,436.5681 μs |    373.0722 μs |     1,535.7500 μs |        5560 B |
| SelectOuterApplyProjection              |     1,648.6250 μs |     948.8223 μs |    146.8313 μs |     1,693.6500 μs |        5560 B |
| PagedNameProjection                     |     1,837.2200 μs |   1,211.8717 μs |    314.7192 μs |     1,784.4000 μs |       11376 B |
| SelectPagedNameProjection               |     2,027.5250 μs |   1,022.6049 μs |    158.2492 μs |     2,068.5000 μs |       11080 B |
| ParseSimpleSelect                       |         8.6000 μs |       3.4598 μs |      0.5354 μs |         8.6500 μs |         360 B |
| ParseComplexJoin                        |        26.7400 μs |      13.7377 μs |      3.5676 μs |        27.5000 μs |        2184 B |
| ParseInsertReturning                    |        24.0200 μs |      75.7469 μs |     19.6712 μs |        16.4000 μs |        1040 B |
| ParseOnConflictDoUpdate                 |        11.5500 μs |      18.8446 μs |      4.8939 μs |        12.2500 μs |        1616 B |
| ParseAutoDialectTopLimitFetch           |         8.8000 μs |      16.3641 μs |      4.2497 μs |         8.5000 μs |         648 B |
| PivotCount                              |     1,849.9900 μs |     979.2477 μs |    254.3075 μs |     1,753.2500 μs |        3336 B |
| SelectPivotCount                        |     1,933.6000 μs |     857.4947 μs |    132.6983 μs |     1,938.3000 μs |        3336 B |
| ReturningInsert                         |   140,151.4300 μs |  38,482.9195 μs |  9,993.8920 μs |   136,857.9500 μs |       14776 B |
| BatchReturningInsert                    |   138,296.5600 μs |  59,232.3624 μs | 15,382.4564 μs |   134,836.8000 μs |       15072 B |
| ReturningUpdate                         |   162,507.9400 μs |  38,256.0186 μs |  9,934.9666 μs |   166,412.4000 μs |       19512 B |
| MergeBasic                              |   153,774.9900 μs |  25,832.4282 μs |  6,708.5996 μs |   155,957.0500 μs |       19704 B |
| RelationalComposite                     |    47,853.0000 μs |  40,410.0738 μs | 10,494.3679 μs |    47,882.1000 μs |      107936 B |
| SelectRelationalComposite               |    37,819.1500 μs |  17,230.2596 μs |  2,666.4017 μs |    37,985.8500 μs |      108896 B |
| SelectApplyProjection                   |     3,513.0700 μs |   1,360.8771 μs |    353.4155 μs |     3,545.7500 μs |       10200 B |
| SelectWindowFunctions                   |     4,478.2800 μs |   2,275.5730 μs |    590.9591 μs |     4,544.2000 μs |       12432 B |
| SelectScalarSubqueryCaseMatrix          |     1,750.3250 μs |     614.6160 μs |     95.1125 μs |     1,717.6000 μs |       30256 B |
| SelectRangeAndPivot                     |   273,206.6500 μs |  32,356.3161 μs |  8,402.8326 μs |   267,971.0500 μs |       64720 B |
| InListPredicate                         |     1,420.9250 μs |     790.5311 μs |    122.3356 μs |     1,438.6000 μs |        4296 B |
| BetweenPredicate                        |     1,724.0000 μs |   1,041.9821 μs |    270.5994 μs |     1,743.2000 μs |        4760 B |
| LikePredicate                           |     1,548.3000 μs |     758.7402 μs |    197.0424 μs |     1,554.6000 μs |        4440 B |
| NotLikePredicate                        |     3,187.8000 μs |   2,214.7963 μs |    342.7422 μs |     3,066.4500 μs |        4616 B |
| NotEqualPredicate                       |     1,658.6400 μs |     527.2715 μs |    136.9307 μs |     1,695.8000 μs |        4904 B |
| EqualPredicate                          |     2,045.0200 μs |   1,182.6315 μs |    307.1256 μs |     2,079.9000 μs |        4136 B |
| GreaterThanPredicate                    |     1,363.0000 μs |     682.3300 μs |    105.5913 μs |     1,337.3500 μs |        4576 B |
| LessThanPredicate                       |     1,362.7100 μs |     900.1871 μs |    233.7757 μs |     1,248.3500 μs |        4576 B |
| GreaterThanOrEqualPredicate             |     2,331.0250 μs |   2,569.7479 μs |    397.6713 μs |     2,444.8000 μs |        4736 B |
| LessThanOrEqualPredicate                |     2,137.8000 μs |   1,201.2639 μs |    311.9644 μs |     2,161.9000 μs |        4736 B |
| NotInSubqueryNull                       |     2,293.2400 μs |   1,379.6708 μs |    358.2961 μs |     2,156.2000 μs |        4120 B |
| SelectInListPredicate                   |     1,712.5500 μs |     956.6248 μs |    148.0387 μs |     1,665.8000 μs |        4296 B |
| SelectBetweenPredicate                  |     2,801.5100 μs |   1,530.3875 μs |    397.4368 μs |     2,576.0500 μs |        4464 B |
| SelectLikePredicate                     |     2,015.4750 μs |   1,091.5683 μs |    168.9214 μs |     1,980.1000 μs |        4144 B |
| SelectNotLikePredicate                  |     1,641.2250 μs |     483.1369 μs |     74.7660 μs |     1,652.3000 μs |        4616 B |
| SelectNotEqualPredicate                 |     1,924.8250 μs |     578.9179 μs |     89.5882 μs |     1,923.1000 μs |        4904 B |
| SelectEqualPredicate                    |     1,500.9800 μs |     532.9269 μs |    138.3994 μs |     1,434.7000 μs |        4136 B |
| SelectGreaterThanPredicate              |     2,863.9000 μs |   1,152.7218 μs |    178.3850 μs |     2,837.6000 μs |        4728 B |
| SelectLessThanPredicate                 |     1,772.9800 μs |   1,185.9937 μs |    307.9988 μs |     1,686.1000 μs |        4576 B |
| SelectGreaterThanOrEqualPredicate       |     1,858.9200 μs |   1,154.5488 μs |    299.8327 μs |     1,967.6000 μs |        4736 B |
| SelectLessThanOrEqualPredicate          |     1,517.2800 μs |   1,013.5904 μs |    263.2262 μs |     1,446.0000 μs |        4736 B |
| SelectNotInSubqueryNull                 |     1,789.6750 μs |   2,378.5466 μs |    368.0827 μs |     1,854.7000 μs |        3824 B |
| SelectBetweenLikeOrderBy                |     3,657.6500 μs |   6,041.2961 μs |    934.8973 μs |     3,666.7500 μs |       11248 B |
| CteMaterializedHint                     |         4.1400 μs |       6.7721 μs |      1.7587 μs |         5.1000 μs |             - |
| SelectCteMaterializedHint               |         3.1600 μs |       9.3476 μs |      2.4276 μs |         1.8000 μs |             - |
| DistinctOnProjection                    |         4.1800 μs |      10.0020 μs |      2.5975 μs |         4.1000 μs |             - |
| SelectDistinctOnProjection              |         1.5750 μs |       2.7606 μs |      0.4272 μs |         1.4000 μs |             - |
| OrderByNameMatrix                       |     1,947.3600 μs |     748.7215 μs |    194.4406 μs |     1,903.0000 μs |       14568 B |
| SelectOrderByName                       |     1,843.5800 μs |   1,157.7976 μs |    300.6764 μs |     1,706.0000 μs |       14568 B |
| SelectOrderByNameMatrix                 |     2,410.4200 μs |   1,399.2353 μs |    363.3770 μs |     2,413.2000 μs |       14568 B |
| OrderByOrdinalMatrix                    |     1,842.1000 μs |     824.1630 μs |    127.5401 μs |     1,882.9000 μs |       18648 B |
| SelectOrderByOrdinal                    |     3,043.2600 μs |   1,807.4828 μs |    469.3976 μs |     2,934.9000 μs |       18648 B |
| SelectOrderByOrdinalMatrix              |     1,831.8250 μs |   1,091.1933 μs |    168.8634 μs |     1,868.9500 μs |       18648 B |
| OrderByNameDescendingMatrix             |     1,546.5400 μs |   1,068.1864 μs |    277.4046 μs |     1,434.6000 μs |       14576 B |
| SelectOrderByNameDescending             |     1,549.6200 μs |     741.3882 μs |    192.5362 μs |     1,464.8000 μs |       14280 B |
| SelectOrderByNameDescendingMatrix       |     1,766.9700 μs |     846.4454 μs |    219.8192 μs |     1,865.7500 μs |       14576 B |
| NamePaginationMatrix                    |     1,736.9600 μs |     495.1657 μs |    128.5930 μs |     1,725.0000 μs |       14864 B |
| SelectNamePaginationMatrix              |     2,062.4800 μs |   1,250.5306 μs |    324.7588 μs |     1,899.3000 μs |       14864 B |
| GroupByNameInitialMatrix                |     1,813.0000 μs |   1,301.5587 μs |    201.4176 μs |     1,858.4000 μs |       47432 B |
| SelectGroupByNameInitialMatrix          |     1,811.2100 μs |     465.9442 μs |    121.0042 μs |     1,801.9500 μs |       47728 B |
| GroupByNameHavingMatrix                 |     2,289.9200 μs |   1,322.8887 μs |    343.5500 μs |     2,313.5000 μs |       13976 B |
| SelectGroupByNameHaving                 |     1,580.6000 μs |   1,285.7242 μs |    333.8985 μs |     1,395.3000 μs |       13976 B |
| SelectGroupByNameHavingMatrix           |     1,505.7750 μs |   1,308.3374 μs |    202.4667 μs |     1,581.1000 μs |       13680 B |
| GroupByOrdinalMatrix                    |     1,278.2400 μs |     714.9262 μs |    185.6641 μs |     1,248.3000 μs |       17960 B |
| SelectGroupByOrdinal                    |     1,482.5200 μs |     922.0160 μs |    239.4446 μs |     1,515.2000 μs |       17960 B |
| SelectGroupByOrdinalMatrix              |     1,663.8300 μs |     328.2899 μs |     85.2558 μs |     1,699.9500 μs |       17664 B |
| DistinctOrderByOrdinalMatrix            |     1,596.4100 μs |   1,021.1965 μs |    265.2015 μs |     1,611.6500 μs |       17976 B |
| SelectDistinctOrderByOrdinal            |     1,318.4250 μs |     447.3612 μs |     69.2296 μs |     1,309.7000 μs |       17976 B |
| SelectDistinctOrderByOrdinalMatrix      |     1,514.1200 μs |     651.6198 μs |    169.2236 μs |     1,487.3000 μs |       17976 B |
| DistinctLikeOrderByOrdinalMatrix        |     1,482.0600 μs |     491.2115 μs |    127.5661 μs |     1,553.4000 μs |       14672 B |
| SelectDistinctLikeOrderByOrdinal        |     1,683.4500 μs |     820.7736 μs |    127.0156 μs |     1,732.4000 μs |       14672 B |
| SelectDistinctLikeOrderByOrdinalMatrix  |     1,639.8400 μs |     396.9762 μs |    103.0935 μs |     1,603.7000 μs |       14672 B |
| JoinTypedExpressionMatrix               |     1,839.8000 μs |     613.2792 μs |     94.9056 μs |     1,840.3000 μs |       44616 B |
| JoinNullAggregateMatrix                 |     2,577.1000 μs |   2,074.8523 μs |    538.8326 μs |     2,643.8000 μs |       49104 B |
| JoinCastNullMatrix                      |     2,204.0800 μs |     768.9040 μs |    199.6819 μs |     2,125.3000 μs |       55128 B |
| JoinCastTextComparisonMatrix            |     2,026.1000 μs |   1,456.2032 μs |    378.1714 μs |     1,806.8000 μs |       55272 B |
| JoinHavingCastMatrix                    |     1,909.9200 μs |     862.7331 μs |    224.0491 μs |     1,794.0000 μs |       22064 B |
| JoinLengthNumericMatrix                 |     2,011.2000 μs |   1,011.8945 μs |    262.7858 μs |     1,988.6000 μs |       62400 B |
| JoinTextCaseLengthMatrix                |     2,160.6000 μs |     671.1651 μs |    174.2994 μs |     2,241.2000 μs |       65760 B |
| JoinDistinctCaseMatrix                  |     1,906.5000 μs |     641.3170 μs |     99.2445 μs |     1,917.1500 μs |       30992 B |
| JoinDistinctHavingMatrix                |     2,711.8600 μs |   1,584.8542 μs |    411.5816 μs |     2,856.3000 μs |       22688 B |
| SelectJoinTypedExpressionMatrix         |     2,237.9900 μs |   1,459.5404 μs |    379.0380 μs |     2,100.9500 μs |       44752 B |
| SelectJoinNullAggregateMatrix           |     2,145.6600 μs |   1,677.7557 μs |    435.7078 μs |     2,106.7000 μs |       49104 B |
| SelectJoinCastNullMatrix                |     2,373.9700 μs |   1,120.7137 μs |    291.0458 μs |     2,508.8500 μs |       54992 B |
| SelectJoinCastTextComparisonMatrix      |     2,137.6900 μs |     927.3632 μs |    240.8333 μs |     2,218.5500 μs |       55568 B |
| SelectJoinHavingCastMatrix              |     2,952.1900 μs |   1,224.8654 μs |    318.0937 μs |     3,071.1500 μs |       22064 B |
| SelectJoinLengthNumericMatrix           |     2,442.1750 μs |   1,392.4708 μs |    215.4864 μs |     2,469.7000 μs |       62536 B |
| SelectJoinTextCaseLengthMatrix          |     2,610.7200 μs |     802.5265 μs |    208.4136 μs |     2,554.3000 μs |       66056 B |
| SelectJoinDistinctCaseMatrix            |     1,896.2600 μs |     791.2701 μs |    205.4903 μs |     1,953.9000 μs |       30992 B |
| SelectJoinDistinctHavingMatrix          |     3,355.3800 μs |   2,879.4950 μs |    747.7957 μs |     3,649.9000 μs |       22984 B |
| SelectJoinTemporalMatrix                |     2,254.4400 μs |   1,277.2224 μs |    331.6906 μs |     2,247.6000 μs |       34840 B |
| SelectJoinWindowMatrix                  |     2,215.2100 μs |     952.2548 μs |    247.2975 μs |     2,172.7500 μs |       27360 B |
| SelectJoinWindowTemporalMatrix          |     2,373.3400 μs |     412.5828 μs |    107.1464 μs |     2,374.6000 μs |       39048 B |
| SelectJoinWindowAggregateTemporalMatrix |     2,539.3700 μs |   1,431.9429 μs |    371.8710 μs |     2,538.3500 μs |       47128 B |
| StringSplitProjection                   |         5.4500 μs |       6.7671 μs |      1.0472 μs |         5.5000 μs |             - |
| SelectStringSplitFunction               |         2.8800 μs |       8.6120 μs |      2.2365 μs |         1.6000 μs |             - |
| ForJsonPathProjection                   |         3.5000 μs |       7.3112 μs |      1.8987 μs |         3.5000 μs |             - |
| SelectForJsonPath                       |         4.8000 μs |      12.5042 μs |      3.2473 μs |         5.0000 μs |             - |
| JoinWindowTemporalMatrix                |     2,227.0750 μs |   1,107.6928 μs |    171.4167 μs |     2,186.2500 μs |       38888 B |
| JoinTemporalMatrix                      |     2,194.8900 μs |   1,153.7303 μs |    299.6201 μs |     2,140.9500 μs |       35136 B |
| JoinWindowMatrix                        |     2,242.4400 μs |     737.6411 μs |    191.5630 μs |     2,238.2000 μs |       27064 B |
| JoinWindowAggregateTemporalMatrix       |     2,529.3500 μs |     598.0637 μs |     92.5510 μs |     2,548.5000 μs |       47128 B |
| ApplyTemporalComposite                  |     5,586.2800 μs |   1,136.4453 μs |    295.1312 μs |     5,696.2000 μs |       45424 B |
| SelectApplyTemporalComposite            |     4,862.4200 μs |     988.7746 μs |    256.7816 μs |     4,962.7000 μs |       45128 B |
| ApplyWindowTemporalComposite            |     6,919.4800 μs |   1,824.8891 μs |    473.9179 μs |     6,977.8000 μs |       76072 B |
| SelectApplyWindowTemporalComposite      |    17,896.5500 μs |   7,336.3707 μs |  1,905.2322 μs |    17,010.2500 μs |       76072 B |
| PartitionPruningSelect                  |     1,533.3400 μs |     964.2637 μs |    250.4162 μs |     1,541.9000 μs |        4016 B |
| SelectPartitionPruning                  |     1,368.7400 μs |     899.9814 μs |    233.7223 μs |     1,271.0000 μs |        4176 B |
| WindowLead                              |     1,312.3250 μs |     335.2199 μs |     51.8756 μs |     1,303.7500 μs |        4096 B |
| WindowRankDenseRank                     |     1,422.4000 μs |     397.0266 μs |    103.1065 μs |     1,411.7000 μs |       33320 B |
| WindowFirstLastValue                    |     2,533.4500 μs |   2,459.2625 μs |    380.5736 μs |     2,654.0000 μs |       38008 B |
| WindowNtile                             |     1,593.9300 μs |     901.2102 μs |    234.0414 μs |     1,526.8500 μs |       23008 B |
| WindowPercentRankCumeDist               |     1,866.1400 μs |     636.5443 μs |    165.3085 μs |     1,817.8000 μs |       28288 B |
| WindowNthValue                          |     2,079.1700 μs |   1,052.2774 μs |    273.2731 μs |     1,998.8500 μs |       27544 B |
| SelectWindowRankDenseRank               |     2,980.1000 μs |     877.6173 μs |    227.9144 μs |     2,941.9000 μs |       33320 B |
| SelectWindowFirstLastValue              |     2,124.3800 μs |     380.8314 μs |     98.9007 μs |     2,115.1000 μs |       37712 B |
| SelectWindowNtile                       |     2,752.2400 μs |   1,654.9789 μs |    429.7928 μs |     2,948.3000 μs |       23304 B |
| SelectWindowPercentRankCumeDist         |     1,808.8250 μs |     741.7670 μs |    114.7893 μs |     1,826.0500 μs |       28288 B |
| SelectWindowNthValue                    |     2,109.3200 μs |     872.8701 μs |    226.6816 μs |     2,033.5000 μs |       27544 B |
| InsertBatch10                           |   208,598.6500 μs |  16,251.3863 μs |  2,514.9200 μs |   207,885.9000 μs |       38536 B |
| BatchInsert10                           |   111,536.3000 μs |  19,746.7656 μs |  3,055.8338 μs |   111,522.1500 μs |       18920 B |
| BatchInsert100                          |   123,498.8000 μs |  16,375.6300 μs |  2,534.1469 μs |   123,017.8500 μs |       50912 B |
| BatchMixedReadWrite                     |   127,905.7000 μs |  28,375.8917 μs |  4,391.2006 μs |   128,223.0000 μs |       19832 B |
| BatchScalar                             |   119,539.1250 μs |  24,889.1679 μs |  3,851.6263 μs |   119,708.5500 μs |       19744 B |
| BatchNonQuery                           |   116,698.1000 μs |  17,553.1765 μs |  2,716.3735 μs |   117,284.6000 μs |       22216 B |
| BatchReaderMultiResult                  |   128,589.0900 μs |  38,465.1783 μs |  9,989.2847 μs |   128,055.4500 μs |       19376 B |
| BatchTransactionControl                 |   122,072.3400 μs |  35,984.9115 μs |  9,345.1673 μs |   123,003.4000 μs |       14840 B |
| ParseMultiStatementBatch                |        10.8800 μs |      17.0940 μs |      4.4393 μs |         9.5000 μs |        2488 B |
| RowCountInBatch                         |   144,624.1200 μs |  80,870.8112 μs | 21,001.8929 μs |   139,355.1000 μs |       16656 B |
| BatchRowCountInBatch                    |   128,271.7400 μs |  25,896.4223 μs |  6,725.2187 μs |   126,512.6000 μs |       16952 B |
| RowCountAfterInsert                     |   107,754.2500 μs |  64,266.3545 μs |  9,945.2895 μs |   111,432.5500 μs |       12040 B |
| RowCountAfterUpdate                     |   143,361.6100 μs |  52,557.0710 μs | 13,648.9045 μs |   143,266.6500 μs |       17264 B |
| RowCountAfterSelect                     |     1,911.4600 μs |   1,191.8213 μs |    309.5122 μs |     1,829.7000 μs |        3600 B |
| ConnectionOpen                          |    11,818.5000 μs |   2,062.5851 μs |    535.6468 μs |    11,675.2000 μs |       50136 B |
| CreateSchema                            |   116,345.6000 μs |  54,411.7629 μs | 14,130.5621 μs |   109,367.2000 μs |        6608 B |
| CreateTable                             |   104,894.6600 μs |  29,374.0842 μs |  7,628.3564 μs |   104,092.3000 μs |        6904 B |
| InsertSingle                            |   110,662.7750 μs |  24,282.4142 μs |  3,757.7305 μs |   111,993.5000 μs |       14776 B |
| InsertCustomStartId                     |   149,497.6200 μs |  50,586.9715 μs | 13,137.2759 μs |   145,325.8000 μs |       22048 B |
| InsertDefaultColumns                    |   142,334.1400 μs |  64,492.6448 μs | 16,748.5351 μs |   143,053.1000 μs |       29200 B |
| InsertNullableColumns                   |   125,883.9300 μs |   8,165.6295 μs |  2,120.5881 μs |   126,919.5500 μs |       26944 B |
| InsertNotNullWithoutDefault             |    95,849.6400 μs |  20,117.8327 μs |  5,224.5373 μs |    95,072.2000 μs |       27600 B |
| CheckConstraintsValidInsert             |   107,795.8600 μs |  17,356.6746 μs |  4,507.4733 μs |   107,039.7000 μs |       26384 B |
| CheckConstraintsInvalidInsert           |   102,385.1800 μs |  26,624.4754 μs |  6,914.2917 μs |   103,600.1000 μs |       37288 B |
| CheckConstraintsInvalidUpdate           |   120,737.1800 μs |  15,174.3814 μs |  3,940.7387 μs |   120,618.9000 μs |       43424 B |
| InsertBatch100                          | 1,446,953.8250 μs | 369,337.3835 μs | 57,155.3688 μs | 1,468,376.5500 μs |      276472 B |
| InsertBatch100Parallel                  |   314,218.8400 μs |  69,447.9695 μs | 18,035.4172 μs |   306,229.9000 μs |     5856744 B |
| SelectByPk                              |     1,331.1500 μs |     413.0772 μs |     63.9241 μs |     1,330.6000 μs |        3568 B |
| SelectJoin                              |     1,669.1400 μs |     461.9685 μs |    119.9718 μs |     1,677.3000 μs |        3416 B |
| SelectJoinCount                         |     1,546.2200 μs |   1,314.5329 μs |    341.3800 μs |     1,660.8000 μs |        3120 B |
| AllRowsCount                            |    22,789.5100 μs |   6,197.7683 μs |  1,609.5407 μs |    22,181.9500 μs |        8528 B |
| SelectAllRowsCount                      |    23,368.3000 μs |   9,547.0425 μs |  1,477.4154 μs |    22,986.0000 μs |        8528 B |
| AllRowsSnapshot                         |    25,600.7400 μs |   5,719.6516 μs |  1,485.3754 μs |    25,309.2000 μs |        9264 B |
| SelectAllRowsSnapshot                   |    23,713.5500 μs |   6,607.7099 μs |  1,022.5504 μs |    23,417.9000 μs |        9104 B |
| UpdateByPk                              |   145,060.9800 μs |  25,339.8455 μs |  6,580.6774 μs |   142,266.0000 μs |       19808 B |
| UpdateDeleteRoundTrip                   |   147,022.3800 μs |  10,800.2911 μs |  2,804.8013 μs |   147,194.7000 μs |       24328 B |
| ParameterUpdateDeleteRoundTrip          |   160,032.0800 μs |  34,196.4769 μs |  8,880.7165 μs |   157,984.8000 μs |       24624 B |
| DeleteByPk                              |   138,023.0500 μs |  11,895.5207 μs |  1,840.8450 μs |   138,790.1500 μs |       19920 B |
| ParameterProjection                     |   102,587.8400 μs |  17,594.2343 μs |  4,569.1668 μs |   100,860.3000 μs |       31152 B |
| ParameterInsertSingle                   |   121,855.5200 μs |  15,555.1644 μs |  4,039.6268 μs |   121,888.5000 μs |       23872 B |
| ParameterInsertRoundTrip                |   131,779.1800 μs |  11,933.2146 μs |  3,099.0179 μs |   130,029.8000 μs |       87848 B |
| ParameterInsertNullRoundTrip            |   124,334.0000 μs |  32,885.7935 μs |  5,089.1129 μs |   124,308.1000 μs |       42344 B |
| ParameterSelectByNameMatrix             |     1,190.0500 μs |     678.5599 μs |    105.0079 μs |     1,181.0500 μs |        8880 B |
| ParameterSelectByIdMatrix               |     1,365.8000 μs |     777.5782 μs |    201.9346 μs |     1,319.4000 μs |        9168 B |
| ParameterRoundTripMatrix                |   117,541.6800 μs |  23,163.9607 μs |  6,015.6070 μs |   117,652.6000 μs |       41672 B |
| ParameterTypeMatrix                     |   102,049.0100 μs |   6,049.6394 μs |  1,571.0721 μs |   102,256.3500 μs |       60424 B |
| ParameterDateCurrencyMatrix             |   100,352.1500 μs |  16,002.5007 μs |  2,476.4047 μs |   100,782.6000 μs |       24648 B |
| SelectParameterByName                   |     1,244.6200 μs |   1,126.8406 μs |    292.6369 μs |     1,109.9000 μs |        9176 B |
| SelectParameterById                     |     1,230.2750 μs |     498.8071 μs |     77.1909 μs |     1,246.0500 μs |        9168 B |
| SelectParameterRoundTripMatrix          |   116,051.0000 μs |  21,793.4077 μs |  5,659.6788 μs |   116,319.2000 μs |       41672 B |
| SelectParameterTypeMatrix               |   105,982.7500 μs |  23,417.2469 μs |  6,081.3847 μs |   106,010.4500 μs |       60424 B |
| SelectParameterDateCurrencyMatrix       |   101,792.6800 μs |  14,069.6446 μs |  3,653.8420 μs |   100,989.8000 μs |       24648 B |
| TypedFieldStorageMatrix                 |   156,268.3000 μs |   7,422.7378 μs |  1,148.6769 μs |   156,704.5500 μs |      209600 B |
| TypedFieldFunctionMatrix                |   133,945.3000 μs |  32,268.5368 μs |  4,993.5918 μs |   134,316.2500 μs |       89488 B |
| TypedFieldCalculationMatrix             |   144,558.1100 μs |  27,640.2851 μs |  7,178.0943 μs |   141,831.3500 μs |       80520 B |
| TypedFieldAndFunctionBlend              |   161,567.0600 μs |  23,390.8978 μs |  6,074.5419 μs |   162,590.9000 μs |       48232 B |
| TypedFieldCompoundPredicateMatrix       |   153,621.2000 μs |  40,199.5058 μs | 10,439.6840 μs |   150,852.5000 μs |       20480 B |
| TypedFieldCastCalculationMatrix         |   149,266.2000 μs |  52,048.9811 μs |  8,054.6374 μs |   152,421.8000 μs |       88440 B |
| CastCalculationMatrix                   |   136,908.0000 μs |  23,389.7420 μs |  3,619.5885 μs |   138,237.0500 μs |       88520 B |
| TypedFieldNullComparisonMatrix          |   145,688.9000 μs |  18,411.3164 μs |  2,849.1716 μs |   145,847.6000 μs |       72936 B |
| NullComparisonMatrix                    |   143,393.8300 μs |  36,658.6344 μs |  9,520.1310 μs |   143,481.5500 μs |       73072 B |
| TypedFieldTextLengthMatrix              |   154,341.4000 μs |  32,583.1927 μs |  8,461.7517 μs |   153,946.3000 μs |       77704 B |
| TextLengthMatrix                        |   147,105.9500 μs |  22,499.1122 μs |  3,481.7625 μs |   148,041.6000 μs |       77704 B |
| TypedFieldTextCaseMatrix                |   144,901.5400 μs |  23,110.0451 μs |  6,001.6053 μs |   142,112.6000 μs |       94688 B |
| TextCaseMatrix                          |   137,188.2200 μs |  26,810.8121 μs |  6,962.6828 μs |   135,180.1000 μs |       94688 B |
| TypedFieldPredicateMatrix               |   149,420.7000 μs |  34,162.7082 μs |  8,871.9468 μs |   148,384.9000 μs |       61224 B |
| StoredProcedureCall                     |         5.7800 μs |      16.0147 μs |      4.1590 μs |         3.6000 μs |             - |
| ExecutionPlan                           |     1,330.4600 μs |     661.9538 μs |    171.9073 μs |     1,236.8000 μs |        3112 B |
| ExecutionPlanSelect                     |     1,269.4250 μs |     610.2790 μs |     94.4414 μs |     1,262.0000 μs |        3112 B |
| ExecutionPlanJoin                       |     1,194.8250 μs |     530.8018 μs |     82.1422 μs |     1,197.0000 μs |        3408 B |
| ExecutionPlanDml                        |    11,265.8200 μs |   1,588.6986 μs |    412.5800 μs |    11,232.5000 μs |        3144 B |
| DebugTraceSelect                        |     1,047.8100 μs |     511.7276 μs |    132.8940 μs |     1,057.0500 μs |        3184 B |
| DebugTraceBatch                         |    45,910.3500 μs |   8,987.5035 μs |  1,390.8261 μs |    46,029.0000 μs |       10080 B |
| DebugTraceJson                          |        32.2200 μs |      58.1239 μs |     15.0946 μs |        35.4000 μs |         960 B |
| LastExecutionPlansHistory               |     2,208.3400 μs |   1,569.3471 μs |    407.5545 μs |     2,032.9000 μs |        5608 B |
| ParseStringAggregateWithinGroup         |         8.7750 μs |      19.3095 μs |      2.9882 μs |         7.8500 μs |        1144 B |
| Upsert                                  |   140,117.3700 μs |  41,182.7624 μs | 10,695.0326 μs |   136,059.0500 μs |       19544 B |
| MergeInsertThenUpdate                   |         5.9800 μs |       9.1058 μs |      2.3647 μs |         5.0000 μs |             - |
| UpsertInsertThenUpdate                  |   126,011.1800 μs |  26,197.0359 μs |  6,803.2871 μs |   128,390.1000 μs |       22272 B |
| StringAggregate                         |       890.5500 μs |     882.6296 μs |    136.5879 μs |       894.1500 μs |        3304 B |
| DateScalar                              |     1,216.5750 μs |     731.4695 μs |    113.1957 μs |     1,181.4500 μs |        2656 B |
| ScalarTemporalMatrix                    |     4,860.4000 μs |   2,591.9614 μs |    401.1089 μs |     4,976.1500 μs |       15304 B |
| MathFunctions                           |    12,155.7600 μs |   7,733.9922 μs |  2,008.4932 μs |    11,173.4000 μs |       29440 B |
| MathLogBaseFunction                     |     1,072.1500 μs |     953.6118 μs |    147.5725 μs |     1,033.3000 μs |        3040 B |
| MathLog2Function                        |     1,378.9500 μs |     986.6063 μs |    152.6784 μs |     1,376.8500 μs |        2928 B |
| MathPiFunction                          |     2,008.0700 μs |   1,642.3490 μs |    426.5128 μs |     1,920.2500 μs |        2992 B |
| MathRandFunction                        |     1,477.2200 μs |     553.5856 μs |    143.7644 μs |     1,542.0000 μs |        3024 B |
| MathRemainderFunction                   |         4.1800 μs |       6.1514 μs |      1.5975 μs |         4.6000 μs |             - |
| MathTruncFunction                       |         3.6900 μs |      10.2263 μs |      2.6557 μs |         4.4500 μs |             - |
| MathCotFunction                         |     1,279.6250 μs |     803.1731 μs |    124.2919 μs |     1,239.5500 μs |        3016 B |
| MySqlUtilityMathFunctions               |     8,809.8400 μs |  10,832.9344 μs |  2,813.2787 μs |     7,848.5000 μs |       16528 B |
| GreatestLeastModFunctions               |         3.7500 μs |       8.4501 μs |      1.3077 μs |         4.3500 μs |             - |
| Db2AliasMathFunctions                   |         3.8500 μs |      13.4620 μs |      2.0833 μs |         4.3500 μs |             - |
| FirebirdAliasMathFunctions              |         0.8750 μs |       2.8596 μs |      0.4425 μs |         0.9000 μs |             - |
| MathTranscendentalFunctions             |     6,269.1500 μs |     865.2174 μs |    133.8934 μs |     6,263.1500 μs |       19864 B |
| SqlServerMetadataFunctions              |       177.0800 μs |     279.5903 μs |     72.6087 μs |       152.6000 μs |       24616 B |
| ScopeIdentity                           |       334.8300 μs |      92.6276 μs |     24.0551 μs |       331.1500 μs |       24208 B |
| SqlServerSystemFunctions                |       259.3250 μs |     185.6623 μs |     28.7314 μs |       269.9000 μs |       24536 B |
| SqlServerSpecialFunctions               |       191.1500 μs |      96.3458 μs |     14.9096 μs |       190.8500 μs |       24280 B |
| SqlServerContextFunctions               |       288.5800 μs |     213.2689 μs |     55.3853 μs |       305.5000 μs |       24312 B |
| SqlServerTransactionStateFunctions      |       206.3000 μs |     285.7343 μs |     74.2043 μs |       158.5000 μs |       24352 B |
| SqlServerSessionFunctions               |       262.9400 μs |     266.1801 μs |     69.1261 μs |       285.4000 μs |       24472 B |
| StringBasicFunctions                    |       219.6200 μs |     218.4519 μs |     56.7313 μs |       247.2000 μs |       24224 B |
| StringUtilityFunctions                  |       188.8500 μs |     281.6652 μs |     73.1476 μs |       146.5500 μs |       24320 B |
| StringMetadataFunctions                 |       136.5750 μs |      73.3720 μs |     11.3544 μs |       131.8000 μs |       24272 B |
| StringEscape                            |         2.6300 μs |       6.6717 μs |      1.7326 μs |         2.0500 μs |             - |
| Translate                               |         2.4700 μs |       6.5200 μs |      1.6932 μs |         2.6500 μs |             - |
| FormatMessage                           |         0.7250 μs |       2.0688 μs |      0.3202 μs |         0.8500 μs |             - |
| IsJson                                  |         2.4900 μs |       7.0825 μs |      1.8393 μs |         2.7500 μs |             - |
| Format                                  |         2.0700 μs |       6.1574 μs |      1.5991 μs |         1.1500 μs |             - |
| ParseFamily                             |       119.5000 μs |      69.4316 μs |     10.7446 μs |       117.8500 μs |       24192 B |
| Soundex                                 |       254.1200 μs |     175.8668 μs |     45.6721 μs |       253.1000 μs |       24144 B |
| Compression                             |       209.0600 μs |     161.1002 μs |     41.8372 μs |       222.2000 μs |       24184 B |
| ApproxCountDistinct                     |       182.3300 μs |     144.7275 μs |     37.5853 μs |       200.7500 μs |       24368 B |
| PercentileAggregateFunctions            |         3.8800 μs |       8.2380 μs |      2.1394 μs |         4.4000 μs |             - |
| SqlServerAggregateFunctions             |       185.2250 μs |     254.3170 μs |     39.3558 μs |       194.8000 μs |       24496 B |
| StringAggregateOrdered                  |     1,277.4000 μs |     752.1093 μs |    116.3897 μs |     1,308.6000 μs |        3328 B |
| StringAggregateDistinct                 |     1,590.2000 μs |   1,143.5756 μs |    296.9829 μs |     1,782.6000 μs |        3392 B |
| StringAggregateCustomSeparator          |     1,345.6600 μs |     603.2715 μs |    156.6677 μs |     1,400.6000 μs |        3328 B |
| StringAggregateLargeGroup               |     1,153.2500 μs |     528.9689 μs |     81.8585 μs |     1,148.0000 μs |        3384 B |
| StringAggregateSummaryMatrix            |     4,309.9200 μs |   1,985.1703 μs |    515.5424 μs |     4,240.1000 μs |       10880 B |
| StringAggregateGroupCaseMatrix          |     1,228.9400 μs |     456.2337 μs |    118.4824 μs |     1,179.4000 μs |       25688 B |
| StringAggregationSummaryMatrix          |     5,982.7400 μs |   3,967.7014 μs |  1,030.3994 μs |     6,169.9000 μs |       10880 B |
| StringAggregationGroupCaseMatrix        |     1,818.5400 μs |     846.0050 μs |    219.7048 μs |     1,746.5000 μs |       25688 B |
| StringAggregationVariants               |     5,646.0700 μs |   3,540.1548 μs |    919.3670 μs |     5,122.1500 μs |       15712 B |
| ParseJsonExtract                        |         6.5400 μs |      17.8871 μs |      4.6452 μs |         3.6000 μs |         800 B |
| JsonInsertCast                          |     1,977.0000 μs |   1,702.4825 μs |    263.4611 μs |     2,095.6500 μs |       36376 B |
| JsonInsertCastReturnsNull               |     1,630.8750 μs |   1,261.6500 μs |    195.2417 μs |     1,613.8500 μs |        2736 B |
| JsonScalarRead                          |     1,387.1750 μs |     416.0643 μs |     64.3864 μs |     1,381.1000 μs |        3040 B |
| JsonPathRead                            |     1,303.2500 μs |     393.2719 μs |     60.8593 μs |     1,291.8000 μs |        3064 B |
| JsonMissingPathRead                     |     1,485.9600 μs |   1,206.9635 μs |    313.4446 μs |     1,412.2000 μs |        3008 B |
| JsonMissingPathReturnsNull              |     1,103.3500 μs |     847.5701 μs |    131.1624 μs |     1,143.2500 μs |        3008 B |
| JsonQueryRootFragment                   |         2.1200 μs |       7.3334 μs |      1.9045 μs |         1.4000 μs |             - |
| JsonModifyReplace                       |         2.0600 μs |       7.5976 μs |      1.9731 μs |         1.0000 μs |             - |
| JsonTypedFieldMatrix                    |   130,123.8400 μs |  39,674.4569 μs | 10,303.3305 μs |   132,586.3000 μs |       85816 B |
| JsonEachFromArray                       |         4.8400 μs |       5.8689 μs |      1.5241 μs |         4.2000 μs |             - |
| JsonEachFromObject                      |         3.7800 μs |      10.4657 μs |      2.7179 μs |         3.5000 μs |             - |
| JsonTreeStructure                       |         5.3600 μs |       4.3103 μs |      1.1194 μs |         6.1000 μs |             - |
| OpenJsonArray                           |         3.5500 μs |       0.5276 μs |      0.0816 μs |         3.5500 μs |             - |
| CreateTableWithFK                       |   208,008.4800 μs |  48,706.3381 μs | 12,648.8814 μs |   202,558.6000 μs |       49520 B |
| CreateTableWithFKInsert                 |   201,284.7250 μs |  48,674.0699 μs |  7,532.3662 μs |   202,765.5000 μs |       14664 B |
| InsertInTableWithFK                     |   208,929.6250 μs |  46,496.4594 μs |  7,195.3785 μs |   211,374.4500 μs |       14072 B |
| DropTable                               |    88,856.8200 μs |  32,455.3690 μs |  8,428.5563 μs |    91,534.3000 μs |        6800 B |
| TempTableCreateAndUse                   |    14,532.3600 μs |   9,807.6305 μs |  2,547.0105 μs |    13,455.9000 μs |       10392 B |
| TempTableCrossConnectionIsolation       |    14,839.0100 μs |   1,112.8157 μs |    288.9947 μs |    14,902.2500 μs |       77144 B |
| ResetVolatileData                       |    22,259.7600 μs |   2,082.6305 μs |    540.8525 μs |    22,385.8000 μs |       91248 B |
| ResetAllVolatileData                    |    16,903.0250 μs |   1,459.5479 μs |    225.8666 μs |    16,953.3000 μs |       91248 B |
| ConnectionReopenAfterClose              |    17,142.9250 μs |   4,374.8182 μs |    677.0080 μs |    17,060.3500 μs |       90248 B |
| FluentSchemaBuild                       |         5.5200 μs |       7.1543 μs |      1.8580 μs |         5.4000 μs |         216 B |
| FluentSeed100                           |        13.1200 μs |      22.9629 μs |      5.9634 μs |        13.7000 μs |        8040 B |
| FluentSeed1000                          |        53.3750 μs |      35.8446 μs |      5.5470 μs |        52.7500 μs |       80040 B |
| FluentScenarioCompose                   |        13.1600 μs |      15.5430 μs |      4.0365 μs |        12.4000 μs |        1320 B |
| SchemaSnapshotExport                    |         5.8600 μs |      20.3622 μs |      5.2880 μs |         2.3000 μs |         192 B |
| SchemaSnapshotToJson                    |        25.8600 μs |      49.8094 μs |     12.9353 μs |        28.9000 μs |         280 B |
| SchemaSnapshotLoadJson                  |        28.4400 μs |      10.9510 μs |      2.8439 μs |        29.2000 μs |         368 B |
| SchemaSnapshotApply                     |         9.6200 μs |      22.3311 μs |      5.7993 μs |         7.4000 μs |         192 B |
| SchemaSnapshotRoundTrip                 |        73.8000 μs |      76.0846 μs |     19.7589 μs |        68.7000 μs |        1040 B |
| SchemaSnapshotCompare                   |        67.4000 μs |     124.8960 μs |     32.4351 μs |        80.8000 μs |        4816 B |
| TemporalCurrentTimestamp                |     1,104.5500 μs |     620.4376 μs |     96.0134 μs |     1,131.3500 μs |        2656 B |
| TemporalDateAdd                         |     1,695.8000 μs |   1,493.5603 μs |    387.8729 μs |     1,637.8000 μs |        2816 B |
| TemporalNowWhere                        |     3,008.1000 μs |     328.5323 μs |     50.8407 μs |     3,006.6500 μs |        3184 B |
| TemporalNowOrderBy                      |     1,545.2200 μs |   1,484.6165 μs |    385.5502 μs |     1,537.1000 μs |        2968 B |
| TemporalFieldMatrix                     |   126,834.1600 μs |  35,941.8956 μs |  9,333.9962 μs |   124,192.8000 μs |       74744 B |
| TemporalComparisonMatrix                |   129,190.2000 μs |  24,970.2626 μs |  6,484.6979 μs |   125,563.1000 μs |       54504 B |
| TemporalArithmeticMatrix                |   136,553.0800 μs |  29,960.1142 μs |  7,780.5465 μs |   137,705.1000 μs |       62568 B |
| TemporalDateTrunc                       |         3.5500 μs |       3.9659 μs |      0.6137 μs |         3.7500 μs |             - |
| TemporalTimeZoneOffset                  |         3.9300 μs |       6.8201 μs |      1.7712 μs |         4.6500 μs |             - |
| TemporalFromParts                       |         2.5400 μs |       8.0247 μs |      2.0840 μs |         1.9000 μs |             - |
| TemporalEndOfMonth                      |         3.9800 μs |      13.0451 μs |      3.3878 μs |         2.0000 μs |             - |
| TemporalDateDiffBig                     |         2.5800 μs |       6.9600 μs |      1.8075 μs |         1.5000 μs |             - |
| SavepointCreate                         |     2,061.9000 μs |     819.1645 μs |    212.7344 μs |     1,970.1000 μs |        1200 B |
| RollbackToSavepoint                     |   107,861.2100 μs |  16,347.3833 μs |  4,245.3635 μs |   109,549.1500 μs |       16408 B |
| ReleaseSavepoint                        |     3,094.1750 μs |   1,548.8716 μs |    239.6896 μs |     3,159.6000 μs |        1720 B |
| NestedSavepointFlow                     |   109,898.1500 μs |  27,313.2992 μs |  4,226.7633 μs |   110,006.6500 μs |       18336 B |
| TransactionCommit                       |   116,733.7800 μs |  34,716.4810 μs |  9,015.7599 μs |   112,480.7000 μs |       14480 B |
| TransactionRollback                     |   105,079.7300 μs |  26,656.3404 μs |  6,922.5670 μs |   101,945.2500 μs |       14480 B |
| TransactionalUpdateDeleteCommit         |   133,740.0600 μs |  13,985.1071 μs |  3,631.8879 μs |   135,297.8000 μs |       24736 B |
| ParameterTransactionCommit              |   117,923.9400 μs |  33,259.8112 μs |  8,637.4674 μs |   116,667.5000 μs |       87448 B |
| ParameterTransactionRollback            |   115,248.7200 μs |  31,205.6855 μs |  8,104.0174 μs |   112,113.7000 μs |       40352 B |
| TempTableRollback                       |     4,423.1300 μs |     695.4192 μs |    180.5982 μs |     4,389.2500 μs |        8192 B |
