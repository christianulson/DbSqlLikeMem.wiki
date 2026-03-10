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

## Typical usage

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

## What it is good for

- Recording connection, command, and transaction events in tests
- Publishing normalized logs without changing test code structure
- Injecting deterministic latency or failures in resilience scenarios
- Reusing the same interception pipeline through factories or DI
- Keeping Dapper and other consumer libraries on top of a standard `DbConnection`

## Related pages

- [ADO.NET and Dapper](ADO.NET-and-Dapper)
- [Diagnostics and Execution Plans](Diagnostics-and-Execution-Plans)
- [Extensions and Ecosystem](Extensions-and-Ecosystem)
- [MiniProfiler Integration](MiniProfiler-Integration)