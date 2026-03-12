```

BenchmarkDotNet v0.15.8, Windows 11 (10.0.26200.7922/25H2/2025Update/HudsonValley2)
Intel Core Ultra 9 285H 2.90GHz, 1 CPU, 16 logical and 16 physical cores
.NET SDK 10.0.200
  [Host]     : .NET 8.0.25 (8.0.25, 8.0.2526.11203), X64 RyuJIT x86-64-v3
  DefaultJob : .NET 8.0.25 (8.0.25, 8.0.2526.11203), X64 RyuJIT x86-64-v3


```
| Method              | Mean             | Error            | StdDev           | Gen0   | Allocated |
|-------------------- |-----------------:|-----------------:|-----------------:|-------:|----------:|
| ConnectionOpen      |         928.3 ns |         18.10 ns |         25.96 ns | 0.0315 |     400 B |
| CreateSchema        |  35,912,098.4 ns |  1,323,991.93 ns |  3,820,019.71 ns |      - |    2512 B |
| InsertSingle        |  30,351,115.8 ns |  1,091,681.12 ns |  3,149,749.87 ns |      - |    2999 B |
| InsertBatch100      | 859,670,604.1 ns | 32,607,215.13 ns | 94,599,450.44 ns |      - |   48936 B |
| SelectByPk          |  35,481,657.9 ns |  1,281,724.13 ns |  3,779,192.78 ns |      - |    3041 B |
| SelectJoin          |  83,640,432.5 ns |  2,517,398.66 ns |  7,383,095.02 ns |      - |    4968 B |
| UpdateByPk          |  41,133,704.4 ns |  1,479,370.43 ns |  4,315,393.29 ns |      - |    3482 B |
| DeleteByPk          |  51,697,975.3 ns |  1,390,734.71 ns |  4,034,773.85 ns |      - |    3795 B |
| Upsert              |  44,417,410.4 ns |  1,532,885.40 ns |  4,519,747.53 ns |      - |    3845 B |
| SequenceNextValue   |  31,788,003.5 ns |  1,000,608.08 ns |  2,902,945.68 ns |      - |    2519 B |
| StringAggregate     |  45,188,235.2 ns |  1,635,371.04 ns |  4,770,454.42 ns |      - |    3868 B |
| DateScalar          |     645,208.7 ns |     22,105.03 ns |     64,481.40 ns |      - |    1480 B |
| TransactionCommit   |  31,439,858.4 ns |    960,218.46 ns |  2,831,226.01 ns |      - |    3648 B |
| TransactionRollback |  23,210,289.3 ns |    801,880.69 ns |  2,287,810.88 ns |      - |    3648 B |
