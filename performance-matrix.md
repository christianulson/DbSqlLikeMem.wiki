# Performance matrix

> Gerado automaticamente a partir dos relatórios `*-report-github.md` do BenchmarkDotNet e do catálogo `benchmark-feature-map.json`.
> Percentual: valor positivo = app mais rápida; valor negativo = banco mais rápido.

## MySQL

| Feature | DbSqlLikeMem | Testcontainers | Diff | Percent | Result |
|---|---:|---:|---:|---:|:---:|
| ConnectionOpen | 3.298 μs | 375.5 μs | 372,202 us | 99,12% | :white_check_mark: |
| CreateSchema | 14.987 μs | 139,924.7 μs | 139.909,713 us | 99,99% | :white_check_mark: |
| InsertSingle | 47.677 μs | 89,469.8 μs | 89.422,123 us | 99,95% | :white_check_mark: |
| InsertBatch10 | pending | pending | - | - | - |
| InsertBatch100 | 1,282.445 μs | 1,136,082.6 μs | 1.134.800,155 us | 99,89% | :white_check_mark: |
| InsertBatch100Parallel | pending | pending | - | - | - |
| SelectByPk | 52.409 μs | 109,077.7 μs | 109.025,291 us | 99,95% | :white_check_mark: |
| SelectJoin | 116.143 μs | 228,365.4 μs | 228.249,257 us | 99,95% | :white_check_mark: |
| UpdateByPk | 55.886 μs | 125,625.0 μs | 125.569,114 us | 99,96% | :white_check_mark: |
| DeleteByPk | 103.263 μs | 102,578.9 μs | 102.475,637 us | 99,9% | :white_check_mark: |
| TransactionCommit | 49.739 μs | 106,335.1 μs | 106.285,361 us | 99,95% | :white_check_mark: |
| TransactionRollback | 51.842 μs | 102,843.1 μs | 102.791,258 us | 99,95% | :white_check_mark: |
| SavepointCreate | pending | pending | - | - | - |
| RollbackToSavepoint | pending | pending | - | - | - |
| ReleaseSavepoint | pending | pending | - | - | - |
| NestedSavepointFlow | pending | pending | - | - | - |
| Upsert | 127.399 μs | 100,757.1 μs | 100.629,701 us | 99,87% | :white_check_mark: |
| SequenceNextValue | N/A | N/A | - | - | - |
| BatchInsert10 | pending | pending | - | - | - |
| BatchInsert100 | pending | pending | - | - | - |
| BatchMixedReadWrite | pending | pending | - | - | - |
| BatchReaderMultiResult | pending | pending | - | - | - |
| BatchScalar | pending | pending | - | - | - |
| BatchNonQuery | pending | pending | - | - | - |
| BatchTransactionControl | pending | pending | - | - | - |
| ParseSimpleSelect | pending | N/A | - | - | - |
| ParseComplexJoin | pending | N/A | - | - | - |
| ParseInsertReturning | pending | N/A | - | - | - |
| ParseOnConflictDoUpdate | pending | N/A | - | - | - |
| ParseJsonExtract | pending | N/A | - | - | - |
| ParseStringAggregateWithinGroup | pending | N/A | - | - | - |
| ParseAutoDialectTopLimitFetch | pending | N/A | - | - | - |
| ParseMultiStatementBatch | pending | N/A | - | - | - |
| JsonScalarRead | pending | pending | - | - | - |
| JsonPathRead | pending | pending | - | - | - |
| JsonInsertCast | pending | pending | - | - | - |
| StringAggregate | 106.539 μs | 119,549.8 μs | 119.443,261 us | 99,91% | :white_check_mark: |
| StringAggregateOrdered | pending | pending | - | - | - |
| StringAggregateDistinct | pending | pending | - | - | - |
| StringAggregateCustomSeparator | pending | pending | - | - | - |
| StringAggregateLargeGroup | pending | pending | - | - | - |
| DateScalar | 14.766 μs | 795.3 μs | 780,534 us | 98,14% | :white_check_mark: |
| TemporalCurrentTimestamp | pending | pending | - | - | - |
| TemporalDateAdd | pending | pending | - | - | - |
| TemporalNowWhere | pending | pending | - | - | - |
| TemporalNowOrderBy | pending | pending | - | - | - |
| RowCountAfterInsert | pending | pending | - | - | - |
| RowCountAfterUpdate | pending | pending | - | - | - |
| RowCountAfterSelect | pending | pending | - | - | - |
| RowCountInBatch | pending | pending | - | - | - |
| CteSimple | N/A | N/A | - | - | - |
| WindowRowNumber | N/A | N/A | - | - | - |
| WindowLag | N/A | N/A | - | - | - |
| PivotCount | N/A | N/A | - | - | - |
| ReturningInsert | N/A | N/A | - | - | - |
| ReturningUpdate | N/A | N/A | - | - | - |
| MergeBasic | N/A | N/A | - | - | - |
| PartitionPruningSelect | N/A | N/A | - | - | - |
| ExecutionPlan | pending | N/A | - | - | - |

