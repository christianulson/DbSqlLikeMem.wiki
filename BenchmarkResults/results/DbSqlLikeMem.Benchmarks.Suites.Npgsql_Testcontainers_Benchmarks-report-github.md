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
| Method                                  | Mean [μs]       | Error [μs]      | StdDev [μs]     | Median [μs]     | Allocated [B] |
|---------------------------------------- |----------------:|----------------:|----------------:|----------------:|--------------:|
| CteSimple                               |   1,510.6800 μs |     596.2317 μs |     154.8395 μs |   1,462.4000 μs |        2424 B |
| SelectCteSimple                         |   1,592.0000 μs |   1,712.4471 μs |     265.0031 μs |   1,708.5500 μs |        2424 B |
| WindowRowNumber                         |   1,482.6200 μs |     646.4458 μs |     167.8799 μs |   1,470.2000 μs |        3248 B |
| WindowLag                               |   1,316.5000 μs |     367.2256 μs |      56.8286 μs |   1,325.2500 μs |        2760 B |
| SelectExistsPredicate                   |   1,308.8000 μs |     745.3482 μs |     193.5645 μs |   1,212.4000 μs |        2888 B |
| SelectNotExistsPredicate                |   1,266.9250 μs |     431.8496 μs |      66.8292 μs |   1,245.9500 μs |        2880 B |
| SelectLeftJoinAntiJoin                  |   1,491.2500 μs |   1,038.8483 μs |     269.7856 μs |   1,428.3500 μs |        3008 B |
| SelectCorrelatedCount                   |   1,459.5900 μs |     842.7655 μs |     218.8635 μs |   1,380.0500 μs |        3912 B |
| SelectScalarCaseMatrix                  |   1,504.0400 μs |     972.5324 μs |     252.5636 μs |   1,389.9000 μs |       28752 B |
| GroupByHaving                           |   1,052.0750 μs |     366.6966 μs |      56.7467 μs |   1,047.7500 μs |        2944 B |
| SelectGroupByHaving                     |   1,598.6800 μs |     601.2935 μs |     156.1540 μs |   1,648.5000 μs |        2944 B |
| UnionAllProjection                      |   1,259.0400 μs |     680.4898 μs |     176.7210 μs |   1,307.4000 μs |        2656 B |
| SelectUnionAllProjection                |   1,410.2100 μs |     653.5675 μs |     169.7294 μs |   1,418.0500 μs |        2784 B |
| UnionDistinctProjection                 |   1,448.0200 μs |     991.3058 μs |     257.4390 μs |   1,363.6000 μs |        2952 B |
| SelectUnionDistinctProjection           |   1,778.2800 μs |   1,277.3639 μs |     331.7273 μs |   1,710.8000 μs |        2952 B |
| DistinctProjection                      |   1,536.9900 μs |     867.8070 μs |     225.3667 μs |   1,511.6500 μs |        2552 B |
| SelectDistinctProjection                |   1,187.5200 μs |   1,130.4975 μs |     293.5866 μs |   1,196.8000 μs |        2552 B |
| MultiJoinAggregate                      |   1,604.6800 μs |   1,260.6680 μs |     327.3915 μs |   1,618.6000 μs |        4336 B |
| SelectMultiJoinAggregate                |   1,383.4200 μs |     906.7967 μs |     235.4922 μs |   1,384.5000 μs |        4336 B |
| SelectScalarSubquery                    |   1,603.7200 μs |     205.7414 μs |      53.4304 μs |   1,628.3000 μs |        2384 B |
| SelectInSubquery                        |   1,607.0500 μs |   1,074.4043 μs |     166.2653 μs |   1,645.9500 μs |        3144 B |
| SelectNotInSubquery                     |   1,433.0000 μs |     750.5925 μs |     194.9265 μs |   1,448.6000 μs |        2952 B |
| SelectBetweenLikeOrderByMatrix          |   1,574.8500 μs |   2,254.6434 μs |     348.9086 μs |   1,605.4000 μs |        9960 B |
| CrossApplyProjection                    |   1,666.7250 μs |   1,124.7516 μs |     174.0565 μs |   1,610.0500 μs |        3576 B |
| SelectCrossApplyProjection              |   1,589.0800 μs |     456.6392 μs |     118.5878 μs |   1,509.5000 μs |        3264 B |
| OuterApplyProjection                    |   1,773.9000 μs |   1,061.1704 μs |     275.5826 μs |   1,705.0000 μs |        3792 B |
| SelectOuterApplyProjection              |   2,209.6500 μs |   1,398.3753 μs |     216.4001 μs |   2,193.6500 μs |        3792 B |
| PagedNameProjection                     |   1,441.1250 μs |     870.8266 μs |     134.7614 μs |   1,428.8000 μs |       10048 B |
| SelectPagedNameProjection               |   1,189.8500 μs |     626.2141 μs |      96.9073 μs |   1,204.5000 μs |       10048 B |
| ParseSimpleSelect                       |       7.2500 μs |      14.0351 μs |       3.6449 μs |       6.7500 μs |         360 B |
| ParseComplexJoin                        |       2.8750 μs |       6.6609 μs |       1.0308 μs |       2.4500 μs |        2184 B |
| ParseInsertReturning                    |       5.3800 μs |      12.5409 μs |       3.2568 μs |       3.7000 μs |        1040 B |
| ParseOnConflictDoUpdate                 |       6.0800 μs |      16.2262 μs |       4.2139 μs |       3.8000 μs |        1616 B |
| ParseAutoDialectTopLimitFetch           |       6.2500 μs |       6.2269 μs |       1.6171 μs |       5.7500 μs |         648 B |
| PivotCount                              |   1,057.5000 μs |     405.3362 μs |      62.7262 μs |   1,080.9500 μs |        2328 B |
| SelectPivotCount                        |   1,308.7400 μs |     509.9449 μs |     132.4311 μs |   1,243.0000 μs |        2328 B |
| ReturningInsert                         |  15,480.9700 μs |   1,536.8991 μs |     399.1278 μs |  15,520.0500 μs |       11192 B |
| BatchReturningInsert                    |  15,065.1750 μs |   3,684.0576 μs |     570.1120 μs |  15,174.4000 μs |       11192 B |
| ReturningUpdate                         |  24,397.5250 μs |   2,653.2506 μs |     410.5935 μs |  24,549.3000 μs |       14024 B |
| MergeBasic                              |  28,763.4700 μs |  10,236.8879 μs |   2,658.4873 μs |  28,458.7500 μs |       14136 B |
| RelationalComposite                     |  22,415.1600 μs |   3,499.8612 μs |     908.9029 μs |  22,371.0000 μs |       82888 B |
| SelectRelationalComposite               |  23,831.0500 μs |  10,775.7953 μs |   1,667.5662 μs |  24,220.7500 μs |       81952 B |
| SelectApplyProjection                   |   3,051.8600 μs |   1,682.7567 μs |     437.0066 μs |   3,201.5000 μs |        6616 B |
| SelectWindowFunctions                   |   3,803.3600 μs |   1,241.8849 μs |     322.5136 μs |   3,731.9000 μs |        8264 B |
| SelectScalarSubqueryCaseMatrix          |   2,046.4300 μs |     950.4916 μs |     246.8396 μs |   2,008.4500 μs |       28808 B |
| SelectRangeAndPivot                     |  90,798.6750 μs |  13,866.9125 μs |   2,145.9200 μs |  91,482.5500 μs |       44016 B |
| InListPredicate                         |   1,883.6600 μs |   1,566.2145 μs |     406.7409 μs |   1,860.5000 μs |        2680 B |
| BetweenPredicate                        |   1,416.4200 μs |   1,011.8093 μs |     262.7637 μs |   1,391.5000 μs |        3080 B |
| LikePredicate                           |   1,355.4500 μs |     392.0088 μs |      60.6638 μs |   1,344.9500 μs |        2664 B |
| NotLikePredicate                        |   1,574.9500 μs |     815.4891 μs |     126.1978 μs |   1,630.6500 μs |        3408 B |
| NotEqualPredicate                       |   1,326.5200 μs |     962.0618 μs |     249.8444 μs |   1,293.4000 μs |        3400 B |
| EqualPredicate                          |   1,198.4200 μs |     542.8201 μs |     140.9687 μs |   1,155.6000 μs |        2784 B |
| GreaterThanPredicate                    |   1,233.2000 μs |   1,170.8712 μs |     304.0715 μs |   1,108.9000 μs |        2848 B |
| LessThanPredicate                       |   1,391.2600 μs |     986.0828 μs |     256.0826 μs |   1,288.1000 μs |        2664 B |
| GreaterThanOrEqualPredicate             |   1,278.3750 μs |   1,577.1833 μs |     244.0709 μs |   1,304.6000 μs |        3184 B |
| LessThanOrEqualPredicate                |   1,471.1400 μs |     919.1380 μs |     238.6972 μs |   1,412.3000 μs |        3184 B |
| NotInSubqueryNull                       |   1,700.5800 μs |     902.6279 μs |     234.4096 μs |   1,564.6000 μs |        2256 B |
| SelectInListPredicate                   |   2,247.5800 μs |     778.3771 μs |     202.1421 μs |   2,259.3000 μs |        2992 B |
| SelectBetweenPredicate                  |   1,436.5000 μs |     679.1326 μs |     176.3686 μs |   1,402.5000 μs |        3080 B |
| SelectLikePredicate                     |   1,025.5500 μs |     216.0757 μs |      33.4380 μs |   1,025.2500 μs |        2608 B |
| SelectNotLikePredicate                  |   1,195.4900 μs |     881.6708 μs |     228.9671 μs |   1,238.5500 μs |        3280 B |
| SelectNotEqualPredicate                 |   1,449.6200 μs |     599.1378 μs |     155.5942 μs |   1,427.5000 μs |        3400 B |
| SelectEqualPredicate                    |   1,188.4300 μs |   1,506.6666 μs |     391.2765 μs |   1,015.1500 μs |        2784 B |
| SelectGreaterThanPredicate              |   1,778.5400 μs |   1,205.8485 μs |     313.1550 μs |   1,717.9000 μs |        2976 B |
| SelectLessThanPredicate                 |   1,484.4200 μs |     909.2704 μs |     236.1346 μs |   1,487.6000 μs |        2976 B |
| SelectGreaterThanOrEqualPredicate       |   1,463.3300 μs |   1,000.7723 μs |     259.8974 μs |   1,332.3500 μs |        3184 B |
| SelectLessThanOrEqualPredicate          |   1,441.2800 μs |     607.0412 μs |     157.6467 μs |   1,474.2000 μs |        3184 B |
| SelectNotInSubqueryNull                 |   1,581.7000 μs |   1,280.4368 μs |     332.5254 μs |   1,356.6000 μs |        2568 B |
| SelectBetweenLikeOrderBy                |   1,155.1500 μs |     561.6646 μs |      86.9182 μs |   1,150.7000 μs |        9832 B |
| CteMaterializedHint                     |   1,537.7400 μs |   1,264.7942 μs |     328.4630 μs |   1,469.4000 μs |        2416 B |
| SelectCteMaterializedHint               |   1,613.5000 μs |     800.4797 μs |     207.8820 μs |   1,505.8000 μs |        2416 B |
| DistinctOnProjection                    |   1,531.1400 μs |     249.3691 μs |      64.7604 μs |   1,559.4000 μs |        3632 B |
| SelectDistinctOnProjection              |   1,835.8800 μs |   1,028.3050 μs |     267.0476 μs |   1,846.1000 μs |        3632 B |
| OrderByNameMatrix                       |   1,102.6700 μs |     471.6633 μs |     122.4895 μs |   1,142.8500 μs |       13248 B |
| SelectOrderByName                       |   1,378.4700 μs |     772.7782 μs |     200.6880 μs |   1,365.4500 μs |       13248 B |
| SelectOrderByNameMatrix                 |   1,946.7000 μs |     883.4900 μs |     229.4395 μs |   1,838.8000 μs |       13248 B |
| OrderByOrdinalMatrix                    |   1,160.8250 μs |     319.0100 μs |      49.3672 μs |   1,156.6500 μs |       17216 B |
| SelectOrderByOrdinal                    |   1,202.1500 μs |     156.4789 μs |      24.2153 μs |   1,212.3000 μs |       17216 B |
| SelectOrderByOrdinalMatrix              |   1,717.4900 μs |   1,716.2059 μs |     445.6932 μs |   1,560.9500 μs |       17216 B |
| OrderByNameDescendingMatrix             |   1,307.5800 μs |   1,159.8351 μs |     301.2055 μs |   1,160.0000 μs |       13128 B |
| SelectOrderByNameDescending             |   1,282.7300 μs |   1,081.3965 μs |     280.8352 μs |   1,363.1500 μs |       13128 B |
| SelectOrderByNameDescendingMatrix       |   1,669.8400 μs |     785.9284 μs |     204.1031 μs |   1,580.4000 μs |       13256 B |
| NamePaginationMatrix                    |   1,660.0000 μs |     504.5102 μs |      78.0735 μs |   1,675.0000 μs |       13264 B |
| SelectNamePaginationMatrix              |   2,188.4000 μs |   1,272.0673 μs |     330.3518 μs |   2,027.8000 μs |       13576 B |
| GroupByNameInitialMatrix                |   1,750.9500 μs |     509.5776 μs |      78.8577 μs |   1,765.5500 μs |       46408 B |
| SelectGroupByNameInitialMatrix          |   1,281.0250 μs |     742.6878 μs |     114.9318 μs |   1,323.6000 μs |       46536 B |
| GroupByNameHavingMatrix                 |   1,266.8600 μs |   1,347.8423 μs |     350.0304 μs |   1,270.1000 μs |       12304 B |
| SelectGroupByNameHaving                 |   1,408.3300 μs |     665.2194 μs |     172.7554 μs |   1,437.5500 μs |       12616 B |
| SelectGroupByNameHavingMatrix           |   1,434.6000 μs |     628.6895 μs |      97.2904 μs |   1,477.9500 μs |       12616 B |
| GroupByOrdinalMatrix                    |   1,354.9000 μs |     763.1871 μs |     118.1041 μs |   1,348.8500 μs |       16488 B |
| SelectGroupByOrdinal                    |   1,396.8250 μs |     925.7585 μs |     143.2621 μs |   1,462.3000 μs |       16800 B |
| SelectGroupByOrdinalMatrix              |   1,194.9900 μs |     487.7273 μs |     126.6612 μs |   1,133.7500 μs |       16800 B |
| DistinctOrderByOrdinalMatrix            |   1,357.4400 μs |     422.9110 μs |     109.8287 μs |   1,365.9000 μs |       16576 B |
| SelectDistinctOrderByOrdinal            |   1,553.0000 μs |   1,534.8356 μs |     398.5919 μs |   1,498.4000 μs |       16704 B |
| SelectDistinctOrderByOrdinalMatrix      |   1,288.1800 μs |     939.3070 μs |     243.9350 μs |   1,214.8000 μs |       16520 B |
| DistinctLikeOrderByOrdinalMatrix        |   1,380.8400 μs |     524.3232 μs |     136.1651 μs |   1,300.1000 μs |       13304 B |
| SelectDistinctLikeOrderByOrdinal        |   1,259.0000 μs |     659.6289 μs |     171.3035 μs |   1,183.8000 μs |       13488 B |
| SelectDistinctLikeOrderByOrdinalMatrix  |   1,644.8400 μs |   1,680.7159 μs |     436.4766 μs |   1,581.5000 μs |       13488 B |
| JoinTypedExpressionMatrix               |   2,094.1000 μs |   1,111.4192 μs |     288.6320 μs |   1,930.6000 μs |       42992 B |
| JoinNullAggregateMatrix                 |   1,712.1500 μs |     972.1022 μs |     150.4339 μs |   1,656.3000 μs |       47384 B |
| JoinCastNullMatrix                      |   1,560.3000 μs |     425.3059 μs |      65.8166 μs |   1,529.5000 μs |       52776 B |
| JoinCastTextComparisonMatrix            |   1,822.8000 μs |     733.6776 μs |     113.5374 μs |   1,831.7000 μs |       53472 B |
| JoinHavingCastMatrix                    |   1,910.4200 μs |     532.6816 μs |     138.3357 μs |   1,938.4000 μs |       19848 B |
| JoinLengthNumericMatrix                 |   1,904.5100 μs |     555.6916 μs |     144.3113 μs |   1,882.3500 μs |       60080 B |
| JoinTextCaseLengthMatrix                |   1,442.4750 μs |     266.9786 μs |      41.3152 μs |   1,447.5500 μs |       63704 B |
| JoinDistinctCaseMatrix                  |   1,763.9200 μs |     989.9625 μs |     257.0901 μs |   1,801.4000 μs |       29216 B |
| JoinDistinctHavingMatrix                |   1,986.6800 μs |     700.6816 μs |     181.9648 μs |   1,972.0000 μs |       21176 B |
| SelectJoinTypedExpressionMatrix         |   4,402.4000 μs |   6,461.2908 μs |   1,677.9767 μs |   4,576.5000 μs |       42864 B |
| SelectJoinNullAggregateMatrix           |   2,225.9500 μs |     680.7876 μs |     105.3526 μs |   2,223.7500 μs |       47384 B |
| SelectJoinCastNullMatrix                |   2,010.5300 μs |   1,788.0612 μs |     464.3538 μs |   1,798.7500 μs |       52960 B |
| SelectJoinCastTextComparisonMatrix      |   2,122.9400 μs |   1,584.6879 μs |     411.5384 μs |   2,166.7000 μs |       53472 B |
| SelectJoinHavingCastMatrix              |   1,962.3200 μs |   1,216.9450 μs |     316.0367 μs |   1,931.9000 μs |       19976 B |
| SelectJoinLengthNumericMatrix           |   2,307.7100 μs |   1,315.8097 μs |     341.7116 μs |   2,151.1500 μs |       60392 B |
| SelectJoinTextCaseLengthMatrix          |   1,827.3800 μs |     795.7336 μs |     206.6495 μs |   1,781.9000 μs |       63704 B |
| SelectJoinDistinctCaseMatrix            |   1,429.0400 μs |     628.7714 μs |     163.2899 μs |   1,490.0000 μs |       29216 B |
| SelectJoinDistinctHavingMatrix          |   1,678.7700 μs |   1,044.2664 μs |     271.1927 μs |   1,716.7500 μs |       21048 B |
| SelectJoinTemporalMatrix                |   2,301.3500 μs |   1,307.9405 μs |     202.4052 μs |   2,351.6000 μs |       33232 B |
| SelectJoinWindowMatrix                  |   1,753.8800 μs |   1,060.2110 μs |     275.3334 μs |   1,707.5000 μs |       25304 B |
| SelectJoinWindowTemporalMatrix          |   1,955.7200 μs |     469.4088 μs |     121.9040 μs |   1,986.5000 μs |       36600 B |
| SelectJoinWindowAggregateTemporalMatrix |   1,634.6750 μs |     382.8165 μs |      59.2413 μs |   1,615.1000 μs |       44568 B |
| StringSplitProjection                   |       2.7700 μs |       6.7491 μs |       1.7527 μs |       1.5500 μs |             - |
| SelectStringSplitFunction               |       2.5250 μs |       4.2986 μs |       0.6652 μs |       2.2500 μs |             - |
| ForJsonPathProjection                   |       1.9200 μs |       5.6422 μs |       1.4653 μs |       1.1000 μs |             - |
| SelectForJsonPath                       |       0.8500 μs |       3.2738 μs |       0.5066 μs |       0.6500 μs |             - |
| JoinWindowTemporalMatrix                |   1,748.9400 μs |   2,031.8558 μs |     527.6665 μs |   1,564.9000 μs |       36728 B |
| JoinTemporalMatrix                      |   1,328.4000 μs |     733.8136 μs |     113.5585 μs |   1,364.2500 μs |       33232 B |
| JoinWindowMatrix                        |   1,554.4000 μs |     729.7626 μs |     189.5170 μs |   1,468.5000 μs |       25304 B |
| JoinWindowAggregateTemporalMatrix       |   1,821.9800 μs |     882.8405 μs |     229.2709 μs |   1,680.6000 μs |       44568 B |
| ApplyTemporalComposite                  |   3,676.6000 μs |   1,191.8363 μs |     309.5161 μs |   3,558.4000 μs |       39640 B |
| SelectApplyTemporalComposite            |   3,845.2400 μs |     964.4962 μs |     250.4766 μs |   3,684.9000 μs |       39952 B |
| ApplyWindowTemporalComposite            |   5,455.1500 μs |   2,449.9272 μs |     379.1289 μs |   5,544.8000 μs |       68336 B |
| SelectApplyWindowTemporalComposite      |   6,716.7600 μs |   2,485.5125 μs |     645.4797 μs |   6,794.0000 μs |       67896 B |
| PartitionPruningSelect                  |   1,311.2800 μs |     968.2284 μs |     251.4459 μs |   1,239.4000 μs |        3384 B |
| SelectPartitionPruning                  |   1,042.5200 μs |     683.6577 μs |     177.5437 μs |   1,008.8000 μs |        3384 B |
| WindowLead                              |   1,504.9800 μs |     705.9362 μs |     183.3294 μs |   1,394.0000 μs |        2904 B |
| WindowRankDenseRank                     |   1,503.8250 μs |     282.8415 μs |      43.7700 μs |   1,499.3500 μs |       31800 B |
| WindowFirstLastValue                    |   1,494.6600 μs |   1,113.9452 μs |     289.2880 μs |   1,612.8000 μs |       36344 B |
| WindowNtile                             |   1,139.4900 μs |     598.6877 μs |     155.4773 μs |   1,175.8500 μs |       21808 B |
| WindowPercentRankCumeDist               |   1,229.6000 μs |     737.0534 μs |     191.4104 μs |   1,122.8000 μs |       28304 B |
| WindowNthValue                          |   1,614.1600 μs |     860.3383 μs |     223.4271 μs |   1,536.4000 μs |       26400 B |
| SelectWindowRankDenseRank               |   1,289.3900 μs |     885.7895 μs |     230.0367 μs |   1,282.2500 μs |       31928 B |
| SelectWindowFirstLastValue              |   1,286.8400 μs |     737.0428 μs |     191.4077 μs |   1,319.5000 μs |       36344 B |
| SelectWindowNtile                       |   1,508.2800 μs |     477.2729 μs |     123.9463 μs |   1,496.8000 μs |       21808 B |
| SelectWindowPercentRankCumeDist         |   1,199.5200 μs |   1,023.8412 μs |     265.8883 μs |   1,210.8000 μs |       28304 B |
| SelectWindowNthValue                    |   1,009.7500 μs |     300.0138 μs |      46.4275 μs |   1,019.2500 μs |       26528 B |
| InsertBatch10                           |  49,550.5000 μs |  12,656.1744 μs |   3,286.7683 μs |  47,655.7000 μs |       26600 B |
| BatchInsert10                           |  17,013.8250 μs |   2,735.3064 μs |     423.2917 μs |  16,963.9000 μs |       14256 B |
| BatchInsert100                          |  18,397.4000 μs |   6,365.7939 μs |     985.1137 μs |  18,876.6000 μs |       47024 B |
| BatchMixedReadWrite                     |  19,803.0200 μs |   5,412.1130 μs |   1,405.5086 μs |  20,289.9000 μs |       13304 B |
| BatchScalar                             |  18,441.2400 μs |   3,643.0228 μs |     946.0815 μs |  18,631.4000 μs |       14000 B |
| BatchNonQuery                           |  18,158.0000 μs |   2,462.9708 μs |     639.6257 μs |  18,180.5000 μs |       15024 B |
| BatchReaderMultiResult                  |  17,743.4250 μs |   4,480.9755 μs |     693.4359 μs |  17,654.0000 μs |       13688 B |
| BatchTransactionControl                 |  17,336.8750 μs |   4,768.1455 μs |     737.8758 μs |  17,339.1000 μs |       10720 B |
| ParseMultiStatementBatch                |      15.3250 μs |       6.2735 μs |       0.9708 μs |      15.3500 μs |        2488 B |
| RowCountInBatch                         |  21,271.0200 μs |   6,887.2969 μs |   1,788.6091 μs |  20,863.7000 μs |       12208 B |
| BatchRowCountInBatch                    |  18,538.8750 μs |   5,765.9064 μs |     892.2804 μs |  18,649.4000 μs |       12208 B |
| RowCountAfterInsert                     |  15,350.8500 μs |   5,191.5139 μs |     803.3925 μs |  15,161.1500 μs |        9216 B |
| RowCountAfterUpdate                     |  22,738.3800 μs |   5,401.8509 μs |   1,402.8435 μs |  22,533.4000 μs |       12248 B |
| RowCountAfterSelect                     |   1,171.6600 μs |     814.2047 μs |     211.4464 μs |   1,104.0000 μs |        2792 B |
| ConnectionOpen                          |  12,146.3400 μs |   1,463.9742 μs |     380.1895 μs |  12,088.3000 μs |      103944 B |
| CreateSchema                            |  14,148.7600 μs |   3,249.9985 μs |     844.0143 μs |  14,558.4000 μs |        5072 B |
| CreateTable                             |  13,464.1800 μs |   4,826.7396 μs |   1,253.4890 μs |  13,242.9000 μs |        5072 B |
| InsertSingle                            |  17,450.6900 μs |   3,255.4738 μs |     845.4362 μs |  17,422.1500 μs |       11192 B |
| InsertCustomStartId                     |  26,360.3400 μs |  10,211.8885 μs |   2,651.9950 μs |  25,357.6000 μs |       15440 B |
| InsertDefaultColumns                    |  18,486.6250 μs |   4,074.5799 μs |     630.5458 μs |  18,493.4500 μs |       25496 B |
| InsertNullableColumns                   |  15,055.2500 μs |   3,854.7459 μs |     596.5262 μs |  15,171.2500 μs |       23288 B |
| InsertNotNullWithoutDefault             |  12,278.4600 μs |   4,298.6269 μs |   1,116.3398 μs |  12,183.1000 μs |       29712 B |
| CheckConstraintsValidInsert             |  16,513.3250 μs |   7,833.3001 μs |   1,212.2119 μs |  17,067.2500 μs |       23456 B |
| CheckConstraintsInvalidInsert           |  13,396.4500 μs |   3,897.5425 μs |     603.1490 μs |  13,465.5000 μs |       38608 B |
| CheckConstraintsInvalidUpdate           |  19,066.8300 μs |   2,848.6505 μs |     739.7855 μs |  18,897.8500 μs |       44136 B |
| InsertBatch100                          | 323,320.0000 μs |  92,474.6338 μs |  14,310.5519 μs | 329,027.0000 μs |      140216 B |
| InsertBatch100Parallel                  | 615,248.8400 μs | 629,960.1433 μs | 163,598.6490 μs | 613,689.4000 μs |    11159576 B |
| SelectByPk                              |   1,490.4800 μs |     553.2058 μs |     143.6658 μs |   1,429.9000 μs |        2448 B |
| SelectJoin                              |   1,438.6000 μs |     911.5981 μs |     236.7391 μs |   1,456.1000 μs |        2488 B |
| SelectJoinCount                         |   1,231.6250 μs |     524.5234 μs |      81.1706 μs |   1,223.6500 μs |        2488 B |
| AllRowsCount                            |   7,569.5000 μs |   1,855.4559 μs |     481.8560 μs |   7,739.0000 μs |        6128 B |
| SelectAllRowsCount                      |   7,529.9200 μs |   3,055.7735 μs |     793.5747 μs |   7,393.9000 μs |        6128 B |
| AllRowsSnapshot                         |   8,446.1200 μs |   1,374.4301 μs |     356.9351 μs |   8,422.1000 μs |        5976 B |
| SelectAllRowsSnapshot                   |   7,995.5750 μs |     790.2088 μs |     122.2857 μs |   7,996.7000 μs |        5848 B |
| UpdateByPk                              |  21,726.5600 μs |   3,359.6495 μs |     872.4903 μs |  21,926.0000 μs |       14024 B |
| UpdateDeleteRoundTrip                   |  26,174.3000 μs |   7,508.5324 μs |   1,949.9420 μs |  25,468.6000 μs |       16920 B |
| ParameterUpdateDeleteRoundTrip          |  27,309.1200 μs |  14,964.6014 μs |   3,886.2595 μs |  29,070.0000 μs |       16920 B |
| DeleteByPk                              |  22,433.1400 μs |  11,796.5424 μs |   3,063.5246 μs |  23,052.5000 μs |       14304 B |
| ParameterProjection                     |  14,809.9000 μs |   3,397.0776 μs |     882.2103 μs |  14,853.7000 μs |       29856 B |
| ParameterInsertSingle                   |  17,668.9750 μs |   2,391.1525 μs |     370.0335 μs |  17,772.3500 μs |       20184 B |
| ParameterInsertRoundTrip                |  22,226.5000 μs |   4,697.2112 μs |   1,219.8508 μs |  21,694.6000 μs |       81304 B |
| ParameterInsertNullRoundTrip            |  16,907.9250 μs |   1,932.3960 μs |     299.0404 μs |  17,029.5500 μs |       38872 B |
| ParameterSelectByNameMatrix             |   1,082.4750 μs |     437.5100 μs |      67.7052 μs |   1,076.7500 μs |        8152 B |
| ParameterSelectByIdMatrix               |   1,114.7200 μs |     626.9844 μs |     162.8259 μs |   1,146.1000 μs |        8224 B |
| ParameterRoundTripMatrix                |  19,850.0200 μs |   5,801.3529 μs |   1,506.5929 μs |  20,278.6000 μs |       39848 B |
| ParameterTypeMatrix                     |  13,706.9000 μs |   1,619.1784 μs |     250.5696 μs |  13,635.0000 μs |       59384 B |
| ParameterDateCurrencyMatrix             |  12,891.7400 μs |   2,228.7672 μs |     578.8038 μs |  12,747.9000 μs |       24096 B |
| SelectParameterByName                   |   1,170.9500 μs |     607.5059 μs |      94.0122 μs |   1,158.7000 μs |        8024 B |
| SelectParameterById                     |   1,523.6200 μs |     780.3318 μs |     202.6497 μs |   1,571.4000 μs |        8224 B |
| SelectParameterRoundTripMatrix          |  17,958.4200 μs |   5,385.6467 μs |   1,398.6354 μs |  18,035.8000 μs |       39848 B |
| SelectParameterTypeMatrix               |  14,570.5500 μs |   2,343.0654 μs |     362.5920 μs |  14,660.2500 μs |       59384 B |
| SelectParameterDateCurrencyMatrix       |  13,830.4500 μs |   3,529.8442 μs |     546.2473 μs |  13,777.8000 μs |       24096 B |
| TypedFieldStorageMatrix                 |  32,354.7800 μs |   5,246.3154 μs |   1,362.4515 μs |  31,975.6000 μs |      213848 B |
| TypedFieldFunctionMatrix                |  24,377.8750 μs |   5,558.9528 μs |     860.2541 μs |  24,638.2500 μs |       82880 B |
| TypedFieldCalculationMatrix             |  28,864.7400 μs |   5,270.3261 μs |   1,368.6870 μs |  29,012.8000 μs |       74440 B |
| TypedFieldAndFunctionBlend              |  39,262.3600 μs |  13,092.6813 μs |   3,400.1278 μs |  40,222.8000 μs |       32104 B |
| TypedFieldCompoundPredicateMatrix       |  28,344.2000 μs |   4,732.7622 μs |     732.4002 μs |  28,403.0500 μs |       14976 B |
| TypedFieldCastCalculationMatrix         |  25,311.9600 μs |   8,458.8827 μs |   2,196.7450 μs |  24,751.3000 μs |       81768 B |
| CastCalculationMatrix                   |  27,292.5600 μs |   1,813.1631 μs |     470.8727 μs |  27,361.9000 μs |       81768 B |
| TypedFieldNullComparisonMatrix          |  26,512.5500 μs |   1,794.6687 μs |     277.7270 μs |  26,461.3500 μs |       66352 B |
| NullComparisonMatrix                    |  24,227.2700 μs |   7,562.3281 μs |   1,963.9126 μs |  25,306.7500 μs |       66040 B |
| TypedFieldTextLengthMatrix              |  23,017.9800 μs |  12,797.6779 μs |   3,323.5163 μs |  23,231.4000 μs |       70848 B |
| TextLengthMatrix                        |  23,970.1800 μs |   6,701.5019 μs |   1,740.3588 μs |  24,450.3000 μs |       70536 B |
| TypedFieldTextCaseMatrix                |  25,518.7200 μs |  10,688.5423 μs |   2,775.7805 μs |  25,215.5000 μs |       88080 B |
| TextCaseMatrix                          |  28,058.8000 μs |   6,288.1846 μs |   1,633.0216 μs |  28,290.5000 μs |       88080 B |
| TypedFieldPredicateMatrix               |  27,484.7250 μs |  11,774.6689 μs |   1,822.1430 μs |  27,983.2500 μs |       55864 B |
| StoredProcedureCall                     |       3.5000 μs |       7.9009 μs |       2.0518 μs |       4.0000 μs |             - |
| SequenceNextValue                       |  13,552.0250 μs |   1,861.0414 μs |     287.9982 μs |  13,608.3500 μs |        9064 B |
| SequenceNextValues                      |  13,396.8800 μs |   5,591.2928 μs |   1,452.0410 μs |  12,739.3000 μs |        9064 B |
| SequenceCurrentValue                    |  14,935.0900 μs |   3,493.6535 μs |     907.2907 μs |  15,006.6500 μs |       11952 B |
| SequenceInsertRoundTrip                 |  32,461.1000 μs |   4,390.0252 μs |   1,140.0756 μs |  32,435.0000 μs |       22552 B |
| SequenceInsertExpression                |  27,255.9800 μs |   4,761.2571 μs |   1,236.4834 μs |  27,208.4000 μs |       19848 B |
| SequenceSelectProjection                |  12,758.0400 μs |   4,067.4947 μs |   1,056.3155 μs |  12,224.6000 μs |        7824 B |
| SequenceExpressionFilter                |  27,823.6000 μs |   4,362.2583 μs |     675.0643 μs |  27,813.5000 μs |       16600 B |
| SequenceCaseWhereMatrix                 |  14,965.2000 μs |   3,218.9035 μs |     498.1289 μs |  15,088.8500 μs |       12000 B |
| SequenceTemporalMatrix                  |  18,735.5000 μs |  14,094.4095 μs |   3,660.2734 μs |  17,061.1000 μs |       12088 B |
| SequenceJoinAggregate                   |  84,492.2600 μs |  19,203.3824 μs |   4,987.0574 μs |  82,792.7000 μs |      154448 B |
| ExecutionPlan                           |   1,112.1500 μs |     589.5749 μs |      91.2374 μs |   1,114.7500 μs |        1960 B |
| ExecutionPlanSelect                     |   1,355.6400 μs |   1,060.2153 μs |     275.3345 μs |   1,278.8000 μs |        1960 B |
| ExecutionPlanJoin                       |   1,508.3800 μs |   1,017.7998 μs |     264.3194 μs |   1,414.1000 μs |        2480 B |
| ExecutionPlanDml                        |   4,763.7000 μs |     737.8599 μs |     191.6199 μs |   4,763.3000 μs |        1872 B |
| DebugTraceSelect                        |   1,304.2200 μs |   1,008.1805 μs |     261.8213 μs |   1,144.6000 μs |        2240 B |
| DebugTraceBatch                         |  19,461.1500 μs |   9,859.4638 μs |   2,560.4714 μs |  18,950.7500 μs |        6360 B |
| DebugTraceJson                          |      36.7400 μs |     105.3634 μs |      27.3625 μs |      24.8000 μs |         992 B |
| LastExecutionPlansHistory               |   1,818.6200 μs |     846.5342 μs |     219.8423 μs |   1,755.7000 μs |        3424 B |
| ParseStringAggregateWithinGroup         |       4.8000 μs |      12.2011 μs |       3.1686 μs |       2.7000 μs |        1144 B |
| Upsert                                  |  25,797.0800 μs |   5,856.9955 μs |   1,521.0431 μs |  25,301.3000 μs |       14136 B |
| MergeInsertThenUpdate                   |  22,614.8400 μs |   2,202.9684 μs |     572.1039 μs |  22,586.6000 μs |       18168 B |
| UpsertInsertThenUpdate                  |  23,206.7750 μs |   4,172.2413 μs |     645.6590 μs |  23,223.5500 μs |       16752 B |
| StringAggregate                         |   1,246.6250 μs |     705.2014 μs |     109.1307 μs |   1,204.9000 μs |        1976 B |
| DateScalar                              |   2,172.8000 μs |   1,327.5752 μs |     344.7671 μs |   2,076.8000 μs |        1712 B |
| ScalarTemporalMatrix                    |   5,216.4300 μs |   1,607.9339 μs |     417.5753 μs |   5,114.6500 μs |       10616 B |
| MathFunctions                           |   7,889.3000 μs |   3,307.1039 μs |     858.8444 μs |   7,764.5000 μs |       18536 B |
| MathLogBaseFunction                     |     995.8000 μs |     549.8575 μs |      85.0910 μs |     989.4500 μs |        1936 B |
| MathLog2Function                        |       6.4600 μs |       4.2931 μs |       1.1149 μs |       6.7000 μs |             - |
| MathPiFunction                          |     963.3750 μs |     742.6698 μs |     114.9290 μs |     946.2500 μs |        2048 B |
| MathRandFunction                        |       0.6750 μs |       0.9693 μs |       0.1500 μs |       0.6000 μs |             - |
| MathRemainderFunction                   |       4.1200 μs |       5.5628 μs |       1.4446 μs |       4.0000 μs |             - |
| MathTruncFunction                       |       1.8000 μs |       6.4606 μs |       1.6778 μs |       0.9000 μs |             - |
| MathCotFunction                         |   1,438.9000 μs |   1,922.2889 μs |     499.2123 μs |   1,144.7000 μs |        2088 B |
| MySqlUtilityMathFunctions               |       4.4500 μs |       9.1615 μs |       1.4177 μs |       5.0000 μs |             - |
| GreatestLeastModFunctions               |   3,841.5500 μs |   1,840.1544 μs |     284.7659 μs |   3,845.1000 μs |        4744 B |
| Db2AliasMathFunctions                   |       2.1800 μs |       8.8372 μs |       2.2950 μs |       1.1000 μs |             - |
| FirebirdAliasMathFunctions              |       2.5800 μs |       8.5818 μs |       2.2287 μs |       1.7000 μs |             - |
| MathTranscendentalFunctions             |   7,032.4750 μs |     930.2925 μs |     143.9638 μs |   7,045.5000 μs |       12144 B |
| SqlServerMetadataFunctions              |     217.4600 μs |     136.6807 μs |      35.4955 μs |     209.3000 μs |       24736 B |
| ScopeIdentity                           |     296.1100 μs |     191.0582 μs |      49.6172 μs |     306.2500 μs |       24320 B |
| SqlServerSystemFunctions                |     256.1300 μs |     343.2783 μs |      89.1483 μs |     235.0500 μs |       24648 B |
| SqlServerSpecialFunctions               |     216.3700 μs |     129.4937 μs |      33.6291 μs |     216.4500 μs |       24392 B |
| SqlServerContextFunctions               |     215.7750 μs |     224.9926 μs |      34.8178 μs |     224.6000 μs |       24424 B |
| SqlServerTransactionStateFunctions      |     162.8200 μs |     144.6275 μs |      37.5593 μs |     174.1000 μs |       24464 B |
| SqlServerSessionFunctions               |     159.2200 μs |     155.0152 μs |      40.2569 μs |     136.4000 μs |       24584 B |
| StringBasicFunctions                    |     227.5600 μs |      76.8542 μs |      19.9588 μs |     231.2000 μs |       24352 B |
| StringUtilityFunctions                  |     212.7600 μs |     196.8164 μs |      51.1126 μs |     233.7000 μs |       24432 B |
| StringMetadataFunctions                 |     135.6000 μs |      86.2694 μs |      13.3503 μs |     132.9500 μs |       24400 B |
| StringEscape                            |       3.7900 μs |       6.1466 μs |       1.5962 μs |       4.1500 μs |             - |
| Translate                               |       2.4750 μs |      10.7662 μs |       1.6661 μs |       2.7000 μs |             - |
| FormatMessage                           |       2.7700 μs |       6.3705 μs |       1.6544 μs |       3.4500 μs |             - |
| IsJson                                  |       4.5200 μs |       2.8738 μs |       0.7463 μs |       4.2000 μs |             - |
| Format                                  |       3.1000 μs |       6.0701 μs |       1.5764 μs |       4.1000 μs |             - |
| ParseFamily                             |     154.5600 μs |     145.4569 μs |      37.7747 μs |     164.4000 μs |       24296 B |
| Soundex                                 |     172.0200 μs |     218.8532 μs |      56.8355 μs |     176.2000 μs |       24272 B |
| Compression                             |     208.1400 μs |     246.4269 μs |      63.9963 μs |     196.1000 μs |       24312 B |
| ApproxCountDistinct                     |     162.0000 μs |     126.3457 μs |      32.8116 μs |     166.9000 μs |       24472 B |
| PercentileAggregateFunctions            |       2.6800 μs |       8.1657 μs |       2.1206 μs |       1.9000 μs |             - |
| SqlServerAggregateFunctions             |     138.9000 μs |     116.5847 μs |      18.0416 μs |     142.1500 μs |       24600 B |
| StringAggregateOrdered                  |   1,036.5900 μs |     649.8322 μs |     168.7594 μs |     933.3500 μs |        2320 B |
| StringAggregateDistinct                 |   1,437.2000 μs |   1,137.0212 μs |     295.2808 μs |   1,412.0000 μs |        2376 B |
| StringAggregateCustomSeparator          |   1,339.2500 μs |   1,133.3163 μs |     175.3820 μs |   1,292.0500 μs |        2136 B |
| StringAggregateLargeGroup               |   1,606.2800 μs |   1,014.7841 μs |     263.5362 μs |   1,558.2000 μs |        2376 B |
| StringAggregateSummaryMatrix            |   3,921.8800 μs |   1,612.8263 μs |     418.8459 μs |   3,706.1000 μs |        7096 B |
| StringAggregateGroupCaseMatrix          |   1,222.5200 μs |     328.9389 μs |      85.4244 μs |   1,204.6000 μs |       25192 B |
| StringAggregationSummaryMatrix          |   4,429.3600 μs |   1,384.3990 μs |     359.5240 μs |   4,274.5000 μs |        7280 B |
| StringAggregationGroupCaseMatrix        |   1,690.2800 μs |     414.3184 μs |     107.5972 μs |   1,718.1000 μs |       24880 B |
| StringAggregationVariants               |   5,168.5000 μs |   1,511.1271 μs |     233.8486 μs |   5,185.7500 μs |       10616 B |
| SequenceNextValue                       |  14,024.4000 μs |   4,651.6070 μs |     719.8413 μs |  14,287.9000 μs |        9376 B |
| ParseJsonExtract                        |      13.9400 μs |       6.2364 μs |       1.6196 μs |      14.1000 μs |         800 B |
| JsonInsertCast                          |   1,200.1000 μs |     973.3467 μs |     252.7750 μs |   1,087.4000 μs |        2160 B |
| JsonInsertCastReturnsNull               |   1,210.4750 μs |     905.8098 μs |     140.1751 μs |   1,212.3000 μs |        1848 B |
| JsonScalarRead                          |   1,151.0250 μs |   1,070.7411 μs |     165.6984 μs |   1,158.2500 μs |        2168 B |
| JsonPathRead                            |   1,535.9000 μs |   1,489.3168 μs |     386.7708 μs |   1,471.0000 μs |        1896 B |
| JsonMissingPathRead                     |   1,354.2250 μs |   1,512.6761 μs |     234.0883 μs |   1,377.9500 μs |        2144 B |
| JsonMissingPathReturnsNull              |   1,051.4000 μs |     457.1981 μs |      70.7519 μs |   1,049.7500 μs |        2144 B |
| JsonQueryRootFragment                   |       4.0400 μs |       6.5325 μs |       1.6965 μs |       5.0000 μs |             - |
| JsonModifyReplace                       |       2.7900 μs |      10.4770 μs |       2.7208 μs |       1.7500 μs |             - |
| JsonTypedFieldMatrix                    |  27,076.2300 μs |   2,968.8139 μs |     770.9915 μs |  27,411.0500 μs |       84064 B |
| JsonEachFromArray                       |   1,176.1800 μs |   1,057.1633 μs |     274.5420 μs |   1,027.1000 μs |        2408 B |
| JsonEachFromObject                      |   1,189.6250 μs |   1,179.0303 μs |     182.4562 μs |   1,168.4500 μs |        2616 B |
| JsonTreeStructure                       |       3.8600 μs |       5.7218 μs |       1.4859 μs |       3.8000 μs |             - |
| OpenJsonArray                           |       2.8800 μs |       9.3746 μs |       2.4345 μs |       1.5000 μs |             - |
| CreateTableWithFK                       |  25,738.9000 μs |   6,353.6308 μs |     983.2314 μs |  25,903.5500 μs |       14584 B |
| CreateTableWithFKInsert                 |  29,735.7400 μs |   6,439.4853 μs |   1,672.3139 μs |  28,995.0000 μs |       14696 B |
| InsertInTableWithFK                     |  33,674.2200 μs |  14,156.1886 μs |   3,676.3172 μs |  34,400.1000 μs |       14568 B |
| DropTable                               |  10,895.2250 μs |   3,962.1304 μs |     613.1441 μs |  11,176.7000 μs |        4968 B |
| TempTableCreateAndUse                   |  11,389.6400 μs |   2,674.0175 μs |     694.4339 μs |  11,167.9000 μs |        6752 B |
| TempTableCrossConnectionIsolation       |  20,085.6200 μs |   3,151.0838 μs |     818.3265 μs |  20,243.3000 μs |      129728 B |
| ResetVolatileData                       |  26,682.5000 μs |   2,388.5930 μs |     369.6374 μs |  26,664.5500 μs |      208960 B |
| ResetAllVolatileData                    |  24,475.0250 μs |   5,258.6296 μs |     813.7787 μs |  24,457.6000 μs |      208960 B |
| ConnectionReopenAfterClose              |  27,255.9800 μs |  19,694.9542 μs |   5,114.7171 μs |  26,270.3000 μs |      207768 B |
| FluentSchemaBuild                       |       3.1600 μs |       9.5516 μs |       2.4805 μs |       1.6000 μs |         216 B |
| FluentSeed100                           |      18.1000 μs |      37.0223 μs |       9.6146 μs |      13.8000 μs |        8040 B |
| FluentSeed1000                          |      45.6250 μs |       5.7888 μs |       0.8958 μs |      45.3000 μs |       80040 B |
| FluentScenarioCompose                   |       9.5400 μs |      17.7330 μs |       4.6052 μs |      11.8000 μs |        1320 B |
| SchemaSnapshotExport                    |      19.1800 μs |      31.5734 μs |       8.1995 μs |      20.6000 μs |         336 B |
| SchemaSnapshotToJson                    |      35.3000 μs |      55.8682 μs |      14.5088 μs |      36.9000 μs |         432 B |
| SchemaSnapshotLoadJson                  |      25.3400 μs |      26.5842 μs |       6.9038 μs |      23.3000 μs |         432 B |
| SchemaSnapshotApply                     |      19.2600 μs |      19.9280 μs |       5.1752 μs |      20.1000 μs |         336 B |
| SchemaSnapshotRoundTrip                 |      89.8800 μs |      19.8624 μs |       5.1582 μs |      87.5000 μs |        1192 B |
| SchemaSnapshotCompare                   |      59.1800 μs |     103.4675 μs |      26.8702 μs |      53.4000 μs |        4976 B |
| TemporalCurrentTimestamp                |   1,077.1000 μs |     505.9662 μs |      78.2988 μs |   1,086.6000 μs |        1712 B |
| TemporalDateAdd                         |   1,268.8250 μs |     720.9259 μs |     111.5641 μs |   1,274.0000 μs |        2008 B |
| TemporalNowWhere                        |   1,374.6800 μs |   1,047.7698 μs |     272.1025 μs |   1,410.3000 μs |        2280 B |
| TemporalNowOrderBy                      |   1,222.5000 μs |     533.0707 μs |     138.4368 μs |   1,152.7000 μs |        2280 B |
| TemporalFieldMatrix                     |  22,224.7000 μs |   2,073.1535 μs |     538.3914 μs |  22,212.5000 μs |       68192 B |
| TemporalComparisonMatrix                |  27,280.5200 μs |   9,094.2052 μs |   2,361.7362 μs |  28,011.1000 μs |       48456 B |
| TemporalArithmeticMatrix                |  23,173.3800 μs |   4,079.7807 μs |   1,059.5061 μs |  23,222.8000 μs |       56152 B |
| TemporalDateTrunc                       |       3.4300 μs |       7.0919 μs |       1.8417 μs |       3.8500 μs |             - |
| TemporalTimeZoneOffset                  |       2.4200 μs |       7.1699 μs |       1.8620 μs |       1.7000 μs |             - |
| TemporalFromParts                       |       4.4000 μs |       3.4998 μs |       0.5416 μs |       4.6000 μs |             - |
| TemporalEndOfMonth                      |       3.4600 μs |       6.5721 μs |       1.7068 μs |       4.0000 μs |             - |
| TemporalDateDiffBig                     |       3.5400 μs |       5.8941 μs |       1.5307 μs |       3.6000 μs |             - |
| SavepointCreate                         |   1,850.6600 μs |     677.0440 μs |     175.8262 μs |   1,934.1000 μs |         896 B |
| RollbackToSavepoint                     |  16,289.5900 μs |   3,341.5057 μs |     867.7784 μs |  16,438.0500 μs |       13816 B |
| ReleaseSavepoint                        |   2,642.8200 μs |     654.1524 μs |     169.8813 μs |   2,682.5000 μs |        1312 B |
| NestedSavepointFlow                     |  23,402.9600 μs |   5,270.2484 μs |   1,368.6668 μs |  23,924.9000 μs |       15432 B |
| TransactionCommit                       |  16,400.9000 μs |   2,192.7366 μs |     569.4467 μs |  16,119.6000 μs |       12200 B |
| TransactionRollback                     |  13,394.6800 μs |   3,321.3508 μs |     862.5443 μs |  13,411.8000 μs |       11944 B |
| TransactionalUpdateDeleteCommit         |  23,528.5000 μs |   6,475.3690 μs |   1,681.6328 μs |  22,582.6000 μs |       16976 B |
| ParameterTransactionCommit              |  18,936.1600 μs |   5,023.0237 μs |   1,304.4633 μs |  19,136.6000 μs |       80848 B |
| ParameterTransactionRollback            |  20,703.2600 μs |   4,526.1577 μs |   1,175.4288 μs |  21,364.1000 μs |       34280 B |
| TempTableRollback                       |   4,460.5250 μs |   1,783.8886 μs |     276.0587 μs |   4,444.7000 μs |        5120 B |
