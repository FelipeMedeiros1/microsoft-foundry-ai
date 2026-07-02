# Microsoft Agent Framework

Agentes de IA usam modelos generativos para interpretar dados, tomar decisoes e concluir tarefas com pouca intervencao humana. Eles ajudam a automatizar processos de negocio que seriam dificeis de modelar apenas com programas tradicionais.

O Microsoft Agent Framework e um SDK open source para criar agentes e integrar modelos de IA a aplicacoes. Ele oferece uma forma consistente de trabalhar com diferentes tipos de agentes e provedores, incluindo:

- Microsoft Foundry
- Azure OpenAI
- OpenAI
- Microsoft Copilot Studio
- Agentes Anthropic

Este guia foca em Microsoft Foundry Agents, que usam o Microsoft Foundry Agent Service para oferecer recursos empresariais gerenciados.

O framework foi projetado para ajudar desenvolvedores a criar agentes que processam entradas do usuario, tomam decisoes e executam tarefas de forma autonoma combinando modelos de linguagem grandes com logica de programacao tradicional.

## Exercicio pratico

Objetivo: desenvolver um agente de IA do Azure com o SDK do Microsoft Agent Framework.

Cenario do exercicio:

- Criar um agente que gera um email de declaracao de despesas.

Atividades do exercicio:

- Configurar acesso a um projeto do Microsoft Foundry.
- Criar o agente usando o SDK do Microsoft Agent Framework.
- Definir instrucoes do agente.
- Adicionar ferramentas ou funcoes quando necessario.
- Criar uma sessao de conversa.
- Testar a geracao do email de despesas.

Pre-requisito:

- Uma assinatura do Microsoft Azure.

Observacao:

- Se for executar localmente, pode ser necessario configurar dependencias de desenvolvimento. O guia de instalacao do modulo pode incluir software usado em outros exercicios alem deste.

## Foundry Agent Service

O Microsoft Foundry Agent Service e um servico gerenciado para criar, implantar e escalar agentes de IA com seguranca.

Com ele, desenvolvedores nao precisam gerenciar diretamente:

- Computacao subjacente.
- Armazenamento.
- Infraestrutura de execucao.
- Escalabilidade do agente.

O Agent Framework permite criar agentes no Foundry Agent Service com menos codigo, aproveitando linguagem natural, ferramentas internas e extensoes por funcoes.

## Por que usar o Agent Framework

O Foundry Agent Service ja fornece uma base forte para criar agentes. O Microsoft Agent Framework adiciona flexibilidade quando a solucao precisa crescer em complexidade.

Use o Agent Framework quando precisar:

- Criar agentes por codigo.
- Padronizar implementacoes em varios provedores.
- Reutilizar padroes de agente.
- Integrar agentes diretamente em aplicacoes.
- Adicionar ferramentas e funcoes customizadas.
- Coordenar solucoes multiagente.
- Evoluir para orquestracao de workflows.
- Combinar interacao entre agentes e humanos.
- Trocar provedores de IA com menor impacto no codigo.

Se o projeto envolve apenas um agente declarativo simples, o portal e os arquivos YAML podem ser suficientes. Se a solucao exige automacao por codigo, testes, CI/CD ou varios tipos de agentes, o framework tende a ser mais adequado.

## Componentes principais

O Microsoft Agent Framework fornece componentes que podem ser usados individualmente ou combinados.

### Agentes

Agentes oferecem uma interface consistente para criar experiencias com IA. Eles podem suportar:

- Chamadas de funcao.
- Conversas de varios turnos.
- Historico de chat.
- Ferramentas fornecidas pelo servico.
- Saidas estruturadas.
- Respostas em streaming.
- Orquestracao de varios agentes.

### Clientes e provedores de chat

Clientes de chat oferecem abstracoes para conectar diferentes servicos de IA por uma interface comum. A abstracao `BaseChatClient` ajuda a alternar provedores sem reescrever a logica central do agente.

Exemplos de provedores:

- Azure OpenAI
- OpenAI
- Anthropic
- Microsoft Copilot
- Microsoft Foundry

A abstracao `BaseAgent` ajuda a manter uma interface unificada entre diferentes tipos de agente.

### Ferramentas de funcao

Ferramentas de funcao encapsulam funcoes customizadas para estender capacidades do agente. O agente pode invocar essas funcoes automaticamente quando precisar consultar APIs, executar logica de negocio ou interagir com sistemas externos.

### Ferramentas internas

Ferramentas internas podem incluir:

- Code Interpreter para executar Python.
- File Search para analisar documentos.
- Web Search para acessar informacoes da internet.

### Gerenciamento de conversa

O framework usa mensagens estruturadas com papeis como:

- `USER`
- `ASSISTANT`
- `SYSTEM`
- `TOOL`

A classe `AgentSession` permite manter contexto persistente entre interacoes.

### Orquestracao de workflows

O framework pode apoiar padroes de colaboracao multiagente, como:

- Fluxos sequenciais.
- Execucao paralela.
- Chat em grupo.
- Handoff entre agentes especializados.
- Entrada humana em pontos de decisao.

## Microsoft Foundry Agents

Microsoft Foundry Agents fornecem capacidades empresariais usando o Microsoft Foundry Agent Service.

Beneficios principais:

- Recursos de nivel empresarial em ambientes Azure.
- Suporte a Code Interpreter, ferramentas de funcao e MCP.
- Invocacao automatica de ferramentas.
- Integracao com Azure AI Search, Azure Functions e outros servicos Azure.
- Gerenciamento de threads e conversas persistentes.
- Autenticacao, RBAC e integracao segura com recursos corporativos.

Ao combinar Foundry Agents com o Agent Framework, voce ganha a infraestrutura gerenciada do Foundry e a flexibilidade de desenvolvimento do SDK.

## Criar um agente de IA do Azure

Um Microsoft Foundry Agent e um agente especializado no Microsoft Agent Framework. Ele fornece recursos de conversa empresariais, integracao com ferramentas e gerenciamento seguro de historico usando threads.

O Foundry Agent lida automaticamente com chamadas de ferramenta. Isso evita que voce precise analisar respostas do modelo e invocar funcoes manualmente.

Fluxo geral:

1. Criar um projeto no Microsoft Foundry.
2. Adicionar a cadeia de conexao ou endpoint do projeto ao codigo da aplicacao.
3. Configurar autenticacao, por exemplo com `AzureCliCredential`.
4. Conectar ao projeto com `AzureOpenAIResponsesClient`.
5. Criar uma instancia de `Agent` com cliente, instrucoes e ferramentas.
6. Criar uma `AgentSession` para conversar com o agente.
7. Enviar mensagens e processar respostas.