Source files:
- ./../../docs/Wiki/BenchmarkResults/results/results/DbSqlLikeMem.Benchmarks.Suites.MySql_DbSqlLikeMem_Benchmarks-report.html
- ./../../docs/Wiki/BenchmarkResults/results/results/DbSqlLikeMem.Benchmarks.Suites.MySql_Testcontainers_Benchmarks-report.html

## SQL Server

| Feature | DbSqlLikeMem | Testcontainers | Diff | Percent | Result |
|---|---:|---:|---:|---:|:---:|
| ConnectionOpen | 3.214 μs | 0.9056 μs | -2,308 us | -254,9% | :x: |
| CreateSchema | 13.857 μs | 23,311.5604 μs | 23.297,703 us | 99,94% | :white_check_mark: |
| InsertSingle | 45.123 μs | 19,215.6865 μs | 19.170,564 us | 99,77% | :white_check_mark: |
| InsertBatch10 | pending | pending | - | - | - |
| InsertBatch100 | 1,219.748 μs | 578,437.8333 μs | 577.218,085 us | 99,79% | :white_check_mark: |
| InsertBatch100Parallel | pending | pending | - | - | - |
| SelectByPk | 49.638 μs | 35,065.1690 μs | 35.015,531 us | 99,86% | :white_check_mark: |
| SelectJoin | 111.595 μs | 63,930.5185 μs | 63.818,924 us | 99,83% | :white_check_mark: |
| UpdateByPk | 196.555 μs | 37,913.8178 μs | 37.717,263 us | 99,48% | :white_check_mark: |
| DeleteByPk | 190.982 μs | 43,138.5636 μs | 42.947,582 us | 99,56% | :white_check_mark: |
| TransactionCommit | 50.344 μs | 30,844.5344 μs | 30.794,190 us | 99,84% | :white_check_mark: |
| TransactionRollback | 43.934 μs | 22,396.7635 μs | 22.352,830 us | 99,8% | :white_check_mark: |
| SavepointCreate | pending | pending | - | - | - |
| RollbackToSavepoint | pending | pending | - | - | - |
| ReleaseSavepoint | pending | pending | - | - | - |
| NestedSavepointFlow | pending | pending | - | - | - |
| Upsert | 171.833 μs | 43,956.5500 μs | 43.784,717 us | 99,61% | :white_check_mark: |
| SequenceNextValue | 22.310 μs | 29,660.2313 μs | 29.637,921 us | 99,92% | :white_check_mark: |
| BatchInsert10 | pending | pending | - | - | - |
| BatchInsert100 | pending | pending | - | - | - |
| BatchMixedReadWrite | pending | pending | - | - | - |
| BatchReaderMultiResult | pending | pending | - | - | - |
| BatchScalar | pending | pending | - | - | - |
| BatchNonQuery | pending | pending | - | - | - |
| BatchTransactionControl | pending | pending | - | - | - |
| ParseSimpleSelect | pending | N/A | - | - | - |
| ParseComplexJoin | pending | N/A | - | - | - |
| ParseInsertReturning | pending | N/A | - | - | - |
| ParseOnConflictDoUpdate | pending | N/A | - | - | - |
| ParseJsonExtract | pending | N/A | - | - | - |
| ParseStringAggregateWithinGroup | pending | N/A | - | - | - |
| ParseAutoDialectTopLimitFetch | pending | N/A | - | - | - |
| ParseMultiStatementBatch | pending | N/A | - | - | - |
| JsonScalarRead | pending | pending | - | - | - |
| JsonPathRead | pending | pending | - | - | - |
| JsonInsertCast | pending | pending | - | - | - |
| StringAggregate | 109.762 μs | 46,088.6182 μs | 45.978,856 us | 99,76% | :white_check_mark: |
| StringAggregateOrdered | pending | pending | - | - | - |
| StringAggregateDistinct | pending | pending | - | - | - |
| StringAggregateCustomSeparator | pending | pending | - | - | - |
| StringAggregateLargeGroup | pending | pending | - | - | - |
| DateScalar | 13.419 μs | 698.3044 μs | 684,885 us | 98,08% | :white_check_mark: |
| TemporalCurrentTimestamp | pending | pending | - | - | - |
| TemporalDateAdd | pending | pending | - | - | - |
| TemporalNowWhere | pending | pending | - | - | - |
| TemporalNowOrderBy | pending | pending | - | - | - |
| RowCountAfterInsert | pending | pending | - | - | - |
| RowCountAfterUpdate | pending | pending | - | - | - |
| RowCountAfterSelect | pending | pending | - | - | - |
| RowCountInBatch | pending | pending | - | - | - |
| CteSimple | pending | pending | - | - | - |
| WindowRowNumber | pending | pending | - | - | - |
| WindowLag | pending | pending | - | - | - |
| PivotCount | pending | pending | - | - | - |
| ReturningInsert | pending | pending | - | - | - |
| ReturningUpdate | pending | pending | - | - | - |
| MergeBasic | pending | pending | - | - | - |
| PartitionPruningSelect | pending | N/A | - | - | - |
| ExecutionPlan | pending | N/A | - | - | - |

