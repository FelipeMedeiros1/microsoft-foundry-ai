# Como integrar ferramentas personalizadas

Ferramentas personalizadas permitem conectar agentes a logicas, APIs e sistemas externos que nao estao disponiveis como ferramentas internas ou de catalogo. No Microsoft Foundry Agent Service, as opcoes mais comuns sao chamada de funcao, Azure Functions, ferramentas definidas por OpenAPI e servidores MCP.

Um ponto importante: a solucao e declarativa. Voce descreve ferramentas, nomes, parametros e instrucoes; o agente decide quando chamar cada ferramenta com base no pedido do usuario.

## Exercicio pratico

Objetivo: criar um agente com ferramentas personalizadas usando codigo e conectar a definicao da ferramenta a uma funcao personalizada.

Atividades do exercicio:

- Criar um agente no codigo.
- Definir uma ferramenta personalizada.
- Conectar a ferramenta a uma funcao.
- Configurar instrucoes para orientar quando o agente deve usar a ferramenta.
- Testar se o agente chama a funcao correta a partir do prompt do usuario.

Pre-requisito:

- Uma assinatura do Azure. Para exploracao inicial, uma conta nova pode incluir creditos durante os primeiros 30 dias.

Depois do exercicio:

- Se a exploracao terminou, exclua os recursos do Azure criados para evitar custos desnecessarios.

## Quando usar ferramentas personalizadas

Use ferramentas personalizadas quando o agente precisar:

- Consultar dados de um sistema interno.
- Executar uma acao especifica em um sistema externo.
- Chamar uma API corporativa.
- Processar eventos em tempo real.
- Integrar com fluxos ja existentes em Azure Functions.
- Descobrir e usar um catalogo de ferramentas exposto por um servidor MCP.

Para agentes de QA, exemplos uteis incluem consultar bugs, buscar casos de teste, abrir defeitos, verificar status de pipelines, consultar ambientes ou recuperar evidencias de teste.

Ferramentas personalizadas tambem podem ser integradas por codigo com o Microsoft Agent Framework quando a solucao precisar de mais controle de desenvolvimento. Veja `docs/microsoft-agent-framework.md`.

## Opcao 1: chamada de funcao

A chamada de funcao permite que o agente execute funcoes predefinidas com base na entrada do usuario. Essa opcao funciona bem quando a logica pode ser representada como uma funcao com parametros claros.

Exemplo de funcao:

```python
import json

def recent_snowfall(location: str) -> str:
    """
    Fetches recent snowfall totals for a given location.
    :param location: The city name.
    :return: Snowfall details as a JSON string.
    """
    mock_snow_data = {"Seattle": "0 inches", "Denver": "2 inches"}
    snow = mock_snow_data.get(location, "Data not available.")
    return json.dumps({"location": location, "snowfall": snow})
```

Registro da ferramenta no agente:

```python
function_tool = FunctionTool(
    name="recent_snowfall",
    parameters={
        "type": "object",
        "properties": {
            "location": {
                "type": "string",
                "description": "The city name to check snowfall for."
            },
        },
        "required": ["location"],
        "additionalProperties": False,
    },
    description="Get recent snowfall totals for a given location.",
    strict=True,
)

tools: list[Tool] = [function_tool]

agent = project_client.agents.create_version(
    name="snowfall-agent",
    definition=PromptAgentDefinition(
        model="gpt-4.1",
        instructions="You are a weather assistant tracking snowfall. Use the provided functions to answer questions.",
        tools=tools,
    ),
)
```

Boas praticas:

- Use nomes de funcao claros e orientados a acao.
- Descreva bem cada parametro.
- Use `strict=True` quando quiser reduzir chamadas com argumentos inesperados.
- Retorne dados estruturados, como JSON, quando possivel.
- Evite funcoes com efeitos destrutivos sem confirmacao humana.

## Opcao 2: Azure Functions

Azure Functions fornece computacao sem servidor para executar logica em resposta a eventos, solicitacoes HTTP ou mensagens de fila. E uma boa opcao quando a empresa ja possui funcoes implantadas ou quando a ferramenta precisa escalar de forma independente.

Exemplo conceitual com filas de armazenamento:

