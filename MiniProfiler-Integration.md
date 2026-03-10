Language: English | [Português (Brasil)](MiniProfiler-Integration.pt-BR)

# MiniProfiler Integration

The current packaged MiniProfiler adoption path is centered on `DbSqlLikeMem.MySql.MiniProfiler`, which lets MySQL-oriented test flows compose profiling with the same mock connection approach used in the core library.

## When to use it

- Your test setup already uses MiniProfiler
- You want profiling around a MySQL mock connection
- You also want to compose [DbConnection Interception](DbConnection-Interception) for recording, logging, or fault injection

## Example

```csharp
var profiled = new ProfiledDbConnection(
    new MySqlConnectionMock(new MySqlDbMock()),
    MiniProfiler.Current);

using var intercepted = profiled.WithInterception(options =>
{
    options.UseRecording();
    options.UseLogging(Console.WriteLine);
});
```

## Related pages

- [DbConnection Interception](DbConnection-Interception)
- [Extensions and Ecosystem](Extensions-and-Ecosystem)
- [MySQL](Provider-MySQL)