Source files:
- ./../../docs/Wiki/BenchmarkResults/results/results/DbSqlLikeMem.Benchmarks.Suites.SqlServer_DbSqlLikeMem_Benchmarks-report.html
- ./../../docs/Wiki/BenchmarkResults/results/results/DbSqlLikeMem.Benchmarks.Suites.SqlServer_Testcontainers_Benchmarks-report.html

## SQL Azure

| Feature | DbSqlLikeMem | External | Diff | Percent | Result |
|---|---:|---:|---:|---:|:---:|
| ConnectionOpen | 3.758 μs | N/A | - | - | - |
| CreateSchema | 14.718 μs | N/A | - | - | - |
| InsertSingle | 45.611 μs | N/A | - | - | - |
| InsertBatch10 | pending | N/A | - | - | - |
| InsertBatch100 | 1,153.734 μs | N/A | - | - | - |
| InsertBatch100Parallel | pending | N/A | - | - | - |
| SelectByPk | 48.604 μs | N/A | - | - | - |
| SelectJoin | 112.908 μs | N/A | - | - | - |
| UpdateByPk | 208.635 μs | N/A | - | - | - |
| DeleteByPk | 184.447 μs | N/A | - | - | - |
| TransactionCommit | 49.220 μs | N/A | - | - | - |
| TransactionRollback | 44.875 μs | N/A | - | - | - |
| SavepointCreate | pending | N/A | - | - | - |
| RollbackToSavepoint | pending | N/A | - | - | - |
| ReleaseSavepoint | pending | N/A | - | - | - |
| NestedSavepointFlow | pending | N/A | - | - | - |
| Upsert | 189.322 μs | N/A | - | - | - |
| SequenceNextValue | 24.681 μs | N/A | - | - | - |
| BatchInsert10 | pending | N/A | - | - | - |
| BatchInsert100 | pending | N/A | - | - | - |
| BatchMixedReadWrite | pending | N/A | - | - | - |
| BatchReaderMultiResult | pending | N/A | - | - | - |
| BatchScalar | pending | N/A | - | - | - |
| BatchNonQuery | pending | N/A | - | - | - |
| BatchTransactionControl | pending | N/A | - | - | - |
| ParseSimpleSelect | pending | N/A | - | - | - |
| ParseComplexJoin | pending | N/A | - | - | - |
| ParseInsertReturning | pending | N/A | - | - | - |
| ParseOnConflictDoUpdate | pending | N/A | - | - | - |
| ParseJsonExtract | pending | N/A | - | - | - |
| ParseStringAggregateWithinGroup | pending | N/A | - | - | - |
| ParseAutoDialectTopLimitFetch | pending | N/A | - | - | - |
| ParseMultiStatementBatch | pending | N/A | - | - | - |
| JsonScalarRead | pending | N/A | - | - | - |
| JsonPathRead | pending | N/A | - | - | - |
| JsonInsertCast | pending | N/A | - | - | - |
| StringAggregate | 98.214 μs | N/A | - | - | - |
| StringAggregateOrdered | pending | N/A | - | - | - |
| StringAggregateDistinct | pending | N/A | - | - | - |
| StringAggregateCustomSeparator | pending | N/A | - | - | - |
| StringAggregateLargeGroup | pending | N/A | - | - | - |
| DateScalar | 13.319 μs | N/A | - | - | - |
| TemporalCurrentTimestamp | pending | N/A | - | - | - |
| TemporalDateAdd | pending | N/A | - | - | - |
| TemporalNowWhere | pending | N/A | - | - | - |
| TemporalNowOrderBy | pending | N/A | - | - | - |
| RowCountAfterInsert | pending | N/A | - | - | - |
| RowCountAfterUpdate | pending | N/A | - | - | - |
| RowCountAfterSelect | pending | N/A | - | - | - |
| RowCountInBatch | pending | N/A | - | - | - |
| CteSimple | pending | N/A | - | - | - |
| WindowRowNumber | pending | N/A | - | - | - |
| WindowLag | pending | N/A | - | - | - |
| PivotCount | pending | N/A | - | - | - |
| ReturningInsert | pending | N/A | - | - | - |
| ReturningUpdate | pending | N/A | - | - | - |
| MergeBasic | pending | N/A | - | - | - |
| PartitionPruningSelect | pending | N/A | - | - | - |
| ExecutionPlan | pending | N/A | - | - | - |