## Componentes para criar agentes

### AzureOpenAIResponsesClient

Gerencia a conexao com o projeto do Microsoft Foundry. Ele fornece acesso aos servicos e modelos associados ao projeto, com autenticacao e seguranca empresarial.

### Agent

Classe principal do agente. Combina:

- Cliente.
- Instrucoes.
- Ferramentas.
- Configuracao de comportamento.

Com isso, cria um agente funcional capaz de conversar, raciocinar e concluir tarefas.

### AgentSession

Gerencia o historico e o estado da conversa entre usuario e agente.

Pode ser usada para:

- Criar novas conversas.
- Reutilizar conversas existentes.
- Manter contexto entre interacoes.
- Controlar threads em cenarios de conversa continua.

### Integracao de ferramentas

Funcoes personalizadas podem ser registradas como ferramentas. O agente pode chama-las automaticamente para consultar APIs, executar regras de negocio ou interagir com sistemas externos.

### Credenciais de autenticacao

O framework pode usar opcoes de identidade Azure, como:

- Azure CLI credentials.
- Service principal.
- Identidades gerenciadas.
- Outras credenciais compatíveis com Azure Identity.

### Gerenciamento de threads

Threads permitem manter contexto de conversa.

Opcoes comuns:

- Criacao automatica de threads para cenarios simples.
- Gerenciamento explicito de threads para conversas longas ou aplicacoes que precisam preservar contexto entre sessoes.

Esses componentes trabalham juntos para criar agentes de nivel empresarial com seguranca, escalabilidade, ferramentas e contexto persistente.

## Adicionar ferramentas ao agente

Ferramentas permitem que o agente use APIs e servicos existentes para executar tarefas que o modelo nao consegue realizar sozinho. No Agent Framework, isso funciona por chamada de funcao: o agente decide quando uma funcao deve ser chamada, a estrutura roteia a chamada para o codigo e devolve o resultado ao modelo.

Para que isso funcione bem, a ferramenta precisa descrever claramente:

- Finalidade.
- Parametros de entrada.
- Tipo de saida.
- Quando deve ser usada.
- Se exige aprovacao humana.

## Ferramentas internas

Microsoft Foundry Agents podem usar ferramentas internas prontas para uso:

- Code Interpreter: executa Python para calculos, analise de dados e transformacoes.
- File Search: pesquisa e analisa documentos.
- Web Search: recupera informacoes da internet.

Essas ferramentas reduzem a necessidade de criar implementacoes customizadas para tarefas comuns.

## Ferramentas de funcao personalizadas

Para criar uma ferramenta customizada, defina uma funcao Python e registre-a com o decorador `@tool` do Microsoft Agent Framework.

Conceitos importantes:

- O decorador `@tool` registra a funcao como ferramenta.
- Nome e descricao ajudam o agente a decidir quando chamar a ferramenta.
- `approval_mode` pode indicar se a chamada exige aprovacao humana.
- Type hints ajudam o framework a entender entrada e saida.
- `Annotated` e `Field` do Pydantic permitem descrever parametros com mais detalhe.

Exemplo conceitual:

```python
from typing import Annotated
from pydantic import Field

@tool(
    name="get_expense_policy",
    description="Retrieve the expense reimbursement policy for a given expense category.",
)
def get_expense_policy(
    category: Annotated[
        str,
        Field(description="Expense category, such as travel, meals, lodging, or equipment."),
    ],
) -> str:
    policies = {
        "travel": "Travel expenses require manager approval and receipts.",
        "meals": "Meals are reimbursable up to the daily allowance.",
        "lodging": "Lodging requires itemized receipts.",
    }
    return policies.get(category.lower(), "No policy found for this category.")
```

Depois, passe a ferramenta ao criar o agente:

```python
agent = Agent(
    client=client,
    instructions="You help employees understand expense policies.",
    tools=[get_expense_policy],
)
```

O usuario nao chama a funcao diretamente. Ele faz uma pergunta natural, e o agente decide se precisa usar a ferramenta.

## Multiplas ferramentas

Um agente pode receber varias ferramentas. O framework orquestra as chamadas conforme o contexto.

Exemplo:

- `get_expense_policy`
- `validate_receipt`
- `format_expense_report`
- `send_expense_email`

O agente pode combinar resultados de varias ferramentas para concluir uma tarefa maior.

## Boas praticas para ferramentas

- Escreva descricoes claras para funcoes e parametros.
- Use type hints em entradas e saidas.
- Use `Annotated` e `Field` para parametros importantes.
- Retorne dados significativos para o modelo.
- Mantenha cada ferramenta focada em uma tarefa especifica.
- Implemente tratamento de erros.
- Evite expor segredos ou dados sensiveis.
- Use aprovacao humana para acoes destrutivas, financeiras ou sensiveis.
- Teste a funcao isoladamente antes de conecta-la ao agente.

## Conceitos basicos

- `BaseAgent`: base comum para agentes, com metodos consistentes entre tipos de agente.
- `AgentSession`: gerencia contexto persistente e historico de conversa.
- Mensagens de chat: estrutura de comunicacao baseada em papeis.
- Orquestracao: coordena agentes em sequencia, paralelo, chat em grupo ou handoff.
- Multimodalidade: permite trabalhar com texto, imagens e saidas estruturadas.
- Ferramentas de funcao: adicionam capacidades customizadas com esquemas gerados a partir de funcoes.
- Autenticacao: pode usar Azure CLI, chaves de API, MSAL e RBAC conforme o provedor e o cenario.

O design permite misturar agentes, ferramentas e workflows conforme necessario. Tambem facilita alternar entre provedores, como OpenAI, Azure OpenAI, Anthropic e Foundry, sem reescrever toda a arquitetura.

## Exemplo de cenario

Imagine um agente que formata e envia emails com relatorios de despesas para funcionarios.

O agente pode:

1. Receber relatorios de despesas.
2. Extrair informacoes relevantes.
3. Validar campos obrigatorios.
4. Formatar o relatorio.
5. Identificar os destinatarios corretos.
6. Chamar uma API ou funcao para enviar email.

Ferramentas e funcoes permitem que o agente acesse APIs, recupere dados e conclua tarefas reais, nao apenas responda em texto.

## Relacao com outros recursos

