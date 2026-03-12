```

BenchmarkDotNet v0.15.8, Windows 11 (10.0.26200.7922/25H2/2025Update/HudsonValley2)
Intel Core Ultra 9 285H 2.90GHz, 1 CPU, 16 logical and 16 physical cores
.NET SDK 10.0.200
  [Host]     : .NET 8.0.25 (8.0.25, 8.0.2526.11203), X64 RyuJIT x86-64-v3
  DefaultJob : .NET 8.0.25 (8.0.25, 8.0.2526.11203), X64 RyuJIT x86-64-v3


```
| Method              | Mean      | Error     | StdDev    | Median    | Gen0   | Allocated |
|-------------------- |----------:|----------:|----------:|----------:|-------:|----------:|
| ConnectionOpen      |  15.26 μs |  0.683 μs |  1.959 μs |  14.74 μs |      - |     352 B |
| CreateSchema        |  95.10 μs |  3.232 μs |  9.063 μs |  94.73 μs | 0.2441 |    3232 B |
| InsertSingle        |  68.10 μs |  3.868 μs | 10.781 μs |  67.77 μs | 0.2441 |    3128 B |
| InsertBatch100      | 505.68 μs | 17.590 μs | 50.468 μs | 492.51 μs | 4.8828 |   70432 B |
| SelectByPk          |  72.66 μs |  4.041 μs | 11.398 μs |  69.18 μs | 0.2441 |    3168 B |
| SelectJoin          | 122.40 μs |  4.996 μs | 14.334 μs | 123.59 μs | 0.3662 |    6072 B |
| UpdateByPk          |  73.69 μs |  4.168 μs | 11.688 μs |  69.27 μs | 0.2441 |    3800 B |
| DeleteByPk          |  84.18 μs |  5.750 μs | 16.498 μs |  79.60 μs | 0.2441 |    4312 B |
| Upsert              |  78.38 μs |  4.187 μs | 11.878 μs |  72.95 μs | 0.2441 |    3960 B |
| StringAggregate     |  85.18 μs |  4.980 μs | 14.127 μs |  81.83 μs | 0.2441 |    4456 B |
| DateScalar          |  17.88 μs |  0.749 μs |  2.137 μs |  17.53 μs | 0.0610 |    1064 B |
| TransactionCommit   |  77.49 μs |  4.026 μs | 11.420 μs |  75.76 μs | 0.6104 |    7712 B |
| TransactionRollback |  73.67 μs |  3.735 μs | 10.594 μs |  69.12 μs | 0.6104 |    7720 B |
