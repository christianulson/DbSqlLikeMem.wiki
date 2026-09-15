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
| Method                                  | Mean [μs]         | Error [μs]      | StdDev [μs]     | Median [μs]       | Allocated [B] |
|---------------------------------------- |------------------:|----------------:|----------------:|------------------:|--------------:|
| CteSimple                               |     1,702.1400 μs |   1,819.0456 μs |     472.4004 μs |     1,655.9000 μs |       22624 B |
| SelectCteSimple                         |     1,640.0200 μs |     801.7423 μs |     208.2099 μs |     1,538.3000 μs |       22624 B |
| WindowRowNumber                         |     1,692.8300 μs |   1,136.4979 μs |     295.1449 μs |     1,738.5500 μs |       24728 B |
| WindowLag                               |     1,718.0400 μs |     785.5337 μs |     204.0006 μs |     1,684.4000 μs |       24504 B |
| SelectExistsPredicate                   |     1,854.1200 μs |   1,047.1118 μs |     271.9316 μs |     1,813.4000 μs |       24448 B |
| SelectNotExistsPredicate                |     1,837.3200 μs |   1,005.0254 μs |     261.0019 μs |     1,940.6000 μs |       23936 B |
| SelectLeftJoinAntiJoin                  |     2,069.7800 μs |   1,581.3660 μs |     410.6757 μs |     2,160.2000 μs |       23928 B |
| SelectCorrelatedCount                   |     1,661.8600 μs |   2,548.3245 μs |     661.7918 μs |     1,710.1000 μs |       26016 B |
| SelectScalarCaseMatrix                  |     2,926.0300 μs |   1,154.5013 μs |     299.8203 μs |     2,877.2500 μs |       54408 B |
| GroupByHaving                           |     1,187.7000 μs |   1,401.0331 μs |     216.8114 μs |     1,145.9500 μs |       23320 B |
| SelectGroupByHaving                     |     1,432.7600 μs |   2,023.3285 μs |     525.4520 μs |     1,285.6000 μs |       23320 B |
| UnionAllProjection                      |     1,965.0300 μs |   2,181.4365 μs |     566.5121 μs |     1,868.0500 μs |       23560 B |
| SelectUnionAllProjection                |     1,009.4250 μs |   1,144.9728 μs |     177.1858 μs |     1,000.4500 μs |       23560 B |
| UnionDistinctProjection                 |     1,711.4400 μs |   1,836.9254 μs |     477.0437 μs |     1,630.8000 μs |       24000 B |
| SelectUnionDistinctProjection           |     1,905.6000 μs |   1,461.5011 μs |     379.5472 μs |     2,132.1000 μs |       24000 B |
| DistinctProjection                      |     2,643.1700 μs |   2,640.6277 μs |     685.7626 μs |     2,906.4500 μs |       22944 B |
| SelectDistinctProjection                |     1,673.5000 μs |   2,900.0622 μs |     448.7878 μs |     1,762.2500 μs |       22944 B |
| MultiJoinAggregate                      |     1,741.3000 μs |   2,213.3741 μs |     342.5221 μs |     1,806.4500 μs |       27136 B |
| SelectMultiJoinAggregate                |     1,348.7400 μs |   1,557.6883 μs |     404.5267 μs |     1,198.0000 μs |       27136 B |
| SelectScalarSubquery                    |     2,406.9200 μs |   3,532.0500 μs |     917.2622 μs |     2,180.8000 μs |       22176 B |
| SelectInSubquery                        |     2,056.5600 μs |   3,842.7140 μs |     997.9406 μs |     1,822.4000 μs |       24280 B |
| SelectNotInSubquery                     |     1,996.8750 μs |   3,039.8529 μs |     470.4206 μs |     1,981.8000 μs |       23768 B |
| SelectBetweenLikeOrderByMatrix          |     1,980.2800 μs |   2,262.4012 μs |     587.5384 μs |     1,747.4000 μs |       30600 B |
| CrossApplyProjection                    |     1,599.8600 μs |   2,001.7995 μs |     519.8610 μs |     1,543.4000 μs |       26192 B |
| SelectCrossApplyProjection              |     1,986.8200 μs |   4,323.6484 μs |   1,122.8378 μs |     1,461.6000 μs |       26192 B |
| OuterApplyProjection                    |     2,567.4000 μs |   1,791.4138 μs |     465.2245 μs |     2,614.3000 μs |       26856 B |
| SelectOuterApplyProjection              |     2,045.7400 μs |   1,244.9610 μs |     323.3124 μs |     1,961.2000 μs |       26856 B |
| PagedNameProjection                     |     1,436.1750 μs |   2,005.1513 μs |     310.2994 μs |     1,418.6000 μs |       30632 B |
| SelectPagedNameProjection               |     1,818.1250 μs |   1,472.3410 μs |     227.8464 μs |     1,928.1000 μs |       30632 B |
| ParseSimpleSelect                       |         1.2000 μs |       3.8411 μs |       0.5944 μs |         1.0500 μs |         360 B |
| ParseComplexJoin                        |         3.9750 μs |       9.7770 μs |       1.5130 μs |         4.4000 μs |        2184 B |
| ParseInsertReturning                    |         2.7200 μs |       6.1212 μs |       1.5897 μs |         2.6000 μs |        1040 B |
| ParseOnConflictDoUpdate                 |         5.7400 μs |      10.9375 μs |       2.8404 μs |         5.6000 μs |        1616 B |
| ParseAutoDialectTopLimitFetch           |         4.6500 μs |      11.0233 μs |       1.7059 μs |         5.4000 μs |         648 B |
| PivotCount                              |     3,182.6400 μs |   3,176.3301 μs |     824.8829 μs |     2,739.1000 μs |       21952 B |
| SelectPivotCount                        |     1,692.2800 μs |   1,457.1354 μs |     378.4134 μs |     1,788.0000 μs |       21952 B |
| ReturningInsert                         |   535,372.3800 μs |  69,629.4499 μs |  18,082.5471 μs |   535,696.1000 μs |       33816 B |
| BatchReturningInsert                    |   557,684.3600 μs | 172,873.2404 μs |  44,894.6316 μs |   540,516.3000 μs |       33816 B |
| ReturningUpdate                         |   556,320.1750 μs |  79,004.9935 μs |  12,226.1102 μs |   560,005.5500 μs |       38704 B |
| MergeBasic                              |   614,431.7800 μs | 392,803.2795 μs | 102,009.7645 μs |   563,732.4000 μs |       39800 B |
| RelationalComposite                     |    22,119.8800 μs |  11,851.2252 μs |   3,077.7255 μs |    20,900.5000 μs |      432128 B |
| SelectRelationalComposite               |    20,306.9000 μs |   6,791.4517 μs |   1,763.7185 μs |    21,151.2000 μs |      432128 B |
| SelectApplyProjection                   |     2,242.6250 μs |   2,497.0318 μs |     386.4184 μs |     2,301.3500 μs |       50552 B |
| SelectWindowFunctions                   |     5,538.6000 μs |     599.5762 μs |     155.7080 μs |     5,604.0000 μs |       69184 B |
| SelectScalarSubqueryCaseMatrix          |     1,624.9000 μs |     843.8171 μs |     219.1366 μs |     1,710.2000 μs |       54408 B |
| SelectRangeAndPivot                     |   104,080.5600 μs |  53,699.7199 μs |  13,945.6467 μs |   108,179.6000 μs |      102208 B |
| InListPredicate                         |     2,392.8600 μs |   2,415.2973 μs |     627.2450 μs |     2,164.5000 μs |       24080 B |
| BetweenPredicate                        |     1,742.7000 μs |   1,136.8041 μs |     175.9217 μs |     1,788.5000 μs |       24592 B |
| LikePredicate                           |     1,600.1500 μs |     725.8730 μs |     188.5069 μs |     1,582.1500 μs |       23488 B |
| NotLikePredicate                        |     3,607.6000 μs |   1,690.8419 μs |     439.1063 μs |     3,587.7000 μs |       25128 B |
| NotEqualPredicate                       |     2,904.4800 μs |   2,141.2780 μs |     556.0831 μs |     3,075.4000 μs |       25104 B |
| EqualPredicate                          |     2,412.1200 μs |   2,911.6534 μs |     756.1471 μs |     2,091.4000 μs |       23472 B |
| GreaterThanPredicate                    |     1,022.1250 μs |     717.2456 μs |     110.9945 μs |     1,020.7000 μs |       23976 B |
| LessThanPredicate                       |     2,049.8200 μs |   1,022.4029 μs |     265.5148 μs |     2,106.9000 μs |       23976 B |
| GreaterThanOrEqualPredicate             |     2,704.3800 μs |   3,389.7334 μs |     880.3030 μs |     2,887.9000 μs |       24520 B |
| LessThanOrEqualPredicate                |     1,388.2200 μs |   2,145.7683 μs |     557.2492 μs |     1,057.0000 μs |       24520 B |
| NotInSubqueryNull                       |     1,719.6400 μs |   1,219.4045 μs |     316.6755 μs |     1,590.1000 μs |       23152 B |
| SelectInListPredicate                   |     1,741.7200 μs |   3,472.7201 μs |     901.8544 μs |     1,468.6000 μs |       24080 B |
| SelectBetweenPredicate                  |     2,465.4600 μs |   1,329.7795 μs |     345.3395 μs |     2,516.5000 μs |       24592 B |
| SelectLikePredicate                     |     2,060.3000 μs |   1,559.6616 μs |     405.0392 μs |     2,015.4000 μs |       23488 B |
| SelectNotLikePredicate                  |     3,890.9000 μs |   3,377.4408 μs |     877.1107 μs |     3,968.2000 μs |       25128 B |
| SelectNotEqualPredicate                 |     2,489.3200 μs |     835.5054 μs |     216.9781 μs |     2,586.2000 μs |       25104 B |
| SelectEqualPredicate                    |     3,081.1200 μs |   2,587.8089 μs |     672.0457 μs |     3,419.9000 μs |       23472 B |
| SelectGreaterThanPredicate              |     2,550.2200 μs |   1,800.9084 μs |     467.6902 μs |     2,446.4000 μs |       23976 B |
| SelectLessThanPredicate                 |     1,752.2700 μs |   2,871.9476 μs |     745.8357 μs |     1,440.3500 μs |       23976 B |
| SelectGreaterThanOrEqualPredicate       |     1,848.1400 μs |   1,689.8028 μs |     438.8364 μs |     2,088.9000 μs |       24520 B |
| SelectLessThanOrEqualPredicate          |     2,695.2200 μs |   3,593.5060 μs |     933.2221 μs |     2,155.8000 μs |       24520 B |
| SelectNotInSubqueryNull                 |     1,574.8400 μs |   1,741.5054 μs |     452.2634 μs |     1,535.7000 μs |       23152 B |
| SelectBetweenLikeOrderBy                |     1,718.0800 μs |   2,153.6949 μs |     559.3077 μs |     1,707.4000 μs |       30600 B |
| CteMaterializedHint                     |         0.3500 μs |       0.8342 μs |       0.1291 μs |         0.3500 μs |             - |
| SelectCteMaterializedHint               |         0.2500 μs |       0.6462 μs |       0.1000 μs |         0.2000 μs |             - |
| DistinctOnProjection                    |         2.1400 μs |       3.9514 μs |       1.0262 μs |         2.5000 μs |             - |
| SelectDistinctOnProjection              |         1.3000 μs |       5.2938 μs |       1.3748 μs |         0.5000 μs |             - |
| OrderByNameMatrix                       |     2,362.9800 μs |   1,295.2315 μs |     336.3675 μs |     2,437.8000 μs |       34040 B |
| SelectOrderByName                       |     2,175.7700 μs |   2,843.3874 μs |     738.4187 μs |     2,238.7500 μs |       34040 B |
| SelectOrderByNameMatrix                 |     1,307.2250 μs |     781.7487 μs |     120.9765 μs |     1,302.2000 μs |       34040 B |
| OrderByOrdinalMatrix                    |     1,373.3200 μs |     972.2598 μs |     252.4928 μs |     1,474.0000 μs |       38928 B |
| SelectOrderByOrdinal                    |     2,108.5800 μs |   2,078.4913 μs |     539.7776 μs |     1,984.7000 μs |       38928 B |
| SelectOrderByOrdinalMatrix              |     1,059.1500 μs |   1,524.6242 μs |     235.9373 μs |     1,076.0500 μs |       38928 B |
| OrderByNameDescendingMatrix             |     1,949.6200 μs |   1,967.0765 μs |     510.8435 μs |     1,747.4000 μs |       34064 B |
| SelectOrderByNameDescending             |     1,645.0800 μs |   1,492.2379 μs |     387.5295 μs |     1,524.2000 μs |       34064 B |
| SelectOrderByNameDescendingMatrix       |     2,326.9100 μs |   1,726.7855 μs |     448.4407 μs |     2,321.4500 μs |       34064 B |
| NamePaginationMatrix                    |     1,446.9000 μs |   1,922.3596 μs |     499.2307 μs |     1,303.5000 μs |       34768 B |
| SelectNamePaginationMatrix              |     1,802.2300 μs |   1,148.7668 μs |     298.3311 μs |     1,658.2500 μs |       34768 B |
| GroupByNameInitialMatrix                |     1,400.0500 μs |     945.9731 μs |     146.3904 μs |     1,346.4500 μs |       75728 B |
| SelectGroupByNameInitialMatrix          |     2,004.5800 μs |   1,530.4631 μs |     397.4564 μs |     1,758.6000 μs |       75728 B |
| GroupByNameHavingMatrix                 |     1,633.7600 μs |     683.8336 μs |     177.5894 μs |     1,578.0000 μs |       34040 B |
| SelectGroupByNameHaving                 |     1,195.5200 μs |     768.2619 μs |     199.5152 μs |     1,111.7000 μs |       34040 B |
| SelectGroupByNameHavingMatrix           |     2,752.0300 μs |   1,892.7535 μs |     491.5421 μs |     2,528.4500 μs |       34040 B |
| GroupByOrdinalMatrix                    |         1.1600 μs |       4.4374 μs |       1.1524 μs |         0.4000 μs |             - |
| SelectGroupByOrdinal                    |         1.7400 μs |       3.8947 μs |       1.0114 μs |         2.3000 μs |             - |
| SelectGroupByOrdinalMatrix              |         1.8600 μs |       5.8182 μs |       1.5110 μs |         1.4000 μs |             - |
| DistinctOrderByOrdinalMatrix            |     1,995.9600 μs |   3,164.4370 μs |     821.7942 μs |     1,927.9000 μs |       37896 B |
| SelectDistinctOrderByOrdinal            |     1,714.5750 μs |   2,223.5006 μs |     344.0892 μs |     1,876.0000 μs |       37896 B |
| SelectDistinctOrderByOrdinalMatrix      |     2,046.3000 μs |   2,128.3454 μs |     552.7245 μs |     1,936.7000 μs |       37896 B |
| DistinctLikeOrderByOrdinalMatrix        |     1,339.8000 μs |   1,087.5680 μs |     168.3023 μs |     1,381.9000 μs |       34464 B |
| SelectDistinctLikeOrderByOrdinal        |     1,406.8200 μs |   1,076.4039 μs |     279.5387 μs |     1,357.2000 μs |       34464 B |
| SelectDistinctLikeOrderByOrdinalMatrix  |     2,429.2000 μs |   1,387.6070 μs |     360.3571 μs |     2,454.7000 μs |       34464 B |
| JoinTypedExpressionMatrix               |     2,048.9000 μs |   2,313.7741 μs |     358.0591 μs |     2,139.6000 μs |       75160 B |
| JoinNullAggregateMatrix                 |     1,605.4750 μs |     956.4104 μs |     148.0056 μs |     1,604.9000 μs |       78616 B |
| JoinCastNullMatrix                      |     2,489.2800 μs |   3,097.9349 μs |     804.5239 μs |     2,078.2000 μs |       84128 B |
| JoinCastTextComparisonMatrix            |     1,505.3500 μs |   1,266.1500 μs |     195.9381 μs |     1,539.8000 μs |       84792 B |
| JoinHavingCastMatrix                    |     2,336.3750 μs |     776.7582 μs |     120.2042 μs |     2,372.7500 μs |       46352 B |
| JoinLengthNumericMatrix                 |     2,637.4300 μs |   2,053.6375 μs |     533.3231 μs |     2,609.0500 μs |       92728 B |
| JoinTextCaseLengthMatrix                |     2,317.9600 μs |   1,912.1685 μs |     496.5841 μs |     2,175.1000 μs |       96984 B |
| JoinDistinctCaseMatrix                  |     1,706.6750 μs |   1,241.5391 μs |     192.1295 μs |     1,645.8000 μs |       55528 B |
| JoinDistinctHavingMatrix                |     1,962.6250 μs |   1,249.3781 μs |     193.3426 μs |     2,001.1500 μs |       46672 B |
| SelectJoinTypedExpressionMatrix         |     1,300.6000 μs |   2,345.9278 μs |     363.0349 μs |     1,162.4000 μs |       75160 B |
| SelectJoinNullAggregateMatrix           |     1,767.0600 μs |   1,204.2589 μs |     312.7422 μs |     1,662.7000 μs |       78616 B |
| SelectJoinCastNullMatrix                |     2,057.2700 μs |   2,691.3768 μs |     698.9420 μs |     1,871.9500 μs |       84128 B |
| SelectJoinCastTextComparisonMatrix      |     1,516.5750 μs |   1,676.4975 μs |     259.4399 μs |     1,592.5500 μs |       84792 B |
| SelectJoinHavingCastMatrix              |     1,989.5900 μs |   2,264.2834 μs |     588.0272 μs |     2,208.3500 μs |       46352 B |
| SelectJoinLengthNumericMatrix           |     1,957.5000 μs |   1,849.4987 μs |     480.3089 μs |     1,934.9000 μs |       92728 B |
| SelectJoinTextCaseLengthMatrix          |     2,667.4900 μs |   2,916.6571 μs |     757.4466 μs |     2,413.9500 μs |       96984 B |
| SelectJoinDistinctCaseMatrix            |     2,290.6100 μs |   1,986.4940 μs |     515.8862 μs |     2,356.2500 μs |       55528 B |
| SelectJoinDistinctHavingMatrix          |     2,988.6800 μs |   2,958.8525 μs |     768.4046 μs |     3,099.8000 μs |       46672 B |
| SelectJoinTemporalMatrix                |     2,141.4400 μs |   2,284.3972 μs |     593.2507 μs |     2,259.6000 μs |       61152 B |
| SelectJoinWindowMatrix                  |     1,822.1000 μs |   2,114.6560 μs |     327.2454 μs |     1,875.6000 μs |       50496 B |
| SelectJoinWindowTemporalMatrix          |     3,103.7200 μs |   3,922.9429 μs |   1,018.7758 μs |     3,625.8000 μs |       65552 B |
| SelectJoinWindowAggregateTemporalMatrix |     2,207.0800 μs |   1,450.1650 μs |     376.6032 μs |     2,131.0000 μs |       76752 B |
| StringSplitProjection                   |         2.0600 μs |       5.2346 μs |       1.3594 μs |         2.5000 μs |             - |
| SelectStringSplitFunction               |         1.4200 μs |       3.7669 μs |       0.9783 μs |         2.1000 μs |             - |
| ForJsonPathProjection                   |         0.3500 μs |       0.3731 μs |       0.0577 μs |         0.3500 μs |             - |
| SelectForJsonPath                       |         3.0200 μs |       5.8550 μs |       1.5205 μs |         3.5000 μs |             - |
| JoinWindowTemporalMatrix                |     1,928.5800 μs |   1,711.7157 μs |     444.5271 μs |     1,934.4000 μs |       65552 B |
| JoinTemporalMatrix                      |     1,767.5200 μs |   1,608.3929 μs |     417.6945 μs |     1,656.1000 μs |       61152 B |
| JoinWindowMatrix                        |     1,066.8750 μs |     433.7384 μs |      67.1215 μs |     1,093.6500 μs |       50496 B |
| JoinWindowAggregateTemporalMatrix       |     2,235.9800 μs |   1,233.8002 μs |     320.4140 μs |     2,447.3000 μs |       76752 B |
| ApplyTemporalComposite                  |     5,259.7000 μs |   4,691.6023 μs |   1,218.3942 μs |     5,199.7000 μs |      109448 B |
| SelectApplyTemporalComposite            |     3,500.5000 μs |   2,316.3787 μs |     358.4622 μs |     3,632.0500 μs |      109448 B |
| ApplyWindowTemporalComposite            |     5,490.3800 μs |   6,207.8777 μs |   1,612.1661 μs |     5,808.7000 μs |      161880 B |
| SelectApplyWindowTemporalComposite      |     4,124.9200 μs |   1,662.9103 μs |     431.8525 μs |     3,985.2000 μs |      161880 B |
| PartitionPruningSelect                  |     2,459.4100 μs |   1,344.0353 μs |     349.0417 μs |     2,598.8500 μs |       22952 B |
| SelectPartitionPruning                  |     1,554.4800 μs |   1,308.8423 μs |     339.9022 μs |     1,599.8000 μs |       22952 B |
| WindowLead                              |     1,020.8600 μs |     674.3753 μs |     175.1331 μs |       998.4000 μs |       24528 B |
| WindowRankDenseRank                     |     1,312.6300 μs |     526.9865 μs |     136.8567 μs |     1,331.8500 μs |       56832 B |
| WindowFirstLastValue                    |       998.1250 μs |     213.3712 μs |      33.0194 μs |       991.3500 μs |       61608 B |
| WindowNtile                             |     2,787.1900 μs |   1,410.0943 μs |     366.1970 μs |     2,636.7500 μs |       44400 B |
| WindowPercentRankCumeDist               |     2,387.1200 μs |   1,018.0659 μs |     264.3885 μs |     2,522.4000 μs |       61816 B |
| WindowNthValue                          |     1,613.9750 μs |   2,355.6262 μs |     364.5358 μs |     1,660.0500 μs |       49600 B |
| SelectWindowRankDenseRank               |     2,623.3400 μs |   2,447.4868 μs |     635.6046 μs |     2,804.1000 μs |       56832 B |
| SelectWindowFirstLastValue              |     2,932.9600 μs |   2,037.6629 μs |     529.1746 μs |     3,035.7000 μs |       61608 B |
| SelectWindowNtile                       |     1,468.4200 μs |     998.0751 μs |     259.1969 μs |     1,556.8000 μs |       44400 B |
| SelectWindowPercentRankCumeDist         |     2,574.7800 μs |   1,288.7597 μs |     334.6868 μs |     2,484.1000 μs |       61816 B |
| SelectWindowNthValue                    |     3,297.7000 μs |   4,771.3659 μs |   1,239.1086 μs |     3,763.9000 μs |       49600 B |
| InsertBatch10                           |   595,895.2000 μs | 159,873.4447 μs |  41,518.6260 μs |   609,005.1000 μs |       65216 B |
| BatchInsert10                           |   555,241.2000 μs | 199,909.5455 μs |  51,915.8742 μs |   572,100.1000 μs |       38088 B |
| BatchInsert100                          |   569,316.3500 μs |  92,971.7442 μs |  24,144.4668 μs |   572,343.1500 μs |       87784 B |
| BatchMixedReadWrite                     |   578,043.9200 μs |  89,973.0000 μs |  23,365.7024 μs |   571,001.2000 μs |       38496 B |
| BatchScalar                             |   638,790.5250 μs | 225,608.6709 μs |  34,913.1915 μs |   635,022.0500 μs |       55736 B |
| BatchNonQuery                           |   552,642.7200 μs |  54,547.2771 μs |  14,165.7547 μs |   556,004.4000 μs |       40920 B |
| BatchReaderMultiResult                  |   581,851.8600 μs | 120,467.4135 μs |  31,285.0048 μs |   580,077.3000 μs |       55112 B |
| BatchTransactionControl                 |   551,529.7200 μs |  70,616.7969 μs |  18,338.9579 μs |   547,076.8000 μs |       15176 B |
| ParseMultiStatementBatch                |         4.0000 μs |      11.4131 μs |       2.9640 μs |         2.2000 μs |        2488 B |
| RowCountInBatch                         |   572,498.5600 μs | 155,200.6282 μs |  40,305.1104 μs |   564,879.3000 μs |       35608 B |
| BatchRowCountInBatch                    |   595,251.9100 μs | 201,435.7426 μs |  52,312.2228 μs |   574,250.0500 μs |       35608 B |
| RowCountAfterInsert                     |   550,213.0200 μs |  64,836.0259 μs |  16,837.7101 μs |   548,606.7000 μs |       11992 B |
| RowCountAfterUpdate                     |   610,315.8900 μs | 344,995.0935 μs |  89,594.1304 μs |   607,375.8500 μs |       18088 B |
| RowCountAfterSelect                     |     2,245.9000 μs |   1,903.6029 μs |     494.3596 μs |     2,311.0000 μs |       29344 B |
| ConnectionOpen                          |     5,698.1200 μs |   4,713.1198 μs |   1,223.9823 μs |     5,829.8000 μs |       12960 B |
| CreateSchema                            |   635,366.1300 μs | 245,427.1651 μs |  63,736.6555 μs |   657,173.4500 μs |        6576 B |
| CreateTable                             |   527,461.1800 μs |  80,725.9077 μs |  20,964.2619 μs |   536,572.1000 μs |        6576 B |
| InsertSingle                            |   566,079.8000 μs |  79,102.0478 μs |  20,542.5506 μs |   573,573.3000 μs |       33816 B |
| InsertCustomStartId                     |   613,269.6400 μs | 215,412.9653 μs |  55,942.0631 μs |   613,404.5000 μs |       58720 B |
| InsertDefaultColumns                    |   620,346.7000 μs | 200,997.0271 μs |  52,198.2897 μs |   597,491.7000 μs |       52040 B |
| InsertNullableColumns                   |   384,405.5600 μs | 215,856.4715 μs |  56,057.2403 μs |   394,149.1000 μs |       49856 B |
| InsertNotNullWithoutDefault             |   315,528.9000 μs | 131,840.3006 μs |  20,402.4324 μs |   312,377.4500 μs |       20912 B |
| CheckConstraintsValidInsert             |   374,522.3200 μs |  76,775.5515 μs |  19,938.3670 μs |   372,783.4000 μs |       51096 B |
| CheckConstraintsInvalidInsert           |   373,336.6200 μs |  27,218.5784 μs |   7,068.5784 μs |   374,463.0000 μs |       48704 B |
| CheckConstraintsInvalidUpdate           |   515,538.8200 μs | 391,753.9502 μs | 101,737.2570 μs |   515,082.0000 μs |       61344 B |
| InsertBatch100                          | 1,130,425.0400 μs | 269,035.3143 μs |  69,867.6169 μs | 1,108,098.0000 μs |      379272 B |
| InsertBatch100Parallel                  | 1,641,670.0200 μs | 171,076.4638 μs |  44,428.0145 μs | 1,652,490.1000 μs |     1736528 B |
| SelectByPk                              |     2,232.8500 μs |   1,981.3671 μs |     306.6187 μs |     2,363.3500 μs |       22512 B |
| SelectJoin                              |     1,818.9800 μs |   1,583.0387 μs |     411.1101 μs |     1,787.3000 μs |       22168 B |
| SelectJoinCount                         |     1,307.7500 μs |     727.4885 μs |     112.5796 μs |     1,287.9500 μs |       22168 B |
| AllRowsCount                            |     8,077.0500 μs |   3,266.9281 μs |     505.5607 μs |     8,295.1000 μs |       34640 B |
| SelectAllRowsCount                      |    10,541.1750 μs |   2,509.3795 μs |     388.3293 μs |    10,662.2500 μs |       34640 B |
| AllRowsSnapshot                         |    11,421.7600 μs |   9,366.1674 μs |   2,432.3639 μs |     9,778.1000 μs |       28160 B |
| SelectAllRowsSnapshot                   |     9,490.6750 μs |   5,615.4826 μs |     869.0021 μs |     9,419.4500 μs |       28160 B |
| UpdateByPk                              |   523,617.9800 μs |  28,024.1206 μs |   7,277.7751 μs |   525,327.3000 μs |       38912 B |
| UpdateDeleteRoundTrip                   |   492,399.5000 μs |  88,179.7472 μs |  22,900.0004 μs |   490,255.2000 μs |       60904 B |
| ParameterUpdateDeleteRoundTrip          |   405,890.1200 μs | 266,282.8881 μs |  69,152.8206 μs |   380,532.6000 μs |       60696 B |
| DeleteByPk                              |   374,608.9250 μs |  67,248.5827 μs |  10,406.7926 μs |   379,177.7500 μs |       39672 B |
| ParameterProjection                     |   342,858.6600 μs |  46,839.8798 μs |  12,164.1681 μs |   342,399.4000 μs |       77296 B |
| ParameterInsertSingle                   |   365,979.1600 μs |  54,708.0104 μs |  14,207.4966 μs |   366,098.5000 μs |       45400 B |
| ParameterInsertRoundTrip                |   375,876.0000 μs |  99,221.9014 μs |  15,354.6991 μs |   379,644.9000 μs |      164808 B |
| ParameterInsertNullRoundTrip            |   500,941.5400 μs | 249,206.3107 μs |  64,718.0876 μs |   460,280.1000 μs |       73312 B |
| ParameterSelectByNameMatrix             |     2,755.3400 μs |   1,461.9288 μs |     379.6583 μs |     2,749.6000 μs |       29432 B |
| ParameterSelectByIdMatrix               |     2,094.0600 μs |   3,070.6220 μs |     797.4308 μs |     2,160.7000 μs |       29648 B |
| ParameterRoundTripMatrix                |   464,714.5700 μs |  32,147.2687 μs |   8,348.5436 μs |   466,172.9500 μs |       73272 B |
| ParameterTypeMatrix                     |   478,657.3800 μs | 144,211.9036 μs |  37,451.3735 μs |   480,220.4000 μs |      101168 B |
| ParameterDateCurrencyMatrix             |   459,161.4500 μs | 116,062.0539 μs |  17,960.7313 μs |   465,016.4000 μs |       45888 B |
| SelectParameterByName                   |     1,920.5600 μs |   2,365.3813 μs |     614.2820 μs |     1,860.4000 μs |       29432 B |
| SelectParameterById                     |     1,536.8300 μs |   3,421.1365 μs |     888.4583 μs |     1,218.5500 μs |       29648 B |
| SelectParameterRoundTripMatrix          |   496,155.7250 μs |  48,541.5718 μs |   7,511.8620 μs |   498,810.7500 μs |       73480 B |
| SelectParameterTypeMatrix               |   506,289.7500 μs |  82,428.5671 μs |  12,755.9120 μs |   510,202.3000 μs |      101376 B |
| SelectParameterDateCurrencyMatrix       |   489,600.2500 μs |  96,609.3336 μs |  14,950.4013 μs |   492,586.6000 μs |       46096 B |
| TypedFieldStorageMatrix                 |   566,501.8000 μs |  68,047.3892 μs |  10,530.4088 μs |   569,869.9000 μs |      311616 B |
| TypedFieldFunctionMatrix                |   549,013.9500 μs |  84,417.6351 μs |  13,063.7225 μs |   549,768.0500 μs |      124200 B |
| TypedFieldCalculationMatrix             |   578,209.9200 μs | 132,653.0112 μs |  34,449.5658 μs |   589,200.3000 μs |      116152 B |
| TypedFieldAndFunctionBlend              |   626,646.7600 μs | 117,172.3128 μs |  30,429.2776 μs |   634,865.5000 μs |      254312 B |
| TypedFieldCompoundPredicateMatrix       |   601,121.6200 μs | 198,433.5927 μs |  51,532.5740 μs |   584,622.0000 μs |       40296 B |
| TypedFieldCastCalculationMatrix         |   576,963.1600 μs | 177,253.0620 μs |  46,032.0574 μs |   574,390.2000 μs |      122576 B |
| CastCalculationMatrix                   |   686,924.8800 μs | 186,015.4239 μs |  48,307.6150 μs |   675,400.4000 μs |      122576 B |
| TypedFieldNullComparisonMatrix          |   583,314.9900 μs | 106,412.4510 μs |  27,634.9756 μs |   598,875.9500 μs |      106000 B |
| NullComparisonMatrix                    |   555,797.6100 μs |  87,504.5518 μs |  22,724.6543 μs |   544,999.0500 μs |      106000 B |
| TypedFieldTextLengthMatrix              |   559,558.1400 μs |  83,998.7930 μs |  21,814.2198 μs |   560,250.7000 μs |      108920 B |
| TextLengthMatrix                        |   598,118.0600 μs | 163,723.3642 μs |  42,518.4378 μs |   573,785.7000 μs |      109128 B |
| TypedFieldTextCaseMatrix                |   558,899.7600 μs |  88,156.9219 μs |  22,894.0727 μs |   562,782.5000 μs |      128928 B |
| TextCaseMatrix                          |   579,330.9000 μs |  55,185.4856 μs |   8,540.0150 μs |   582,662.9500 μs |      129136 B |
| TypedFieldPredicateMatrix               |   556,692.8750 μs | 165,093.5428 μs |  25,548.4085 μs |   566,676.0500 μs |       89888 B |
| StoredProcedureCall                     |         1.4100 μs |       3.7591 μs |       0.9762 μs |         1.9500 μs |             - |
| SequenceNextValue                       |    25,835.7000 μs |  16,694.6916 μs |   2,583.5220 μs |    25,531.1500 μs |       47840 B |
| SequenceNextValues                      |    25,877.8000 μs |   5,828.0544 μs |   1,513.5272 μs |    26,180.0000 μs |       47840 B |
| SequenceCurrentValue                    |    33,813.7000 μs |  11,550.1042 μs |   2,999.5254 μs |    34,577.4000 μs |       86608 B |
| SequenceInsertRoundTrip                 |   589,329.3000 μs |  96,364.5099 μs |  14,912.5146 μs |   587,154.6000 μs |       84416 B |
| SequenceInsertExpression                |   582,187.9000 μs |  97,619.4449 μs |  25,351.4599 μs |   586,910.2000 μs |       45424 B |
| SequenceSelectProjection                |    27,943.8500 μs |   6,885.3952 μs |   1,065.5225 μs |    27,776.2500 μs |       28600 B |
| SequenceExpressionFilter                |   560,512.9500 μs |  86,907.8623 μs |  22,569.6959 μs |   568,600.0500 μs |       58056 B |
| SequenceCaseWhereMatrix                 |    24,447.7200 μs |  16,663.8876 μs |   4,327.5587 μs |    22,341.0000 μs |       73552 B |
| SequenceTemporalMatrix                  |    28,602.5800 μs |  10,435.6899 μs |   2,710.1155 μs |    28,639.4000 μs |       72648 B |
| SequenceJoinAggregate                   | 1,195,900.5200 μs | 186,610.8419 μs |  48,462.2431 μs | 1,176,875.4000 μs |      231672 B |
| ExecutionPlan                           |     1,918.5250 μs |   3,287.2004 μs |     508.6979 μs |     2,092.9500 μs |       21720 B |
| ExecutionPlanSelect                     |     2,232.5000 μs |   2,714.4513 μs |     420.0643 μs |     2,386.6500 μs |       21720 B |
| ExecutionPlanJoin                       |     2,138.9000 μs |   1,718.3609 μs |     446.2529 μs |     2,427.7000 μs |       22200 B |
| ExecutionPlanDml                        |     4,816.2500 μs |   3,277.0659 μs |     507.1296 μs |     4,741.0000 μs |        3920 B |
| DebugTraceSelect                        |     2,087.3100 μs |   2,924.0903 μs |     759.3770 μs |     1,919.6500 μs |       22176 B |
| DebugTraceBatch                         |    14,477.1750 μs |   5,281.1420 μs |     817.2626 μs |    14,507.4000 μs |       11968 B |
| DebugTraceJson                          |         7.2750 μs |       5.6427 μs |       0.8732 μs |         7.3000 μs |         960 B |
| LastExecutionPlansHistory               |     2,185.1000 μs |   3,298.7854 μs |     510.4907 μs |     2,174.7000 μs |       41224 B |
| ParseStringAggregateWithinGroup         |         5.0800 μs |      15.8050 μs |       4.1045 μs |         4.2000 μs |        1144 B |
| Upsert                                  |   516,884.7400 μs | 120,876.8290 μs |  31,391.3287 μs |   519,178.3000 μs |       40008 B |
| MergeInsertThenUpdate                   |         0.4750 μs |       1.4329 μs |       0.2217 μs |         0.5000 μs |             - |
| UpsertInsertThenUpdate                  |   550,801.0000 μs | 103,765.6163 μs |  26,947.6011 μs |   544,763.3000 μs |       61008 B |
| StringAggregate                         |     1,917.2200 μs |   2,555.0878 μs |     663.5482 μs |     2,132.5000 μs |       22120 B |
| DateScalar                              |     1,754.6200 μs |   2,008.2009 μs |     521.5234 μs |     1,764.6000 μs |       21824 B |
| ScalarTemporalMatrix                    |     6,699.4600 μs |   9,306.4188 μs |   2,416.8474 μs |     5,474.2000 μs |      101120 B |
| MathFunctions                           |     9,578.5800 μs |   2,135.9653 μs |     554.7034 μs |     9,276.8000 μs |      236280 B |
| MathLogBaseFunction                     |         2.7000 μs |       3.0309 μs |       0.4690 μs |         2.7500 μs |             - |
| MathLog2Function                        |         1.1600 μs |       4.3786 μs |       1.1371 μs |         0.5000 μs |             - |
| MathPiFunction                          |         1.8600 μs |       4.5934 μs |       1.1929 μs |         2.4000 μs |             - |
| MathRandFunction                        |     1,306.7400 μs |     775.0241 μs |     201.2713 μs |     1,326.3000 μs |       21672 B |
| MathRemainderFunction                   |         1.1750 μs |       4.8751 μs |       0.7544 μs |         0.8500 μs |             - |
| MathTruncFunction                       |         2.6400 μs |       1.2944 μs |       0.3362 μs |         2.7000 μs |             - |
| MathCotFunction                         |     1,534.2400 μs |     931.0286 μs |     241.7852 μs |     1,636.8000 μs |       21672 B |
| MySqlUtilityMathFunctions               |         0.2500 μs |       1.1192 μs |       0.1732 μs |         0.2000 μs |             - |
| GreatestLeastModFunctions               |         2.1000 μs |       3.1401 μs |       0.8155 μs |         2.4000 μs |             - |
| Db2AliasMathFunctions                   |     5,732.9800 μs |   1,364.7535 μs |     354.4221 μs |     5,702.0000 μs |       80416 B |
| FirebirdAliasMathFunctions              |         3.8600 μs |       9.0781 μs |       2.3575 μs |         4.1000 μs |             - |
| MathTranscendentalFunctions             |     6,906.9400 μs |   1,812.0560 μs |     470.5852 μs |     6,879.9000 μs |      157768 B |
| SqlServerMetadataFunctions              |       132.2600 μs |      53.5991 μs |      13.9195 μs |       133.8000 μs |       24608 B |
| ScopeIdentity                           |       180.2750 μs |     121.7102 μs |      18.8348 μs |       186.8000 μs |       24184 B |
| SqlServerSystemFunctions                |       119.7750 μs |     118.2072 μs |      18.2927 μs |       125.0000 μs |       24520 B |
| SqlServerSpecialFunctions               |        90.1250 μs |      83.3177 μs |      12.8935 μs |        85.6500 μs |       24256 B |
| SqlServerContextFunctions               |       104.4750 μs |      95.9214 μs |      14.8439 μs |       100.2500 μs |       24288 B |
| SqlServerTransactionStateFunctions      |       120.0200 μs |     119.6260 μs |      31.0665 μs |       122.5000 μs |       24328 B |
| SqlServerSessionFunctions               |       152.1400 μs |     131.5209 μs |      34.1556 μs |       155.7000 μs |       24448 B |
| StringBasicFunctions                    |        84.5750 μs |      41.4924 μs |       6.4210 μs |        82.2500 μs |       24216 B |
| StringUtilityFunctions                  |       207.5600 μs |     150.6753 μs |      39.1299 μs |       187.9000 μs |       24296 B |
| StringMetadataFunctions                 |        75.1750 μs |      44.5655 μs |       6.8966 μs |        73.3500 μs |       24264 B |
| StringEscape                            |         3.1800 μs |       6.1574 μs |       1.5991 μs |         3.7000 μs |             - |
| Translate                               |         0.6000 μs |       2.0435 μs |       0.3162 μs |         0.5500 μs |             - |
| FormatMessage                           |         1.4900 μs |       5.6893 μs |       1.4775 μs |         0.6500 μs |             - |
| IsJson                                  |         1.5900 μs |       5.3675 μs |       1.3939 μs |         1.2500 μs |             - |
| Format                                  |         1.0200 μs |       3.9212 μs |       1.0183 μs |         0.4000 μs |             - |
| ParseFamily                             |       126.0800 μs |      33.8653 μs |       8.7947 μs |       130.2000 μs |       24160 B |
| Soundex                                 |        90.5000 μs |      45.5544 μs |       7.0496 μs |        87.2000 μs |       24136 B |
| Compression                             |        82.2500 μs |      39.0955 μs |       6.0501 μs |        80.7500 μs |       24176 B |
| ApproxCountDistinct                     |       114.1600 μs |      72.2540 μs |      18.7641 μs |       119.0000 μs |       24336 B |
| PercentileAggregateFunctions            |         2.6750 μs |       4.2661 μs |       0.6602 μs |         2.6000 μs |             - |
| SqlServerAggregateFunctions             |        82.2250 μs |      46.3176 μs |       7.1677 μs |        79.7500 μs |       24464 B |
| StringAggregateOrdered                  |     1,553.6500 μs |     476.0665 μs |      73.6718 μs |     1,573.6500 μs |       22120 B |
| StringAggregateDistinct                 |     1,408.3900 μs |     620.1456 μs |     161.0498 μs |     1,417.5500 μs |       22288 B |
| StringAggregateCustomSeparator          |     1,369.8500 μs |     634.9422 μs |     164.8925 μs |     1,350.2500 μs |       22120 B |
| StringAggregateLargeGroup               |     1,697.2800 μs |   1,443.7771 μs |     374.9443 μs |     1,494.5000 μs |       22176 B |
| StringAggregateSummaryMatrix            |     4,641.8750 μs |   1,615.5768 μs |     250.0123 μs |     4,628.4500 μs |       81008 B |
| StringAggregateGroupCaseMatrix          |     1,253.8000 μs |     837.1009 μs |     129.5423 μs |     1,248.1000 μs |       50120 B |
| StringAggregationSummaryMatrix          |     4,102.1400 μs |   2,437.2698 μs |     632.9512 μs |     4,100.1000 μs |       81008 B |
| StringAggregationGroupCaseMatrix        |     1,544.3600 μs |   1,345.9546 μs |     349.5401 μs |     1,469.0000 μs |       50120 B |
| StringAggregationVariants               |    14,398.7300 μs |  19,353.9618 μs |   5,026.1624 μs |    16,449.3500 μs |      102632 B |
| SequenceNextValue                       |    25,748.3250 μs |  10,377.2610 μs |   1,605.8926 μs |    26,260.5500 μs |       47840 B |
| ParseJsonExtract                        |         6.5200 μs |      15.9962 μs |       4.1542 μs |         8.4000 μs |         800 B |
| JsonInsertCast                          |     2,175.3600 μs |     946.2481 μs |     245.7376 μs |     2,109.6000 μs |       21712 B |
| JsonInsertCastReturnsNull               |     1,976.2600 μs |   3,341.5823 μs |     867.7983 μs |     1,597.4000 μs |       21712 B |
| JsonScalarRead                          |     2,709.0400 μs |   2,235.4120 μs |     580.5294 μs |     2,903.8000 μs |       21880 B |
| JsonPathRead                            |     1,433.3000 μs |   1,511.7542 μs |     233.9456 μs |     1,415.5000 μs |       21952 B |
| JsonMissingPathRead                     |     2,047.8000 μs |     779.4890 μs |     120.6268 μs |     2,103.5000 μs |       21656 B |
| JsonMissingPathReturnsNull              |     1,721.7000 μs |     685.5379 μs |     178.0320 μs |     1,633.5000 μs |       21656 B |
| JsonQueryRootFragment                   |     2,092.7250 μs |   1,011.7178 μs |     156.5645 μs |     2,132.9000 μs |       22048 B |
| JsonModifyReplace                       |         1.6800 μs |       5.8360 μs |       1.5156 μs |         0.9000 μs |             - |
| JsonTypedFieldMatrix                    |   435,124.6800 μs |  87,861.1904 μs |  22,817.2722 μs |   430,764.5000 μs |      135576 B |
| JsonEachFromArray                       |         1.5800 μs |       5.6880 μs |       1.4772 μs |         0.7000 μs |             - |
| JsonEachFromObject                      |         1.8100 μs |       6.7776 μs |       1.7601 μs |         0.8500 μs |             - |
| JsonTreeStructure                       |         3.0000 μs |       6.2802 μs |       1.6310 μs |         3.7000 μs |             - |
| OpenJsonArray                           |         2.1400 μs |       2.9401 μs |       0.7635 μs |         2.4000 μs |             - |
| CreateTableWithFK                       |   906,583.7250 μs | 202,594.7616 μs |  31,351.7636 μs |   897,504.8500 μs |       18584 B |
| CreateTableWithFKInsert                 | 1,092,683.5000 μs | 108,279.0132 μs |  16,756.2971 μs | 1,090,979.5000 μs |       18696 B |
| InsertInTableWithFK                     | 1,115,069.4250 μs |  66,011.9794 μs |  10,215.4269 μs | 1,115,677.1000 μs |       18696 B |
| DropTable                               |   636,491.5200 μs | 313,117.3931 μs |  81,315.5928 μs |   653,127.9000 μs |        6368 B |
| TempTableCreateAndUse                   |    34,505.2000 μs |   6,978.9490 μs |   1,812.4109 μs |    34,980.4000 μs |       37096 B |
| TempTableCrossConnectionIsolation       |     7,744.7750 μs |   1,735.2537 μs |     268.5324 μs |     7,748.7000 μs |       42216 B |
| ResetVolatileData                       |     8,665.4800 μs |     289.4873 μs |      75.1789 μs |     8,655.5000 μs |       16000 B |
| ResetAllVolatileData                    |    10,899.6500 μs |   4,369.5302 μs |     676.1896 μs |    11,152.5000 μs |       16000 B |
| ConnectionReopenAfterClose              |     8,806.1000 μs |   2,859.8203 μs |     742.6863 μs |     8,971.9000 μs |       14952 B |
| FluentSchemaBuild                       |         1.8200 μs |       5.9617 μs |       1.5482 μs |         1.2000 μs |         216 B |
| FluentSeed100                           |         7.8000 μs |       9.9131 μs |       1.5341 μs |         7.4500 μs |        8040 B |
| FluentSeed1000                          |        41.2000 μs |      27.2274 μs |       4.2135 μs |        40.1500 μs |       80040 B |
| FluentScenarioCompose                   |         9.7800 μs |      24.5301 μs |       6.3704 μs |        11.2000 μs |        1320 B |
| SchemaSnapshotExport                    |         8.0200 μs |      20.5251 μs |       5.3303 μs |         5.5000 μs |         264 B |
| SchemaSnapshotToJson                    |        13.1500 μs |      20.8291 μs |       5.4093 μs |        15.7500 μs |         344 B |
| SchemaSnapshotLoadJson                  |        12.6000 μs |      19.9306 μs |       5.1759 μs |        12.1000 μs |         368 B |
| SchemaSnapshotApply                     |        10.0000 μs |      23.4937 μs |       6.1012 μs |         7.0000 μs |         264 B |
| SchemaSnapshotRoundTrip                 |        50.1200 μs |      88.0175 μs |      22.8579 μs |        52.6000 μs |        1040 B |
| SchemaSnapshotCompare                   |        53.1750 μs |      24.9513 μs |       3.8612 μs |        53.2000 μs |        4856 B |
| TemporalCurrentTimestamp                |     1,343.0700 μs |     623.3533 μs |     161.8829 μs |     1,283.9500 μs |       21824 B |
| TemporalDateAdd                         |     1,474.5500 μs |     765.2001 μs |     118.4156 μs |     1,461.3000 μs |       21736 B |
| TemporalNowWhere                        |     1,234.2750 μs |   1,001.1063 μs |     154.9223 μs |     1,178.0500 μs |       21888 B |
| TemporalNowOrderBy                      |     1,330.1200 μs |   1,377.3571 μs |     357.6953 μs |     1,263.4000 μs |       22040 B |
| TemporalFieldMatrix                     |   507,519.6300 μs |  33,992.6620 μs |   8,827.7864 μs |   506,123.4500 μs |      105824 B |
| TemporalComparisonMatrix                |   525,200.5000 μs | 101,149.6606 μs |  15,653.0219 μs |   530,935.7500 μs |       83864 B |
| TemporalArithmeticMatrix                |   515,474.3400 μs |  79,394.0185 μs |  20,618.3745 μs |   511,414.6000 μs |       94040 B |
| TemporalDateTrunc                       |         1.9400 μs |       3.6894 μs |       0.9581 μs |         2.5000 μs |             - |
| TemporalTimeZoneOffset                  |         3.5000 μs |       3.9834 μs |       0.6164 μs |         3.4500 μs |             - |
| TemporalFromParts                       |         3.6750 μs |       2.0688 μs |       0.3202 μs |         3.7000 μs |             - |
| TemporalEndOfMonth                      |         0.5000 μs |       1.3959 μs |       0.2160 μs |         0.4500 μs |             - |
| TemporalDateDiffBig                     |         0.6750 μs |       2.8105 μs |       0.4349 μs |         0.6500 μs |             - |
| SavepointCreate                         |     1,579.0200 μs |     711.2063 μs |     184.6980 μs |     1,545.9000 μs |        3680 B |
| RollbackToSavepoint                     |   499,304.7500 μs |  51,147.3048 μs |   7,915.1020 μs |   500,693.2500 μs |       43776 B |
| ReleaseSavepoint                        |     2,221.4800 μs |   1,701.0460 μs |     441.7563 μs |     2,185.0000 μs |        6008 B |
| NestedSavepointFlow                     |   522,086.8400 μs |  51,539.4282 μs |  13,384.6259 μs |   528,054.9000 μs |       51640 B |
| TransactionCommit                       |   496,467.8400 μs |  36,642.4461 μs |   9,515.9269 μs |   490,982.8000 μs |       35912 B |
| TransactionRollback                     |   507,060.8900 μs |  75,452.0811 μs |  19,594.6659 μs |   515,950.8500 μs |       35912 B |
| TransactionalUpdateDeleteCommit         |   526,638.4200 μs |  78,411.4697 μs |  20,363.2097 μs |   533,506.5000 μs |       61064 B |
| ParameterTransactionCommit              |   528,252.4200 μs |  53,944.9103 μs |  14,009.3219 μs |   522,898.1000 μs |      164320 B |
| ParameterTransactionRollback            |   500,822.9600 μs |  76,229.1455 μs |  19,796.4670 μs |   497,688.7000 μs |       91384 B |
| TempTableRollback                       |     3,730.1600 μs |     642.6602 μs |     166.8968 μs |     3,723.5000 μs |       27232 B |
