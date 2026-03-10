Idioma: [English](ORM-and-Test-Integrations) | Português (Brasil)

# Integrações com ORM e Testes

DbSqlLikeMem também entrega uma história mais ampla de integração ao redor dos pacotes core, para que os times adotem a biblioteca na stack que já utilizam.

## Principais famílias de integração

- Pacotes de EF Core para famílias suportadas de provider
- Pacotes de NHibernate para famílias suportadas de provider
- Pacotes de LinqToDB para famílias suportadas de provider
- Pacotes específicos de XUnit e MsTest onde existirem
- Pacotes compartilhados de test tooling, como `DbSqlLikeMem.TestTools`, `DbSqlLikeMem.EfCore.TestTools`, `DbSqlLikeMem.LinqToDb.TestTools`, `DbSqlLikeMem.NHibernate.TestTools` e `DbSqlLikeMem.Dapper.TestTools`

## Como usar esta página

- Comece pelo pacote do provider que combina com o dialeto do seu banco.
- Adicione a família de integração que combina com a sua stack.
- Mantenha o uso de Dapper na trilha principal de [ADO.NET e Dapper](ADO.NET-and-Dapper.pt-BR).
- Use as páginas de provider para confirmar o comportamento do dialeto antes de assumir algo específico do ORM.

## Páginas relacionadas

- [ADO.NET e Dapper](ADO.NET-and-Dapper.pt-BR)
- [Extensões e Ecossistema](Extensions-and-Ecosystem.pt-BR)
- [Escolha do Provider](Provider-Selection.pt-BR)