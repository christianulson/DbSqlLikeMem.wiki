```

BenchmarkDotNet v0.15.8, Windows 11 (10.0.26200.8037/25H2/2025Update/HudsonValley2)
Intel Core Ultra 9 285H 2.90GHz, 1 CPU, 16 logical and 16 physical cores
.NET SDK 10.0.200
  [Host]     : .NET 8.0.25 (8.0.25, 8.0.2526.11203), X64 RyuJIT x86-64-v3
  Job-ZDAPPP : .NET 8.0.25 (8.0.25, 8.0.2526.11203), X64 RyuJIT x86-64-v3

IterationCount=3  LaunchCount=1  RunStrategy=Throughput  
WarmupCount=1  

```
| Method              | Mean [μs]       | Error [μs]      | StdDev [μs]    | Gen0   | Allocated [B] |
|-------------------- |----------------:|----------------:|---------------:|-------:|--------------:|
| ConnectionOpen      |       0.9056 μs |       0.5166 μs |      0.0283 μs | 0.0315 |         400 B |
| CreateSchema        |  23,311.5604 μs |  40,248.2936 μs |  2,206.1448 μs |      - |        2462 B |
| InsertSingle        |  19,215.6865 μs |  23,328.4753 μs |  1,278.7125 μs |      - |        3016 B |
| InsertBatch100      | 578,437.8333 μs | 484,683.1250 μs | 26,567.1177 μs |      - |       49432 B |
| SelectByPk          |  35,065.1690 μs | 101,730.7182 μs |  5,576.2040 μs |      - |        3102 B |
| SelectJoin          |  63,930.5185 μs |  90,922.9648 μs |  4,983.7945 μs |      - |        5084 B |
| UpdateByPk          |  37,913.8178 μs |  94,708.1863 μs |  5,191.2753 μs |      - |        3610 B |
| DeleteByPk          |  43,138.5636 μs |  48,469.2132 μs |  2,656.7611 μs |      - |        3820 B |
| Upsert              |  43,956.5500 μs |  58,219.5403 μs |  3,191.2095 μs |      - |        3870 B |
| SequenceNextValue   |  29,660.2313 μs |  10,606.6974 μs |    581.3889 μs |      - |        2544 B |
| StringAggregate     |  46,088.6182 μs |  62,011.4823 μs |  3,399.0586 μs |      - |        3900 B |
| DateScalar          |     698.3044 μs |   1,086.2219 μs |     59.5395 μs |      - |        1528 B |
| TransactionCommit   |  30,844.5344 μs |  19,243.0763 μs |  1,054.7779 μs |      - |        3640 B |
| TransactionRollback |  22,396.7635 μs |  15,111.4850 μs |    828.3115 μs |      - |        3640 B |
