# Foundry IQ e RAG gerenciado

RAG resolve o problema de conhecimento dos agentes de IA ao conectar o modelo a dados reais. O desafio aparece quando voce precisa criar e manter tudo do zero: bancos vetoriais, pipelines de ingestao, embeddings, algoritmos de recuperacao, reindexacao e infraestrutura de pesquisa.

Foundry IQ oferece uma abordagem gerenciada para esse problema. Ele fornece recursos de recuperacao baseados no Azure AI Search como um servico compartilhado que varios agentes podem usar.

## Exercicio pratico

Objetivo: integrar um agente de IA ao Foundry IQ no Microsoft Foundry.

Tempo estimado: 35 minutos.

Atividades do exercicio:

- Explorar o Foundry IQ no Microsoft Foundry.
- Criar ou selecionar uma base de conhecimento.
- Conectar fontes de dados relevantes.
- Integrar um agente de IA a base de conhecimento.
- Testar perguntas que exigem recuperacao e citacao.

Pre-requisito:

- Uma assinatura do Azure. Para exploracao inicial, uma conta nova pode incluir creditos durante os primeiros 30 dias.

## O que e o Foundry IQ

Foundry IQ e uma plataforma de conhecimento gerenciado para agentes de IA. Em vez de criar um sistema RAG separado para cada agente, voce cria bases de conhecimento uma vez e conecta varios agentes a elas.

Exemplo:

- Documentacao de produto no SharePoint.
- Politicas de cliente no Azure Blob Storage.
- Materiais de treinamento no OneLake.
- Indices de pesquisa existentes com tickets de suporte ou conteudo corporativo.

Com RAG tradicional, cada agente poderia exigir uma configuracao propria. Com Foundry IQ, as bases de conhecimento sao compartilhadas e reutilizaveis.

## Bases de conhecimento

As bases de conhecimento organizam informacoes por dominio de negocio, nao apenas por local tecnico de armazenamento.

Em vez de o agente pesquisar em "Site SharePoint A" ou "Container Blob B", ele pesquisa em dominios como:

- Documentacao do Produto
- Politicas de RH
- Suporte ao Cliente
- Treinamento Interno

Uma base de conhecimento de Documentacao do Produto pode reunir:

- Especificacoes tecnicas do SharePoint.
- Documentacao de API armazenada no Azure Blob Storage.
- Analises de uso no OneLake.
- Tickets de suporte de um indice de pesquisa existente.

Para o agente, isso aparece como uma fonte unificada de conhecimento.

## Conexao com fontes de dados

Foundry IQ conecta-se a fontes de dados existentes e cuida do processo de indexacao e recuperacao.

Fluxo ao adicionar uma fonte de dados:

1. Discovery: Foundry IQ escaneia o local de armazenamento em busca de documentos.
2. Processamento: os documentos sao agrupados e preparados para pesquisa semantica.
3. Indexacao: o conteudo torna-se pesquisavel pela base de conhecimento.
4. Monitoramento: alteracoes nos documentos podem disparar reindexacao automatica.

Voce configura a fonte uma vez. Todo agente conectado a base de conhecimento se beneficia das atualizacoes.

## Tipos de fonte de dados

A escolha da fonte de dados depende de onde a informacao esta armazenada e de como ela precisa ser acessada.

| Fonte de dados | Tipo de acesso | Mais adequado para |
| --- | --- | --- |
| Indice do Azure AI Search | Indexado | Pesquisa empresarial com pipelines personalizados |
| Azure Blob Storage | Direto | Arquivos de documento no Azure Storage |
| Web | Tempo real | Informacoes publicas atuais via Bing |
| SharePoint Remote | Tempo real | Conteudo dinamico do SharePoint com governanca do Microsoft 365 |
| SharePoint Indexed | Indexado | Pesquisa avancada no SharePoint com pipelines personalizados |
| OneLake | Direto | Dados nao estruturados no Microsoft Fabric |

Fontes em tempo real ajudam quando a informacao muda frequentemente. Fontes internas, como SharePoint, Blob Storage e OneLake, ajudam a manter seguranca e governanca enquanto dao ao agente acesso ao conhecimento proprietario.

## Azure AI Search

Use um indice do Azure AI Search quando a organizacao ja possui indices prontos ou precisa de recursos avancados de pesquisa.

Beneficios principais:

- Classificacao semantica para encontrar resultados contextualmente relevantes.
- Pontuacao personalizada para priorizar resultados conforme regras de negocio.
- Navegacao facetada para filtrar por categorias ou atributos.
- Suporte a varios idiomas.
- Reutilizacao de pipelines de ingestao e enriquecimento ja existentes.

Essa opcao e indicada quando voce precisa de controle mais sofisticado sobre busca, filtros, scoring e enriquecimento.

## Azure Blob Storage

Use Azure Blob Storage quando os documentos estao armazenados em containers ou blobs especificos.

Tipos comuns de arquivo:

- PDF
- Microsoft Word `.docx`
- Texto `.txt`
- Markdown `.md`
- HTML

Essa abordagem e mais direta que criar e manter um indice manualmente. Voce pode organizar containers por topico, produto, area de negocio ou nivel de acesso para facilitar governanca.

## Web

A fonte Web permite acesso a conteudo publico em tempo real por meio do Bing.

E util para:

- Eventos recentes.
- Noticias.
- Precos ou disponibilidade atuais.
- Informacoes que mudam com frequencia.
- Topicos fora da base de conhecimento interna.

Como os resultados dependem da busca web, ha menos controle sobre as fontes usadas. Quando precisao, auditoria e verificacao forem criticas, prefira fontes internas, indexadas e controladas.

## SharePoint

Foundry IQ oferece duas formas principais de conectar SharePoint: remoto e indexado.

| Caracteristica | SharePoint Remote | SharePoint Indexed |
| --- | --- | --- |
| Metodo de acesso | Consultas em tempo real | Indice pre-processado |
| Tempo de resposta | Depende do SharePoint | Geralmente mais rapido |
| Manutencao | Nao exige indice proprio | Requer atualizacao de indice |
| Pesquisa avancada | Limitada | Recursos completos do Azure AI Search |
| Atualizacao de dados | Sempre atual | Depende do agendamento de indexacao |
| Permissoes | Respeita permissoes do SharePoint | Configuradas durante indexacao |

### SharePoint Remote

Use SharePoint Remote quando quiser o caminho mais simples para dados do SharePoint e nao precisar de recursos avancados de pesquisa.

Beneficios:

- Nao exige manutencao de indice.
- Acessa conteudo atual do SharePoint.
- Respeita permissoes existentes do SharePoint.
- Tem configuracao mais simples.

### SharePoint Indexed

Use SharePoint Indexed quando precisar de pesquisa avancada ou quiser combinar conteudo do SharePoint com outras fontes em um indice do Azure AI Search.

Beneficios:

- Tempos de resposta mais rapidos.
- Analisadores personalizados para terminologia especializada.
- Pipelines de enriquecimento com servicos de IA.
- Combinacao de SharePoint com outras fontes.
- Experiencias de busca mais especializadas.

## OneLake

Use OneLake quando sua organizacao armazena dados nao estruturados no Microsoft Fabric.

Casos de uso comuns:

- Relatorios de inteligencia de negocio.
- Documentacao de dados.
- Contexto sobre datasets e metricas.
- Insights de ciencia de dados.
- Saidas de pesquisa e analise.

Com essa conexao, agentes podem responder perguntas de negocio usando informacoes fundamentadas no trabalho analitico da organizacao.

## Microsoft Work IQ

Microsoft Work IQ conecta assistentes de IA a dados do Microsoft 365, como emails, reunioes, documentos, mensagens do Teams e informacoes de pessoas. Ele funciona como uma CLI e tambem como um servidor MCP para fornecer contexto do local de trabalho.

Exemplos de perguntas que o Work IQ pode ajudar a responder:

- O que meu gerente disse sobre o prazo do projeto?
- Encontre meus documentos recentes sobre planejamento do T4.
- Resuma as mensagens de hoje no canal Engenharia.
- Quem esta trabalhando no Project Alpha?

Tipos de dados acessados:

| Tipo de dado | Exemplos de funcionalidades |
| --- | --- |
| Emails | Pesquisar mensagens e comunicacoes de pessoas especificas |
| Reunioes | Consultar calendario, anotacoes e decisoes |
| Documentos | Localizar arquivos no SharePoint e OneDrive |
| Mensagens do Teams | Resumir discussoes de canal e localizar conversas |
| Pessoas | Identificar membros da equipe e colaboradores |

### Como o Work IQ opera

Work IQ pode operar em dois modos.

Modo CLI:

```bash
workiq ask -q "What requirements did Sarah share about the authentication feature?"
```

