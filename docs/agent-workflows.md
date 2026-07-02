# Fluxos de trabalho de agentes

Solucoes modernas de IA frequentemente usam varios agentes trabalhando juntos para analisar entradas, tomar decisoes e executar acoes. No Microsoft Foundry, fluxos de trabalho de agentes permitem orquestrar essas interacoes combinando agentes, controle de fluxo e protecoes de runtime.

Um fluxo de trabalho e uma forma visual e declarativa de definir acoes controladas por IA. Em vez de escrever toda a orquestracao em codigo, voce define uma sequencia de etapas que descreve o que deve acontecer e quando. A plataforma gerencia a execucao e o estado, tornando fluxos de trabalho adequados para processos de negocio que combinam raciocinio de IA, logica e interacao com usuarios.

O Foundry inclui um construtor visual de fluxos de trabalho para projetar, testar e observar sistemas multiagente sem escrever codigo extensivo. Na tela visual, voce define como agentes sao invocados, como dados passam entre etapas e como decisoes sao tomadas com base nas saidas dos agentes.

## Exercicio pratico

Objetivo: criar um fluxo de trabalho controlado por agente no portal do Microsoft Foundry.

Atividades do exercicio:

- Criar um fluxo de trabalho no designer visual.
- Adicionar nos conectados.
- Invocar um ou mais agentes.
- Usar variaveis e saidas de agente.
- Aplicar logica condicional.
- Testar o fluxo no portal.

Pre-requisito:

- Uma assinatura do Azure. Para exploracao inicial, uma conta nova pode incluir creditos durante os primeiros 30 dias.

## Quando usar fluxos de trabalho

Use fluxos de trabalho quando uma tarefa exigir mais do que uma resposta direta de um unico agente.

Exemplos:

- Triagem de tickets de suporte.
- Classificacao e roteamento de solicitacoes.
- Analise de risco antes de executar uma acao.
- Revisao por agentes especializados.
- Escalonamento humano quando a confianca for baixa.
- Processamento de varios itens em lote.

## Padroes de fluxo de trabalho

A estrutura do fluxo importa tanto quanto os agentes usados. Escolha o padrao conforme o tipo de decisao, o fluxo dos dados e a necessidade de intervencao humana.

### Sequencial

Um fluxo sequencial segue um caminho fixo, passo a passo. Cada no executa em ordem e passa sua saida para a proxima etapa.

Indicado para:

- Pipelines previsiveis.
- Validacao de entrada.
- Enriquecimento de dados.
- Geracao de resposta final.
- Processos com varias etapas bem definidas.

Exemplo:

1. Receber ticket.
2. Classificar categoria.
3. Buscar contexto.
4. Gerar resposta.
5. Registrar resultado.

Esse e um bom ponto de partida porque e facil de testar, observar e depurar.

### Humano no processo

Um fluxo com humano no processo introduz pausas em que uma pessoa precisa fornecer entrada ou aprovacao antes da continuacao.

Indicado para:

- Aprovar acoes sensiveis.
- Confirmar respostas antes de enviar ao usuario.
- Complementar contexto ausente.
- Revisar decisoes de baixa confianca.
- Validar casos com impacto financeiro, juridico, privacidade ou producao.

Exemplo:

1. Agente analisa solicitacao.
2. Se `confidence < 0.7`, pausar.
3. Solicitar revisao humana.
4. Continuar com base na decisao do revisor.

Esse padrao equilibra eficiencia com controle.

### Chat em grupo

Um fluxo de chat em grupo permite colaboracao dinamica entre varios agentes. O controle pode alternar entre agentes conforme contexto, regras ou resultados intermediarios.

Indicado para:

- Solicitacoes complexas.
- Perguntas de varios dominios.
- Colaboracao entre agentes especialistas.
- Suporte ao cliente com triagem, analise tecnica e resposta.
- Cenarios em que agentes precisam se basear nas respostas uns dos outros.

Exemplo:

