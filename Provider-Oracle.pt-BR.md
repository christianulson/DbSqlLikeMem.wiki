Idioma: [English](Provider-Oracle) | Português (Brasil)

# Oracle

Pacote: `DbSqlLikeMem.Oracle`

## Use este provider quando

- Sua aplicação depende de comportamento SQL no estilo Oracle
- Você precisa de testes unitários ou de repositório orientados a Oracle sem subir uma instância real
- Seus cenários dependem de sintaxe de sequence do Oracle

## Versões simuladas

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

## O que já está coberto

- Mocks ADO.NET orientados a Oracle para cenários de teste
- Parsing e execução sensíveis ao dialeto para fluxos práticos no estilo Oracle
- Suporte a sequence via `NEXTVAL` e `CURRVAL`
- Uso amigável com Dapper sobre a superfície padrão de conexão

## Pontos de dialeto para observar

- Sintaxe de sequence do Oracle: `schema.seq_name.NEXTVAL` e `schema.seq_name.CURRVAL`
- Diferenças de formato SQL e paginação em relação a SQL Server, MySQL ou PostgreSQL
- Comportamento Oracle sensível à versão quando sua aplicação depende de uma família específica

## Limitações conhecidas

- Valide SQL crítico específico de Oracle no provider real antes da release
- Use a compatibilidade compartilhada antes de assumir suporte a padrões avançados ou raros de sintaxe

## Páginas relacionadas

- [Começando](Getting-Started.pt-BR)
- [Provedores e Compatibilidade](Providers-and-Compatibility.pt-BR)
- [Interceptação de DbConnection](DbConnection-Interception.pt-BR)