```python
tool = AzureFunctionTool(
    azure_function=AzureFunctionDefinition(
        input_binding=AzureFunctionBinding(
            storage_queue=AzureFunctionStorageQueue(
                queue_name="STORAGE_INPUT_QUEUE_NAME",
                queue_service_endpoint="STORAGE_QUEUE_SERVICE_ENDPOINT",
            )
        ),
        output_binding=AzureFunctionBinding(
            storage_queue=AzureFunctionStorageQueue(
                queue_name="STORAGE_OUTPUT_QUEUE_NAME",
                queue_service_endpoint="STORAGE_QUEUE_SERVICE_ENDPOINT",
            )
        ),
        function=AzureFunctionDefinitionFunction(
            name="queue_trigger",
            description="Get weather for a given location",
            parameters={
                "type": "object",
                "properties": {
                    "location": {
                        "type": "string",
                        "description": "location to determine weather for"
                    }
                },
            },
        ),
    )
)

agent = project_client.agents.create_version(
    agent_name="MyAgent",
    definition=PromptAgentDefinition(
        model="gpt-4.1",
        instructions="You are a helpful weather assistant. Use the provided Azure Function to get weather information for a location when needed.",
        tools=[tool],
    ),
)
```

Substitua os placeholders de fila e endpoint pelos valores reais do ambiente Azure.

Boas praticas:

- Use filas separadas para entrada e saida quando o processamento for assincrono.
- Defina timeout e tratamento de erro na funcao.
- Monitore execucoes, falhas e tempo de resposta.
- Garanta que a identidade do agente tenha permissao para acessar a fila e a funcao.
- Evite expor segredos em parametros ou respostas.

## Opcao 3: OpenAPI

Ferramentas OpenAPI permitem que o agente interaja com APIs externas a partir de uma especificacao padronizada. O Foundry Agent Service usa ferramentas especificadas em OpenAPI 3.0.

Tipos de autenticacao comuns:

- Anonima
- Chave de API
- Identidade gerenciada

Exemplo de especificacao `weather_openapi.json`:

```json
{
  "openapi": "3.1.0",
  "info": {
    "title": "get weather data",
    "description": "Retrieves current weather data for a location based on wttr.in.",
    "version": "v1.0.0"
  },
  "servers": [
    {
      "url": "https://wttr.in"
    }
  ],
  "auth": [],
  "paths": {
    "/{location}": {
      "get": {
        "description": "Get weather information for a specific location",
        "operationId": "GetCurrentWeather",
        "parameters": [
          {
            "name": "location",
            "in": "path",
            "description": "City or location to retrieve the weather for",
            "required": true,
            "schema": {
              "type": "string"
            }
          },
          {
            "name": "format",
            "in": "query",
            "description": "Always use j1 value for this parameter",
            "required": true,
            "schema": {
              "type": "string",
              "default": "j1"
            }
          }
        ],
        "responses": {
          "200": {
            "description": "Successful response",
            "content": {
              "text/plain": {
                "schema": {
                  "type": "string"
                }
              }
            }
          },
          "404": {
            "description": "Location not found"
          }
        },
        "deprecated": false
      }
    }
  },
  "components": {
    "schemes": {}
  }
}
```

Registro da ferramenta:

```python
from azure.ai.projects.models import OpenApiTool, OpenApiAnonymousAuthDetails

with open(weather_asset_file_path, "r") as f:
    openapi_weather = cast(dict[str, Any], jsonref.loads(f.read()))

openapi_tool = OpenApiTool(
    openapi=OpenApiFunctionDefinition(
        name="get_weather",
        spec=openapi_weather,
        description="Retrieve weather information for a location.",
        auth=OpenApiAnonymousAuthDetails(),
    )
)

agent = project_client.agents.create_version(
    agent_name="openapi-agent",
    definition=PromptAgentDefinition(
        model="gpt-4.1",
        instructions="You are a weather assistant. Use the API to fetch weather data.",
        tools=[openapi_tool],
    ),
)
```

Boas praticas:

- Use `operationId` claro e estavel.
- Descreva parametros com detalhes suficientes para o agente preencher corretamente.
- Defina respostas esperadas e erros comuns.
- Prefira identidade gerenciada para APIs corporativas em producao.
- Restrinja a API ao conjunto minimo de operacoes que o agente precisa usar.