### Ferramentas

O Agent Framework pode integrar funcoes de ferramenta para estender o agente.

Exemplos:

- Consultar um sistema interno.
- Buscar dados de despesas.
- Enviar email.
- Criar um ticket.
- Consultar documentos ou bases de conhecimento.

Veja tambem `docs/custom-tools.md`.

### Foundry IQ

Quando o agente precisa responder com conhecimento organizacional, ele pode se conectar a bases de conhecimento e fontes corporativas.

Veja tambem `docs/foundry-iq.md`.

### Workflows

Para solucoes multiagente, o Agent Framework pode ser combinado com orquestracao por workflows. Isso permite coordenar agentes especializados, aplicar logica condicional e incluir humano no loop.

Veja tambem `docs/agent-workflows.md`.

## Solucoes multiagente

Algumas tarefas sao grandes ou complexas demais para um unico agente. Nesses casos, uma solucao multiagente permite que agentes especializados colaborem na mesma conversa ou em uma orquestracao coordenada.

Beneficios:

- Separacao de responsabilidades.
- Especializacao por dominio.
- Maior modularidade.
- Melhor escalabilidade.
- Mais controle sobre decisoes e acoes.
- Possibilidade de incluir humano no loop em pontos criticos.

## Exemplo multiagente de DevOps

Um sistema de DevOps pode combinar quatro agentes:

- Agente de Monitoramento: ingere logs e metricas, detecta anomalias e dispara alertas.
- Agente de Analise de Causa Raiz: correlaciona anomalias com mudancas recentes e identifica possiveis causas.
- Agente de Implantacao Automatizada: aplica correcoes ou reverte mudancas interagindo com pipelines CI/CD.
- Agente de Relatorios: resume anomalias, causas, resolucoes e notifica stakeholders.

Fluxo conceitual:

1. O agente de monitoramento detecta anomalia.
2. O agente de causa raiz analisa contexto e mudancas recentes.
3. Se houver confianca suficiente, o agente de implantacao propõe correcao ou rollback.
4. Acoes sensiveis podem exigir aprovacao humana.
5. O agente de relatorios comunica o resultado.

Esse desenho reduz intervencao manual, melhora tempo de resposta e mantem comunicacao clara.

## Padroes de orquestracao

O Microsoft Agent Framework pode apoiar diferentes padroes de orquestracao:

- Sequencial: um agente passa resultado para o proximo.
- Paralelo: varios agentes analisam o mesmo problema ao mesmo tempo.
- Chat em grupo: agentes colaboram em uma conversa compartilhada.
- Handoff: um agente transfere controle para outro especialista.
- Supervisor: um agente coordenador decide quais agentes chamar.
- Humano no loop: uma pessoa revisa ou aprova decisoes criticas.

Escolha o padrao conforme risco, complexidade, necessidade de velocidade e nivel de controle.

## Orquestracao no Agent Framework

A estrutura de orquestracao do Microsoft Agent Framework permite projetar, executar e escalar fluxos de trabalho multiagente sem coordenar manualmente cada detalhe de comunicacao entre agentes.

Em vez de colocar toda a responsabilidade em um unico agente, voce combina agentes especializados com funcoes distintas. Isso permite:

- Atribuir responsabilidades diferentes a cada agente.
- Combinar resultados de varios agentes.
- Construir pipelines em varios estagios.
- Roteiar dinamicamente o controle conforme contexto ou regra.
- Criar sistemas mais flexiveis e escalaveis.

### Workflows no Agent Framework

No Agent Framework, workflows sao sequencias estruturadas de etapas usadas para concluir uma tarefa. Eles podem incluir agentes de IA e componentes logicos personalizados.

Workflows ajudam a:

- Controlar como tarefas sao executadas.
- Coordenar varios agentes.
- Salvar e retomar estado com checkpoints.
- Observar execucao e diagnosticar falhas.

### Executores

Executores sao os trabalhadores principais em um workflow. Eles recebem mensagens de entrada, executam uma acao e produzem saidas.

Um executor pode representar:

- Um agente de IA.
- Um componente logico customizado.
- Uma etapa de processamento.
- Uma chamada a sistema externo.

Exemplo: um executor analisa uma solicitacao de viagem, enquanto outro reserva voo ou hotel com base no resultado.

### Bordas

Bordas definem como mensagens fluem entre executores. Elas controlam ordem, condicoes e ramificacoes.

| Tipo de borda | Uso | Exemplo |
| --- | --- | --- |
| Direta | Conecta um executor ao proximo | Coletar entrada e depois processar reserva |
| Condicional | Executa apenas quando uma condicao e atendida | Se nao houver hotel disponivel, sugerir datas alternativas |
| Switch-case | Roteia para caminhos diferentes por categoria | Clientes VIP seguem para atendimento premium |
| Fan-out | Envia a mesma mensagem para varios executores | Verificar voos e hoteis em paralelo |
| Fan-in | Combina varias mensagens em uma etapa final | Consolidar voo e hotel em um itinerario |

### Eventos

Eventos ajudam observabilidade e depuracao.

| Evento | Descricao |
| --- | --- |
| `WorkflowStartedEvent` | Disparado quando o workflow comeca |
| `WorkflowOutputEvent` | Emitido quando o workflow produz uma saida |
| `WorkflowErrorEvent` | Ocorre quando um erro e encontrado |
| `ExecutorInvokeEvent` | Acionado quando um executor inicia processamento |
| `ExecutorCompleteEvent` | Acionado quando um executor conclui trabalho |
| `RequestInfoEvent` | Registrado quando uma solicitacao externa e realizada |

Use eventos para acompanhar progresso, erros, desempenho e comportamento dos agentes.

### Padroes com suporte

O SDK oferece padroes internos de orquestracao:

- Concorrente: envia a mesma tarefa para varios agentes ao mesmo tempo e coleta resultados. Bom para analise paralela ou decisao por conjunto.
- Sequencial: passa a saida de um agente para o proximo. Bom para pipelines e refinamento progressivo.
- Handoff: transfere controle dinamicamente entre agentes conforme contexto ou regras. Bom para escalonamento e especialistas.
- Chat em grupo: coordena conversa compartilhada entre agentes e, opcionalmente, humanos. Bom para debate, colaboracao e consenso.
- Magnetic: usa um gerente para planejar, delegar e adaptar o trabalho entre agentes especializados. Bom para problemas abertos e complexos.

#### Orquestracao concorrente

