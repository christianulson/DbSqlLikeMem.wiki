Idioma: [English](Limitations-and-Known-Gaps) | Português (Brasil)

# Limitações e Gaps Conhecidos

DbSqlLikeMem foi feito para tornar testes com SQL práticos e repetíveis. Ele não tenta substituir um banco de produção em todos os detalhes de comportamento.

## Expectativas centrais

- O suporte a SQL é incremental e sensível ao dialeto.
- Construções não suportadas devem falhar de forma clara, sem aceitação silenciosa.
- O comportamento pode variar por família de versão simulada.
- Internals exatos do engine, configurações de deploy e comportamento do otimizador ficam fora do escopo do harness mock.

## Áreas que merecem verificação extra

- SQL avançado específico de banco além do subconjunto documentado
- Trabalho de benchmark e plano de execução real
- Recursos de administração ou deploy específicos do engine
- Validação final de release para fluxos críticos de negócio

## Como usar com segurança

- Comece pela página do provider que corresponde à sua aplicação.
- Use [Provedores e Compatibilidade](Providers-and-Compatibility.pt-BR) e a matriz de compatibilidade do repositório antes de depender de sintaxe específica.
- Mantenha um conjunto pequeno de testes no provider real para ganhar confiança na release.

## Páginas relacionadas

- [Provedores e Compatibilidade](Providers-and-Compatibility.pt-BR)
- [Diagnóstico e Planos de Execução](Diagnostics-and-Execution-Plans.pt-BR)
- [Recursos para Mantenedores](Maintainer-Resources.pt-BR)