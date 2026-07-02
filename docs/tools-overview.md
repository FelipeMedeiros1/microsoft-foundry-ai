# Ferramentas no Microsoft Foundry

As ferramentas permitem que agentes de IA deixem de atuar apenas como chatbots e passem a executar tarefas, consultar dados atualizados e integrar sistemas externos.

## Como o uso de ferramentas funciona

O Foundry orquestra o fluxo de uso de ferramentas automaticamente:

1. O usuario envia uma mensagem.
2. O agente analisa a necessidade.
3. O agente escolhe a ferramenta adequada.
4. A ferramenta e executada.
5. O agente processa o resultado.
6. O agente responde ao usuario.

Esse fluxo dispensa codigo extra de orquestracao para os casos suportados pela plataforma.

## Tipos de ferramentas

### Configuradas

Ferramentas internas prontas para uso, como:

- Code Interpreter
- File Search

### Catalogo

Ferramentas adicionais disponiveis para conexao no ambiente, como:

- Bing Search
- Azure AI Search
- SharePoint

### Personalizadas

Ferramentas criadas para necessidades especificas, como:

- APIs descritas com OpenAPI
- Chamadas de funcao
- Azure Functions
- MCP Servers
- Integracoes internas da organizacao

Consulte `docs/custom-tools.md` para exemplos de integracao com chamada de funcao, Azure Functions, OpenAPI e MCP.

## Principais ferramentas

### Code Interpreter

Executa Python para apoiar tarefas como:

- Calculos
- Analise de dados
- Geracao de graficos
- Tratamento de arquivos tabulares

### File Search

Permite busca em documentos internos usando repositorios de vetores. E util para cenarios de RAG com arquivos como:

- PDF
- DOCX
- TXT
- Markdown

### Bing Web Search

Consulta informacoes da internet, especialmente quando o agente precisa de dados recentes ou externos ao contexto do projeto. Tambem pode gerar citacoes automaticamente quando configurado.

### Azure AI Search

Permite busca em dados corporativos de forma estruturada e escalavel.

### Foundry IQ

Fornece RAG gerenciado por meio de bases de conhecimento compartilhadas entre agentes. Ele ajuda a conectar fontes como SharePoint, Azure Blob Storage, OneLake e indices de pesquisa existentes sem criar um sistema RAG separado para cada agente.

Consulte `docs/foundry-iq.md` para detalhes sobre bases de conhecimento, recuperacao gerenciada e conexao com agentes via MCP.

### OpenAPI

Integra APIs externas e permite que o agente execute automacoes em sistemas reais, desde que as acoes estejam bem descritas e autorizadas.

### Outras ferramentas

Outras capacidades podem ser adicionadas conforme o ambiente e as conexoes disponiveis:

- Automacao de navegador
- Uso de computador e aplicativos desktop
- Geracao de imagem
- SharePoint
- Microsoft Fabric
- Pesquisa profunda
- Comunicacao agente para agente

## MCP

MCP, ou Model Context Protocol, e um padrao para criar e expor ferramentas reutilizaveis para agentes.

Um servidor MCP fornece um catalogo de ferramentas que o agente pode acessar sob demanda. Isso reduz integracoes manuais, facilita manutencao e ajuda quando o numero de ferramentas cresce ou muda com frequencia.

Tipos comuns:

- Remoto: indicado para producao.
- Local: indicado para desenvolvimento.
- Personalizado: criado sob medida para uma necessidade especifica.

Beneficios:

- Reutilizacao
- Padrao consistente
- Integracao simples
- Acesso a ferramentas da comunidade
- Descoberta dinamica de ferramentas
- Manutencao centralizada de integracoes

Exemplo: um assistente de inventario para varejo de cosmeticos pode usar um servidor MCP para consultar estoque, analisar tendencias de vendas e gerar recomendacoes de reposicao.

## Como adicionar ferramentas

### Pelo Designer

1. Abra o agente no Foundry.
2. Acesse a area de Tools.
3. Clique em adicionar.
4. Selecione a ferramenta.
5. Configure conexoes, parametros e permissoes.
6. Salve as alteracoes.

### Pelo YAML

Exemplo conceitual:

```yaml
tools:
  - type: code_interpreter
  - type: bing_grounding
    bing_grounding:
      connection_id: "connection-id"
  - type: file_search
    file_search:
      vector_store_ids:
        - "vector-store-id"
```

Substitua os valores de exemplo pelos IDs reais do ambiente antes de aplicar a configuracao.

## Catalogo de ferramentas no VS Code

No VS Code, a aba Tool Catalog permite explorar e conectar ferramentas disponiveis no ambiente. Exemplos de ferramentas que podem aparecer no catalogo:

- Playwright
- MarkItDown
- ImageSorcery
- Notion
- Sequential Thinking
- Memory
- DuckDB
- Microsoft Clarity
- Firecrawl

O catalogo normalmente exibe botoes de conexao e fica junto das areas de modelos, agentes e ferramentas.

## Boas praticas

- Comece com ferramentas internas antes de adicionar integracoes complexas.
- Evite ferramentas desnecessarias para reduzir custo, risco e comportamento inesperado.
- Defina nas instrucoes quando cada ferramenta deve ser usada.
- Mantenha bases RAG atualizadas.
- Teste cenarios reais no Playground.
- Use aprovacao humana para acoes destrutivas, financeiras, sensiveis a privacidade ou com impacto em producao.

## Resumo

Agentes simples tendem a ser mais limitados e genericos. RAG, por meio de ferramentas como File Search, Azure AI Search e Foundry IQ, conecta agentes a dados reais do negocio. O resultado sao respostas mais precisas, confiaveis e atualizadas.

Ferramentas tambem transformam agentes em sistemas capazes de automatizar tarefas, integrar sistemas e processar dados. O melhor caminho e comecar simples, validar o comportamento e adicionar novas ferramentas apenas quando elas resolverem uma necessidade clara.
