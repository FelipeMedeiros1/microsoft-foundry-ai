# Estrategia para Agentes de Engenheiro de QA

## Agente principal

Comece com um unico agente generalista:

- Nome: Agente Engenheiro de QA
- Funcao: analisar requisitos, gerar testes, apontar riscos e apoiar automacao.
- Ferramenta inicial: File Search, para consultar historias, criterios de aceite, documentacao e evidencias.

## Possiveis agentes especializados no futuro

Depois que o agente principal estiver funcionando, voce pode dividir por especialidade:

- Planejador de Testes QA: cria estrategia e plano de testes.
- Designer de Casos de Teste QA: gera casos de teste detalhados.
- Consultor de Automacao QA: sugere testes automatizados e estrutura de automacao.
- Analista de Bugs QA: analisa defeitos, impacto e regressao.
- Revisor de Seguranca QA: avalia riscos basicos de seguranca e privacidade.

Esses agentes tambem podem ser combinados em fluxos de trabalho quando houver necessidade de roteamento, revisao humana, processamento em lote ou consolidacao de resultados.

## Melhor pratica

Comece simples. Um agente bem instruido e testado e melhor do que muitos agentes sem escopo claro.

Fluxo recomendado:

1. Criar agente generalista.
2. Testar com historias reais ou exemplos de estudo.
3. Ajustar instrucoes.
4. Adicionar documentos via File Search.
5. Testar limites, uso de ferramentas e conversas em varias etapas no Playground.
6. Implantar no projeto Foundry quando o comportamento estiver estavel.
7. Publicar como endpoint apenas quando houver consumo externo por aplicacoes ou automacoes.
8. Criar agentes especializados apenas quando houver repeticao clara de tarefas.
9. Usar fluxos de trabalho apenas quando houver necessidade real de orquestrar varios agentes ou etapas.

## Uso de ferramentas

O agente pode evoluir com ferramentas conforme surgirem necessidades reais:

- File Search: consultar historias, criterios de aceite, documentacao, evidencias e planos de teste.
- Code Interpreter: analisar massas de dados, gerar tabelas, validar combinacoes e apoiar investigacoes quantitativas.
- Bing Web Search: consultar informacoes publicas atualizadas quando o contexto interno nao for suficiente.
- OpenAPI ou MCP: integrar sistemas como gerenciadores de testes, esteiras de CI, bug trackers e plataformas internas.
- Chamada de funcao ou Azure Functions: executar logicas controladas, como consultar pipelines, recuperar defeitos ou buscar dados de ambientes.

Regras recomendadas:

- Adicione ferramentas apenas quando houver um caso de uso claro.
- Documente nas instrucoes quando cada ferramenta deve ser usada.
- Valide o comportamento no Playground antes de usar com fluxos reais.
- Mantenha aprovacao humana para acoes sensiveis ou com impacto em producao.

## Producao e integracao

Antes de publicar o agente para uso externo:

- Confirme que os cenarios principais e os limites do agente foram testados.
- Verifique se ferramentas configuradas continuam funcionando depois da publicacao.
- Reatribua RBAC para a identidade dedicada do agente publicado.
- Garanta que consumidores externos usem Microsoft Entra ID, nao chave de API.
- Defina monitoramento, limites de custo, tratamento de erros e estrategia para historico de conversa.
