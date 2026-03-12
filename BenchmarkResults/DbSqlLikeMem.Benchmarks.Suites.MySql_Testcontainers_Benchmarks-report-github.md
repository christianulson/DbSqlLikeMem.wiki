```

BenchmarkDotNet v0.15.8, Windows 11 (10.0.26200.7922/25H2/2025Update/HudsonValley2)
Intel Core Ultra 9 285H 2.90GHz, 1 CPU, 16 logical and 16 physical cores
.NET SDK 10.0.200
  [Host]     : .NET 8.0.25 (8.0.25, 8.0.2526.11203), X64 RyuJIT x86-64-v3
  DefaultJob : .NET 8.0.25 (8.0.25, 8.0.2526.11203), X64 RyuJIT x86-64-v3


```
| Method              | Mean           | Error        | StdDev      | Median         | Allocated |
|-------------------- |---------------:|-------------:|------------:|---------------:|----------:|
| ConnectionOpen      |       709.9 μs |     47.65 μs |    129.6 μs |       676.1 μs |     864 B |
| CreateSchema        |   273,522.0 μs | 22,568.13 μs | 65,832.3 μs |   260,329.9 μs |   19680 B |
| InsertSingle        |   123,435.7 μs |  7,232.14 μs | 20,981.7 μs |   116,549.6 μs |   13414 B |
| InsertBatch100      | 1,371,496.3 μs | 30,917.59 μs | 88,708.4 μs | 1,359,468.3 μs |  115456 B |
| SelectByPk          |   120,626.2 μs |  9,053.05 μs | 26,408.2 μs |   120,380.0 μs |   13446 B |
| SelectJoin          |   257,932.4 μs |  5,103.58 μs | 12,897.4 μs |   258,059.1 μs |   31088 B |
| UpdateByPk          |   132,350.0 μs |  2,642.97 μs |  5,632.4 μs |   131,988.6 μs |   14078 B |
| DeleteByPk          |   144,336.2 μs |  3,561.38 μs |  9,986.5 μs |   143,955.7 μs |   17074 B |
| Upsert              |   131,425.6 μs |  3,799.95 μs | 10,655.5 μs |   131,784.1 μs |   16658 B |
| StringAggregate     |   148,998.9 μs |  6,904.81 μs | 19,922.0 μs |   141,928.4 μs |   17250 B |
| DateScalar          |     1,530.3 μs |    122.85 μs |    342.5 μs |     1,443.0 μs |    1696 B |
| TransactionCommit   |   135,471.0 μs |  8,752.45 μs | 25,392.4 μs |   128,045.9 μs |   13846 B |
| TransactionRollback |   116,590.0 μs |  3,960.16 μs | 11,234.3 μs |   114,822.4 μs |   13822 B |