A orquestracao concorrente permite que varios agentes trabalhem na mesma tarefa ao mesmo tempo. Cada agente processa a entrada de forma independente, e os resultados podem ser combinados em uma resposta final ou mantidos separados.

Esse padrao e util quando voce quer diversidade de abordagens, velocidade ou avaliacao paralela.

Use quando:

- As tarefas podem executar ao mesmo tempo.
- Agentes especializados podem contribuir de forma independente.
- A tarefa se beneficia de perspectivas tecnicas, comerciais, criativas ou analiticas.
- Voce quer brainstorming, raciocinio de conjunto, votacao ou consenso.
- A latencia importa e executar agentes em paralelo reduz tempo de espera.

Evite quando:

- Um agente precisa depender da saida anterior de outro.
- A tarefa exige uma sequencia estrita.
- Cotas ou custos tornam execucao paralela inviavel.
- Agentes alteram os mesmos dados ou sistemas externos sem coordenacao confiavel.
- Nao ha regra clara para resolver conflitos entre respostas.
- Combinar resultados e mais complexo do que executar um fluxo sequencial.

Fluxo de implementacao conceitual:

1. Crie um cliente de chat, como `AzureOpenAIChatClient`, com credenciais adequadas.
2. Defina agentes com nomes e instrucoes especificas.
3. Use `ConcurrentBuilder` para criar o workflow concorrente.
4. Adicione agentes com `participants()`.
5. Chame `build()` para criar o workflow.
6. Execute com `run(task)`.
7. Extraia resultados dos eventos com `get_outputs()`.
8. Agregue respostas identificando autor e conteudo de cada mensagem.

Exemplo de uso:

- Um agente tecnico avalia viabilidade.
- Um agente de negocio avalia impacto.
- Um agente de risco identifica problemas.
- Um agente final consolida ou compara as respostas.

#### Orquestracao sequencial

Na orquestracao sequencial, agentes sao organizados em pipeline. Cada agente processa a tarefa em ordem, e a saida de um agente vira entrada para o proximo.

Esse padrao e ideal quando cada etapa depende da anterior e quando a ordem de execucao e conhecida antecipadamente.

Use quando:

- O processo tem varias etapas em ordem especifica.
- Cada fase adiciona informacao necessaria para a proxima.
- As etapas nao podem ser executadas em paralelo.
- O trabalho exige refinamento gradual, como rascunho, revisao e ajuste.
- Voce precisa de um fluxo previsivel e facil de depurar.

Evite quando:

- As fases podem executar em paralelo sem perda de qualidade.
- Um unico agente resolve a tarefa com eficiencia.
- Etapas iniciais podem falhar e contaminar todo o processamento seguinte.
- Agentes precisam colaborar dinamicamente.
- O fluxo exige iteracao, retorno para etapas anteriores ou roteamento dinamico.

Fluxo de implementacao conceitual:

1. Crie um cliente de chat, como `AzureOpenAIChatClient`.
2. Defina agentes com nomes e instrucoes especificas para cada etapa.
3. Use `SequentialBuilder` para criar o workflow sequencial.
4. Adicione agentes com `participants()`.
5. Chame `build()` para criar o workflow.
6. Execute com `run_stream(task)`.
7. Processe eventos do workflow.
8. Busque eventos `WorkflowOutputEvent`.
9. Extraia a conversa final com a contribuicao de cada agente.

Exemplo de uso:

- Agente 1 cria um rascunho.
- Agente 2 revisa qualidade e clareza.
- Agente 3 valida riscos ou conformidade.
- Agente 4 gera a versao final.

#### Orquestracao de chat em grupo

A orquestracao de chat em grupo modela uma conversa colaborativa entre varios agentes e, opcionalmente, um humano. Um gerente de chat controla o fluxo, decide qual agente responde em seguida e identifica quando solicitar entrada humana ou encerrar a conversa.

Esse padrao e util para simular reunioes, debates, revisoes e resolucao colaborativa de problemas.

Use quando:

- O cenario exige colaboracao espontanea ou guiada.
- Varios agentes precisam debater, revisar ou complementar ideias.
- Ha ciclos criador-verificador.
- Um humano precisa orientar ou intervir em tempo real.
- A conversa precisa ser transparente e auditavel em um unico thread.
- A tarefa se beneficia de consenso ou varias perspectivas.

Evite quando:

- Um pipeline simples resolve o problema.
- Latencia baixa e mais importante que discussao.
- O fluxo precisa ser totalmente deterministico.
- O gerente de chat nao consegue identificar claramente quando terminar.
- Ha muitos agentes, tornando o controle da conversa dificil.

Para facilitar controle, comece com tres agentes ou menos.

##### Loop criador-verificador

Um caso comum e o ciclo criador-verificador:

1. O agente criador propoe uma resposta, solucao ou conteudo.
2. O agente verificador revisa, critica e sugere ajustes.
3. O criador refina a resposta.
4. O ciclo continua ate atingir qualidade suficiente ou limite de rodadas.

Esse padrao e util para conteudo, revisao de requisitos, qualidade, seguranca e validacao tecnica.

##### Implementacao conceitual

1. Crie um cliente de chat, como `AzureOpenAIChatClient`.
2. Defina agentes com nomes e instrucoes especificas.
3. Use `GroupChatBuilder` para criar o workflow de chat em grupo.
4. Adicione participantes com `participants()`.
5. Chame `build()` para criar o workflow.
6. Execute com `run(task)`.
7. Extraia resultados com `get_outputs()`.
8. Processe mensagens agregadas por autor e conteudo.

##### Gerente de chat customizado

Voce pode customizar o comportamento estendendo `GroupChatManager`.

Use um gerente customizado para controlar:

- Como resultados sao filtrados ou resumidos.
- Como o proximo agente e selecionado.
- Quando solicitar entrada do usuario.
- Quando encerrar a conversa.

Ordem comum de decisao em cada rodada:

1. `should_request_user_input`: verifica se entrada humana e necessaria.
2. `should_terminate`: decide se a conversa deve terminar.
3. `filter_results`: resume ou processa a conversa final quando terminar.
4. `select_next_agent`: escolhe o proximo agente quando continuar.

Esse padrao oferece flexibilidade e transparencia, mas exige limites claros de rodadas, papeis e criterios de conclusao.

#### Orquestracao de entrega

A orquestracao de entrega, ou handoff, permite que agentes transfiram controle entre si conforme o contexto da tarefa ou a solicitacao do usuario. Cada agente pode entregar a conversa para outro agente mais adequado ao proximo passo.

