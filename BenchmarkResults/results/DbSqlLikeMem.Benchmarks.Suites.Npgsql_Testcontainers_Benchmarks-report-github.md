```

BenchmarkDotNet v0.15.8, Windows 11 (10.0.26200.8037/25H2/2025Update/HudsonValley2)
Intel Core Ultra 9 285H 2.90GHz, 1 CPU, 16 logical and 16 physical cores
.NET SDK 10.0.200
  [Host]     : .NET 8.0.25 (8.0.25, 8.0.2526.11203), X64 RyuJIT x86-64-v3
  Job-ZDAPPP : .NET 8.0.25 (8.0.25, 8.0.2526.11203), X64 RyuJIT x86-64-v3

IterationCount=3  LaunchCount=1  RunStrategy=Throughput  
WarmupCount=1  

```
| Method              | Mean [μs]      | Error [μs]      | StdDev [μs]   | Gen0   | Allocated [B] |
|-------------------- |---------------:|----------------:|--------------:|-------:|--------------:|
| ConnectionOpen      |      0.2077 μs |       0.0617 μs |     0.0034 μs | 0.0165 |         208 B |
| CreateSchema        |  2,810.4868 μs |   2,478.1644 μs |   135.8366 μs |      - |        2800 B |
| InsertSingle        |  2,964.7857 μs |  10,274.2200 μs |   563.1647 μs |      - |        2640 B |
| InsertBatch100      | 42,904.8697 μs | 128,359.2669 μs | 7,035.8046 μs |      - |       19852 B |
| SelectByPk          |  2,647.7814 μs |   8,142.2557 μs |   446.3045 μs |      - |        2648 B |
| SelectJoin          |  5,303.2370 μs |   6,839.2545 μs |   374.8826 μs |      - |        4609 B |
| UpdateByPk          |  3,325.4391 μs |   2,455.5262 μs |   134.5957 μs |      - |        2225 B |
| DeleteByPk          |  3,786.0099 μs |   1,331.7484 μs |    72.9976 μs |      - |        1976 B |
| Upsert              |  3,788.0298 μs |   6,449.8027 μs |   353.5354 μs |      - |        2267 B |
| SequenceNextValue   |  1,903.1569 μs |   5,162.9535 μs |   282.9989 μs |      - |        1208 B |
| StringAggregate     |  3,913.1721 μs |   8,609.7579 μs |   471.9299 μs |      - |        2072 B |
| DateScalar          |    340.9437 μs |     299.3829 μs |    16.4102 μs |      - |         648 B |
| TransactionCommit   |  2,635.4426 μs |   1,402.8394 μs |    76.8944 μs |      - |        2688 B |
| TransactionRollback |  2,674.4565 μs |     811.0696 μs |    44.4575 μs |      - |        2744 B |
