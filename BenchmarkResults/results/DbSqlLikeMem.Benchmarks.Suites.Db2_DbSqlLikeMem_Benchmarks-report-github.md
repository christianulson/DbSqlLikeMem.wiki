```

BenchmarkDotNet v0.15.8, Windows 11 (10.0.26200.8037/25H2/2025Update/HudsonValley2)
Intel Core Ultra 9 285H 2.90GHz, 1 CPU, 16 logical and 16 physical cores
.NET SDK 10.0.200
  [Host]     : .NET 8.0.25 (8.0.25, 8.0.2526.11203), X64 RyuJIT x86-64-v3
  Job-ZDAPPP : .NET 8.0.25 (8.0.25, 8.0.2526.11203), X64 RyuJIT x86-64-v3

IterationCount=3  LaunchCount=1  RunStrategy=Throughput  
WarmupCount=1  

```
| Method              | Mean [μs]    | Error [μs]    | StdDev [μs] | Gen0     | Gen1    | Allocated [KB] |
|-------------------- |-------------:|--------------:|------------:|---------:|--------:|---------------:|
| ConnectionOpen      |     3.040 μs |     0.7441 μs |   0.0408 μs |   1.5068 |  0.0725 |       18.48 KB |
| CreateSchema        |    15.980 μs |    16.0440 μs |   0.8794 μs |   2.9144 |  0.1678 |       35.84 KB |
| InsertSingle        |    51.250 μs |   227.9711 μs |  12.4959 μs |   5.8594 |  2.1973 |       73.67 KB |
| InsertBatch100      | 1,260.977 μs |   953.4642 μs |  52.2626 μs | 187.5000 | 93.7500 |     2318.71 KB |
| SelectByPk          |    65.538 μs |   265.1267 μs |  14.5325 μs |   6.1035 |  2.4414 |       75.31 KB |
| SelectJoin          |   220.182 μs | 1,597.9387 μs |  87.5884 μs |  12.6953 |  5.8594 |      163.57 KB |
| UpdateByPk          |   110.977 μs |   659.4222 μs |  36.1452 μs |   7.8125 |  7.3242 |       96.38 KB |
| DeleteByPk          |   100.313 μs |   592.9287 μs |  32.5004 μs |   8.7891 |  8.3008 |      109.03 KB |
| Upsert              |           NA |            NA |          NA |       NA |      NA |             NA |
| SequenceNextValue   |     7.086 μs |     3.3637 μs |   0.1844 μs |   2.1286 |  0.1068 |       26.16 KB |
| StringAggregate     |   111.764 μs |   352.6278 μs |  19.3287 μs |  11.2305 |  5.3711 |      140.23 KB |
| DateScalar          |           NA |            NA |          NA |       NA |      NA |             NA |
| TransactionCommit   |    48.538 μs |   192.7845 μs |  10.5672 μs |   6.1035 |  2.1973 |       75.71 KB |
| TransactionRollback |    50.366 μs |   178.3618 μs |   9.7766 μs |   5.8594 |  2.4414 |        73.3 KB |

Benchmarks with issues:
  Db2_DbSqlLikeMem_Benchmarks.Upsert: Job-ZDAPPP(IterationCount=3, LaunchCount=1, RunStrategy=Throughput, WarmupCount=1)
  Db2_DbSqlLikeMem_Benchmarks.DateScalar: Job-ZDAPPP(IterationCount=3, LaunchCount=1, RunStrategy=Throughput, WarmupCount=1)
