# Testar, implantar e integrar agentes

Testar, implantar e publicar sao etapas importantes para levar um agente do desenvolvimento para o uso real. No Microsoft Foundry, esse ciclo envolve validar o comportamento no Playground, salvar ou implantar a configuracao no projeto e, quando necessario, publicar o agente como um endpoint acessivel por aplicativos externos.

## Exercicio pratico

Objetivo: criar e implantar um agente de IA usando o Microsoft Foundry Agent Service.

Atividades do exercicio:

- Criar um agente no Foundry.
- Configurar instrucoes do agente.
- Configurar ferramentas.
- Conectar o agente com a extensao do Visual Studio Code.
- Usar o agente em um aplicativo.

Pre-requisito:

- Uma assinatura do Azure. Para exploracao inicial, uma conta nova pode incluir creditos durante os primeiros 30 dias.

Depois do exercicio:

- Se a exploracao terminou, exclua os recursos do Azure criados para evitar custos desnecessarios.

## Estrategias de teste

Use o Playground do Foundry ou a extensao do Visual Studio Code para testar o agente antes de publica-lo.

Tipos de teste recomendados:

- Caminho feliz: valide solicitacoes comuns e esperadas.
- Casos-limite: use entradas ambiguas, incompletas ou incomuns.
- Limites de escopo: confirme se o agente respeita suas instrucoes e recusa ou redireciona pedidos fora do escopo.
- Conversa em varias etapas: verifique se o agente mantem o contexto entre mensagens.
- Invocacao de ferramentas: confirme se o agente escolhe as ferramentas certas e incorpora os resultados corretamente.

Registre os resultados dos testes para acompanhar melhorias e identificar regressoes.

## Implantacao no projeto Foundry

A implantacao salva a configuracao do agente no projeto do Foundry, permitindo que a equipe teste e itere no mesmo workspace.

### Pelo portal Foundry

1. Abra o agente no portal do Foundry.
2. Verifique se a configuracao e os testes estao satisfatorios.
3. Selecione Salvar na pagina do agente.
4. Confirme as configuracoes de versao e implantacao.

### Pelo Visual Studio Code

1. Abra o agente no AI Toolkit.
2. Selecione Salvar no Foundry para aplicar as alteracoes.
3. Para agentes hospedados, abra o menu de criacao nas ferramentas de desenvolvimento.
4. Selecione Implantar no Microsoft Foundry.
5. Escolha a configuracao de container e confirme.

## Publicacao em endpoint

A publicacao move o agente do workspace do projeto para um recurso gerenciado do Azure chamado aplicativo de agente. Esse aplicativo expoe um endpoint estavel e seguro para consumidores externos.

Ao publicar uma versao, o Foundry cria:

- Aplicativo do agente: recurso do Azure com URL de invocacao, politica de autenticacao e identidade propria do Microsoft Entra.
- Implantacao: instancia ativa de uma versao especifica do agente dentro do aplicativo.

A diferenca principal e o escopo:

- Implantar mantem o agente dentro do projeto.
- Publicar cria um endpoint dedicado para uso externo.

## Aplicativos de agente

Ao publicar um agente, o Foundry cria um recurso gerenciado chamado aplicativo do agente.

Esse recurso inclui:

- URL de invocacao dedicada: endpoint estavel que permanece consistente mesmo com novas versoes do agente.
- Identidade do agente: identidade propria do Microsoft Entra, separada do projeto de desenvolvimento.
- Isolamento de dados do usuario: entradas e interacoes de um usuario nao ficam disponiveis para outros usuarios.

O aplicativo do agente atua como uma camada de roteamento. Quando uma nova versao e publicada, o trafego pode ser roteado para a implantacao atualizada sem alterar o endpoint publico.

## Publicacao no Microsoft 365

Ao publicar no Microsoft 365, o agente pode aparecer no Teams e no Copilot.

Essa publicacao normalmente:

- Cria um recurso Azure Bot Service para rotear mensagens entre Microsoft 365 e o agente.
- Gera um pacote de publicacao Microsoft 365 para distribuicao.
- Registra um aplicativo no Microsoft Entra ID para autenticacao.
- Torna o agente detectavel no repositorio de agentes do Teams.

### Publicacao direta pelo portal Foundry

A abordagem mais simples e publicar diretamente pelo portal do Foundry.

O assistente de publicacao pode:

- Criar o recurso Azure Bot Service na assinatura.
- Registrar o aplicativo Microsoft Entra ID.
- Gerar o pacote de publicacao Microsoft 365.
- Preparar o agente para distribuicao.

Essa abordagem e adequada quando voce quer implantar rapidamente ou manter a logica do agente dentro do Foundry.

### Publicar do portal Foundry para Teams

Publicar um agente do portal do Foundry para Microsoft Teams e Microsoft 365 Copilot e um fluxo guiado. O portal ajuda a criar o aplicativo de agente, provisionar recursos Azure necessarios e gerar um pacote de publicacao para distribuicao.

Antes de iniciar:

- Teste o agente no Playground com entradas variadas.
- Confirme que as ferramentas configuradas funcionam corretamente.
- Verifique se as respostas estao adequadas ao caso de uso.
- Corrija problemas antes da publicacao.

Permissoes necessarias:

- Funcao Azure AI Project Manager no projeto do Foundry para publicar agentes.
- Funcao Azure AI User para invocar ou conversar com agentes publicados.
- Permissao para criar recursos na assinatura Azure.
- Permissao para registrar aplicativos no Microsoft Entra ID.

Tambem verifique se o provedor `Microsoft.BotService` esta registrado na assinatura Azure, pois a publicacao cria um recurso Azure Bot Service.

Metadados recomendados antes de publicar:

- Nome de exibicao do agente.
- Descricao breve do que o agente faz.
- Icone pequeno em PNG, 32 x 32 pixels.
- Icone grande em PNG, 192 x 192 pixels.
- Nome e contato da organizacao.
- URL da politica de privacidade.
- URL dos termos de uso.

Nao inclua segredos, chaves de API ou informacoes confidenciais nos metadados. Esses campos podem ficar visiveis para usuarios que descobrem o agente.

#### Passo a passo de publicacao

1. Abra o portal Microsoft Foundry em `https://ai.azure.com/`.
2. Navegue ate o projeto.
3. Selecione o agente que deseja publicar.
4. Revise a configuracao do agente.
5. Selecione Publicar.
6. Selecione Publicar novamente.
7. Escolha publicar para Teams e Microsoft 365 Copilot.
8. Aguarde a janela de configuracao Microsoft 365 abrir.

#### Configurar Azure Bot Service

Durante a publicacao, o portal gera automaticamente:

- ID do aplicativo.
- ID do locatario.

Anote esses valores para troubleshooting.

Na lista Azure Bot Service:

1. Selecione criar um Azure Bot Service.
2. Aguarde o provisionamento do recurso na assinatura.
3. Confirme que o recurso foi criado sem erros.

#### Completar metadados

| Campo | Descricao |
| --- | --- |
| Nome | Nome de exibicao do agente na loja do Teams |
| Descricao | Explicacao breve do que o agente faz |
| Icones | Upload dos icones PNG pequeno e grande |
| Informacoes do editor | Nome da organizacao e contato |
| Politica de privacidade | URL da politica de privacidade |
| Termos de uso | URL dos termos de servico |

#### Escolher escopo

- Escopo compartilhado: aparece em Seus agentes, fica disponivel imediatamente e e indicado para testes ou equipes pequenas.
- Escopo da organizacao: aparece em Criado pela sua organizacao, exige aprovacao do administrador e e indicado para producao.

#### Preparar e baixar o pacote

1. Selecione Preparar Agente.
2. Aguarde o empacotamento, normalmente de 1 a 2 minutos.
3. Quando estiver pronto, escolha uma das opcoes:
   - Baixar o pacote para testar localmente antes da distribuicao.
   - Continuar o fluxo de publicacao para distribuicao direta.

#### Testar pacote no Teams

