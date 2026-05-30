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
| Method                                  | Mean [μs]      | Error [μs]      | StdDev [μs]     | Median [μs]    | Gen0      | Gen1      | Gen2      | Allocated [B] |
|---------------------------------------- |---------------:|----------------:|----------------:|---------------:|----------:|----------:|----------:|--------------:|
| CteSimple                               |    592.5000 μs |     335.9066 μs |      87.2339 μs |    600.2000 μs |         - |         - |         - |       62552 B |
| SelectCteSimple                         |    857.0600 μs |     527.1412 μs |     136.8969 μs |    890.5000 μs |         - |         - |         - |       62552 B |
| WindowRowNumber                         |    934.2600 μs |     604.5100 μs |     156.9893 μs |    990.6000 μs |         - |         - |         - |       69952 B |
| WindowLag                               |    757.9800 μs |     424.9172 μs |     110.3497 μs |    725.1000 μs |         - |         - |         - |       76080 B |
| SelectExistsPredicate                   |  1,017.8750 μs |     166.9616 μs |      25.8375 μs |  1,023.8000 μs |         - |         - |         - |      148408 B |
| SelectNotExistsPredicate                |    875.9000 μs |     339.3014 μs |      88.1155 μs |    859.0000 μs |         - |         - |         - |      144928 B |
| SelectLeftJoinAntiJoin                  |    876.1250 μs |      91.7821 μs |      14.2034 μs |    872.5000 μs |         - |         - |         - |      212048 B |
| SelectCorrelatedCount                   |  1,822.2300 μs |     506.7694 μs |     131.6064 μs |  1,814.8500 μs |         - |         - |         - |      211472 B |
| SelectScalarCaseMatrix                  |  2,571.6600 μs |     693.9849 μs |     180.2257 μs |  2,514.7000 μs |         - |         - |         - |      360912 B |
| GroupByHaving                           |    970.8600 μs |     444.8877 μs |     115.5359 μs |    935.3000 μs |         - |         - |         - |      205680 B |
| SelectGroupByHaving                     |  1,065.6000 μs |     370.2609 μs |      57.2983 μs |  1,076.4000 μs |         - |         - |         - |      205680 B |
| UnionAllProjection                      |    804.3250 μs |     195.0075 μs |      30.1776 μs |    810.1500 μs |         - |         - |         - |      103736 B |
| SelectUnionAllProjection                |    843.7000 μs |     307.6142 μs |      47.6036 μs |    845.6000 μs |         - |         - |         - |      103736 B |
| UnionDistinctProjection                 |    956.3750 μs |     197.8237 μs |      30.6134 μs |    946.6500 μs |         - |         - |         - |      116392 B |
| SelectUnionDistinctProjection           |    904.5250 μs |     160.5553 μs |      24.8461 μs |    903.8500 μs |         - |         - |         - |      116392 B |
| DistinctProjection                      |    415.9000 μs |     414.5826 μs |     107.6658 μs |    366.4000 μs |         - |         - |         - |       56880 B |
| SelectDistinctProjection                |    567.9200 μs |     330.6904 μs |      85.8793 μs |    584.3000 μs |         - |         - |         - |       56880 B |
| MultiJoinAggregate                      |  1,577.8600 μs |     876.5252 μs |     227.6308 μs |  1,530.3000 μs |         - |         - |         - |      279512 B |
| SelectMultiJoinAggregate                |  1,488.2750 μs |     398.2551 μs |      61.6304 μs |  1,510.8000 μs |         - |         - |         - |      279512 B |
| SelectScalarSubquery                    |  1,025.9200 μs |     331.8660 μs |      86.1846 μs |  1,055.4000 μs |         - |         - |         - |       76968 B |
| SelectInSubquery                        |  1,098.8800 μs |     406.2130 μs |     105.4922 μs |  1,103.4000 μs |         - |         - |         - |      127304 B |
| SelectNotInSubquery                     |    906.3400 μs |     357.4757 μs |      92.8353 μs |    939.5000 μs |         - |         - |         - |      130152 B |
| SelectBetweenLikeOrderByMatrix          |    737.2250 μs |     312.7676 μs |      48.4011 μs |    747.4500 μs |         - |         - |         - |       83536 B |
| CrossApplyProjection                    |  1,588.0000 μs |     633.6621 μs |      98.0599 μs |  1,609.9000 μs |         - |         - |         - |      356976 B |
| SelectCrossApplyProjection              |  1,758.6000 μs |     392.1381 μs |      60.6838 μs |  1,749.8000 μs |         - |         - |         - |      356976 B |
| OuterApplyProjection                    |  2,030.6000 μs |     600.8990 μs |      92.9898 μs |  2,011.0500 μs |         - |         - |         - |      303528 B |
| SelectOuterApplyProjection              |  2,066.8500 μs |     856.3405 μs |     222.3889 μs |  1,970.8500 μs |         - |         - |         - |      303528 B |
| PagedNameProjection                     |    579.3500 μs |     387.9012 μs |      60.0281 μs |    585.7500 μs |         - |         - |         - |       70480 B |
| SelectPagedNameProjection               |    612.3750 μs |     272.3923 μs |      42.1530 μs |    628.0000 μs |         - |         - |         - |       70480 B |
| ParseSimpleSelect                       |     10.3750 μs |      25.7745 μs |       3.9886 μs |     11.9000 μs |         - |         - |         - |         360 B |
| ParseComplexJoin                        |     12.5800 μs |      21.6347 μs |       5.6185 μs |     15.8000 μs |         - |         - |         - |        2184 B |
| ParseInsertReturning                    |     11.8600 μs |       9.6405 μs |       2.5036 μs |     12.5000 μs |         - |         - |         - |        1040 B |
| ParseOnConflictDoUpdate                 |     15.2600 μs |      24.6631 μs |       6.4049 μs |     15.1000 μs |         - |         - |         - |        1616 B |
| ParseAutoDialectTopLimitFetch           |     11.6900 μs |      25.3260 μs |       6.5771 μs |      8.5500 μs |         - |         - |         - |         648 B |
| PivotCount                              |    695.0000 μs |     387.1781 μs |      59.9162 μs |    710.7500 μs |         - |         - |         - |       59904 B |
| SelectPivotCount                        |    995.6400 μs |     388.6144 μs |     100.9219 μs |  1,012.0000 μs |         - |         - |         - |       59904 B |
| ReturningInsert                         |  2,625.9600 μs |     699.5694 μs |     181.6760 μs |  2,679.6000 μs |         - |         - |         - |      293960 B |
| BatchReturningInsert                    |  2,490.5400 μs |   2,325.9926 μs |     604.0529 μs |  2,377.2000 μs |         - |         - |         - |      293960 B |
| ReturningUpdate                         |  2,969.3000 μs |   1,738.1165 μs |     268.9754 μs |  2,955.8000 μs |         - |         - |         - |      347792 B |
| MergeBasic                              |  3,017.4800 μs |   1,063.5801 μs |     276.2084 μs |  2,869.9000 μs |         - |         - |         - |      357000 B |
| RelationalComposite                     | 21,943.1200 μs |   7,756.3106 μs |   2,014.2892 μs | 22,204.9000 μs |         - |         - |         - |     2955296 B |
| SelectRelationalComposite               | 12,550.2750 μs |   4,165.3966 μs |     644.5997 μs | 12,711.1000 μs |         - |         - |         - |     2955296 B |
| SelectApplyProjection                   |  2,354.8200 μs |     931.0551 μs |     241.7920 μs |  2,241.2000 μs |         - |         - |         - |      623096 B |
| SelectWindowFunctions                   |  1,156.8200 μs |     346.0850 μs |      89.8772 μs |  1,163.7000 μs |         - |         - |         - |      221192 B |
| SelectScalarSubqueryCaseMatrix          |  1,507.2100 μs |     610.8243 μs |     158.6291 μs |  1,420.8500 μs |         - |         - |         - |      360912 B |
| SelectRangeAndPivot                     |  2,456.7000 μs |     600.6979 μs |      92.9587 μs |  2,477.2500 μs |         - |         - |         - |      655320 B |
| InListPredicate                         |    570.2500 μs |     275.7700 μs |      42.6757 μs |    579.2500 μs |         - |         - |         - |       71352 B |
| BetweenPredicate                        |    694.6600 μs |     252.3486 μs |      65.5341 μs |    704.9000 μs |         - |         - |         - |       65328 B |
| LikePredicate                           |    915.1800 μs |     436.0159 μs |     113.2319 μs |    934.2000 μs |         - |         - |         - |       72584 B |
| NotLikePredicate                        |    986.0800 μs |     368.1836 μs |      95.6161 μs |    940.0000 μs |         - |         - |         - |       74896 B |
| NotEqualPredicate                       |    836.4400 μs |     365.5991 μs |      94.9449 μs |    838.9000 μs |         - |         - |         - |       74256 B |
| EqualPredicate                          |    888.8400 μs |     511.2562 μs |     132.7716 μs |    827.7000 μs |         - |         - |         - |       73312 B |
| GreaterThanPredicate                    |    796.8500 μs |     319.3934 μs |      49.4265 μs |    799.7500 μs |         - |         - |         - |       65480 B |
| LessThanPredicate                       |    558.0000 μs |     253.1060 μs |      39.1684 μs |    561.6500 μs |         - |         - |         - |       65480 B |
| GreaterThanOrEqualPredicate             |    725.8800 μs |     338.9048 μs |      88.0125 μs |    744.9000 μs |         - |         - |         - |       65768 B |
| LessThanOrEqualPredicate                |    600.2100 μs |     320.5300 μs |      83.2406 μs |    557.6500 μs |         - |         - |         - |       65768 B |
| NotInSubqueryNull                       | 59,164.8750 μs | 615,122.4270 μs |  95,190.8763 μs | 16,196.2000 μs | 5000.0000 | 5000.0000 | 2000.0000 | 12683868968 B |
| SelectInListPredicate                   |    895.3600 μs |     812.2256 μs |     210.9324 μs |    775.8000 μs |         - |         - |         - |       71352 B |
| SelectBetweenPredicate                  |    577.5750 μs |     237.7926 μs |      36.7987 μs |    579.3500 μs |         - |         - |         - |       65328 B |
| SelectLikePredicate                     |    593.3500 μs |     146.8351 μs |      22.7229 μs |    600.3000 μs |         - |         - |         - |       72584 B |
| SelectNotLikePredicate                  |    617.6500 μs |     348.1963 μs |      53.8838 μs |    623.9000 μs |         - |         - |         - |       74896 B |
| SelectNotEqualPredicate                 |    789.1600 μs |     433.6859 μs |     112.6269 μs |    767.6000 μs |         - |         - |         - |       74256 B |
| SelectEqualPredicate                    |    652.9900 μs |     301.6306 μs |      78.3325 μs |    657.6500 μs |         - |         - |         - |       73312 B |
| SelectGreaterThanPredicate              |    757.0200 μs |     338.8259 μs |      87.9920 μs |    765.6000 μs |         - |         - |         - |       65480 B |
| SelectLessThanPredicate                 |    795.5000 μs |     365.3643 μs |      94.8840 μs |    739.5000 μs |         - |         - |         - |       65480 B |
| SelectGreaterThanOrEqualPredicate       |    706.1250 μs |     324.2753 μs |      50.1820 μs |    723.1500 μs |         - |         - |         - |       65768 B |
| SelectLessThanOrEqualPredicate          |  1,105.0700 μs |     810.1809 μs |     210.4014 μs |  1,143.1500 μs |         - |         - |         - |       65768 B |
| SelectNotInSubqueryNull                 | 64,885.7750 μs | 676,924.7000 μs | 104,754.8465 μs | 17,636.5000 μs | 3000.0000 | 3000.0000 | 2000.0000 | 12683867912 B |
| SelectBetweenLikeOrderBy                |    928.2800 μs |     736.7456 μs |     191.3305 μs |    933.0000 μs |         - |         - |         - |       83536 B |
| CteMaterializedHint                     |    789.1700 μs |     469.3593 μs |     121.8911 μs |    818.9500 μs |         - |         - |         - |       67008 B |
| SelectCteMaterializedHint               |    540.2750 μs |     100.8034 μs |      15.5994 μs |    540.0000 μs |         - |         - |         - |       67008 B |
| DistinctOnProjection                    |  1,413.8500 μs |     174.0444 μs |      26.9336 μs |  1,413.1500 μs |         - |         - |         - |      360648 B |
| SelectDistinctOnProjection              |  1,801.1600 μs |   1,058.4148 μs |     274.8670 μs |  1,789.0000 μs |         - |         - |         - |      360648 B |
| OrderByNameMatrix                       |  1,018.6200 μs |     344.1538 μs |      89.3757 μs |  1,005.5000 μs |         - |         - |         - |       66496 B |
| SelectOrderByName                       |    711.2750 μs |     331.1168 μs |      51.2407 μs |    718.5500 μs |         - |         - |         - |       66496 B |
| SelectOrderByNameMatrix                 |    665.0750 μs |     253.7960 μs |      39.2752 μs |    652.3000 μs |         - |         - |         - |       66496 B |
| OrderByOrdinalMatrix                    |    635.1900 μs |     807.8911 μs |     209.8068 μs |    584.9500 μs |         - |         - |         - |       74544 B |
| SelectOrderByOrdinal                    |    617.5400 μs |     391.7885 μs |     101.7462 μs |    608.0000 μs |         - |         - |         - |       74544 B |
| SelectOrderByOrdinalMatrix              |    672.0800 μs |     384.4133 μs |      99.8309 μs |    652.6000 μs |         - |         - |         - |       74544 B |
| OrderByNameDescendingMatrix             |    785.9900 μs |     555.0771 μs |     144.1518 μs |    754.1500 μs |         - |         - |         - |       67048 B |
| SelectOrderByNameDescending             |    794.4000 μs |     406.7486 μs |      62.9448 μs |    793.3000 μs |         - |         - |         - |       67048 B |
| SelectOrderByNameDescendingMatrix       |    511.4900 μs |     320.5784 μs |      83.2532 μs |    497.3500 μs |         - |         - |         - |       67048 B |
| NamePaginationMatrix                    |  1,031.3400 μs |     661.5066 μs |     171.7912 μs |    957.7000 μs |         - |         - |         - |      105064 B |
| SelectNamePaginationMatrix              |  1,002.6400 μs |     360.9699 μs |      93.7427 μs |  1,021.4000 μs |         - |         - |         - |      105064 B |
| GroupByNameInitialMatrix                |  3,823.8800 μs |     967.9680 μs |     251.3782 μs |  3,810.6000 μs |         - |         - |         - |      332880 B |
| SelectGroupByNameInitialMatrix          |  3,899.0750 μs |     242.9544 μs |      37.5975 μs |  3,900.3000 μs |         - |         - |         - |      332880 B |
| GroupByNameHavingMatrix                 |  1,572.8800 μs |   1,116.0452 μs |     289.8334 μs |  1,528.2000 μs |         - |         - |         - |      103776 B |
| SelectGroupByNameHaving                 |  1,221.9200 μs |     726.1398 μs |     188.5762 μs |  1,208.9000 μs |         - |         - |         - |      103776 B |
| SelectGroupByNameHavingMatrix           |  1,047.2600 μs |     462.5265 μs |     120.1167 μs |    995.1000 μs |         - |         - |         - |      103776 B |
| GroupByOrdinalMatrix                    |  1,324.3500 μs |     453.9595 μs |     117.8918 μs |  1,392.3500 μs |         - |         - |         - |      143912 B |
| SelectGroupByOrdinal                    |  1,238.7600 μs |     722.0045 μs |     187.5023 μs |  1,145.4000 μs |         - |         - |         - |      143912 B |
| SelectGroupByOrdinalMatrix              |  1,699.8800 μs |     787.7490 μs |     204.5759 μs |  1,626.5000 μs |         - |         - |         - |      143912 B |
| DistinctOrderByOrdinalMatrix            |  1,663.1800 μs |   1,129.1929 μs |     293.2478 μs |  1,524.1000 μs |         - |         - |         - |       74792 B |
| SelectDistinctOrderByOrdinal            |    495.1800 μs |     215.0922 μs |      55.8588 μs |    495.0000 μs |         - |         - |         - |       74792 B |
| SelectDistinctOrderByOrdinalMatrix      |    484.5800 μs |     228.5803 μs |      59.3616 μs |    460.6000 μs |         - |         - |         - |       74792 B |
| DistinctLikeOrderByOrdinalMatrix        |    717.8250 μs |     498.1235 μs |      77.0852 μs |    725.6500 μs |         - |         - |         - |       88616 B |
| SelectDistinctLikeOrderByOrdinal        |    958.1100 μs |     417.3242 μs |     108.3778 μs |    971.7500 μs |         - |         - |         - |       88616 B |
| SelectDistinctLikeOrderByOrdinalMatrix  |    874.8200 μs |     594.3290 μs |     154.3453 μs |    843.5000 μs |         - |         - |         - |       88616 B |
| JoinTypedExpressionMatrix               |  3,264.8000 μs |     774.5731 μs |     119.8661 μs |  3,265.5000 μs |         - |         - |         - |      452984 B |
| JoinNullAggregateMatrix                 |  3,089.3250 μs |     525.2762 μs |      81.2871 μs |  3,100.3500 μs |         - |         - |         - |      444560 B |
| JoinCastNullMatrix                      |  2,940.2500 μs |     656.9046 μs |     101.6567 μs |  2,979.2000 μs |         - |         - |         - |      402984 B |
| JoinCastTextComparisonMatrix            |  3,711.8000 μs |     220.7382 μs |      34.1595 μs |  3,708.9000 μs |         - |         - |         - |      435648 B |
| JoinHavingCastMatrix                    |  3,708.4750 μs |     310.5291 μs |      48.0547 μs |  3,718.1500 μs |         - |         - |         - |      425616 B |
| JoinLengthNumericMatrix                 |  3,565.5750 μs |     589.7842 μs |      91.2698 μs |  3,583.4500 μs |         - |         - |         - |      470824 B |
| JoinTextCaseLengthMatrix                |  3,472.8750 μs |     830.6167 μs |     128.5388 μs |  3,506.2500 μs |         - |         - |         - |      443432 B |
| JoinDistinctCaseMatrix                  |  3,522.1000 μs |   1,042.0204 μs |     161.2538 μs |  3,543.9500 μs |         - |         - |         - |      349576 B |
| JoinDistinctHavingMatrix                |  3,385.1250 μs |   1,245.6839 μs |     192.7710 μs |  3,368.8000 μs |         - |         - |         - |      414440 B |
| SelectJoinTypedExpressionMatrix         |  5,677.7500 μs |   2,662.2451 μs |     691.3766 μs |  5,937.2500 μs |         - |         - |         - |      452984 B |
| SelectJoinNullAggregateMatrix           |  4,828.2400 μs |   1,709.8077 μs |     444.0316 μs |  4,940.3000 μs |         - |         - |         - |      444560 B |
| SelectJoinCastNullMatrix                |  2,453.7500 μs |     958.3216 μs |     148.3013 μs |  2,466.0500 μs |         - |         - |         - |      402984 B |
| SelectJoinCastTextComparisonMatrix      |  3,000.5000 μs |   1,253.3334 μs |     325.4867 μs |  2,835.6000 μs |         - |         - |         - |      435648 B |
| SelectJoinHavingCastMatrix              |  4,205.0750 μs |     455.4810 μs |      70.4862 μs |  4,196.9500 μs |         - |         - |         - |      425616 B |
| SelectJoinLengthNumericMatrix           |  3,480.3600 μs |     933.6168 μs |     242.4573 μs |  3,392.4000 μs |         - |         - |         - |      470824 B |
| SelectJoinTextCaseLengthMatrix          |  2,801.9750 μs |     602.9604 μs |      93.3088 μs |  2,785.9500 μs |         - |         - |         - |      443432 B |
| SelectJoinDistinctCaseMatrix            |  1,835.6700 μs |     627.0866 μs |     162.8524 μs |  1,789.6500 μs |         - |         - |         - |      349576 B |
| SelectJoinDistinctHavingMatrix          |  2,500.2250 μs |     735.3266 μs |     113.7926 μs |  2,520.6000 μs |         - |         - |         - |      414440 B |
| SelectJoinTemporalMatrix                |  2,551.3500 μs |     844.9450 μs |     130.7562 μs |  2,539.8500 μs |         - |         - |         - |      354520 B |
| SelectJoinWindowMatrix                  |  1,822.5000 μs |     400.6666 μs |      62.0036 μs |  1,840.6500 μs |         - |         - |         - |      327416 B |
| SelectJoinWindowTemporalMatrix          |  2,509.2000 μs |     634.8860 μs |      98.2493 μs |  2,538.7500 μs |         - |         - |         - |      384000 B |
| SelectJoinWindowAggregateTemporalMatrix |  4,309.6400 μs |     857.7928 μs |     222.7661 μs |  4,206.3000 μs |         - |         - |         - |      501208 B |
| StringSplitProjection                   |      7.4200 μs |       7.3938 μs |       1.9202 μs |      6.7000 μs |         - |         - |         - |             - |
| SelectStringSplitFunction               |      4.4800 μs |      14.2692 μs |       3.7057 μs |      2.2000 μs |         - |         - |         - |             - |
| ForJsonPathProjection                   |      8.3400 μs |      10.7218 μs |       2.7844 μs |      6.9000 μs |         - |         - |         - |             - |
| SelectForJsonPath                       |      7.9600 μs |       3.2855 μs |       0.8532 μs |      8.3000 μs |         - |         - |         - |             - |
| JoinWindowTemporalMatrix                |  2,609.9000 μs |   1,019.3610 μs |     264.7248 μs |  2,552.4000 μs |         - |         - |         - |      384000 B |
| JoinTemporalMatrix                      |  2,332.1750 μs |     453.3770 μs |      70.1606 μs |  2,318.6000 μs |         - |         - |         - |      354520 B |
| JoinWindowMatrix                        |  1,841.4500 μs |     520.8129 μs |     135.2534 μs |  1,757.4500 μs |         - |         - |         - |      327416 B |
| JoinWindowAggregateTemporalMatrix       |  3,665.3300 μs |     873.6166 μs |     226.8755 μs |  3,553.2500 μs |         - |         - |         - |      501208 B |
| ApplyTemporalComposite                  |  7,179.8600 μs |   1,425.5637 μs |     370.2144 μs |  7,070.0000 μs |         - |         - |         - |     1211464 B |
| SelectApplyTemporalComposite            | 10,919.1000 μs |   4,540.8850 μs |     702.7070 μs | 10,942.1500 μs |         - |         - |         - |     1211464 B |
| ApplyWindowTemporalComposite            |  7,427.7750 μs |     931.6685 μs |     144.1767 μs |  7,461.5500 μs |         - |         - |         - |     1342088 B |
| SelectApplyWindowTemporalComposite      | 12,037.1500 μs |   4,337.0979 μs |     671.1707 μs | 12,111.5000 μs |         - |         - |         - |     1342088 B |
| PartitionPruningSelect                  |    737.0200 μs |     386.8322 μs |     100.4591 μs |    727.6000 μs |         - |         - |         - |       91384 B |
| SelectPartitionPruning                  |    596.3200 μs |     290.6130 μs |      75.4713 μs |    572.3000 μs |         - |         - |         - |       91384 B |
| WindowLead                              |    805.4750 μs |     172.6761 μs |      26.7218 μs |    810.3500 μs |         - |         - |         - |       76120 B |
| WindowRankDenseRank                     |  2,282.0750 μs |     231.9241 μs |      35.8905 μs |  2,287.2000 μs |         - |         - |         - |      200400 B |
| WindowFirstLastValue                    |  2,044.0600 μs |   1,175.0367 μs |     305.1533 μs |  1,975.9000 μs |         - |         - |         - |      137888 B |
| WindowNtile                             |  1,455.0200 μs |     725.3640 μs |     188.3747 μs |  1,429.2000 μs |         - |         - |         - |      109848 B |
| WindowPercentRankCumeDist               |  1,948.3000 μs |     557.9893 μs |     144.9081 μs |  1,914.1000 μs |         - |         - |         - |      181112 B |
| WindowNthValue                          |    786.7750 μs |     439.9950 μs |      68.0897 μs |    771.9500 μs |         - |         - |         - |      111352 B |
| SelectWindowRankDenseRank               |  2,482.2000 μs |     536.2372 μs |     139.2591 μs |  2,561.1000 μs |         - |         - |         - |      200400 B |
| SelectWindowFirstLastValue              |  1,181.1800 μs |     549.9462 μs |     142.8193 μs |  1,125.1000 μs |         - |         - |         - |      137888 B |
| SelectWindowNtile                       |  1,102.2500 μs |     553.1355 μs |      85.5983 μs |  1,068.3000 μs |         - |         - |         - |      109848 B |
| SelectWindowPercentRankCumeDist         |  1,781.7000 μs |     171.0439 μs |      26.4692 μs |  1,778.9000 μs |         - |         - |         - |      181112 B |
| SelectWindowNthValue                    |  1,270.9500 μs |     105.3991 μs |      16.3106 μs |  1,275.1000 μs |         - |         - |         - |      111352 B |
| InsertBatch10                           |  7,849.4000 μs |   5,771.3221 μs |   1,498.7940 μs |  8,240.7000 μs |         - |         - |         - |      590480 B |
| BatchInsert10                           |  3,173.8250 μs |   2,413.1248 μs |     373.4337 μs |  3,027.9500 μs |         - |         - |         - |      341552 B |
| BatchInsert100                          | 14,306.6400 μs |  18,452.3205 μs |   4,792.0090 μs | 11,582.0000 μs |         - |         - |         - |     1258672 B |
| BatchMixedReadWrite                     |  3,154.6750 μs |   1,417.2185 μs |     219.3161 μs |  3,133.1000 μs |         - |         - |         - |      351288 B |
| BatchScalar                             |  3,415.8200 μs |   3,268.8335 μs |     848.9057 μs |  2,815.9000 μs |         - |         - |         - |      337456 B |
| BatchNonQuery                           |  2,971.1500 μs |   1,833.1946 μs |     283.6889 μs |  2,967.0500 μs |         - |         - |         - |      340840 B |
| BatchReaderMultiResult                  |  3,009.1750 μs |     876.6332 μs |     135.6600 μs |  2,988.1500 μs |         - |         - |         - |      335216 B |
| BatchTransactionControl                 |  3,412.4700 μs |   4,330.5993 μs |   1,124.6429 μs |  2,713.9500 μs |         - |         - |         - |      264352 B |
| ParseMultiStatementBatch                |     39.4200 μs |      41.1293 μs |      10.6812 μs |     38.5000 μs |         - |         - |         - |        2488 B |
| RowCountInBatch                         |  2,220.9750 μs |   1,802.1459 μs |     278.8841 μs |  2,248.3500 μs |         - |         - |         - |      282656 B |
| BatchRowCountInBatch                    |  2,663.6500 μs |   1,082.0345 μs |     167.4460 μs |  2,597.6500 μs |         - |         - |         - |      277232 B |
| RowCountAfterInsert                     |  2,435.4000 μs |     881.6061 μs |     136.4295 μs |  2,500.0000 μs |         - |         - |         - |      231968 B |
| RowCountAfterUpdate                     |  3,289.9000 μs |   1,533.7105 μs |     237.3434 μs |  3,347.2000 μs |         - |         - |         - |      289872 B |
| RowCountAfterSelect                     |    744.1000 μs |     241.6794 μs |      62.7634 μs |    759.9000 μs |         - |         - |         - |       44088 B |
| ConnectionOpen                          |     57.5200 μs |      65.5873 μs |      17.0328 μs |     66.9000 μs |         - |         - |         - |       17392 B |
| CreateSchema                            |    815.9200 μs |     450.6974 μs |     117.0447 μs |    797.0000 μs |         - |         - |         - |      174640 B |
| CreateTable                             |    854.7500 μs |      76.4201 μs |      11.8261 μs |    854.6500 μs |         - |         - |         - |      174640 B |
| InsertSingle                            |  2,633.2500 μs |     953.9768 μs |     147.6290 μs |  2,589.6000 μs |         - |         - |         - |      293960 B |
| InsertCustomStartId                     |  3,675.2250 μs |     356.3537 μs |      55.1461 μs |  3,676.8000 μs |         - |         - |         - |      412304 B |
| InsertDefaultColumns                    |  3,271.4000 μs |     856.0373 μs |     132.4727 μs |  3,286.6000 μs |         - |         - |         - |      317048 B |
| InsertNullableColumns                   |  2,368.8250 μs |     600.7997 μs |      92.9744 μs |  2,403.3000 μs |         - |         - |         - |      173952 B |
| InsertNotNullWithoutDefault             |    963.8300 μs |     531.0914 μs |     137.9228 μs |    912.5500 μs |         - |         - |         - |       88392 B |
| CheckConstraintsValidInsert             |  3,623.5200 μs |   2,794.2737 μs |     725.6640 μs |  3,204.2000 μs |         - |         - |         - |      239272 B |
| CheckConstraintsInvalidInsert           |  2,269.1000 μs |   1,067.3617 μs |     165.1754 μs |  2,258.7500 μs |         - |         - |         - |      160896 B |
| CheckConstraintsInvalidUpdate           |  4,357.7400 μs |   1,842.1617 μs |     478.4035 μs |  4,094.8000 μs |         - |         - |         - |      269656 B |
| InsertBatch100                          | 25,330.0000 μs |   3,138.1331 μs |     485.6296 μs | 25,209.4500 μs |         - |         - |         - |     3579840 B |
| InsertBatch100Parallel                  | 34,128.2000 μs |  21,345.8033 μs |   5,543.4373 μs | 31,228.4000 μs |         - |         - |         - |     5456256 B |
| SelectByPk                              |    652.2000 μs |     213.4395 μs |      55.4295 μs |    617.6000 μs |         - |         - |         - |       48560 B |
| SelectJoin                              |    818.0200 μs |     423.4366 μs |     109.9651 μs |    834.2000 μs |         - |         - |         - |       97256 B |
| SelectJoinCount                         |  1,163.1500 μs |     371.2691 μs |      57.4543 μs |  1,177.8000 μs |         - |         - |         - |       97256 B |
| AllRowsCount                            |    977.4800 μs |     606.8429 μs |     157.5952 μs |    938.7000 μs |         - |         - |         - |       87952 B |
| SelectAllRowsCount                      |    897.7000 μs |     389.3496 μs |      60.2523 μs |    899.6000 μs |         - |         - |         - |       87952 B |
| AllRowsSnapshot                         |  1,010.5200 μs |     270.6047 μs |      70.2752 μs |    990.9000 μs |         - |         - |         - |       97520 B |
| SelectAllRowsSnapshot                   |  1,215.3200 μs |     859.1729 μs |     223.1245 μs |  1,076.9000 μs |         - |         - |         - |       97520 B |
| UpdateByPk                              |  3,103.3500 μs |   1,063.1332 μs |     164.5210 μs |  3,144.7500 μs |         - |         - |         - |      347792 B |
| UpdateDeleteRoundTrip                   |  4,392.3000 μs |   3,200.5921 μs |     831.1836 μs |  4,027.3000 μs |         - |         - |         - |      385592 B |
| ParameterUpdateDeleteRoundTrip          |  4,650.3500 μs |   2,593.4147 μs |     401.3338 μs |  4,805.4500 μs |         - |         - |         - |      395824 B |
| DeleteByPk                              |  5,801.4400 μs |   5,128.2205 μs |   1,331.7826 μs |  6,056.6000 μs |         - |         - |         - |      343280 B |
| ParameterProjection                     |  3,317.0000 μs |   1,848.2180 μs |     479.9763 μs |  3,157.3000 μs |         - |         - |         - |      362440 B |
| ParameterInsertSingle                   |  2,613.5500 μs |     275.8245 μs |      42.6842 μs |  2,631.2500 μs |         - |         - |         - |      294992 B |
| ParameterInsertRoundTrip                |  6,237.9000 μs |   1,089.7864 μs |     168.6456 μs |  6,242.4500 μs |         - |         - |         - |      599376 B |
| ParameterInsertNullRoundTrip            |  4,771.4250 μs |   1,455.8936 μs |     225.3012 μs |  4,873.3000 μs |         - |         - |         - |      393640 B |
| ParameterSelectByNameMatrix             |    954.1500 μs |     445.6651 μs |      68.9672 μs |    964.7000 μs |         - |         - |         - |       70880 B |
| ParameterSelectByIdMatrix               |    730.7600 μs |     222.2807 μs |      57.7256 μs |    702.6000 μs |         - |         - |         - |       55576 B |
| ParameterRoundTripMatrix                |  4,021.2500 μs |     995.7626 μs |     154.0954 μs |  3,984.4000 μs |         - |         - |         - |      393896 B |
| ParameterTypeMatrix                     |  3,489.5000 μs |   1,079.7597 μs |     167.0940 μs |  3,532.9000 μs |         - |         - |         - |      388000 B |
| ParameterDateCurrencyMatrix             |  2,413.3250 μs |   1,441.8188 μs |     223.1231 μs |  2,401.5500 μs |         - |         - |         - |      257736 B |
| SelectParameterByName                   |  1,119.5400 μs |     698.9798 μs |     181.5228 μs |  1,129.7000 μs |         - |         - |         - |       70880 B |
| SelectParameterById                     |  1,068.0400 μs |     492.5110 μs |     127.9035 μs |  1,030.5000 μs |         - |         - |         - |       55576 B |
| SelectParameterRoundTripMatrix          |  4,397.0000 μs |     542.4316 μs |      83.9419 μs |  4,406.8000 μs |         - |         - |         - |      393896 B |
| SelectParameterTypeMatrix               |  3,339.5250 μs |   1,079.2963 μs |     167.0223 μs |  3,356.4500 μs |         - |         - |         - |      388000 B |
| SelectParameterDateCurrencyMatrix       |  2,559.2250 μs |     428.3655 μs |      66.2900 μs |  2,539.7500 μs |         - |         - |         - |      257736 B |
| TypedFieldStorageMatrix                 |  8,489.9600 μs |   3,026.5498 μs |     785.9854 μs |  8,388.3000 μs |         - |         - |         - |      808680 B |
| TypedFieldFunctionMatrix                |  9,927.6200 μs |   4,313.1209 μs |   1,120.1038 μs |  9,970.6000 μs |         - |         - |         - |      656264 B |
| TypedFieldCalculationMatrix             |  8,486.4750 μs |   1,767.5587 μs |     273.5317 μs |  8,492.2000 μs |         - |         - |         - |      686448 B |
| TypedFieldAndFunctionBlend              | 18,782.1000 μs |  27,428.9898 μs |   4,244.6665 μs | 20,294.1000 μs |         - |         - |         - |     1080016 B |
| TypedFieldCompoundPredicateMatrix       |  3,860.6700 μs |   2,122.8258 μs |     551.2911 μs |  3,607.0500 μs |         - |         - |         - |      404032 B |
| TypedFieldCastCalculationMatrix         |  7,730.1800 μs |   3,108.0987 μs |     807.1634 μs |  7,344.5000 μs |         - |         - |         - |      748640 B |
| CastCalculationMatrix                   |  8,818.8750 μs |   1,224.6213 μs |     189.5115 μs |  8,875.1500 μs |         - |         - |         - |      748672 B |
| TypedFieldNullComparisonMatrix          |  7,774.6500 μs |   2,517.6350 μs |     653.8218 μs |  8,042.3500 μs |         - |         - |         - |      711392 B |
| NullComparisonMatrix                    | 12,551.7000 μs |   3,843.9078 μs |     594.8490 μs | 12,515.8500 μs |         - |         - |         - |      711424 B |
| TypedFieldTextLengthMatrix              |  5,851.0750 μs |     661.5153 μs |     102.3702 μs |  5,847.2000 μs |         - |         - |         - |      781624 B |
| TextLengthMatrix                        |  7,138.0300 μs |   1,795.9755 μs |     466.4091 μs |  7,365.3500 μs |         - |         - |         - |      781592 B |
| TypedFieldTextCaseMatrix                | 11,283.6250 μs |   6,821.7235 μs |   1,055.6693 μs | 11,155.4000 μs |         - |         - |         - |      711864 B |
| TextCaseMatrix                          | 11,054.3500 μs |   3,771.4759 μs |     979.4403 μs | 11,628.7500 μs |         - |         - |         - |      711864 B |
| TypedFieldPredicateMatrix               |  4,839.2000 μs |     852.2738 μs |     131.8903 μs |  4,788.4000 μs |         - |         - |         - |      574416 B |
| StoredProcedureCall                     |    463.8800 μs |     286.8202 μs |      74.4863 μs |    505.0000 μs |         - |         - |         - |       12584 B |
| SequenceNextValue                       |    892.8250 μs |   1,335.6860 μs |     206.6989 μs |    865.6000 μs |         - |         - |         - |       57440 B |
| SequenceNextValues                      |    872.0500 μs |     166.2264 μs |      25.7237 μs |    879.2500 μs |         - |         - |         - |       57440 B |
| SequenceCurrentValue                    |    886.4250 μs |     730.4852 μs |     113.0434 μs |    909.4000 μs |         - |         - |         - |       87720 B |
| SequenceInsertRoundTrip                 |  4,180.4200 μs |     597.3533 μs |     155.1308 μs |  4,102.3000 μs |         - |         - |         - |      401848 B |
| SequenceInsertExpression                |  4,891.8250 μs |     331.5185 μs |      51.3029 μs |  4,899.6000 μs |         - |         - |         - |      366160 B |
| SequenceSelectProjection                |    540.6500 μs |     281.1119 μs |      43.5024 μs |    545.1500 μs |         - |         - |         - |       42632 B |
| SequenceExpressionFilter                |  2,563.0500 μs |     585.4445 μs |      90.5982 μs |  2,582.3000 μs |         - |         - |         - |      372528 B |
| SequenceCaseWhereMatrix                 |  2,253.2000 μs |   1,184.4827 μs |     183.3000 μs |  2,251.0000 μs |         - |         - |         - |      207048 B |
| SequenceTemporalMatrix                  |  1,939.7000 μs |     861.3433 μs |     133.2938 μs |  1,987.5500 μs |         - |         - |         - |      155248 B |
| SequenceJoinAggregate                   |  8,990.4400 μs |   5,036.5311 μs |   1,307.9711 μs |  9,249.5000 μs |         - |         - |         - |     1173696 B |
| ExecutionPlan                           |    500.0750 μs |     221.5306 μs |      34.2821 μs |    493.9500 μs |         - |         - |         - |       48032 B |
| ExecutionPlanSelect                     |    635.5500 μs |     374.2846 μs |      57.9210 μs |    649.1000 μs |         - |         - |         - |       48032 B |
| ExecutionPlanJoin                       |    839.1000 μs |     255.5524 μs |      39.5470 μs |    837.5500 μs |         - |         - |         - |       83296 B |
| ExecutionPlanDml                        |    392.1750 μs |     307.0560 μs |      47.5173 μs |    377.0000 μs |         - |         - |         - |       31720 B |
| DebugTraceSelect                        |    454.5200 μs |     185.7361 μs |      48.2351 μs |    446.7000 μs |         - |         - |         - |       47360 B |
| DebugTraceBatch                         |    630.6400 μs |     342.3547 μs |      88.9084 μs |    627.4000 μs |         - |         - |         - |       88320 B |
| DebugTraceJson                          |     65.1200 μs |     123.9194 μs |      32.1815 μs |     70.1000 μs |         - |         - |         - |         984 B |
| LastExecutionPlansHistory               |    667.8800 μs |     417.8562 μs |     108.5159 μs |    665.8000 μs |         - |         - |         - |       59088 B |
| ParseStringAggregateWithinGroup         |     12.8400 μs |      18.3191 μs |       4.7574 μs |     14.6000 μs |         - |         - |         - |        1144 B |
| Upsert                                  |  2,272.0500 μs |     603.3649 μs |      93.3714 μs |  2,260.6500 μs |         - |         - |         - |      356992 B |
| MergeInsertThenUpdate                   |  2,968.2000 μs |     252.3261 μs |      39.0477 μs |  2,981.0000 μs |         - |         - |         - |      463648 B |
| UpsertInsertThenUpdate                  |  3,479.3400 μs |     323.6805 μs |      84.0588 μs |  3,499.0000 μs |         - |         - |         - |      387432 B |
| StringAggregate                         |    618.1000 μs |     392.9736 μs |      60.8131 μs |    627.8500 μs |         - |         - |         - |       62744 B |
| DateScalar                              |    143.8000 μs |     139.0605 μs |      36.1136 μs |    146.6000 μs |         - |         - |         - |       12832 B |
| ScalarTemporalMatrix                    |  1,164.3500 μs |     842.6124 μs |     218.8238 μs |  1,046.3500 μs |         - |         - |         - |      134240 B |
| MathFunctions                           |  2,312.4000 μs |     576.2885 μs |      89.1813 μs |  2,304.0500 μs |         - |         - |         - |      417504 B |
| MathLogBaseFunction                     |    320.2000 μs |     236.3599 μs |      61.3819 μs |    343.7000 μs |         - |         - |         - |       35264 B |
| MathLog2Function                        |      4.8250 μs |      11.6838 μs |       1.8081 μs |      5.4500 μs |         - |         - |         - |             - |
| MathPiFunction                          |    440.8750 μs |     145.4961 μs |      22.5157 μs |    443.8000 μs |         - |         - |         - |       34216 B |
| MathRandFunction                        |      6.2400 μs |      12.8913 μs |       3.3478 μs |      6.9000 μs |         - |         - |         - |             - |
| MathRemainderFunction                   |      4.5800 μs |      15.3577 μs |       3.9884 μs |      2.7000 μs |         - |         - |         - |             - |
| MathTruncFunction                       |      1.6250 μs |       3.7818 μs |       0.5852 μs |      1.3500 μs |         - |         - |         - |             - |
| MathCotFunction                         |    410.0500 μs |     123.2604 μs |      19.0747 μs |    406.9500 μs |         - |         - |         - |       34248 B |
| MySqlUtilityMathFunctions               |      6.7800 μs |       9.1666 μs |       2.3805 μs |      6.9000 μs |         - |         - |         - |             - |
| GreatestLeastModFunctions               |    701.7000 μs |     300.6469 μs |      78.0770 μs |    654.8000 μs |         - |         - |         - |      108056 B |
| Db2AliasMathFunctions                   |      8.3000 μs |       8.7258 μs |       2.2661 μs |      7.7000 μs |         - |         - |         - |             - |
| FirebirdAliasMathFunctions              |      5.6250 μs |       9.6046 μs |       1.4863 μs |      5.6000 μs |         - |         - |         - |             - |
| MathTranscendentalFunctions             |  1,508.2000 μs |     735.1992 μs |     113.7729 μs |  1,499.4000 μs |         - |         - |         - |      273424 B |
| SqlServerMetadataFunctions              |    284.3500 μs |     282.9783 μs |      43.7912 μs |    301.0500 μs |         - |         - |         - |       24752 B |
| ScopeIdentity                           |    277.7500 μs |     163.8298 μs |      25.3528 μs |    288.5000 μs |         - |         - |         - |       24328 B |
| SqlServerSystemFunctions                |    313.3600 μs |     337.7274 μs |      87.7067 μs |    309.0000 μs |         - |         - |         - |       24664 B |
| SqlServerSpecialFunctions               |    557.7800 μs |     532.9115 μs |     138.3954 μs |    575.4000 μs |         - |         - |         - |       24400 B |
| SqlServerContextFunctions               |    173.4250 μs |     211.9765 μs |      32.8036 μs |    159.6000 μs |         - |         - |         - |       24432 B |
| SqlServerTransactionStateFunctions      |    219.7600 μs |     258.9510 μs |      67.2487 μs |    190.1000 μs |         - |         - |         - |       24480 B |
| SqlServerSessionFunctions               |    147.9250 μs |     102.7929 μs |      15.9073 μs |    141.6000 μs |         - |         - |         - |       24592 B |
| StringBasicFunctions                    |    243.5800 μs |     310.8984 μs |      80.7393 μs |    189.3000 μs |         - |         - |         - |       24360 B |
| StringUtilityFunctions                  |    237.8200 μs |     194.2837 μs |      50.4549 μs |    225.2000 μs |         - |         - |         - |       24448 B |
| StringMetadataFunctions                 |    295.0250 μs |     250.6593 μs |      38.7898 μs |    309.8000 μs |         - |         - |         - |       24408 B |
| StringEscape                            |      0.8750 μs |       6.6609 μs |       1.0308 μs |      0.4500 μs |         - |         - |         - |             - |
| Translate                               |      4.5400 μs |      12.8856 μs |       3.3463 μs |      2.6000 μs |         - |         - |         - |             - |
| FormatMessage                           |      4.3500 μs |      17.5031 μs |       2.7086 μs |      5.5500 μs |         - |         - |         - |             - |
| IsJson                                  |      4.0600 μs |       5.2488 μs |       1.3631 μs |      4.3000 μs |         - |         - |         - |             - |
| Format                                  |      3.2600 μs |      10.6281 μs |       2.7601 μs |      1.8000 μs |         - |         - |         - |             - |
| ParseFamily                             |    186.4600 μs |     249.3964 μs |      64.7675 μs |    175.0000 μs |         - |         - |         - |       24312 B |
| Soundex                                 |    208.3000 μs |     447.1534 μs |     116.1243 μs |    142.4000 μs |         - |         - |         - |       24280 B |
| Compression                             |    237.6000 μs |     203.3845 μs |      52.8183 μs |    224.0000 μs |         - |         - |         - |       24320 B |
| ApproxCountDistinct                     |    321.9250 μs |     240.7912 μs |      37.2627 μs |    337.4500 μs |         - |         - |         - |       24488 B |
| PercentileAggregateFunctions            |     10.2000 μs |      13.0241 μs |       3.3823 μs |     11.2000 μs |         - |         - |         - |             - |
| SqlServerAggregateFunctions             |    234.9000 μs |     144.0040 μs |      37.3974 μs |    244.0000 μs |         - |         - |         - |       24608 B |
| StringAggregateOrdered                  |    504.6800 μs |     194.8339 μs |      50.5977 μs |    484.9000 μs |         - |         - |         - |       73136 B |
| StringAggregateDistinct                 |    753.7600 μs |     152.3640 μs |      39.5685 μs |    759.4000 μs |         - |         - |         - |       86688 B |
| StringAggregateCustomSeparator          |    762.7000 μs |     284.3326 μs |      73.8403 μs |    797.3000 μs |         - |         - |         - |       73136 B |
| StringAggregateLargeGroup               |    537.8500 μs |     167.0917 μs |      25.8576 μs |    538.6500 μs |         - |         - |         - |       77000 B |
| StringAggregateSummaryMatrix            |  1,414.0800 μs |     502.0519 μs |     130.3813 μs |  1,345.1000 μs |         - |         - |         - |      203992 B |
| StringAggregateGroupCaseMatrix          |  1,345.6500 μs |     463.9299 μs |      71.7937 μs |  1,319.1000 μs |         - |         - |         - |      157352 B |
| StringAggregationSummaryMatrix          |  1,346.1250 μs |     130.0262 μs |      20.1217 μs |  1,342.4000 μs |         - |         - |         - |      203992 B |
| StringAggregationGroupCaseMatrix        |  1,599.5250 μs |     692.0537 μs |     107.0961 μs |  1,635.1000 μs |         - |         - |         - |      157352 B |
| StringAggregationVariants               |  2,642.5000 μs |   1,655.0897 μs |     256.1270 μs |  2,653.9500 μs |         - |         - |         - |      372704 B |
| SequenceNextValue                       |    634.3750 μs |     630.1765 μs |      97.5205 μs |    676.5000 μs |         - |         - |         - |       57440 B |
| ParseJsonExtract                        |     13.9800 μs |      13.5879 μs |       3.5287 μs |     14.6000 μs |         - |         - |         - |         800 B |
| JsonInsertCast                          |    420.9000 μs |     163.6123 μs |      42.4896 μs |    424.4000 μs |         - |         - |         - |       44352 B |
| JsonInsertCastReturnsNull               |    473.2600 μs |     359.2171 μs |      93.2875 μs |    431.4000 μs |         - |         - |         - |       44352 B |
| JsonScalarRead                          |    521.0750 μs |     140.5156 μs |      21.7449 μs |    521.8000 μs |         - |         - |         - |       43680 B |
| JsonPathRead                            |    615.6000 μs |     190.9238 μs |      49.5823 μs |    634.0000 μs |         - |         - |         - |       45736 B |
| JsonMissingPathRead                     |    542.8800 μs |     283.3581 μs |      73.5872 μs |    510.0000 μs |         - |         - |         - |       44552 B |
| JsonMissingPathReturnsNull              |    705.6250 μs |     112.9738 μs |      17.4828 μs |    702.1000 μs |         - |         - |         - |       44552 B |
| JsonQueryRootFragment                   |      8.2000 μs |      11.0198 μs |       2.8618 μs |      9.3000 μs |         - |         - |         - |             - |
| JsonModifyReplace                       |      6.6600 μs |      13.5502 μs |       3.5189 μs |      8.1000 μs |         - |         - |         - |             - |
| JsonTypedFieldMatrix                    |  5,359.3500 μs |   1,190.3040 μs |     184.2009 μs |  5,305.4000 μs |         - |         - |         - |      685576 B |
| JsonEachFromArray                       |    507.8200 μs |     272.8737 μs |      70.8644 μs |    471.5000 μs |         - |         - |         - |       42376 B |
| JsonEachFromObject                      |    423.6800 μs |     226.5050 μs |      58.8226 μs |    459.5000 μs |         - |         - |         - |       42792 B |
| JsonTreeStructure                       |      5.1300 μs |       9.7201 μs |       2.5243 μs |      5.9500 μs |         - |         - |         - |             - |
| OpenJsonArray                           |      5.1600 μs |       6.9770 μs |       1.8119 μs |      5.9000 μs |         - |         - |         - |             - |
| CreateTableWithFK                       |  1,771.2800 μs |     811.7702 μs |     210.8142 μs |  1,817.8000 μs |         - |         - |         - |      322888 B |
| CreateTableWithFKInsert                 |  2,202.8200 μs |     830.3219 μs |     215.6320 μs |  2,154.1000 μs |         - |         - |         - |      323000 B |
| InsertInTableWithFK                     |  1,591.3250 μs |     148.0565 μs |      22.9119 μs |  1,587.7000 μs |         - |         - |         - |      323000 B |
| DropTable                               |  1,103.4800 μs |     443.7698 μs |     115.2456 μs |  1,070.7000 μs |         - |         - |         - |      174640 B |
| TempTableCreateAndUse                   |  1,938.8000 μs |     770.1798 μs |     200.0132 μs |  1,837.6000 μs |         - |         - |         - |      289736 B |
| TempTableCrossConnectionIsolation       |  1,233.5800 μs |     332.6370 μs |      86.3848 μs |  1,235.1000 μs |         - |         - |         - |      174456 B |
| ResetVolatileData                       |     71.3200 μs |     163.2336 μs |      42.3912 μs |     53.2000 μs |         - |         - |         - |       18904 B |
| ResetAllVolatileData                    |     86.3000 μs |     171.9374 μs |      44.6516 μs |     84.0000 μs |         - |         - |         - |       18936 B |
| ConnectionReopenAfterClose              |     67.0600 μs |     155.6300 μs |      40.4166 μs |     77.7000 μs |         - |         - |         - |       17904 B |
| FluentSchemaBuild                       |      7.6500 μs |      11.4779 μs |       2.9808 μs |      9.1500 μs |         - |         - |         - |         216 B |
| FluentSeed100                           |     25.4750 μs |      21.5187 μs |       3.3300 μs |     25.4500 μs |         - |         - |         - |        8040 B |
| FluentSeed1000                          |     72.9500 μs |      16.6890 μs |       2.5826 μs |     71.8500 μs |         - |         - |         - |       80040 B |
| FluentScenarioCompose                   |     15.3750 μs |      28.4982 μs |       4.4101 μs |     17.0500 μs |         - |         - |         - |        1320 B |
| SchemaSnapshotExport                    |     39.7000 μs |      61.8817 μs |      16.0705 μs |     36.5000 μs |         - |         - |         - |        1960 B |
| SchemaSnapshotToJson                    |     36.5300 μs |      55.9566 μs |      14.5318 μs |     40.6500 μs |         - |         - |         - |         288 B |
| SchemaSnapshotLoadJson                  |     27.4500 μs |      31.4388 μs |       4.8652 μs |     29.6000 μs |         - |         - |         - |         432 B |
| SchemaSnapshotApply                     |     48.4500 μs |      97.9363 μs |      15.1557 μs |     54.7500 μs |         - |         - |         - |        1960 B |
| SchemaSnapshotRoundTrip                 |    162.8000 μs |      78.6507 μs |      12.1713 μs |    162.6000 μs |         - |         - |         - |        3696 B |
| SchemaSnapshotCompare                   |     71.1000 μs |      43.9257 μs |       6.7975 μs |     73.2500 μs |         - |         - |         - |        7672 B |
| TemporalCurrentTimestamp                |    149.1200 μs |     207.5578 μs |      53.9021 μs |    146.7000 μs |         - |         - |         - |       12832 B |
| TemporalDateAdd                         |    518.1600 μs |     285.6278 μs |      74.1766 μs |    484.2000 μs |         - |         - |         - |       36536 B |
| TemporalNowWhere                        |    197.4200 μs |     282.3195 μs |      73.3175 μs |    161.5000 μs |         - |         - |         - |       17760 B |
| TemporalNowOrderBy                      |    496.0000 μs |     243.0384 μs |      37.6105 μs |    480.1000 μs |         - |         - |         - |       54280 B |
| TemporalFieldMatrix                     |  5,993.2750 μs |   5,711.2267 μs |     883.8186 μs |  5,902.4500 μs |         - |         - |         - |      642288 B |
| TemporalComparisonMatrix                |  4,435.2000 μs |     476.1713 μs |      73.6880 μs |  4,416.8000 μs |         - |         - |         - |      582240 B |
| TemporalArithmeticMatrix                |  6,352.6250 μs |     878.6676 μs |     135.9748 μs |  6,354.8500 μs |         - |         - |         - |      662072 B |
| TemporalDateTrunc                       |      6.6000 μs |      17.0345 μs |       4.4238 μs |      7.9000 μs |         - |         - |         - |             - |
| TemporalTimeZoneOffset                  |      5.5600 μs |       8.3329 μs |       2.1640 μs |      6.8000 μs |         - |         - |         - |             - |
| TemporalFromParts                       |      5.9600 μs |      10.7563 μs |       2.7934 μs |      6.6000 μs |         - |         - |         - |             - |
| TemporalEndOfMonth                      |      5.3000 μs |       7.7827 μs |       2.0211 μs |      6.1000 μs |         - |         - |         - |             - |
| TemporalDateDiffBig                     |      6.3800 μs |      14.8871 μs |       3.8661 μs |      8.2000 μs |         - |         - |         - |             - |
| SavepointCreate                         |     70.3200 μs |     163.5988 μs |      42.4861 μs |     49.0000 μs |         - |         - |         - |        3952 B |
| RollbackToSavepoint                     |  2,130.7250 μs |     389.6990 μs |      60.3063 μs |  2,124.0500 μs |         - |         - |         - |      289720 B |
| ReleaseSavepoint                        |     91.6500 μs |     111.1519 μs |      17.2009 μs |     92.0000 μs |         - |         - |         - |        7736 B |
| NestedSavepointFlow                     |  2,976.5700 μs |   2,501.0437 μs |     649.5131 μs |  2,642.6500 μs |         - |         - |         - |      327912 B |
| TransactionCommit                       |  2,552.2750 μs |     697.8203 μs |     107.9885 μs |  2,532.8000 μs |         - |         - |         - |      256488 B |
| TransactionRollback                     |  1,981.9600 μs |   1,658.6964 μs |     430.7582 μs |  1,695.8000 μs |         - |         - |         - |      251568 B |
| TransactionalUpdateDeleteCommit         |  3,296.3700 μs |   2,316.1856 μs |     601.5061 μs |  2,926.9500 μs |         - |         - |         - |      389240 B |
| ParameterTransactionCommit              |  5,166.9400 μs |   1,957.0471 μs |     508.2389 μs |  5,214.0000 μs |         - |         - |         - |      600928 B |
| ParameterTransactionRollback            |  2,572.0600 μs |   2,047.7445 μs |     531.7928 μs |  2,304.3000 μs |         - |         - |         - |      335984 B |
| TempTableRollback                       |  1,005.9250 μs |     926.7725 μs |     143.4191 μs |    999.0500 μs |         - |         - |         - |      140592 B |