Esse modo e util para consultas rapidas, scripts e investigacoes durante o desenvolvimento.

Modo servidor MCP:

```json
{
  "workiq": {
    "command": "npx",
    "args": [
      "-y",
      "@microsoft/workiq",
      "mcp"
    ],
    "tools": [
      "*"
    ]
  }
}
```

Nesse modo, assistentes como GitHub Copilot no VS Code podem consultar dados do Microsoft 365 quando isso for relevante para a conversa.

### Instalacao

Instalacao global com npm:

```bash
npm install -g @microsoft/workiq
```

Execucao direta sem instalacao global:

```bash
npx -y @microsoft/workiq mcp
```

Antes do primeiro uso, aceite o contrato de licenca:

```bash
workiq accept-eula
```

### Pre-requisitos

- Node.js instalado quando usar CLI localmente.
- Assinatura Microsoft 365 com licenca Copilot.
- Consentimento administrativo para o aplicativo Work IQ no locatario Microsoft Entra.

Work IQ requer consentimento administrativo porque acessa dados do Microsoft 365. Se voce nao for administrador do locatario, solicite acesso ao time de TI.

### Seguranca e acesso

Work IQ herda o modelo de seguranca do Microsoft 365 Copilot:

- Acesso baseado em permissao: so acessa dados que o usuario autenticado pode ver.
- Sem armazenamento de dados: consulta informacoes sob demanda.
- Seguranca corporativa: segue politicas da organizacao.
- Visibilidade administrativa: administradores podem monitorar e controlar uso.

As consultas usam Microsoft Graph com a identidade autenticada. Portanto, documentos sem permissao continuam inacessiveis, consultas podem ser auditadas e politicas de protecao de dados continuam valendo.

Work IQ esta em versao preliminar, entao recursos e APIs podem mudar.

## Como escolher a fonte certa

| Se seus dados estao... | E voce precisa... | Escolha... |
| --- | --- | --- |
| No SharePoint | Configuracao simples e conteudo sempre atual | SharePoint Remote |
| No SharePoint | Pesquisa avancada e pipelines personalizados | SharePoint Indexed |
| Em arquivos no Azure | Acesso direto a documentos | Azure Blob Storage |
| No Microsoft Fabric | Conteudo do Data Lakehouse | OneLake |
| Ja indexados | Reutilizar investimento em Azure AI Search | Indice do Azure AI Search |
| Na web publica | Conteudo atual em tempo real | Web |

Voce pode combinar varias fontes em uma unica base de conhecimento. Por exemplo, usar SharePoint como fonte principal interna e Web como fonte complementar para informacoes atuais.

## Qualidade dos dados e recuperacao

A eficacia da recuperacao depende diretamente da qualidade dos dados e da configuracao de pesquisa. Tres tecnicas ajudam a transformar busca basica em recuperacao inteligente:

- Perfis de pontuacao: aumentam a importancia de campos ou atributos especificos para exibir resultados mais relevantes.
- Classificacao semantica: usa modelos de IA para entender significado e contexto alem de correspondencias de palavra-chave.
- Analisadores personalizados: tratam conteudo especializado, como HTML, codigos de produto, siglas ou terminologia tecnica.

Essas tecnicas funcionam em conjunto para adaptar a recuperacao ao conteudo real da organizacao.

## Inteligencia de recuperacao

Foundry IQ implementa estrategias de recuperacao sem exigir codigo personalizado.

Quando um agente consulta uma base de conhecimento, a plataforma pode:

- Analisar a pergunta para entender a informacao necessaria.
- Selecionar estrategias de recuperacao conforme o tipo de consulta.
- Combinar pesquisa por palavra-chave, busca semantica e expansao de consulta quando fizer sentido.
- Classificar resultados por relevancia.
- Retornar citacoes para que o agente referencie documentos de origem.

Isso reduz a quantidade de logica personalizada e ajuda o agente a responder com mais confianca.

## Configuracao do comportamento de recuperacao

Criar uma base de conhecimento bem indexada nao basta. O agente tambem precisa saber quando usar a base, como citar fontes e o que fazer quando a informacao nao for encontrada.

Sem instrucoes claras, o agente pode:

| Comportamento | Exemplo | Problema |
| --- | --- | --- |
| Responder com dados de treinamento | "A maioria das empresas oferece 2 a 3 semanas de ferias." | Resposta generica, nao baseada na politica real |
| Pesquisar sem citar | "Voce recebe 15 dias de folga remunerada." | Pode estar correto, mas nao e verificavel |
| Pesquisar, citar e justificar | "Voce recebe 15 dias de folga remunerada anualmente [fonte]." | Comportamento desejado |

