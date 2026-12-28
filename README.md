# Microsoft Foundry AI - Estudos

Este workspace organiza os estudos e experimentos com agentes de IA no Microsoft Foundry.

## Objetivo inicial

Criar agentes voltados para Engenharia de Qualidade, capazes de apoiar atividades como:

- Planejamento de testes
- Geracao de casos de teste
- Analise de requisitos
- Revisao de criterios de aceite
- Apoio a testes manuais e automatizados
- Identificacao de riscos de qualidade
- Sugestoes de cenarios de regressao

## Estrutura

```text
agents/
  qa-engineer/
    agent.yaml
    instructions.md
    test-prompts.md
docs/
  agent-workflows.md
  custom-tools.md
  foundry-iq.md
  microsoft-agent-framework.md
  qa-agent-strategy.md
  test-deploy-integrate-agents.md
  tools-overview.md
```

## Fluxo sugerido

1. Criar ou abrir o projeto no Microsoft Foundry.
2. Implantar um modelo, como GPT-4.1 ou outro disponivel no projeto.
3. Criar um agente declarativo no Foundry.
4. Usar as instrucoes de `agents/qa-engineer/instructions.md`.
5. Testar no Playground.
6. Ajustar o comportamento do agente.
7. Versionar as mudancas no Git.

## Documentacao complementar

- `docs/agent-workflows.md`: guia sobre fluxos de trabalho de agentes, roteamento, loops, humano no loop e Power Fx.
- `docs/custom-tools.md`: guia para integrar ferramentas personalizadas com funcao, Azure Functions e OpenAPI.
- `docs/foundry-iq.md`: visao geral sobre Foundry IQ, RAG gerenciado e bases de conhecimento compartilhadas.
- `docs/microsoft-agent-framework.md`: introducao ao Microsoft Agent Framework para criar agentes por codigo.
- `docs/qa-agent-strategy.md`: estrategia para evolucao do agente de QA.
- `docs/test-deploy-integrate-agents.md`: guia para testar, implantar, publicar e integrar agentes.
- `docs/tools-overview.md`: visao geral sobre ferramentas no Foundry, tipos, exemplos e boas praticas.

## Quality Insights
A definição e as instruções do agente agora incluem análise de resultados e
pipelines flaky, com exemplos sintéticos de avaliação. Consulte
[docs/quality-insights.md](docs/quality-insights.md). Execute os prompts no
Playground autorizado; não há garantia de resultado ou implantação do Foundry.
