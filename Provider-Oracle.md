Language: English | [Português (Brasil)](Provider-Oracle.pt-BR)

# Oracle

Package: `DbSqlLikeMem.Oracle`

## Use this provider when

- Your application targets Oracle-style SQL behavior
- You need Oracle-oriented unit or repository tests without a running Oracle instance
- Your scenarios depend on Oracle sequence syntax

## Simulated versions

- 7
- 8
- 9
- 10
- 11
- 12
- 18
- 19
- 21
- 23

## Supported today

- Oracle-oriented ADO.NET mocks for test scenarios
- Dialect-aware parsing and execution for practical Oracle-style flows
- Sequence support through `NEXTVAL` and `CURRVAL`
- Dapper-friendly usage over the standard connection surface

## Dialect-specific behavior to watch

- Oracle sequence syntax: `schema.seq_name.NEXTVAL` and `schema.seq_name.CURRVAL`
- Differences in SQL shape and pagination expectations versus SQL Server, MySQL, or PostgreSQL
- Version-sensitive Oracle behavior where your application depends on a specific release family

## Known limitations

- Validate critical Oracle-specific SQL against the real provider before release
- Use the shared compatibility guidance before assuming support for advanced or rare syntax patterns

## Related pages

- [Getting Started](Getting-Started)
- [Providers and Compatibility](Providers-and-Compatibility)
- [DbConnection Interception](DbConnection-Interception)