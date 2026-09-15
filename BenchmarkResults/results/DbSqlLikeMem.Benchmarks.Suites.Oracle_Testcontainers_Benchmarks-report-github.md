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
| Method                                  | Mean [μs]        | Error [μs]        | StdDev [μs]     | Median [μs]       | Gen0      | Gen1      | Allocated [B] |
|---------------------------------------- |-----------------:|------------------:|----------------:|------------------:|----------:|----------:|--------------:|
| CteSimple                               |     1,543.350 μs |     1,276.0028 μs |     197.4628 μs |     1,627.2500 μs |         - |         - |      138960 B |
| SelectCteSimple                         |     1,455.860 μs |       797.2986 μs |     207.0559 μs |     1,479.6000 μs |         - |         - |      138960 B |
| WindowRowNumber                         |     1,712.680 μs |     1,094.3391 μs |     284.1964 μs |     1,829.6000 μs |         - |         - |      140360 B |
| WindowLag                               |     1,618.580 μs |     1,357.9425 μs |     352.6534 μs |     1,496.4000 μs |         - |         - |      139824 B |
| SelectExistsPredicate                   |     1,456.900 μs |       507.4756 μs |      78.5324 μs |     1,428.5000 μs |         - |         - |      140224 B |
| SelectNotExistsPredicate                |     1,956.160 μs |     1,529.4394 μs |     397.1905 μs |     1,804.6000 μs |         - |         - |      140088 B |
| SelectLeftJoinAntiJoin                  |     1,824.640 μs |     1,360.8458 μs |     353.4073 μs |     1,753.0000 μs |         - |         - |      140080 B |
| SelectCorrelatedCount                   |     1,684.600 μs |       789.3565 μs |     204.9934 μs |     1,715.3000 μs |         - |         - |      141680 B |
| SelectScalarCaseMatrix                  |     2,104.180 μs |     1,974.4053 μs |     512.7468 μs |     2,169.4000 μs |         - |         - |      168600 B |
| GroupByHaving                           |     1,171.125 μs |       333.5081 μs |      51.6107 μs |     1,162.7000 μs |         - |         - |      139512 B |
| SelectGroupByHaving                     |     1,642.000 μs |       621.7303 μs |     161.4614 μs |     1,596.7000 μs |         - |         - |      139512 B |
| UnionAllProjection                      |     2,310.650 μs |     2,499.1162 μs |     386.7410 μs |     2,362.3000 μs |         - |         - |      139320 B |
| SelectUnionAllProjection                |     1,595.060 μs |     1,549.4443 μs |     402.3858 μs |     1,413.2000 μs |         - |         - |      139320 B |
| UnionDistinctProjection                 |     1,492.880 μs |       967.0528 μs |     251.1405 μs |     1,510.3000 μs |         - |         - |      139448 B |
| SelectUnionDistinctProjection           |     1,463.110 μs |     1,333.2480 μs |     346.2403 μs |     1,307.9500 μs |         - |         - |      139448 B |
| DistinctProjection                      |     1,325.550 μs |       633.5311 μs |      98.0396 μs |     1,351.9000 μs |         - |         - |      139016 B |
| SelectDistinctProjection                |     1,174.525 μs |       647.9021 μs |     100.2636 μs |     1,169.1000 μs |         - |         - |      139016 B |
| MultiJoinAggregate                      |     1,760.120 μs |     1,453.7498 μs |     377.5342 μs |     1,608.4000 μs |         - |         - |      142160 B |
| SelectMultiJoinAggregate                |     1,484.170 μs |       672.5034 μs |     174.6470 μs |     1,579.9500 μs |         - |         - |      142160 B |
| SelectScalarSubquery                    |     1,284.300 μs |       836.1249 μs |     217.1390 μs |     1,199.3000 μs |         - |         - |      139224 B |
| SelectInSubquery                        |     1,599.650 μs |       437.1276 μs |     113.5206 μs |     1,551.2500 μs |         - |         - |      140144 B |
| SelectNotInSubquery                     |     1,291.440 μs |       618.5981 μs |     160.6480 μs |     1,289.9000 μs |         - |         - |      140000 B |
| SelectBetweenLikeOrderByMatrix          |     1,395.125 μs |     1,142.5447 μs |     176.8101 μs |     1,400.2500 μs |         - |         - |      147080 B |
| CrossApplyProjection                    |     2,242.025 μs |       924.4234 μs |     143.0555 μs |     2,238.6500 μs |         - |         - |      141288 B |
| SelectCrossApplyProjection              |     4,195.850 μs |     1,145.6904 μs |     177.2969 μs |     4,189.4500 μs |         - |         - |      141288 B |
| OuterApplyProjection                    |     2,313.150 μs |     1,399.2241 μs |     363.3741 μs |     2,464.5500 μs |         - |         - |      141456 B |
| SelectOuterApplyProjection              |     1,414.660 μs |       865.6321 μs |     224.8019 μs |     1,359.0000 μs |         - |         - |      141456 B |
| PagedNameProjection                     |     1,514.850 μs |       871.6685 μs |     226.3695 μs |     1,469.4500 μs |         - |         - |      146688 B |
| SelectPagedNameProjection               |     1,550.200 μs |     1,227.1566 μs |     318.6887 μs |     1,700.5000 μs |         - |         - |      146688 B |
| ParseSimpleSelect                       |         7.190 μs |         5.4565 μs |       1.4170 μs |         6.7500 μs |         - |         - |         360 B |
| ParseComplexJoin                        |         7.880 μs |         8.0790 μs |       2.0981 μs |         8.3000 μs |         - |         - |        2184 B |
| ParseInsertReturning                    |         6.580 μs |         8.0973 μs |       2.1029 μs |         6.8000 μs |         - |         - |        1040 B |
| ParseOnConflictDoUpdate                 |         9.100 μs |         4.2094 μs |       1.0932 μs |         9.4000 μs |         - |         - |        1616 B |
| ParseAutoDialectTopLimitFetch           |         6.120 μs |         8.7783 μs |       2.2797 μs |         6.0000 μs |         - |         - |         648 B |
| PivotCount                              |     1,564.760 μs |       576.2480 μs |     149.6498 μs |     1,577.5000 μs |         - |         - |      139408 B |
| SelectPivotCount                        |     1,824.680 μs |       978.3577 μs |     254.0764 μs |     1,687.7000 μs |         - |         - |      139408 B |
| ReturningInsert                         |   199,108.420 μs |   242,206.7609 μs |  62,900.3268 μs |   241,994.1000 μs |         - |         - |      157264 B |
| BatchReturningInsert                    |   208,298.960 μs |   331,887.9107 μs |  86,190.2366 μs |   234,396.0000 μs |         - |         - |      157264 B |
| ReturningUpdate                         |   204,170.460 μs |   293,852.1212 μs |  76,312.4629 μs |   234,900.9000 μs |         - |         - |      164464 B |
| MergeBasic                              |   228,561.730 μs |   403,801.4506 μs | 104,865.9546 μs |   220,532.1500 μs |         - |         - |      190928 B |
| RelationalComposite                     |    36,640.970 μs |    17,497.9970 μs |   4,544.1743 μs |    34,372.9500 μs |         - |         - |     2547032 B |
| SelectRelationalComposite               |    41,216.150 μs |    15,035.2284 μs |   3,904.6011 μs |    40,049.1500 μs |         - |         - |     2547032 B |
| SelectApplyProjection                   |     3,819.160 μs |     2,083.0018 μs |     540.9490 μs |     3,584.4000 μs |         - |         - |      282112 B |
| SelectWindowFunctions                   |     3,611.800 μs |       604.7512 μs |     157.0520 μs |     3,694.1000 μs |         - |         - |      419176 B |
| SelectScalarSubqueryCaseMatrix          |     1,514.080 μs |       992.1292 μs |     257.6528 μs |     1,528.8000 μs |         - |         - |      168600 B |
| SelectRangeAndPivot                     |    88,017.780 μs |    31,534.7554 μs |   8,189.4759 μs |    91,514.6000 μs |         - |         - |      360784 B |
| InListPredicate                         |     1,174.140 μs |       880.5325 μs |     228.6715 μs |     1,168.8000 μs |         - |         - |      140392 B |
| BetweenPredicate                        |     1,460.660 μs |       353.0340 μs |      91.6818 μs |     1,460.8000 μs |         - |         - |      140136 B |
| LikePredicate                           |     1,262.680 μs |       688.6017 μs |     178.8277 μs |     1,197.0000 μs |         - |         - |      140184 B |
| NotLikePredicate                        |     1,790.640 μs |       962.3428 μs |     249.9174 μs |     1,817.3000 μs |         - |         - |      140680 B |
| NotEqualPredicate                       |     1,558.360 μs |     1,485.7459 μs |     385.8435 μs |     1,361.9000 μs |         - |         - |      140648 B |
| EqualPredicate                          |     1,538.670 μs |       710.9673 μs |     184.6360 μs |     1,499.5500 μs |         - |         - |      140176 B |
| GreaterThanPredicate                    |     1,246.940 μs |       552.6957 μs |     143.5333 μs |     1,233.8000 μs |         - |         - |      139936 B |
| LessThanPredicate                       |     1,408.740 μs |       858.6330 μs |     222.9843 μs |     1,338.9000 μs |         - |         - |      139936 B |
| GreaterThanOrEqualPredicate             |     1,400.720 μs |       813.9556 μs |     211.3817 μs |     1,459.1000 μs |         - |         - |      140096 B |
| LessThanOrEqualPredicate                |     1,431.180 μs |       459.5193 μs |     119.3357 μs |     1,492.8000 μs |         - |         - |      140096 B |
| NotInSubqueryNull                       |     1,864.825 μs |     1,734.4577 μs |     268.4092 μs |     1,919.6500 μs |         - |         - |        6504 B |
| SelectInListPredicate                   |     2,498.620 μs |     1,071.8009 μs |     278.3433 μs |     2,610.3000 μs |         - |         - |      140392 B |
| SelectBetweenPredicate                  |     1,576.240 μs |     1,251.7958 μs |     325.0874 μs |     1,464.9000 μs |         - |         - |      140136 B |
| SelectLikePredicate                     |     1,549.180 μs |     1,190.2347 μs |     309.1002 μs |     1,484.8000 μs |         - |         - |      140184 B |
| SelectNotLikePredicate                  |     1,514.600 μs |     1,142.3491 μs |     296.6644 μs |     1,336.4000 μs |         - |         - |      140680 B |
| SelectNotEqualPredicate                 |     1,698.150 μs |     1,435.8602 μs |     222.2010 μs |     1,784.0000 μs |         - |         - |      140648 B |
| SelectEqualPredicate                    |     1,589.140 μs |     1,234.1851 μs |     320.5139 μs |     1,508.7000 μs |         - |         - |      140176 B |
| SelectGreaterThanPredicate              |     1,425.020 μs |       582.9049 μs |     151.3786 μs |     1,325.9000 μs |         - |         - |      139936 B |
| SelectLessThanPredicate                 |     1,430.200 μs |     1,041.5095 μs |     270.4767 μs |     1,528.3000 μs |         - |         - |      139936 B |
| SelectGreaterThanOrEqualPredicate       |     1,493.580 μs |     1,140.8839 μs |     296.2839 μs |     1,463.8000 μs |         - |         - |      140096 B |
| SelectLessThanOrEqualPredicate          |     1,181.900 μs |       310.1768 μs |      48.0002 μs |     1,166.9500 μs |         - |         - |      140096 B |
| SelectNotInSubqueryNull                 |     1,485.240 μs |       905.2638 μs |     235.0941 μs |     1,506.9000 μs |         - |         - |        6504 B |
| SelectBetweenLikeOrderBy                |     1,574.240 μs |       893.6704 μs |     232.0834 μs |     1,577.7000 μs |         - |         - |      147080 B |
| CteMaterializedHint                     |         2.800 μs |         9.5454 μs |       2.4789 μs |         1.6000 μs |         - |         - |             - |
| SelectCteMaterializedHint               |         1.625 μs |         2.1351 μs |       0.3304 μs |         1.6500 μs |         - |         - |             - |
| DistinctOnProjection                    |         2.400 μs |         4.3395 μs |       1.1269 μs |         1.9000 μs |         - |         - |             - |
| SelectDistinctOnProjection              |         7.500 μs |         7.8868 μs |       2.0482 μs |         7.6000 μs |         - |         - |             - |
| OrderByNameMatrix                       |     1,757.740 μs |     1,004.3821 μs |     260.8348 μs |     1,698.5000 μs |         - |         - |      149800 B |
| SelectOrderByName                       |     2,114.320 μs |     1,224.7535 μs |     318.0646 μs |     2,101.4000 μs |         - |         - |      149800 B |
| SelectOrderByNameMatrix                 |     1,256.225 μs |       388.6915 μs |      60.1504 μs |     1,278.2500 μs |         - |         - |      149800 B |
| OrderByOrdinalMatrix                    |     2,271.140 μs |     1,012.1202 μs |     262.8444 μs |     2,390.9000 μs |         - |         - |      154288 B |
| SelectOrderByOrdinal                    |     2,253.100 μs |       743.9711 μs |     193.2069 μs |     2,338.7000 μs |         - |         - |      154288 B |
| SelectOrderByOrdinalMatrix              |     2,091.750 μs |       684.5685 μs |     177.7803 μs |     2,174.6500 μs |         - |         - |      154288 B |
| OrderByNameDescendingMatrix             |     2,118.910 μs |     1,226.8206 μs |     318.6014 μs |     1,981.6500 μs |         - |         - |      149816 B |
| SelectOrderByNameDescending             |     2,227.920 μs |     1,467.4715 μs |     381.0977 μs |     2,013.5000 μs |         - |         - |      149816 B |
| SelectOrderByNameDescendingMatrix       |     2,449.920 μs |       504.2429 μs |     130.9503 μs |     2,477.4000 μs |         - |         - |      149816 B |
| NamePaginationMatrix                    |     1,224.150 μs |       766.9155 μs |     199.1655 μs |     1,233.4500 μs |         - |         - |      150232 B |
| SelectNamePaginationMatrix              |     1,552.560 μs |     1,046.7490 μs |     271.8374 μs |     1,627.7000 μs |         - |         - |      150232 B |
| GroupByNameInitialMatrix                |     1,701.950 μs |     1,136.0653 μs |     175.8074 μs |     1,707.9000 μs |         - |         - |      190672 B |
| SelectGroupByNameInitialMatrix          |     1,464.820 μs |       589.3905 μs |     153.0629 μs |     1,407.2000 μs |         - |         - |      190672 B |
| GroupByNameHavingMatrix                 |     1,474.900 μs |       588.1933 μs |     152.7519 μs |     1,437.7000 μs |         - |         - |      150000 B |
| SelectGroupByNameHaving                 |     1,706.520 μs |     1,180.9427 μs |     306.6871 μs |     1,767.7000 μs |         - |         - |      150000 B |
| SelectGroupByNameHavingMatrix           |     1,420.830 μs |     1,004.4279 μs |     260.8467 μs |     1,324.6500 μs |         - |         - |      150000 B |
| GroupByOrdinalMatrix                    |         4.175 μs |         0.9693 μs |       0.1500 μs |         4.2000 μs |         - |         - |             - |
| SelectGroupByOrdinal                    |         4.160 μs |         5.8054 μs |       1.5076 μs |         3.2000 μs |         - |         - |             - |
| SelectGroupByOrdinalMatrix              |         4.440 μs |         6.4238 μs |       1.6682 μs |         4.8000 μs |         - |         - |             - |
| DistinctOrderByOrdinalMatrix            |     1,409.775 μs |       686.6814 μs |     106.2647 μs |     1,438.8000 μs |         - |         - |      153224 B |
| SelectDistinctOrderByOrdinal            |     1,516.520 μs |     1,375.0629 μs |     357.0995 μs |     1,305.5000 μs |         - |         - |      153224 B |
| SelectDistinctOrderByOrdinalMatrix      |     1,991.500 μs |       656.6369 μs |     170.5265 μs |     1,954.0000 μs |         - |         - |      153224 B |
| DistinctLikeOrderByOrdinalMatrix        |     1,576.200 μs |       727.8057 μs |     189.0088 μs |     1,637.4000 μs |         - |         - |      150584 B |
| SelectDistinctLikeOrderByOrdinal        |     1,795.540 μs |     1,588.6760 μs |     412.5741 μs |     1,560.3000 μs |         - |         - |      150584 B |
| SelectDistinctLikeOrderByOrdinalMatrix  |     1,675.420 μs |     1,766.6920 μs |     458.8043 μs |     1,381.4000 μs |         - |         - |      150584 B |
| JoinTypedExpressionMatrix               |     3,447.375 μs |     2,287.2617 μs |     353.9563 μs |     3,515.6500 μs |         - |         - |      189840 B |
| JoinNullAggregateMatrix                 |     1,818.350 μs |     1,329.8766 μs |     205.7999 μs |     1,775.7000 μs |         - |         - |      192792 B |
| JoinCastNullMatrix                      |     2,030.200 μs |     1,591.7504 μs |     413.3725 μs |     2,070.6000 μs |         - |         - |      200304 B |
| JoinCastTextComparisonMatrix            |     1,959.025 μs |     1,338.4205 μs |     207.1220 μs |     1,925.7500 μs |         - |         - |      200640 B |
| JoinHavingCastMatrix                    |     2,409.220 μs |     1,142.1307 μs |     296.6077 μs |     2,570.8000 μs |         - |         - |      166000 B |
| JoinLengthNumericMatrix                 |     2,050.380 μs |       590.2810 μs |     153.2941 μs |     2,122.4000 μs |         - |         - |      206912 B |
| JoinTextCaseLengthMatrix                |     1,703.020 μs |     1,141.9321 μs |     296.5561 μs |     1,635.2000 μs |         - |         - |      208472 B |
| JoinDistinctCaseMatrix                  |     1,412.840 μs |       498.5178 μs |     129.4635 μs |     1,435.8000 μs |         - |         - |      172760 B |
| JoinDistinctHavingMatrix                |     1,996.000 μs |     1,088.9297 μs |     282.7916 μs |     1,958.3000 μs |         - |         - |      164648 B |
| SelectJoinTypedExpressionMatrix         |     8,818.590 μs |     4,464.7781 μs |   1,159.4887 μs |     9,288.5500 μs |         - |         - |      189840 B |
| SelectJoinNullAggregateMatrix           |     2,316.940 μs |       429.8347 μs |     111.6267 μs |     2,313.4000 μs |         - |         - |      192792 B |
| SelectJoinCastNullMatrix                |     2,984.600 μs |       707.0899 μs |     109.4229 μs |     3,019.0500 μs |         - |         - |      200304 B |
| SelectJoinCastTextComparisonMatrix      |     2,107.100 μs |       710.8787 μs |     184.6129 μs |     2,197.8000 μs |         - |         - |      200640 B |
| SelectJoinHavingCastMatrix              |     1,272.175 μs |       848.0783 μs |     131.2411 μs |     1,242.0000 μs |         - |         - |      166000 B |
| SelectJoinLengthNumericMatrix           |     1,647.575 μs |       819.4924 μs |     126.8174 μs |     1,646.0500 μs |         - |         - |      206912 B |
| SelectJoinTextCaseLengthMatrix          |     1,854.925 μs |       666.5316 μs |     103.1465 μs |     1,812.3500 μs |         - |         - |      208472 B |
| SelectJoinDistinctCaseMatrix            |     2,091.960 μs |     1,288.1885 μs |     334.5385 μs |     2,160.6000 μs |         - |         - |      172760 B |
| SelectJoinDistinctHavingMatrix          |     1,780.900 μs |     1,152.5561 μs |     299.3152 μs |     1,581.5000 μs |         - |         - |      164648 B |
| SelectJoinTemporalMatrix                |     1,981.800 μs |       371.2803 μs |      96.4203 μs |     1,975.9000 μs |         - |         - |      175992 B |
| SelectJoinWindowMatrix                  |     1,346.900 μs |       961.6710 μs |     148.8196 μs |     1,345.7500 μs |         - |         - |      164776 B |
| SelectJoinWindowTemporalMatrix          |     1,936.700 μs |     1,224.4230 μs |     317.9788 μs |     1,923.0000 μs |         - |         - |      179256 B |
| SelectJoinWindowAggregateTemporalMatrix |     1,499.810 μs |     1,109.3136 μs |     288.0852 μs |     1,423.3500 μs |         - |         - |      188504 B |
| StringSplitProjection                   |         1.525 μs |         3.6316 μs |       0.5620 μs |         1.4500 μs |         - |         - |             - |
| SelectStringSplitFunction               |         2.920 μs |         5.2473 μs |       1.3627 μs |         2.8000 μs |         - |         - |             - |
| ForJsonPathProjection                   |         1.775 μs |         4.7887 μs |       0.7411 μs |         1.7000 μs |         - |         - |             - |
| SelectForJsonPath                       |         3.850 μs |         6.7051 μs |       1.0376 μs |         4.3000 μs |         - |         - |             - |
| JoinWindowTemporalMatrix                |     1,817.000 μs |     1,391.5845 μs |     361.3901 μs |     1,749.7000 μs |         - |         - |      179256 B |
| JoinTemporalMatrix                      |     2,242.700 μs |     1,210.8531 μs |     314.4547 μs |     2,126.9000 μs |         - |         - |      175992 B |
| JoinWindowMatrix                        |     1,574.175 μs |       557.9599 μs |      86.3449 μs |     1,590.2500 μs |         - |         - |      164776 B |
| JoinWindowAggregateTemporalMatrix       |     2,053.500 μs |       852.9423 μs |     221.5064 μs |     2,181.8000 μs |         - |         - |      188504 B |
| ApplyTemporalComposite                  |     4,743.820 μs |     3,064.1424 μs |     795.7480 μs |     4,970.6000 μs |         - |         - |      457472 B |
| SelectApplyTemporalComposite            |    16,237.575 μs |     4,733.4449 μs |     732.5058 μs |    16,004.5500 μs |         - |         - |      457472 B |
| ApplyWindowTemporalComposite            |     8,637.840 μs |     2,672.1803 μs |     693.9567 μs |     8,564.2000 μs |         - |         - |      624664 B |
| SelectApplyWindowTemporalComposite      |     4,825.740 μs |     1,628.6170 μs |     422.9467 μs |     4,845.1000 μs |         - |         - |      624664 B |
| PartitionPruningSelect                  |     1,216.440 μs |       372.7731 μs |      96.8080 μs |     1,248.8000 μs |         - |         - |      140056 B |
| SelectPartitionPruning                  |     1,414.720 μs |       579.3422 μs |     150.4533 μs |     1,475.5000 μs |         - |         - |      140056 B |
| WindowLead                              |     1,471.720 μs |       755.0225 μs |     196.0769 μs |     1,356.0000 μs |         - |         - |      139840 B |
| WindowRankDenseRank                     |     1,766.840 μs |       655.4656 μs |     170.2223 μs |     1,702.8000 μs |         - |         - |      171512 B |
| WindowFirstLastValue                    |     2,086.350 μs |     1,054.7703 μs |     273.9205 μs |     2,128.1500 μs |         - |         - |      174224 B |
| WindowNtile                             |     1,348.060 μs |     1,351.6723 μs |     351.0250 μs |     1,337.6000 μs |         - |         - |      159568 B |
| WindowPercentRankCumeDist               |     1,440.550 μs |     1,387.9491 μs |     214.7867 μs |     1,472.4500 μs |         - |         - |      166040 B |
| WindowNthValue                          |     1,375.100 μs |     1,341.3126 μs |     348.3346 μs |     1,152.4000 μs |         - |         - |      163592 B |
| SelectWindowRankDenseRank               |     1,575.660 μs |     1,310.0580 μs |     340.2179 μs |     1,507.3000 μs |         - |         - |      171512 B |
| SelectWindowFirstLastValue              |     1,257.740 μs |     1,005.7653 μs |     261.1941 μs |     1,164.9000 μs |         - |         - |      174224 B |
| SelectWindowNtile                       |     2,063.600 μs |     1,030.7415 μs |     267.6803 μs |     1,948.6000 μs |         - |         - |      159568 B |
| SelectWindowPercentRankCumeDist         |     1,972.340 μs |       799.8227 μs |     207.7114 μs |     2,011.4000 μs |         - |         - |      166040 B |
| SelectWindowNthValue                    |     1,426.700 μs |       428.2287 μs |     111.2096 μs |     1,373.1000 μs |         - |         - |      163592 B |
| InsertBatch10                           |   214,612.980 μs |   257,783.1246 μs |  66,945.4590 μs |   171,788.4000 μs |         - |         - |      193784 B |
| BatchInsert10                           |   163,945.530 μs |   271,685.9933 μs |  70,555.9898 μs |   124,530.0500 μs |         - |         - |      159312 B |
| BatchInsert100                          |   193,972.340 μs |   277,381.2008 μs |  72,035.0171 μs |   157,267.3000 μs |         - |         - |      181112 B |
| BatchMixedReadWrite                     |   182,205.310 μs |   279,781.7386 μs |  72,658.4292 μs |   134,731.1500 μs |         - |         - |      164840 B |
| BatchScalar                             |   176,811.620 μs |   276,399.2771 μs |  71,780.0147 μs |   127,813.8000 μs |         - |         - |      299384 B |
| BatchNonQuery                           |   208,345.080 μs |   374,277.1558 μs |  97,198.5890 μs |   157,421.8000 μs |         - |         - |      168352 B |
| BatchReaderMultiResult                  |   205,485.440 μs |   368,628.8357 μs |  95,731.7382 μs |   154,703.4000 μs |         - |         - |      298288 B |
| BatchTransactionControl                 |   159,935.760 μs |   257,112.3619 μs |  66,771.2640 μs |   119,909.9000 μs |         - |         - |       23208 B |
| ParseMultiStatementBatch                |         9.890 μs |         4.3870 μs |       1.1393 μs |        10.3500 μs |         - |         - |        2488 B |
| RowCountInBatch                         |   160,771.740 μs |   233,899.3799 μs |  60,742.9263 μs |   124,477.2000 μs |         - |         - |      160320 B |
| BatchRowCountInBatch                    |   194,384.960 μs |   287,935.3264 μs |  74,775.8900 μs |   151,496.8000 μs |         - |         - |      160320 B |
| RowCountAfterInsert                     |   194,762.020 μs |   269,791.3545 μs |  70,063.9581 μs |   236,061.0000 μs |         - |         - |       18336 B |
| RowCountAfterUpdate                     |   207,159.120 μs |   277,925.6208 μs |  72,176.4013 μs |   239,038.6000 μs |         - |         - |       26512 B |
| RowCountAfterSelect                     |     2,100.875 μs |       604.9313 μs |      93.6138 μs |     2,131.9500 μs |         - |         - |       19928 B |
| ConnectionOpen                          |    43,770.500 μs |     7,735.5636 μs |   2,008.9013 μs |    43,697.0000 μs |         - |         - |     1284752 B |
| CreateSchema                            |    47,686.000 μs |     7,035.5748 μs |   1,088.7630 μs |    47,382.1500 μs |         - |         - |       11424 B |
| CreateTable                             |    44,264.410 μs |    13,516.9473 μs |   3,510.3083 μs |    43,864.0500 μs |         - |         - |       11424 B |
| InsertSingle                            |   191,511.050 μs |   267,817.3078 μs |  69,551.3045 μs |   233,855.8500 μs |         - |         - |      157264 B |
| InsertCustomStartId                     |   173,675.480 μs |   251,403.5094 μs |  65,288.6932 μs |   132,026.4000 μs |         - |         - |      302736 B |
| InsertDefaultColumns                    |   175,425.740 μs |   244,821.2984 μs |  63,579.3139 μs |   144,616.8000 μs |         - |         - |      195432 B |
| InsertNullableColumns                   |    81,866.100 μs |    73,973.8301 μs |  19,210.7688 μs |    81,228.2000 μs |         - |         - |      191616 B |
| InsertNotNullWithoutDefault             |    77,205.650 μs |    62,894.3682 μs |  16,333.4677 μs |    84,326.0500 μs |         - |         - |      249664 B |
| CheckConstraintsValidInsert             |    86,313.560 μs |    76,906.4804 μs |  19,972.3688 μs |    93,723.9000 μs |         - |         - |      193216 B |
| CheckConstraintsInvalidInsert           |    76,799.250 μs |    72,305.0753 μs |  11,189.2904 μs |    78,098.0500 μs |         - |         - |      395984 B |
| CheckConstraintsInvalidUpdate           |   101,175.680 μs |    98,071.0440 μs |  25,468.7387 μs |   114,844.8000 μs |         - |         - |      425552 B |
| InsertBatch100                          |   721,518.990 μs |   656,254.5778 μs | 170,427.2302 μs |   676,841.5500 μs |         - |         - |      562984 B |
| InsertBatch100Parallel                  | 1,781,217.010 μs | 2,157,243.4426 μs | 560,229.2726 μs | 1,801,874.2500 μs | 4000.0000 | 1000.0000 |    52798176 B |
| SelectByPk                              |     1,399.820 μs |       898.6711 μs |     233.3820 μs |     1,302.9000 μs |         - |         - |      138928 B |
| SelectJoin                              |     1,412.000 μs |       653.3512 μs |     169.6732 μs |     1,401.8000 μs |         - |         - |      139200 B |
| SelectJoinCount                         |     1,658.640 μs |     1,578.8756 μs |     410.0290 μs |     1,742.2000 μs |         - |         - |      139200 B |
| AllRowsCount                            |    10,448.720 μs |       934.3773 μs |     242.6548 μs |    10,520.9000 μs |         - |         - |       27280 B |
| SelectAllRowsCount                      |     8,967.620 μs |     1,746.5475 μs |     453.5729 μs |     8,963.9000 μs |         - |         - |       27280 B |
| AllRowsSnapshot                         |     7,796.920 μs |     1,777.9502 μs |     461.7280 μs |     7,643.6000 μs |         - |         - |      146296 B |
| SelectAllRowsSnapshot                   |    10,639.360 μs |     4,920.2784 μs |   1,277.7807 μs |    10,641.5000 μs |         - |         - |      146296 B |
| UpdateByPk                              |   196,428.580 μs |   203,769.6528 μs |  52,918.3319 μs |   223,331.0000 μs |         - |         - |      164464 B |
| UpdateDeleteRoundTrip                   |   242,383.120 μs |   440,887.1515 μs | 114,496.9934 μs |   249,608.1000 μs |         - |         - |      305952 B |
| ParameterUpdateDeleteRoundTrip          |   247,247.950 μs |   453,451.6831 μs |  70,172.1498 μs |   261,378.2500 μs |         - |         - |      305976 B |
| DeleteByPk                              |   222,032.840 μs |   318,361.4354 μs |  82,677.4540 μs |   260,600.3000 μs |         - |         - |      164872 B |
| ParameterProjection                     |    42,469.450 μs |     8,548.1352 μs |   2,219.9236 μs |    42,923.7500 μs |         - |         - |      198416 B |
| ParameterInsertSingle                   |   191,156.480 μs |   240,889.6948 μs |  62,558.2889 μs |   196,050.3000 μs |         - |         - |      189104 B |
| ParameterInsertRoundTrip                |   205,025.660 μs |   368,098.4525 μs |  95,593.9994 μs |   141,295.5000 μs |         - |         - |      286360 B |
| ParameterInsertNullRoundTrip            |   206,520.740 μs |   299,881.9258 μs |  77,878.3840 μs |   253,509.3000 μs |         - |         - |       76912 B |
| ParameterSelectByNameMatrix             |     1,365.330 μs |       757.3586 μs |     196.6836 μs |     1,384.1500 μs |         - |         - |      158376 B |
| ParameterSelectByIdMatrix               |     1,530.375 μs |     1,185.6194 μs |     183.4759 μs |     1,585.1500 μs |         - |         - |      158560 B |
| ParameterRoundTripMatrix                |   192,461.640 μs |   262,577.7191 μs |  68,190.6000 μs |   233,661.6000 μs |         - |         - |       86440 B |
| ParameterTypeMatrix                     |    39,560.890 μs |     6,027.9179 μs |   1,565.4311 μs |    39,436.7500 μs |         - |         - |      230968 B |
| ParameterDateCurrencyMatrix             |    42,483.175 μs |     8,553.8961 μs |   1,323.7249 μs |    42,473.0000 μs |         - |         - |      179880 B |
| SelectParameterByName                   |     1,653.200 μs |       426.2311 μs |     110.6909 μs |     1,670.7000 μs |         - |         - |      158376 B |
| SelectParameterById                     |     1,806.750 μs |       695.5343 μs |     107.6347 μs |     1,839.1000 μs |         - |         - |      158560 B |
| SelectParameterRoundTripMatrix          |   191,783.180 μs |   376,832.0507 μs |  97,862.0871 μs |   126,746.2000 μs |         - |         - |       86440 B |
| SelectParameterTypeMatrix               |    41,355.560 μs |     7,904.8313 μs |   2,052.8596 μs |    41,068.0000 μs |         - |         - |      230968 B |
| SelectParameterDateCurrencyMatrix       |    41,458.030 μs |     5,303.5390 μs |   1,377.3122 μs |    40,939.5500 μs |         - |         - |      179880 B |
| TypedFieldStorageMatrix                 |   214,869.440 μs |   362,758.1737 μs |  94,207.1459 μs |   166,485.7000 μs |         - |         - |      434216 B |
| TypedFieldFunctionMatrix                |   182,115.140 μs |   283,392.2883 μs |  73,596.0775 μs |   133,959.9000 μs |         - |         - |      246640 B |
| TypedFieldCalculationMatrix             |   212,272.820 μs |   263,534.5044 μs |  68,439.0740 μs |   258,667.8000 μs |         - |         - |      239896 B |
| TypedFieldAndFunctionBlend              |   272,402.660 μs |   268,036.7295 μs |  69,608.2876 μs |   296,851.3000 μs |         - |         - |     1686456 B |
| TypedFieldCompoundPredicateMatrix       |   234,546.080 μs |   298,959.5202 μs |  77,638.8382 μs |   256,312.5000 μs |         - |         - |      167192 B |
| TypedFieldCastCalculationMatrix         |   206,504.670 μs |   255,275.1989 μs |  66,294.1586 μs |   247,776.1500 μs |         - |         - |      239160 B |
| CastCalculationMatrix                   |   208,124.480 μs |   195,280.8141 μs |  50,713.8074 μs |   234,561.0000 μs |         - |         - |      239160 B |
| TypedFieldNullComparisonMatrix          |   198,350.760 μs |   211,545.6090 μs |  54,937.7230 μs |   217,058.5000 μs |         - |         - |      231440 B |
| NullComparisonMatrix                    |   206,575.560 μs |   277,594.6350 μs |  72,090.4453 μs |   243,825.5000 μs |         - |         - |      231440 B |
| TypedFieldTextLengthMatrix              |   184,817.140 μs |   157,616.6255 μs |  40,932.5372 μs |   195,868.0000 μs |         - |         - |      232640 B |
| TextLengthMatrix                        |   181,879.380 μs |   284,918.7936 μs |  73,992.5060 μs |   196,265.9000 μs |         - |         - |      232640 B |
| TypedFieldTextCaseMatrix                |   185,300.160 μs |   193,665.6640 μs |  50,294.3580 μs |   210,592.2000 μs |         - |         - |      251608 B |
| TextCaseMatrix                          |   188,071.560 μs |   289,255.4434 μs |  75,118.7202 μs |   231,704.5000 μs |         - |         - |      251608 B |
| TypedFieldPredicateMatrix               |   209,066.750 μs |   200,495.2914 μs |  52,067.9906 μs |   240,298.3500 μs |         - |         - |      214784 B |
| StoredProcedureCall                     |         3.520 μs |         5.9679 μs |       1.5498 μs |         4.1000 μs |         - |         - |             - |
| SequenceNextValue                       |    17,652.240 μs |     9,541.8419 μs |   2,477.9861 μs |    17,324.7000 μs |         - |         - |      286672 B |
| SequenceNextValues                      |    22,014.080 μs |    13,789.5101 μs |   3,581.0920 μs |    22,518.0000 μs |         - |         - |      286672 B |
| SequenceCurrentValue                    |    20,616.325 μs |    11,048.1914 μs |   1,709.7198 μs |    20,590.3500 μs |         - |         - |      563376 B |
| SequenceInsertRoundTrip                 |   198,547.760 μs |   205,440.0190 μs |  53,352.1206 μs |   226,670.9000 μs |         - |         - |      449392 B |
| SequenceInsertExpression                |   186,642.620 μs |   243,189.5386 μs |  63,155.5510 μs |   209,444.4000 μs |         - |         - |      173192 B |
| SequenceSelectProjection                |    16,044.640 μs |     8,698.8399 μs |   2,259.0611 μs |    14,606.2000 μs |         - |         - |      148560 B |
| SequenceExpressionFilter                |   175,648.900 μs |   221,779.5189 μs |  57,595.4369 μs |   211,918.8000 μs |         - |         - |      303104 B |
| SequenceCaseWhereMatrix                 |    20,116.150 μs |     6,928.5548 μs |   1,799.3237 μs |    19,959.3500 μs |         - |         - |      430264 B |
| SequenceTemporalMatrix                  |    18,578.320 μs |    10,468.2767 μs |   2,718.5782 μs |    17,517.9000 μs |         - |         - |      430440 B |
| SequenceJoinAggregate                   |   394,031.000 μs |    94,270.0448 μs |  24,481.6313 μs |   396,296.2000 μs |         - |         - |      598616 B |
| ExecutionPlan                           |     1,210.680 μs |       617.5668 μs |     160.3801 μs |     1,161.1000 μs |         - |         - |      138520 B |
| ExecutionPlanSelect                     |     1,213.375 μs |       566.0780 μs |      87.6012 μs |     1,215.8000 μs |         - |         - |      138520 B |
| ExecutionPlanJoin                       |     1,964.600 μs |       707.7931 μs |     109.5318 μs |     1,980.6000 μs |         - |         - |      139192 B |
| ExecutionPlanDml                        |     5,543.320 μs |       976.2213 μs |     253.5216 μs |     5,567.6000 μs |         - |         - |        4752 B |
| DebugTraceSelect                        |     2,217.580 μs |       833.8400 μs |     216.5456 μs |     2,201.6000 μs |         - |         - |      139152 B |
| DebugTraceBatch                         |    10,804.800 μs |     2,315.4673 μs |     601.3195 μs |    10,756.6000 μs |         - |         - |       15624 B |
| DebugTraceJson                          |        37.160 μs |        43.9358 μs |      11.4100 μs |        40.8000 μs |         - |         - |         968 B |
| LastExecutionPlansHistory               |     2,131.040 μs |     1,071.6927 μs |     278.3152 μs |     2,069.2000 μs |         - |         - |      276872 B |
| ParseStringAggregateWithinGroup         |         7.150 μs |        17.0193 μs |       2.6338 μs |         6.7500 μs |         - |         - |        1144 B |
| Upsert                                  |   192,292.740 μs |   240,950.0853 μs |  62,573.9721 μs |   199,291.3000 μs |         - |         - |      166304 B |
| MergeInsertThenUpdate                   |         3.260 μs |         4.7987 μs |       1.2462 μs |         3.8000 μs |         - |         - |             - |
| UpsertInsertThenUpdate                  |   209,349.620 μs |   227,381.8562 μs |  59,050.3461 μs |   215,997.4000 μs |         - |         - |      304616 B |
| StringAggregate                         |     1,310.300 μs |       968.6470 μs |     149.8992 μs |     1,253.0500 μs |         - |         - |      139464 B |
| DateScalar                              |     1,627.775 μs |     1,124.8464 μs |     174.0712 μs |     1,684.4500 μs |         - |         - |      138776 B |
| ScalarTemporalMatrix                    |     5,156.740 μs |     2,816.8064 μs |     731.5157 μs |     5,026.3000 μs |         - |         - |      692456 B |
| MathFunctions                           |     6,517.525 μs |     1,453.1769 μs |     224.8807 μs |     6,461.4000 μs |         - |         - |     1013024 B |
| MathLogBaseFunction                     |     1,760.770 μs |     1,650.7393 μs |     428.6918 μs |     1,846.8500 μs |         - |         - |      138760 B |
| MathLog2Function                        |         2.075 μs |         3.4749 μs |       0.5377 μs |         2.1000 μs |         - |         - |             - |
| MathPiFunction                          |         3.940 μs |         4.5447 μs |       1.1803 μs |         4.7000 μs |         - |         - |             - |
| MathRandFunction                        |         6.150 μs |         3.3577 μs |       0.5196 μs |         6.1000 μs |         - |         - |             - |
| MathRemainderFunction                   |     1,334.825 μs |     1,414.2914 μs |     218.8632 μs |     1,347.5000 μs |         - |         - |      138784 B |
| MathTruncFunction                       |     2,463.300 μs |     1,423.0578 μs |     369.5636 μs |     2,580.7000 μs |         - |         - |      276672 B |
| MathCotFunction                         |         3.700 μs |         7.4418 μs |       1.9326 μs |         4.4000 μs |         - |         - |             - |
| MySqlUtilityMathFunctions               |         7.640 μs |        12.8019 μs |       3.3246 μs |         8.4000 μs |         - |         - |             - |
| GreatestLeastModFunctions               |         2.260 μs |         5.2980 μs |       1.3759 μs |         2.1000 μs |         - |         - |             - |
| Db2AliasMathFunctions                   |         3.140 μs |         5.1776 μs |       1.3446 μs |         3.9000 μs |         - |         - |             - |
| FirebirdAliasMathFunctions              |        10.500 μs |         5.6211 μs |       0.8699 μs |        10.7500 μs |         - |         - |             - |
| MathTranscendentalFunctions             |    11,513.380 μs |     4,563.2327 μs |   1,185.0570 μs |    11,191.2000 μs |         - |         - |     1155912 B |
| SqlServerMetadataFunctions              |       215.420 μs |       144.7172 μs |      37.5826 μs |       215.5000 μs |         - |         - |       24632 B |
| ScopeIdentity                           |       172.980 μs |       120.5917 μs |      31.3173 μs |       175.6000 μs |         - |         - |       24208 B |
| SqlServerSystemFunctions                |       189.300 μs |       143.6897 μs |      37.3157 μs |       171.3000 μs |         - |         - |       24544 B |
| SqlServerSpecialFunctions               |       154.780 μs |       142.6390 μs |      37.0429 μs |       132.5000 μs |         - |         - |       24280 B |
| SqlServerContextFunctions               |       200.960 μs |       160.6546 μs |      41.7215 μs |       192.4000 μs |         - |         - |       24312 B |
| SqlServerTransactionStateFunctions      |       237.580 μs |       113.5863 μs |      29.4980 μs |       220.4000 μs |         - |         - |       24360 B |
| SqlServerSessionFunctions               |       174.450 μs |       190.5878 μs |      49.4951 μs |       144.3500 μs |         - |         - |       24472 B |
| StringBasicFunctions                    |       138.600 μs |       191.1795 μs |      29.5852 μs |       131.2000 μs |         - |         - |       24240 B |
| StringUtilityFunctions                  |       187.230 μs |       103.8887 μs |      26.9796 μs |       187.0500 μs |         - |         - |       24328 B |
| StringMetadataFunctions                 |       228.240 μs |       121.8562 μs |      31.6457 μs |       229.5000 μs |         - |         - |       24296 B |
| StringEscape                            |         5.750 μs |         3.5197 μs |       0.5447 μs |         5.8500 μs |         - |         - |             - |
| Translate                               |         1.275 μs |         3.7074 μs |       0.5737 μs |         1.1000 μs |         - |         - |             - |
| FormatMessage                           |         2.240 μs |         6.1526 μs |       1.5978 μs |         1.3000 μs |         - |         - |             - |
| IsJson                                  |         7.980 μs |         8.4556 μs |       2.1959 μs |         9.0000 μs |         - |         - |             - |
| Format                                  |         1.150 μs |         4.7486 μs |       0.7348 μs |         0.8000 μs |         - |         - |             - |
| ParseFamily                             |       201.400 μs |       225.9757 μs |      34.9700 μs |       211.0500 μs |         - |         - |       24200 B |
| Soundex                                 |       172.600 μs |        93.2932 μs |      14.4372 μs |       173.6500 μs |         - |         - |       24168 B |
| Compression                             |       264.540 μs |        63.2881 μs |      16.4357 μs |       255.5000 μs |         - |         - |       24208 B |
| ApproxCountDistinct                     |       217.600 μs |       134.4222 μs |      34.9090 μs |       216.2000 μs |         - |         - |       24376 B |
| PercentileAggregateFunctions            |         5.880 μs |         8.2425 μs |       2.1406 μs |         5.9000 μs |         - |         - |             - |
| SqlServerAggregateFunctions             |       146.825 μs |        71.7220 μs |      11.0991 μs |       144.6000 μs |         - |         - |       24496 B |
| StringAggregateOrdered                  |     1,470.125 μs |       460.8350 μs |      71.3147 μs |     1,465.2500 μs |         - |         - |      139464 B |
| StringAggregateDistinct                 |     1,226.875 μs |       801.2732 μs |     123.9979 μs |     1,281.7500 μs |         - |         - |      139664 B |
| StringAggregateCustomSeparator          |     1,214.050 μs |       699.5301 μs |     108.2531 μs |     1,189.7500 μs |         - |         - |      139464 B |
| StringAggregateLargeGroup               |     2,412.000 μs |       938.5013 μs |     243.7258 μs |     2,437.7000 μs |         - |         - |      139520 B |
| StringAggregateSummaryMatrix            |     4,090.560 μs |     1,235.6763 μs |     320.9012 μs |     4,163.9000 μs |         - |         - |      554536 B |
| StringAggregateGroupCaseMatrix          |     1,657.225 μs |       395.3274 μs |      61.1774 μs |     1,662.8500 μs |         - |         - |      166104 B |
| StringAggregationSummaryMatrix          |     4,802.660 μs |     1,112.4678 μs |     288.9043 μs |     4,723.6000 μs |         - |         - |      554536 B |
| StringAggregationGroupCaseMatrix        |     2,351.300 μs |     1,041.7790 μs |     161.2165 μs |     2,388.6000 μs |         - |         - |      166104 B |
| StringAggregationVariants               |     7,773.640 μs |       728.8454 μs |     189.2788 μs |     7,856.8000 μs |         - |         - |      695880 B |
| SequenceNextValue                       |    17,153.390 μs |     7,225.7685 μs |   1,876.5091 μs |    16,450.8500 μs |         - |         - |      286672 B |
| ParseJsonExtract                        |         6.110 μs |        12.1817 μs |       3.1635 μs |         6.5500 μs |         - |         - |         800 B |
| JsonInsertCast                          |     1,572.700 μs |     1,279.6237 μs |     198.0232 μs |     1,639.6500 μs |         - |         - |      139072 B |
| JsonInsertCastReturnsNull               |     1,282.625 μs |       347.4369 μs |      53.7662 μs |     1,276.6500 μs |         - |         - |      139072 B |
| JsonScalarRead                          |     1,134.850 μs |     1,225.5631 μs |     189.6572 μs |     1,154.7500 μs |         - |         - |      139104 B |
| JsonPathRead                            |     1,641.700 μs |     1,473.5019 μs |     228.0261 μs |     1,737.0000 μs |         - |         - |      139208 B |
| JsonMissingPathRead                     |     1,280.550 μs |     1,190.0309 μs |     184.1586 μs |     1,250.6500 μs |         - |         - |      138984 B |
| JsonMissingPathReturnsNull              |     1,320.800 μs |     1,562.5716 μs |     241.8097 μs |     1,423.8000 μs |         - |         - |      138984 B |
| JsonQueryRootFragment                   |     1,429.480 μs |     1,415.0418 μs |     367.4819 μs |     1,217.5000 μs |         - |         - |      139328 B |
| JsonModifyReplace                       |         4.300 μs |         2.3580 μs |       0.6124 μs |         4.1000 μs |         - |         - |             - |
| JsonTypedFieldMatrix                    |   187,391.640 μs |   226,001.2469 μs |  58,691.8063 μs |   200,203.9000 μs |         - |         - |      276392 B |
| JsonEachFromArray                       |         2.980 μs |         6.5879 μs |       1.7108 μs |         3.8000 μs |         - |         - |             - |
| JsonEachFromObject                      |         3.400 μs |         3.9834 μs |       0.6164 μs |         3.6000 μs |         - |         - |             - |
| JsonTreeStructure                       |         4.950 μs |         2.6643 μs |       0.4123 μs |         5.0000 μs |         - |         - |             - |
| OpenJsonArray                           |         3.950 μs |         1.9024 μs |       0.2944 μs |         3.9500 μs |         - |         - |             - |
| CreateTableWithFK                       |    88,557.560 μs |     8,829.6576 μs |   2,293.0340 μs |    88,234.4000 μs |         - |         - |       21376 B |
| CreateTableWithFKInsert                 |   119,311.160 μs |    33,475.9580 μs |   8,693.6000 μs |   114,483.9000 μs |         - |         - |       21488 B |
| InsertInTableWithFK                     |   105,376.650 μs |    27,587.4948 μs |   4,269.1953 μs |   106,576.9000 μs |         - |         - |       21488 B |
| DropTable                               |    41,655.850 μs |     4,629.8844 μs |     716.4797 μs |    41,556.7000 μs |         - |         - |       11320 B |
| TempTableCreateAndUse                   |    49,255.060 μs |    11,006.9677 μs |   2,858.4746 μs |    49,982.7000 μs |         - |         - |      436344 B |
| TempTableCrossConnectionIsolation       |    60,180.950 μs |    37,027.3703 μs |   5,730.0265 μs |    58,625.0000 μs |         - |         - |     1433696 B |
| ResetVolatileData                       |   100,607.540 μs |     5,200.9803 μs |   1,350.6781 μs |   101,129.1000 μs |         - |         - |     2566792 B |
| ResetAllVolatileData                    |   103,944.840 μs |    12,402.1875 μs |   3,220.8087 μs |   102,766.8000 μs |         - |         - |     2566784 B |
| ConnectionReopenAfterClose              |    94,098.880 μs |    13,735.2793 μs |   3,567.0084 μs |    94,742.1000 μs |         - |         - |     2565808 B |
| FluentSchemaBuild                       |         6.510 μs |         5.9192 μs |       1.5372 μs |         6.5500 μs |         - |         - |         216 B |
| FluentSeed100                           |        15.380 μs |        21.0634 μs |       5.4701 μs |        16.2000 μs |         - |         - |        8040 B |
| FluentSeed1000                          |        53.625 μs |        53.8207 μs |       8.3288 μs |        50.3000 μs |         - |         - |       80040 B |
| FluentScenarioCompose                   |        12.550 μs |         2.6643 μs |       0.4123 μs |        12.5000 μs |         - |         - |        1320 B |
| SchemaSnapshotExport                    |        36.025 μs |        81.1391 μs |      12.5564 μs |        41.4000 μs |         - |         - |         192 B |
| SchemaSnapshotToJson                    |        39.200 μs |        65.4043 μs |      16.9853 μs |        42.8000 μs |         - |         - |         280 B |
| SchemaSnapshotLoadJson                  |        19.360 μs |        19.8945 μs |       5.1665 μs |        17.7000 μs |         - |         - |         400 B |
| SchemaSnapshotApply                     |        29.980 μs |        40.9351 μs |      10.6307 μs |        30.4000 μs |         - |         - |         192 B |
| SchemaSnapshotRoundTrip                 |        41.420 μs |        66.8441 μs |      17.3592 μs |        33.5000 μs |         - |         - |        1040 B |
| SchemaSnapshotCompare                   |        68.880 μs |       120.3951 μs |      31.2662 μs |        54.8000 μs |         - |         - |        4816 B |
| TemporalCurrentTimestamp                |     1,200.125 μs |     1,359.8876 μs |     210.4441 μs |     1,103.3500 μs |         - |         - |      138776 B |
| TemporalDateAdd                         |     1,838.800 μs |     2,051.0038 μs |     532.6392 μs |     1,775.0000 μs |         - |         - |      138688 B |
| TemporalNowWhere                        |     1,157.950 μs |       774.0896 μs |     119.7912 μs |     1,193.2500 μs |         - |         - |      138960 B |
| TemporalNowOrderBy                      |     1,343.930 μs |       711.2818 μs |     184.7176 μs |     1,451.3500 μs |         - |         - |      138952 B |
| TemporalFieldMatrix                     |   192,275.360 μs |   292,541.4039 μs |  75,972.0738 μs |   210,564.8000 μs |         - |         - |      229240 B |
| TemporalComparisonMatrix                |   160,119.850 μs |   181,429.3153 μs |  47,116.6171 μs |   135,677.1500 μs |         - |         - |      237112 B |
| TemporalArithmeticMatrix                |   156,575.200 μs |   263,236.5226 μs |  68,361.6891 μs |   109,761.2000 μs |         - |         - |      271432 B |
| TemporalDateTrunc                       |         4.680 μs |         3.8832 μs |       1.0085 μs |         5.1000 μs |         - |         - |             - |
| TemporalTimeZoneOffset                  |         2.940 μs |         5.6172 μs |       1.4588 μs |         2.4000 μs |         - |         - |             - |
| TemporalFromParts                       |         4.200 μs |         6.2684 μs |       1.6279 μs |         3.7000 μs |         - |         - |             - |
| TemporalEndOfMonth                      |         7.800 μs |         3.6744 μs |       0.5686 μs |         7.8000 μs |         - |         - |             - |
| TemporalDateDiffBig                     |         7.230 μs |         5.9803 μs |       1.5531 μs |         7.0500 μs |         - |         - |             - |
| SavepointCreate                         |     2,409.140 μs |       869.0824 μs |     225.6979 μs |     2,360.8000 μs |         - |         - |        2632 B |
| RollbackToSavepoint                     |   165,321.800 μs |   267,797.4769 μs |  69,546.1545 μs |   125,979.5000 μs |         - |         - |      156960 B |
| ReleaseSavepoint                        |         4.380 μs |         5.6815 μs |       1.4755 μs |         4.8000 μs |         - |         - |             - |
| NestedSavepointFlow                     |   166,428.280 μs |   289,737.1988 μs |  75,243.8306 μs |   124,000.3000 μs |         - |         - |      158872 B |
| TransactionCommit                       |   153,628.820 μs |   230,215.2562 μs |  59,786.1711 μs |   116,531.6000 μs |         - |         - |      154480 B |
| TransactionRollback                     |   155,928.640 μs |   224,730.0090 μs |  58,361.6698 μs |   147,880.5000 μs |         - |         - |      154976 B |
| TransactionalUpdateDeleteCommit         |   163,028.660 μs |   217,347.6275 μs |  56,444.4888 μs |   133,429.4000 μs |         - |         - |      306792 B |
| ParameterTransactionCommit              |   175,459.620 μs |   192,695.8070 μs |  50,042.4893 μs |   182,813.0000 μs |         - |         - |      286688 B |
| ParameterTransactionRollback            |   269,732.760 μs |   528,302.2886 μs | 137,198.4270 μs |   190,702.9000 μs |         - |         - |      353880 B |
| TempTableRollback                       |     7,291.280 μs |       617.7548 μs |     160.4290 μs |     7,339.3000 μs |         - |         - |      147784 B |
