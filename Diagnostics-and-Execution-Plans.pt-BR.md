Idioma: [English](Diagnostics-and-Execution-Plans) | Português (Brasil)

# Diagnóstico e Planos de Execução

DbSqlLikeMem pode expor informações mockadas de plano de execução e diagnósticos orientados a runtime para que os testes validem o formato da query, inspecionem comportamento e capturem sinais úteis quando um cenário falha.

## Superfícies centrais de diagnóstico

- `LastExecutionPlan`
- `LastExecutionPlans`
- `GetDebugTraceSnapshot()`
- `GetDebugTraceSnapshotText()`
- `GetDebugTraceSnapshotJson()`
- `GetLastDebugTraceSnapshot()`
- `TryGetLastDebugTraceSnapshot(...)`
- `GetLastDebugTraceSnapshotText()`
- `GetLastDebugTraceSnapshotJson()`

## Usos práticos

- Validar que um statement passou pelo caminho esperado de teste
- Inspecionar o último fluxo SQL executado em um teste com falha
- Comparar comportamento relativo entre cenários dentro do mesmo harness
- Exportar traces retidos sem reexecutar SQL
- Coletar traces estruturados sem trocar para um banco real

## Fluxo sugerido após uma falha

1. Verifique `LastExecutionPlan` ou `LastExecutionPlans`.
2. Exporte os traces retidos do batch com `GetDebugTraceSnapshotText()`.
3. Exporte o último trace retido em JSON quando quiser anexar um artefato compacto à falha do teste ou a uma issue.
4. Vá para [Observabilidade e Debugging](Observability-and-Debugging.pt-BR) se precisar de logging por interceptação, recording de eventos ou hooks de runtime.

## Limites importantes

- Planos de execução mockados são diagnósticos, não planos de produção.
- Métricas de runtime são sinais relativos de teste, não benchmarks de performance.
- O tuning final de produção ainda deve ser validado no provider real.

## Páginas relacionadas

- [Observabilidade e Debugging](Observability-and-Debugging.pt-BR)
- [Interceptação de DbConnection](DbConnection-Interception.pt-BR)
- [Receitas e Cenários Comuns](Recipes-and-Common-Scenarios.pt-BR)
- [FAQ e Troubleshooting](FAQ-and-Troubleshooting.pt-BR)
- [Limitações e Gaps Conhecidos](Limitations-and-Known-Gaps.pt-BR)
- [Provedores e Compatibilidade](Providers-and-Compatibility.pt-BR)