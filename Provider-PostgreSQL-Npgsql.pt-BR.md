Idioma: [English](Provider-PostgreSQL-Npgsql) | Português (Brasil)

# PostgreSQL / Npgsql

Pacote: `DbSqlLikeMem.Npgsql`

## Use este provider quando

- Sua aplicação usa PostgreSQL por meio do Npgsql
- Você precisa de testes com sabor de PostgreSQL usando Dapper ou ADO.NET
- Seus cenários dependem de sequence do PostgreSQL ou comportamento no estilo `RETURNING`

## Versões simuladas

- 6
- 7
- 8
- 9
- 10
- 11
- 12
- 13
- 14
- 15
- 16
- 17

## O que já está coberto

- Mocks de conexão e comando orientados a PostgreSQL
- Fluxos de teste sensíveis ao dialeto para SQL comum no estilo PostgreSQL
- Funções de sequence como `nextval`, `currval`, `setval` e `lastval`
- Uso amigável com Dapper sobre a mesma superfície de `DbConnection`

## Pontos de dialeto para observar

- Funções de sequence do PostgreSQL e nomes qualificados por schema
- UPSERT no estilo PostgreSQL por `ON CONFLICT`
- Expectativas de `RETURNING` em comparação com outras famílias de banco

## Limitações conhecidas

- Confirme SQL avançado específico de PostgreSQL no provider real quando isso virar item crítico de release
- Use a página de compatibilidade antes de assumir cobertura ampla para combinações de sintaxe menos comuns

## Páginas relacionadas

- [Começando](Getting-Started.pt-BR)
- [Provedores e Compatibilidade](Providers-and-Compatibility.pt-BR)
- [Interceptação de DbConnection](DbConnection-Interception.pt-BR)