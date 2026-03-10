Language: English | [Português (Brasil)](Dapper-and-Interception-Walkthrough.pt-BR)

# Dapper and Interception Walkthrough

This walkthrough is for teams that already use Dapper and want better diagnostics, event recording, or resilience simulation without changing the shape of their repository code.

## What this walkthrough solves

- Keep Dapper usage unchanged.
- Add recording, logging, or fault injection around the same `DbConnection`.
- Inspect what happened after a failing SQL path.

## Step 1: create the provider-specific mock connection

```csharp
using DbSqlLikeMem.Sqlite;
using Dapper;

var db = new SqliteDbMock();
var users = db.AddTable("Users");
users.AddColumn("Id", DbType.Int32, false, identity: true);
users.AddColumn("Name", DbType.String, false);

using var connection = new SqliteConnectionMock(db);
connection.Open();
```

## Step 2: wrap the same connection with interception

```csharp
var recorder = new RecordingDbConnectionInterceptor();

using var intercepted = connection.WithInterception(options =>
{
    options.RecordingInterceptor = recorder;
    options.LogAction = Console.WriteLine;
});
```

The wrapped connection still behaves like a normal `DbConnection`, so Dapper keeps working on top of it.

## Step 3: execute Dapper calls normally

```csharp
intercepted.Execute("insert into Users (Name) values (@name)", new { name = "Ana" });

var user = intercepted.QuerySingle<(int Id, string Name)>(
    "select Id, Name from Users where Name = @name",
    new { name = "Ana" });
```

## Step 4: inspect what happened

```csharp
var formattedEvents = recorder.GetFormattedEvents();
var lastTrace = intercepted.GetLastDebugTraceSnapshotText();
```

Use the recording interceptor for assertions over the event stream and the debug-trace APIs for compact retained artifacts.

## When to add fault injection

Add `FaultInjectionDbConnectionInterceptor` when the test is about retry, timeout, latency, or failure-handling logic.

```csharp
using var intercepted = connection.WithInterception(options =>
{
    options.UseRecording();
    options.UseFaultInjection(new FaultInjectionDbConnectionInterceptor
    {
        Latency = TimeSpan.FromMilliseconds(50)
    });
});
```

## Good default for repository tests

- Keep Dapper query code unchanged.
- Start with recording only.
- Add logging only when the scenario is hard to understand from retained traces alone.
- Keep resilience simulation in dedicated tests instead of every test.

## Related pages

- [ADO.NET and Dapper](ADO.NET-and-Dapper)
- [DbConnection Interception](DbConnection-Interception)
- [DI and Interception Setup](DI-and-Interception-Setup)
- [Observability and Debugging](Observability-and-Debugging)
- [Examples by Architecture](Examples-by-Architecture)