Source files:
- ./../../docs/Wiki/BenchmarkResults/results/results/DbSqlLikeMem.Benchmarks.Suites.SqlAzure_DbSqlLikeMem_Benchmarks-report.html

## Oracle

| Feature | DbSqlLikeMem | Testcontainers | Diff | Percent | Result |
|---|---:|---:|---:|---:|:---:|
| ConnectionOpen | 2.758 μs | 5.469 μs | 2,711 us | 49,57% | :white_check_mark: |
| CreateSchema | 13.540 μs | 42,346.026 μs | 42.332,486 us | 99,97% | :white_check_mark: |
| InsertSingle | 46.927 μs | 78,879.517 μs | 78.832,590 us | 99,94% | :white_check_mark: |
| InsertBatch10 | pending | pending | - | - | - |
| InsertBatch100 | 1,171.060 μs | 524,284.467 μs | 523.113,407 us | 99,78% | :white_check_mark: |
| InsertBatch100Parallel | pending | pending | - | - | - |
| SelectByPk | 48.735 μs | 84,969.353 μs | 84.920,618 us | 99,94% | :white_check_mark: |
| SelectJoin | 108.792 μs | 202,371.300 μs | 202.262,508 us | 99,95% | :white_check_mark: |
| UpdateByPk | 50.875 μs | 104,376.617 μs | 104.325,742 us | 99,95% | :white_check_mark: |
| DeleteByPk | 97.396 μs | 134,094.733 μs | 133.997,337 us | 99,93% | :white_check_mark: |
| TransactionCommit | 45.077 μs | 81,717.225 μs | 81.672,148 us | 99,94% | :white_check_mark: |
| TransactionRollback | 46.220 μs | 106,867.452 μs | 106.821,232 us | 99,96% | :white_check_mark: |
| SavepointCreate | pending | pending | - | - | - |
| RollbackToSavepoint | pending | pending | - | - | - |
| ReleaseSavepoint | pending | pending | - | - | - |
| NestedSavepointFlow | pending | pending | - | - | - |
| Upsert | 419.289 μs | 121,063.947 μs | 120.644,658 us | 99,65% | :white_check_mark: |
| SequenceNextValue | 15.363 μs | 25,653.248 μs | 25.637,885 us | 99,94% | :white_check_mark: |
| BatchInsert10 | pending | pending | - | - | - |
| BatchInsert100 | pending | pending | - | - | - |
| BatchMixedReadWrite | pending | pending | - | - | - |
| BatchReaderMultiResult | pending | pending | - | - | - |
| BatchScalar | pending | pending | - | - | - |
| BatchNonQuery | pending | pending | - | - | - |
| BatchTransactionControl | pending | pending | - | - | - |
| ParseSimpleSelect | pending | N/A | - | - | - |
| ParseComplexJoin | pending | N/A | - | - | - |
| ParseInsertReturning | pending | N/A | - | - | - |
| ParseOnConflictDoUpdate | pending | N/A | - | - | - |
| ParseJsonExtract | pending | N/A | - | - | - |
| ParseStringAggregateWithinGroup | pending | N/A | - | - | - |
| ParseAutoDialectTopLimitFetch | pending | N/A | - | - | - |
| ParseMultiStatementBatch | pending | N/A | - | - | - |
| JsonScalarRead | pending | pending | - | - | - |
| JsonPathRead | pending | pending | - | - | - |
| JsonInsertCast | pending | pending | - | - | - |
| StringAggregate | 102.955 μs | 85,997.583 μs | 85.894,628 us | 99,88% | :white_check_mark: |
| StringAggregateOrdered | pending | pending | - | - | - |
| StringAggregateDistinct | pending | pending | - | - | - |
| StringAggregateCustomSeparator | pending | pending | - | - | - |
| StringAggregateLargeGroup | pending | pending | - | - | - |
| DateScalar | 12.317 μs | 423.802 μs | 411,485 us | 97,09% | :white_check_mark: |
| TemporalCurrentTimestamp | pending | pending | - | - | - |
| TemporalDateAdd | pending | pending | - | - | - |
| TemporalNowWhere | pending | pending | - | - | - |
| TemporalNowOrderBy | pending | pending | - | - | - |
| RowCountAfterInsert | pending | pending | - | - | - |
| RowCountAfterUpdate | pending | pending | - | - | - |
| RowCountAfterSelect | pending | pending | - | - | - |
| RowCountInBatch | pending | pending | - | - | - |
| CteSimple | pending | pending | - | - | - |
| WindowRowNumber | pending | pending | - | - | - |
| WindowLag | pending | pending | - | - | - |
| PivotCount | N/A | N/A | - | - | - |
| ReturningInsert | pending | pending | - | - | - |
| ReturningUpdate | pending | pending | - | - | - |
| MergeBasic | N/A | N/A | - | - | - |
| PartitionPruningSelect | pending | N/A | - | - | - |
| ExecutionPlan | pending | N/A | - | - | - |

