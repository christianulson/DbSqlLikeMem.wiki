Idioma: [English](Performance-of-Test-Suites) | Português (Brasil)

# Performance da Suíte de Testes

DbSqlLikeMem já foi construído para feedback rápido, mas as suítes melhoram muito mais quando setup, fixtures e estratégia de reset são intencionais.

## Maiores ganhos primeiro

- Reutilize schema por fixtures ou schema snapshots.
- Resete estado volátil em vez de reconstruir todas as tabelas em todo teste.
- Mantenha interceptação ativada apenas nos testes que realmente precisam de diagnóstico extra.
- Mantenha a suíte com provider real menor e mais direcionada.

## Padrões práticos de otimização

### Reutilize estrutura, resete dados

- Use `ExportSchemaSnapshot()` ou `ExportSchemaSnapshotJson()` para estruturas reutilizáveis.
- Use `ImportSchemaSnapshot(...)` em fixtures.
- Use `db.ResetVolatileData()` ou `connection.ResetAllVolatileData()` entre os casos.

### Mantenha os dados de teste locais ao cenário

- Faça seed apenas das linhas que o cenário precisa.
- Evite fixtures gigantes e genéricas quando uma fixture menor basta.
- Prefira builders orientados ao cenário em vez de um objeto global de setup que cresce para sempre.

### Limite diagnósticos caros

- Comece com traces retidos antes de ativar interceptação extra.
- Ative logging apenas nas fixtures ou suítes em que o valor de debugging realmente compensa o ruído.
- Mantenha trabalho de comparação de performance no provider real, não nas métricas mockadas.

## Defaults amigáveis para CI

- Mantenha a camada DbSqlLikeMem como a suíte principal de feedback rápido.
- Rode a suíte menor com provider real depois ou em um gate mais estreito.
- Anexe traces retidos ou logs apenas às falhas que realmente precisarem de mais detalhe.

## Lentidões comuns a evitar

- Reconstruir schemas grandes em todo método de teste.
- Usar uma fixture compartilhada enorme quando apenas algumas tabelas são necessárias.
- Deixar interceptação pesada e logging verboso ligados para a suíte inteira.
- Tratar verificação em provider real como default do dia a dia em vez de uma camada final de confiança.

## Páginas relacionadas

- [Estratégia de Testes](Testing-Strategy.pt-BR)
- [Snapshots de Schema e Replay](Schema-Snapshots-and-Replay.pt-BR)
- [Transações e Dados Voláteis](Transactions-and-Volatile-Data.pt-BR)
- [Observabilidade e Debugging](Observability-and-Debugging.pt-BR)
- [Migração de Testes com Banco Real](Migration-from-Real-DB-Tests.pt-BR)