Se voce baixou o pacote:

1. Abra Microsoft Teams.
2. Acesse Aplicativos.
3. Acesse Gerenciar seus aplicativos.
4. Selecione Carregar um aplicativo.
5. Escolha carregar um aplicativo personalizado.
6. Selecione o arquivo `.zip` baixado.
7. Abra o agente instalado.
8. Envie uma mensagem de teste.

Checklist de validacao:

- O agente responde as mensagens.
- O conteudo da resposta e preciso e apropriado.
- Os tempos de resposta sao aceitaveis.
- Todas as ferramentas configuradas funcionam corretamente.

#### Aprovacao de administrador

Para escopo da organizacao, um administrador precisa aprovar o agente antes que ele fique disponivel para todo o locatario.

Fluxo de aprovacao:

1. O administrador acessa o Centro de administracao do Microsoft 365 em `https://admin.cloud.microsoft/`.
2. Navega ate Agentes.
3. Seleciona Todos.
4. Abre Solicitados.
5. Encontra o agente pendente.
6. Seleciona aprovar solicitacao e ativar.

Depois da aprovacao, o agente aparece na area Built by your org ou Criado pela sua organizacao no repositorio de agentes do Teams. Politicas de aplicativos da organizacao ainda podem controlar quais usuarios conseguem acessar o agente.

#### Reatribuir permissoes apos publicacao

Quando o agente e publicado, ele recebe uma nova identidade. Se o agente usa ferramentas que acessam recursos Azure, conceda permissoes a essa identidade.

Passos:

1. No portal do Foundry, abra o agente publicado.
2. Anote as informacoes de identidade do aplicativo do agente.
3. No portal Azure, abra os recursos que o agente acessa, como Azure AI Search, Storage ou Cosmos DB.
4. Atribua as funcoes RBAC adequadas para a identidade do agente publicado.

Sem essa etapa, ferramentas que funcionavam em desenvolvimento podem falhar depois da publicacao.

### Microsoft 365 Agents Toolkit

Para cenarios mais complexos, use o Microsoft 365 Agents Toolkit para criar um aplicativo proxy que se conecta ao agente do Foundry.

Considere essa abordagem quando precisar de:

- SSO personalizado.
- Logica de middleware.
- Pipelines de implantacao para multiplos ambientes.
- Maior controle sobre empacotamento e distribuicao.
- Depuracao avancada no IDE.
- Integracao com CI/CD usando GitHub Actions ou Azure DevOps.

Esse e um topico avancado. Para a maioria dos cenarios, a publicacao direta pelo portal do Foundry e mais simples e suficiente.

#### Como funciona

Em vez de publicar diretamente do Foundry para Microsoft 365, voce cria um aplicativo proxy:

```text
Teams/Copilot -> Proxy App (Agents Toolkit) -> Foundry Agent
```

O aplicativo proxy:

- Recebe mensagens do Teams ou Copilot por meio do Azure Bot Service.
- Executa middleware personalizado, quando houver.
- Encaminha a solicitacao para o agente do Foundry.
- Retorna a resposta pelo mesmo caminho.

Essa arquitetura oferece controle sobre cada etapa do fluxo de mensagens, mas aumenta a complexidade de desenvolvimento, implantacao e operacao.

#### Quando considerar

Use o Agents Toolkit quando houver requisitos como:

- SSO diferente da configuracao padrao do Entra ID.
- Transformacao de mensagens entre Teams e agente.
- Registro em log customizado.
- Validacoes ou filtros antes de chamar o agente.
- Ambientes separados de desenvolvimento, homologacao e producao.
- Depuracao local detalhada.
- Provisionamento e implantacao por pipeline.

#### Fluxo inicial

1. Instale a extensao Microsoft 365 Agents Toolkit no Visual Studio Code.
2. Abra o painel da extensao.
3. Selecione criar novo agente ou aplicativo.
4. Escolha `Custom Engine Agent` como tipo de projeto.
5. Configure a fonte do modelo ou a conexao com o agente existente.
6. Ajuste o projeto para chamar o endpoint do agente do Foundry.
7. Configure autenticacao e credenciais.
8. Implemente middleware necessario.
9. Teste localmente com o Microsoft 365 Agents Playground.
10. Provisione recursos Azure e publique o aplicativo proxy.