Source files:
- ./../../docs/Wiki/BenchmarkResults/results/results/DbSqlLikeMem.Benchmarks.Suites.Oracle_DbSqlLikeMem_Benchmarks-report.html
- ./../../docs/Wiki/BenchmarkResults/results/results/DbSqlLikeMem.Benchmarks.Suites.Oracle_Testcontainers_Benchmarks-report.html

## PostgreSQL / Npgsql

| Feature | DbSqlLikeMem | Testcontainers | Diff | Percent | Result |
|---|---:|---:|---:|---:|:---:|
| ConnectionOpen | 3.335 μs | 0.2077 μs | -3,127 us | -1505,68% | :x: |
| CreateSchema | 15.702 μs | 2,810.4868 μs | 2.794,785 us | 99,44% | :white_check_mark: |
| InsertSingle | 41.706 μs | 2,964.7857 μs | 2.923,080 us | 98,59% | :white_check_mark: |
| InsertBatch10 | pending | pending | - | - | - |
| InsertBatch100 | 1,112.228 μs | 42,904.8697 μs | 41.792,642 us | 97,41% | :white_check_mark: |
| InsertBatch100Parallel | pending | pending | - | - | - |
| SelectByPk | 51.531 μs | 2,647.7814 μs | 2.596,250 us | 98,05% | :white_check_mark: |
| SelectJoin | 109.313 μs | 5,303.2370 μs | 5.193,924 us | 97,94% | :white_check_mark: |
| UpdateByPk | 51.885 μs | 3,325.4391 μs | 3.273,554 us | 98,44% | :white_check_mark: |
| DeleteByPk | 90.756 μs | 3,786.0099 μs | 3.695,254 us | 97,6% | :white_check_mark: |
| TransactionCommit | 49.227 μs | 2,635.4426 μs | 2.586,216 us | 98,13% | :white_check_mark: |
| TransactionRollback | 47.478 μs | 2,674.4565 μs | 2.626,978 us | 98,22% | :white_check_mark: |
| SavepointCreate | pending | pending | - | - | - |
| RollbackToSavepoint | pending | pending | - | - | - |
| ReleaseSavepoint | pending | pending | - | - | - |
| NestedSavepointFlow | pending | pending | - | - | - |
| Upsert | 51.016 μs | 3,788.0298 μs | 3.737,014 us | 98,65% | :white_check_mark: |
| SequenceNextValue | 15.680 μs | 1,903.1569 μs | 1.887,477 us | 99,18% | :white_check_mark: |
| BatchInsert10 | pending | pending | - | - | - |
| BatchInsert100 | pending | pending | - | - | - |
| BatchMixedReadWrite | pending | pending | - | - | - |
| BatchReaderMultiResult | pending | pending | - | - | - |
| BatchScalar | pending | pending | - | - | - |
| BatchNonQuery | pending | pending | - | - | - |
| BatchTransactionControl | pending | pending | - | - | - |
| ParseSimpleSelect | pending | N/A | - | - | - |
| ParseComplexJoin | pending | N/A | - | - | - |
| ParseInsertReturning | pending | N/A | - | - | - |
| ParseOnConflictDoUpdate | pending | N/A | - | - | - |
| ParseJsonExtract | pending | N/A | - | - | - |
| ParseStringAggregateWithinGroup | pending | N/A | - | - | - |
| ParseAutoDialectTopLimitFetch | pending | N/A | - | - | - |
| ParseMultiStatementBatch | pending | N/A | - | - | - |
| JsonScalarRead | pending | pending | - | - | - |
| JsonPathRead | pending | pending | - | - | - |
| JsonInsertCast | pending | pending | - | - | - |
| StringAggregate | 111.163 μs | 3,913.1721 μs | 3.802,009 us | 97,16% | :white_check_mark: |
| StringAggregateOrdered | pending | pending | - | - | - |
| StringAggregateDistinct | pending | pending | - | - | - |
| StringAggregateCustomSeparator | pending | pending | - | - | - |
| StringAggregateLargeGroup | pending | pending | - | - | - |
| DateScalar | 12.830 μs | 340.9437 μs | 328,114 us | 96,24% | :white_check_mark: |
| TemporalCurrentTimestamp | pending | pending | - | - | - |
| TemporalDateAdd | pending | pending | - | - | - |
| TemporalNowWhere | pending | pending | - | - | - |
| TemporalNowOrderBy | pending | pending | - | - | - |
| RowCountAfterInsert | pending | pending | - | - | - |
| RowCountAfterUpdate | pending | pending | - | - | - |
| RowCountAfterSelect | pending | pending | - | - | - |
| RowCountInBatch | pending | pending | - | - | - |
| CteSimple | pending | pending | - | - | - |
| WindowRowNumber | pending | pending | - | - | - |
| WindowLag | pending | pending | - | - | - |
| PivotCount | N/A | N/A | - | - | - |
| ReturningInsert | pending | pending | - | - | - |
| ReturningUpdate | pending | pending | - | - | - |
| MergeBasic | pending | pending | - | - | - |
| PartitionPruningSelect | pending | N/A | - | - | - |
| ExecutionPlan | pending | N/A | - | - | - |