Esse padrao e ideal quando o melhor agente nao e conhecido antecipadamente ou quando a necessidade de especializacao surge durante o processamento.

Use quando:

- A tarefa exige conhecimento ou ferramentas especializadas.
- A ordem dos agentes nao pode ser definida antes da execucao.
- O dominio correto emerge pela analise do conteudo.
- Problemas de varios dominios precisam de especialistas diferentes em sequencia.
- Existem sinais claros para decidir quando transferir e para quem.

Evite quando:

- A ordem dos agentes ja e fixa e conhecida.
- O roteamento e simples e totalmente baseado em regras.
- Erros de roteamento podem prejudicar muito a experiencia do usuario.
- Varias operacoes precisam ocorrer ao mesmo tempo.
- Ha risco de ciclos infinitos ou transferencias excessivas.

##### Implementacao conceitual

No SDK, esse padrao pode ser implementado com workflows de controle. Cada agente processa a tarefa e, com base na saida, o workflow decide qual agente chamar em seguida.

Uma abordagem comum usa saidas estruturadas e roteamento `switch-case`.

Passos:

1. Crie um cliente de chat.
2. Defina modelos Pydantic para respostas JSON estruturadas.
3. Crie classes de dados para transportar informacoes entre etapas.
4. Configure agentes com instrucoes e `response_format`.
5. Crie um executor para armazenar a entrada em estado compartilhado.
6. Crie um executor de classificacao.
7. Crie um executor de transformacao para converter JSON em objeto tipado.
8. Crie executores manipuladores para cada classificacao.
9. Defina condicoes para cada valor de roteamento.
10. Use objetos `Case` em um grupo de bordas `switch-case`.
11. Inclua sempre um caso padrao para entradas inesperadas.
12. Configure um executor terminal para produzir a saida final.

Exemplo de roteamento:

- `billing` entrega para agente financeiro.
- `api_error` entrega para agente tecnico.
- `account_access` entrega para agente de identidade.
- `unknown` entrega para humano ou agente de triagem.

Esse padrao cria sistemas adaptaveis, mas precisa de criterios claros de transferencia, limites de handoff e fallback seguro.

#### Orquestracao magnetica

A orquestracao magnetica e um padrao multiagente flexivel para tarefas complexas e abertas. Ela usa um gerente magnetico para coordenar agentes especializados conforme o contexto evolui.

O gerente magnetico:

- Mantem contexto compartilhado.
- Acompanha progresso.
- Decide qual agente deve agir em seguida.
- Divide problemas complexos em subtarefas.
- Refina planos iterativamente.
- Registra metas, submetas e plano de execucao em um livro-razao de tarefas.

Esse padrao valoriza tanto o plano e a documentacao da abordagem quanto a solucao final.

Use quando:

- O problema e complexo ou aberto.
- Nao ha caminho de solucao predeterminado.
- Varios agentes especialistas precisam moldar a solucao.
- Um plano documentado agrega valor para revisao humana.
- Agentes possuem ferramentas que interagem com sistemas externos.
- Um plano dinamico passo a passo e necessario antes da execucao.

Evite quando:

- O caminho da solucao e fixo ou deterministico.
- Nao e necessario produzir plano ou livro-razao.
- A tarefa e simples o suficiente para um padrao mais leve.
- Velocidade e mais importante que planejamento.
- O fluxo tende a entrar em ciclos sem criterios claros de parada.

##### Implementacao conceitual

1. Defina agentes especializados, como `ChatAgent`, com instrucoes e funcoes claras.
2. Configure um callback assincrono para tratar eventos.
3. Use `MagenticBuilder` para criar a orquestracao.
4. Adicione agentes como participantes.
5. Configure callback de eventos e modo de streaming.
6. Configure o gerente padrao com parametros como maximo de rodadas e limites de parada.
7. Execute com `run_stream(task)`.
8. Processe eventos, incluindo `WorkflowOutputEvent`.
9. Extraia a solucao final dos eventos do workflow.

Eventos comuns a tratar:

- Mensagens do orquestrador.
- Atualizacoes de streaming de agentes.
- Mensagens dos agentes.
- Resultado final.

Esse padrao e poderoso para pesquisa, planejamento, diagnostico complexo, arquitetura, resposta a incidentes e problemas em que o caminho de solucao precisa emergir durante a execucao.

### Fluxo unificado

Apesar dos diferentes padroes, o fluxo de desenvolvimento tende a seguir a mesma estrutura:

1. Defina agentes e descreva capacidades.
2. Escolha um padrao de orquestracao.
3. Adicione um agente gerente quando necessario.
4. Configure callbacks ou transformacoes de entrada e saida, se preciso.
5. Inicie um runtime para gerenciar a execucao.
6. Invoque a orquestracao com a tarefa.
7. Recupere resultados de forma assincrona e sem bloqueio.

Como os padroes compartilham uma interface comum, voce pode experimentar diferentes estrategias sem reescrever toda a logica dos agentes.

## Protocolo A2A

O protocolo Agente para Agente, ou A2A, fornece uma forma padronizada para agentes descobrirem uns aos outros, trocarem mensagens e coordenarem a execucao de tarefas. Ele e especialmente util quando os agentes estao em servicos remotos, equipes diferentes ou ambientes distribuidos.

Sem um protocolo comum, a integracao entre agentes tende a depender de chamadas personalizadas, contratos proprios e logica manual de roteamento. Com A2A, voce pode registrar agentes remotos, descrever suas capacidades e permitir que um agente coordenador delegue tarefas ao agente mais adequado.

### Definir um agente A2A

Antes de participar de um fluxo multiagente, um agente A2A precisa explicar o que faz, como pode ser chamado e quais formatos de entrada e saida aceita. Essa descricao torna o agente descobrivel por clientes, agentes de roteamento e outros agentes.

Dois conceitos sao centrais:

- Habilidades do agente: descrevem capacidades especificas que o agente pode executar.
- Cartao do Agente: publica identidade, endpoint, capacidades, habilidades, formatos e requisitos de autenticacao.

### Vantagens do A2A

- Colaboracao entre plataformas: agentes de diferentes fornecedores, runtimes ou equipes podem compartilhar contexto e trabalhar juntos.
- Selecao flexivel de modelo: cada agente pode usar o LLM mais adequado para sua propria tarefa.
- Autenticacao integrada: o protocolo inclui uma estrutura para comunicacao segura entre agentes.
- Descoberta padronizada: agentes de roteamento podem identificar capacidades sem conhecer implementacoes internas.
- Menor acoplamento: agentes especializados evoluem separadamente, desde que mantenham contratos compativeis.

