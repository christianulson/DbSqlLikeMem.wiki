Language: English | [Português (Brasil)](ORM-and-Test-Integrations.pt-BR)

# ORM and Test Integrations

DbSqlLikeMem ships with a broader integration story around the core provider packages so teams can adopt the library in the stack they already use.

## Main integration families

- EF Core packages for supported provider families
- NHibernate packages for supported provider families
- LinqToDB packages for supported provider families
- XUnit and MsTest provider-specific packages where available
- Shared test-tooling packages such as `DbSqlLikeMem.TestTools`, `DbSqlLikeMem.EfCore.TestTools`, `DbSqlLikeMem.LinqToDb.TestTools`, `DbSqlLikeMem.NHibernate.TestTools`, and `DbSqlLikeMem.Dapper.TestTools`

## How to use this page

- Start with the provider package that matches your database dialect.
- Add the integration family that matches your application stack.
- Keep Dapper usage on the main [ADO.NET and Dapper](ADO.NET-and-Dapper) path.
- Use provider pages to confirm dialect behavior before adding ORM-specific assumptions.

## Related pages

- [ADO.NET and Dapper](ADO.NET-and-Dapper)
- [Extensions and Ecosystem](Extensions-and-Ecosystem)
- [Provider Selection](Provider-Selection)