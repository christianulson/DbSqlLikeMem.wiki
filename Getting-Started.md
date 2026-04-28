Language: English | [Português (Brasil)](Getting-Started.pt-BR)

# Getting Started

## Install the package you need

For most test projects, install the provider package that matches the SQL dialect you want to simulate:

```bash
dotnet add package DbSqlLikeMem.SqlServer
```

Common options:

- `DbSqlLikeMem.MySql`
- `DbSqlLikeMem.SqlServer`
- `DbSqlLikeMem.SqlAzure`
- `DbSqlLikeMem.Npgsql`
- `DbSqlLikeMem.Oracle`
- `DbSqlLikeMem.Sqlite`
- `DbSqlLikeMem.Db2`

If you work from source instead of NuGet, add project references to the core package and the provider package you want to validate.

## Write the first test

```csharp
using System.Data;
using DbSqlLikeMem.SqlServer;

var db = new SqlServerDbMock();
var users = db.AddTable("users");
users.AddColumn("Id", DbType.Int32, false, identity: true);
users.AddColumn("Name", DbType.String, false);

using var connection = new SqlServerConnectionMock(db);
connection.Open();

using var command = connection.CreateCommand();
command.CommandText = "INSERT INTO users (Name) VALUES ('Alice')";
command.ExecuteNonQuery();
```

## Pick a provider at runtime

When your tests choose the dialect dynamically, use the runtime factory:

```csharp
var (db, connection) = DbMockConnectionFactory.CreateWithTables(
    "SqlServer",
    d => { /* table mappings */ });
```

Use [Provider Selection](Provider-Selection) when you need help choosing the right package or simulated version family.
For maintainer-specific release steps, see `docs/publishing.md`.

## Understand the target frameworks

Production packages follow the central production targets from `src/code/Directory.Build.props`:

- `net462`
- `netstandard2.0`
- `net8.0`

Test and test-tools projects use the dedicated override target set:

- `net462`
- `net6.0`
- `net8.0`

## Sequence quick reference

- SQL Server / SQL Azure: `NEXT VALUE FOR schema.seq_name`
- PostgreSQL: `nextval('schema.seq_name')`, `currval(...)`, `setval(...)`, `lastval()`
- Oracle: `schema.seq_name.NEXTVAL`, `schema.seq_name.CURRVAL`
- DB2: `NEXT VALUE FOR schema.seq_name`, `PREVIOUS VALUE FOR schema.seq_name`

## Next steps

- [Provider Selection](Provider-Selection)
- [ADO.NET and Dapper](ADO.NET-and-Dapper)
- [DbConnection Interception](DbConnection-Interception)
- [Recipes and Common Scenarios](Recipes-and-Common-Scenarios)
- [FAQ and Troubleshooting](FAQ-and-Troubleshooting)