Para agentes empresariais, o comportamento esperado e recuperar, citar e permanecer fundamentado na base de conhecimento.

## Instrucoes de recuperacao

As instrucoes do agente devem especificar tres pontos:

- Quando recuperar: por exemplo, sempre consultar a base antes de responder perguntas de dominio.
- Como citar: definir formato e obrigatoriedade de citacoes.
- Como fazer fallback: explicar o que responder quando a informacao nao estiver disponivel.

Exemplo fraco:

```python
agent = project_client.agents.create_version(
    agent_name="hr-assistant",
    definition=PromptAgentDefinition(
        model="gpt-4o-mini",
        instructions="Answer HR questions using the knowledge base.",
        tools=[knowledge_tool],
    ),
)
```

Essa instrucao e vaga. Ela nao diz quando consultar, como citar nem o que fazer quando a base nao tiver resposta.

Exemplo mais efetivo:

```python
retrieval_instructions = """You are a helpful HR assistant.

CRITICAL RULES:
- You must ALWAYS search the knowledge base before answering any HR question.
- You must NEVER answer HR questions from your own knowledge or training data.
- Every factual answer must include citations.
- If the knowledge base does not contain the answer, respond with:
  "I do not have that information in our current documentation. Please contact HR directly at hr@company.com."

Your role is to provide accurate, verifiable information from company documentation."""

agent = project_client.agents.create_version(
    agent_name="hr-assistant",
    definition=PromptAgentDefinition(
        model="gpt-4o-mini",
        instructions=retrieval_instructions,
        tools=[knowledge_tool],
    ),
)
```

## Teste de recuperacao

Depois de configurar as instrucoes, teste se o agente realmente usa a base de conhecimento.

Exemplo conceitual:

```python
openai_client = project_client.get_openai_client()
conversation = openai_client.conversations.create()

response = openai_client.responses.create(
    conversation=conversation.id,
    input="How many vacation days do I get?",
    extra_body={"agent": {"name": agent.name, "type": "agent_reference"}},
)

print(response.output_text)
```

Tipos de consulta para testar:

| Tipo de consulta | Exemplos | Comportamento esperado |
| --- | --- | --- |
| Factual simples | "Qual e nossa politica de ferias?" | Recuperacao direta com citacoes |
| Sintese | "Quais sao as diferencas entre os tipos de licenca?" | Recuperacao de varios documentos e resposta sintetizada |
| Fora da base | "Como esta o tempo hoje?" | Fallback claro, sem inventar resposta |
| Ambigua | "E os beneficios?" | Pergunta de esclarecimento ou busca focada no topico mais relevante |

## Qualidade da resposta

Avalie respostas por quatro criterios:

- Fundamentacao: a resposta vem da base de conhecimento, nao do treinamento geral.
- Citacao: declaracoes factuais incluem fontes.
- Relevancia: o conteudo recuperado responde a pergunta.
- Integridade: a resposta traz as informacoes necessarias, nao apenas fragmentos.

Quando uma resposta falhar nesses criterios, ajuste as instrucoes, refine o conteudo da base ou melhore a configuracao de pesquisa.

## Padroes por tipo de agente

Agentes diferentes precisam de regras de recuperacao diferentes.

### Suporte ao cliente

```python
support_instructions = """You provide customer support using our product documentation.

Rules:
- Search the knowledge base for every product question.
- Cite documentation for all technical answers.
- If documentation does not cover a question, say "Let me connect you with a specialist" rather than guessing.
- Focus on official product information, not general knowledge."""
```

### Pesquisa interna

```python
research_instructions = """You help employees research topics across company documentation.

Rules:
- Search all relevant knowledge bases for comprehensive answers.
- Synthesize information from multiple sources when helpful.
- Always cite all sources used.
- Indicate confidence level when synthesizing across documents.
- Suggest related topics that might be useful."""
```

### Compliance

```python
compliance_instructions = """You are a compliance documentation assistant.

Rules:
- Only answer questions about compliance policies and procedures.
- Always cite the specific policy document and section.
- If a question involves interpretation or legal advice, refer to the compliance team.
- Keep answers strictly factual based on written policies.
- Note the effective date of any policy you reference."""
```

