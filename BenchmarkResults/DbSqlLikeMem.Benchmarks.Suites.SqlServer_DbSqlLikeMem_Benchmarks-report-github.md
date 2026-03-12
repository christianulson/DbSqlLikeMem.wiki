```

BenchmarkDotNet v0.15.8, Windows 11 (10.0.26200.7922/25H2/2025Update/HudsonValley2)
Intel Core Ultra 9 285H 2.90GHz, 1 CPU, 16 logical and 16 physical cores
.NET SDK 10.0.200
  [Host]     : .NET 8.0.25 (8.0.25, 8.0.2526.11203), X64 RyuJIT x86-64-v3
  DefaultJob : .NET 8.0.25 (8.0.25, 8.0.2526.11203), X64 RyuJIT x86-64-v3


```
| Method              | Mean         | Error      | StdDev     | Gen0     | Gen1     | Allocated  |
|-------------------- |-------------:|-----------:|-----------:|---------:|---------:|-----------:|
| ConnectionOpen      |     3.246 μs |  0.0642 μs |  0.1237 μs |   1.5030 |   0.0687 |    18.5 KB |
| CreateSchema        |    15.721 μs |  0.3122 μs |  0.6517 μs |   3.0060 |   0.1678 |   36.85 KB |
| InsertSingle        |    35.344 μs |  0.7009 μs |  1.4158 μs |   5.6152 |   2.6855 |   71.64 KB |
| InsertBatch100      | 1,164.474 μs | 22.9692 μs | 33.6679 μs | 179.6875 | 177.7344 | 2220.74 KB |
| SelectByPk          |    34.409 μs |  0.6794 μs |  1.2927 μs |   5.6152 |   2.6855 |   71.63 KB |
| SelectJoin          |    88.058 μs |  1.7434 μs |  3.4817 μs |  12.6953 |   6.3477 |  157.58 KB |
| UpdateByPk          |   108.385 μs |  2.1631 μs |  3.6141 μs |  13.6719 |   4.3945 |   172.2 KB |
| DeleteByPk          |   115.856 μs |  2.3005 μs |  4.2067 μs |  14.6484 |   6.8359 |   187.3 KB |
| Upsert              |   150.661 μs |  2.9577 μs |  5.9746 μs |  17.5781 |   0.9766 |  221.96 KB |
| SequenceNextValue   |    18.834 μs |  0.3746 μs |  0.6259 μs |   3.9368 |   0.2441 |   48.42 KB |
| StringAggregate     |    60.469 μs |  1.2072 μs |  2.2074 μs |   9.2773 |   8.7891 |  117.35 KB |
| DateScalar          |    12.808 μs |  0.2549 μs |  0.6761 μs |   3.1738 |   0.1831 |   39.36 KB |
| TransactionCommit   |    36.162 μs |  0.7166 μs |  1.8240 μs |   5.8594 |   2.4414 |   73.67 KB |
| TransactionRollback |    34.660 μs |  0.6865 μs |  1.7224 μs |   5.6152 |   2.6855 |   71.32 KB |