Source files:
- ./../../docs/Wiki/BenchmarkResults/results/results/DbSqlLikeMem.Benchmarks.Suites.Npgsql_DbSqlLikeMem_Benchmarks-report.html
- ./../../docs/Wiki/BenchmarkResults/results/results/DbSqlLikeMem.Benchmarks.Suites.Npgsql_Testcontainers_Benchmarks-report.html

## SQLite

| Feature | DbSqlLikeMem | Native | Diff | Percent | Result |
|---|---:|---:|---:|---:|:---:|
| ConnectionOpen | 3.823 μs | 8.418 μs | 4,595 us | 54,59% | :white_check_mark: |
| CreateSchema | 13.959 μs | 50.723 μs | 36,764 us | 72,48% | :white_check_mark: |
| InsertSingle | 48.810 μs | 41.472 μs | -7,338 us | -17,69% | :x: |
| InsertBatch10 | pending | pending | - | - | - |
| InsertBatch100 | 1,172.132 μs | 238.829 μs | -933,303 us | -390,78% | :x: |
| InsertBatch100Parallel | pending | pending | - | - | - |
| SelectByPk | 49.942 μs | 39.125 μs | -10,817 us | -27,65% | :x: |
| SelectJoin | 109.833 μs | 63.582 μs | -46,251 us | -72,74% | :x: |
| UpdateByPk | 54.356 μs | 39.891 μs | -14,465 us | -36,26% | :x: |
| DeleteByPk | 100.434 μs | 41.531 μs | -58,903 us | -141,83% | :x: |
| TransactionCommit | 48.778 μs | 47.472 μs | -1,306 us | -2,75% | :x: |
| TransactionRollback | 43.513 μs | 42.525 μs | -0,988 us | -2,32% | :x: |
| SavepointCreate | pending | pending | - | - | - |
| RollbackToSavepoint | pending | pending | - | - | - |
| ReleaseSavepoint | pending | pending | - | - | - |
| NestedSavepointFlow | pending | pending | - | - | - |
| Upsert | 55.507 μs | 41.483 μs | -14,024 us | -33,81% | :x: |
| SequenceNextValue | N/A | N/A | - | - | - |
| BatchInsert10 | pending | pending | - | - | - |
| BatchInsert100 | pending | pending | - | - | - |
| BatchMixedReadWrite | pending | pending | - | - | - |
| BatchReaderMultiResult | pending | pending | - | - | - |
| BatchScalar | pending | pending | - | - | - |
| BatchNonQuery | pending | pending | - | - | - |
| BatchTransactionControl | pending | pending | - | - | - |
| ParseSimpleSelect | pending | N/A | - | - | - |
| ParseComplexJoin | pending | N/A | - | - | - |
| ParseInsertReturning | pending | N/A | - | - | - |
| ParseOnConflictDoUpdate | pending | N/A | - | - | - |
| ParseJsonExtract | pending | N/A | - | - | - |
| ParseStringAggregateWithinGroup | pending | N/A | - | - | - |
| ParseAutoDialectTopLimitFetch | pending | N/A | - | - | - |
| ParseMultiStatementBatch | pending | N/A | - | - | - |
| JsonScalarRead | pending | pending | - | - | - |
| JsonPathRead | pending | pending | - | - | - |
| JsonInsertCast | pending | pending | - | - | - |
| StringAggregate | 103.193 μs | 47.984 μs | -55,209 us | -115,06% | :x: |
| StringAggregateOrdered | pending | pending | - | - | - |
| StringAggregateDistinct | pending | pending | - | - | - |
| StringAggregateCustomSeparator | pending | pending | - | - | - |
| StringAggregateLargeGroup | pending | pending | - | - | - |
| DateScalar | 12.519 μs | 11.992 μs | -0,527 us | -4,39% | :x: |
| TemporalCurrentTimestamp | pending | pending | - | - | - |
| TemporalDateAdd | pending | pending | - | - | - |
| TemporalNowWhere | pending | pending | - | - | - |
| TemporalNowOrderBy | pending | pending | - | - | - |
| RowCountAfterInsert | pending | pending | - | - | - |
| RowCountAfterUpdate | pending | pending | - | - | - |
| RowCountAfterSelect | pending | pending | - | - | - |
| RowCountInBatch | pending | pending | - | - | - |
| CteSimple | pending | pending | - | - | - |
| WindowRowNumber | pending | pending | - | - | - |
| WindowLag | pending | pending | - | - | - |
| PivotCount | N/A | N/A | - | - | - |
| ReturningInsert | pending | pending | - | - | - |
| ReturningUpdate | pending | pending | - | - | - |
| MergeBasic | N/A | N/A | - | - | - |
| PartitionPruningSelect | pending | N/A | - | - | - |
| ExecutionPlan | pending | N/A | - | - | - |

