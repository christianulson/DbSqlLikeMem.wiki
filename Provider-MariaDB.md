Language: English | [Português (Brasil)](Provider-MariaDB.pt-BR)

# MariaDB

Package: `DbSqlLikeMem.MariaDb`

## Use this provider when

- Your application runs against MariaDB
- You need MySQL-family SQL behavior with MariaDB-specific version gates
- You want Dapper or ADO.NET tests without starting a MariaDB server

## Simulated versions

- 10.3
- 10.5
- 10.6
- 11.0

## Supported today

- Provider-specific ADO.NET mocks for MariaDB-oriented tests
- Fluent schema and data setup in memory
- Dialect-aware parsing and execution for practical test flows
- Dapper-friendly usage on top of the same mocked connection

## Dialect-specific behavior to watch

- MariaDB-specific `ON DUPLICATE KEY UPDATE` flows
- Sequence support from MariaDB 10.3 onward
- `RETURNING` support from MariaDB 10.5 onward
- `JSON_TABLE` support from MariaDB 10.6 onward

## Known limitations

- `UPDATE ... RETURNING` remains blocked in the current MariaDB contract
- Use the compatibility pages before assuming full parity with the real engine
- Keep a small real-provider test slice for release-critical flows

## Related pages

- [Getting Started](Getting-Started)
- [Providers and Compatibility](Providers-and-Compatibility)
- [Compatibility Matrix Summary](Compatibility-Matrix-Summary)
