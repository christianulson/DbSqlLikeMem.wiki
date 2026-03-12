```

BenchmarkDotNet v0.15.8, Windows 11 (10.0.26200.7922/25H2/2025Update/HudsonValley2)
Intel Core Ultra 9 285H 2.90GHz, 1 CPU, 16 logical and 16 physical cores
.NET SDK 10.0.200
  [Host]     : .NET 8.0.25 (8.0.25, 8.0.2526.11203), X64 RyuJIT x86-64-v3
  DefaultJob : .NET 8.0.25 (8.0.25, 8.0.2526.11203), X64 RyuJIT x86-64-v3


```
| Method              | Mean       | Error     | StdDev    | Gen0   | Gen1   | Allocated |
|-------------------- |-----------:|----------:|----------:|-------:|-------:|----------:|
| ConnectionOpen      |   9.867 μs | 0.1288 μs | 0.1142 μs | 0.0153 |      - |     352 B |
| CreateSchema        |  57.695 μs | 1.1022 μs | 1.3121 μs | 0.2441 |      - |    3227 B |
| InsertSingle        |  41.067 μs | 0.7829 μs | 0.9615 μs | 0.2441 |      - |    3118 B |
| InsertBatch100      | 262.114 μs | 4.3924 μs | 4.1086 μs | 5.3711 |      - |   70432 B |
| SelectByPk          |  51.522 μs | 0.8782 μs | 0.8215 μs | 0.2441 |      - |    3168 B |
| SelectJoin          |  84.483 μs | 1.6683 μs | 2.4970 μs | 0.3662 |      - |    6072 B |
| UpdateByPk          |  56.623 μs | 0.7090 μs | 0.6285 μs | 0.2441 |      - |    3790 B |
| DeleteByPk          |  58.957 μs | 1.1573 μs | 1.2864 μs | 0.3052 |      - |    4302 B |
| Upsert              |  44.880 μs | 0.8707 μs | 1.0365 μs | 0.3052 |      - |    3960 B |
| StringAggregate     |  45.709 μs | 0.8860 μs | 1.1205 μs | 0.3052 |      - |    4451 B |
| DateScalar          |  10.594 μs | 0.2062 μs | 0.1929 μs | 0.0763 |      - |    1064 B |
| TransactionCommit   |  43.206 μs | 0.5181 μs | 0.4593 μs | 0.6104 | 0.0610 |    7712 B |
| TransactionRollback |  45.842 μs | 0.5078 μs | 0.4750 μs | 0.6104 | 0.0610 |    7710 B |
