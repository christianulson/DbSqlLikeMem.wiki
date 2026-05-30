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
| Method                                  | Mean [μs]          | Error [μs]        | StdDev [μs]       | Median [μs]        | Allocated [B] |
|---------------------------------------- |-------------------:|------------------:|------------------:|-------------------:|--------------:|
| CteSimple                               |      9,431.0250 μs |     1,425.2815 μs |       220.5639 μs |      9,433.4500 μs |       14672 B |
| SelectCteSimple                         |     13,768.3750 μs |     2,924.9098 μs |       452.6330 μs |     13,871.4500 μs |       14672 B |
| WindowRowNumber                         |      8,292.7200 μs |     1,568.5512 μs |       407.3478 μs |      8,499.8000 μs |       16680 B |
| WindowLag                               |     11,428.9500 μs |     6,681.3320 μs |     1,735.1207 μs |     11,065.4500 μs |       16336 B |
| SelectExistsPredicate                   |     18,025.3700 μs |     8,683.1681 μs |     2,254.9912 μs |     18,710.6500 μs |       16392 B |
| SelectNotExistsPredicate                |     11,700.8500 μs |     2,148.4187 μs |       332.4702 μs |     11,776.6000 μs |       15832 B |
| SelectLeftJoinAntiJoin                  |      9,010.5000 μs |     1,623.8985 μs |       421.7213 μs |      9,021.3000 μs |       15816 B |
| SelectCorrelatedCount                   |      9,430.9200 μs |     4,665.9433 μs |     1,211.7307 μs |      8,667.1000 μs |       17928 B |
| SelectScalarCaseMatrix                  |     33,681.1500 μs |    12,467.3880 μs |     1,929.3421 μs |     34,144.9000 μs |       45704 B |
| GroupByHaving                           |     16,061.2200 μs |     6,287.9679 μs |     1,632.9653 μs |     16,849.1000 μs |       15352 B |
| SelectGroupByHaving                     |     14,783.1700 μs |     1,222.3422 μs |       317.4384 μs |     14,680.2500 μs |       15352 B |
| UnionAllProjection                      |      7,587.7500 μs |     1,211.0851 μs |       314.5149 μs |      7,497.0500 μs |       15672 B |
| SelectUnionAllProjection                |      8,241.5400 μs |     1,302.1300 μs |       338.1590 μs |      8,146.3000 μs |       15672 B |
| UnionDistinctProjection                 |     10,661.6600 μs |     2,117.8249 μs |       549.9924 μs |     10,711.5000 μs |       16208 B |
| SelectUnionDistinctProjection           |     10,607.6900 μs |     1,746.3862 μs |       453.5310 μs |     10,411.6500 μs |       16208 B |
| DistinctProjection                      |     14,456.9500 μs |     7,021.5693 μs |     1,823.4793 μs |     13,358.1500 μs |       15056 B |
| SelectDistinctProjection                |     11,769.0600 μs |     2,535.1963 μs |       658.3824 μs |     12,064.1000 μs |       15056 B |
| MultiJoinAggregate                      |     14,085.5500 μs |     1,599.3502 μs |       415.3462 μs |     14,135.4500 μs |       19144 B |
| SelectMultiJoinAggregate                |     12,073.8800 μs |     5,099.3815 μs |     1,324.2932 μs |     12,272.6000 μs |       19144 B |
| SelectScalarSubquery                    |      8,885.3800 μs |     1,083.0613 μs |       281.2676 μs |      8,902.1000 μs |       16424 B |
| SelectInSubquery                        |     29,045.2200 μs |    15,137.6644 μs |     3,931.2034 μs |     30,536.6000 μs |       16224 B |
| SelectNotInSubquery                     |     11,970.0300 μs |     3,515.8799 μs |       913.0629 μs |     11,666.2500 μs |       15664 B |
| SelectBetweenLikeOrderByMatrix          |     10,609.4000 μs |     2,201.9130 μs |       571.8298 μs |     10,815.5000 μs |       23784 B |
| CrossApplyProjection                    |     41,003.0800 μs |    18,829.0110 μs |     4,889.8344 μs |     38,381.5000 μs |       18160 B |
| SelectCrossApplyProjection              |     38,875.6200 μs |    87,105.9060 μs |    22,621.1272 μs |     41,727.1000 μs |       18160 B |
| OuterApplyProjection                    |     13,107.7000 μs |     4,690.1488 μs |       725.8057 μs |     13,011.3000 μs |       18312 B |
| SelectOuterApplyProjection              |     15,364.6000 μs |     5,020.7887 μs |       776.9726 μs |     15,313.6000 μs |       18312 B |
| PagedNameProjection                     |     10,373.2700 μs |     1,401.8877 μs |       364.0658 μs |     10,228.0500 μs |       23816 B |
| SelectPagedNameProjection               |     24,698.9750 μs |    53,639.1152 μs |     8,300.7124 μs |     22,809.5000 μs |       23816 B |
| ParseSimpleSelect                       |         26.2200 μs |        66.3711 μs |        17.2364 μs |         22.9000 μs |         360 B |
| ParseComplexJoin                        |         17.8400 μs |        24.4972 μs |         6.3618 μs |         21.1000 μs |        2184 B |
| ParseInsertReturning                    |         15.3500 μs |        23.3498 μs |         3.6134 μs |         16.5500 μs |        1040 B |
| ParseOnConflictDoUpdate                 |         19.4200 μs |        21.5694 μs |         5.6015 μs |         18.1000 μs |        1616 B |
| ParseAutoDialectTopLimitFetch           |         13.9400 μs |        23.9803 μs |         6.2276 μs |         13.5000 μs |         648 B |
| PivotCount                              |     12,965.8250 μs |     4,980.4829 μs |       770.7352 μs |     12,819.1000 μs |       16184 B |
| SelectPivotCount                        |     15,879.1200 μs |     4,602.8806 μs |     1,195.3535 μs |     16,261.7000 μs |       16184 B |
| ReturningInsert                         |  1,034,910.7200 μs |   550,256.4445 μs |   142,899.8515 μs |    985,341.0000 μs |       59952 B |
| BatchReturningInsert                    |  1,143,383.9000 μs |    90,943.1449 μs |    14,073.5523 μs |  1,146,720.3500 μs |       60096 B |
| ReturningUpdate                         |  1,225,313.7500 μs |   765,704.5541 μs |   118,493.6271 μs |  1,184,533.1500 μs |       87248 B |
| MergeBasic                              |  1,038,461.9200 μs |   157,790.7143 μs |    40,977.7475 μs |  1,057,352.9000 μs |       88424 B |
| RelationalComposite                     |    182,876.2400 μs |   119,411.8784 μs |    31,010.8857 μs |    185,292.9000 μs |      326704 B |
| SelectRelationalComposite               |    196,503.7900 μs |   146,132.1455 μs |    37,950.0542 μs |    181,307.4500 μs |      326776 B |
| SelectApplyProjection                   |     42,236.6750 μs |    24,132.2800 μs |     3,734.4970 μs |     43,156.0500 μs |       35992 B |
| SelectWindowFunctions                   |     40,889.9200 μs |     6,568.0447 μs |     1,705.7004 μs |     41,624.8000 μs |       48824 B |
| SelectScalarSubqueryCaseMatrix          |     10,770.7000 μs |     1,476.4507 μs |       228.4824 μs |     10,774.2000 μs |       45704 B |
| SelectRangeAndPivot                     |    470,422.3800 μs |   301,463.9916 μs |    78,289.2415 μs |    436,608.0000 μs |      330064 B |
| InListPredicate                         |     13,653.9500 μs |     3,201.2355 μs |       831.3507 μs |     13,189.7500 μs |       16024 B |
| BetweenPredicate                        |     14,133.4750 μs |     2,258.5300 μs |       349.5100 μs |     14,272.5500 μs |       16576 B |
| LikePredicate                           |     21,523.5700 μs |     9,396.0640 μs |     2,440.1280 μs |     20,841.4500 μs |       15376 B |
| NotLikePredicate                        |     11,717.8500 μs |     4,852.4581 μs |       750.9233 μs |     11,766.6500 μs |       17160 B |
| NotEqualPredicate                       |     11,282.2400 μs |     2,113.7905 μs |       548.9447 μs |     11,302.7000 μs |       17136 B |
| EqualPredicate                          |     10,819.1700 μs |     3,315.8959 μs |       861.1276 μs |     10,344.6500 μs |       15368 B |
| GreaterThanPredicate                    |     26,650.6800 μs |    14,450.0250 μs |     3,752.6256 μs |     25,055.8000 μs |       15912 B |
| LessThanPredicate                       |     10,076.2200 μs |     2,474.2539 μs |       642.5559 μs |     10,010.6000 μs |       15912 B |
| GreaterThanOrEqualPredicate             |     11,844.0000 μs |     3,575.2837 μs |       928.4898 μs |     12,212.8000 μs |       16504 B |
| LessThanOrEqualPredicate                |     11,851.7900 μs |     2,500.1794 μs |       649.2887 μs |     11,767.2500 μs |       16504 B |
| NotInSubqueryNull                       |     17,989.0200 μs |     5,406.1435 μs |     1,403.9583 μs |     17,532.8000 μs |       15200 B |
| SelectInListPredicate                   |     13,991.5800 μs |     3,019.0943 μs |       784.0492 μs |     13,663.0000 μs |       16024 B |
| SelectBetweenPredicate                  |     12,785.4700 μs |     1,060.1669 μs |       275.3220 μs |     12,658.5500 μs |       16576 B |
| SelectLikePredicate                     |     15,716.0500 μs |     2,663.6481 μs |       412.2025 μs |     15,848.1500 μs |       15376 B |
| SelectNotLikePredicate                  |     10,425.6200 μs |     2,495.5473 μs |       648.0857 μs |     10,113.5000 μs |       17160 B |
| SelectNotEqualPredicate                 |      9,956.4700 μs |     2,251.4309 μs |       584.6895 μs |     10,023.0500 μs |       17136 B |
| SelectEqualPredicate                    |     10,703.7750 μs |     1,585.0941 μs |       245.2951 μs |     10,696.9500 μs |       15368 B |
| SelectGreaterThanPredicate              |     10,877.2600 μs |     2,595.0662 μs |       673.9305 μs |     10,848.1000 μs |       15912 B |
| SelectLessThanPredicate                 |     12,563.2600 μs |     3,396.2238 μs |       881.9886 μs |     12,017.8000 μs |       15912 B |
| SelectGreaterThanOrEqualPredicate       |     11,226.1600 μs |     1,905.2398 μs |       494.7847 μs |     11,220.8000 μs |       16504 B |
| SelectLessThanOrEqualPredicate          |     21,287.5200 μs |    25,732.4446 μs |     6,682.6341 μs |     23,876.1000 μs |       16504 B |
| SelectNotInSubqueryNull                 |     10,071.9000 μs |     2,554.0223 μs |       395.2378 μs |     10,208.0500 μs |       15200 B |
| SelectBetweenLikeOrderBy                |     10,344.2700 μs |     2,077.6153 μs |       539.5501 μs |     10,395.3500 μs |       23784 B |
| CteMaterializedHint                     |          6.8400 μs |        10.1170 μs |         2.6274 μs |          7.8000 μs |             - |
| SelectCteMaterializedHint               |          9.2400 μs |        11.5635 μs |         3.0030 μs |         10.3000 μs |             - |
| DistinctOnProjection                    |          6.5600 μs |         9.0821 μs |         2.3586 μs |          7.6000 μs |             - |
| SelectDistinctOnProjection              |          6.8800 μs |        15.0086 μs |         3.8977 μs |          6.3000 μs |             - |
| OrderByNameMatrix                       |     11,676.3800 μs |     2,490.5026 μs |       646.7756 μs |     11,413.3000 μs |       27248 B |
| SelectOrderByName                       |     15,369.2600 μs |     7,095.1279 μs |     1,842.5822 μs |     14,737.5000 μs |       27248 B |
| SelectOrderByNameMatrix                 |     21,201.3800 μs |     6,294.0544 μs |     1,634.5459 μs |     20,440.6000 μs |       27320 B |
| OrderByOrdinalMatrix                    |     18,232.3700 μs |     2,915.7431 μs |       757.2092 μs |     18,580.9500 μs |       31648 B |
| SelectOrderByOrdinal                    |     10,924.1000 μs |     3,638.8573 μs |       944.9997 μs |     10,537.9000 μs |       31648 B |
| SelectOrderByOrdinalMatrix              |     26,417.6300 μs |     6,610.5766 μs |     1,716.7458 μs |     27,237.7500 μs |       31648 B |
| OrderByNameDescendingMatrix             |      9,302.7600 μs |     1,621.4494 μs |       421.0853 μs |      9,061.3000 μs |       27272 B |
| SelectOrderByNameDescending             |     10,511.6100 μs |     2,305.6871 μs |       598.7796 μs |     10,461.8500 μs |       27272 B |
| SelectOrderByNameDescendingMatrix       |     27,193.1800 μs |     9,955.3955 μs |     2,585.3846 μs |     27,702.6000 μs |       27272 B |
| NamePaginationMatrix                    |     19,259.2000 μs |     3,186.3688 μs |       493.0941 μs |     19,080.5500 μs |       27976 B |
| SelectNamePaginationMatrix              |     22,271.3600 μs |     5,187.6030 μs |     1,347.2040 μs |     22,232.4000 μs |       27976 B |
| GroupByNameInitialMatrix                |     13,457.0100 μs |     1,824.1724 μs |       473.7318 μs |     13,731.3500 μs |       65008 B |
| SelectGroupByNameInitialMatrix          |     27,959.4400 μs |     4,281.3997 μs |     1,111.8659 μs |     27,710.7000 μs |       65008 B |
| GroupByNameHavingMatrix                 |     10,613.8000 μs |       630.1247 μs |        97.5125 μs |     10,637.6500 μs |       26816 B |
| SelectGroupByNameHaving                 |      8,857.3750 μs |     1,321.7792 μs |       204.5468 μs |      8,917.1000 μs |       26816 B |
| SelectGroupByNameHavingMatrix           |      8,688.5500 μs |       760.2511 μs |       197.4348 μs |      8,611.7500 μs |       26816 B |
| GroupByOrdinalMatrix                    |     29,675.1500 μs |    37,537.1428 μs |     9,748.2768 μs |     32,661.1500 μs |       31576 B |
| SelectGroupByOrdinal                    |     11,023.2300 μs |     3,130.8757 μs |       813.0785 μs |     11,197.2500 μs |       31576 B |
| SelectGroupByOrdinalMatrix              |     12,389.1000 μs |     1,036.3818 μs |       160.3812 μs |     12,373.7000 μs |       31576 B |
| DistinctOrderByOrdinalMatrix            |     28,383.8750 μs |    12,673.4710 μs |     1,961.2337 μs |     28,861.0500 μs |       31128 B |
| SelectDistinctOrderByOrdinal            |     11,340.2200 μs |     2,961.2223 μs |       769.0200 μs |     10,981.4000 μs |       31128 B |
| SelectDistinctOrderByOrdinalMatrix      |     10,540.8750 μs |     1,440.5616 μs |       222.9285 μs |     10,521.3000 μs |       31128 B |
| DistinctLikeOrderByOrdinalMatrix        |     11,699.3700 μs |     3,814.8694 μs |       990.7095 μs |     12,149.3500 μs |       27608 B |
| SelectDistinctLikeOrderByOrdinal        |     11,001.9600 μs |     2,553.4241 μs |       663.1161 μs |     10,706.3000 μs |       27608 B |
| SelectDistinctLikeOrderByOrdinalMatrix  |     28,958.1400 μs |    46,969.8677 μs |    12,197.9255 μs |     33,550.5000 μs |       27608 B |
| JoinTypedExpressionMatrix               |     16,039.8900 μs |     3,854.6388 μs |     1,001.0375 μs |     16,050.9500 μs |       62080 B |
| JoinNullAggregateMatrix                 |     11,911.2100 μs |     4,685.4891 μs |     1,216.8066 μs |     11,419.7500 μs |       66240 B |
| JoinCastNullMatrix                      |     31,525.3600 μs |    13,535.9593 μs |     3,515.2457 μs |     32,400.8000 μs |       72384 B |
| JoinCastTextComparisonMatrix            |     25,817.0200 μs |    10,461.4652 μs |     2,716.8093 μs |     26,920.3000 μs |       73264 B |
| JoinHavingCastMatrix                    |      9,654.6600 μs |     1,654.6649 μs |       429.7112 μs |      9,716.8000 μs |       37688 B |
| JoinLengthNumericMatrix                 |     12,721.4500 μs |     3,399.8943 μs |       882.9418 μs |     13,099.3500 μs |       80848 B |
| JoinTextCaseLengthMatrix                |     28,429.5750 μs |    21,181.6658 μs |     3,277.8862 μs |     28,486.4500 μs |       84192 B |
| JoinDistinctCaseMatrix                  |     34,428.7500 μs |     6,506.5651 μs |     1,006.8982 μs |     34,493.5500 μs |       46368 B |
| JoinDistinctHavingMatrix                |     30,700.0200 μs |     8,444.5535 μs |     2,193.0237 μs |     30,003.5000 μs |       38096 B |
| SelectJoinTypedExpressionMatrix         |     21,271.9250 μs |     5,535.8066 μs |       856.6722 μs |     21,598.5500 μs |       62080 B |
| SelectJoinNullAggregateMatrix           |     10,558.8800 μs |     3,005.2451 μs |       780.4526 μs |     10,891.7000 μs |       66240 B |
| SelectJoinCastNullMatrix                |     10,968.2400 μs |       231.2828 μs |        60.0634 μs |     10,959.7000 μs |       72384 B |
| SelectJoinCastTextComparisonMatrix      |     37,517.5300 μs |    18,404.6066 μs |     4,779.6179 μs |     36,916.4500 μs |       73264 B |
| SelectJoinHavingCastMatrix              |     13,557.1800 μs |     3,783.6606 μs |       982.6047 μs |     13,824.4000 μs |       37688 B |
| SelectJoinLengthNumericMatrix           |     18,492.7500 μs |     3,405.1162 μs |       526.9455 μs |     18,425.6000 μs |       80848 B |
| SelectJoinTextCaseLengthMatrix          |     13,508.5600 μs |     2,158.1614 μs |       560.4677 μs |     13,417.3000 μs |       84192 B |
| SelectJoinDistinctCaseMatrix            |     20,145.0600 μs |     9,478.7703 μs |     2,461.6066 μs |     19,229.4000 μs |       46368 B |
| SelectJoinDistinctHavingMatrix          |     15,889.9200 μs |     6,958.6262 μs |     1,807.1331 μs |     15,154.0000 μs |       38096 B |
| SelectJoinTemporalMatrix                |     10,147.3750 μs |     1,399.4505 μs |       216.5665 μs |     10,079.4500 μs |       51480 B |
| SelectJoinWindowMatrix                  |     11,065.2200 μs |     1,130.8532 μs |       293.6790 μs |     11,175.2000 μs |       41832 B |
| SelectJoinWindowTemporalMatrix          |     12,350.3200 μs |     2,646.6100 μs |       687.3162 μs |     12,340.6000 μs |       55336 B |
| SelectJoinWindowAggregateTemporalMatrix |     14,366.5800 μs |     6,027.5070 μs |     1,565.3244 μs |     14,246.9000 μs |       64520 B |
| StringSplitProjection                   |          6.4600 μs |        18.7432 μs |         4.8675 μs |          3.9000 μs |             - |
| SelectStringSplitFunction               |          7.4500 μs |        12.9126 μs |         3.3534 μs |          8.6500 μs |             - |
| ForJsonPathProjection                   |          8.2000 μs |         4.9213 μs |         0.7616 μs |          8.3000 μs |             - |
| SelectForJsonPath                       |         10.8750 μs |         8.4316 μs |         1.3048 μs |         11.1500 μs |             - |
| JoinWindowTemporalMatrix                |     14,749.4200 μs |     2,315.5559 μs |       601.3425 μs |     14,631.3000 μs |       55336 B |
| JoinTemporalMatrix                      |     15,623.7000 μs |     3,797.8549 μs |       587.7222 μs |     15,730.3500 μs |       51480 B |
| JoinWindowMatrix                        |     10,054.2200 μs |     1,511.6294 μs |       392.5654 μs |     10,098.8000 μs |       41832 B |
| JoinWindowAggregateTemporalMatrix       |     10,549.1000 μs |     2,596.4949 μs |       674.3015 μs |     10,514.9000 μs |       64520 B |
| ApplyTemporalComposite                  |     82,905.8000 μs |    16,609.6264 μs |     2,570.3581 μs |     82,878.3500 μs |       87264 B |
| SelectApplyTemporalComposite            |     39,429.3750 μs |    23,010.6277 μs |     3,560.9201 μs |     38,151.8500 μs |       87264 B |
| ApplyWindowTemporalComposite            |     64,722.9400 μs |    33,476.2408 μs |     8,693.6734 μs |     65,647.9000 μs |      132536 B |
| SelectApplyWindowTemporalComposite      |     51,480.9000 μs |    23,699.7282 μs |     3,667.5592 μs |     52,403.9000 μs |      132536 B |
| PartitionPruningSelect                  |     10,166.1400 μs |     1,810.1145 μs |       470.0810 μs |      9,967.6000 μs |       17192 B |
| SelectPartitionPruning                  |     23,221.4600 μs |     8,170.8601 μs |     2,121.9464 μs |     22,645.3000 μs |       17192 B |
| WindowLead                              |     11,320.7600 μs |     3,003.5069 μs |       780.0012 μs |     11,434.4000 μs |       16352 B |
| WindowRankDenseRank                     |        457.7000 μs |     1,304.8301 μs |       201.9239 μs |        469.9500 μs |       72952 B |
| WindowFirstLastValue                    |      1,327.4750 μs |     2,539.9332 μs |       393.0575 μs |      1,294.6500 μs |       46408 B |
| WindowNtile                             |        313.8250 μs |       900.7478 μs |       139.3917 μs |        303.5000 μs |       46448 B |
| WindowPercentRankCumeDist               |        436.1250 μs |       885.4295 μs |       137.0212 μs |        434.8000 μs |       47024 B |
| WindowNthValue                          |        476.3750 μs |     1,331.3920 μs |       206.0344 μs |        479.3000 μs |       46184 B |
| SelectWindowRankDenseRank               |        470.4000 μs |     1,110.8026 μs |       171.8979 μs |        414.6500 μs |       89904 B |
| SelectWindowFirstLastValue              |        586.7500 μs |     2,000.3697 μs |       309.5594 μs |        531.5000 μs |       46424 B |
| SelectWindowNtile                       |        506.4500 μs |       823.4729 μs |       127.4333 μs |        520.8000 μs |       45912 B |
| SelectWindowPercentRankCumeDist         |        365.9200 μs |       286.9839 μs |        74.5288 μs |        374.1000 μs |      148144 B |
| SelectWindowNthValue                    |        336.5500 μs |       207.5486 μs |        32.1184 μs |        346.0500 μs |        6968 B |
| InsertBatch10                           |  1,318,794.0400 μs |   897,469.3847 μs |   233,069.9497 μs |  1,228,797.4000 μs |      189600 B |
| BatchInsert10                           |    983,343.9300 μs |   258,603.1297 μs |    67,158.4117 μs |  1,003,840.8500 μs |       62120 B |
| BatchInsert100                          |  1,003,808.7300 μs |   437,556.0856 μs |   113,631.9262 μs |  1,018,066.4500 μs |      111544 B |
| BatchMixedReadWrite                     |  1,201,423.0100 μs |   733,252.5825 μs |   190,423.3676 μs |  1,262,076.8500 μs |       69376 B |
| BatchScalar                             |    950,563.2000 μs |   550,294.5756 μs |   142,909.7541 μs |    957,389.6000 μs |       80736 B |
| BatchNonQuery                           |    738,180.7800 μs |   288,980.7619 μs |    75,047.3863 μs |    768,267.1000 μs |       78048 B |
| BatchReaderMultiResult                  |    718,259.0500 μs |   583,181.9083 μs |    90,248.0457 μs |    694,595.0000 μs |       89088 B |
| BatchTransactionControl                 |    629,251.9000 μs |    85,106.5589 μs |    13,170.3342 μs |    628,112.4000 μs |       49392 B |
| ParseMultiStatementBatch                |         15.0800 μs |         4.8279 μs |         1.2538 μs |         14.9000 μs |        2488 B |
| RowCountInBatch                         |    834,248.0200 μs |   481,485.9483 μs |   125,040.3720 μs |    783,534.3000 μs |       73280 B |
| BatchRowCountInBatch                    |    835,128.8100 μs |   430,721.2146 μs |   111,856.9319 μs |    810,742.7500 μs |       73280 B |
| RowCountAfterInsert                     |  1,337,678.8600 μs |   834,843.4444 μs |   216,806.1918 μs |  1,295,440.5000 μs |       44144 B |
| RowCountAfterUpdate                     |    984,672.6600 μs |   476,145.1495 μs |   123,653.3835 μs |  1,013,396.2000 μs |       71600 B |
| RowCountAfterSelect                     |     18,543.6500 μs |     7,080.0452 μs |     1,095.6448 μs |     18,507.8500 μs |       23944 B |
| ConnectionOpen                          |    276,746.8600 μs |    58,276.4973 μs |    15,134.2213 μs |    277,339.2000 μs |      152632 B |
| CreateSchema                            |    920,913.0750 μs |   805,551.0028 μs |   124,659.9092 μs |    921,193.2000 μs |       27848 B |
| CreateTable                             |    872,189.7400 μs |   432,308.7233 μs |   112,269.2028 μs |    841,800.9000 μs |       27776 B |
| InsertSingle                            |    867,495.0600 μs |   593,402.1046 μs |   154,104.6425 μs |    853,149.6000 μs |       59952 B |
| InsertCustomStartId                     |    618,105.2000 μs |   120,934.9255 μs |    18,714.8136 μs |    609,274.2000 μs |      103184 B |
| InsertDefaultColumns                    |    732,341.2400 μs |   133,060.7371 μs |    34,555.4510 μs |    747,816.5000 μs |       76848 B |
| InsertNullableColumns                   |    334,584.4250 μs |    56,952.4731 μs |     8,813.4582 μs |    335,547.4000 μs |       73080 B |
| InsertNotNullWithoutDefault             |    466,127.5200 μs |   355,633.6738 μs |    92,356.9359 μs |    452,770.8000 μs |       54968 B |
| CheckConstraintsValidInsert             |    419,996.2000 μs |    51,478.4717 μs |     7,966.3505 μs |    421,102.0500 μs |       74920 B |
| CheckConstraintsInvalidInsert           |    425,816.5800 μs |    86,267.0808 μs |    22,403.2870 μs |    420,494.9000 μs |       78416 B |
| CheckConstraintsInvalidUpdate           |    487,433.9600 μs |    65,283.1166 μs |    16,953.8181 μs |    483,651.0000 μs |      100336 B |
| InsertBatch100                          |  2,556,682.5600 μs |   389,025.0247 μs |   101,028.5637 μs |  2,602,378.5000 μs |     1486520 B |
| InsertBatch100Parallel                  | 27,831,959.6600 μs | 9,966,961.6055 μs | 2,588,388.2832 μs | 28,397,106.3000 μs |    17637048 B |
| SelectByPk                              |      9,952.9300 μs |     2,601.9460 μs |       675.7171 μs |      9,764.8500 μs |       14504 B |
| SelectJoin                              |      9,886.4100 μs |     2,209.9282 μs |       573.9113 μs |     10,085.0500 μs |       17400 B |
| SelectJoinCount                         |     12,691.8400 μs |     3,893.9680 μs |     1,011.2511 μs |     12,612.7000 μs |       16456 B |
| AllRowsCount                            |     55,526.7600 μs |    20,188.0550 μs |     5,242.7738 μs |     57,852.3000 μs |       50976 B |
| SelectAllRowsCount                      |    107,210.6400 μs |   130,025.2047 μs |    33,767.1328 μs |    115,086.8000 μs |       50904 B |
| AllRowsSnapshot                         |     36,168.8700 μs |     2,188.1809 μs |       568.2636 μs |     36,298.3500 μs |       41928 B |
| SelectAllRowsSnapshot                   |     41,791.0200 μs |    10,717.3446 μs |     2,783.2604 μs |     42,236.9000 μs |       41928 B |
| UpdateByPk                              |    724,794.0000 μs |   279,560.3283 μs |    43,262.2702 μs |    743,490.3000 μs |       87248 B |
| UpdateDeleteRoundTrip                   |    904,942.4200 μs | 1,025,974.0321 μs |   266,442.1986 μs |    750,220.7000 μs |      134160 B |
| ParameterUpdateDeleteRoundTrip          |    739,381.2750 μs |   145,963.0723 μs |    22,587.9470 μs |    738,740.3000 μs |      134232 B |
| DeleteByPk                              |    614,868.9000 μs |    71,643.5779 μs |    11,086.9230 μs |    614,267.0500 μs |       87120 B |
| ParameterProjection                     |          0.6750 μs |         2.9079 μs |         0.4500 μs |          0.9000 μs |             - |
| ParameterInsertSingle                   |    882,087.8700 μs | 1,275,397.9252 μs |   331,216.7917 μs |    792,600.3500 μs |       71280 B |
| ParameterInsertRoundTrip                |  1,009,075.9800 μs | 1,157,279.0813 μs |   300,541.7030 μs |    946,415.8000 μs |      198896 B |
| ParameterInsertNullRoundTrip            |    747,559.0800 μs |   381,207.7429 μs |    98,998.4405 μs |    696,257.7000 μs |       94800 B |
| ParameterSelectByNameMatrix             |     17,255.2500 μs |     4,094.2211 μs |       633.5852 μs |     17,542.3500 μs |       23432 B |
| ParameterSelectByIdMatrix               |      9,112.6200 μs |       679.0594 μs |       176.3496 μs |      9,106.5000 μs |       23200 B |
| ParameterRoundTripMatrix                |    676,670.8600 μs |    35,667.8330 μs |     9,262.8230 μs |    675,094.6000 μs |       94392 B |
| ParameterTypeMatrix                     |          1.0800 μs |         1.9137 μs |         0.4970 μs |          1.0000 μs |             - |
| ParameterDateCurrencyMatrix             |  1,148,758.7600 μs | 2,523,287.8124 μs |   655,289.8333 μs |    820,052.4000 μs |       62704 B |
| SelectParameterByName                   |     21,005.0900 μs |     7,187.2004 μs |     1,866.4931 μs |     22,032.1500 μs |       23432 B |
| SelectParameterById                     |     10,648.8600 μs |     1,547.5376 μs |       401.8906 μs |     10,606.6000 μs |       23200 B |
| SelectParameterRoundTripMatrix          |    753,272.7000 μs |    96,114.5965 μs |    24,960.6556 μs |    745,973.9000 μs |       94464 B |
| SelectParameterTypeMatrix               |          0.5800 μs |         2.1161 μs |         0.5495 μs |          0.8000 μs |             - |
| SelectParameterDateCurrencyMatrix       |    612,419.0800 μs |    89,810.6533 μs |    23,323.5415 μs |    607,684.9000 μs |       62704 B |
| TypedFieldStorageMatrix                 |          1.1500 μs |         1.3614 μs |         0.3536 μs |          1.2500 μs |             - |
| TypedFieldFunctionMatrix                |    971,137.5600 μs |   994,075.8493 μs |   258,158.3418 μs |    852,617.3000 μs |      165144 B |
| TypedFieldCalculationMatrix             |    684,808.8500 μs |    70,079.3016 μs |    10,844.8495 μs |    684,692.8500 μs |      155776 B |
| TypedFieldAndFunctionBlend              |    873,014.1250 μs |   579,185.7315 μs |    89,629.6329 μs |    842,841.4000 μs |      272416 B |
| TypedFieldCompoundPredicateMatrix       |    649,732.3500 μs |    96,636.3479 μs |    25,096.1527 μs |    641,622.2500 μs |       89624 B |
| TypedFieldCastCalculationMatrix         |    698,154.0600 μs |   116,708.9372 μs |    30,308.9404 μs |    696,995.3000 μs |      163784 B |
| CastCalculationMatrix                   |  1,005,686.1000 μs | 1,137,981.2463 μs |   295,530.1165 μs |    811,326.6000 μs |      163784 B |
| TypedFieldNullComparisonMatrix          |    607,939.6000 μs |   157,892.9568 μs |    24,434.1098 μs |    613,538.4500 μs |      149696 B |
| NullComparisonMatrix                    |  1,034,328.0800 μs |   477,827.8862 μs |   124,090.3849 μs |    990,588.1000 μs |      149696 B |
| TypedFieldTextLengthMatrix              |    856,546.4750 μs |   318,705.8275 μs |    49,320.0795 μs |    875,037.3000 μs |      153952 B |
| TextLengthMatrix                        |    997,756.4400 μs |   734,187.1157 μs |   190,666.0628 μs |    936,298.2000 μs |      153952 B |
| TypedFieldTextCaseMatrix                |  1,094,033.6200 μs |   555,208.2044 μs |   144,185.8079 μs |  1,080,620.5000 μs |      171208 B |
| TextCaseMatrix                          |  1,132,929.2100 μs |   544,352.0527 μs |   141,366.4997 μs |  1,090,938.3500 μs |      171208 B |
| TypedFieldPredicateMatrix               |    602,220.1000 μs |    70,529.0437 μs |    10,914.4476 μs |    605,678.5000 μs |      133808 B |
| StoredProcedureCall                     |          7.1600 μs |        12.4615 μs |         3.2362 μs |          7.3000 μs |             - |
| SequenceNextValue                       |    108,733.7800 μs |    30,231.8217 μs |     7,851.1081 μs |    112,085.9000 μs |       58128 B |
| SequenceNextValues                      |    124,922.3800 μs |    66,681.8789 μs |    17,317.0722 μs |    120,419.4000 μs |       58056 B |
| SequenceCurrentValue                    |     94,825.2250 μs |    21,695.6976 μs |     3,357.4332 μs |     94,400.3000 μs |       71648 B |
| SequenceInsertRoundTrip                 |      1,631.9800 μs |       236.9175 μs |        61.5267 μs |      1,600.9000 μs |       38744 B |
| SequenceInsertExpression                |      2,241.7100 μs |       993.6796 μs |       258.0554 μs |      2,185.3500 μs |       30024 B |
| SequenceSelectProjection                |    142,999.9200 μs |   174,430.1444 μs |    45,298.9547 μs |    163,806.1000 μs |       42312 B |
| SequenceExpressionFilter                |    771,890.9000 μs |   208,936.0430 μs |    54,260.0270 μs |    792,585.0000 μs |      100712 B |
| SequenceCaseWhereMatrix                 |    108,527.3400 μs |    21,248.6232 μs |     5,518.2000 μs |    109,107.8000 μs |       78248 B |
| SequenceTemporalMatrix                  |     99,068.7400 μs |    19,781.9060 μs |     5,137.2982 μs |     97,527.2000 μs |       77440 B |
| SequenceJoinAggregate                   |        903.3500 μs |       379.4934 μs |        58.7270 μs |        919.7000 μs |       13048 B |
| ExecutionPlan                           |     25,027.1500 μs |    11,713.7946 μs |     3,042.0353 μs |     25,825.0500 μs |       15264 B |
| ExecutionPlanSelect                     |     10,489.0100 μs |     1,585.0089 μs |       411.6218 μs |     10,453.2500 μs |       15264 B |
| ExecutionPlanJoin                       |     17,831.3400 μs |     6,207.0642 μs |     1,611.9549 μs |     17,778.9000 μs |       16448 B |
| ExecutionPlanDml                        |     22,476.2000 μs |     4,216.6262 μs |       652.5276 μs |     22,570.8000 μs |       14080 B |
| DebugTraceSelect                        |     20,832.5400 μs |     6,706.5561 μs |     1,741.6713 μs |     20,611.0000 μs |       16424 B |
| DebugTraceBatch                         |    203,834.8700 μs |   147,736.7241 μs |    38,366.7582 μs |    221,195.4500 μs |       54560 B |
| DebugTraceJson                          |         54.9000 μs |       100.7913 μs |        26.1752 μs |         67.8000 μs |         968 B |
| LastExecutionPlansHistory               |     17,546.1400 μs |     5,801.7988 μs |     1,506.7087 μs |     17,585.0000 μs |       31616 B |
| ParseStringAggregateWithinGroup         |         10.1700 μs |        27.5091 μs |         7.1440 μs |          5.4500 μs |        1144 B |
| Upsert                                  |    863,021.7800 μs |   905,200.7456 μs |   235,077.7595 μs |    795,700.5000 μs |       88424 B |
| MergeInsertThenUpdate                   |          6.5800 μs |        12.9309 μs |         3.3581 μs |          6.4000 μs |             - |
| UpsertInsertThenUpdate                  |    701,726.9500 μs |   406,342.0223 μs |    62,881.8776 μs |    682,706.8500 μs |       93832 B |
| StringAggregate                         |     12,488.9200 μs |     3,056.3908 μs |       793.7350 μs |     12,158.8000 μs |       21512 B |
| DateScalar                              |     11,840.7400 μs |     1,514.0028 μs |       393.1817 μs |     12,044.8000 μs |       15824 B |
| ScalarTemporalMatrix                    |    166,240.0500 μs |   214,181.4136 μs |    33,144.8108 μs |    181,197.3000 μs |       79768 B |
| MathFunctions                           |      9,834.6800 μs |     1,311.4542 μs |       340.5805 μs |      9,938.6000 μs |      154216 B |
| MathLogBaseFunction                     |      8,569.4750 μs |     1,675.8832 μs |       259.3448 μs |      8,525.0000 μs |      154584 B |
| MathLog2Function                        |          2.1000 μs |         4.8068 μs |         0.7439 μs |          1.8000 μs |             - |
| MathPiFunction                          |      9,180.2200 μs |     1,879.1962 μs |       488.0213 μs |      9,361.4000 μs |      155408 B |
| MathRandFunction                        |      8,511.8250 μs |     1,970.2572 μs |       304.8995 μs |      8,384.8500 μs |      155864 B |
| MathRemainderFunction                   |          5.8600 μs |        15.0289 μs |         3.9029 μs |          7.6000 μs |             - |
| MathTruncFunction                       |          8.5250 μs |        27.0961 μs |         4.1931 μs |          9.7500 μs |             - |
| MathCotFunction                         |      8,058.6500 μs |     2,435.7324 μs |       376.9323 μs |      8,121.7500 μs |      157312 B |
| MySqlUtilityMathFunctions               |          1.8750 μs |         3.5147 μs |         0.5439 μs |          1.9500 μs |             - |
| GreatestLeastModFunctions               |     14,791.0700 μs |    19,907.5910 μs |     5,169.9382 μs |     12,819.6500 μs |      158528 B |
| Db2AliasMathFunctions                   |          8.0000 μs |        12.8059 μs |         3.3257 μs |          9.4000 μs |             - |
| FirebirdAliasMathFunctions              |     11,228.5800 μs |     1,035.0345 μs |       268.7952 μs |     11,140.1000 μs |      159624 B |
| MathTranscendentalFunctions             |     78,164.2800 μs |    15,686.2221 μs |     4,073.6621 μs |     77,136.1000 μs |      124768 B |
| SqlServerMetadataFunctions              |        424.3700 μs |       194.9035 μs |        50.6158 μs |        409.9500 μs |       24656 B |
| ScopeIdentity                           |        300.4500 μs |       151.6836 μs |        39.3918 μs |        310.5500 μs |       24240 B |
| SqlServerSystemFunctions                |        157.9000 μs |       116.3074 μs |        17.9987 μs |        154.7500 μs |       24576 B |
| SqlServerSpecialFunctions               |        195.9100 μs |       274.4419 μs |        71.2717 μs |        155.6500 μs |       24312 B |
| SqlServerContextFunctions               |        255.8300 μs |       183.7406 μs |        47.7168 μs |        256.1500 μs |       24344 B |
| SqlServerTransactionStateFunctions      |        213.2600 μs |       224.4263 μs |        58.2828 μs |        179.2000 μs |       24392 B |
| SqlServerSessionFunctions               |        168.4250 μs |        79.6222 μs |        12.3216 μs |        165.2000 μs |       24504 B |
| StringBasicFunctions                    |        189.1250 μs |       102.5366 μs |        15.8677 μs |        184.1500 μs |       24272 B |
| StringUtilityFunctions                  |        272.2600 μs |       289.3329 μs |        75.1388 μs |        288.5000 μs |       24360 B |
| StringMetadataFunctions                 |        256.2200 μs |       200.3570 μs |        52.0321 μs |        269.8000 μs |       24320 B |
| StringEscape                            |          4.7400 μs |        13.4293 μs |         3.4875 μs |          5.1000 μs |             - |
| Translate                               |          5.2100 μs |        11.8516 μs |         3.0778 μs |          6.8500 μs |             - |
| FormatMessage                           |          7.6700 μs |         5.8866 μs |         1.5287 μs |          7.0500 μs |             - |
| IsJson                                  |          5.4000 μs |        10.7301 μs |         2.7866 μs |          6.7000 μs |             - |
| Format                                  |          5.2700 μs |         7.8651 μs |         2.0425 μs |          5.8500 μs |             - |
| ParseFamily                             |        268.8800 μs |       253.7819 μs |        65.9064 μs |        294.9000 μs |       24232 B |
| Soundex                                 |        221.8200 μs |       213.7443 μs |        55.5087 μs |        192.7000 μs |       24192 B |
| Compression                             |        239.4750 μs |       105.8194 μs |        16.3757 μs |        233.1500 μs |       24232 B |
| ApproxCountDistinct                     |        228.7000 μs |       260.6447 μs |        67.6886 μs |        197.2000 μs |       24408 B |
| PercentileAggregateFunctions            |          7.7600 μs |        12.0131 μs |         3.1198 μs |          9.0000 μs |             - |
| SqlServerAggregateFunctions             |        338.1500 μs |       167.4566 μs |        25.9141 μs |        340.3000 μs |       24520 B |
| StringAggregateOrdered                  |     14,440.1300 μs |     1,878.0184 μs |       487.7154 μs |     14,531.8500 μs |       21720 B |
| StringAggregateDistinct                 |     13,135.1100 μs |     2,245.9194 μs |       583.2581 μs |     13,176.2500 μs |       21776 B |
| StringAggregateCustomSeparator          |     15,078.7200 μs |     6,487.5914 μs |     1,684.8069 μs |     14,139.1000 μs |       21512 B |
| StringAggregateLargeGroup               |     14,069.9000 μs |     3,197.8858 μs |       494.8764 μs |     14,292.1000 μs |       21592 B |
| StringAggregateSummaryMatrix            |     44,288.1000 μs |     3,453.4878 μs |       534.4311 μs |     44,224.4000 μs |       68960 B |
| StringAggregateGroupCaseMatrix          |     15,322.9200 μs |     3,883.4857 μs |     1,008.5289 μs |     15,439.1000 μs |       48224 B |
| StringAggregationSummaryMatrix          |     53,721.0200 μs |    17,296.7760 μs |     4,491.9178 μs |     53,160.1000 μs |       68960 B |
| StringAggregationGroupCaseMatrix        |     13,479.3900 μs |     3,868.3410 μs |     1,004.5959 μs |     12,903.9500 μs |       48224 B |
| StringAggregationVariants               |    127,246.9200 μs |   228,516.0727 μs |    59,344.8985 μs |    131,772.8000 μs |      106976 B |
| ExecuteBlockSqlState23000               |                 NA |                NA |                NA |                 NA |            NA |
| SequenceNextValue                       |     96,060.7200 μs |    12,557.3906 μs |     3,261.1145 μs |     95,393.7000 μs |       58056 B |
| ParseJsonExtract                        |         15.9750 μs |        23.2115 μs |         3.5920 μs |         17.4500 μs |         800 B |
| JsonInsertCast                          |          0.8000 μs |         1.9024 μs |         0.2944 μs |          0.8500 μs |             - |
| JsonInsertCastReturnsNull               |        258.0000 μs |       217.7606 μs |        56.5517 μs |        274.9000 μs |       24272 B |
| JsonScalarRead                          |          0.7250 μs |         1.6995 μs |         0.2630 μs |          0.7000 μs |             - |
| JsonPathRead                            |          1.5250 μs |         0.9693 μs |         0.1500 μs |          1.4500 μs |             - |
| JsonMissingPathRead                     |          8.7000 μs |         8.5281 μs |         2.2147 μs |          9.3000 μs |             - |
| JsonMissingPathReturnsNull              |          5.7000 μs |        12.6750 μs |         3.2917 μs |          5.6000 μs |             - |
| JsonQueryRootFragment                   |          5.4000 μs |         2.5974 μs |         0.6745 μs |          5.3000 μs |             - |
| JsonModifyReplace                       |          5.7750 μs |        10.4247 μs |         1.6132 μs |          5.5500 μs |             - |
| JsonTypedFieldMatrix                    |          3.8000 μs |        11.3838 μs |         2.9563 μs |          2.4000 μs |             - |
| JsonEachFromArray                       |          7.3000 μs |         6.5743 μs |         1.7073 μs |          8.1000 μs |             - |
| JsonEachFromObject                      |          5.9600 μs |        13.7485 μs |         3.5704 μs |          4.4000 μs |             - |
| JsonTreeStructure                       |          6.5600 μs |        13.1278 μs |         3.4093 μs |          7.4000 μs |             - |
| OpenJsonArray                           |          8.3000 μs |         5.0332 μs |         0.7789 μs |          8.5500 μs |             - |
| CreateTableWithFK                       |  1,305,794.2250 μs |   311,263.8621 μs |    48,168.4271 μs |  1,295,963.7000 μs |       81512 B |
| CreateTableWithFKInsert                 |  1,310,728.1200 μs |   440,610.8830 μs |   114,425.2474 μs |  1,352,363.0000 μs |       81696 B |
| InsertInTableWithFK                     |  1,428,719.1000 μs |   691,229.1721 μs |   106,968.4794 μs |  1,444,825.6000 μs |       81624 B |
| DropTable                               |    674,106.3800 μs |   209,815.5084 μs |    54,488.4214 μs |    693,626.7000 μs |       27672 B |
| TempTableCreateAndUse                   |    220,493.8100 μs |    45,433.5238 μs |    11,798.9419 μs |    217,758.6500 μs |       77560 B |
| TempTableCrossConnectionIsolation       |    425,464.8800 μs |   135,928.1375 μs |    35,300.1057 μs |    406,237.7000 μs |      202928 B |
| ResetVolatileData                       |    811,214.3000 μs | 1,449,474.2041 μs |   376,423.8486 μs |    784,679.0000 μs |      191472 B |
| ResetAllVolatileData                    |    818,993.3100 μs |   734,746.4620 μs |   190,811.3233 μs |    873,433.1500 μs |      294344 B |
| ConnectionReopenAfterClose              |    505,576.8400 μs |    61,008.8669 μs |    15,843.8090 μs |    500,232.0000 μs |      293296 B |
| FluentSchemaBuild                       |          9.9200 μs |        25.3052 μs |         6.5717 μs |          9.5000 μs |         216 B |
| FluentSeed100                           |         27.3250 μs |        67.1184 μs |        10.3867 μs |         25.5000 μs |        8040 B |
| FluentSeed1000                          |        102.3750 μs |        66.1849 μs |        10.2422 μs |        105.5500 μs |       80040 B |
| FluentScenarioCompose                   |         29.2200 μs |        28.2772 μs |         7.3435 μs |         29.1000 μs |        1320 B |
| SchemaSnapshotExport                    |         18.4500 μs |        64.2667 μs |         9.9454 μs |         19.3000 μs |         192 B |
| SchemaSnapshotToJson                    |        201.8100 μs |       167.9681 μs |        43.6208 μs |        189.6500 μs |         288 B |
| SchemaSnapshotLoadJson                  |         32.7600 μs |        40.1268 μs |        10.4208 μs |         36.8000 μs |         408 B |
| SchemaSnapshotApply                     |         19.5300 μs |        29.5503 μs |         7.6741 μs |         22.7500 μs |         192 B |
| SchemaSnapshotRoundTrip                 |         62.0800 μs |        97.8751 μs |        25.4178 μs |         60.0000 μs |        1040 B |
| SchemaSnapshotCompare                   |        134.2900 μs |       292.7802 μs |        76.0341 μs |        128.5500 μs |        4816 B |
| TemporalCurrentTimestamp                |     11,533.2100 μs |     2,979.0320 μs |       773.6451 μs |     11,671.5500 μs |       15824 B |
| TemporalDateAdd                         |     12,115.6600 μs |     3,025.0376 μs |       785.5927 μs |     11,830.8000 μs |       15840 B |
| TemporalNowWhere                        |     10,445.3300 μs |     2,604.8140 μs |       676.4619 μs |     10,536.5500 μs |       16120 B |
| TemporalNowOrderBy                      |     12,650.1250 μs |     2,480.7733 μs |       383.9024 μs |     12,723.5000 μs |       16160 B |
| TemporalFieldMatrix                     |    721,437.5250 μs |   562,694.2022 μs |    87,077.5505 μs |    730,251.1500 μs |      149384 B |
| TemporalComparisonMatrix                |  1,004,986.9000 μs | 1,261,766.8762 μs |   327,676.8516 μs |    789,354.7000 μs |      128264 B |
| TemporalArithmeticMatrix                |    775,242.4200 μs |   612,411.5193 μs |   159,041.3271 μs |    696,382.7000 μs |      137424 B |
| TemporalDateTrunc                       |          8.0200 μs |         8.1430 μs |         2.1147 μs |          7.5000 μs |             - |
| TemporalTimeZoneOffset                  |          7.8000 μs |         7.2090 μs |         1.8722 μs |          7.9000 μs |             - |
| TemporalFromParts                       |          9.2800 μs |        10.8072 μs |         2.8066 μs |         10.4000 μs |             - |
| TemporalEndOfMonth                      |         12.6000 μs |        10.9537 μs |         1.6951 μs |         13.3000 μs |             - |
| TemporalDateDiffBig                     |          8.2250 μs |        12.4676 μs |         1.9294 μs |          8.9500 μs |             - |
| SavepointCreate                         |     10,024.5200 μs |     3,327.8256 μs |       864.2257 μs |      9,763.7000 μs |        5296 B |
| RollbackToSavepoint                     |    793,688.7750 μs |   739,536.4124 μs |   114,444.0782 μs |    783,145.8000 μs |       58032 B |
| ReleaseSavepoint                        |      8,592.2750 μs |     1,729.4752 μs |       267.6382 μs |      8,611.2500 μs |        8944 B |
| NestedSavepointFlow                     |  1,014,402.4000 μs | 1,374,737.7519 μs |   357,015.0293 μs |    832,420.6000 μs |       69976 B |
| TransactionCommit                       |    749,240.4700 μs |   515,840.6393 μs |   133,962.1762 μs |    686,992.6500 μs |       46088 B |
| TransactionRollback                     |    707,058.3500 μs |   427,703.2244 μs |   111,073.1694 μs |    719,833.0500 μs |       46088 B |
| TransactionalUpdateDeleteCommit         |  1,126,315.3400 μs | 1,359,206.9223 μs |   352,981.7222 μs |  1,062,222.8000 μs |      107600 B |
| ParameterTransactionCommit              |    662,043.4100 μs |   153,007.3474 μs |    39,735.5223 μs |    675,519.9500 μs |      188784 B |
| ParameterTransactionRollback            |    826,196.1000 μs |   745,167.8917 μs |   193,517.7355 μs |    728,749.4000 μs |      121808 B |
| TempTableRollback                       |     31,922.5200 μs |     8,419.4030 μs |     2,186.4922 μs |     32,590.9000 μs |       34256 B |

Benchmarks with issues:
  Firebird_Testcontainers_Benchmarks.ExecuteBlockSqlState23000: Full-PreProvisioned(InvocationCount=1, IterationCount=5, LaunchCount=1, RunStrategy=Throughput, UnrollFactor=1, WarmupCount=1)