Source files:
- ./../../docs/Wiki/BenchmarkResults/results/results/DbSqlLikeMem.Benchmarks.Suites.Sqlite_DbSqlLikeMem_Benchmarks-report.html
- ./../../docs/Wiki/BenchmarkResults/results/results/DbSqlLikeMem.Benchmarks.Suites.Sqlite_Native_Benchmarks-report.html

## DB2

| Feature | DbSqlLikeMem | Testcontainers | Diff | Percent | Result |
|---|---:|---:|---:|---:|:---:|
| ConnectionOpen | 3.040 μs | 1,166,609.9 μs | 1.166.606,860 us | 100% | :white_check_mark: |
| CreateSchema | 15.980 μs | 2,149,100.6 μs | 2.149.084,620 us | 100% | :white_check_mark: |
| InsertSingle | 51.250 μs | 1,260,145.1 μs | 1.260.093,850 us | 100% | :white_check_mark: |
| InsertBatch10 | pending | pending | - | - | - |
| InsertBatch100 | 1,260.977 μs | 2,156,271.5 μs | 2.155.010,523 us | 99,94% | :white_check_mark: |
| InsertBatch100Parallel | pending | pending | - | - | - |
| SelectByPk | 65.538 μs | 2,161,887.0 μs | 2.161.821,462 us | 100% | :white_check_mark: |
| SelectJoin | 220.182 μs | 2,152,251.4 μs | 2.152.031,218 us | 99,99% | :white_check_mark: |
| UpdateByPk | 110.977 μs | 2,154,715.1 μs | 2.154.604,123 us | 99,99% | :white_check_mark: |
| DeleteByPk | 100.313 μs | 1,861,970.4 μs | 1.861.870,087 us | 99,99% | :white_check_mark: |
| TransactionCommit | 48.538 μs | 1,555,947.2 μs | 1.555.898,662 us | 100% | :white_check_mark: |
| TransactionRollback | 50.366 μs | 2,154,104.8 μs | 2.154.054,434 us | 100% | :white_check_mark: |
| SavepointCreate | pending | pending | - | - | - |
| RollbackToSavepoint | pending | pending | - | - | - |
| ReleaseSavepoint | pending | pending | - | - | - |
| NestedSavepointFlow | pending | pending | - | - | - |
| Upsert | NA | 1,267,790.1 μs | - | - | - |
| SequenceNextValue | 7.086 μs | 1,163,484.1 μs | 1.163.477,014 us | 100% | :white_check_mark: |
| BatchInsert10 | pending | pending | - | - | - |
| BatchInsert100 | pending | pending | - | - | - |
| BatchMixedReadWrite | pending | pending | - | - | - |
| BatchReaderMultiResult | pending | pending | - | - | - |
| BatchScalar | pending | pending | - | - | - |
| BatchNonQuery | pending | pending | - | - | - |
| BatchTransactionControl | pending | pending | - | - | - |
| ParseSimpleSelect | pending | N/A | - | - | - |
| ParseComplexJoin | pending | N/A | - | - | - |
| ParseInsertReturning | pending | N/A | - | - | - |
| ParseOnConflictDoUpdate | pending | N/A | - | - | - |
| ParseJsonExtract | pending | N/A | - | - | - |
| ParseStringAggregateWithinGroup | pending | N/A | - | - | - |
| ParseAutoDialectTopLimitFetch | pending | N/A | - | - | - |
| ParseMultiStatementBatch | pending | N/A | - | - | - |
| JsonScalarRead | pending | pending | - | - | - |
| JsonPathRead | pending | pending | - | - | - |
| JsonInsertCast | pending | pending | - | - | - |
| StringAggregate | 111.764 μs | 1,562,118.8 μs | 1.562.007,036 us | 99,99% | :white_check_mark: |
| StringAggregateOrdered | pending | pending | - | - | - |
| StringAggregateDistinct | pending | pending | - | - | - |
| StringAggregateCustomSeparator | pending | pending | - | - | - |
| StringAggregateLargeGroup | pending | pending | - | - | - |
| DateScalar | NA | 1,145,462.7 μs | - | - | - |
| TemporalCurrentTimestamp | pending | pending | - | - | - |
| TemporalDateAdd | pending | pending | - | - | - |
| TemporalNowWhere | pending | pending | - | - | - |
| TemporalNowOrderBy | pending | pending | - | - | - |
| RowCountAfterInsert | pending | pending | - | - | - |
| RowCountAfterUpdate | pending | pending | - | - | - |
| RowCountAfterSelect | pending | pending | - | - | - |
| RowCountInBatch | pending | pending | - | - | - |
| CteSimple | pending | pending | - | - | - |
| WindowRowNumber | pending | pending | - | - | - |
| WindowLag | pending | pending | - | - | - |
| PivotCount | N/A | N/A | - | - | - |
| ReturningInsert | pending | pending | - | - | - |
| ReturningUpdate | pending | pending | - | - | - |
| MergeBasic | pending | pending | - | - | - |
| PartitionPruningSelect | pending | N/A | - | - | - |
| ExecutionPlan | pending | N/A | - | - | - |

Source files:
- ./../../docs/Wiki/BenchmarkResults/results/results/DbSqlLikeMem.Benchmarks.Suites.Db2_DbSqlLikeMem_Benchmarks-report.html
- ./../../docs/Wiki/BenchmarkResults/results/results/DbSqlLikeMem.Benchmarks.Suites.Db2_Testcontainers_Benchmarks-report.html

