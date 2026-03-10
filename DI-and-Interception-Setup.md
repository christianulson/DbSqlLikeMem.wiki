Language: English | [Português (Brasil)](DI-and-Interception-Setup.pt-BR)

# DI and Interception Setup

This page shows the most useful ways to add the DbSqlLikeMem interception pipeline to local tests, shared factories, and dependency-injection based setups.

## Choose the simplest setup that fits

- Use direct wrapping for a single test or a small fixture.
- Use `WithInterception(...)` when you want built-in interceptors configured from `DbInterceptionOptions`.
- Use `WithInterceptionFactory(...)` when your application already creates connections through delegates or factories.
- Use `WithRegisteredInterceptors(...)` and `AddDbInterception*` helpers when the host already uses `IServiceCollection`.

## Direct wrapping with explicit interceptors

```csharp
var recorder = new RecordingDbConnectionInterceptor();

using var connection = new SqliteConnectionMock(new SqliteDbMock())
    .WithInterceptors(
        recorder,
        new LoggingDbConnectionInterceptor(Console.WriteLine));

connection.Open();
```

Use this path when the test owns everything locally and you want the fewest moving pieces.

## Options-based wrapping with built-in helpers

```csharp
using var connection = new SqliteConnectionMock(new SqliteDbMock())
    .WithInterception(options =>
    {
        options.UseRecording();
        options.UseLogging(Console.WriteLine);
        options.UseFaultInjection(new FaultInjectionDbConnectionInterceptor
        {
            Latency = TimeSpan.FromMilliseconds(25)
        });
    });
```

Use this path when you want a clean, readable setup around `DbInterceptionOptions` instead of manually instantiating every interceptor in the call site.

## Static pipeline entry point

```csharp
var inner = new SqliteConnectionMock(new SqliteDbMock());
using var wrapped = DbInterceptionPipeline.Wrap(inner, options => options.UseRecording());
```

Use `DbInterceptionPipeline.Wrap(...)` when you prefer the static entry point or when you are composing wrappers outside extension methods.

## Factory-based setup

```csharp
var factory = new Func<DbConnection>(() => new SqliteConnectionMock(new SqliteDbMock()))
    .WithInterceptionFactory(options =>
    {
        options.UseRecording();
        options.UseLogging(Console.WriteLine);
    });

using var connection = factory.CreateOpenConnection();
```

Use a factory when your application or test host already centralizes connection creation and you want every new connection wrapped consistently.

## Register interceptors in dependency injection

```csharp
using Microsoft.Extensions.DependencyInjection;

var services = new ServiceCollection();
var recorder = new RecordingDbConnectionInterceptor();

services.AddDbInterceptionRecording(recorder);
services.AddDbInterceptionLogging(Console.WriteLine);

using var provider = services.BuildServiceProvider();
using var connection = new SqliteConnectionMock(new SqliteDbMock())
    .WithRegisteredInterceptors(provider);
```

Use this path when the same interception chain should be resolved from the host container.

## Compose options from services already in the container

```csharp
using Microsoft.Extensions.DependencyInjection;

var services = new ServiceCollection();
services.AddSingleton(new RecordingDbConnectionInterceptor());

services.AddDbInterception((serviceProvider, options) =>
{
    options.RecordingInterceptor = serviceProvider.GetRequiredService<RecordingDbConnectionInterceptor>();
    options.LogAction = Console.WriteLine;
});
```

Use this overload when built-in interceptors depend on objects that are already registered in DI.

## Register an interception-aware connection factory in DI

```csharp
using Microsoft.Extensions.DependencyInjection;

var services = new ServiceCollection();
services.AddDbInterceptionRecording();
services.AddDbInterceptionConnectionFactory(
    _ => new SqliteConnectionMock(new SqliteDbMock()));

using var provider = services.BuildServiceProvider();
var factory = provider.GetRequiredService<IDbInterceptionConnectionFactory>();
using var connection = factory.CreateOpenConnection();
```

Use this when your consuming code resolves a factory instead of creating connections directly.

## Good defaults

- Start with `RecordingDbConnectionInterceptor` when you want inspectable traces.
- Add `LoggingDbConnectionInterceptor`, `TextWriterDbConnectionInterceptor`, or `ILoggerDbConnectionInterceptor` when you want normalized event output.
- Add `FaultInjectionDbConnectionInterceptor` only in resilience-focused scenarios.
- Prefer one shared setup per test fixture instead of rebuilding a large interception graph in every test.

## Related pages

- [DbConnection Interception](DbConnection-Interception)
- [ADO.NET and Dapper](ADO.NET-and-Dapper)
- [MiniProfiler Integration](MiniProfiler-Integration)
- [Testing Strategy](Testing-Strategy)
- [ORM and Test Integrations](ORM-and-Test-Integrations)