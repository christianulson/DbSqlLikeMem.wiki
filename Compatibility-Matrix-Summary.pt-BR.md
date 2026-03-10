Idioma: [English](Compatibility-Matrix-Summary) | Português (Brasil)

# Resumo da Matriz de Compatibilidade

Esta página é um mapa rápido de compatibilidade para times que querem ver os principais hotspots por provider em um só lugar antes de mergulhar nas páginas específicas.

## Resumo rápido

| Provider | Padrão comum de escrita | Estilo de sequence | Nota transacional | Detalhes |
| --- | --- | --- | --- | --- |
| MySQL | `ON DUPLICATE KEY UPDATE` | Expectativas de sequence específicas do provider | Deixe a sintaxe de escrita do MySQL explícita | [MySQL](Provider-MySQL.pt-BR) |
| SQL Server | Fluxos de escrita no estilo SQL Server e `OUTPUT` | `NEXT VALUE FOR schema.seq_name` | Reconfirme expectativas de `ReleaseSavepoint` | [SQL Server](Provider-SQL-Server.pt-BR) |
| SQL Azure | Fluxos de escrita no estilo SQL Server | `NEXT VALUE FOR schema.seq_name` | Checks de compatibilidade orientados a Azure | [SQL Azure](Provider-SQL-Azure.pt-BR) |
| PostgreSQL / Npgsql | `ON CONFLICT ... RETURNING` | `nextval(...)` | Hotspot forte de returning e upsert | [PostgreSQL / Npgsql](Provider-PostgreSQL-Npgsql.pt-BR) |
| Oracle | Inserts no estilo Oracle com `NEXTVAL` | `schema.seq_name.NEXTVAL` | Valide ramos específicos de sintaxe Oracle | [Oracle](Provider-Oracle.pt-BR) |
| SQLite | Cenários locais compactos | Fluxo leve e específico do provider | Ótimo para loops curtos e rápidos | [SQLite](Provider-SQLite.pt-BR) |
| DB2 | Padrões de escrita específicos de DB2 | `NEXT VALUE FOR schema.seq_name` | Mantenha a sintaxe DB2 sob cobertura explícita | [DB2](Provider-DB2.pt-BR) |

## Como usar esta página

- Use como página rápida de triagem para decidir onde um novo teste sensível a dialeto deve ficar.
- Vá para a página do provider antes de fechar a sintaxe SQL da suíte.
- Combine com [Receitas Específicas por Provider](Provider-Specific-Recipes.pt-BR) quando quiser orientação mais guiada por exemplos.

## Expectativa importante

Isto é um resumo para desenho de testes, não um contrato completo de features. Use as páginas dos providers e o material de compatibilidade do repositório para mais profundidade.

## Páginas relacionadas

- [Provedores e Compatibilidade](Providers-and-Compatibility.pt-BR)
- [Receitas Específicas por Provider](Provider-Specific-Recipes.pt-BR)
- [Escolha do Provider](Provider-Selection.pt-BR)
- [MySQL](Provider-MySQL.pt-BR)
- [SQL Server](Provider-SQL-Server.pt-BR)
- [SQL Azure](Provider-SQL-Azure.pt-BR)
- [PostgreSQL / Npgsql](Provider-PostgreSQL-Npgsql.pt-BR)
- [Oracle](Provider-Oracle.pt-BR)
- [SQLite](Provider-SQLite.pt-BR)
- [DB2](Provider-DB2.pt-BR)