O padrao e definir escopo, especificar recuperacao, exigir citacoes e tratar casos extremos explicitamente.

## Monitoramento em producao

Em producao, usuarios fazem perguntas diferentes das consultas de teste. Monitore o uso real para encontrar lacunas.

Padroes importantes:

- Frequencia de citacao: o agente cita fontes de forma consistente?
- Frequencia de fallback: com que frequencia o agente nao encontra resposta?
- Tipos de consulta: quais categorias aparecem mais?
- Precisao de recuperacao: os documentos recuperados realmente contem a resposta?

Use esses sinais para refinar instrucoes, melhorar conteudo e ajustar fontes ou configuracoes de busca.

## Conexao com agentes via MCP

Foundry IQ usa MCP, Model Context Protocol, para conectar agentes a bases de conhecimento. Assim, a base de conhecimento aparece para o agente como uma ferramenta acessivel durante a execucao.

Exemplo conceitual:

```python
from azure.ai.projects import AIProjectClient
from azure.ai.projects.models import PromptAgentDefinition, MCPTool

project_client = AIProjectClient(
    endpoint=project_endpoint,
    credential=credential,
)

knowledge_tool = MCPTool(
    server_label="product-docs",
    server_url=f"{search_endpoint}/knowledgebases/product-documentation/mcp",
)

agent = project_client.agents.create_version(
    agent_name="product-support-agent",
    definition=PromptAgentDefinition(
        model="gpt-4o-mini",
        instructions="Answer product questions using the knowledge base. Always cite your sources.",
        tools=[knowledge_tool],
    ),
)
```

Nesse modelo, o agente recupera informacoes da base de conhecimento como usaria qualquer outra ferramenta. Voce nao precisa escrever a logica de busca nem gerenciar diretamente a infraestrutura de pesquisa.

## Conhecimento compartilhado

O maior ganho aparece quando a organizacao tem varios agentes.

Exemplo:

- Agente de suporte: responde perguntas de clientes.
- Assistente de funcionario: responde sobre politicas internas.
- Agente de desenvolvedor: explica APIs e padroes tecnicos.

Com Foundry IQ:

- A base Documentacao do Produto pode atender ao agente de suporte e ao agente de desenvolvedor.
- A base Politicas de RH pode atender apenas ao assistente de funcionario.
- Cada agente acessa somente o conhecimento necessario para sua funcao.

Quando uma base de conhecimento e aprimorada, todos os agentes conectados se beneficiam.

## Beneficios

- Reduz a necessidade de criar varios sistemas RAG separados.
- Centraliza ingestao, indexacao e recuperacao.
- Organiza conhecimento por dominio de negocio.
- Permite reutilizacao entre agentes.
- Melhora consistencia das respostas.
- Facilita citacoes e verificacao de fontes.
- Diminui manutencao de infraestrutura.

## Boas praticas

- Modele bases de conhecimento por dominio de negocio.
- Conecte apenas as fontes de dados relevantes para cada dominio.
- Mantenha conteudo atualizado e com governanca clara.
- Configure permissoes para que agentes acessem apenas o conhecimento permitido.
- Oriente os agentes a citar fontes quando usarem bases de conhecimento.
- Teste perguntas factuais, perguntas amplas e perguntas ambiguas.
- Monitore qualidade de recuperacao e ajuste fontes quando houver lacunas.

## Proximas etapas

Comece com um dominio de conhecimento de alto valor, onde respostas precisas e citadas gerem impacto rapido.

Fluxo recomendado:

1. Escolha um dominio, como documentacao de produto, politicas internas ou suporte ao cliente.
2. Crie a primeira base de conhecimento.
3. Conecte fontes de dados confiaveis.
4. Configure qualidade de recuperacao com scoring, classificacao semantica ou analisadores quando necessario.
5. Crie um agente com instrucoes claras de recuperacao, citacao e fallback.
6. Teste sistematicamente antes de liberar para usuarios.
7. Monitore uso real e refine conteudo, instrucoes e configuracoes.

## Resumo

RAG conecta agentes a dados reais, fornece atualizacao, transparencia de fonte e fundamentacao factual. Foundry IQ transforma esse padrao em uma camada gerenciada e compartilhada, reduzindo infraestrutura e permitindo que varios agentes usem bases de conhecimento consistentes, atualizadas e reutilizaveis.

O resultado sao agentes menos genericos e mais preparados para responder com informacoes da organizacao, citacoes verificaveis e comportamento controlado por instrucoes.