1. Agente de triagem identifica que o ticket envolve API e cobranca.
2. Agente tecnico analisa o erro de API.
3. Agente financeiro avalia impacto de cobranca.
4. Agente coordenador consolida resposta.
5. Humano revisa se houver risco ou baixa confianca.

Esse padrao e mais flexivel, mas tambem exige regras claras para evitar conversas longas, redundantes ou inconsistentes.

## Exemplo de cenario

Uma empresa SaaS recebe tickets de suporte sobre cobranca, erros de API e duvidas de uso. Revisar tudo manualmente nao escala, mas automatizar todas as respostas sem controle pode ser arriscado.

Um fluxo de trabalho pode combinar:

- Agente de triagem para classificar o ticket.
- Agente tecnico para analisar erros de API.
- Agente financeiro para disputas de cobranca.
- Condicoes para decidir o proximo passo.
- Humano no loop para casos sensiveis ou de baixa confianca.
- Resposta final ao cliente ou abertura de escalonamento.

## Conceitos principais

### Nos de fluxo de trabalho

Nos representam etapas conectadas do fluxo. Cada no executa uma funcao especifica. Um no pode invocar um agente, avaliar uma condicao, transformar dados, iterar sobre uma lista, comunicar-se com usuarios ou solicitar intervencao humana.

Juntos, os nos formam o caminho de execucao que determina como solicitacoes se movem pelo sistema.

## Designer visual do Foundry

O Microsoft Foundry fornece um designer visual para criar fluxos de trabalho como uma sequencia de nos conectados. As conexoes entre os nos definem como a execucao passa de uma etapa para a proxima.

Voce pode comecar:

- A partir de uma tela em branco.
- A partir de um padrao predefinido, como um fluxo sequencial.

No designer, voce pode mover nos, inserir etapas, configurar detalhes e observar o caminho de execucao. Como fluxos de trabalho podem nao ser salvos automaticamente, salve alteracoes regularmente.

Os fluxos sao executados em um contexto de conversa. Isso permite interagir pelo chat, observar como entradas passam pelos nos e validar o comportamento antes de adicionar mais complexidade.

## Tipos de no

### Invocar

Invoca um agente de IA existente no projeto ou cria um novo agente.

Usos comuns:

- Classificacao.
- Raciocinio.
- Recomendacoes.
- Analise de texto.
- Geracao de resposta.

Nos de agente podem retornar texto livre ou saidas estruturadas, como JSON, para uso em etapas posteriores.

## Adicionar agentes ao fluxo

Agentes sao os principais componentes de raciocinio dentro de um fluxo de trabalho. Eles permitem decisao, classificacao, analise e geracao de resposta dentro de uma orquestracao maior.

Para adicionar um agente, use um no `Invoke agent`.

Esse no pode:

- Referenciar um agente existente do projeto Foundry.
- Criar um novo agente diretamente no designer.
- Configurar modelo, prompt e finalidade.
- Associar ferramentas.
- Conectar bases de conhecimento.
- Configurar memoria.
- Aplicar guardrails.

Quando o no invoca o agente, o fluxo passa contexto para ele, como entrada do usuario ou variaveis definidas anteriormente. A resposta pode ser usada pelas proximas etapas.

### Reutilizacao de agentes

Agentes podem ser reutilizados em varios fluxos de trabalho. Isso incentiva um design modular.

Exemplo:

- Um agente de categorizacao classifica solicitacoes em varios fluxos.
- Agentes especializados tratam categorias especificas.
- Um agente de consolidacao cria a resposta final.

Essa separacao facilita manutencao, testes e evolucao dos fluxos.

### Saida estruturada

Agentes podem retornar linguagem natural ou saidas estruturadas. Quando a resposta precisa controlar o fluxo, prefira saida estruturada.

Exemplo de esquema conceitual:

```json
{
  "category": "billing",
  "priority": "medium",
  "confidence": 0.82,
  "summary": "Customer is disputing an invoice charge.",
  "requires_human_review": false
}
```

