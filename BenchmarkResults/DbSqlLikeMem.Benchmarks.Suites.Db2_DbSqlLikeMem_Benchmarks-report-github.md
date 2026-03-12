```

BenchmarkDotNet v0.15.8, Windows 11 (10.0.26200.7922/25H2/2025Update/HudsonValley2)
Intel Core Ultra 9 285H 2.90GHz, 1 CPU, 16 logical and 16 physical cores
.NET SDK 10.0.200
  [Host]     : .NET 8.0.25 (8.0.25, 8.0.2526.11203), X64 RyuJIT x86-64-v3
  DefaultJob : .NET 8.0.25 (8.0.25, 8.0.2526.11203), X64 RyuJIT x86-64-v3


```
| Method              | Mean         | Error      | StdDev     | Median       | Gen0     | Gen1    | Allocated  |
|-------------------- |-------------:|-----------:|-----------:|-------------:|---------:|--------:|-----------:|
| ConnectionOpen      |     3.234 μs |  0.0634 μs |  0.0910 μs |     3.214 μs |   1.5068 |  0.0725 |   18.48 KB |
| CreateSchema        |    14.557 μs |  0.2888 μs |  0.3210 μs |    14.659 μs |   2.9144 |  0.1526 |   35.83 KB |
| InsertSingle        |    35.441 μs |  0.7042 μs |  1.8795 μs |    35.185 μs |   5.8594 |  2.1973 |   73.67 KB |
| InsertBatch100      | 1,230.168 μs | 24.4243 μs | 35.0286 μs | 1,228.775 μs | 187.5000 | 93.7500 | 2318.69 KB |
| SelectByPk          |    35.072 μs |  0.6932 μs |  1.7263 μs |    34.953 μs |   6.1035 |  2.4414 |   75.31 KB |
| SelectJoin          |    88.110 μs |  1.7584 μs |  5.1014 μs |    88.546 μs |  13.1836 |  6.3477 |  163.58 KB |
| UpdateByPk          |    50.275 μs |  0.9966 μs |  2.4258 μs |    50.720 μs |   7.8125 |  7.3242 |   96.39 KB |
| DeleteByPk          |    55.665 μs |  1.1125 μs |  2.3708 μs |    55.781 μs |   8.7891 |  8.3008 |  109.03 KB |
| Upsert              |           NA |         NA |         NA |           NA |       NA |      NA |         NA |
| SequenceNextValue   |     6.914 μs |  0.1351 μs |  0.1608 μs |     6.936 μs |   2.1286 |  0.1068 |   26.16 KB |
| StringAggregate     |    73.688 μs |  1.5884 μs |  4.6585 μs |    72.736 μs |  11.2305 |  5.3711 |  140.22 KB |
| DateScalar          |           NA |         NA |         NA |           NA |       NA |      NA |         NA |
| TransactionCommit   |    36.473 μs |  0.7245 μs |  1.9337 μs |    36.444 μs |   6.1035 |  2.1973 |   75.71 KB |
| TransactionRollback |    49.258 μs |  2.1208 μs |  6.2533 μs |    51.213 μs |   5.8594 |  2.4414 |    73.3 KB |

Benchmarks with issues:
  Db2_DbSqlLikeMem_Benchmarks.Upsert: DefaultJob
  Db2_DbSqlLikeMem_Benchmarks.DateScalar: DefaultJob
