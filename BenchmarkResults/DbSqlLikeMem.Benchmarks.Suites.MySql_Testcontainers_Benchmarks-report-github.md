```

BenchmarkDotNet v0.15.8, Windows 11 (10.0.26200.7922/25H2/2025Update/HudsonValley2)
Intel Core Ultra 9 285H 2.90GHz, 1 CPU, 16 logical and 16 physical cores
.NET SDK 10.0.200
  [Host]     : .NET 8.0.25 (8.0.25, 8.0.2526.11203), X64 RyuJIT x86-64-v3
  DefaultJob : .NET 8.0.25 (8.0.25, 8.0.2526.11203), X64 RyuJIT x86-64-v3


```
| Method              | Mean           | Error        | StdDev        | Median         | Allocated |
|-------------------- |---------------:|-------------:|--------------:|---------------:|----------:|
| ConnectionOpen      |       452.5 μs |     21.70 μs |      64.00 μs |       448.7 μs |     864 B |
| CreateSchema        |   211,794.0 μs |  5,023.32 μs |  14,412.86 μs |   211,551.6 μs |    3088 B |
| InsertSingle        |   114,122.2 μs |  4,395.47 μs |  12,611.42 μs |   112,294.7 μs |    3392 B |
| InsertBatch100      | 1,148,892.7 μs | 79,135.07 μs | 228,322.79 μs | 1,199,855.6 μs |   65144 B |
| SelectByPk          |    86,138.3 μs |  7,147.38 μs |  21,074.20 μs |    92,331.1 μs |    3400 B |
| SelectJoin          |   212,514.4 μs | 12,039.02 μs |  35,497.32 μs |   217,053.0 μs |    5952 B |
| UpdateByPk          |   121,569.1 μs |  4,079.47 μs |  11,964.38 μs |   121,504.9 μs |    4048 B |
| DeleteByPk          |   126,712.0 μs |  4,229.14 μs |  12,202.04 μs |   127,593.6 μs |    4496 B |
| Upsert              |   132,908.4 μs |  3,132.19 μs |   9,136.74 μs |   132,315.8 μs |    4080 B |
| StringAggregate     |   130,698.5 μs |  5,472.08 μs |  15,875.49 μs |   132,339.5 μs |    4632 B |
| DateScalar          |       927.6 μs |     41.88 μs |     123.48 μs |       924.0 μs |    1600 B |
| TransactionCommit   |   102,848.3 μs |  4,040.84 μs |  11,914.52 μs |   103,076.3 μs |    3752 B |
| TransactionRollback |   110,127.5 μs |  3,490.15 μs |  10,180.94 μs |   110,472.8 μs |    3792 B |
