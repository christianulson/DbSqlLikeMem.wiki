Idioma: [English](Provider-Specific-Recipes) | Português (Brasil)

# Receitas Específicas por Provider

Use esta página quando o comportamento do teste depender de detalhes do dialeto em vez de apenas do formato genérico do SQL.

## Comece pelo hotspot do provider

| Provider | Primeira receita útil | Hotspot comum |
| --- | --- | --- |
| MySQL | `ON DUPLICATE KEY UPDATE` | Forma de upsert específica do MySQL |
| MariaDB | `ON DUPLICATE KEY UPDATE ... RETURNING` | Fluxos de escrita da familia MySQL com gates de versão do MariaDB |
| SQL Server | `OUTPUT inserted...` | Diferenças de release de savepoint e sintaxe SQL Server |
| SQL Azure | Sintaxe no estilo SQL Server | Expectativas de compatibilidade com sabor Azure |
| PostgreSQL / Npgsql | `ON CONFLICT ... RETURNING` | Upsert e returning no estilo PostgreSQL |
| Oracle | `seq_name.NEXTVAL` | Inserts dirigidos por sequence e sintaxe Oracle |
| SQLite | Cenários locais pequenos e rápidos | Loops compactos de teste específicos do provider |
| DB2 | `NEXT VALUE FOR schema.seq` | Sequence em DB2 e sintaxe sensível ao dialeto |

## Famílias de receitas mais comuns

### Padrões de upsert e returning

- MySQL: prefira `ON DUPLICATE KEY UPDATE`.
- MariaDB: prefira `ON DUPLICATE KEY UPDATE` e use `RETURNING` apenas nas versões suportadas.
- PostgreSQL / Npgsql: prefira `ON CONFLICT ... DO UPDATE` e `RETURNING`.
- SQL Server / SQL Azure: prefira fluxos de escrita no estilo SQL Server, como `OUTPUT inserted...`, quando o cenário depender de valores retornados.

### Inserts dirigidos por sequence

- SQL Server / SQL Azure: `NEXT VALUE FOR schema.seq_name`
- PostgreSQL / Npgsql: `nextval('schema.seq_name')`
- Oracle: `schema.seq_name.NEXTVAL`
- DB2: `NEXT VALUE FOR schema.seq_name`

### Dados temporários e testes sensíveis a transação

- Mantenha testes de savepoint ou tabelas temporárias sensíveis a provider próximos da página do provider.
- Use [Transações e Dados Voláteis](Transactions-and-Volatile-Data.pt-BR) quando o cenário misturar rollback, estado temporário e comportamento de reset.
- Reconfirme as expectativas de `ReleaseSavepoint` em SQL Server antes de criar testes que dependam dessa semântica.

## Prática recomendada para o time

- Dê nomes aos testes baseados na feature de dialeto que eles exercitam.
- Relacione a fixture ou o projeto de teste à página do provider correspondente.
- Mantenha uma camada menor de verificação em provider real para os ramos de dialeto mais críticos em produção.

## Páginas relacionadas

- [Resumo da Matriz de Compatibilidade](Compatibility-Matrix-Summary.pt-BR)
- [Provedores e Compatibilidade](Providers-and-Compatibility.pt-BR)
- [Escolha do Provider](Provider-Selection.pt-BR)
- [Receitas e Cenários Comuns](Recipes-and-Common-Scenarios.pt-BR)
- [MySQL](Provider-MySQL.pt-BR)
- [MariaDB](Provider-MariaDB.pt-BR)
- [SQL Server](Provider-SQL-Server.pt-BR)
- [SQL Azure](Provider-SQL-Azure.pt-BR)
- [PostgreSQL / Npgsql](Provider-PostgreSQL-Npgsql.pt-BR)
- [Oracle](Provider-Oracle.pt-BR)
- [SQLite](Provider-SQLite.pt-BR)
- [DB2](Provider-DB2.pt-BR)
