Language: English | [Português (Brasil)](DbConnection-Interception.pt-BR)

# DbConnection Interception

The core package includes an ADO.NET interception pipeline that wraps any `DbConnection` so you can compose diagnostics, logging, fault injection, and related behaviors around the same connection used by your tests.

## Key entry points

- `WithInterceptors(...)`
- `WithInterception(...)`
- `WithInterceptionFactory(...)`
- `WithRegisteredInterceptors(...)`
- `DbInterceptionPipeline.Wrap(...)`
- `DbMockConnectionFactory.Create*WithTablesIntercepted(...)`

## Built-in interceptors

- `RecordingDbConnectionInterceptor`
- `FaultInjectionDbConnectionInterceptor`
- `LoggingDbConnectionInterceptor`
- `TextWriterDbConnectionInterceptor`
- `ILoggerDbConnectionInterceptor`
- `DiagnosticListenerDbConnectionInterceptor`
- `ActivitySourceDbConnectionInterceptor`

## Adoption modes

### Direct wrapping

```csharp
using var intercepted = connection.WithInterceptors(
    new RecordingDbConnectionInterceptor(),
    new LoggingDbConnectionInterceptor(Console.WriteLine));
```

### Options-based composition

```csharp
using var intercepted = connection.WithInterception(options =>
{
    options.UseRecording();
    options.UseLogging(Console.WriteLine);
    options.UseFaultInjection(new FaultInjectionDbConnectionInterceptor
    {
        Latency = TimeSpan.FromMilliseconds(25)
    });
});
```

### Factory-based wrapping

```csharp
var factory = new Func<DbConnection>(() => new SqliteConnectionMock(new SqliteDbMock()))
    .WithInterceptionFactory(options => options.UseRecording());

using var interceptedConnection = factory.CreateOpenConnection();
```

### Dependency-injection path

For container-based setups, the interception story also includes helpers such as:

- `AddDbInterception(...)`
- `AddDbInterceptionRecording(...)`
- `AddDbInterceptionLogging(...)`
- `AddDbInterceptionLogger(...)`
- `AddDbInterceptionTextWriter(...)`
- `AddDbInterceptionConnectionFactory(...)`

Use `WithRegisteredInterceptors(serviceProvider)` when the interceptors are resolved from DI later in the same test or host flow.

## What it is good for

- Recording connection, command, and transaction events in tests
- Publishing normalized logs without changing test code structure
- Injecting deterministic latency or failures in resilience scenarios
- Reusing the same interception pipeline through factories or DI
- Keeping Dapper and other consumer libraries on top of a standard `DbConnection`

## Interception and Dapper

The wrappers stay on the normal `DbConnection` surface, so Dapper can keep using the intercepted connection directly.

## Related pages

- [ADO.NET and Dapper](ADO.NET-and-Dapper)
- [Diagnostics and Execution Plans](Diagnostics-and-Execution-Plans)
- [Recipes and Common Scenarios](Recipes-and-Common-Scenarios)
- [Extensions and Ecosystem](Extensions-and-Ecosystem)
- [MiniProfiler Integration](MiniProfiler-Integration)