### Habilidades do agente

Uma habilidade do agente descreve uma funcao especifica que outros agentes ou clientes podem invocar. Ela funciona como uma unidade de capacidade: pequena o bastante para ser entendida e grande o bastante para representar uma tarefa util.

Elementos comuns de uma habilidade:

- ID: identificador unico da habilidade.
- Nome: nome legivel por humanos.
- Descricao: explicacao clara do que a habilidade faz.
- Marcas: palavras-chave para categorizacao e descoberta.
- Exemplos: prompts ou casos de uso que mostram a habilidade em acao.
- Modos de entrada e saida: formatos aceitos, como texto, JSON ou outros tipos de midia.

Ao definir habilidades, prefira nomes especificos e descricoes acionaveis. Por exemplo, `generate_blog_titles` e mais util para roteamento do que `write`, porque informa com mais precisao o tipo de tarefa que o agente executa.

### Cartao do Agente

O Cartao do Agente e o documento de descoberta do agente. Ele funciona como um cartao de visita digital que informa quem e o agente, onde ele esta disponivel e quais habilidades oferece.

Elementos comuns de um Cartao do Agente:

- Identidade: nome, descricao e versao do agente.
- URL de endpoint: local em que o servico A2A pode ser acessado.
- Funcionalidades: suporte a streaming, notificacoes ou outros recursos do protocolo.
- Modos padrao de entrada e saida: formatos principais que o agente manipula.
- Habilidades: lista de capacidades invocaveis.
- Autenticacao: requisitos de credenciais ou autorizacao.

Um Cartao do Agente bem definido permite que um agente de roteamento descubra recursos, escolha o agente correto e envie a solicitacao no formato esperado.

### Como a descoberta vira colaboracao

Depois que o agente publica suas habilidades e seu Cartao do Agente:

1. Um cliente ou agente de roteamento descobre o agente.
2. O roteador analisa as habilidades disponiveis.
3. A solicitacao do usuario e encaminhada para a habilidade apropriada.
4. O agente executa sua parte da tarefa.
5. A resposta volta em um formato conhecido.
6. O roteador usa esse resultado para responder ao usuario ou acionar outro agente.

### Implementar um executor de agente

O Executor do Agente e o componente que conecta o protocolo A2A a logica real do agente. Ele recebe solicitacoes, executa a tarefa usando a logica de negocio do agente e envia respostas ou eventos de volta ao cliente ou a outro agente.

Pense no executor como a ponte entre:

- Entrada padronizada do protocolo A2A.
- Contexto da solicitacao.
- Logica especifica do agente.
- Eventos ou respostas enviados ao solicitante.

A interface `AgentExecutor` normalmente manipula todas as solicitacoes recebidas pelo agente. Suas responsabilidades principais sao:

- Executar tarefas solicitadas por usuarios ou outros agentes.
- Enviar respostas completas ou parciais para o cliente.
- Publicar eventos, mensagens, atualizacoes de tarefa ou artefatos.
- Tratar cancelamento quando o agente oferecer suporte a isso.

### Operacoes principais do executor

Um executor geralmente implementa duas operacoes:

- `execute`: processa a solicitacao de entrada e gera uma resposta.
- `cancel`: tenta cancelar uma tarefa em andamento.

Na operacao `execute`, o executor usa o `RequestContext` para entender a entrada, o contexto da tarefa e os dados relevantes da chamada. Depois, ele envia resultados por meio de uma `EventQueue`, que permite comunicar mensagens, progresso, artefatos ou conclusao.

Na operacao `cancel`, o executor trata pedidos de cancelamento. Agentes simples podem nao oferecer suporte a cancelamento e devem comunicar isso de forma clara.

### Fluxo de uma solicitacao

Um fluxo simples de executor funciona assim:

1. O cliente ou agente de roteamento envia uma solicitacao ao agente A2A.
2. O runtime entrega a solicitacao ao `AgentExecutor`.
3. O executor le o `RequestContext`.
4. O executor chama a logica principal do agente.
5. A logica do agente produz uma resposta.
6. O executor encapsula a resposta como evento.
7. O executor publica o evento na `EventQueue`.
8. O mecanismo de roteamento devolve o evento ao solicitante.

Exemplo conceitual de um agente "Ola, Mundo":

```text
RequestContext -> AgentExecutor -> HelloWorldAgent -> EventQueue -> Cliente
```

Nesse caso, a classe auxiliar `HelloWorldAgent` pode conter apenas a regra de negocio, como retornar uma saudacao. O `AgentExecutor` cuida da parte de protocolo: receber a chamada, acionar a regra e devolver o resultado como evento.

Separar executor e logica de negocio facilita testes, manutencao e reutilizacao. Voce pode testar a logica do agente isoladamente e testar o executor como a camada que adapta essa logica ao protocolo A2A.

### Hospedar um servidor A2A

Depois que o agente define habilidades, Cartao do Agente e executor, ele precisa ser hospedado para ficar acessivel por HTTP. A hospedagem permite que clientes, agentes de roteamento e outros agentes descubram suas capacidades e enviem solicitacoes em tempo real.

Hospedar um agente A2A permite:

- Expor o Cartao do Agente para descoberta.
- Receber solicitacoes A2A de clientes ou outros agentes.
- Encaminhar solicitacoes para o `AgentExecutor`.
- Gerenciar o ciclo de vida de tarefas.
- Enviar respostas simples, eventos ou streaming.
- Manter interacoes com estado quando necessario.

O servidor funciona como a ponte entre a logica do agente e o mundo externo. Ele recebe chamadas HTTP, aplica o protocolo A2A e aciona o executor correto.

### Componentes do servidor A2A

Um servidor de agente A2A geralmente combina tres componentes:

- Cartao do Agente.
- Manipulador de solicitacoes.
- Aplicacao de servidor.

O Cartao do Agente descreve identidade, endpoint, habilidades, formatos de entrada e saida, recursos suportados e requisitos de autenticacao. Ele normalmente e exposto em um endpoint padrao como:

```text
/.well-known/agent-card.json
```

Esse endpoint permite que clientes e agentes de roteamento descubram o agente automaticamente. Em cenarios mais avancados, o servidor pode expor cartoes diferentes por versao ou um cartao estendido para usuarios autenticados.