#### Comparacao com publicacao direta

| Aspecto | Publicacao direta do Foundry | Proxy com Agents Toolkit |
| --- | --- | --- |
| Tempo de preparacao | Minutos | Horas a dias |
| Codigo necessario | Nenhum | Aplicativo proxy |
| Personalizacao | Limitada | Ampla |
| Resolucao de erros | Portal do Foundry | Depuracao completa no IDE |
| Mais adequado para | Implantacoes padrao | Necessidades corporativas complexas |

Reserve o Agents Toolkit para situacoes em que requisitos especificos justifiquem a complexidade adicional.

### Escopos de publicacao no Microsoft 365

| Escopo | Descricao | Mais adequado para |
| --- | --- | --- |
| Compartilhado | Disponivel sem aprovacao do administrador e aparece em Seus agentes no Teams | Testes pessoais e pequenos pilotos |
| Organizacao | Disponivel para o locatario em Criado pela sua organizacao e exige aprovacao do administrador | Implantacoes de producao |

## Outros canais de publicacao

Apesar do foco em Microsoft 365, agentes do Foundry tambem podem ser publicados ou integrados em outros canais:

- Visualizacao do aplicativo Web: interface no navegador para demonstracoes e testes com stakeholders.
- Endpoint de API estavel: API REST para aplicativos personalizados.
- Canais do Azure Bot Service: Slack, Telegram, Twilio SMS, Facebook e outros.

Essas opcoes ajudam quando os usuarios estao fora do Microsoft 365 ou quando o agente precisa ser embutido em aplicacoes customizadas.

### Publicacao pelo portal

1. No portal, selecione a versao do agente.
2. Selecione Publicar.
3. Confirme a criacao do aplicativo e da implantacao do agente.

### Publicacao pelo Visual Studio Code

1. Abra a Paleta de Comandos com `Ctrl+Shift+P`.
2. Execute `Microsoft Foundry: Implantar o Agente Hospedado`.
3. Selecione o workspace de destino.
4. Escolha a configuracao de container.
5. Confirme a implantacao.

Depois da publicacao, o agente deve aparecer na area de agentes hospedados da extensao.

## Endpoint do aplicativo agente

Agentes publicados expoem um endpoint estavel usando o protocolo Responses API:

```text
https://<foundry-resource-name>.services.ai.azure.com/api/projects/<project-name>/applications/<app-name>/protocols/openai/responses
```

A URL permanece a mesma mesmo quando novas versoes do agente sao publicadas. Isso evita quebrar integracoes existentes.

## Autenticacao e identidade

Aplicativos de agente usam Microsoft Entra ID para autenticacao. Nao ha suporte para autenticacao por chave de API em aplicativos de agente.

Pontos importantes:

- O usuario ou aplicacao chamadora precisa da funcao Azure AI User no recurso Aplicativo do Agente.
- Ao publicar, o agente recebe uma identidade Entra dedicada.
- Permissoes do projeto nao sao transferidas automaticamente para a nova identidade.
- E necessario reatribuir RBAC para todos os recursos que o agente publicado precisa usar.

Se essa reatribuicao nao for feita, ferramentas que funcionavam em desenvolvimento podem falhar depois da publicacao com erro de autorizacao.

## Pre-requisitos para publicar no Microsoft 365

Antes de publicar um agente para Microsoft 365, confirme:

- Voce tem a funcao Azure AI Project Manager no projeto do Foundry.
- O usuario chamador tem a funcao Azure AI User no escopo do aplicativo de agente.
- Existe uma assinatura Azure onde voce pode criar recursos Azure Bot Service.
- Voce tem permissao para registrar aplicativos no Microsoft Entra ID.
- O locatario Microsoft 365 permite aplicativos e bots personalizados.

