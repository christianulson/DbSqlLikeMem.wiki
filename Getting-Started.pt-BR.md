Idioma: [English](Getting-Started) | Português (Brasil)

# Começando

## Instale o pacote que você precisa

Na maioria dos projetos de teste, basta instalar o pacote do provider que corresponde ao dialeto SQL que você quer simular:

```bash
dotnet add package DbSqlLikeMem.SqlServer
```

Opções comuns:

- `DbSqlLikeMem.MySql`
- `DbSqlLikeMem.SqlServer`
- `DbSqlLikeMem.SqlAzure`
- `DbSqlLikeMem.Npgsql`
- `DbSqlLikeMem.Oracle`
- `DbSqlLikeMem.Sqlite`
- `DbSqlLikeMem.Db2`

Se você estiver trabalhando a partir do código-fonte em vez de NuGet, adicione referências de projeto ao pacote core e ao provider que quer validar.

## Escreva o primeiro teste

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

## Escolha o provider em runtime

Quando os testes precisam decidir o dialeto dinamicamente, use a factory de runtime:

```csharp
var (db, connection) = DbMockConnectionFactory.CreateWithTables(
    "SqlServer",
    d => { /* mapeamentos de tabela */ });
```

Use [Escolha do Provider](Provider-Selection.pt-BR) quando precisar decidir o pacote certo ou a família de versões simuladas.

## Entenda os frameworks alvo

Os pacotes de produção seguem os targets centrais de `src/code/Directory.Build.props`:

- `net462`
- `netstandard2.0`
- `net8.0`

Os projetos de teste e test-tools usam o conjunto dedicado:

- `net462`
- `net6.0`
- `net8.0`

## Referência rápida de sequence

- SQL Server / SQL Azure: `NEXT VALUE FOR schema.seq_name`
- PostgreSQL: `nextval('schema.seq_name')`, `currval(...)`, `setval(...)`, `lastval()`
- Oracle: `schema.seq_name.NEXTVAL`, `schema.seq_name.CURRVAL`
- DB2: `NEXT VALUE FOR schema.seq_name`, `PREVIOUS VALUE FOR schema.seq_name`

## Próximos passos

- [Escolha do Provider](Provider-Selection.pt-BR)
- [ADO.NET e Dapper](ADO.NET-and-Dapper.pt-BR)
- [Interceptação de DbConnection](DbConnection-Interception.pt-BR)
- [Receitas e Cenários Comuns](Recipes-and-Common-Scenarios.pt-BR)
- [FAQ e Troubleshooting](FAQ-and-Troubleshooting.pt-BR)
