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
| Method                                  | Mean [μs]          | Error [μs]        | StdDev [μs]       | Median [μs]        | Gen0      | Allocated [B] |
|---------------------------------------- |-------------------:|------------------:|------------------:|-------------------:|----------:|--------------:|
| CteSimple                               |      9,965.3600 μs |     1,671.7052 μs |       434.1365 μs |     10,091.3000 μs |         - |       14672 B |
| SelectCteSimple                         |     11,032.0100 μs |     2,177.8446 μs |       565.5793 μs |     11,243.0500 μs |         - |       14672 B |
| WindowRowNumber                         |     12,417.1900 μs |     1,868.0715 μs |       485.1322 μs |     12,310.0500 μs |         - |       16752 B |
| WindowLag                               |     12,395.2750 μs |     2,227.0376 μs |       344.6365 μs |     12,282.6000 μs |         - |       16336 B |
| SelectExistsPredicate                   |      9,861.0000 μs |     3,272.4039 μs |       849.8329 μs |      9,687.1000 μs |         - |       16392 B |
| SelectNotExistsPredicate                |     16,984.5300 μs |     4,117.2113 μs |     1,069.2267 μs |     17,162.4500 μs |         - |       15832 B |
| SelectLeftJoinAntiJoin                  |      7,962.4400 μs |     2,483.7858 μs |       645.0313 μs |      7,778.4000 μs |         - |       15816 B |
| SelectCorrelatedCount                   |     22,189.9400 μs |     6,921.3404 μs |     1,797.4501 μs |     21,581.1000 μs |         - |       17928 B |
| SelectScalarCaseMatrix                  |     14,703.1000 μs |     3,299.2112 μs |       856.7947 μs |     14,700.1000 μs |         - |       45704 B |
| GroupByHaving                           |      8,249.1100 μs |     1,529.9027 μs |       397.3109 μs |      8,075.8500 μs |         - |       15352 B |
| SelectGroupByHaving                     |      9,409.8800 μs |     1,239.3689 μs |       321.8602 μs |      9,314.7000 μs |         - |       15352 B |
| UnionAllProjection                      |     33,224.6800 μs |     7,949.9785 μs |     2,064.5842 μs |     32,741.2000 μs |         - |       15672 B |
| SelectUnionAllProjection                |     11,589.1500 μs |     3,706.7677 μs |       962.6358 μs |     11,437.4500 μs |         - |       15672 B |
| UnionDistinctProjection                 |      9,310.0800 μs |     2,211.2638 μs |       574.2582 μs |      9,047.0000 μs |         - |       16280 B |
| SelectUnionDistinctProjection           |     10,379.1700 μs |     1,268.1106 μs |       329.3243 μs |     10,345.0500 μs |         - |       16208 B |
| DistinctProjection                      |     11,955.4100 μs |     2,469.6511 μs |       641.3605 μs |     11,917.2500 μs |         - |       15056 B |
| SelectDistinctProjection                |     38,454.9750 μs |   109,924.3085 μs |    17,010.9084 μs |     46,670.2000 μs |         - |       15056 B |
| MultiJoinAggregate                      |     15,650.9000 μs |     6,691.3076 μs |     1,737.7113 μs |     16,134.1000 μs |         - |       19144 B |
| SelectMultiJoinAggregate                |      9,537.3700 μs |     1,846.3797 μs |       479.4989 μs |      9,218.5500 μs |         - |       19144 B |
| SelectScalarSubquery                    |     10,639.0700 μs |     2,934.6314 μs |       762.1145 μs |     10,502.6500 μs |         - |       16424 B |
| SelectInSubquery                        |     12,023.6250 μs |     1,927.8381 μs |       298.3351 μs |     12,106.2500 μs |         - |       16224 B |
| SelectNotInSubquery                     |     12,177.8600 μs |     1,372.6621 μs |       356.4760 μs |     12,319.1000 μs |         - |       15664 B |
| SelectBetweenLikeOrderByMatrix          |     36,110.2000 μs |     4,931.2397 μs |       763.1148 μs |     36,273.1000 μs |         - |       23784 B |
| CrossApplyProjection                    |     10,152.4200 μs |     2,331.0533 μs |       605.3671 μs |     10,525.1000 μs |         - |       18160 B |
| SelectCrossApplyProjection              |     21,052.0700 μs |     3,487.9345 μs |       905.8055 μs |     21,555.9500 μs |         - |       18160 B |
| OuterApplyProjection                    |      9,378.6200 μs |     2,869.4525 μs |       745.1877 μs |      9,544.9000 μs |         - |       18312 B |
| SelectOuterApplyProjection              |     19,549.5000 μs |     5,563.0025 μs |     1,444.6941 μs |     20,006.7000 μs |         - |       18312 B |
| PagedNameProjection                     |      8,288.2200 μs |     2,200.0706 μs |       571.3513 μs |      7,990.9000 μs |         - |       23816 B |
| SelectPagedNameProjection               |     10,947.5200 μs |     1,888.6649 μs |       490.4803 μs |     10,779.4000 μs |         - |       24888 B |
| ParseSimpleSelect                       |          7.9200 μs |        16.4035 μs |         4.2599 μs |          6.5000 μs |         - |         360 B |
| ParseComplexJoin                        |         12.7000 μs |        34.6405 μs |         5.3607 μs |         14.4000 μs |         - |        2184 B |
| ParseInsertReturning                    |         17.8750 μs |        19.6312 μs |         3.0380 μs |         18.6500 μs |         - |        1040 B |
| ParseOnConflictDoUpdate                 |         28.2800 μs |        26.6007 μs |         6.9081 μs |         30.2000 μs |         - |        1616 B |
| ParseAutoDialectTopLimitFetch           |          7.7400 μs |        21.4613 μs |         5.5734 μs |          7.7000 μs |         - |         648 B |
| PivotCount                              |     13,484.8900 μs |     2,563.7467 μs |       665.7969 μs |     13,491.2500 μs |         - |       16184 B |
| SelectPivotCount                        |     11,450.4600 μs |     8,018.1660 μs |     2,082.2923 μs |     10,327.6000 μs |         - |       16184 B |
| ReturningInsert                         |    721,331.3600 μs |   712,376.3342 μs |   185,001.8722 μs |    609,998.6000 μs |         - |       59952 B |
| BatchReturningInsert                    |    640,629.6750 μs |   227,442.4477 μs |    35,196.9705 μs |    641,731.7500 μs |         - |       60024 B |
| ReturningUpdate                         |    644,173.3000 μs |    72,178.4059 μs |    18,744.5028 μs |    639,963.0000 μs |         - |       87248 B |
| MergeBasic                              |    956,713.2800 μs | 1,361,113.9440 μs |   353,476.9696 μs |    808,301.1000 μs |         - |       88424 B |
| RelationalComposite                     |    186,964.6000 μs |   108,668.6573 μs |    16,816.5950 μs |    193,629.3500 μs |         - |      326704 B |
| SelectRelationalComposite               |    173,588.6250 μs |    57,773.5415 μs |     8,940.5195 μs |    176,666.3000 μs |         - |      326704 B |
| SelectApplyProjection                   |     28,443.2000 μs |     9,313.3199 μs |     2,418.6396 μs |     27,176.9000 μs |         - |       35992 B |
| SelectWindowFunctions                   |     37,334.4200 μs |     9,665.4134 μs |     2,510.0772 μs |     36,938.9000 μs |         - |       48824 B |
| SelectScalarSubqueryCaseMatrix          |     13,349.7700 μs |     2,126.2713 μs |       552.1859 μs |     13,224.0500 μs |         - |       45704 B |
| SelectRangeAndPivot                     |    369,556.7250 μs |    98,171.2243 μs |    15,192.1056 μs |    374,630.7000 μs |         - |      330064 B |
| InListPredicate                         |     12,912.5700 μs |     1,718.8431 μs |       446.3781 μs |     13,208.1500 μs |         - |       16024 B |
| BetweenPredicate                        |     10,055.5750 μs |     1,009.1516 μs |       156.1673 μs |     10,104.1000 μs |         - |       16576 B |
| LikePredicate                           |     12,195.1000 μs |    24,349.6647 μs |     3,768.1376 μs |     10,478.1500 μs |         - |       15376 B |
| NotLikePredicate                        |     11,307.6200 μs |     5,658.7806 μs |     1,469.5673 μs |     11,145.7000 μs |         - |       17160 B |
| NotEqualPredicate                       |      9,282.3000 μs |     1,522.1249 μs |       235.5505 μs |      9,328.4000 μs |         - |       17136 B |
| EqualPredicate                          |     29,754.8250 μs |     6,862.2561 μs |     1,061.9417 μs |     29,582.2500 μs |         - |       15368 B |
| GreaterThanPredicate                    |     20,241.8750 μs |    44,962.9616 μs |     6,958.0681 μs |     23,146.4500 μs |         - |       15912 B |
| LessThanPredicate                       |     17,496.9750 μs |     5,636.3469 μs |       872.2309 μs |     17,755.2000 μs |         - |       15912 B |
| GreaterThanOrEqualPredicate             |     16,762.6000 μs |     3,390.1386 μs |       524.6277 μs |     16,887.8000 μs |         - |       16504 B |
| LessThanOrEqualPredicate                |     10,811.7400 μs |     2,393.4980 μs |       621.5838 μs |     10,633.5000 μs |         - |       16504 B |
| NotInSubqueryNull                       |     10,935.7000 μs |     5,107.7004 μs |       790.4223 μs |     11,157.4500 μs |         - |       15200 B |
| SelectInListPredicate                   |     28,713.3600 μs |    70,854.6932 μs |    18,400.7389 μs |     17,995.8000 μs |         - |       16024 B |
| SelectBetweenPredicate                  |      9,389.1400 μs |     2,000.0628 μs |       519.4100 μs |      9,091.8000 μs |         - |       16576 B |
| SelectLikePredicate                     |      8,803.1700 μs |     2,608.6620 μs |       677.4612 μs |      8,842.9500 μs |         - |       15376 B |
| SelectNotLikePredicate                  |     23,565.4500 μs |    53,169.9382 μs |     8,228.1068 μs |     26,921.6500 μs |         - |       17160 B |
| SelectNotEqualPredicate                 |      9,376.0600 μs |     1,670.4718 μs |       433.8162 μs |      9,295.5000 μs |         - |       17136 B |
| SelectEqualPredicate                    |      8,916.6000 μs |     1,158.4851 μs |       300.8549 μs |      9,028.9000 μs |         - |       15368 B |
| SelectGreaterThanPredicate              |     10,399.0500 μs |     1,356.3565 μs |       352.2415 μs |     10,494.6500 μs |         - |       15912 B |
| SelectLessThanPredicate                 |     12,255.0600 μs |     2,396.7503 μs |       622.4284 μs |     12,348.6000 μs |         - |       15912 B |
| SelectGreaterThanOrEqualPredicate       |     21,010.3000 μs |    30,357.9107 μs |     7,883.8530 μs |     25,193.5000 μs |         - |       16504 B |
| SelectLessThanOrEqualPredicate          |     10,650.9600 μs |     2,712.8124 μs |       704.5088 μs |     10,308.6000 μs |         - |       16504 B |
| SelectNotInSubqueryNull                 |     24,632.2000 μs |     4,386.2685 μs |     1,139.1000 μs |     24,779.8000 μs |         - |       15200 B |
| SelectBetweenLikeOrderBy                |      9,615.6750 μs |       587.0864 μs |        90.8523 μs |      9,634.0500 μs |         - |       23784 B |
| CteMaterializedHint                     |          6.5000 μs |        16.7223 μs |         2.5878 μs |          7.5500 μs |         - |             - |
| SelectCteMaterializedHint               |          8.6750 μs |         7.2608 μs |         1.1236 μs |          8.9500 μs |         - |             - |
| DistinctOnProjection                    |          7.7900 μs |         9.1674 μs |         2.3808 μs |          8.6500 μs |         - |             - |
| SelectDistinctOnProjection              |          8.5000 μs |         3.8603 μs |         1.0025 μs |          8.3000 μs |         - |             - |
| OrderByNameMatrix                       |     12,311.8250 μs |     1,502.9006 μs |       232.5755 μs |     12,335.8500 μs |         - |       27248 B |
| SelectOrderByName                       |     14,565.9000 μs |     1,561.0371 μs |       241.5722 μs |     14,623.2000 μs |         - |       27248 B |
| SelectOrderByNameMatrix                 |     12,461.4600 μs |     2,240.4197 μs |       581.8299 μs |     12,389.2000 μs |         - |       27248 B |
| OrderByOrdinalMatrix                    |     13,562.9500 μs |       481.0907 μs |        74.4493 μs |     13,579.5000 μs |         - |       31720 B |
| SelectOrderByOrdinal                    |     13,495.0900 μs |     3,079.0030 μs |       799.6073 μs |     13,646.3500 μs |         - |       31648 B |
| SelectOrderByOrdinalMatrix              |      9,339.2250 μs |     1,900.3856 μs |       294.0868 μs |      9,382.9500 μs |         - |       31648 B |
| OrderByNameDescendingMatrix             |     21,822.5500 μs |     5,720.4151 μs |       885.2406 μs |     22,107.2000 μs |         - |       27272 B |
| SelectOrderByNameDescending             |      9,250.7600 μs |     1,751.2395 μs |       454.7913 μs |      9,164.8000 μs |         - |       27272 B |
| SelectOrderByNameDescendingMatrix       |      8,963.7000 μs |     2,115.9309 μs |       549.5005 μs |      8,798.3000 μs |         - |       27272 B |
| NamePaginationMatrix                    |      9,921.6600 μs |     3,208.3457 μs |       833.1972 μs |      9,324.6000 μs |         - |       27976 B |
| SelectNamePaginationMatrix              |     44,352.3400 μs |    30,302.1435 μs |     7,869.3704 μs |     44,512.3000 μs |         - |       28048 B |
| GroupByNameInitialMatrix                |      9,265.1500 μs |     3,214.8107 μs |       497.4955 μs |      9,272.1000 μs |         - |       65008 B |
| SelectGroupByNameInitialMatrix          |     10,406.3300 μs |     3,715.0887 μs |       964.7967 μs |      9,957.6500 μs |         - |       65008 B |
| GroupByNameHavingMatrix                 |     36,653.4200 μs |    31,712.2578 μs |     8,235.5727 μs |     39,423.4000 μs |         - |       26816 B |
| SelectGroupByNameHaving                 |     12,424.7750 μs |     2,568.8749 μs |       397.5362 μs |     12,570.9000 μs |         - |       26816 B |
| SelectGroupByNameHavingMatrix           |     12,986.7000 μs |     6,822.3554 μs |     1,055.7670 μs |     13,178.8500 μs |         - |       26816 B |
| GroupByOrdinalMatrix                    |     32,702.9200 μs |    12,294.9781 μs |     3,192.9668 μs |     31,051.6000 μs |         - |       31576 B |
| SelectGroupByOrdinal                    |     20,432.1500 μs |     4,987.0103 μs |       771.7454 μs |     20,576.5000 μs |         - |       31576 B |
| SelectGroupByOrdinalMatrix              |     14,703.9600 μs |     5,559.4684 μs |     1,443.7763 μs |     14,577.3000 μs |         - |       31576 B |
| DistinctOrderByOrdinalMatrix            |      9,471.9250 μs |     2,887.3202 μs |       446.8160 μs |      9,609.8000 μs |         - |       31128 B |
| SelectDistinctOrderByOrdinal            |      9,052.4400 μs |     1,027.6201 μs |       266.8697 μs |      9,037.1000 μs |         - |       31128 B |
| SelectDistinctOrderByOrdinalMatrix      |     10,024.4250 μs |       930.7325 μs |       144.0319 μs |     10,075.6000 μs |         - |       31128 B |
| DistinctLikeOrderByOrdinalMatrix        |     12,403.4500 μs |     3,918.4937 μs |       606.3912 μs |     12,505.8000 μs |         - |       27608 B |
| SelectDistinctLikeOrderByOrdinal        |     10,855.2600 μs |     1,890.2499 μs |       490.8919 μs |     10,904.6000 μs |         - |       27608 B |
| SelectDistinctLikeOrderByOrdinalMatrix  |     14,452.7000 μs |     2,772.3445 μs |       429.0234 μs |     14,514.8500 μs |         - |       27608 B |
| JoinTypedExpressionMatrix               |     10,136.4500 μs |     1,743.1126 μs |       452.6808 μs |     10,125.9500 μs |         - |       62080 B |
| JoinNullAggregateMatrix                 |     27,992.5200 μs |     6,306.2341 μs |     1,637.7090 μs |     28,561.5000 μs |         - |       66240 B |
| JoinCastNullMatrix                      |     13,297.7250 μs |     1,870.2490 μs |       289.4231 μs |     13,325.3500 μs |         - |       72384 B |
| JoinCastTextComparisonMatrix            |     10,609.3200 μs |     1,203.2465 μs |       312.4793 μs |     10,482.3000 μs |         - |       73264 B |
| JoinHavingCastMatrix                    |     28,479.6900 μs |     7,319.7132 μs |     1,900.9063 μs |     28,968.6500 μs |         - |       37688 B |
| JoinLengthNumericMatrix                 |     15,162.1000 μs |     5,830.4542 μs |     1,514.1505 μs |     15,768.2000 μs |         - |       80848 B |
| JoinTextCaseLengthMatrix                |      8,373.9600 μs |     2,515.4830 μs |       653.2630 μs |      8,334.5000 μs |         - |       84192 B |
| JoinDistinctCaseMatrix                  |     24,098.3750 μs |     3,114.9706 μs |       482.0452 μs |     23,976.0500 μs |         - |       46368 B |
| JoinDistinctHavingMatrix                |     11,285.0750 μs |     2,797.9594 μs |       432.9873 μs |     11,423.7000 μs |         - |       38096 B |
| SelectJoinTypedExpressionMatrix         |     16,466.8250 μs |     6,890.9642 μs |     1,066.3843 μs |     16,678.8500 μs |         - |       62080 B |
| SelectJoinNullAggregateMatrix           |     14,040.6250 μs |     7,180.0488 μs |     1,111.1205 μs |     14,029.1500 μs |         - |       66240 B |
| SelectJoinCastNullMatrix                |     10,491.0250 μs |     1,014.8141 μs |       157.0436 μs |     10,505.3500 μs |         - |       72384 B |
| SelectJoinCastTextComparisonMatrix      |     24,869.1000 μs |     7,093.2407 μs |     1,097.6868 μs |     25,162.7500 μs |         - |       73336 B |
| SelectJoinHavingCastMatrix              |      9,779.1250 μs |     2,270.3063 μs |       351.3324 μs |      9,860.8500 μs |         - |       37688 B |
| SelectJoinLengthNumericMatrix           |     19,730.4500 μs |     7,047.8771 μs |     1,830.3113 μs |     18,440.3500 μs |         - |       80848 B |
| SelectJoinTextCaseLengthMatrix          |     16,771.0300 μs |     2,832.0653 μs |       735.4784 μs |     17,074.5500 μs |         - |       84192 B |
| SelectJoinDistinctCaseMatrix            |     10,975.8200 μs |     2,753.6626 μs |       715.1174 μs |     11,065.6000 μs |         - |       46368 B |
| SelectJoinDistinctHavingMatrix          |      8,621.1800 μs |     2,167.7075 μs |       562.9468 μs |      8,399.6000 μs |         - |       38096 B |
| SelectJoinTemporalMatrix                |     39,982.9800 μs |    27,090.1198 μs |     7,035.2181 μs |     43,279.1000 μs |         - |       51480 B |
| SelectJoinWindowMatrix                  |      9,785.3500 μs |     3,610.5220 μs |       937.6411 μs |      9,774.4500 μs |         - |       41832 B |
| SelectJoinWindowTemporalMatrix          |     22,958.4900 μs |    14,413.0098 μs |     3,743.0129 μs |     24,214.6500 μs |         - |       55336 B |
| SelectJoinWindowAggregateTemporalMatrix |     16,506.7300 μs |     3,394.2774 μs |       881.4831 μs |     16,420.1500 μs |         - |       64520 B |
| StringSplitProjection                   |          6.3200 μs |         7.8415 μs |         2.0364 μs |          7.0000 μs |         - |             - |
| SelectStringSplitFunction               |          7.9400 μs |         9.8872 μs |         2.5677 μs |          8.7000 μs |         - |             - |
| ForJsonPathProjection                   |          7.5200 μs |         8.0468 μs |         2.0897 μs |          8.0000 μs |         - |             - |
| SelectForJsonPath                       |          7.2800 μs |        11.5949 μs |         3.0111 μs |          7.9000 μs |         - |             - |
| JoinWindowTemporalMatrix                |     12,236.3400 μs |     2,258.0609 μs |       586.4112 μs |     12,272.7000 μs |         - |       55336 B |
| JoinTemporalMatrix                      |     13,299.1600 μs |     2,644.0458 μs |       686.6503 μs |     13,188.9000 μs |         - |       51480 B |
| JoinWindowMatrix                        |     13,401.5800 μs |     1,654.4312 μs |       429.6505 μs |     13,364.4000 μs |         - |       41832 B |
| JoinWindowAggregateTemporalMatrix       |     11,545.6000 μs |       726.1070 μs |       112.3659 μs |     11,558.8000 μs |         - |       64520 B |
| ApplyTemporalComposite                  |     51,690.2300 μs |    32,707.9376 μs |     8,494.1475 μs |     54,467.2500 μs |         - |       87264 B |
| SelectApplyTemporalComposite            |     34,499.7000 μs |     7,388.8162 μs |     1,143.4275 μs |     34,788.7000 μs |         - |       87264 B |
| ApplyWindowTemporalComposite            |     45,914.1500 μs |     9,735.1542 μs |     1,506.5259 μs |     45,557.3500 μs |         - |      132536 B |
| SelectApplyWindowTemporalComposite      |     44,299.2400 μs |     8,048.8697 μs |     2,090.2659 μs |     44,298.9000 μs |         - |      132536 B |
| PartitionPruningSelect                  |     11,075.8500 μs |     4,608.9349 μs |     1,196.9258 μs |     11,134.2500 μs |         - |       17192 B |
| SelectPartitionPruning                  |     22,248.4600 μs |     7,930.6443 μs |     2,059.5631 μs |     22,656.6000 μs |         - |       17192 B |
| WindowLead                              |     10,514.7800 μs |     1,872.8089 μs |       486.3625 μs |     10,359.1000 μs |         - |       16352 B |
| WindowRankDenseRank                     |        359.6250 μs |     1,107.8670 μs |       171.4436 μs |        378.5500 μs |         - |       46136 B |
| WindowFirstLastValue                    |        264.0000 μs |       192.8360 μs |        29.8416 μs |        275.1000 μs |         - |        8984 B |
| WindowNtile                             |        375.2750 μs |       122.1998 μs |        18.9106 μs |        369.1500 μs |         - |        7008 B |
| WindowPercentRankCumeDist               |        274.6000 μs |        91.9054 μs |        23.8676 μs |        274.1000 μs |         - |       30840 B |
| WindowNthValue                          |        268.9500 μs |       170.7581 μs |        44.3453 μs |        263.6500 μs |         - |        5104 B |
| SelectWindowRankDenseRank               |        309.8400 μs |       339.3926 μs |        88.1392 μs |        272.6000 μs |         - |       10760 B |
| SelectWindowFirstLastValue              |        215.9000 μs |       246.2670 μs |        63.9547 μs |        250.3000 μs |         - |        5560 B |
| SelectWindowNtile                       |        221.3600 μs |       115.3628 μs |        29.9594 μs |        215.6000 μs |         - |        6584 B |
| SelectWindowPercentRankCumeDist         |        264.0750 μs |       394.6512 μs |        61.0727 μs |        289.6500 μs |         - |       57080 B |
| SelectWindowNthValue                    |        230.7500 μs |       153.2227 μs |        23.7114 μs |        236.8500 μs |         - |        5112 B |
| InsertBatch10                           |  1,292,339.6700 μs | 1,497,072.8767 μs |   388,785.0728 μs |  1,165,174.0500 μs |         - |      189600 B |
| BatchInsert10                           |    552,833.9200 μs |    68,519.0763 μs |    17,794.1866 μs |    549,689.3000 μs |         - |       62120 B |
| BatchInsert100                          |    603,259.8200 μs |   210,002.5650 μs |    54,536.9994 μs |    597,727.8000 μs |         - |      111616 B |
| BatchMixedReadWrite                     |    727,582.8000 μs |   452,265.5530 μs |    69,988.5948 μs |    747,200.7500 μs |         - |       69664 B |
| BatchScalar                             |    686,285.7500 μs |   587,652.2488 μs |   152,611.4232 μs |    624,466.9500 μs |         - |       81272 B |
| BatchNonQuery                           |    598,114.4500 μs |    71,951.2964 μs |    11,134.5427 μs |    600,954.9500 μs |         - |       78048 B |
| BatchReaderMultiResult                  |    717,130.7750 μs |   311,624.7524 μs |    48,224.2753 μs |    732,704.0000 μs |         - |       89016 B |
| BatchTransactionControl                 |    557,396.8900 μs |   157,474.9223 μs |    40,895.7373 μs |    569,669.0500 μs |         - |       50416 B |
| ParseMultiStatementBatch                |         12.2400 μs |        27.5013 μs |         7.1420 μs |         11.2000 μs |         - |        2488 B |
| RowCountInBatch                         |    748,450.8600 μs |   855,865.0088 μs |   222,265.4254 μs |    640,205.4000 μs |         - |       73280 B |
| BatchRowCountInBatch                    |    631,527.5000 μs |    91,303.9002 μs |    14,129.3796 μs |    631,301.4500 μs |         - |       73280 B |
| RowCountAfterInsert                     |    689,743.5500 μs |   629,101.7550 μs |    97,354.1928 μs |    706,585.2000 μs |         - |       44608 B |
| RowCountAfterUpdate                     |    645,383.6400 μs |   181,688.8764 μs |    47,184.0243 μs |    654,793.2000 μs |         - |       71600 B |
| RowCountAfterSelect                     |     13,678.3800 μs |     5,657.4982 μs |     1,469.2343 μs |     13,797.0000 μs |         - |       23944 B |
| ConnectionOpen                          |    224,448.1250 μs |    57,160.1996 μs |     8,845.6041 μs |    225,129.6500 μs |         - |      152552 B |
| CreateSchema                            |    717,753.5400 μs |   900,462.4315 μs |   233,847.2344 μs |    584,966.7000 μs |         - |       27848 B |
| CreateTable                             |    775,727.3200 μs | 1,010,291.8114 μs |   262,369.5757 μs |    629,223.3000 μs |         - |       27776 B |
| InsertSingle                            |    734,146.4600 μs |   370,561.6723 μs |    96,233.6897 μs |    693,383.1000 μs |         - |       59952 B |
| InsertCustomStartId                     |    655,314.2250 μs |   254,231.6305 μs |    39,342.6262 μs |    659,290.0000 μs |         - |      103184 B |
| InsertDefaultColumns                    |    571,893.6250 μs |    48,415.4134 μs |     7,492.3388 μs |    571,175.9500 μs |         - |       77312 B |
| InsertNullableColumns                   |    355,315.0800 μs |    62,036.4279 μs |    16,110.6633 μs |    359,855.5000 μs |         - |       73616 B |
| InsertNotNullWithoutDefault             |    427,265.9400 μs |   219,702.4130 μs |    57,056.0191 μs |    429,438.6000 μs |         - |       54968 B |
| CheckConstraintsValidInsert             |    439,543.0000 μs |    80,039.5295 μs |    20,786.0117 μs |    433,979.0000 μs |         - |       74848 B |
| CheckConstraintsInvalidInsert           |    418,823.0000 μs |    26,466.2369 μs |     6,873.1977 μs |    421,159.3000 μs |         - |       78952 B |
| CheckConstraintsInvalidUpdate           |    511,941.0600 μs |   268,099.6589 μs |    69,624.6302 μs |    497,519.9000 μs |         - |      100872 B |
| InsertBatch100                          |  2,679,836.2000 μs | 1,406,721.1468 μs |   217,691.6542 μs |  2,686,364.0500 μs |         - |     1487200 B |
| InsertBatch100Parallel                  | 25,236,620.0600 μs | 6,699,064.2332 μs | 1,739,725.7114 μs | 25,405,102.1000 μs | 1000.0000 |    17653616 B |
| SelectByPk                              |      9,430.4100 μs |     1,036.9134 μs |       269.2831 μs |      9,563.0500 μs |         - |       14504 B |
| SelectJoin                              |     19,881.2750 μs |     3,699.3958 μs |       572.4856 μs |     20,059.2500 μs |         - |       16456 B |
| SelectJoinCount                         |     19,251.6800 μs |     4,145.6242 μs |     1,076.6055 μs |     19,033.9000 μs |         - |       16456 B |
| AllRowsCount                            |     42,068.2400 μs |     3,041.5758 μs |       789.8876 μs |     42,106.8000 μs |         - |       50904 B |
| SelectAllRowsCount                      |     38,470.0500 μs |     7,245.9171 μs |     1,121.3137 μs |     38,370.1500 μs |         - |       50904 B |
| AllRowsSnapshot                         |     61,389.8200 μs |    50,120.5726 μs |    13,016.1536 μs |     53,906.0000 μs |         - |       41928 B |
| SelectAllRowsSnapshot                   |     51,727.1750 μs |    12,839.4991 μs |     1,986.9267 μs |     51,123.6000 μs |         - |       41928 B |
| UpdateByPk                              |    943,683.3600 μs | 1,020,284.3926 μs |   264,964.6173 μs |    801,785.3000 μs |         - |       87248 B |
| UpdateDeleteRoundTrip                   |    768,575.7700 μs |   351,185.6205 μs |    91,201.7906 μs |    728,300.6500 μs |         - |      134160 B |
| ParameterUpdateDeleteRoundTrip          |    692,723.4100 μs |   229,593.7131 μs |    59,624.7583 μs |    699,606.8500 μs |         - |      134160 B |
| DeleteByPk                              |    958,377.7400 μs | 1,220,504.8539 μs |   316,961.2354 μs |    766,864.7000 μs |         - |       87120 B |
| ParameterProjection                     |          0.3400 μs |         1.5306 μs |         0.3975 μs |          0.2000 μs |         - |             - |
| ParameterInsertSingle                   |    770,272.4800 μs |   874,477.0080 μs |   227,098.9025 μs |    626,834.3000 μs |         - |       71280 B |
| ParameterInsertRoundTrip                |    766,112.2200 μs |   343,900.1399 μs |    89,309.7744 μs |    753,602.3000 μs |         - |      198896 B |
| ParameterInsertNullRoundTrip            |    602,501.2800 μs |   118,846.8620 μs |    30,864.1527 μs |    617,296.2000 μs |         - |       94728 B |
| ParameterSelectByNameMatrix             |     35,299.8750 μs |    93,538.9456 μs |    14,475.2553 μs |     41,611.6000 μs |         - |       23432 B |
| ParameterSelectByIdMatrix               |     12,115.1600 μs |     4,518.1803 μs |     1,173.3571 μs |     12,424.1000 μs |         - |       23200 B |
| ParameterRoundTripMatrix                |    889,429.9800 μs | 1,013,724.5755 μs |   263,261.0536 μs |    877,409.6000 μs |         - |       94392 B |
| ParameterTypeMatrix                     |          0.5200 μs |         1.1993 μs |         0.3114 μs |          0.6000 μs |         - |             - |
| ParameterDateCurrencyMatrix             |    664,881.6750 μs |   468,427.5515 μs |    72,489.6820 μs |    658,900.1000 μs |         - |       62704 B |
| SelectParameterByName                   |      9,440.5250 μs |       936.8074 μs |       144.9720 μs |      9,482.8000 μs |         - |       23432 B |
| SelectParameterById                     |     27,071.0800 μs |    38,134.2940 μs |     9,903.3551 μs |     29,597.2000 μs |         - |       23200 B |
| SelectParameterRoundTripMatrix          |    591,108.2200 μs |   127,916.8636 μs |    33,219.6033 μs |    595,404.1000 μs |         - |       94392 B |
| SelectParameterTypeMatrix               |          0.5000 μs |         3.0320 μs |         0.7874 μs |          0.0000 μs |         - |             - |
| SelectParameterDateCurrencyMatrix       |    693,295.7250 μs |   182,605.5468 μs |    28,258.4104 μs |    698,871.4000 μs |         - |       62704 B |
| TypedFieldStorageMatrix                 |          0.5800 μs |         1.2887 μs |         0.3347 μs |          0.7000 μs |         - |             - |
| TypedFieldFunctionMatrix                |    617,122.9200 μs |   153,275.2579 μs |    39,805.0978 μs |    599,003.1000 μs |         - |      165144 B |
| TypedFieldCalculationMatrix             |  1,025,985.9500 μs | 1,266,622.9129 μs |   328,937.9489 μs |  1,036,217.7500 μs |         - |      158336 B |
| TypedFieldAndFunctionBlend              |    823,788.6600 μs |   365,601.4350 μs |    94,945.5319 μs |    775,815.5000 μs |         - |      272488 B |
| TypedFieldCompoundPredicateMatrix       |    684,479.1000 μs |   355,545.1672 μs |    55,021.0081 μs |    687,673.7000 μs |         - |       89624 B |
| TypedFieldCastCalculationMatrix         |    759,617.9800 μs |   120,793.9143 μs |    31,369.7960 μs |    775,919.0000 μs |         - |      163784 B |
| CastCalculationMatrix                   |    670,673.0600 μs |   198,497.1852 μs |    51,549.0888 μs |    657,997.8000 μs |         - |      163784 B |
| TypedFieldNullComparisonMatrix          |    610,442.6600 μs |    41,826.4609 μs |    10,862.1991 μs |    606,906.3000 μs |         - |      149696 B |
| NullComparisonMatrix                    |  1,009,186.6500 μs | 1,393,584.5434 μs |   361,909.4812 μs |    941,478.7500 μs |         - |      149696 B |
| TypedFieldTextLengthMatrix              |    855,271.2400 μs |   884,474.4033 μs |   229,695.1943 μs |    748,131.8000 μs |         - |      153952 B |
| TextLengthMatrix                        |    751,558.4750 μs |   308,161.1291 μs |    47,688.2758 μs |    750,397.6500 μs |         - |      153952 B |
| TypedFieldTextCaseMatrix                |    769,051.9000 μs |   450,956.1340 μs |    69,785.9608 μs |    768,668.4000 μs |         - |      171424 B |
| TextCaseMatrix                          |    650,683.7750 μs |   204,454.3487 μs |    31,639.5367 μs |    658,203.7000 μs |         - |      171208 B |
| TypedFieldPredicateMatrix               |    667,957.2500 μs |   547,837.8187 μs |    84,778.5087 μs |    640,352.8000 μs |         - |      133808 B |
| StoredProcedureCall                     |          4.1500 μs |         8.9107 μs |         2.3141 μs |          4.1500 μs |         - |             - |
| SequenceNextValue                       |    117,446.6800 μs |    47,713.0670 μs |    12,390.9320 μs |    115,755.9000 μs |         - |       58056 B |
| SequenceNextValues                      |    102,271.4200 μs |    24,052.3439 μs |     6,246.3173 μs |    102,868.2000 μs |         - |       58056 B |
| SequenceCurrentValue                    |    118,709.0400 μs |    20,946.3100 μs |     5,439.6902 μs |    115,624.5000 μs |         - |       71648 B |
| SequenceInsertRoundTrip                 |      1,635.3750 μs |       447.6905 μs |        69.2806 μs |      1,652.0000 μs |         - |       27672 B |
| SequenceInsertExpression                |      1,698.0250 μs |       638.4429 μs |        98.7997 μs |      1,699.5000 μs |         - |       24736 B |
| SequenceSelectProjection                |     93,798.4900 μs |    22,981.3289 μs |     5,968.1782 μs |     93,779.9500 μs |         - |       42384 B |
| SequenceExpressionFilter                |  1,068,029.9600 μs | 1,121,637.7043 μs |   291,285.7505 μs |    939,897.3000 μs |         - |      100928 B |
| SequenceCaseWhereMatrix                 |     99,112.6700 μs |    19,305.3754 μs |     5,013.5447 μs |    101,001.5500 μs |         - |       78248 B |
| SequenceTemporalMatrix                  |     99,290.7600 μs |    17,059.9865 μs |     4,430.4243 μs |    100,504.2000 μs |         - |       77440 B |
| SequenceJoinAggregate                   |        985.2800 μs |       382.9058 μs |        99.4394 μs |        959.3000 μs |         - |       22104 B |
| ExecutionPlan                           |     19,598.7250 μs |     4,334.2997 μs |       670.7377 μs |     19,637.7500 μs |         - |       15264 B |
| ExecutionPlanSelect                     |      8,942.3000 μs |       754.6900 μs |       116.7891 μs |      8,937.1500 μs |         - |       15264 B |
| ExecutionPlanJoin                       |     25,669.3600 μs |    34,517.4080 μs |     8,964.0613 μs |     27,862.7000 μs |         - |       16448 B |
| ExecutionPlanDml                        |     18,278.9000 μs |     6,013.5522 μs |     1,561.7004 μs |     18,060.4000 μs |         - |       14080 B |
| DebugTraceSelect                        |      8,622.0400 μs |     2,523.1833 μs |       655.2627 μs |      8,672.3000 μs |         - |       16424 B |
| DebugTraceBatch                         |     75,292.9900 μs |    62,748.9991 μs |    16,295.7158 μs |     75,962.0500 μs |         - |       54560 B |
| DebugTraceJson                          |        101.1100 μs |        97.8358 μs |        25.4076 μs |        104.6500 μs |         - |         968 B |
| LastExecutionPlansHistory               |     54,371.1600 μs |    69,591.5208 μs |    18,072.6970 μs |     60,429.7000 μs |         - |       31616 B |
| ParseStringAggregateWithinGroup         |         12.3500 μs |        31.4299 μs |         4.8638 μs |         12.5500 μs |         - |        1144 B |
| Upsert                                  |    756,495.5200 μs |   805,133.2938 μs |   209,090.5600 μs |    657,237.8000 μs |         - |       88424 B |
| MergeInsertThenUpdate                   |          7.3000 μs |         3.5590 μs |         0.5508 μs |          7.2500 μs |         - |             - |
| UpsertInsertThenUpdate                  |    977,413.1400 μs | 1,140,781.6940 μs |   296,257.3839 μs |    890,073.0000 μs |         - |       93832 B |
| StringAggregate                         |     21,227.3400 μs |     3,925.8878 μs |     1,019.5406 μs |     21,385.1000 μs |         - |       21512 B |
| DateScalar                              |      9,092.3900 μs |     1,132.4797 μs |       294.1014 μs |      9,033.2500 μs |         - |       15824 B |
| ScalarTemporalMatrix                    |     98,571.1300 μs |    42,979.8865 μs |    11,161.7401 μs |    101,041.4500 μs |         - |       79768 B |
| MathFunctions                           |      8,643.9250 μs |     3,431.9146 μs |       531.0926 μs |      8,829.6000 μs |         - |       70960 B |
| MathLogBaseFunction                     |      7,311.2250 μs |     1,133.7070 μs |       175.4424 μs |      7,373.7500 μs |         - |       70752 B |
| MathLog2Function                        |          6.9800 μs |        11.1914 μs |         2.9064 μs |          8.3000 μs |         - |             - |
| MathPiFunction                          |     16,493.2800 μs |     4,400.9755 μs |     1,142.9194 μs |     16,387.8000 μs |         - |       70640 B |
| MathRandFunction                        |      8,465.9000 μs |     2,828.1606 μs |       437.6610 μs |      8,314.9500 μs |         - |       70592 B |
| MathRemainderFunction                   |          7.8250 μs |        11.5279 μs |         1.7840 μs |          8.1000 μs |         - |             - |
| MathTruncFunction                       |          8.7250 μs |         5.8367 μs |         0.9032 μs |          8.5000 μs |         - |             - |
| MathCotFunction                         |      9,169.9100 μs |     1,789.3071 μs |       464.6774 μs |      9,084.8500 μs |         - |       70696 B |
| MySqlUtilityMathFunctions               |          4.9500 μs |        19.2960 μs |         2.9861 μs |          4.6000 μs |         - |             - |
| GreatestLeastModFunctions               |      9,605.0750 μs |     6,310.7489 μs |       976.5954 μs |      9,235.0000 μs |         - |       70656 B |
| Db2AliasMathFunctions                   |          6.5800 μs |        11.7284 μs |         3.0458 μs |          7.1000 μs |         - |             - |
| FirebirdAliasMathFunctions              |      7,478.5200 μs |     1,299.8080 μs |       337.5560 μs |      7,259.5000 μs |         - |       70776 B |
| MathTranscendentalFunctions             |     86,186.2900 μs |    30,701.0290 μs |     7,972.9598 μs |     88,733.2500 μs |         - |      124768 B |
| SqlServerMetadataFunctions              |        749.5200 μs |       262.6529 μs |        68.2101 μs |        716.7000 μs |         - |       24648 B |
| ScopeIdentity                           |        184.8700 μs |       193.6027 μs |        50.2780 μs |        153.1500 μs |         - |       24232 B |
| SqlServerSystemFunctions                |        160.3000 μs |        52.8581 μs |         8.1799 μs |        157.1000 μs |         - |       24568 B |
| SqlServerSpecialFunctions               |        266.4200 μs |       273.4164 μs |        71.0054 μs |        285.2000 μs |         - |       24304 B |
| SqlServerContextFunctions               |        282.5800 μs |       199.4428 μs |        51.7947 μs |        295.9000 μs |         - |       24336 B |
| SqlServerTransactionStateFunctions      |        263.1000 μs |       251.6970 μs |        65.3649 μs |        244.3000 μs |         - |       24384 B |
| SqlServerSessionFunctions               |        279.8800 μs |       248.1725 μs |        64.4496 μs |        264.8000 μs |         - |       24400 B |
| StringBasicFunctions                    |        286.1900 μs |       202.9601 μs |        52.7081 μs |        303.3500 μs |         - |       24264 B |
| StringUtilityFunctions                  |        256.0100 μs |        93.7126 μs |        24.3369 μs |        244.8500 μs |         - |       24352 B |
| StringMetadataFunctions                 |        266.9300 μs |       224.4637 μs |        58.2925 μs |        243.2500 μs |         - |       24312 B |
| StringEscape                            |          4.9500 μs |        13.9290 μs |         3.6173 μs |          7.3500 μs |         - |             - |
| Translate                               |          8.0800 μs |        11.4501 μs |         2.9736 μs |          8.1000 μs |         - |             - |
| FormatMessage                           |          8.3600 μs |        12.7874 μs |         3.3208 μs |          8.1000 μs |         - |             - |
| IsJson                                  |          3.7750 μs |        11.8377 μs |         1.8319 μs |          4.4500 μs |         - |             - |
| Format                                  |          6.5750 μs |         3.2685 μs |         0.5058 μs |          6.5500 μs |         - |             - |
| ParseFamily                             |        223.9250 μs |       116.5792 μs |        18.0408 μs |        229.9000 μs |         - |       24224 B |
| Soundex                                 |        231.5000 μs |       168.4147 μs |        43.7368 μs |        227.9000 μs |         - |       24184 B |
| Compression                             |        540.0600 μs |       374.9855 μs |        97.3825 μs |        551.8000 μs |         - |       24224 B |
| ApproxCountDistinct                     |        170.8000 μs |       160.6572 μs |        24.8619 μs |        163.1500 μs |         - |       24304 B |
| PercentileAggregateFunctions            |          7.1200 μs |         9.1504 μs |         2.3763 μs |          7.2000 μs |         - |             - |
| SqlServerAggregateFunctions             |        199.4250 μs |       179.1579 μs |        27.7249 μs |        200.7000 μs |         - |       24416 B |
| StringAggregateOrdered                  |     12,862.2750 μs |     1,271.6480 μs |       196.7889 μs |     12,946.4500 μs |         - |       21152 B |
| StringAggregateDistinct                 |     10,233.8250 μs |     2,649.6603 μs |       410.0379 μs |     10,229.6500 μs |         - |       21776 B |
| StringAggregateCustomSeparator          |     14,786.1000 μs |    20,749.0749 μs |     3,210.9423 μs |     14,346.8500 μs |         - |       21512 B |
| StringAggregateLargeGroup               |     11,391.8000 μs |     2,947.6291 μs |       456.1489 μs |     11,564.8000 μs |         - |       21592 B |
| StringAggregateSummaryMatrix            |    117,208.3200 μs |   151,211.8448 μs |    39,269.2360 μs |    134,000.6000 μs |         - |       68960 B |
| StringAggregateGroupCaseMatrix          |     12,571.5800 μs |     2,498.3286 μs |       648.8080 μs |     12,832.9000 μs |         - |      511920 B |
| StringAggregationSummaryMatrix          |     58,063.9250 μs |    15,826.6490 μs |     2,449.1914 μs |     58,903.0000 μs |         - |       68392 B |
| StringAggregationGroupCaseMatrix        |     13,347.1200 μs |     2,990.4835 μs |       776.6191 μs |     12,903.0000 μs |         - |      512000 B |
| StringAggregationVariants               |     82,746.2400 μs |    34,855.7476 μs |     9,051.9270 μs |     82,368.7000 μs |         - |      108184 B |
| ExecuteBlockSqlState23000               |    575,123.7250 μs |   109,566.1960 μs |    16,955.4901 μs |    579,693.3000 μs |         - |      235536 B |
| SequenceNextValue                       |     97,357.6250 μs |     7,076.4043 μs |     1,095.0814 μs |     97,308.6500 μs |         - |       58056 B |
| ParseJsonExtract                        |         11.2000 μs |        18.2001 μs |         4.7265 μs |          9.1000 μs |         - |         800 B |
| JsonInsertCast                          |          0.7000 μs |         1.7004 μs |         0.4416 μs |          0.7000 μs |         - |             - |
| JsonInsertCastReturnsNull               |        365.8250 μs |       167.0033 μs |        25.8439 μs |        376.5500 μs |         - |       24264 B |
| JsonScalarRead                          |          0.7700 μs |         1.2596 μs |         0.3271 μs |          0.7500 μs |         - |             - |
| JsonPathRead                            |          1.2500 μs |         2.8657 μs |         0.4435 μs |          1.4000 μs |         - |             - |
| JsonMissingPathRead                     |         10.9200 μs |         6.4629 μs |         1.6784 μs |         11.7000 μs |         - |             - |
| JsonMissingPathReturnsNull              |          5.4000 μs |        10.0248 μs |         1.5513 μs |          5.1500 μs |         - |             - |
| JsonQueryRootFragment                   |          3.9000 μs |         8.1457 μs |         2.1154 μs |          5.2000 μs |         - |             - |
| JsonModifyReplace                       |          4.9200 μs |         3.1093 μs |         0.8075 μs |          5.2000 μs |         - |             - |
| JsonTypedFieldMatrix                    |          5.2500 μs |        12.9347 μs |         2.0017 μs |          6.2000 μs |         - |             - |
| JsonEachFromArray                       |          5.5250 μs |        15.7614 μs |         2.4391 μs |          6.3000 μs |         - |             - |
| JsonEachFromObject                      |          5.2400 μs |         8.6000 μs |         2.2334 μs |          6.0000 μs |         - |             - |
| JsonTreeStructure                       |          7.4800 μs |         7.1699 μs |         1.8620 μs |          6.9000 μs |         - |             - |
| OpenJsonArray                           |          8.8600 μs |        18.6281 μs |         4.8377 μs |          7.9000 μs |         - |             - |
| CreateTableWithFK                       |  1,270,638.9000 μs |   136,884.9549 μs |    21,183.0983 μs |  1,268,923.6500 μs |         - |       81512 B |
| CreateTableWithFKInsert                 |  1,317,462.0700 μs |   160,837.7889 μs |    41,769.0631 μs |  1,304,278.2500 μs |         - |       81624 B |
| InsertInTableWithFK                     |  1,300,652.1000 μs |   142,537.7113 μs |    37,016.5911 μs |  1,311,165.4000 μs |         - |       81624 B |
| DropTable                               |    571,147.5400 μs |   108,608.6043 μs |    28,205.3097 μs |    566,773.5000 μs |         - |       27672 B |
| TempTableCreateAndUse                   |    219,035.6200 μs |    48,834.0528 μs |    12,682.0485 μs |    210,949.4000 μs |         - |       77560 B |
| TempTableCrossConnectionIsolation       |    373,451.0400 μs |   347,505.7810 μs |    90,246.1480 μs |    340,275.1000 μs |         - |      202864 B |
| ResetVolatileData                       |    510,937.9800 μs |   151,121.7573 μs |    39,245.8405 μs |    519,954.2000 μs |         - |      294384 B |
| ResetAllVolatileData                    |    540,014.7250 μs |   225,411.4005 μs |    34,882.6637 μs |    555,889.8500 μs |         - |      294464 B |
| ConnectionReopenAfterClose              |    418,940.7250 μs |    68,301.2367 μs |    10,569.6920 μs |    416,531.6500 μs |         - |      293368 B |
| FluentSchemaBuild                       |          6.1000 μs |        12.6046 μs |         3.2734 μs |          7.5000 μs |         - |         216 B |
| FluentSeed100                           |         23.2500 μs |        12.5469 μs |         1.9416 μs |         23.3000 μs |         - |        8040 B |
| FluentSeed1000                          |        120.0600 μs |       202.9860 μs |        52.7148 μs |         99.3000 μs |         - |       80040 B |
| FluentScenarioCompose                   |         24.4800 μs |        27.7212 μs |         7.1991 μs |         25.1000 μs |         - |        1320 B |
| SchemaSnapshotExport                    |         15.2250 μs |        40.3599 μs |         6.2457 μs |         16.6000 μs |         - |         192 B |
| SchemaSnapshotToJson                    |         44.8500 μs |        24.0796 μs |         6.2534 μs |         42.4500 μs |         - |         288 B |
| SchemaSnapshotLoadJson                  |         16.3600 μs |        21.6538 μs |         5.6234 μs |         16.6000 μs |         - |         408 B |
| SchemaSnapshotApply                     |         32.7300 μs |        49.9957 μs |        12.9837 μs |         35.0500 μs |         - |         192 B |
| SchemaSnapshotRoundTrip                 |         46.0500 μs |        58.3085 μs |         9.0233 μs |         48.0000 μs |         - |        1040 B |
| SchemaSnapshotCompare                   |        182.2200 μs |       103.9682 μs |        27.0002 μs |        192.5000 μs |         - |        4816 B |
| TemporalCurrentTimestamp                |      9,003.6250 μs |     4,202.2825 μs |       650.3079 μs |      8,997.1500 μs |         - |       15824 B |
| TemporalDateAdd                         |      9,235.0900 μs |     1,092.2102 μs |       283.6435 μs |      9,150.0500 μs |         - |       15840 B |
| TemporalNowWhere                        |     11,277.1400 μs |     3,092.8858 μs |       803.2126 μs |     11,626.2000 μs |         - |       16120 B |
| TemporalNowOrderBy                      |      8,015.6250 μs |     1,899.2264 μs |       293.9074 μs |      8,113.6500 μs |         - |       16160 B |
| TemporalFieldMatrix                     |    607,194.6200 μs |    95,516.9939 μs |    24,805.4600 μs |    602,461.6000 μs |         - |      149384 B |
| TemporalComparisonMatrix                |    945,927.9300 μs | 1,092,692.5011 μs |   283,768.7732 μs |    865,063.1500 μs |         - |      128264 B |
| TemporalArithmeticMatrix                |    693,443.6250 μs |   451,013.6410 μs |    69,794.8601 μs |    670,567.7000 μs |         - |      137424 B |
| TemporalDateTrunc                       |          5.4600 μs |        12.2636 μs |         3.1848 μs |          7.1000 μs |         - |             - |
| TemporalTimeZoneOffset                  |          6.3400 μs |        22.8629 μs |         5.9374 μs |          3.4000 μs |         - |             - |
| TemporalFromParts                       |          8.2000 μs |        12.2406 μs |         3.1788 μs |          8.6000 μs |         - |             - |
| TemporalEndOfMonth                      |          5.8300 μs |        14.5292 μs |         3.7732 μs |          7.1500 μs |         - |             - |
| TemporalDateDiffBig                     |          9.2600 μs |        15.4760 μs |         4.0191 μs |         10.7000 μs |         - |             - |
| SavepointCreate                         |      7,465.8000 μs |       521.6585 μs |        80.7272 μs |      7,461.0000 μs |         - |        5296 B |
| RollbackToSavepoint                     |    928,524.5600 μs | 1,142,996.3498 μs |   296,832.5230 μs |    753,368.7000 μs |         - |       58104 B |
| ReleaseSavepoint                        |      9,056.2800 μs |     1,473.2094 μs |       382.5878 μs |      9,025.0000 μs |         - |        8944 B |
| NestedSavepointFlow                     |    658,927.9600 μs |   233,746.4395 μs |    60,703.2082 μs |    664,519.6000 μs |         - |       69976 B |
| TransactionCommit                       |    840,740.0700 μs |   919,035.8862 μs |   238,670.7017 μs |    854,204.1500 μs |         - |       46088 B |
| TransactionRollback                     |    685,335.3800 μs |   443,318.9756 μs |   115,128.5304 μs |    626,185.8000 μs |         - |       46088 B |
| TransactionalUpdateDeleteCommit         |    887,834.4200 μs |   962,034.6047 μs |   249,837.3323 μs |    761,779.3000 μs |         - |      107600 B |
| ParameterTransactionCommit              |    769,875.8500 μs |   347,341.7103 μs |    53,751.5141 μs |    762,591.7000 μs |         - |      189920 B |
| ParameterTransactionRollback            |    910,208.1500 μs |   424,542.0858 μs |   110,252.2317 μs |    867,068.7500 μs |         - |      121808 B |
| TempTableRollback                       |     23,055.5400 μs |     3,383.9410 μs |       878.7987 μs |     22,677.8000 μs |         - |       34184 B |