## Verificacao do endpoint

Obtenha um token de acesso:

```bash
az account get-access-token --resource https://ai.azure.com
```

Chame o endpoint:

```bash
curl -X POST \
  "https://<foundry-resource-name>.services.ai.azure.com/api/projects/<project-name>/applications/<app-name>/protocols/openai/responses?api-version=2025-11-15-preview" \
  -H "Authorization: Bearer <access-token>" \
  -H "Content-Type: application/json" \
  -d '{"input":"Say hello"}'
```

Se a resposta for `403 Forbidden`, confirme se o chamador tem a funcao Azure AI User no recurso Aplicativo do Agente.

## Teste e monitoramento pos-publicacao

O Playground do Foundry e essencial durante o desenvolvimento, mas nao simula toda a experiencia publicada. Depois da publicacao, teste o agente no canal real, como Microsoft Teams.

Verifique:

- A interface do Teams renderiza respostas corretamente.
- Fluxos de autenticacao funcionam como esperado.
- Tempos de resposta sao aceitaveis em producao.
- A identidade do agente publicado tem as permissoes necessarias.
- Ferramentas configuradas continuam funcionando.

Tambem teste com varios usuarios. Pessoas diferentes fazem perguntas de formas diferentes, e isso ajuda a revelar respostas confusas, falhas de permissao e problemas de experiencia. Quando usar Teams, valide clientes desktop, web e mobile.

### Troubleshooting comum

| Problema | Possiveis causas | Acoes recomendadas |
| --- | --- | --- |
| Agente nao responde no Teams | Azure Bot Service parado, configuracao incorreta ou falha de rede | Verificar recurso Bot Service no Azure, revisar logs e confirmar pacote carregado |
| Ferramentas funcionam no Foundry, mas falham no Teams | Identidade publicada sem permissoes | Localizar identidade do agente publicado e atribuir RBAC nos recursos acessados |
| Usuarios nao encontram o agente | Escopo incorreto, aprovacao pendente ou politicas do tenant | Compartilhar link no escopo compartilhado, verificar aprovacao admin e politicas de apps |
| Respostas lentas | Instrucoes complexas, ferramentas lentas ou latencia de rede | Simplificar instrucoes, otimizar ferramentas e testar de locais de rede diferentes |

### Monitoramento continuo

No portal do Foundry, acompanhe:

- Volume e padroes de solicitacoes.
- Tempos de resposta.
- Taxas de erro.
- Estatisticas de invocacao de ferramentas.

Com Application Insights, quando configurado, voce pode:

- Rastrear conversas individuais.
- Analisar padroes de erro.
- Medir latencia de ponta a ponta.
- Configurar alertas para anomalias.

### Feedback dos usuarios

Crie canais simples para receber comentarios:

- Canal no Teams para feedback do agente.
- Email ou formulario de suporte.
- Revisao periodica de problemas recorrentes.

Use feedback real para priorizar melhorias de instrucoes, ferramentas, fontes de conhecimento e experiencia no Teams.

Mantenha uma checklist de teste especifica para cada agente. Ela deve listar os principais cenarios que precisam ser validados antes de cada nova versao.

## Atualizacao de agentes publicados

Para publicar uma nova versao:

1. Faca alteracoes no ambiente de desenvolvimento.
2. Teste o agente novamente.
3. No portal do Foundry, selecione Publicar Atualizacoes no Playground do agente.

O aplicativo do agente passa a rotear o trafego para a nova versao automaticamente, mantendo a mesma URL de endpoint.

Para agentes publicados no Teams:

1. Faca as alteracoes no portal do Foundry.
2. Teste no Playground.
3. Repita o processo de publicacao para criar um novo pacote.
4. No escopo compartilhado, carregue o novo pacote no Microsoft Teams.
5. No escopo da organizacao, verifique se a atualizacao exige nova aprovacao conforme as politicas da organizacao.

Os usuarios passam a interagir com a versao atualizada depois que o novo pacote e implantado.

## Codigo de integracao

