```

BenchmarkDotNet v0.15.8, Windows 11 (10.0.26200.8037/25H2/2025Update/HudsonValley2)
Intel Core Ultra 9 285H 2.90GHz, 1 CPU, 16 logical and 16 physical cores
.NET SDK 10.0.200
  [Host]     : .NET 8.0.25 (8.0.25, 8.0.2526.11203), X64 RyuJIT x86-64-v3
  Job-ZDAPPP : .NET 8.0.25 (8.0.25, 8.0.2526.11203), X64 RyuJIT x86-64-v3

IterationCount=3  LaunchCount=1  RunStrategy=Throughput  
WarmupCount=1  

```
| Method              | Mean [μs]      | Error [μs]       | StdDev [μs]     | Median [μs]    | Gen0   | Allocated [KB] |
|-------------------- |---------------:|-----------------:|----------------:|---------------:|-------:|---------------:|
| ConnectionOpen      |       5.469 μs |         3.193 μs |       0.1750 μs |       5.514 μs | 0.2365 |        2.98 KB |
| CreateSchema        |  42,346.026 μs |   145,882.229 μs |   7,996.2973 μs |  40,501.622 μs |      - |        5.87 KB |
| InsertSingle        |  78,879.517 μs |    89,267.339 μs |   4,893.0441 μs |  80,447.683 μs |      - |        9.08 KB |
| InsertBatch100      | 524,284.467 μs | 1,914,766.419 μs | 104,954.8089 μs | 470,083.300 μs |      - |      126.59 KB |
| SelectByPk          |  84,969.353 μs |   175,954.363 μs |   9,644.6524 μs |  85,722.880 μs |      - |        9.07 KB |
| SelectJoin          | 202,371.300 μs |   618,056.985 μs |  33,877.7890 μs | 205,168.000 μs |      - |       13.32 KB |
| UpdateByPk          | 104,376.617 μs |    45,529.006 μs |   2,495.5984 μs | 105,393.050 μs |      - |       10.23 KB |
| DeleteByPk          | 134,094.733 μs | 1,139,985.667 μs |  62,486.4614 μs | 103,202.150 μs |      - |       10.86 KB |
| Upsert              | 121,063.947 μs |   875,646.338 μs |  47,997.1307 μs |  96,578.000 μs |      - |       11.93 KB |
| SequenceNextValue   |  25,653.248 μs |   101,956.037 μs |   5,588.5545 μs |  23,174.816 μs |      - |        7.83 KB |
| StringAggregate     |  85,997.583 μs |   110,007.596 μs |   6,029.8876 μs |  82,548.225 μs |      - |       12.29 KB |
| DateScalar          |     423.802 μs |       471.359 μs |      25.8368 μs |     431.581 μs |      - |        3.99 KB |
| TransactionCommit   |  81,717.225 μs |    85,174.138 μs |   4,668.6819 μs |  84,256.000 μs |      - |       10.15 KB |
| TransactionRollback | 106,867.452 μs |   516,946.445 μs |  28,335.5791 μs | 113,296.186 μs |      - |        9.64 KB |
