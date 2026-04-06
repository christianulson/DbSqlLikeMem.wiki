Idioma: [English](Provider-Selection) | Português (Brasil)

# Escolha do Provider

## Escolha o pacote pelo dialeto

| Provider | Pacote | Escolha quando |
| --- | --- | --- |
| MySQL | `DbSqlLikeMem.MySql` | O SQL de produção depende de comportamento de escrita e dialeto específicos de MySQL |
| MariaDB | `DbSqlLikeMem.MariaDb` | O SQL de produção depende da familia MySQL com sintaxe e gates de versao específicos do MariaDB |
| Firebird | `DbSqlLikeMem.Firebird` | O SQL de produção depende de sintaxe específica de Firebird, como `FIRST`, `ROWS`, `EXECUTE BLOCK` ou comportamento de sequence do Firebird |
| SQL Server | `DbSqlLikeMem.SqlServer` | A aplicação entrega T-SQL e fluxos de teste específicos de SQL Server |
| SQL Azure | `DbSqlLikeMem.SqlAzure` | O alvo é Azure SQL e você quer checks orientados a compatibilidade Azure |
| PostgreSQL | `DbSqlLikeMem.Npgsql` | A aplicação depende de sintaxe específica de PostgreSQL ou Npgsql, como `ON CONFLICT` |
| Oracle | `DbSqlLikeMem.Oracle` | Os testes dependem de sintaxe Oracle ou de inserts dirigidos por sequence |
| SQLite | `DbSqlLikeMem.Sqlite` | Você quer comportamento no estilo SQLite com loop local muito leve |
| DB2 | `DbSqlLikeMem.Db2` | O SQL e o comportamento de teste estão ancorados em sintaxe específica de DB2 |

## Decisões rápidas

- Se o código depende de `ON CONFLICT` ou `RETURNING`, comece por PostgreSQL / Npgsql.
- Se o código depende de `ON DUPLICATE KEY UPDATE`, comece por MySQL.
- Se o código depende de `FIRST`, `ROWS`, `EXECUTE BLOCK` ou sequences do Firebird, comece por Firebird.
- Se o código depende de `OUTPUT` ou de fluxos de escrita no estilo SQL Server, comece por SQL Server ou SQL Azure.
- Se o código depende de `NEXTVAL` no formato Oracle, comece por Oracle.
- Se você quer apenas um loop local rápido, não assuma SQLite por padrão, a menos que produção também entregue SQL no estilo SQLite.

## Checklist de seleção

- Combine o pacote do provider com o dialeto SQL usado em produção.
- Verifique a faixa de versão simulada antes de depender de sintaxe sensível à versão.
- Prefira um pacote de provider por projeto ou suíte de testes quando possível.
- Use [Provedores e Compatibilidade](Providers-and-Compatibility.pt-BR) antes de documentar suposições de suporte no seu código.

## Boas próximas páginas

- Use [Resumo da Matriz de Compatibilidade](Compatibility-Matrix-Summary.pt-BR) para uma comparação rápida dos hotspots.
- Use [Receitas Específicas por Provider](Provider-Specific-Recipes.pt-BR) quando o time precisar de orientação por exemplos de dialeto.
- Use [Troubleshooting por Provider](Troubleshooting-by-Provider.pt-BR) quando um formato SQL funcionar em um provider, mas falhar em outro.

## Páginas relacionadas

- [Começando](Getting-Started.pt-BR)
- [Provedores e Compatibilidade](Providers-and-Compatibility.pt-BR)
- [Resumo da Matriz de Compatibilidade](Compatibility-Matrix-Summary.pt-BR)
- [Troubleshooting por Provider](Troubleshooting-by-Provider.pt-BR)
- [MySQL](Provider-MySQL.pt-BR)
- [MariaDB](Provider-MariaDB.pt-BR)
- [Firebird](Provider-Firebird.pt-BR)
- [SQL Server](Provider-SQL-Server.pt-BR)
- [SQL Azure](Provider-SQL-Azure.pt-BR)
- [PostgreSQL / Npgsql](Provider-PostgreSQL-Npgsql.pt-BR)
- [Oracle](Provider-Oracle.pt-BR)
- [SQLite](Provider-SQLite.pt-BR)
- [DB2](Provider-DB2.pt-BR)
