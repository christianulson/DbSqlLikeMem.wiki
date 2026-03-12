```

BenchmarkDotNet v0.15.8, Windows 11 (10.0.26200.8037/25H2/2025Update/HudsonValley2)
Intel Core Ultra 9 285H 2.90GHz, 1 CPU, 16 logical and 16 physical cores
.NET SDK 10.0.200
  [Host]     : .NET 8.0.25 (8.0.25, 8.0.2526.11203), X64 RyuJIT x86-64-v3
  Job-ZDAPPP : .NET 8.0.25 (8.0.25, 8.0.2526.11203), X64 RyuJIT x86-64-v3

IterationCount=3  LaunchCount=1  RunStrategy=Throughput  
WarmupCount=1  

```
| Method              | Mean [μs]      | Error [μs]     | StdDev [μs]  | Allocated [KB] |
|-------------------- |---------------:|---------------:|-------------:|---------------:|
| ConnectionOpen      | 1,166,609.9 μs |   132,938.2 μs |   7,286.8 μs |       18.45 KB |
| CreateSchema        | 2,149,100.6 μs |   119,149.2 μs |   6,531.0 μs |       27.63 KB |
| InsertSingle        | 1,260,145.1 μs |   581,588.0 μs |  31,878.8 μs |       40.61 KB |
| InsertBatch100      | 2,156,271.5 μs |   135,097.1 μs |   7,405.1 μs |      287.21 KB |
| SelectByPk          | 2,161,887.0 μs |   163,910.8 μs |   8,984.5 μs |       40.78 KB |
| SelectJoin          | 2,152,251.4 μs |   110,572.4 μs |   6,060.8 μs |       52.02 KB |
| UpdateByPk          | 2,154,715.1 μs |   328,258.1 μs |  17,992.9 μs |       43.22 KB |
| DeleteByPk          | 1,861,970.4 μs | 9,215,774.9 μs | 505,147.7 μs |       45.19 KB |
| Upsert              | 1,267,790.1 μs |   292,593.3 μs |  16,038.0 μs |       44.04 KB |
| SequenceNextValue   | 1,163,484.1 μs |    58,233.4 μs |   3,192.0 μs |       37.94 KB |
| StringAggregate     | 1,562,118.8 μs | 9,426,039.9 μs | 516,673.1 μs |       45.79 KB |
| DateScalar          | 1,145,462.7 μs |   168,046.9 μs |   9,211.2 μs |       34.04 KB |
| TransactionCommit   | 1,555,947.2 μs | 9,459,156.7 μs | 518,488.3 μs |       40.61 KB |
| TransactionRollback | 2,154,104.8 μs |   274,357.9 μs |  15,038.5 μs |       40.59 KB |
