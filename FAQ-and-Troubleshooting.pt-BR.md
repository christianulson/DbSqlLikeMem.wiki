Idioma: [English](FAQ-and-Troubleshooting) | Português (Brasil)

# FAQ e Troubleshooting

## DbSqlLikeMem deve substituir todos os testes com banco real?

Não. O melhor uso é cobrir camadas rápidas e determinísticas logo no início, enquanto um conjunto menor de testes com provider real continua protegendo o comportamento crítico de release.

## Por que SQL não suportado falha em vez de ser ignorado?

Isso é intencional. Falhar de forma clara é mais seguro do que gerar um falso verde silencioso no harness de teste.

## Por que as páginas de provider são tão importantes?

Porque o comportamento SQL é sensível ao dialeto e muitas vezes à versão. Um teste válido em PostgreSQL pode precisar de outro formato em MySQL ou SQL Server.

## Por que as métricas de execution plan não são benchmark de produção?

Porque as superfícies de plano e tempo são diagnósticos mock. Elas ajudam no feedback e na inspeção de testes, não no ajuste fino de performance em produção.

## Como inspecionar o que aconteceu após um cenário SQL falhar?

Use as APIs de diagnóstico e trace já retidas na conexão:

- `LastExecutionPlan`
- `LastExecutionPlans`
- `GetDebugTraceSnapshotText()`
- `GetLastDebugTraceSnapshotJson()`
- `TryGetLastDebugTraceSnapshot(...)`

## Como resetar o estado do teste sem reconstruir todas as tabelas?

Use `db.ResetVolatileData()` quando quiser manter as definições das tabelas e limpar apenas linhas voláteis e estado de identity. Use `connection.ResetAllVolatileData()` quando também quiser limpar estado temporário da conexão e invalidar savepoints ativos.

## Quando vale usar schema snapshot?

Quando a estrutura da fixture fica grande o suficiente para recriá-la manualmente virar ruído ou fonte de erro, ou quando você quer um artefato estrutural reutilizável entre testes.

## Por que meu fluxo de transação/savepoint para de funcionar depois de um reset?

Porque `ResetAllVolatileData()` limpa o estado transacional ativo e invalida savepoints. Depois de um reset completo, inicie um novo fluxo transacional.

## Páginas relacionadas

- [Receitas e Cenários Comuns](Recipes-and-Common-Scenarios.pt-BR)
- [Transações e Dados Voláteis](Transactions-and-Volatile-Data.pt-BR)
- [Snapshots de Schema e Replay](Schema-Snapshots-and-Replay.pt-BR)
- [Diagnóstico e Planos de Execução](Diagnostics-and-Execution-Plans.pt-BR)