O manipulador de solicitacoes recebe chamadas A2A e as roteia para as operacoes corretas do `AgentExecutor`, como `execute` ou `cancel`. Ele tambem pode usar um repositorio de tarefas para acompanhar estado, progresso, streaming, respostas anteriores e retomadas.

Mesmo agentes simples se beneficiam de um repositorio de tarefas, porque ele torna o tratamento de interacoes mais confiavel e previsivel.

A aplicacao de servidor expoe os endpoints HTTP. Em Python, um servidor A2A pode ser criado com uma estrutura Web como Starlette e executado com um servidor ASGI como Uvicorn.

### Fluxo de configuracao

Um fluxo comum para hospedar um agente A2A e:

1. Definir as habilidades do agente.
2. Criar o Cartao do Agente.
3. Implementar o `AgentExecutor`.
4. Inicializar um manipulador de solicitacoes.
5. Conectar o executor a um repositorio de tarefas.
6. Criar a aplicacao de servidor com o cartao e o manipulador.
7. Iniciar o servidor ASGI, como Uvicorn.
8. Expor o agente em uma URL acessivel.

Depois de iniciado, o agente escuta solicitacoes recebidas e responde de acordo com as habilidades publicadas no Cartao do Agente.

### Exemplo conceitual de hospedagem

Um agente "Ola, Mundo" hospedado como servidor A2A pode seguir esta estrutura:

```text
AgentSkill -> AgentCard -> AgentExecutor -> RequestHandler -> Starlette App -> Uvicorn
```

O Cartao do Agente informa que existe uma habilidade de saudacao. O cliente descobre o cartao, envia uma solicitacao para essa habilidade, o manipulador chama o executor, e o executor retorna a saudacao como evento ou mensagem.

Em agentes mais complexos, o mesmo padrao pode expor varias habilidades, streaming de respostas, autenticacao, tarefas longas e cartoes estendidos para clientes autorizados.

### Conectar-se ao agente A2A

Depois que o servidor A2A esta em execucao, um cliente pode se conectar a ele para descobrir capacidades, enviar solicitacoes e receber respostas. O cliente funciona como a ponte entre uma aplicacao, um agente de roteamento ou outro sistema e o servidor do agente.

Responsabilidades do cliente:

- Descobrir o Cartao do Agente.
- Ler metadados, endpoints, habilidades e formatos suportados.
- Inicializar a conexao com o agente remoto.
- Enviar solicitacoes para processamento.
- Receber mensagens, eventos, resultados ou objetos de tarefa.
- Interpretar respostas diretas, streaming ou respostas baseadas em tarefa.

### Fluxo de conexao do cliente

Um fluxo comum de conexao funciona assim:

1. O cliente conhece a URL base do servidor A2A.
2. O cliente recupera o Cartao do Agente no endpoint conhecido.
3. O cliente analisa habilidades, endpoints e autenticacao.
4. O cliente inicializa uma conexao usando o cartao.
5. O cliente envia uma mensagem ou tarefa.
6. O agente processa a solicitacao.
7. O cliente recebe a resposta final ou eventos incrementais.

Exemplo conceitual:

```text
Cliente -> /.well-known/agent-card.json -> AgentCard -> A2A request -> AgentExecutor -> response
```

### Tipos de solicitacao

Clientes A2A normalmente enviam dois tipos de solicitacao:

- Sem streaming: o cliente envia uma mensagem e aguarda uma resposta completa.
- Com streaming: o cliente envia uma mensagem e recebe eventos incrementais enquanto o agente processa.

Solicitacoes sem streaming sao adequadas para interacoes simples, como pedir uma saudacao, gerar um titulo curto ou obter uma classificacao imediata.

Solicitacoes com streaming sao melhores para tarefas longas, respostas extensas, processamento em etapas ou experiencias em que o usuario precisa ver progresso em tempo real.

Em ambos os casos, a solicitacao costuma incluir:

- ID unica da chamada ou tarefa.
- `role`, como `user`.
- Conteudo da mensagem.
- Dados de contexto, quando necessario.
- Metadados ou parametros da habilidade.

### Tipos de resposta

Um agente A2A pode retornar diferentes tipos de resposta:

- Mensagem direta: resposta imediata em texto ou formato estruturado.
- Evento de streaming: atualizacao parcial durante o processamento.
- Objeto de tarefa: representacao de uma tarefa em andamento.
- Artefato: arquivo, estrutura de dados ou outro resultado produzido pelo agente.
- Erro: informacao padronizada quando a solicitacao nao pode ser concluida.

Agentes simples podem retornar mensagens diretamente. Agentes mais avancados podem criar tarefas, permitir acompanhamento de status, aceitar cancelamento e processar varias solicitacoes simultaneamente.

### Boas praticas para clientes A2A

- Gere IDs unicas para cada solicitacao.
- Leia o Cartao do Agente antes de chamar habilidades.
- Valide formatos de entrada e saida esperados.
- Trate respostas diretas e respostas baseadas em tarefa.
- Prepare a interface para eventos de streaming quando suportados.
- Implemente timeout, retry e tratamento de erro.
- Respeite requisitos de autenticacao informados pelo agente.
- Registre chamadas e respostas para diagnostico.

### Exercicio: conectar-se a agentes remotos com A2A

Neste exercicio, voce desenvolve um aplicativo cliente-servidor A2A que interage com agentes remotos de IA do Azure.

Objetivo pratico:

- Definir um agente A2A com habilidades e Cartao do Agente.
- Implementar o executor do agente.
- Hospedar o agente em um servidor acessivel por HTTP.
- Criar um cliente que descobre o Cartao do Agente.
- Enviar solicitacoes para agentes remotos.
- Receber respostas diretas, eventos de streaming ou resultados baseados em tarefas.
- Entender como agentes remotos podem colaborar em um fluxo multiagente.

Prerequisito: assinatura do Azure para criar e testar os recursos necessarios.

### Resumo do modulo A2A

Neste modulo, voce aprendeu a conectar clientes Python aos Agentes de IA do Azure usando o protocolo Agente para Agente, ou A2A.

Voce viu como um servidor A2A torna um agente acessivel por HTTP e como um cliente descobre esse agente por meio do Cartao do Agente. Tambem estudou o papel do `AgentExecutor`, que recebe solicitacoes, executa a logica do agente e publica respostas ou eventos.

Os principais conceitos foram:

