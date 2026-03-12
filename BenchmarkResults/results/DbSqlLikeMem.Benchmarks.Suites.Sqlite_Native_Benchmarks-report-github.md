```

BenchmarkDotNet v0.15.8, Windows 11 (10.0.26200.8037/25H2/2025Update/HudsonValley2)
Intel Core Ultra 9 285H 2.90GHz, 1 CPU, 16 logical and 16 physical cores
.NET SDK 10.0.200
  [Host]     : .NET 8.0.25 (8.0.25, 8.0.2526.11203), X64 RyuJIT x86-64-v3
  Job-ZDAPPP : .NET 8.0.25 (8.0.25, 8.0.2526.11203), X64 RyuJIT x86-64-v3

IterationCount=3  LaunchCount=1  RunStrategy=Throughput  
WarmupCount=1  

```
| Method              | Mean [μs]  | Error [μs] | StdDev [μs] | Gen0   | Gen1   | Allocated [B] |
|-------------------- |-----------:|-----------:|------------:|-------:|-------:|--------------:|
| ConnectionOpen      |   8.418 μs |   2.014 μs |   0.1104 μs | 0.0153 |      - |         352 B |
| CreateSchema        |  50.723 μs |   5.821 μs |   0.3191 μs | 0.2441 |      - |        3212 B |
| InsertSingle        |  41.472 μs |  24.730 μs |   1.3555 μs | 0.2441 |      - |        3123 B |
| InsertBatch100      | 238.829 μs | 146.527 μs |   8.0316 μs | 5.3711 |      - |       70416 B |
| SelectByPk          |  39.125 μs |  36.162 μs |   1.9821 μs | 0.2441 |      - |        3163 B |
| SelectJoin          |  63.582 μs |  31.483 μs |   1.7257 μs | 0.3662 |      - |        6062 B |
| UpdateByPk          |  39.891 μs |   3.697 μs |   0.2027 μs | 0.2441 |      - |        3795 B |
| DeleteByPk          |  41.531 μs |   7.534 μs |   0.4130 μs | 0.3052 |      - |        4307 B |
| Upsert              |  41.483 μs |  26.588 μs |   1.4574 μs | 0.3052 |      - |        3955 B |
| StringAggregate     |  47.984 μs |   7.411 μs |   0.4062 μs | 0.3052 |      - |        4451 B |
| DateScalar          |  11.992 μs |  27.228 μs |   1.4924 μs | 0.0763 |      - |        1064 B |
| TransactionCommit   |  47.472 μs |  18.453 μs |   1.0115 μs | 0.6104 | 0.0610 |        7707 B |
| TransactionRollback |  42.525 μs |   6.145 μs |   0.3368 μs | 0.6104 | 0.0610 |        7715 B |