Saidas estruturadas ajudam em:

- Roteamento condicional.
- Atribuicao de variaveis.
- Validacao de formato.
- Encaminhamento para outro agente.
- Controle de baixa confianca.

O esquema de resposta pode ser definido nos parametros da guia de detalhes do editor do no `Invoke agent`.

### Armazenar saida em variavel

Depois que o agente e executado, armazene sua saida em uma variavel para uso posterior.

Exemplos:

- `triage_result`
- `risk_assessment`
- `automation_recommendation`
- `final_answer`

Com variaveis, a saida do agente pode:

- Influenciar decisoes.
- Disparar ramificacoes `If/Else`.
- Alimentar outro agente.
- Ser incluida na resposta final.

Configure o armazenamento da variavel nas configuracoes de acao do no `Invoke agent`.

### Fluxo

Controla o caminho de execucao.

Tipos comuns:

- `If/Else`: ramifica a execucao com base em condicoes.
- `Go to`: move a execucao para outro no.
- `For Each`: itera sobre uma lista de itens.

Esses nos permitem que o fluxo se adapte a diferentes entradas, categorias, riscos ou niveis de confianca.

### Transformacao de dados

Manipula dados e gerencia variaveis compartilhadas entre nos.

Tipos comuns:

- `Set variable`: atribui valor a uma variavel.
- `Reset variable`: limpa ou reinicializa uma variavel.
- `Parse value`: extrai dados de saidas estruturadas ou converte formatos.

Esses nos garantem que informacoes de uma etapa sejam preparadas corretamente para a proxima.

### Chat basico

Envia mensagens ao usuario ou faz perguntas para coletar entrada.

Usos comuns:

- Solicitar esclarecimento.
- Pedir confirmacao.
- Capturar decisao humana.
- Coletar dados ausentes.

Normalmente e combinado com variaveis para armazenar respostas e influenciar decisoes posteriores.

### Fim

Marca a conclusao do fluxo de trabalho.

Pode retornar:

- Resultado final.
- Status.
- Mensagem consolidada.
- Saida estruturada para outro sistema.

### Variaveis

Variaveis armazenam dados usados ao longo do fluxo, como:

- Texto do ticket.
- Categoria prevista.
- Nivel de prioridade.
- Pontuacao de confianca.
- Resultado de uma ferramenta.
- Resposta final.

### Saidas de agente

Saidas de agente podem ser usadas por etapas posteriores. Quando possivel, prefira saidas estruturadas, porque elas facilitam roteamento, validacao e automacao.

Exemplo conceitual:

```json
{
  "category": "api_error",
  "priority": "high",
  "confidence": 0.86,
  "requires_human_review": false
}
```

## Roteamento condicional

Use logica condicional para decidir o caminho do fluxo com base nas saidas do agente.

Exemplo:

- Se `category = billing`, encaminhar para agente financeiro.
- Se `category = api_error`, encaminhar para agente tecnico.
- Se `confidence < 0.7`, encaminhar para revisao humana.
- Se `requires_human_review = true`, pausar antes de responder.

Essa abordagem permite automatizar casos claros e preservar controle em casos incertos.

## Loops For-Each

Loops permitem processar varias entradas em um unico fluxo de trabalho.

Exemplos:

- Classificar uma lista de tickets.
- Avaliar varios requisitos.
- Gerar casos de teste para varias historias.
- Revisar varias evidencias de teste.

Em um fluxo For-Each, cada item passa pelas mesmas etapas, e os resultados podem ser agregados no final.

## Humano no loop

Integre revisao humana quando:

- A confianca do agente for baixa.
- A resposta tiver impacto financeiro, legal, privacidade ou producao.
- A solicitacao envolver excecoes de politica.
- O agente detectar informacao insuficiente.
- A acao for irreversivel ou sensivel.

Padroes comuns:

- Pausar o fluxo e solicitar aprovacao.
- Enviar resumo do caso para um revisor.
- Permitir que o humano edite ou aprove a resposta final.
- Registrar decisao e motivo para auditoria.

Esse padrao equilibra automacao com supervisao. Em cenarios de baixa confianca ou contexto insuficiente, o fluxo pode pausar, pedir entrada humana ou escalonar a decisao.

## A2A em workflows

Quando os agentes envolvidos no processo estao remotos ou distribuidos, o workflow pode usar um agente de roteamento com o protocolo Agente para Agente, ou A2A. Nesse modelo, o workflow controla o caminho de execucao, enquanto o A2A padroniza descoberta, comunicacao e delegacao entre agentes.

Use esse padrao quando um fluxo precisar chamar especialistas externos, como um agente de titulos, um agente de estrutura, um agente de analise ou um agente de aprovacao. O workflow pode armazenar as respostas em variaveis, aplicar condicoes com Power Fx e decidir se continua, chama outro agente ou escala para revisao humana.

## Power Fx

Power Fx pode ser usado para manipular dados, avaliar condicoes e controlar o fluxo.

Usos comuns:

- Comparar valores de variaveis.
- Validar campos obrigatorios.
- Converter ou concatenar textos.
- Filtrar listas.
- Calcular prioridade.
- Definir condicoes de roteamento.

Power Fx e uma linguagem low-code semelhante ao Excel. Em fluxos de trabalho, ela funciona como a cola entre nos, variaveis, condicoes, loops e saidas de agentes.

### Variaveis em formulas

Formulas podem referenciar:

- Variaveis do sistema: informacoes contextuais do fluxo ou da conversa, como atividade atual, ultima mensagem ou usuario.
- Variaveis locais: dados capturados ou criados durante a execucao, como entrada do usuario, saida de agente ou lista de itens.

Exemplos:

```text
Upper(Local.Input)
```

```text
Local.Confidence > 0.8
```

```text
Sum(Local.ItemList, Amount)
```

### Condicoes

Use Power Fx em nos `If/Else` para criar pontos de decisao.

Exemplos:

```text
Local.Confidence > 0.8
```

```text
Local.Category = "billing"
```

```text
Local.Priority = "high" And Local.RequiresHumanReview = true
```

### Loops

Nos `For Each` usam Power Fx para iterar sobre colecoes. Isso permite processar listas sem duplicar nos.

Exemplos:

- Processar varios tickets.
- Avaliar varias historias de usuario.
- Gerar casos de teste para uma lista de requisitos.
- Validar varias evidencias.

### Formulas uteis

| Proposito | Formula | Observacao |
| --- | --- | --- |
| Converter para maiusculas | `Upper(Local.Input)` | Transforma texto em letras maiusculas |
| Converter para minusculas | `Lower(Local.Input)` | Transforma texto em letras minusculas |
| Obter tamanho do texto | `Len(Local.Input)` | Retorna numero de caracteres |
| Verificacao condicional | `Local.Confidence > 0.8` | Retorna verdadeiro ou falso |
| If/Else | `If(Local.Confidence > 0.8, "Proceed", "Escalate")` | Escolhe valor conforme condicao |
| Somar numeros | `Sum([10, 20, 30])` | Soma valores de uma lista |
| Somar coluna | `Sum(Local.ItemList, Amount)` | Soma a propriedade `Amount` de cada item |
| Contar itens | `Count(Local.ItemList)` | Retorna quantidade de itens |
| Verificar branco | `IsBlank(Local.Input)` | Retorna true se vazio |
| Verificar lista vazia | `IsEmpty(Local.ItemList)` | Retorna true se nao houver registros |
| Iterar itens | `ForAll(Local.ItemList, Upper(Name))` | Aplica formula a cada item |
| Concatenar texto | `Concatenate(Local.FirstName, " ", Local.LastName)` | Une cadeias de texto |

Power Fx permite criar processos dinamicos e orientados por dados sem transformar o fluxo em codigo complexo.