A extensao do Visual Studio Code pode gerar codigo de exemplo para integrar uma aplicacao ao agente publicado.

Fluxo geral:

1. Selecione o agente implantado em Meus Recursos.
2. Selecione Codigo de Exibicao.
3. Escolha a pasta de destino.
4. Use o codigo gerado como ponto de partida para autenticar, conectar, enviar mensagens e processar respostas.

## Padroes de integracao

Padroes comuns:

- Aplicacoes web: enviam mensagens do usuario ao endpoint e exibem respostas na interface.
- Workflows controlados por API: chamam o agente a partir de servicos de backend, eventos ou agendamentos.
- Interfaces de chatbot: mapeiam sessoes de usuario para conversas.
- Automacao em segundo plano: executa chamadas recorrentes e usa respostas para atualizar sistemas de negocio.

Como os endpoints de aplicativos de agente usam a Responses API sem estado, o historico de conversas para interacoes de varias etapas deve ser armazenado pelo cliente.

## Consideracoes de producao

Antes de usar em producao, avalie:

- Monitoramento: acompanhe latencia, erros, chamadas de ferramentas e consumo de tokens com Application Insights.
- Seguranca: use identidades gerenciadas, menor privilegio e politicas de retencao de dados.
- Custos: monitore tokens, limite tamanho de resposta e aplique rate limiting.
- Tratamento de erros: implemente retry com backoff exponencial para falhas transitorias.
- Validacao de entrada: valide dados antes de enviar ao agente.
- Conversas: armazene historico no cliente quando a experiencia exigir multiplas interacoes.

## Checklist rapido

- O agente foi testado com caminho feliz, casos-limite, limites de escopo e conversas em varias etapas.
- As ferramentas foram testadas com dados reais ou representativos.
- A configuracao foi salva ou implantada no projeto Foundry.
- A publicacao foi validada quando houver consumo externo.
- O chamador recebeu a funcao Azure AI User.
- A identidade dedicada do agente recebeu RBAC nos recursos necessarios.
- O endpoint foi testado com token Entra.
- Monitoramento, custos e tratamento de erros foram considerados.

## Resumo do modulo

Publicar agentes do Microsoft Foundry para Microsoft Teams e Microsoft 365 Copilot permite disponibilizar assistentes de IA no ambiente onde os usuarios ja trabalham.

O fluxo direto pelo portal do Foundry e o caminho mais simples para a maioria dos cenarios. Ele pode provisionar Azure Bot Service, criar registros no Microsoft Entra ID, gerar pacote de publicacao e preparar o agente para distribuicao.

Para cenarios corporativos mais complexos, o Microsoft 365 Agents Toolkit permite criar uma camada proxy com SSO customizado, middleware, depuracao local e pipelines de CI/CD.

Pontos principais:

- Use escopo compartilhado para testes e pilotos pequenos.
- Use escopo da organizacao para distribuicao ampla, com aprovacao administrativa.
- Reatribua permissoes RBAC para a identidade publicada do agente.
- Teste no Teams, nao apenas no Playground.
- Monitore metricas, erros, uso de ferramentas e feedback dos usuarios.
- Work IQ pode conectar agentes a dados do Microsoft 365 via MCP, respeitando permissoes e governanca.

## Saber mais

- [Publicar agentes para Microsoft 365 Copilot e Microsoft Teams](https://learn.microsoft.com/pt-br/azure/ai-foundry/agents/how-to/publish-copilot)
- [Documentacao do Microsoft Work IQ](https://learn.microsoft.com/pt-br/microsoft-365-copilot/extensibility/workiq-overview)
- [Visao geral do Microsoft 365 Agents Toolkit](https://learn.microsoft.com/pt-br/microsoftteams/platform/toolkit/overview-agents-toolkit)
- Conceitos de identidade de agentes no Microsoft Foundry.

## Proximas etapas

- Adicionar ferramentas para estender capacidades do agente.
- Integrar fontes de dados corporativas, como Azure AI Search e Foundry IQ.
- Criar sistemas multiagente para fluxos de trabalho mais complexos.
