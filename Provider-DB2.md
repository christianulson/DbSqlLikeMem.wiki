Language: English | [Português (Brasil)](Provider-DB2.pt-BR)

# DB2

Package: `DbSqlLikeMem.Db2`

## Use this provider when

- Your application targets DB2 and needs provider-aware tests
- You need DB2-oriented repository validation without external infrastructure in every run
- Your scenarios depend on DB2 sequence behavior and related syntax

## Simulated versions

- 8
- 9
- 10
- 11

## Supported today

- DB2-oriented ADO.NET mocks for practical test harnesses
- Dialect-aware parsing and execution for common DB2-style flows
- Sequence support with DB2 syntax
- Dapper-friendly usage on top of the mocked connection surface

## Dialect-specific behavior to watch

- DB2 sequence syntax: `NEXT VALUE FOR schema.seq_name` and `PREVIOUS VALUE FOR schema.seq_name`
- SQL shape and pagination differences compared with SQL Server, PostgreSQL, or MySQL
- Version-sensitive expectations when your application relies on a narrower DB2 feature band

## Known limitations

- Validate release-critical DB2-specific SQL against the real provider
- Use the compatibility guides before assuming coverage of advanced DB2-specific syntax combinations

## Related pages

- [Getting Started](Getting-Started)
- [Providers and Compatibility](Providers-and-Compatibility)
- [DbConnection Interception](DbConnection-Interception)