## Opcao 4: MCP

MCP, ou Model Context Protocol, ajuda a conectar agentes a um catalogo de ferramentas acessiveis sob demanda. Em vez de integrar cada ferramenta manualmente no agente, voce pode expor ferramentas por meio de um servidor MCP e conectar o agente como cliente.

Essa abordagem ajuda quando o numero de ferramentas cresce, quando as integracoes mudam com frequencia ou quando varias solucoes precisam reutilizar as mesmas ferramentas.

### Exercicio pratico de MCP

Objetivo: desenvolver um aplicativo cliente-servidor MCP que registra ferramentas dinamicamente em um Agente de IA do Azure.

Atividades do exercicio:

- Criar ou configurar um servidor MCP.
- Expor ferramentas no servidor MCP.
- Criar um cliente MCP.
- Descobrir ferramentas disponiveis no servidor.
- Registrar dinamicamente essas ferramentas em um Agente de IA do Azure.
- Testar a invocacao das ferramentas pelo agente.

Pre-requisito:

- Uma assinatura do Azure. Para exploracao inicial, uma conta nova pode incluir creditos durante os primeiros 30 dias.

Componentes principais:

- Servidor MCP: expoe ferramentas, metadados e contratos de uso.
- Cliente MCP: conecta o agente ao servidor.
- Ferramentas MCP: operacoes que o agente pode descobrir e chamar quando necessario.

### Servidor MCP

O servidor MCP atua como um registro de ferramentas. Ele hospeda o catalogo que o agente pode usar e atende as definicoes de ferramentas quando o cliente solicita.

Em Python, um servidor pode ser inicializado com `FastMCP("server-name")`. A classe FastMCP usa dicas de tipo e docstrings para gerar definicoes de ferramenta automaticamente. As funcoes expostas costumam ser decoradas com `@mcp.tool`.

Como as definicoes ficam no servidor, voce pode adicionar ou atualizar ferramentas sem modificar ou reimplantar o agente, desde que o contrato continue compativel.

### Cliente MCP

O cliente MCP atua como ponte entre o servidor MCP e o Azure AI Agent Service.

Responsabilidades principais:

- Inicializar uma sessao de cliente MCP.
- Conectar ao servidor MCP.
- Descobrir ferramentas disponiveis com `session.list_tools()`.
- Gerar stubs de funcoes Python para encapsular as ferramentas.
- Registrar essas funcoes no conjunto de ferramentas do agente.

Depois disso, o agente pode chamar ferramentas MCP como se fossem funcoes nativas, sem logica codificada para cada ferramenta.

### Registro das ferramentas no agente

Uma ferramenta MCP pode ser chamada pelo cliente usando:

```python
await session.call_tool(tool_name, tool_args)
```

Para tornar isso utilizavel pelo agente, cada ferramenta descoberta deve ser encapsulada em uma funcao assincrona. Essas funcoes sao agrupadas em um `FunctionTool` e registradas no conjunto de ferramentas do agente.

Fluxo resumido:

1. O servidor MCP hospeda ferramentas decoradas com `@mcp.tool`.
2. O cliente MCP abre uma conexao com o servidor.
3. O cliente lista ferramentas com `session.list_tools()`.
4. Cada ferramenta e encapsulada em uma funcao assincrona.
5. A funcao chama `session.call_tool(tool_name, tool_args)`.
6. As funcoes sao agrupadas em `FunctionTool`.
7. O `FunctionTool` e registrado no agente.
8. O agente passa a invocar as ferramentas por linguagem natural.

### Servidores MCP remotos no Foundry

O Azure AI Agent Service tambem oferece suporte a servidores MCP remotos de forma mais direta. Nesse modelo, voce nao precisa criar manualmente uma sessao de cliente MCP nem encapsular cada ferramenta em funcoes registradas no agente.

Em vez disso, voce cria um objeto `MCPTool`, conecta esse objeto ao servidor MCP remoto e adiciona a ferramenta ao agente. Ao invocar o agente, as informacoes do servidor MCP podem ser passadas no thread, permitindo usar ferramentas diferentes de um ou mais servidores conforme a necessidade.

Para conectar um servidor MCP remoto, voce precisa:

- Um endpoint remoto de servidor MCP, como `https://api.githubcopilot.com/mcp/`.
- Um agente do Microsoft Foundry configurado para usar a ferramenta MCP.
- Credenciais, tokens ou cabecalhos exigidos pelo servidor, quando houver.

Exemplo de servidor MCP especializado: Microsoft Work IQ, que permite consultar dados do Microsoft 365 como emails, reunioes, documentos, mensagens do Teams e pessoas, respeitando permissoes do usuario e politicas da organizacao.

Parametros comuns de uma `MCPTool`:

- `server_label`: identificador unico para o servidor, como `GitHub`.
- `server_url`: URL do servidor MCP.
- `allowed_tools`: lista opcional de ferramentas que o agente pode acessar.
- `require_approval`: define se chamadas de ferramenta exigem aprovacao humana.

A ferramenta MCP tambem pode receber cabecalhos personalizados, como chaves de API, tokens OAuth ou outros headers exigidos pelo servidor. Use `update_headers` para aplicar esses valores.

Valores comuns para `require_approval`:

- `always`: exige aprovacao para cada chamada. Quando nenhum valor e informado, esse tende a ser o comportamento padrao.
- `never`: permite chamada sem aprovacao humana.

Nesse modelo, o agente invoca ferramentas automaticamente quando necessario durante a execucao. Nao e preciso chamar `session.call_tool()` diretamente.

Fluxo resumido com `MCPTool`:

1. Crie o objeto `MCPTool` com `server_label` e `server_url`.
2. Aplique headers necessarios com `update_headers`.
3. Configure `allowed_tools` se quiser limitar o escopo.
4. Configure `require_approval` conforme o risco das ferramentas.
5. Adicione o `MCPTool` a lista de ferramentas do agente.
6. Invoque o agente com o prompt do usuario.
7. O agente chama as ferramentas MCP automaticamente quando apropriado.

Quando uma ferramenta exige aprovacao, a resposta pode incluir um `mcp_approval_request`. Esse objeto indica qual ferramenta o modelo quer invocar. Para aprovar ou recusar, envie uma mensagem de acompanhamento com `mcp_approval_response`, incluindo o `approval_request_id` e o booleano `approve`.

Exemplo de cenario:

Uma empresa varejista de cosmeticos quer um assistente de inventario. O agente precisa verificar niveis de estoque, analisar tendencias recentes de vendas e recomendar acoes para a equipe. Um servidor MCP pode expor ferramentas como:

- `get_product_stock`: consulta estoque atual por produto ou categoria.
- `get_recent_sales_trends`: recupera tendencias de vendas recentes.
- `recommend_restock_actions`: sugere reposicao com base em estoque e demanda.

O agente nao precisa conhecer a implementacao interna de cada sistema. Ele usa o catalogo do servidor MCP para descobrir quais ferramentas existem, quais parametros elas aceitam e quando pode chama-las.

Boas praticas:

- Agrupe ferramentas relacionadas em servidores MCP com escopo claro.
- Use nomes de ferramentas descritivos e parametros bem documentados.
- Exponha apenas ferramentas necessarias para o agente.
- Controle autenticacao e autorizacao no servidor MCP.
- Versione contratos quando alterar parametros ou comportamento.
- Teste o servidor MCP separadamente antes de conecta-lo ao agente.
- Monitore chamadas, latencia e erros das ferramentas MCP.

## Escolha da abordagem

- Chamada de funcao: melhor para logica simples ou fortemente controlada em codigo.
- Azure Functions: melhor para processamento sem servidor, eventos e fluxos assincronos.
- OpenAPI: melhor para expor APIs REST existentes ao agente.
- MCP: melhor para criar catalogos de ferramentas reutilizaveis e padronizadas em varios agentes ou ambientes.

## Checklist de integracao

- A ferramenta tem nome claro e descricao objetiva.
- Os parametros estao documentados e usam tipos corretos.
- A autenticacao foi definida.
- A identidade do agente tem permissoes necessarias.
- Erros e timeouts foram previstos.
- A ferramenta foi testada isoladamente antes de ser conectada ao agente.
- O comportamento foi validado no Playground.
- Acoes sensiveis exigem confirmacao humana ou controles adicionais.
