Idioma: [English](FAQ-and-Troubleshooting) | Português (Brasil)

# FAQ e Troubleshooting

## DbSqlLikeMem deve substituir todos os testes com banco real?

Não. Ele funciona melhor cobrindo cedo as camadas rápidas e determinísticas de teste, enquanto uma suíte menor com provider real continua protegendo o comportamento crítico da release.

## Por que SQL não suportado falha em vez de ser ignorado?

Isso é intencional. Falha clara é mais segura do que um falso verde silencioso dentro de um harness de testes.

## Por que as páginas de provider importam tanto?

Porque o comportamento SQL é sensível ao dialeto e muitas vezes à versão. Um teste válido para PostgreSQL pode precisar de outro formato em MySQL ou SQL Server.

## Por que métricas de plano de execução não são benchmark de produção?

Porque as superfícies de plano e timing são diagnósticos mockados. Elas são úteis para feedback e inspeção de testes, não para tuning de performance em produção.

## Como eu inspeciono o que aconteceu depois de uma falha em SQL?

Use as APIs de diagnóstico e trace já retidas na conexão:

- `LastExecutionPlan`
- `LastExecutionPlans`
- `GetDebugTraceSnapshotText()`
- `GetLastDebugTraceSnapshotJson()`
- `TryGetLastDebugTraceSnapshot(...)`

Se precisar de mais contexto, vá para [Observabilidade e Debugging](Observability-and-Debugging.pt-BR).

## Como resetar o estado do teste sem reconstruir todas as tabelas?

Use `db.ResetVolatileData()` quando quiser manter as definições de tabela e limpar apenas linhas voláteis e estado de identity. Use `connection.ResetAllVolatileData()` quando também quiser limpar estado temporário da conexão e invalidar savepoints ativos.

## Quando devo usar schema snapshots?

Use quando a estrutura da fixture estiver grande o suficiente para que recriá-la na mão fique ruidoso ou sujeito a erro, ou quando você quiser um artefato reutilizável de estrutura entre testes.

## Por que meu fluxo de transação/savepoint para de funcionar depois de um reset?

Porque `ResetAllVolatileData()` limpa o estado transacional ativo e invalida savepoints. Comece um novo fluxo transacional após um reset completo.

## Como mover testes lentos com banco real para DbSqlLikeMem com segurança?

Comece pelos testes que validam mais comportamento SQL do que comportamento de infraestrutura e mantenha uma camada menor com provider real para a confiança final. Veja [Migração de Testes com Banco Real](Migration-from-Real-DB-Tests.pt-BR).

## Como manter a suíte rápida conforme ela cresce?

Reutilize schema por fixtures ou snapshots, resete dados voláteis em vez de reconstruir tudo e mantenha diagnósticos pesados ativados apenas onde ajudarem. Veja [Performance da Suíte de Testes](Performance-of-Test-Suites.pt-BR).

## Páginas relacionadas

- [Observabilidade e Debugging](Observability-and-Debugging.pt-BR)
- [Receitas e Cenários Comuns](Recipes-and-Common-Scenarios.pt-BR)
- [Transações e Dados Voláteis](Transactions-and-Volatile-Data.pt-BR)
- [Snapshots de Schema e Replay](Schema-Snapshots-and-Replay.pt-BR)
- [Migração de Testes com Banco Real](Migration-from-Real-DB-Tests.pt-BR)
- [Performance da Suíte de Testes](Performance-of-Test-Suites.pt-BR)