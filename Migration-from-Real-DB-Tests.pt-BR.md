Idioma: [English](Migration-from-Real-DB-Tests) | Português (Brasil)

# Migração de Testes com Banco Real

Use esta página quando quiser reduzir testes de banco lentos ou flaky sem perder a confiança final entregada por uma suíte menor com provider real.

## Bons candidatos para migrar primeiro

- Testes de repositório que validam principalmente o formato do SQL e os dados retornados.
- Testes de serviço que dependem de linhas seed e limites transacionais.
- Cenários lentos principalmente por startup, teardown ou overhead de rede do banco.
- Testes que falham de forma intermitente por disponibilidade do ambiente, e não por lógica da aplicação.

## Mantenha estes no provider real

- Análise de performance de produção.
- Validação de plano de execução no engine real.
- Scripts de migration e provisionamento de infraestrutura.
- Comportamento de permissão, collation, configuração de servidor ou tooling do fornecedor.
- Fluxos end-to-end críticos de release que precisam provar a stack de produção.

## Um caminho prático de migração

1. Escolha uma classe de testes lenta ou flaky.
2. Mapeie-a para o pacote de provider correto.
3. Recrie apenas o schema e o seed necessários, ou importe um schema snapshot.
4. Troque a conexão real pela conexão mockada específica do provider.
5. Mantenha a cobertura no provider real apenas se ela ainda proteger um ramo crítico de produção.

## Checklist de migração

- O teste ainda exercita o comportamento SQL pretendido.
- A página do provider corresponde à sintaxe sensível ao dialeto que está sendo testada.
- O teste não depende de números de performance de produção.
- Qualquer teste removido do provider real era redundante ou foi substituído por uma camada menor de verificação.

## Erros comuns

- Migrar tudo e perder a camada final de confiança com provider real.
- Copiar schema demais para dentro de todo teste em vez de usar fixtures ou snapshots.
- Ignorar sintaxe específica de provider e acabar testando o dialeto errado.

## Páginas relacionadas

- [Estratégia de Testes](Testing-Strategy.pt-BR)
- [Escolha do Provider](Provider-Selection.pt-BR)
- [Snapshots de Schema e Replay](Schema-Snapshots-and-Replay.pt-BR)
- [Exemplos por Arquitetura](Examples-by-Architecture.pt-BR)
- [Performance da Suíte de Testes](Performance-of-Test-Suites.pt-BR)