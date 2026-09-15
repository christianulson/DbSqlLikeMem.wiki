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
| Method                                  | Mean [μs]         | Error [μs]      | StdDev [μs]     | Median [μs]       | Gen0      | Allocated [B] |
|---------------------------------------- |------------------:|----------------:|----------------:|------------------:|----------:|--------------:|
| CteSimple                               |     6,746.8000 μs |   1,097.1133 μs |     284.9168 μs |     6,885.4000 μs |         - |       14672 B |
| SelectCteSimple                         |    11,399.5100 μs |   1,780.4157 μs |     462.3683 μs |    11,448.3500 μs |         - |       14672 B |
| WindowRowNumber                         |     7,179.4600 μs |   1,410.1818 μs |     366.2197 μs |     7,349.8000 μs |         - |       16680 B |
| WindowLag                               |     7,492.7400 μs |   1,988.9097 μs |     516.5135 μs |     7,717.0000 μs |         - |       16336 B |
| SelectExistsPredicate                   |     6,162.1000 μs |   1,197.5749 μs |     311.0064 μs |     6,046.6000 μs |         - |       16392 B |
| SelectNotExistsPredicate                |     7,266.6000 μs |   3,236.9563 μs |     840.6273 μs |     7,785.4000 μs |         - |       15832 B |
| SelectLeftJoinAntiJoin                  |     6,136.5750 μs |     853.5895 μs |     132.0939 μs |     6,161.8500 μs |         - |       15816 B |
| SelectCorrelatedCount                   |     7,341.5600 μs |   1,401.9076 μs |     364.0709 μs |     7,323.7000 μs |         - |       17928 B |
| SelectScalarCaseMatrix                  |     7,185.4200 μs |   2,487.4976 μs |     645.9952 μs |     7,254.7000 μs |         - |       45704 B |
| GroupByHaving                           |     6,448.5800 μs |   1,815.3738 μs |     471.4468 μs |     6,246.7000 μs |         - |       15352 B |
| SelectGroupByHaving                     |     6,739.5400 μs |   1,206.8104 μs |     313.4048 μs |     6,754.3000 μs |         - |       15352 B |
| UnionAllProjection                      |     7,616.7400 μs |   2,201.5832 μs |     571.7442 μs |     7,438.2000 μs |         - |       15672 B |
| SelectUnionAllProjection                |     7,454.8600 μs |   3,738.4543 μs |     970.8647 μs |     7,556.1000 μs |         - |       15672 B |
| UnionDistinctProjection                 |     6,738.4200 μs |   1,964.9991 μs |     510.3040 μs |     6,691.7000 μs |         - |       16208 B |
| SelectUnionDistinctProjection           |     7,470.2800 μs |   1,074.2494 μs |     278.9792 μs |     7,647.6000 μs |         - |       16208 B |
| DistinctProjection                      |     7,173.3000 μs |   1,087.5213 μs |     168.2951 μs |     7,220.4500 μs |         - |       15056 B |
| SelectDistinctProjection                |     7,554.0100 μs |   1,472.1236 μs |     382.3058 μs |     7,587.2500 μs |         - |       15056 B |
| MultiJoinAggregate                      |     6,438.5250 μs |   2,656.4126 μs |     411.0828 μs |     6,271.4000 μs |         - |       19144 B |
| SelectMultiJoinAggregate                |    10,806.5600 μs |  15,901.4113 μs |   4,129.5460 μs |    12,939.3000 μs |         - |       19144 B |
| SelectScalarSubquery                    |     9,091.0600 μs |   2,684.8931 μs |     697.2582 μs |     9,058.9000 μs |         - |       16424 B |
| SelectInSubquery                        |     6,969.4700 μs |   1,189.0857 μs |     308.8018 μs |     6,924.9500 μs |         - |       16224 B |
| SelectNotInSubquery                     |     8,623.1600 μs |   5,441.4236 μs |   1,413.1204 μs |     9,188.8000 μs |         - |       15664 B |
| SelectBetweenLikeOrderByMatrix          |     5,954.1600 μs |   1,608.0540 μs |     417.6065 μs |     6,025.9000 μs |         - |       23784 B |
| CrossApplyProjection                    |     6,584.1900 μs |   2,368.5968 μs |     615.1171 μs |     6,195.4500 μs |         - |       18160 B |
| SelectCrossApplyProjection              |     6,505.1000 μs |   1,066.2918 μs |     276.9126 μs |     6,626.6000 μs |         - |       18160 B |
| OuterApplyProjection                    |     7,644.5250 μs |   2,986.2690 μs |     462.1284 μs |     7,722.9500 μs |         - |       18312 B |
| SelectOuterApplyProjection              |     7,019.0100 μs |   1,190.8819 μs |     309.2682 μs |     7,113.3500 μs |         - |       18312 B |
| PagedNameProjection                     |     7,708.9600 μs |   2,256.0059 μs |     585.8776 μs |     7,677.2000 μs |         - |       23816 B |
| SelectPagedNameProjection               |     7,878.9250 μs |   1,839.7343 μs |     284.7009 μs |     7,932.9000 μs |         - |       23816 B |
| ParseSimpleSelect                       |         5.0200 μs |       9.6589 μs |       2.5084 μs |         6.5000 μs |         - |         360 B |
| ParseComplexJoin                        |         7.4600 μs |      13.7161 μs |       3.5620 μs |         7.4000 μs |         - |        2184 B |
| ParseInsertReturning                    |         6.9400 μs |      17.4422 μs |       4.5297 μs |         6.4000 μs |         - |        1040 B |
| ParseOnConflictDoUpdate                 |         7.3200 μs |      13.4315 μs |       3.4881 μs |         8.2000 μs |         - |        1616 B |
| ParseAutoDialectTopLimitFetch           |         4.6400 μs |      14.5144 μs |       3.7694 μs |         2.9000 μs |         - |         648 B |
| PivotCount                              |     7,401.9000 μs |   2,049.2211 μs |     532.1762 μs |     7,124.6000 μs |         - |       16184 B |
| SelectPivotCount                        |     7,272.7000 μs |   3,365.0609 μs |     520.7469 μs |     7,423.8500 μs |         - |       16184 B |
| ReturningInsert                         |   244,887.7000 μs |  52,513.8194 μs |  13,637.6722 μs |   235,960.8000 μs |         - |       60320 B |
| BatchReturningInsert                    |   239,442.0000 μs |  28,198.6215 μs |   4,363.7679 μs |   240,754.3500 μs |         - |       60392 B |
| ReturningUpdate                         |   261,360.5750 μs |  23,749.3818 μs |   3,675.2431 μs |   260,286.8500 μs |         - |       87688 B |
| MergeBasic                              |   259,337.3750 μs |  60,514.0568 μs |   9,364.6173 μs |   261,469.6500 μs |         - |       88792 B |
| RelationalComposite                     |   192,228.2600 μs |  83,394.7459 μs |  21,657.3507 μs |   189,191.2000 μs |         - |      310096 B |
| SelectRelationalComposite               |   163,481.6000 μs |  54,251.6282 μs |  14,088.9756 μs |   160,608.3000 μs |         - |      310096 B |
| SelectApplyProjection                   |    26,117.3600 μs |  18,926.0314 μs |   4,915.0303 μs |    28,044.4000 μs |         - |       35992 B |
| SelectWindowFunctions                   |    33,399.6300 μs |  26,857.5660 μs |   6,974.8246 μs |    34,919.5500 μs |         - |       48824 B |
| SelectScalarSubqueryCaseMatrix          |     9,630.4200 μs |   2,083.3553 μs |     541.0408 μs |     9,478.5000 μs |         - |       45704 B |
| SelectRangeAndPivot                     |   277,911.8750 μs |  46,999.9030 μs |   7,273.2870 μs |   277,579.5000 μs |         - |      315304 B |
| InListPredicate                         |     5,727.4600 μs |   1,453.4040 μs |     377.4444 μs |     5,782.7000 μs |         - |       16024 B |
| BetweenPredicate                        |     6,140.8200 μs |   1,169.5775 μs |     303.7356 μs |     6,178.5000 μs |         - |       16576 B |
| LikePredicate                           |     6,660.2000 μs |     502.5722 μs |     130.5164 μs |     6,634.0000 μs |         - |       15376 B |
| NotLikePredicate                        |     6,754.8750 μs |     702.3605 μs |     108.6911 μs |     6,779.8000 μs |         - |       17160 B |
| NotEqualPredicate                       |     7,154.0800 μs |     607.4818 μs |     157.7611 μs |     7,159.2000 μs |         - |       17136 B |
| EqualPredicate                          |     7,820.0600 μs |   2,065.1660 μs |     536.3171 μs |     7,919.9000 μs |         - |       15368 B |
| GreaterThanPredicate                    |     7,959.1800 μs |   2,662.6577 μs |     691.4838 μs |     8,037.5000 μs |         - |       15912 B |
| LessThanPredicate                       |     9,296.6400 μs |   3,095.6764 μs |     803.9373 μs |     8,820.5000 μs |         - |       15912 B |
| GreaterThanOrEqualPredicate             |     8,674.5400 μs |   2,621.6108 μs |     680.8240 μs |     8,331.1000 μs |         - |       16504 B |
| LessThanOrEqualPredicate                |     8,058.4200 μs |   3,528.0440 μs |     916.2218 μs |     7,940.9000 μs |         - |       16504 B |
| NotInSubqueryNull                       |     7,569.3800 μs |   1,358.0531 μs |     352.6821 μs |     7,516.6000 μs |         - |       15200 B |
| SelectInListPredicate                   |     8,428.5100 μs |   3,106.9167 μs |     806.8564 μs |     8,312.8500 μs |         - |       16024 B |
| SelectBetweenPredicate                  |     8,914.5000 μs |   1,754.6312 μs |     271.5311 μs |     9,016.0000 μs |         - |       16576 B |
| SelectLikePredicate                     |     7,768.1800 μs |     971.2195 μs |     252.2226 μs |     7,813.0000 μs |         - |       15376 B |
| SelectNotLikePredicate                  |     8,695.0300 μs |   1,453.1657 μs |     377.3825 μs |     8,675.3500 μs |         - |       17160 B |
| SelectNotEqualPredicate                 |     9,867.1600 μs |   7,253.1401 μs |   1,883.6175 μs |     9,571.9000 μs |         - |       17136 B |
| SelectEqualPredicate                    |     7,663.1400 μs |   1,581.5666 μs |     410.7278 μs |     7,550.8000 μs |         - |       15368 B |
| SelectGreaterThanPredicate              |     8,559.1500 μs |     993.8140 μs |     153.7938 μs |     8,548.9000 μs |         - |       15912 B |
| SelectLessThanPredicate                 |     9,332.5800 μs |   1,097.5125 μs |     285.0205 μs |     9,222.0000 μs |         - |       15912 B |
| SelectGreaterThanOrEqualPredicate       |     9,020.9900 μs |   1,099.3866 μs |     285.5072 μs |     8,958.8500 μs |         - |       16504 B |
| SelectLessThanOrEqualPredicate          |     9,245.4600 μs |   1,863.5083 μs |     483.9472 μs |     9,322.0000 μs |         - |       16576 B |
| SelectNotInSubqueryNull                 |    10,756.7000 μs |     496.4213 μs |     128.9190 μs |    10,808.7000 μs |         - |       15200 B |
| SelectBetweenLikeOrderBy                |     8,393.6900 μs |   1,478.2694 μs |     383.9019 μs |     8,349.3500 μs |         - |       23784 B |
| CteMaterializedHint                     |         2.7400 μs |       8.9754 μs |       2.3309 μs |         1.5000 μs |         - |             - |
| SelectCteMaterializedHint               |         2.7750 μs |       4.7596 μs |       0.7365 μs |         2.8000 μs |         - |             - |
| DistinctOnProjection                    |         3.7600 μs |      13.7404 μs |       3.5683 μs |         2.4000 μs |         - |             - |
| SelectDistinctOnProjection              |         3.4400 μs |       8.3373 μs |       2.1652 μs |         4.4000 μs |         - |             - |
| OrderByNameMatrix                       |     8,711.4000 μs |   2,264.4314 μs |     588.0657 μs |     8,633.4000 μs |         - |       27880 B |
| SelectOrderByName                       |     8,726.0400 μs |   2,174.6842 μs |     564.7586 μs |     8,835.5000 μs |         - |       27248 B |
| SelectOrderByNameMatrix                 |     8,768.8400 μs |   1,570.8702 μs |     407.9500 μs |     8,854.7000 μs |         - |       27248 B |
| OrderByOrdinalMatrix                    |     9,120.4800 μs |   3,087.4219 μs |     801.7937 μs |     9,414.3000 μs |         - |       31648 B |
| SelectOrderByOrdinal                    |     8,246.4000 μs |   3,218.1672 μs |     835.7478 μs |     8,485.6000 μs |         - |       31648 B |
| SelectOrderByOrdinalMatrix              |     7,573.4300 μs |   1,833.1784 μs |     476.0706 μs |     7,784.0500 μs |         - |       31648 B |
| OrderByNameDescendingMatrix             |     8,939.4800 μs |   1,457.8808 μs |     378.6070 μs |     8,923.4000 μs |         - |       27904 B |
| SelectOrderByNameDescending             |     7,810.5800 μs |   1,927.9714 μs |     500.6881 μs |     7,963.5000 μs |         - |       27272 B |
| SelectOrderByNameDescendingMatrix       |     8,734.9600 μs |   1,050.0371 μs |     272.6913 μs |     8,699.1000 μs |         - |       27272 B |
| NamePaginationMatrix                    |     7,982.7200 μs |   2,825.4735 μs |     733.7665 μs |     7,674.8000 μs |         - |       27976 B |
| SelectNamePaginationMatrix              |     8,505.1000 μs |   1,749.2917 μs |     454.2855 μs |     8,404.6000 μs |         - |       27976 B |
| GroupByNameInitialMatrix                |    10,481.7700 μs |   4,951.3337 μs |   1,285.8456 μs |    10,633.9500 μs |         - |       65008 B |
| SelectGroupByNameInitialMatrix          |     9,711.8500 μs |     863.8483 μs |     133.6815 μs |     9,706.3000 μs |         - |       65008 B |
| GroupByNameHavingMatrix                 |     7,603.1800 μs |   1,687.1112 μs |     438.1374 μs |     7,645.3000 μs |         - |       26816 B |
| SelectGroupByNameHaving                 |     7,648.8000 μs |   3,466.1489 μs |     900.1479 μs |     7,823.0000 μs |         - |       26816 B |
| SelectGroupByNameHavingMatrix           |     9,015.9500 μs |   1,732.6471 μs |     449.9630 μs |     9,212.6500 μs |         - |       26816 B |
| GroupByOrdinalMatrix                    |     7,690.2600 μs |   1,448.4828 μs |     376.1664 μs |     7,557.2000 μs |         - |       31576 B |
| SelectGroupByOrdinal                    |     7,794.5800 μs |   5,563.2324 μs |   1,444.7538 μs |     7,645.7000 μs |         - |       31576 B |
| SelectGroupByOrdinalMatrix              |     8,284.6250 μs |   2,910.7317 μs |     450.4390 μs |     8,137.9000 μs |         - |       31576 B |
| DistinctOrderByOrdinalMatrix            |     5,637.5600 μs |   1,429.5046 μs |     371.2378 μs |     5,642.6000 μs |         - |       31128 B |
| SelectDistinctOrderByOrdinal            |     9,218.6600 μs |   2,966.1259 μs |     770.2935 μs |     8,959.9000 μs |         - |       31128 B |
| SelectDistinctOrderByOrdinalMatrix      |     8,120.3800 μs |   1,470.0054 μs |     381.7557 μs |     8,145.0000 μs |         - |       31128 B |
| DistinctLikeOrderByOrdinalMatrix        |     8,983.3000 μs |   4,398.8535 μs |   1,142.3683 μs |     8,848.8000 μs |         - |       27608 B |
| SelectDistinctLikeOrderByOrdinal        |     6,447.3400 μs |   1,422.7237 μs |     369.4768 μs |     6,322.6000 μs |         - |       27608 B |
| SelectDistinctLikeOrderByOrdinalMatrix  |     9,270.3900 μs |   1,602.2012 μs |     416.0866 μs |     9,471.7500 μs |         - |       27608 B |
| JoinTypedExpressionMatrix               |    26,231.1800 μs |  18,882.9126 μs |   4,903.8325 μs |    25,586.6000 μs |         - |       62080 B |
| JoinNullAggregateMatrix                 |    11,840.0000 μs |  23,449.0220 μs |   3,628.7621 μs |    13,435.2500 μs |         - |       66240 B |
| JoinCastNullMatrix                      |     8,486.2400 μs |   3,628.6249 μs |     942.3424 μs |     8,320.2000 μs |         - |       72384 B |
| JoinCastTextComparisonMatrix            |     5,639.9800 μs |   1,435.7661 μs |     372.8639 μs |     5,705.3000 μs |         - |       73264 B |
| JoinHavingCastMatrix                    |     5,523.8250 μs |   2,129.6298 μs |     329.5626 μs |     5,598.9000 μs |         - |       37688 B |
| JoinLengthNumericMatrix                 |     4,965.5600 μs |   1,283.9885 μs |     333.4477 μs |     5,019.5000 μs |         - |       80848 B |
| JoinTextCaseLengthMatrix                |     8,408.7400 μs |     709.1910 μs |     184.1747 μs |     8,399.6000 μs |         - |       84192 B |
| JoinDistinctCaseMatrix                  |     6,945.4800 μs |   1,758.7216 μs |     456.7344 μs |     6,999.9000 μs |         - |       46368 B |
| JoinDistinctHavingMatrix                |     6,787.1750 μs |   1,750.9405 μs |     270.9600 μs |     6,705.4500 μs |         - |       38096 B |
| SelectJoinTypedExpressionMatrix         |     6,715.6500 μs |   2,653.1083 μs |     410.5714 μs |     6,693.0500 μs |         - |       62080 B |
| SelectJoinNullAggregateMatrix           |     6,156.2400 μs |   1,208.5539 μs |     313.8576 μs |     6,024.5000 μs |         - |       66240 B |
| SelectJoinCastNullMatrix                |    24,052.6800 μs |   2,244.0747 μs |     582.7791 μs |    23,862.3000 μs |         - |       72384 B |
| SelectJoinCastTextComparisonMatrix      |    15,091.3000 μs |   2,915.3954 μs |     757.1189 μs |    15,116.0000 μs |         - |       73264 B |
| SelectJoinHavingCastMatrix              |     9,664.3250 μs |   1,308.9238 μs |     202.5574 μs |     9,611.7000 μs |         - |       37688 B |
| SelectJoinLengthNumericMatrix           |     6,108.6800 μs |   1,395.5240 μs |     362.4132 μs |     6,110.2000 μs |         - |       80848 B |
| SelectJoinTextCaseLengthMatrix          |     8,221.0000 μs |   2,209.9032 μs |     573.9048 μs |     8,297.1000 μs |         - |       84192 B |
| SelectJoinDistinctCaseMatrix            |     5,936.1200 μs |   2,065.5852 μs |     536.4259 μs |     5,717.9000 μs |         - |       46368 B |
| SelectJoinDistinctHavingMatrix          |     6,823.2900 μs |   2,679.7531 μs |     695.9234 μs |     6,862.3500 μs |         - |       38096 B |
| SelectJoinTemporalMatrix                |     8,656.6100 μs |   2,538.4029 μs |     659.2152 μs |     8,339.2500 μs |         - |       51480 B |
| SelectJoinWindowMatrix                  |     5,552.0300 μs |     792.9974 μs |     205.9389 μs |     5,598.3500 μs |         - |       41832 B |
| SelectJoinWindowTemporalMatrix          |     6,911.7750 μs |   6,636.4236 μs |   1,026.9939 μs |     6,876.7500 μs |         - |       55336 B |
| SelectJoinWindowAggregateTemporalMatrix |    11,082.8200 μs |     473.3919 μs |     122.9384 μs |    11,099.4000 μs |         - |       64520 B |
| StringSplitProjection                   |         3.0500 μs |       4.1740 μs |       1.0840 μs |         3.4500 μs |         - |             - |
| SelectStringSplitFunction               |         3.2000 μs |      10.1733 μs |       2.6420 μs |         1.9000 μs |         - |             - |
| ForJsonPathProjection                   |         4.4200 μs |       6.3237 μs |       1.6423 μs |         4.5000 μs |         - |             - |
| SelectForJsonPath                       |         2.4600 μs |       8.2209 μs |       2.1349 μs |         1.4000 μs |         - |             - |
| JoinWindowTemporalMatrix                |     9,294.4800 μs |   3,522.5196 μs |     914.7871 μs |     9,329.6000 μs |         - |       55336 B |
| JoinTemporalMatrix                      |     7,535.6500 μs |   2,900.0702 μs |     753.1390 μs |     7,397.3500 μs |         - |       51480 B |
| JoinWindowMatrix                        |     8,009.9600 μs |   2,808.9034 μs |     729.4633 μs |     8,212.5000 μs |         - |       41832 B |
| JoinWindowAggregateTemporalMatrix       |     5,606.9750 μs |     916.2754 μs |     141.7946 μs |     5,611.1000 μs |         - |       64520 B |
| ApplyTemporalComposite                  |    59,004.8600 μs |  21,273.5842 μs |   5,524.6823 μs |    55,563.1000 μs |         - |       87264 B |
| SelectApplyTemporalComposite            |    36,450.3000 μs |  11,486.3660 μs |   2,982.9728 μs |    35,423.0000 μs |         - |       87264 B |
| ApplyWindowTemporalComposite            |    30,514.5500 μs |   6,506.0556 μs |   1,689.6020 μs |    30,560.9500 μs |         - |      132536 B |
| SelectApplyWindowTemporalComposite      |    42,724.0600 μs |   6,597.3952 μs |   1,713.3226 μs |    42,605.7000 μs |         - |      132536 B |
| PartitionPruningSelect                  |     7,817.7400 μs |   1,716.0389 μs |     445.6499 μs |     7,793.6000 μs |         - |       17192 B |
| SelectPartitionPruning                  |     7,205.0750 μs |   3,445.3874 μs |     533.1775 μs |     7,127.2500 μs |         - |       17192 B |
| WindowLead                              |     5,675.1500 μs |     563.3271 μs |      87.1755 μs |     5,672.6000 μs |         - |       16352 B |
| WindowRankDenseRank                     |     7,525.7400 μs |   2,102.1288 μs |     545.9162 μs |     7,842.0000 μs |         - |       48048 B |
| WindowFirstLastValue                    |     6,303.8500 μs |     842.7123 μs |     130.4107 μs |     6,305.4500 μs |         - |       52872 B |
| WindowNtile                             |     9,651.2200 μs |   4,011.0575 μs |   1,041.6589 μs |     9,321.0000 μs |         - |       36960 B |
| WindowPercentRankCumeDist               |     8,477.7500 μs |   1,164.2974 μs |     180.1763 μs |     8,533.1000 μs |         - |       44544 B |
| WindowNthValue                          |     8,904.2800 μs |   2,416.6435 μs |     627.5947 μs |     8,556.4000 μs |         - |       41856 B |
| SelectWindowRankDenseRank               |     7,852.6800 μs |   1,082.1523 μs |     281.0315 μs |     7,904.5000 μs |         - |       48680 B |
| SelectWindowFirstLastValue              |     8,233.3500 μs |   3,508.4909 μs |     542.9428 μs |     8,420.0500 μs |         - |       52872 B |
| SelectWindowNtile                       |     8,010.8800 μs |   1,574.9831 μs |     409.0181 μs |     8,068.0000 μs |         - |       36960 B |
| SelectWindowPercentRankCumeDist         |     7,761.9900 μs |   2,070.7989 μs |     537.7799 μs |     7,515.1500 μs |         - |       44544 B |
| SelectWindowNthValue                    |     7,579.2000 μs |   1,729.2492 μs |     449.0805 μs |     7,803.2000 μs |         - |       41856 B |
| InsertBatch10                           |   386,969.2200 μs |  46,647.7881 μs |  12,114.2825 μs |   384,288.1000 μs |         - |      180752 B |
| BatchInsert10                           |   238,845.4800 μs |  28,248.0894 μs |   7,335.9391 μs |   234,753.3000 μs |         - |       62728 B |
| BatchInsert100                          |   249,808.7000 μs |  57,727.0345 μs |   8,933.3225 μs |   253,582.8500 μs |         - |      111912 B |
| BatchMixedReadWrite                     |   237,138.8500 μs |  32,792.9332 μs |   5,074.7427 μs |   238,705.9000 μs |         - |       69840 B |
| BatchScalar                             |   259,727.7200 μs |  18,349.1042 μs |   4,765.2041 μs |   260,772.3000 μs |         - |       81104 B |
| BatchNonQuery                           |   264,741.0400 μs |  67,951.3327 μs |  17,646.7454 μs |   264,286.6000 μs |         - |       78416 B |
| BatchReaderMultiResult                  |   278,453.7400 μs |  52,978.0732 μs |  13,758.2374 μs |   275,877.3000 μs |         - |       89312 B |
| BatchTransactionControl                 |   273,828.5600 μs |  75,096.6446 μs |  19,502.3602 μs |   282,786.1000 μs |         - |       49760 B |
| ParseMultiStatementBatch                |         8.6400 μs |      16.9747 μs |       4.4083 μs |         8.5000 μs |         - |        2488 B |
| RowCountInBatch                         |   287,142.3250 μs |  72,380.8402 μs |  11,201.0151 μs |   288,866.0500 μs |         - |       73648 B |
| BatchRowCountInBatch                    |   277,613.3600 μs |  54,932.0805 μs |  14,265.6869 μs |   269,943.5000 μs |         - |       73648 B |
| RowCountAfterInsert                     |   260,071.6400 μs |  19,679.8138 μs |   5,110.7852 μs |   260,164.5000 μs |         - |       44440 B |
| RowCountAfterUpdate                     |   287,268.3200 μs | 103,580.3252 μs |  26,899.4816 μs |   275,565.9000 μs |         - |       71968 B |
| RowCountAfterSelect                     |     6,733.2250 μs |     893.0411 μs |     138.1991 μs |     6,707.0000 μs |         - |       23944 B |
| ConnectionOpen                          |    36,133.9250 μs |   1,545.0538 μs |     239.0988 μs |    36,176.3500 μs |         - |      152600 B |
| CreateSchema                            |   288,591.5400 μs |  64,730.5664 μs |  16,810.3226 μs |   289,170.5000 μs |         - |       27776 B |
| CreateTable                             |   247,541.0600 μs |  30,860.1097 μs |   8,014.2725 μs |   247,099.6000 μs |         - |       27776 B |
| InsertSingle                            |   283,593.5200 μs |  36,117.5541 μs |   9,379.6141 μs |   280,319.5000 μs |         - |       60320 B |
| InsertCustomStartId                     |   305,302.0800 μs |  64,178.3010 μs |  16,666.9010 μs |   307,035.7000 μs |         - |      103552 B |
| InsertDefaultColumns                    |   265,460.6200 μs |  65,244.5267 μs |  16,943.7964 μs |   257,276.9000 μs |         - |       77144 B |
| InsertNullableColumns                   |   242,574.6800 μs |  23,760.5201 μs |   6,170.5316 μs |   244,172.1000 μs |         - |       73448 B |
| InsertNotNullWithoutDefault             |   209,572.0000 μs |  30,676.6104 μs |   4,747.2394 μs |   210,002.6000 μs |         - |       55336 B |
| CheckConstraintsValidInsert             |   269,188.7000 μs |  18,827.4390 μs |   2,913.5670 μs |   268,348.8500 μs |         - |       75216 B |
| CheckConstraintsInvalidInsert           |   261,362.1500 μs |  22,286.2492 μs |   3,448.8217 μs |   261,706.8000 μs |         - |       78784 B |
| CheckConstraintsInvalidUpdate           |   272,511.9000 μs |  36,102.5193 μs |   9,375.7096 μs |   272,594.6000 μs |         - |      100704 B |
| InsertBatch100                          | 1,831,861.0600 μs | 303,217.9408 μs |  78,744.7365 μs | 1,797,393.3000 μs |         - |     1412872 B |
| InsertBatch100Parallel                  | 1,594,862.1800 μs | 567,169.9805 μs | 147,292.2431 μs | 1,629,820.4000 μs | 1000.0000 |    17531024 B |
| SelectByPk                              |    11,862.1000 μs |   4,113.8577 μs |   1,068.3558 μs |    11,418.6000 μs |         - |       14504 B |
| SelectJoin                              |     8,832.8200 μs |   2,214.9479 μs |     575.2149 μs |     8,781.1000 μs |         - |       16456 B |
| SelectJoinCount                         |     6,896.1600 μs |   2,232.8980 μs |     579.8765 μs |     7,056.0000 μs |         - |       16456 B |
| AllRowsCount                            |    30,555.8400 μs |   5,418.1663 μs |   1,407.0806 μs |    30,923.4000 μs |         - |       50904 B |
| SelectAllRowsCount                      |    32,085.7500 μs |  11,068.9141 μs |   1,712.9267 μs |    32,742.4500 μs |         - |       50904 B |
| AllRowsSnapshot                         |    34,610.6500 μs |  11,398.7309 μs |   1,763.9662 μs |    34,943.0000 μs |         - |       41928 B |
| SelectAllRowsSnapshot                   |    33,506.0900 μs |   4,793.0317 μs |   1,244.7351 μs |    34,069.5500 μs |         - |       42000 B |
| UpdateByPk                              |   282,530.1250 μs |  33,287.9457 μs |   5,151.3464 μs |   282,280.6000 μs |         - |       87616 B |
| UpdateDeleteRoundTrip                   |   314,812.2200 μs |  78,618.9318 μs |  20,417.0870 μs |   316,117.6000 μs |         - |      134624 B |
| ParameterUpdateDeleteRoundTrip          |   314,891.6250 μs |  89,221.2964 μs |  13,807.0944 μs |   317,477.0000 μs |         - |      134624 B |
| DeleteByPk                              |   276,489.0750 μs |  58,196.2840 μs |   9,005.9393 μs |   277,382.6500 μs |         - |       87488 B |
| ParameterProjection                     |         0.2000 μs |       0.9031 μs |       0.2345 μs |         0.1000 μs |         - |             - |
| ParameterInsertSingle                   |   256,270.3500 μs |  42,181.9956 μs |   6,527.7105 μs |   259,293.8000 μs |         - |       71648 B |
| ParameterInsertRoundTrip                |   306,046.9300 μs |  71,536.9829 μs |  18,577.9273 μs |   296,315.5500 μs |         - |      198696 B |
| ParameterInsertNullRoundTrip            |   267,237.5500 μs |  16,849.4501 μs |   2,607.4711 μs |   267,874.4500 μs |         - |       95096 B |
| ParameterSelectByNameMatrix             |     7,809.1100 μs |   1,074.9514 μs |     279.1615 μs |     7,869.8500 μs |         - |       23432 B |
| ParameterSelectByIdMatrix               |     6,681.9750 μs |     759.6931 μs |     117.5634 μs |     6,682.9500 μs |         - |       23200 B |
| ParameterRoundTripMatrix                |   265,274.2000 μs |  76,363.4255 μs |  11,817.3246 μs |   269,947.0500 μs |         - |       94760 B |
| ParameterTypeMatrix                     |         0.2800 μs |       0.6888 μs |       0.1789 μs |         0.4000 μs |         - |             - |
| ParameterDateCurrencyMatrix             |   261,073.1200 μs |  33,872.7293 μs |   8,796.6403 μs |   258,183.4000 μs |         - |       63072 B |
| SelectParameterByName                   |     8,689.5800 μs |   2,811.2712 μs |     730.0782 μs |     8,939.8000 μs |         - |       23432 B |
| SelectParameterById                     |     8,389.1000 μs |   1,916.8735 μs |     497.8060 μs |     8,586.5000 μs |         - |       23200 B |
| SelectParameterRoundTripMatrix          |   259,312.6300 μs |  32,216.9180 μs |   8,366.6313 μs |   261,908.4500 μs |         - |       94760 B |
| SelectParameterTypeMatrix               |         0.2000 μs |       1.0545 μs |       0.2739 μs |         0.0000 μs |         - |             - |
| SelectParameterDateCurrencyMatrix       |   259,006.0600 μs |  51,584.1807 μs |  13,396.2479 μs |   265,065.8000 μs |         - |       63072 B |
| TypedFieldStorageMatrix                 |         0.4400 μs |       0.5840 μs |       0.1517 μs |         0.5000 μs |         - |             - |
| TypedFieldFunctionMatrix                |   286,961.6250 μs |  94,342.6350 μs |  14,599.6272 μs |   291,913.7500 μs |         - |      165512 B |
| TypedFieldCalculationMatrix             |   284,349.4900 μs |  23,618.3502 μs |   6,133.6106 μs |   286,752.3500 μs |         - |      156144 B |
| TypedFieldAndFunctionBlend              |   365,315.6800 μs |  57,705.9223 μs |  14,986.0448 μs |   363,988.0000 μs |         - |      261552 B |
| TypedFieldCompoundPredicateMatrix       |   294,302.2600 μs |  31,043.3889 μs |   8,061.8695 μs |   294,734.4000 μs |         - |       89992 B |
| TypedFieldCastCalculationMatrix         |   289,125.0250 μs |  17,484.3316 μs |   2,705.7197 μs |   289,837.9000 μs |         - |      164368 B |
| CastCalculationMatrix                   |   313,856.6000 μs |  48,189.1761 μs |  12,514.5760 μs |   311,018.7000 μs |         - |      164368 B |
| TypedFieldNullComparisonMatrix          |   295,007.4250 μs |  20,959.2075 μs |   3,243.4606 μs |   294,117.9000 μs |         - |      150064 B |
| NullComparisonMatrix                    |   286,577.0800 μs |  14,722.1158 μs |   3,823.2867 μs |   285,160.0000 μs |         - |      150064 B |
| TypedFieldTextLengthMatrix              |   311,650.5800 μs |  24,742.5005 μs |   6,425.5488 μs |   312,073.0000 μs |         - |      157536 B |
| TextLengthMatrix                        |   303,627.4200 μs |  23,857.9674 μs |   6,195.8384 μs |   302,123.4000 μs |         - |      154440 B |
| TypedFieldTextCaseMatrix                |   294,298.9750 μs |  72,866.8976 μs |  11,276.2330 μs |   296,129.1500 μs |         - |      171576 B |
| TextCaseMatrix                          |   302,082.9500 μs |  18,229.2551 μs |   2,820.9974 μs |   302,044.4000 μs |         - |      171576 B |
| TypedFieldPredicateMatrix               |   305,641.8000 μs |  52,290.8442 μs |  13,579.7662 μs |   306,993.9000 μs |         - |      134176 B |
| StoredProcedureCall                     |         1.7800 μs |       5.5495 μs |       1.4412 μs |         0.9000 μs |         - |             - |
| SequenceNextValue                       |    75,431.3600 μs |  13,046.2626 μs |   3,388.0730 μs |    76,669.6000 μs |         - |       58424 B |
| SequenceNextValues                      |    73,808.7600 μs |   8,181.8626 μs |   2,124.8037 μs |    74,808.5000 μs |         - |       58424 B |
| SequenceCurrentValue                    |    72,989.1600 μs |  11,584.3173 μs |   3,008.4104 μs |    73,303.5000 μs |         - |       72016 B |
| SequenceInsertRoundTrip                 |   413,624.7800 μs |  53,240.9576 μs |  13,826.5076 μs |   417,037.8000 μs |         - |      133672 B |
| SequenceInsertExpression                |   380,973.9400 μs |  54,410.2164 μs |  14,130.1604 μs |   385,721.9000 μs |         - |      102112 B |
| SequenceSelectProjection                |    62,607.0750 μs |   8,734.1403 μs |   1,351.6179 μs |    62,671.4000 μs |         - |       42680 B |
| SequenceExpressionFilter                |   372,935.2750 μs |  64,325.3020 μs |   9,954.4117 μs |   371,449.4500 μs |         - |      101448 B |
| SequenceCaseWhereMatrix                 |   149,157.5400 μs | 122,595.6093 μs |  31,837.6905 μs |   135,639.0000 μs |         - |       78616 B |
| SequenceTemporalMatrix                  |    85,251.4600 μs |   8,342.6517 μs |   2,166.5602 μs |    85,621.3000 μs |         - |       77808 B |
| SequenceJoinAggregate                   |   991,545.1800 μs | 412,274.8982 μs | 107,066.4821 μs |   988,678.6000 μs |         - |      374264 B |
| ExecutionPlan                           |     6,537.5750 μs |   2,213.2789 μs |     342.5074 μs |     6,629.2500 μs |         - |       15264 B |
| ExecutionPlanSelect                     |     7,543.9500 μs |   4,320.0105 μs |     668.5264 μs |     7,743.0000 μs |         - |       15264 B |
| ExecutionPlanJoin                       |     7,211.5750 μs |   1,504.4711 μs |     232.8186 μs |     7,263.6500 μs |         - |       16448 B |
| ExecutionPlanDml                        |    13,407.2750 μs |   1,358.4516 μs |     210.2219 μs |    13,350.3000 μs |         - |       14080 B |
| DebugTraceSelect                        |     5,730.6200 μs |   3,257.5247 μs |     845.9688 μs |     5,730.6000 μs |         - |       16424 B |
| DebugTraceBatch                         |    52,841.2400 μs |  11,569.5257 μs |   3,004.5691 μs |    52,162.0000 μs |         - |       55512 B |
| DebugTraceJson                          |        60.5200 μs |      27.6368 μs |       7.1772 μs |        61.3000 μs |         - |         968 B |
| LastExecutionPlansHistory               |    14,711.5400 μs |   7,642.8286 μs |   1,984.8183 μs |    14,673.2000 μs |         - |       31616 B |
| ParseStringAggregateWithinGroup         |        12.0200 μs |       8.1566 μs |       2.1183 μs |        13.1000 μs |         - |        1144 B |
| Upsert                                  |   302,550.7000 μs |  44,294.2496 μs |  11,503.0760 μs |   297,639.9000 μs |         - |       88840 B |
| MergeInsertThenUpdate                   |         3.2800 μs |       8.9539 μs |       2.3253 μs |         1.9000 μs |         - |             - |
| UpsertInsertThenUpdate                  |   295,748.9600 μs |  56,270.7128 μs |  14,613.3254 μs |   290,626.8000 μs |         - |       94200 B |
| StringAggregate                         |    11,379.5100 μs |     858.8833 μs |     223.0493 μs |    11,335.8500 μs |         - |       20944 B |
| DateScalar                              |     9,639.4400 μs |   2,398.6971 μs |     622.9340 μs |     9,435.6000 μs |         - |       15824 B |
| ScalarTemporalMatrix                    |    44,511.8800 μs |   6,013.6936 μs |   1,561.7371 μs |    44,347.7000 μs |         - |       79768 B |
| MathFunctions                           |         4.5800 μs |       3.7074 μs |       0.9628 μs |         5.0000 μs |         - |             - |
| MathLogBaseFunction                     |         5.0400 μs |       5.1345 μs |       1.3334 μs |         4.7000 μs |         - |             - |
| MathLog2Function                        |         3.1300 μs |       8.5775 μs |       2.2276 μs |         4.1500 μs |         - |             - |
| MathPiFunction                          |         4.9600 μs |      12.3659 μs |       3.2114 μs |         6.4000 μs |         - |             - |
| MathRandFunction                        |     8,091.4800 μs |   1,403.0859 μs |     364.3769 μs |     8,153.1000 μs |         - |      155864 B |
| MathRemainderFunction                   |         5.4400 μs |       9.7513 μs |       2.5324 μs |         5.7000 μs |         - |             - |
| MathTruncFunction                       |         1.3000 μs |       3.9834 μs |       0.6164 μs |         1.1000 μs |         - |             - |
| MathCotFunction                         |         4.4700 μs |       2.7146 μs |       0.7050 μs |         4.7500 μs |         - |             - |
| MySqlUtilityMathFunctions               |         4.3250 μs |       1.1036 μs |       0.1708 μs |         4.3500 μs |         - |             - |
| GreatestLeastModFunctions               |         3.1200 μs |       6.5540 μs |       1.7021 μs |         2.7000 μs |         - |             - |
| Db2AliasMathFunctions                   |         2.7000 μs |       5.9217 μs |       1.5379 μs |         2.3000 μs |         - |             - |
| FirebirdAliasMathFunctions              |         3.2400 μs |       6.6338 μs |       1.7228 μs |         3.9000 μs |         - |             - |
| MathTranscendentalFunctions             |    57,425.9750 μs |  13,725.5565 μs |   2,124.0451 μs |    57,358.1000 μs |         - |      124768 B |
| SqlServerMetadataFunctions              |       140.4000 μs |      89.9138 μs |      13.9143 μs |       143.6500 μs |         - |       24656 B |
| ScopeIdentity                           |       202.0300 μs |     145.9321 μs |      37.8981 μs |       184.7500 μs |         - |       24240 B |
| SqlServerSystemFunctions                |       212.2400 μs |     259.9121 μs |      67.4984 μs |       175.9000 μs |         - |       24576 B |
| SqlServerSpecialFunctions               |       200.3750 μs |      98.8345 μs |      15.2947 μs |       199.1000 μs |         - |       24312 B |
| SqlServerContextFunctions               |       151.4200 μs |     179.7482 μs |      46.6800 μs |       128.1000 μs |         - |       24344 B |
| SqlServerTransactionStateFunctions      |       132.6250 μs |      59.6265 μs |       9.2273 μs |       130.4000 μs |         - |       24392 B |
| SqlServerSessionFunctions               |       244.0600 μs |     221.7837 μs |      57.5965 μs |       229.4000 μs |         - |       24504 B |
| StringBasicFunctions                    |       145.9900 μs |     139.6358 μs |      36.2630 μs |       142.2500 μs |         - |       24272 B |
| StringUtilityFunctions                  |       120.0750 μs |      70.0133 μs |      10.8346 μs |       121.0500 μs |         - |       24360 B |
| StringMetadataFunctions                 |       205.4600 μs |     256.6415 μs |      66.6490 μs |       179.1000 μs |         - |       24320 B |
| StringEscape                            |         3.7600 μs |       5.6632 μs |       1.4707 μs |         4.0000 μs |         - |             - |
| Translate                               |         1.7000 μs |       5.0501 μs |       1.3115 μs |         1.6000 μs |         - |             - |
| FormatMessage                           |         4.8400 μs |       3.0148 μs |       0.7829 μs |         4.6000 μs |         - |             - |
| IsJson                                  |         4.6000 μs |      10.3860 μs |       2.6972 μs |         4.3000 μs |         - |             - |
| Format                                  |         0.7500 μs |       1.9386 μs |       0.3000 μs |         0.6000 μs |         - |             - |
| ParseFamily                             |       164.5000 μs |     233.7222 μs |      60.6969 μs |       132.3000 μs |         - |       24232 B |
| Soundex                                 |       107.2000 μs |      53.7395 μs |       8.3162 μs |       107.1000 μs |         - |       24192 B |
| Compression                             |       186.6600 μs |      70.0085 μs |      18.1810 μs |       189.8000 μs |         - |       24232 B |
| ApproxCountDistinct                     |       167.7600 μs |     230.8201 μs |      59.9432 μs |       135.6000 μs |         - |       24408 B |
| PercentileAggregateFunctions            |         2.5900 μs |       5.9192 μs |       1.5372 μs |         1.6500 μs |         - |             - |
| SqlServerAggregateFunctions             |       153.7200 μs |     115.7118 μs |      30.0500 μs |       159.8000 μs |         - |       24520 B |
| StringAggregateOrdered                  |     8,760.2800 μs |   1,562.6844 μs |     405.8242 μs |     9,008.1000 μs |         - |       21152 B |
| StringAggregateDistinct                 |     8,525.4500 μs |   1,872.6136 μs |     289.7890 μs |     8,561.4500 μs |         - |       21208 B |
| StringAggregateCustomSeparator          |    10,119.2200 μs |   1,944.8269 μs |     505.0654 μs |    10,064.2000 μs |         - |       20944 B |
| StringAggregateLargeGroup               |     9,476.5800 μs |   1,331.6346 μs |     345.8213 μs |     9,441.8000 μs |         - |       21024 B |
| StringAggregateSummaryMatrix            |    29,393.4250 μs |   7,065.1191 μs |   1,093.3350 μs |    29,473.9000 μs |         - |       68392 B |
| StringAggregateGroupCaseMatrix          |     9,243.7300 μs |   2,626.1710 μs |     682.0083 μs |     9,460.0500 μs |         - |       48224 B |
| StringAggregationSummaryMatrix          |    29,383.0500 μs |   5,484.6612 μs |     848.7574 μs |    29,694.4000 μs |         - |       68392 B |
| StringAggregationGroupCaseMatrix        |     9,165.2400 μs |   3,575.0320 μs |     928.4245 μs |     9,133.3000 μs |         - |       48224 B |
| StringAggregationVariants               |   118,824.8750 μs |  33,997.2965 μs |   5,261.1193 μs |   119,533.0000 μs |         - |      105128 B |
| ExecuteBlockSqlState23000               |   299,402.5700 μs |  32,087.3144 μs |   8,332.9737 μs |   295,455.9500 μs |         - |      235184 B |
| SequenceNextValue                       |    70,349.1500 μs |  15,843.0240 μs |   2,451.7255 μs |    69,443.9000 μs |         - |       58424 B |
| ParseJsonExtract                        |        11.7400 μs |      12.5415 μs |       3.2570 μs |        11.0000 μs |         - |         800 B |
| JsonInsertCast                          |         0.2600 μs |       1.1423 μs |       0.2966 μs |         0.2000 μs |         - |             - |
| JsonInsertCastReturnsNull               |       145.2000 μs |      66.8772 μs |      17.3678 μs |       137.5000 μs |         - |       24272 B |
| JsonScalarRead                          |         0.1400 μs |       0.7506 μs |       0.1949 μs |         0.0000 μs |         - |             - |
| JsonPathRead                            |         0.1400 μs |       0.7506 μs |       0.1949 μs |         0.0000 μs |         - |             - |
| JsonMissingPathRead                     |         2.4000 μs |       3.4763 μs |       0.9028 μs |         2.1000 μs |         - |             - |
| JsonMissingPathReturnsNull              |         3.3800 μs |       7.0341 μs |       1.8267 μs |         3.9000 μs |         - |             - |
| JsonQueryRootFragment                   |         3.1800 μs |       5.7075 μs |       1.4822 μs |         3.7000 μs |         - |             - |
| JsonModifyReplace                       |         2.7000 μs |       6.1550 μs |       1.5984 μs |         3.4000 μs |         - |             - |
| JsonTypedFieldMatrix                    |         2.9200 μs |       9.7163 μs |       2.5233 μs |         1.4000 μs |         - |             - |
| JsonEachFromArray                       |         4.8400 μs |       4.4291 μs |       1.1502 μs |         5.0000 μs |         - |             - |
| JsonEachFromObject                      |         2.8500 μs |       7.2344 μs |       1.1195 μs |         3.0500 μs |         - |             - |
| JsonTreeStructure                       |         3.4300 μs |       7.8887 μs |       2.0487 μs |         4.2500 μs |         - |             - |
| OpenJsonArray                           |         2.4400 μs |       6.8915 μs |       1.7897 μs |         1.5000 μs |         - |             - |
| CreateTableWithFK                       |   622,681.5250 μs |  72,888.5824 μs |  11,279.5888 μs |   625,131.5500 μs |         - |       81512 B |
| CreateTableWithFKInsert                 |   572,443.3400 μs |  80,374.2987 μs |  20,872.9502 μs |   577,742.3000 μs |         - |       81624 B |
| InsertInTableWithFK                     |   579,465.5400 μs | 107,219.8400 μs |  27,844.6520 μs |   593,609.6000 μs |         - |       81624 B |
| DropTable                               |   238,508.5400 μs |  77,619.0958 μs |  20,157.4327 μs |   237,257.4000 μs |         - |       27672 B |
| TempTableCreateAndUse                   |   149,473.3200 μs |  43,292.9481 μs |  11,243.0412 μs |   145,848.6000 μs |         - |       77560 B |
| TempTableCrossConnectionIsolation       |    47,777.8600 μs |   6,604.5928 μs |   1,715.1918 μs |    48,086.0000 μs |         - |      202880 B |
| ResetVolatileData                       |    77,250.2000 μs |  17,557.7031 μs |   2,717.0740 μs |    77,749.1000 μs |         - |      294248 B |
| ResetAllVolatileData                    |   104,892.1750 μs |  48,650.8332 μs |   7,528.7703 μs |   107,500.2500 μs |         - |      294264 B |
| ConnectionReopenAfterClose              |    96,890.7400 μs |  21,081.7982 μs |   5,474.8761 μs |    97,658.5000 μs |         - |      293312 B |
| FluentSchemaBuild                       |         4.2000 μs |       5.4796 μs |       1.4230 μs |         5.0000 μs |         - |         216 B |
| FluentSeed100                           |        17.8600 μs |      33.8316 μs |       8.7860 μs |        20.6000 μs |         - |        8040 B |
| FluentSeed1000                          |        72.4500 μs |      12.8808 μs |       1.9933 μs |        72.7500 μs |         - |       80040 B |
| FluentScenarioCompose                   |         9.3600 μs |      21.4388 μs |       5.5676 μs |         9.9000 μs |         - |        1320 B |
| SchemaSnapshotExport                    |        13.6500 μs |      12.7341 μs |       1.9706 μs |        14.5500 μs |         - |         192 B |
| SchemaSnapshotToJson                    |        21.8400 μs |      54.1742 μs |      14.0689 μs |        14.2000 μs |         - |         288 B |
| SchemaSnapshotLoadJson                  |        19.5900 μs |      15.5644 μs |       4.0420 μs |        21.3500 μs |         - |         408 B |
| SchemaSnapshotApply                     |        11.3000 μs |      26.5290 μs |       6.8895 μs |        15.2000 μs |         - |         192 B |
| SchemaSnapshotRoundTrip                 |        68.0200 μs |      25.3462 μs |       6.5823 μs |        69.9000 μs |         - |        1040 B |
| SchemaSnapshotCompare                   |        41.3750 μs |      48.3870 μs |       7.4879 μs |        41.9500 μs |         - |        4816 B |
| TemporalCurrentTimestamp                |    10,292.4100 μs |   2,631.7559 μs |     683.4586 μs |     9,930.3500 μs |         - |       15824 B |
| TemporalDateAdd                         |    10,446.3000 μs |     873.5037 μs |     135.1757 μs |    10,458.0500 μs |         - |       15840 B |
| TemporalNowWhere                        |     8,273.7000 μs |   4,194.0675 μs |     649.0366 μs |     8,301.7500 μs |         - |       16120 B |
| TemporalNowOrderBy                      |     8,777.9400 μs |   1,446.7932 μs |     375.7276 μs |     8,956.2000 μs |         - |       16160 B |
| TemporalFieldMatrix                     |   287,451.5250 μs |  26,960.9485 μs |   4,172.2366 μs |   289,255.4000 μs |         - |      149824 B |
| TemporalComparisonMatrix                |   296,413.5000 μs |  43,291.0692 μs |  11,242.5532 μs |   293,899.6000 μs |         - |      128632 B |
| TemporalArithmeticMatrix                |   304,867.5750 μs |  66,041.7941 μs |  10,220.0407 μs |   306,334.2000 μs |         - |      137792 B |
| TemporalDateTrunc                       |         2.3400 μs |       7.8235 μs |       2.0317 μs |         1.3000 μs |         - |             - |
| TemporalTimeZoneOffset                  |         5.1250 μs |      12.1739 μs |       1.8839 μs |         5.8000 μs |         - |             - |
| TemporalFromParts                       |         3.1500 μs |       6.4606 μs |       1.6778 μs |         3.9500 μs |         - |             - |
| TemporalEndOfMonth                      |         2.2400 μs |       7.2888 μs |       1.8929 μs |         1.2000 μs |         - |             - |
| TemporalDateDiffBig                     |         2.3400 μs |       8.5264 μs |       2.2143 μs |         1.1000 μs |         - |             - |
| SavepointCreate                         |     5,865.9600 μs |     999.9830 μs |     259.6924 μs |     5,860.0000 μs |         - |        5296 B |
| RollbackToSavepoint                     |   276,943.2500 μs |  37,964.0705 μs |   9,859.1486 μs |   276,410.7500 μs |         - |       58400 B |
| ReleaseSavepoint                        |    13,016.3300 μs |   3,741.2863 μs |     971.6002 μs |    12,752.0500 μs |         - |        8944 B |
| NestedSavepointFlow                     |   274,635.8500 μs |  33,812.7909 μs |   5,232.5668 μs |   275,350.2500 μs |         - |       70344 B |
| TransactionCommit                       |   252,642.4000 μs |  24,180.6140 μs |   3,741.9768 μs |   252,424.3000 μs |         - |       46456 B |
| TransactionRollback                     |   278,386.1800 μs |  38,662.5607 μs |  10,040.5442 μs |   273,987.6000 μs |         - |       46456 B |
| TransactionalUpdateDeleteCommit         |   308,581.0400 μs |  55,369.5654 μs |  14,379.3003 μs |   303,876.9000 μs |         - |      108088 B |
| ParameterTransactionCommit              |   286,485.0000 μs |  53,525.5742 μs |  13,900.4217 μs |   290,021.4000 μs |         - |      189808 B |
| ParameterTransactionRollback            |   291,398.2000 μs |  33,897.4757 μs |   5,245.6719 μs |   291,803.1000 μs |         - |      121608 B |
| TempTableRollback                       |    22,614.2800 μs |   7,504.5670 μs |   1,948.9122 μs |    22,197.0000 μs |         - |       34184 B |
