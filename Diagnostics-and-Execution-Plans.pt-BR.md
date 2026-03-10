Idioma: [English](Diagnostics-and-Execution-Plans) | Português (Brasil)

# Diagnóstico e Planos de Execução

DbSqlLikeMem pode expor informações de plano de execução mock e diagnósticos orientados a runtime para que os testes validem o formato da query, inspecionem o comportamento e capturem sinais úteis quando um cenário falha.

## Superfícies principais de diagnóstico

- `LastExecutionPlan`
- `LastExecutionPlans`
- Métricas como `EstimatedCost`, `EstimatedRowsRead`, `ActualRows`, `SelectivityPct`, `RowsPerMs` e `ElapsedMs`
- Fluxos de evento por interceptação com recorder, logging, `DiagnosticListener` e `ActivitySource`

## Usos práticos

- Garantir que um statement percorreu o caminho esperado no teste
- Inspecionar o último fluxo SQL executado quando o teste falha
- Comparar comportamento relativo entre cenários no mesmo harness de teste
- Coletar traces estruturados sem trocar para um banco real

## Limites importantes

- Planos de execução mock são diagnósticos, não planos de produção.
- Métricas de runtime são sinais relativos de teste, não benchmarks.
- Ajuste fino de produção continua devendo ser validado no provider real.

## Páginas relacionadas

- [Interceptação de DbConnection](DbConnection-Interception.pt-BR)
- [Limitações e Gaps Conhecidos](Limitations-and-Known-Gaps.pt-BR)
- [Provedores e Compatibilidade](Providers-and-Compatibility.pt-BR)