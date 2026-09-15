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
| Method                                  | Mean [μs]       | Error [μs]      | StdDev [μs]    | Median [μs]     | Allocated [B] |
|---------------------------------------- |----------------:|----------------:|---------------:|----------------:|--------------:|
| CteSimple                               |   1,496.3600 μs |     568.7589 μs |    147.7049 μs |   1,462.6000 μs |        3504 B |
| SelectCteSimple                         |   1,661.3750 μs |     516.1312 μs |     79.8719 μs |   1,687.5000 μs |        3504 B |
| WindowRowNumber                         |   2,090.4500 μs |     512.5481 μs |     79.3174 μs |   2,074.5500 μs |        4408 B |
| WindowLag                               |   1,295.3200 μs |     516.0318 μs |    134.0118 μs |   1,325.5000 μs |        4048 B |
| SelectExistsPredicate                   |   1,267.8600 μs |     632.3720 μs |    164.2250 μs |   1,324.5000 μs |        4528 B |
| SelectNotExistsPredicate                |   1,325.4400 μs |     927.4509 μs |    240.8560 μs |   1,316.9000 μs |        4384 B |
| SelectLeftJoinAntiJoin                  |   1,057.4400 μs |     506.3074 μs |    131.4864 μs |   1,119.1000 μs |        4384 B |
| SelectCorrelatedCount                   |   1,794.0250 μs |   2,021.0510 μs |    312.7599 μs |   1,884.8000 μs |        5288 B |
| SelectScalarCaseMatrix                  |   1,177.0000 μs |     481.2621 μs |     74.4758 μs |   1,163.5500 μs |       30344 B |
| GroupByHaving                           |   1,448.1700 μs |     727.4419 μs |    188.9144 μs |   1,413.3500 μs |        4080 B |
| SelectGroupByHaving                     |   1,864.0000 μs |   1,205.3006 μs |    186.5216 μs |   1,872.7000 μs |        4080 B |
| UnionAllProjection                      |   1,362.6600 μs |     745.5388 μs |    193.6141 μs |   1,314.7000 μs |        3816 B |
| SelectUnionAllProjection                |   1,167.8000 μs |     822.4709 μs |    127.2783 μs |   1,215.1000 μs |        3816 B |
| UnionDistinctProjection                 |   1,329.5700 μs |     992.0189 μs |    257.6241 μs |   1,196.0500 μs |        3936 B |
| SelectUnionDistinctProjection           |   1,415.4900 μs |     905.3441 μs |    235.1150 μs |   1,315.2500 μs |        3936 B |
| DistinctProjection                      |   1,902.5800 μs |     874.3009 μs |    227.0532 μs |   1,863.7000 μs |        3712 B |
| SelectDistinctProjection                |   1,045.8100 μs |     979.7575 μs |    254.4399 μs |   1,044.4500 μs |        3712 B |
| MultiJoinAggregate                      |   1,446.0800 μs |     890.7426 μs |    231.3230 μs |   1,340.4000 μs |        5704 B |
| SelectMultiJoinAggregate                |   1,894.7400 μs |     615.0591 μs |    159.7289 μs |   1,960.0000 μs |        5704 B |
| SelectScalarSubquery                    |   1,024.1750 μs |     344.2372 μs |     53.2711 μs |   1,020.6500 μs |        3024 B |
| SelectInSubquery                        |   1,277.4800 μs |     401.6876 μs |    104.3170 μs |   1,310.9000 μs |        4536 B |
| SelectNotInSubquery                     |   1,444.1200 μs |     950.0513 μs |    246.7253 μs |   1,494.4000 μs |        4392 B |
| SelectBetweenLikeOrderByMatrix          |   1,323.7400 μs |     631.6505 μs |    164.0376 μs |   1,270.6000 μs |       10960 B |
| CrossApplyProjection                    |   1,562.0000 μs |     981.6748 μs |    151.9153 μs |   1,559.4000 μs |        5136 B |
| SelectCrossApplyProjection              |   1,488.7000 μs |     520.5468 μs |     80.5552 μs |   1,503.6500 μs |        5136 B |
| OuterApplyProjection                    |   1,373.2500 μs |   1,257.1631 μs |    194.5474 μs |   1,384.7500 μs |        5096 B |
| SelectOuterApplyProjection              |   1,366.0200 μs |     922.5286 μs |    239.5777 μs |   1,356.7000 μs |        5096 B |
| PagedNameProjection                     |   1,135.1000 μs |     576.3203 μs |    149.6686 μs |   1,099.8000 μs |       11088 B |
| SelectPagedNameProjection               |   1,732.4300 μs |   1,829.3770 μs |    475.0834 μs |   1,710.5500 μs |       11088 B |
| ParseSimpleSelect                       |      10.0400 μs |      18.2624 μs |      4.7427 μs |       9.3000 μs |         360 B |
| ParseComplexJoin                        |       6.2200 μs |      12.0002 μs |      3.1164 μs |       5.4000 μs |        2184 B |
| ParseInsertReturning                    |       6.5800 μs |      14.2224 μs |      3.6935 μs |       4.6000 μs |        1040 B |
| ParseOnConflictDoUpdate                 |       5.6800 μs |      13.2313 μs |      3.4361 μs |       4.3000 μs |        1616 B |
| ParseAutoDialectTopLimitFetch           |       7.0250 μs |       7.4873 μs |      1.1587 μs |       7.1000 μs |         648 B |
| PivotCount                              |     916.5000 μs |      86.1079 μs |     13.3253 μs |     913.6500 μs |        3048 B |
| SelectPivotCount                        |   1,133.5250 μs |     824.4506 μs |    127.5846 μs |   1,125.2500 μs |        3048 B |
| ReturningInsert                         |  55,976.3200 μs |  11,702.9954 μs |  3,039.2307 μs |  57,090.0000 μs |       11976 B |
| BatchReturningInsert                    |  57,116.3900 μs |  12,751.0392 μs |  3,311.4044 μs |  58,412.4500 μs |       11976 B |
| ReturningUpdate                         |  66,284.3250 μs |   3,211.0446 μs |    496.9127 μs |  66,139.9500 μs |       19560 B |
| MergeBasic                              |  66,802.0500 μs |   5,760.3328 μs |    891.4179 μs |  66,946.1500 μs |       19592 B |
| RelationalComposite                     |  38,753.9000 μs |  19,458.2678 μs |  5,053.2504 μs |  37,617.0000 μs |      104360 B |
| SelectRelationalComposite               |  23,555.2000 μs |  14,637.3909 μs |  3,801.2840 μs |  22,801.0000 μs |      104360 B |
| SelectApplyProjection                   |   2,132.9200 μs |     825.0373 μs |    214.2596 μs |   2,170.2000 μs |        9776 B |
| SelectWindowFunctions                   |   2,470.0600 μs |   1,179.4650 μs |    306.3033 μs |   2,509.3000 μs |       12024 B |
| SelectScalarSubqueryCaseMatrix          |   1,003.1000 μs |     276.1032 μs |     42.7273 μs |     993.5500 μs |       30344 B |
| SelectRangeAndPivot                     |  73,664.7250 μs |  13,623.1287 μs |  2,108.1942 μs |  74,532.4000 μs |       60784 B |
| InListPredicate                         |   1,136.4800 μs |   1,040.9395 μs |    270.3287 μs |   1,151.0000 μs |        4384 B |
| BetweenPredicate                        |     957.5250 μs |     664.2341 μs |    102.7910 μs |     990.0500 μs |        4472 B |
| LikePredicate                           |   1,182.7400 μs |     630.8381 μs |    163.8267 μs |   1,238.1000 μs |        4232 B |
| NotLikePredicate                        |   1,102.4400 μs |     571.9398 μs |    148.5309 μs |   1,043.8000 μs |        4704 B |
| NotEqualPredicate                       |   1,208.1200 μs |     826.3604 μs |    214.6032 μs |   1,158.4000 μs |        4696 B |
| EqualPredicate                          |   1,411.3500 μs |     636.6920 μs |     98.5288 μs |   1,408.7500 μs |        4224 B |
| GreaterThanPredicate                    |     923.4500 μs |      92.8655 μs |     14.3710 μs |     921.7000 μs |        4288 B |
| LessThanPredicate                       |   1,097.9600 μs |     795.1479 μs |    206.4974 μs |     989.4000 μs |        4288 B |
| GreaterThanOrEqualPredicate             |   1,138.3750 μs |     764.9042 μs |    118.3698 μs |   1,161.0000 μs |        4448 B |
| LessThanOrEqualPredicate                |   1,308.8100 μs |   1,273.8133 μs |    330.8053 μs |   1,127.7500 μs |        4448 B |
| NotInSubqueryNull                       |   1,386.7250 μs |   1,082.8891 μs |    167.5783 μs |   1,433.5500 μs |        4192 B |
| SelectInListPredicate                   |   2,116.8400 μs |   1,391.5199 μs |    361.3733 μs |   2,178.6000 μs |        4384 B |
| SelectBetweenPredicate                  |   1,172.0000 μs |     727.7528 μs |    188.9951 μs |   1,069.8000 μs |        4472 B |
| SelectLikePredicate                     |   1,352.2900 μs |   1,487.7512 μs |    386.3643 μs |   1,314.9500 μs |        4232 B |
| SelectNotLikePredicate                  |   1,043.7250 μs |   1,105.0817 μs |    171.0126 μs |   1,093.4000 μs |        4704 B |
| SelectNotEqualPredicate                 |   1,326.9750 μs |   1,722.7938 μs |    266.6042 μs |   1,303.4500 μs |        4696 B |
| SelectEqualPredicate                    |   1,138.8500 μs |     599.9544 μs |     92.8436 μs |   1,117.6500 μs |        4224 B |
| SelectGreaterThanPredicate              |   1,161.2800 μs |     558.4835 μs |    145.0364 μs |   1,187.8000 μs |        4288 B |
| SelectLessThanPredicate                 |   1,932.6800 μs |   2,010.3095 μs |    522.0710 μs |   1,625.7000 μs |        4288 B |
| SelectGreaterThanOrEqualPredicate       |   1,313.0200 μs |     481.9338 μs |    125.1567 μs |   1,354.2000 μs |        4448 B |
| SelectLessThanOrEqualPredicate          |   1,070.8000 μs |     197.8530 μs |     30.6180 μs |   1,074.9000 μs |        4448 B |
| SelectNotInSubqueryNull                 |   1,802.0400 μs |     661.7816 μs |    171.8626 μs |   1,701.2000 μs |        3912 B |
| SelectBetweenLikeOrderBy                |   1,937.1400 μs |   1,488.2582 μs |    386.4959 μs |   2,159.2000 μs |       10960 B |
| CteMaterializedHint                     |       0.9500 μs |       2.3889 μs |      0.3697 μs |       1.1000 μs |             - |
| SelectCteMaterializedHint               |       4.0200 μs |       9.2070 μs |      2.3910 μs |       4.8000 μs |             - |
| DistinctOnProjection                    |       3.6200 μs |       9.6781 μs |      2.5134 μs |       3.5000 μs |             - |
| SelectDistinctOnProjection              |       2.0400 μs |       6.0921 μs |      1.5821 μs |       1.2000 μs |             - |
| OrderByNameMatrix                       |   1,140.8600 μs |     728.1282 μs |    189.0926 μs |   1,145.2000 μs |       14280 B |
| SelectOrderByName                       |   1,121.5800 μs |     727.0421 μs |    188.8105 μs |   1,125.8000 μs |       14280 B |
| SelectOrderByNameMatrix                 |   1,001.1600 μs |     406.0188 μs |    105.4418 μs |   1,051.2000 μs |       14280 B |
| OrderByOrdinalMatrix                    |   1,327.0500 μs |     887.9446 μs |    230.5964 μs |   1,320.2500 μs |       18440 B |
| SelectOrderByOrdinal                    |   1,129.9000 μs |     777.4010 μs |    120.3037 μs |   1,130.0000 μs |       18440 B |
| SelectOrderByOrdinalMatrix              |   1,829.7000 μs |     609.4398 μs |     94.3115 μs |   1,845.4000 μs |       18440 B |
| OrderByNameDescendingMatrix             |   1,645.9400 μs |     498.2266 μs |    129.3879 μs |   1,604.6000 μs |       14288 B |
| SelectOrderByNameDescending             |   1,253.2750 μs |     622.4566 μs |     96.3258 μs |   1,268.0000 μs |       14288 B |
| SelectOrderByNameDescendingMatrix       |   1,370.7600 μs |     520.9465 μs |    135.2881 μs |   1,410.6000 μs |       14288 B |
| NamePaginationMatrix                    |   1,380.9200 μs |     778.3358 μs |    202.1313 μs |   1,390.2000 μs |       14536 B |
| SelectNamePaginationMatrix              |   1,167.6700 μs |     497.7309 μs |    129.2591 μs |   1,175.0500 μs |       14536 B |
| GroupByNameInitialMatrix                |   1,627.1300 μs |   1,417.3922 μs |    368.0923 μs |   1,416.2500 μs |       47648 B |
| SelectGroupByNameInitialMatrix          |   1,365.7000 μs |     484.7697 μs |     75.0186 μs |   1,352.3500 μs |       47648 B |
| GroupByNameHavingMatrix                 |   1,827.4400 μs |   1,206.9212 μs |    313.4336 μs |   1,733.8000 μs |       13688 B |
| SelectGroupByNameHaving                 |   1,203.3000 μs |   1,184.5825 μs |    183.3154 μs |   1,132.4500 μs |       13688 B |
| SelectGroupByNameHavingMatrix           |   1,269.0200 μs |     863.7409 μs |    224.3108 μs |   1,232.6000 μs |       13688 B |
| GroupByOrdinalMatrix                    |   1,722.5400 μs |   1,112.8167 μs |    288.9950 μs |   1,631.5000 μs |       17624 B |
| SelectGroupByOrdinal                    |   1,382.9600 μs |   1,251.6144 μs |    325.0403 μs |   1,341.9000 μs |       17624 B |
| SelectGroupByOrdinalMatrix              |   2,198.3600 μs |   1,283.4507 μs |    333.3081 μs |   2,196.6000 μs |       17624 B |
| DistinctOrderByOrdinalMatrix            |   1,505.7800 μs |     656.6087 μs |    170.5192 μs |   1,524.9000 μs |       17688 B |
| SelectDistinctOrderByOrdinal            |   1,098.6800 μs |     502.8990 μs |    130.6013 μs |   1,037.0000 μs |       17688 B |
| SelectDistinctOrderByOrdinalMatrix      |   1,555.3800 μs |     683.7074 μs |    177.5566 μs |   1,602.0000 μs |       17688 B |
| DistinctLikeOrderByOrdinalMatrix        |   1,392.7750 μs |     543.6251 μs |     84.1266 μs |   1,385.2500 μs |       14336 B |
| SelectDistinctLikeOrderByOrdinal        |   1,422.4000 μs |     859.9380 μs |    133.0764 μs |   1,455.7500 μs |       14336 B |
| SelectDistinctLikeOrderByOrdinalMatrix  |   1,385.4200 μs |   1,645.8690 μs |    427.4270 μs |   1,440.2000 μs |       14336 B |
| JoinTypedExpressionMatrix               |   2,172.1000 μs |     648.1662 μs |    168.3267 μs |   2,266.0000 μs |       44288 B |
| JoinNullAggregateMatrix                 |   1,771.2500 μs |     595.2775 μs |    154.5917 μs |   1,801.5500 μs |       48776 B |
| JoinCastNullMatrix                      |   1,708.1400 μs |     866.5439 μs |    225.0387 μs |   1,747.6000 μs |       54632 B |
| JoinCastTextComparisonMatrix            |   1,628.2600 μs |     769.0922 μs |    199.7308 μs |   1,591.6000 μs |       55072 B |
| JoinHavingCastMatrix                    |   1,732.8800 μs |     751.0818 μs |    195.0536 μs |   1,786.7000 μs |       21568 B |
| JoinLengthNumericMatrix                 |   1,238.8250 μs |     943.9316 μs |    146.0745 μs |   1,228.3500 μs |       62040 B |
| JoinTextCaseLengthMatrix                |   1,623.8200 μs |     513.4535 μs |    133.3422 μs |   1,578.2000 μs |       65320 B |
| JoinDistinctCaseMatrix                  |   1,470.0800 μs |     896.7058 μs |    232.8717 μs |   1,432.2000 μs |       30784 B |
| JoinDistinctHavingMatrix                |   1,520.7100 μs |     892.2024 μs |    231.7021 μs |   1,567.8500 μs |       22776 B |
| SelectJoinTypedExpressionMatrix         |   1,587.9500 μs |     516.2519 μs |     79.8906 μs |   1,590.0000 μs |       44288 B |
| SelectJoinNullAggregateMatrix           |   1,351.3250 μs |     657.7813 μs |    101.7924 μs |   1,331.1000 μs |       48776 B |
| SelectJoinCastNullMatrix                |   1,945.0000 μs |   1,012.1364 μs |    262.8486 μs |   1,989.3000 μs |       54632 B |
| SelectJoinCastTextComparisonMatrix      |   1,646.6800 μs |     654.0512 μs |    169.8550 μs |   1,618.8000 μs |       55072 B |
| SelectJoinHavingCastMatrix              |   1,668.6700 μs |     712.8129 μs |    185.1153 μs |   1,615.8500 μs |       21568 B |
| SelectJoinLengthNumericMatrix           |   1,621.1200 μs |     477.1333 μs |    123.9100 μs |   1,631.4000 μs |       62040 B |
| SelectJoinTextCaseLengthMatrix          |   1,782.4400 μs |     436.1612 μs |    113.2697 μs |   1,747.7000 μs |       65320 B |
| SelectJoinDistinctCaseMatrix            |   1,332.8500 μs |     648.9010 μs |    100.4181 μs |   1,330.0000 μs |       30784 B |
| SelectJoinDistinctHavingMatrix          |   2,224.2600 μs |   1,274.9343 μs |    331.0964 μs |   2,143.4000 μs |       22776 B |
| SelectJoinTemporalMatrix                |   1,618.7900 μs |     450.9288 μs |    117.1048 μs |   1,629.4500 μs |       34784 B |
| SelectJoinWindowMatrix                  |   1,741.6400 μs |     426.7122 μs |    110.8158 μs |   1,734.8000 μs |       26712 B |
| SelectJoinWindowTemporalMatrix          |   1,873.8400 μs |     697.9679 μs |    181.2601 μs |   1,911.7000 μs |       38400 B |
| SelectJoinWindowAggregateTemporalMatrix |   1,814.9750 μs |     288.1025 μs |     44.5842 μs |   1,813.9000 μs |       46424 B |
| StringSplitProjection                   |       5.3000 μs |       8.7724 μs |      2.2782 μs |       5.0000 μs |             - |
| SelectStringSplitFunction               |       0.6000 μs |       4.4458 μs |      0.6880 μs |       0.3500 μs |             - |
| ForJsonPathProjection                   |       2.2200 μs |       8.8036 μs |      2.2863 μs |       0.8000 μs |             - |
| SelectForJsonPath                       |       2.7500 μs |       6.9151 μs |      1.7958 μs |       3.7500 μs |             - |
| JoinWindowTemporalMatrix                |   1,725.1000 μs |   1,718.7728 μs |    265.9820 μs |   1,749.8500 μs |       38400 B |
| JoinTemporalMatrix                      |   1,692.1000 μs |     658.9721 μs |    171.1330 μs |   1,783.8000 μs |       34784 B |
| JoinWindowMatrix                        |   1,386.6400 μs |     680.5422 μs |    176.7346 μs |   1,343.3000 μs |       26712 B |
| JoinWindowAggregateTemporalMatrix       |   1,263.3000 μs |     654.7956 μs |    170.0483 μs |   1,285.8000 μs |       46424 B |
| ApplyTemporalComposite                  |   2,761.9600 μs |   1,208.8669 μs |    313.9389 μs |   2,576.7000 μs |       44352 B |
| SelectApplyTemporalComposite            |   4,150.3400 μs |     647.7114 μs |    168.2086 μs |   4,214.1000 μs |       44352 B |
| ApplyWindowTemporalComposite            |   6,006.5000 μs |   1,457.1184 μs |    225.4907 μs |   6,009.0000 μs |       74264 B |
| SelectApplyWindowTemporalComposite      |   4,990.3800 μs |   1,585.0319 μs |    411.6278 μs |   4,827.6000 μs |       74264 B |
| PartitionPruningSelect                  |   1,317.5800 μs |     862.0855 μs |    223.8809 μs |   1,203.1000 μs |        4024 B |
| SelectPartitionPruning                  |   1,183.4000 μs |     554.3658 μs |    143.9670 μs |   1,247.2000 μs |        4024 B |
| WindowLead                              |   1,051.0750 μs |     337.4274 μs |     52.2173 μs |   1,065.6000 μs |        4064 B |
| WindowRankDenseRank                     |   1,603.8400 μs |   1,250.2219 μs |    324.6787 μs |   1,586.1000 μs |       32880 B |
| WindowFirstLastValue                    |   1,231.3750 μs |   1,189.9194 μs |    184.1413 μs |   1,231.1500 μs |       37640 B |
| WindowNtile                             |   1,466.9400 μs |   1,421.4748 μs |    369.1525 μs |   1,358.7000 μs |       22968 B |
| WindowPercentRankCumeDist               |   1,031.3500 μs |     840.5162 μs |    130.0708 μs |   1,050.2000 μs |       28296 B |
| WindowNthValue                          |   1,695.9000 μs |     826.9882 μs |    214.7662 μs |   1,645.6000 μs |       27504 B |
| SelectWindowRankDenseRank               |   1,600.4000 μs |     692.8904 μs |    179.9414 μs |   1,671.0000 μs |       32880 B |
| SelectWindowFirstLastValue              |   1,622.8800 μs |     558.2171 μs |    144.9672 μs |   1,591.7000 μs |       37640 B |
| SelectWindowNtile                       |   1,359.5200 μs |     710.8784 μs |    184.6129 μs |   1,301.0000 μs |       22968 B |
| SelectWindowPercentRankCumeDist         |   1,691.8300 μs |   1,498.5962 μs |    389.1807 μs |   1,661.4500 μs |       28296 B |
| SelectWindowNthValue                    |   2,065.6500 μs |   1,711.2655 μs |    444.4102 μs |   2,023.1500 μs |       27504 B |
| InsertBatch10                           |  92,787.0000 μs |   6,846.2855 μs |  1,059.4703 μs |  93,024.1500 μs |       39200 B |
| BatchInsert10                           |  61,654.3200 μs |   9,877.1068 μs |  2,565.0533 μs |  62,314.2000 μs |       18256 B |
| BatchInsert100                          |  63,133.0600 μs |   8,960.1953 μs |  2,326.9343 μs |  62,931.0000 μs |       55824 B |
| BatchMixedReadWrite                     |  57,627.4750 μs |   3,294.2450 μs |    509.7881 μs |  57,849.1000 μs |       19584 B |
| BatchScalar                             |  60,770.8800 μs |   6,695.8862 μs |  1,738.9004 μs |  61,091.8000 μs |       19872 B |
| BatchNonQuery                           |  63,860.0600 μs |   4,458.9690 μs |  1,157.9801 μs |  63,929.0000 μs |       21976 B |
| BatchReaderMultiResult                  |  66,851.4000 μs |  11,091.1365 μs |  2,880.3329 μs |  65,413.0000 μs |       19208 B |
| BatchTransactionControl                 |  62,059.2750 μs |   5,024.3034 μs |    777.5165 μs |  62,162.1500 μs |       14736 B |
| ParseMultiStatementBatch                |      12.7000 μs |      10.8298 μs |      2.8125 μs |      13.2000 μs |        2488 B |
| RowCountInBatch                         |  61,298.9600 μs |   7,399.9774 μs |  1,921.7506 μs |  61,550.5000 μs |       16776 B |
| BatchRowCountInBatch                    |  62,655.9750 μs |   8,160.7725 μs |  1,262.8886 μs |  63,029.2000 μs |       16776 B |
| RowCountAfterInsert                     |  56,286.0750 μs |  12,952.1697 μs |  2,004.3626 μs |  56,535.5000 μs |       11768 B |
| RowCountAfterUpdate                     |  68,717.7750 μs |   9,302.0741 μs |  1,439.5063 μs |  68,722.7000 μs |       17144 B |
| RowCountAfterSelect                     |   1,276.6500 μs |     924.1080 μs |    143.0067 μs |   1,316.6000 μs |        3312 B |
| ConnectionOpen                          |   3,421.8400 μs |   1,474.5019 μs |    382.9235 μs |   3,395.7000 μs |       29080 B |
| CreateSchema                            |  52,498.3000 μs |   8,715.7351 μs |  2,263.4487 μs |  52,261.8000 μs |        6328 B |
| CreateTable                             |  47,622.9250 μs |   6,446.5627 μs |    997.6127 μs |  47,345.4500 μs |        6328 B |
| InsertSingle                            |  54,922.1250 μs |  20,573.0110 μs |  3,183.6962 μs |  56,282.4000 μs |       14888 B |
| InsertCustomStartId                     |  68,833.2600 μs |  21,332.3689 μs |  5,539.9485 μs |  68,307.0000 μs |       21864 B |
| InsertDefaultColumns                    |  56,596.9200 μs |   7,778.9364 μs |  2,020.1651 μs |  56,865.6000 μs |       28936 B |
| InsertNullableColumns                   |  52,328.8600 μs |   8,182.5953 μs |  2,124.9940 μs |  52,300.8000 μs |       26840 B |
| InsertNotNullWithoutDefault             |  46,488.5200 μs |  11,121.2010 μs |  2,888.1406 μs |  46,143.2000 μs |       27488 B |
| CheckConstraintsValidInsert             |  54,931.4800 μs |  11,894.3222 μs |  3,088.9177 μs |  56,002.2000 μs |       26416 B |
| CheckConstraintsInvalidInsert           |  50,030.3600 μs |   4,142.0724 μs |  1,075.6830 μs |  50,395.5000 μs |       37168 B |
| CheckConstraintsInvalidUpdate           |  54,713.3500 μs |  12,062.4911 μs |  1,866.6838 μs |  54,832.7000 μs |       43528 B |
| InsertBatch100                          | 424,580.6100 μs | 162,961.0764 μs | 42,320.4741 μs | 412,689.7500 μs |      276032 B |
| InsertBatch100Parallel                  | 134,061.8000 μs |  78,999.4982 μs | 12,225.2598 μs | 135,430.5500 μs |     3647880 B |
| SelectByPk                              |   1,537.2200 μs |   1,785.8682 μs |    463.7843 μs |   1,323.5000 μs |        3576 B |
| SelectJoin                              |   1,179.5200 μs |     517.1466 μs |    134.3013 μs |   1,140.8000 μs |        3128 B |
| SelectJoinCount                         |   1,201.6000 μs |     527.1249 μs |     81.5732 μs |   1,219.3000 μs |        3128 B |
| AllRowsCount                            |   9,082.8000 μs |   1,312.5980 μs |    203.1260 μs |   9,064.0000 μs |        8120 B |
| SelectAllRowsCount                      |   8,290.7750 μs |   3,152.5750 μs |    487.8645 μs |   8,147.2000 μs |        8120 B |
| AllRowsSnapshot                         |   9,513.3500 μs |     638.9633 μs |     98.8803 μs |   9,530.6500 μs |        8480 B |
| SelectAllRowsSnapshot                   |   8,368.5100 μs |   9,619.8881 μs |  2,498.2544 μs |   7,236.8500 μs |        8632 B |
| UpdateByPk                              |  65,471.2500 μs |  23,611.1871 μs |  6,131.7503 μs |  69,099.6500 μs |       19560 B |
| UpdateDeleteRoundTrip                   |  68,915.1300 μs |  17,952.5037 μs |  4,662.2082 μs |  68,701.2500 μs |       24472 B |
| ParameterUpdateDeleteRoundTrip          |  66,854.5000 μs |  49,864.5880 μs |  7,716.6002 μs |  70,609.6500 μs |       24472 B |
| DeleteByPk                              |  64,011.0800 μs |  16,498.3710 μs |  4,284.5746 μs |  62,916.8000 μs |       19968 B |
| ParameterProjection                     |  46,663.6500 μs |  35,904.4761 μs |  5,556.2574 μs |  48,786.1500 μs |       30888 B |
| ParameterInsertSingle                   |  54,464.1800 μs |  21,543.4089 μs |  5,594.7549 μs |  55,961.2000 μs |       23608 B |
| ParameterInsertRoundTrip                |  59,625.6000 μs |  31,903.8874 μs |  8,285.3382 μs |  58,836.8000 μs |       87840 B |
| ParameterInsertNullRoundTrip            |  52,816.5800 μs |  30,897.8384 μs |  8,024.0705 μs |  56,050.8000 μs |       42256 B |
| ParameterSelectByNameMatrix             |   1,435.5600 μs |   1,023.0956 μs |    265.6947 μs |   1,339.2000 μs |        8888 B |
| ParameterSelectByIdMatrix               |   1,551.5800 μs |   1,022.0565 μs |    265.4248 μs |   1,456.9000 μs |        8880 B |
| ParameterRoundTripMatrix                |  51,446.5400 μs |  13,147.2646 μs |  3,414.3029 μs |  51,719.0000 μs |       41744 B |
| ParameterTypeMatrix                     |  48,102.6200 μs |  22,657.8028 μs |  5,884.1594 μs |  48,158.4000 μs |       60208 B |
| ParameterDateCurrencyMatrix             |  50,578.3800 μs |  32,672.9075 μs |  8,485.0504 μs |  53,319.8000 μs |       24376 B |
| SelectParameterByName                   |   1,454.2000 μs |     663.5154 μs |    172.3129 μs |   1,423.2000 μs |        8888 B |
| SelectParameterById                     |   1,790.6000 μs |     804.6273 μs |    208.9591 μs |   1,723.0000 μs |        8880 B |
| SelectParameterRoundTripMatrix          |  49,849.7000 μs |  15,777.4626 μs |  4,097.3570 μs |  51,677.6000 μs |       41744 B |
| SelectParameterTypeMatrix               |  45,953.9400 μs |  28,108.1833 μs |  7,299.6060 μs |  49,130.3000 μs |       60208 B |
| SelectParameterDateCurrencyMatrix       |  45,568.4250 μs |  21,186.4331 μs |  3,278.6240 μs |  46,459.3500 μs |       25424 B |
| TypedFieldStorageMatrix                 |  69,645.2200 μs |  35,174.6232 μs |  9,134.7380 μs |  72,103.0000 μs |      209784 B |
| TypedFieldFunctionMatrix                |  64,035.3000 μs |  13,464.3135 μs |  2,083.6174 μs |  64,997.3500 μs |       89208 B |
| TypedFieldCalculationMatrix             |  63,218.9000 μs |  16,834.3446 μs |  4,371.8259 μs |  66,287.9000 μs |       80696 B |
| TypedFieldAndFunctionBlend              |  72,655.1400 μs |  27,461.1271 μs |  7,131.5675 μs |  76,080.8000 μs |       48456 B |
| TypedFieldCompoundPredicateMatrix       |  65,908.3000 μs |  28,762.8014 μs |  7,469.6082 μs |  68,093.9000 μs |       20528 B |
| TypedFieldCastCalculationMatrix         |  64,066.8000 μs |  21,478.7557 μs |  5,577.9647 μs |  65,400.2000 μs |       88352 B |
| CastCalculationMatrix                   |  60,358.4750 μs |  15,651.9614 μs |  2,422.1584 μs |  61,223.8000 μs |       88352 B |
| TypedFieldNullComparisonMatrix          |  61,682.7200 μs |  14,533.1404 μs |  3,774.2104 μs |  61,404.3000 μs |       72856 B |
| NullComparisonMatrix                    |  64,357.7800 μs |  20,664.9232 μs |  5,366.6150 μs |  66,053.6000 μs |       72856 B |
| TypedFieldTextLengthMatrix              |  64,634.8500 μs |  33,860.5897 μs |  8,793.4876 μs |  63,517.2500 μs |       77328 B |
| TextLengthMatrix                        |  67,695.4000 μs |   5,993.4978 μs |  1,556.4923 μs |  68,204.7000 μs |       77328 B |
| TypedFieldTextCaseMatrix                |  65,897.7400 μs |   9,790.5497 μs |  2,542.5747 μs |  67,403.1000 μs |       94608 B |
| TextCaseMatrix                          |  63,966.4000 μs |  14,631.1993 μs |  3,799.6760 μs |  64,106.6000 μs |       94608 B |
| TypedFieldPredicateMatrix               |  61,298.0400 μs |  22,111.5552 μs |  5,742.3007 μs |  62,921.1000 μs |       61144 B |
| StoredProcedureCall                     |       2.4000 μs |       5.4115 μs |      1.4053 μs |       2.7000 μs |             - |
| SequenceNextValue                       |  51,272.5200 μs |  17,601.9761 μs |  4,571.1773 μs |  51,959.2000 μs |       12776 B |
| SequenceNextValues                      |  49,964.3000 μs |  59,988.3143 μs |  9,283.2580 μs |  53,846.3500 μs |       12776 B |
| SequenceCurrentValue                    |  57,615.0800 μs |  15,526.5880 μs |  4,032.2056 μs |  58,653.3000 μs |       18216 B |
| SequenceInsertRoundTrip                 | 103,879.6900 μs |  27,543.3122 μs |  7,152.9107 μs | 104,361.3500 μs |       55864 B |
| SequenceInsertExpression                | 108,919.4400 μs |  34,636.3088 μs |  8,994.9394 μs | 102,728.3000 μs |       26352 B |
| SequenceSelectProjection                |  52,720.9200 μs |  16,999.3238 μs |  4,414.6704 μs |  50,085.9000 μs |       10280 B |
| SequenceExpressionFilter                | 100,662.0100 μs |  24,548.9955 μs |  6,375.2962 μs |  99,944.7500 μs |       23064 B |
| SequenceCaseWhereMatrix                 |  51,529.3600 μs |  10,947.7884 μs |  2,843.1059 μs |  51,908.9000 μs |       16728 B |
| SequenceTemporalMatrix                  |  53,672.0200 μs |  21,372.1092 μs |  5,550.2689 μs |  54,394.7000 μs |       16296 B |
| SequenceJoinAggregate                   | 195,432.4250 μs |  25,821.4182 μs |  3,995.8930 μs | 194,241.8500 μs |      167328 B |
| ExecutionPlan                           |   1,425.3600 μs |     430.4939 μs |    111.7979 μs |   1,376.4000 μs |        2824 B |
| ExecutionPlanSelect                     |   1,277.2750 μs |     267.4183 μs |     41.3833 μs |   1,286.5000 μs |        2824 B |
| ExecutionPlanJoin                       |     813.9500 μs |     263.9723 μs |     40.8500 μs |     818.1500 μs |        3120 B |
| ExecutionPlanDml                        |   4,455.0000 μs |     460.3626 μs |    119.5547 μs |   4,426.1000 μs |        2856 B |
| DebugTraceSelect                        |   1,209.8500 μs |     365.2103 μs |     56.5167 μs |   1,201.1500 μs |        3192 B |
| DebugTraceBatch                         |  14,693.2250 μs |   1,887.8736 μs |    292.1505 μs |  14,642.6000 μs |       10112 B |
| DebugTraceJson                          |      35.5400 μs |      79.3436 μs |     20.6053 μs |      25.6000 μs |         968 B |
| LastExecutionPlansHistory               |   2,077.0800 μs |   1,240.4496 μs |    322.1408 μs |   2,031.3000 μs |        5408 B |
| ParseStringAggregateWithinGroup         |       4.8750 μs |      18.2420 μs |      2.8230 μs |       3.7500 μs |        1144 B |
| Upsert                                  |  59,611.4700 μs |  20,831.0480 μs |  5,409.7570 μs |  60,632.7500 μs |       19592 B |
| MergeInsertThenUpdate                   |       3.0400 μs |       5.3744 μs |      1.3957 μs |       3.5000 μs |             - |
| UpsertInsertThenUpdate                  |  62,731.5800 μs |  10,876.3919 μs |  2,824.5644 μs |  63,177.8000 μs |       22160 B |
| StringAggregate                         |   1,681.8400 μs |   1,380.7843 μs |    358.5853 μs |   1,587.8000 μs |        3016 B |
| DateScalar                              |   1,356.0000 μs |     680.2231 μs |    105.2653 μs |   1,333.2500 μs |        2664 B |
| ScalarTemporalMatrix                    |   4,874.7500 μs |     965.5513 μs |    149.4201 μs |   4,912.8500 μs |       13944 B |
| MathFunctions                           |   8,768.1000 μs |   2,006.3141 μs |    521.0334 μs |   8,629.4000 μs |       29536 B |
| MathLogBaseFunction                     |   1,430.5000 μs |   1,762.2049 μs |    457.6390 μs |   1,222.2000 μs |        2752 B |
| MathLog2Function                        |   1,541.9250 μs |   1,352.6910 μs |    209.3304 μs |   1,543.3000 μs |        2640 B |
| MathPiFunction                          |   1,701.3500 μs |     527.8330 μs |     81.6827 μs |   1,713.1500 μs |        2704 B |
| MathRandFunction                        |   1,016.2500 μs |     912.4153 μs |    141.1973 μs |     997.9000 μs |        2736 B |
| MathRemainderFunction                   |       3.5500 μs |       5.9902 μs |      1.5556 μs |       3.8500 μs |             - |
| MathTruncFunction                       |       2.5400 μs |       8.7283 μs |      2.2667 μs |       1.8000 μs |             - |
| MathCotFunction                         |   1,301.8750 μs |     879.0126 μs |    136.0282 μs |   1,289.3000 μs |        2728 B |
| MySqlUtilityMathFunctions               |   4,961.8750 μs |   1,708.8496 μs |    264.4464 μs |   4,967.8000 μs |       16584 B |
| GreatestLeastModFunctions               |       1.8200 μs |       6.6103 μs |      1.7167 μs |       1.1000 μs |             - |
| Db2AliasMathFunctions                   |       1.0500 μs |       3.0079 μs |      0.4655 μs |       1.0500 μs |             - |
| FirebirdAliasMathFunctions              |       4.9250 μs |       2.1351 μs |      0.3304 μs |       4.9500 μs |             - |
| MathTranscendentalFunctions             |   9,423.7500 μs |   4,483.8171 μs |  1,164.4331 μs |   8,984.2500 μs |       19632 B |
| SqlServerMetadataFunctions              |     199.8800 μs |     181.3816 μs |     47.1042 μs |     220.9000 μs |       24656 B |
| ScopeIdentity                           |     292.6300 μs |     290.8453 μs |     75.5316 μs |     294.8500 μs |       24232 B |
| SqlServerSystemFunctions                |     265.9700 μs |     199.1899 μs |     51.7290 μs |     257.4500 μs |       24568 B |
| SqlServerSpecialFunctions               |     201.8500 μs |     170.9311 μs |     26.4518 μs |     212.8500 μs |       24304 B |
| SqlServerContextFunctions               |     211.1800 μs |     103.6833 μs |     26.9262 μs |     218.8000 μs |       24336 B |
| SqlServerTransactionStateFunctions      |     179.2400 μs |     214.8736 μs |     55.8020 μs |     189.6000 μs |       24376 B |
| SqlServerSessionFunctions               |     140.7000 μs |     174.9799 μs |     45.4417 μs |     117.4000 μs |       24496 B |
| StringBasicFunctions                    |     184.8000 μs |      71.5096 μs |     18.5708 μs |     177.4000 μs |       24264 B |
| StringUtilityFunctions                  |     200.9800 μs |     145.1451 μs |     37.6937 μs |     193.1000 μs |       24344 B |
| StringMetadataFunctions                 |     121.1500 μs |      39.9408 μs |      6.1809 μs |     120.8500 μs |       24312 B |
| StringEscape                            |       3.3200 μs |       8.0560 μs |      2.0921 μs |       2.6000 μs |             - |
| Translate                               |       3.7000 μs |       6.4549 μs |      1.6763 μs |       3.8000 μs |             - |
| FormatMessage                           |       3.8200 μs |       6.3179 μs |      1.6407 μs |       3.9000 μs |             - |
| IsJson                                  |       3.4000 μs |       7.7827 μs |      2.0211 μs |       3.7000 μs |             - |
| Format                                  |       4.0600 μs |       9.0740 μs |      2.3565 μs |       4.9000 μs |             - |
| ParseFamily                             |     141.8500 μs |      74.9080 μs |     11.5921 μs |     139.6500 μs |       24208 B |
| Soundex                                 |     161.1800 μs |     185.0921 μs |     48.0678 μs |     139.6000 μs |       24184 B |
| Compression                             |     206.5000 μs |      82.6503 μs |     12.7902 μs |     208.5500 μs |       24224 B |
| ApproxCountDistinct                     |     199.7000 μs |      70.9976 μs |     10.9870 μs |     201.3500 μs |       24384 B |
| PercentileAggregateFunctions            |       4.3800 μs |       3.7274 μs |      0.9680 μs |       4.3000 μs |             - |
| SqlServerAggregateFunctions             |     172.1200 μs |     151.9437 μs |     39.4593 μs |     158.7000 μs |       24512 B |
| StringAggregateOrdered                  |   1,484.9800 μs |     773.9803 μs |    201.0002 μs |   1,613.1000 μs |        3040 B |
| StringAggregateDistinct                 |   1,111.1200 μs |     269.1758 μs |     69.9041 μs |   1,144.3000 μs |        3104 B |
| StringAggregateCustomSeparator          |   1,288.8000 μs |     627.1825 μs |     97.0572 μs |   1,283.3500 μs |        3040 B |
| StringAggregateLargeGroup               |   1,346.3000 μs |     491.6098 μs |     76.0772 μs |   1,372.3000 μs |        3096 B |
| StringAggregateSummaryMatrix            |   3,171.6200 μs |     491.5434 μs |    127.6523 μs |   3,215.7000 μs |       10992 B |
| StringAggregateGroupCaseMatrix          |   1,576.9900 μs |     605.6353 μs |    157.2816 μs |   1,489.5500 μs |       25696 B |
| StringAggregationSummaryMatrix          |   4,449.1600 μs |   1,678.2118 μs |    435.8263 μs |   4,557.4000 μs |       10992 B |
| StringAggregationGroupCaseMatrix        |   1,898.3400 μs |     922.2424 μs |    239.5034 μs |   1,965.1000 μs |       25696 B |
| StringAggregationVariants               |   4,800.0500 μs |     943.7315 μs |    146.0435 μs |   4,836.7000 μs |       15936 B |
| SequenceNextValue                       |  53,259.7400 μs |  17,954.7323 μs |  4,662.7870 μs |  53,537.9000 μs |       12776 B |
| ParseJsonExtract                        |       9.3900 μs |      12.5060 μs |      3.2478 μs |       9.4500 μs |         800 B |
| JsonInsertCast                          |   1,112.0250 μs |     504.1109 μs |     78.0117 μs |   1,138.3000 μs |        2744 B |
| JsonInsertCastReturnsNull               |   1,108.0250 μs |     509.4686 μs |     78.8408 μs |   1,130.8000 μs |        2744 B |
| JsonScalarRead                          |     992.8750 μs |     782.3226 μs |    121.0653 μs |     952.5000 μs |        2752 B |
| JsonPathRead                            |     848.5250 μs |     329.8166 μs |     51.0395 μs |     858.5000 μs |        2776 B |
| JsonMissingPathRead                     |   1,193.6750 μs |   1,429.4456 μs |    221.2083 μs |   1,272.5000 μs |        2720 B |
| JsonMissingPathReturnsNull              |   1,402.8500 μs |     510.6183 μs |     79.0188 μs |   1,417.2500 μs |        2720 B |
| JsonQueryRootFragment                   |       3.9400 μs |      15.3944 μs |      3.9979 μs |       1.4000 μs |             - |
| JsonModifyReplace                       |       2.2600 μs |       7.2531 μs |      1.8836 μs |       1.2000 μs |             - |
| JsonTypedFieldMatrix                    |  63,035.5000 μs |  58,878.6633 μs |  9,111.5383 μs |  65,860.0000 μs |       85624 B |
| JsonEachFromArray                       |       2.5000 μs |       6.6862 μs |      1.7364 μs |       2.5000 μs |             - |
| JsonEachFromObject                      |       2.5200 μs |       7.6695 μs |      1.9917 μs |       2.6000 μs |             - |
| JsonTreeStructure                       |       3.9000 μs |      14.2847 μs |      2.2106 μs |       4.8500 μs |             - |
| OpenJsonArray                           |       2.8000 μs |      10.8515 μs |      1.6793 μs |       3.3500 μs |             - |
| CreateTableWithFK                       | 106,269.3400 μs |  18,467.4798 μs |  4,795.9459 μs | 109,042.0000 μs |       13696 B |
| CreateTableWithFKInsert                 | 109,592.8100 μs |  45,634.8139 μs | 11,851.2163 μs | 114,089.7500 μs |       13808 B |
| InsertInTableWithFK                     | 102,004.3700 μs |  25,702.6190 μs |  6,674.8885 μs | 105,058.2500 μs |       13808 B |
| DropTable                               |  43,945.4200 μs |  21,470.2951 μs |  5,575.7675 μs |  46,304.9000 μs |        6224 B |
| TempTableCreateAndUse                   |  18,429.4800 μs |     855.8021 μs |    222.2491 μs |  18,560.8000 μs |       10128 B |
| TempTableCrossConnectionIsolation       |   7,559.3600 μs |     910.8164 μs |    236.5361 μs |   7,700.3000 μs |       55376 B |
| ResetVolatileData                       |   6,024.0800 μs |   1,607.1465 μs |    417.3708 μs |   5,996.9000 μs |       49760 B |
| ResetAllVolatileData                    |   7,280.0600 μs |   2,311.0207 μs |    600.1647 μs |   7,128.6000 μs |       49760 B |
| ConnectionReopenAfterClose              |   6,532.7400 μs |   1,586.2471 μs |    411.9433 μs |   6,522.2000 μs |       48760 B |
| FluentSchemaBuild                       |       9.3250 μs |      18.9089 μs |      2.9262 μs |       8.4000 μs |         216 B |
| FluentSeed100                           |       8.2500 μs |      10.0871 μs |      1.5610 μs |       7.8000 μs |        8040 B |
| FluentSeed1000                          |      59.5500 μs |      39.3457 μs |      6.0888 μs |      57.7500 μs |       80040 B |
| FluentScenarioCompose                   |      10.8200 μs |      15.6778 μs |      4.0715 μs |      10.8000 μs |        1320 B |
| SchemaSnapshotExport                    |       9.8000 μs |       6.1248 μs |      1.5906 μs |      10.5000 μs |         192 B |
| SchemaSnapshotToJson                    |      31.5000 μs |      35.0091 μs |      9.0918 μs |      34.3000 μs |         288 B |
| SchemaSnapshotLoadJson                  |      15.4800 μs |      25.6197 μs |      6.6533 μs |      19.3000 μs |         408 B |
| SchemaSnapshotApply                     |      13.8600 μs |      15.5048 μs |      4.0265 μs |      13.9000 μs |         192 B |
| SchemaSnapshotRoundTrip                 |      42.9800 μs |      95.3104 μs |     24.7518 μs |      30.2000 μs |        1040 B |
| SchemaSnapshotCompare                   |      61.6200 μs |      77.2558 μs |     20.0631 μs |      70.9000 μs |        4816 B |
| TemporalCurrentTimestamp                |     983.4800 μs |   1,069.3383 μs |    277.7037 μs |     822.8000 μs |        2664 B |
| TemporalDateAdd                         |     889.4000 μs |     805.4383 μs |    124.6425 μs |     869.1000 μs |        2664 B |
| TemporalNowWhere                        |   1,150.2400 μs |     688.6700 μs |    178.8454 μs |   1,051.5000 μs |        2976 B |
| TemporalNowOrderBy                      |   1,265.5400 μs |     593.3349 μs |    154.0872 μs |   1,286.9000 μs |        2976 B |
| TemporalFieldMatrix                     |  64,823.6800 μs |  15,399.2294 μs |  3,999.1310 μs |  62,817.7000 μs |       74336 B |
| TemporalComparisonMatrix                |  63,271.5400 μs |  21,432.1332 μs |  5,565.8569 μs |  66,765.0000 μs |       54344 B |
| TemporalArithmeticMatrix                |  62,240.6100 μs |  16,454.3542 μs |  4,273.1435 μs |  62,976.0500 μs |       62112 B |
| TemporalDateTrunc                       |       4.0200 μs |      11.0346 μs |      2.8657 μs |       4.5000 μs |             - |
| TemporalTimeZoneOffset                  |       3.5600 μs |       5.6828 μs |      1.4758 μs |       4.3000 μs |             - |
| TemporalFromParts                       |       3.9700 μs |       9.3666 μs |      2.4325 μs |       4.6500 μs |             - |
| TemporalEndOfMonth                      |       3.4600 μs |       6.7502 μs |      1.7530 μs |       3.6000 μs |             - |
| TemporalDateDiffBig                     |       3.4200 μs |       4.8048 μs |      1.2478 μs |       3.6000 μs |             - |
| SavepointCreate                         |   2,229.4200 μs |     845.2510 μs |    219.5090 μs |   2,207.4000 μs |        1200 B |
| RollbackToSavepoint                     |  61,510.7000 μs |  23,167.1122 μs |  6,016.4255 μs |  60,259.7000 μs |       16208 B |
| ReleaseSavepoint                        |   3,238.9750 μs |     628.6614 μs |     97.2861 μs |   3,249.7000 μs |        1720 B |
| NestedSavepointFlow                     |  64,155.8000 μs |  17,700.0887 μs |  2,739.1083 μs |  65,088.0000 μs |       18136 B |
| TransactionCommit                       |  60,909.9000 μs |  18,467.7480 μs |  4,796.0155 μs |  58,801.5000 μs |       14280 B |
| TransactionRollback                     |  54,884.2750 μs |  11,268.9392 μs |  1,743.8808 μs |  54,810.4500 μs |       14280 B |
| TransactionalUpdateDeleteCommit         |  67,936.4100 μs |   4,481.2315 μs |  1,163.7616 μs |  67,999.9500 μs |       24880 B |
| ParameterTransactionCommit              |  63,466.3250 μs |  13,892.2016 μs |  2,149.8336 μs |  63,919.1500 μs |       87736 B |
| ParameterTransactionRollback            |  62,418.6200 μs |  13,024.5128 μs |  3,382.4246 μs |  60,489.6000 μs |       40344 B |
| TempTableRollback                       |   5,219.7800 μs |   1,173.3250 μs |    304.7088 μs |   5,252.7000 μs |        7920 B |