- Cartao do Agente para descoberta dinamica.
- Habilidades do agente para descrever capacidades invocaveis.
- Executor do agente para processar solicitacoes.
- Servidor A2A para expor endpoints HTTP.
- Cliente A2A para enviar mensagens e interpretar respostas.
- Mensagens sem streaming para respostas simples.
- Mensagens com streaming para respostas incrementais ou tarefas longas.
- Respostas baseadas em tarefa para acompanhar execucoes mais complexas.

Com esses fundamentos, voce pode criar redes de agentes flexiveis, detectaveis e distribuidas, capazes de delegar tarefas e colaborar de forma padronizada.

Use A2A quando:

- Os agentes precisam colaborar, mas nao estao todos no mesmo runtime.
- Um agente de roteamento precisa escolher entre especialistas remotos.
- A solucao exige descoberta, comunicacao e execucao padronizadas.
- Voce quer separar capacidades especializadas sem acoplar tudo em um unico agente.
- A comunicacao entre agentes precisa ser segura, auditavel e previsivel.

Evite A2A quando:

- Um unico agente resolve bem a tarefa.
- Todos os agentes ja estao em uma orquestracao local simples.
- O fluxo e fixo e pode ser modelado diretamente como workflow sequencial.
- A complexidade de agentes remotos nao agrega valor ao cenario.

### Componentes principais

- Agente de roteamento: recebe a solicitacao do usuario e decide quais agentes devem participar.
- Agentes remotos: agentes especializados expostos para descoberta e invocacao.
- Registro ou descoberta: mecanismo para localizar agentes e entender suas capacidades.
- Contratos de mensagem: formato padronizado para entrada, saida, status e erros.
- Execucao coordenada: passagem de contexto e resultados entre agentes ate produzir a resposta final.

### Exemplo: redator tecnico

Imagine um assistente para criacao de posts tecnicos. O usuario pede um artigo sobre um tema. Um agente de roteamento coordena dois agentes remotos:

1. O agente de roteamento recebe o pedido do usuario.
2. Ele envia o tema para um agente de titulos.
3. O agente de titulos retorna uma manchete atraente.
4. O agente de roteamento envia a manchete para um agente de estrutura.
5. O agente de estrutura cria uma outline detalhada.
6. O agente de roteamento devolve a estrutura final ao usuario.

Esse padrao permite que cada agente seja mantido, testado e evoluido separadamente, enquanto o agente de roteamento controla a experiencia final.

### Boas praticas

- Descreva capacidades dos agentes com nomes claros e instrucoes especificas.
- Defina contratos de entrada e saida previsiveis.
- Inclua autenticacao, autorizacao e limites de acesso para agentes remotos.
- Configure timeouts, retries e tratamento de falhas.
- Registre chamadas entre agentes para auditoria e diagnostico.
- Defina fallback humano ou alternativo quando um agente remoto falhar.
- Evite ciclos de delegacao infinitos entre agentes.

Em solucoes com Agentes de IA do Azure, o A2A complementa os padroes de orquestracao do Microsoft Agent Framework. Workflows e orquestradores controlam o processo; A2A padroniza como agentes remotos sao registrados, descobertos e chamados.

## Objetivos para multiagentes

Ao estudar solucoes multiagente, voce deve conseguir:

- Criar agentes com o SDK do Microsoft Agent Framework.
- Usar ferramentas e plug-ins com agentes.
- Entender padroes de orquestracao.
- Dividir problemas complexos entre agentes especializados.
- Desenvolver solucoes colaborativas de varios agentes.
- Explicar quando usar A2A para colaboracao entre agentes remotos.

## Objetivos de aprendizagem

Ao estudar o Microsoft Agent Framework, voce deve conseguir:

- Conectar-se a um projeto do Microsoft Foundry.
- Criar agentes do Microsoft Foundry por codigo.
- Configurar instrucoes, modelos e ferramentas.
- Integrar funcoes de ferramenta ao agente.
- Entender quando usar SDK em vez de apenas portal ou YAML.
- Preparar caminho para solucoes multiagente e workflows.

## Boas praticas

- Comece com um agente simples e uma ferramenta pequena.
- Use nomes claros para funcoes e parametros.
- Mantenha instrucoes especificas e testaveis.
- Evite acoes sensiveis sem confirmacao humana.
- Registre erros e resultados de ferramentas.
- Teste chamadas de ferramenta isoladamente antes de conectar ao agente.
- Separe logica de negocio da configuracao do agente.
- Use workflows quando houver varias etapas, roteamento ou revisao humana.

## Resumo

O Microsoft Agent Framework ajuda desenvolvedores a criar agentes por codigo, conectar esses agentes ao Microsoft Foundry Agent Service e estender suas capacidades com ferramentas e funcoes. Ele e especialmente util quando a solucao precisa de consistencia, flexibilidade, integracao com aplicacoes e evolucao para cenarios multiagente.

## Resumo do modulo

Neste modulo, voce aprendeu como o Microsoft Agent Framework permite criar agentes de IA por codigo. Tambem viu os principais componentes e conceitos da estrutura, incluindo agentes, clientes de chat, sessoes, mensagens, ferramentas, autenticacao e orquestracao.

Voce tambem aprendeu como ferramentas personalizadas estendem os recursos do agente, permitindo que ele interaja com APIs, servicos externos e logica de negocio.

Com esses conceitos, e possivel criar solucoes de IA mais dinamicas e adaptaveis, capazes de melhorar interacoes com usuarios e automatizar tarefas complexas.

## Resumo de orquestracao multiagente

Voce tambem explorou como projetar e gerenciar workflows de orquestracao de varios agentes usando o SDK do Microsoft Agent Framework.

Principais aprendizados:

- Sistemas multiagente oferecem escalabilidade, especializacao e resolucao colaborativa de problemas.
- A orquestracao concorrente permite execucao paralela e diversidade de perspectivas.
- A orquestracao sequencial cria pipelines previsiveis em varias etapas.
- A orquestracao de entrega transfere controle dinamicamente entre especialistas.
- A orquestracao de chat em grupo permite debate, revisao e colaboracao transparente.
- A orquestracao magnetica usa um gerente para planejar, delegar e adaptar o fluxo em problemas abertos.
- O SDK fornece uma interface unificada para definir agentes, executar orquestracoes, manipular dados estruturados e recuperar resultados de forma assincrona.

Referencia: [documentacao do SDK do Microsoft Agent Framework](https://learn.microsoft.com/pt-br/agent-framework/overview/agent-framework-overview).
