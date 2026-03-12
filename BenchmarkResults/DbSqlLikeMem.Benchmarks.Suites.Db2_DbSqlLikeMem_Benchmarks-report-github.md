```

BenchmarkDotNet v0.15.8, Windows 11 (10.0.26200.7922/25H2/2025Update/HudsonValley2)
Intel Core Ultra 9 285H 2.90GHz, 1 CPU, 16 logical and 16 physical cores
.NET SDK 10.0.200
  [Host]     : .NET 8.0.25 (8.0.25, 8.0.2526.11203), X64 RyuJIT x86-64-v3
  DefaultJob : .NET 8.0.25 (8.0.25, 8.0.2526.11203), X64 RyuJIT x86-64-v3


```
| Method              | Mean         | Error      | StdDev     | Gen0     | Gen1    | Allocated  |
|-------------------- |-------------:|-----------:|-----------:|---------:|--------:|-----------:|
| ConnectionOpen      |     3.360 μs |  0.0670 μs |  0.1617 μs |   1.5068 |  0.0725 |   18.48 KB |
| CreateSchema        |    15.069 μs |  0.2914 μs |  0.3469 μs |   2.8992 |  0.1526 |   35.84 KB |
| InsertSingle        |    35.289 μs |  0.7048 μs |  1.7941 μs |   5.8594 |  2.1973 |   73.68 KB |
| InsertBatch100      | 1,199.457 μs | 23.6394 μs | 50.3775 μs | 187.5000 | 93.7500 | 2318.68 KB |
| SelectByPk          |    35.380 μs |  0.7107 μs |  2.0956 μs |   6.1035 |  2.4414 |   75.31 KB |
| SelectJoin          |    88.177 μs |  1.7560 μs |  3.9636 μs |  13.1836 |  6.3477 |  163.57 KB |
| UpdateByPk          |    50.373 μs |  1.0052 μs |  2.4468 μs |   7.8125 |  7.3242 |   96.39 KB |
| DeleteByPk          |    55.276 μs |  1.1036 μs |  3.0211 μs |   8.7891 |  8.3008 |  109.04 KB |
| Upsert              |           NA |         NA |         NA |       NA |      NA |         NA |
| SequenceNextValue   |     6.909 μs |  0.1382 μs |  0.2854 μs |   2.1286 |  0.1068 |   26.16 KB |
| StringAggregate     |    72.055 μs |  1.4371 μs |  4.0299 μs |  11.2305 |  5.3711 |  140.22 KB |
| DateScalar          |           NA |         NA |         NA |       NA |      NA |         NA |
| TransactionCommit   |    35.840 μs |  0.7167 μs |  1.6610 μs |   6.1035 |  2.1973 |   75.72 KB |
| TransactionRollback |    35.275 μs |  0.6990 μs |  1.5634 μs |   5.8594 |  2.4414 |   73.31 KB |

Benchmarks with issues:
  Db2_DbSqlLikeMem_Benchmarks.Upsert: DefaultJob
  Db2_DbSqlLikeMem_Benchmarks.DateScalar: DefaultJob
