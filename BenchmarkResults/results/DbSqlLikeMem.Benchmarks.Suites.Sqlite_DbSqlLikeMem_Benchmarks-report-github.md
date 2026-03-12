```

BenchmarkDotNet v0.15.8, Windows 11 (10.0.26200.8037/25H2/2025Update/HudsonValley2)
Intel Core Ultra 9 285H 2.90GHz, 1 CPU, 16 logical and 16 physical cores
.NET SDK 10.0.200
  [Host]     : .NET 8.0.25 (8.0.25, 8.0.2526.11203), X64 RyuJIT x86-64-v3
  Job-ZDAPPP : .NET 8.0.25 (8.0.25, 8.0.2526.11203), X64 RyuJIT x86-64-v3

IterationCount=3  LaunchCount=1  RunStrategy=Throughput  
WarmupCount=1  

```
| Method              | Mean [μs]    | Error [μs]   | StdDev [μs] | Gen0     | Gen1     | Allocated [KB] |
|-------------------- |-------------:|-------------:|------------:|---------:|---------:|---------------:|
| ConnectionOpen      |     3.823 μs |     3.741 μs |   0.2050 μs |   1.6212 |   0.0839 |        19.9 KB |
| CreateSchema        |    13.959 μs |     1.132 μs |   0.0620 μs |   3.0518 |   0.1526 |       37.55 KB |
| InsertSingle        |    48.810 μs |   202.819 μs |  11.1172 μs |   5.8594 |   2.6855 |       73.56 KB |
| InsertBatch100      | 1,172.132 μs | 1,556.030 μs |  85.2912 μs | 183.5938 | 181.6406 |     2252.77 KB |
| SelectByPk          |    49.942 μs |   404.969 μs |  22.1977 μs |   5.8594 |   2.4414 |       73.01 KB |
| SelectJoin          |   109.833 μs |   339.398 μs |  18.6036 μs |  12.6953 |   6.3477 |      160.53 KB |
| UpdateByPk          |    54.356 μs |   113.879 μs |   6.2421 μs |   7.3242 |   7.0801 |       92.41 KB |
| DeleteByPk          |   100.434 μs |   718.767 μs |  39.3980 μs |   8.7891 |   8.3008 |       107.9 KB |
| Upsert              |    55.507 μs |   105.942 μs |   5.8070 μs |   8.3008 |   4.8828 |      101.99 KB |
| StringAggregate     |   103.193 μs |   414.762 μs |  22.7345 μs |   9.7656 |   9.2773 |      123.15 KB |
| DateScalar          |    12.519 μs |    10.668 μs |   0.5848 μs |   3.2959 |   0.1831 |        40.8 KB |
| TransactionCommit   |    48.778 μs |   167.024 μs |   9.1552 μs |   6.1035 |   2.4414 |       75.59 KB |
| TransactionRollback |    43.513 μs |   225.613 μs |  12.3666 μs |   5.8594 |   2.4414 |       73.23 KB |