Referencia: [documentacao do Power Fx](https://learn.microsoft.com/pt-br/power-platform/power-fx/overview).

## Aplicacao para QA

Para Engenharia de QA, fluxos de trabalho podem orquestrar agentes especializados:

- Agente de triagem de requisito: identifica tipo, escopo e lacunas.
- Agente de riscos: avalia impacto e regressao.
- Agente de casos de teste: gera cenarios e casos detalhados.
- Agente de automacao: sugere nivel de teste e prioridade.
- Revisao humana: valida casos criticos antes de uso oficial.

Exemplo de fluxo:

1. Receber historia de usuario.
2. Agente de triagem identifica modulo, risco e ambiguidades.
3. Se houver ambiguidades, solicitar esclarecimento humano.
4. Agente de riscos gera riscos de qualidade.
5. Agente de casos de teste cria cenarios.
6. Agente de automacao sugere cobertura automatizada.
7. Consolidar plano de teste final.

## Boas praticas

- Comece com um fluxo pequeno e observavel.
- Use saidas estruturadas para decisoes.
- Defina thresholds de confianca.
- Inclua humano no loop para casos sensiveis.
- Registre resultados intermediarios para depuracao.
- Teste caminhos felizes, negativos, ambiguos e de baixa confianca.
- Evite automatizar decisoes irreversiveis sem aprovacao.

## Manutencao de fluxos

Criar um fluxo de trabalho e apenas o primeiro passo. Fluxos reais evoluem conforme processos, modelos, ferramentas e necessidades de negocio mudam.

### Visual e YAML

Fluxos de trabalho no Foundry podem ser representados de duas formas:

- Visual: melhor para entender o desenho, rastrear caminhos de execucao e colaborar com pessoas menos tecnicas.
- YAML: melhor para configuracao avancada, revisao textual, controle de versao e integracao com codigo-fonte.

Alteracoes em uma representacao podem ser refletidas na outra, mantendo flexibilidade sem perder consistencia.

### Controle de versao

Ao salvar um fluxo, o Foundry pode criar uma nova versao imutavel.

Beneficios:

- Revisar versoes anteriores.
- Comparar mudancas.
- Reverter para uma versao estavel.
- Entender quem alterou o fluxo e por que.
- Reduzir risco ao experimentar melhorias.

### Anotacoes

Use anotacoes em nos ou secoes para explicar:

- Decisoes de design.
- Uso de variaveis.
- Motivo de thresholds.
- Casos em que humano no loop e necessario.
- Dependencias de ferramentas ou agentes.

Anotacoes ajudam futuros mantenedores a entender o fluxo sem reconstruir todo o raciocinio.

### Refinamento continuo

Praticas recomendadas:

- Revisar nos nao utilizados ou redundantes.
- Garantir tratamento consistente de saidas estruturadas.
- Documentar decisoes e logica com anotacoes.
- Usar historico de versoes para validar mudancas.
- Testar novamente caminhos principais apos cada alteracao.
- Monitorar falhas, gargalos e pontos de baixa confianca.

Combinando designer visual, YAML, versoes e documentacao clara, os fluxos ficam mais robustos, compreensiveis e prontos para uso empresarial.

## Usar fluxos no codigo

Depois de projetar e testar um fluxo no designer visual, voce pode integra-lo a aplicacoes usando o SDK de Projetos de IA do Azure. Isso permite incorporar automacao baseada em fluxo em aplicacoes web, APIs, servicos de backend, jobs e testes automatizados.

Fluxos sao criados no portal do Foundry, que gera a definicao YAML subjacente. Depois que o fluxo e salvo no projeto, ele pode ser invocado pelo nome. Voce tambem pode baixar o YAML do portal e incluir a definicao na base de codigo.

### Invocar um fluxo existente

Exemplo conceitual:

```python
# Reference a workflow created in the Foundry portal
workflow_name = "triage-workflow"

# Create a conversation context for the workflow
conversation = openai_client.conversations.create()

# Execute the workflow, passing input to drive the workflow logic
stream = openai_client.responses.create(
    conversation=conversation.id,
    extra_body={"agent": {"name": workflow_name, "type": "agent_reference"}},
    input="Users can't reset their password from the mobile app.",
    stream=True,
)
```

O parametro `input` pode conter:

- Uma pergunta do usuario.
- Uma descricao de ticket para classificacao e roteamento.
- Um conteudo de dados que dispara processamento.
- Uma string vazia para iniciar o fluxo sem entrada especifica.

### Processar eventos

Com streaming habilitado, a aplicacao recebe eventos enquanto o fluxo executa.

```python
for event in stream:
    if event.type == "response.completed":
        print("Workflow completed:")
        for message in event.response.output:
            if message.content:
                for content_item in message.content:
                    if content_item.type == "output_text":
                        print(content_item.text)

    if (
        event.type == "response.output_item.done"
        and event.item.type == ItemType.WORKFLOW_ACTION
    ):
        print(f"Action '{event.item.action_id}' completed with status: {event.item.status}")
```

Eventos comuns:

| Evento | Descricao |
| --- | --- |
| `response.completed` | O fluxo terminou e retornou resposta final |
| `response.output_item.done` | Um item de saida ou acao de fluxo foi concluido |

Monitorar eventos permite exibir progresso em tempo real, capturar saidas intermediarias ou disparar acoes externas conforme o estado do fluxo.

Para fluxos com humano no loop, a aplicacao pode precisar lidar com pausas. Nesses casos, envie mensagens adicionais para a mesma conversa para fornecer a entrada solicitada e retomar a execucao.

### Cenarios de integracao

| Cenario | Beneficio |
| --- | --- |
| Aplicacoes web | Inserir fluxos orientados por IA em interfaces de usuario |
| APIs e microsservicos | Expor capacidades de workflow por endpoints REST |
| Processamento em lote | Invocar fluxos para operacoes em massa |
| Teste e validacao | Automatizar testes de workflows em CI/CD |
| Interfaces customizadas | Criar UIs adaptadas ao caso de uso do fluxo |

Combinar o designer visual do Foundry com integracao por codigo permite criar solucoes orientadas por IA que se encaixam melhor na arquitetura existente.

## Objetivos de aprendizagem

Ao estudar fluxos de trabalho de agentes, voce deve conseguir:

- Explicar como nos, variaveis e saidas controlam caminhos de execucao.
- Usar saidas estruturadas e condicoes para rotear solicitacoes.
- Implementar loops For-Each para processar varias entradas.
- Aplicar humano no loop para baixa confianca e incerteza.
- Usar expressoes Power Fx para manipular dados e controlar fluxo.

## Resumo do modulo

Fluxos de trabalho controlados por agente no Microsoft Foundry fornecem uma forma estruturada de orquestrar raciocinio de IA, logica de controle, transformacao de dados e interacao com usuarios.

Neste modulo, os pontos principais foram:

- Fluxos de trabalho sao compostos por nos conectados.
- Agentes podem classificar, raciocinar, recomendar e gerar respostas.
- Saidas estruturadas tornam decisoes mais previsiveis.
- Variaveis carregam dados entre etapas.
- Condicoes direcionam roteamento, escalonamento e continuidade.
- Power Fx atua como uma camada low-code para transformar dados, avaliar condicoes e iterar listas.
- Loops permitem processar varios itens sem duplicar logica.
- Humano no loop aumenta controle em casos sensiveis ou de baixa confianca.
- YAML, versoes e anotacoes ajudam na manutencao.

Com esses conceitos, voce pode projetar fluxos que integram agentes, logica, entrada humana e dados em sistemas coerentes e manteniveis.

Referencia: [Create a workflow](https://learn.microsoft.com/pt-br/azure/ai-foundry/agents/concepts/workflow).
