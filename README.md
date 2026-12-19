# Mitra Functions SDK for JavaScript

SDK JavaScript e TypeScript para código que roda dentro de uma Server Function da Mitra: dados do app, outras Functions, queries, integrações, agentes e notificações, sempre no escopo do app da Function. Para app de browser, use [`@mitralab.io/platform-sdk`](https://www.npmjs.com/package/@mitralab.io/platform-sdk).

## Instalação

```bash
npm install @mitralab.io/functions-sdk
```

No runtime de Server Functions da Mitra o pacote já vem instalado; instale no projeto para ter os tipos ou para rodar fora do runtime. Node 18 ou mais novo, ou outro runtime com `fetch` global.

## Início rápido

```javascript
const { createClient } = require("@mitralab.io/functions-sdk")

exports.handler = async (event, context) => {
  const mitra = createClient()

  const order = await mitra.entities.Order.get(event.orderId)
  const { data: items } = await mitra.entities.OrderItem.filter({ order_id: event.orderId })

  return { order, items }
}
```

Dentro do runtime, `createClient()` lê a URL, o token e o app das variáveis de ambiente que a Mitra injeta, então não precisa de argumento.

Fora do runtime, num processo seu, autentique com uma API key criada em Configurações, API keys. `createClientFromApiKey()` lê `MITRA_API_URL`, `MITRA_APP_ID` e `MITRA_API_KEY` e já troca a chave por um token, para uma chave errada falhar ali:

```javascript
const { createClientFromApiKey } = require("@mitralab.io/functions-sdk")

async function loadOrder(orderId) {
  const mitra = await createClientFromApiKey()
  return mitra.entities.Order.get(orderId)
}
```

## O que dá para fazer

- `entities.<Tabela>`: `list`, `filter`, `get`, `create`, `bulkCreate`, `update`, `delete` e `deleteMany` nas tabelas do app.
- `queries`, `customQueries`, `sql` e `schema`: queries salvas, SQL parametrizado e estrutura das tabelas.
- `functions`, `publicFunctions` e `workflows`: chamar outras Server Functions e workflows do app.
- `integration.executeByAlias(alias, request)`: chama uma API externa configurada no app, com a credencial guardada na Mitra.
- `messenger.notify(texto)`: manda uma notificação ao usuário autenticado.
- `agentTasks.session(...)`: chat com agente, com envio durante a resposta, a fila do T3, subagentes e o histórico ao vivo. Veja [Sessão de agente](#sessão-de-agente).
- `aiProviders.get()`: consulta os provedores e a quota de Included AI pelo Copilot, com o token e o app da Function. O retorno tipado `AiProviders` inclui `managedAiProfile` quando o servidor oferece `IMMERSION`, `null` quando inelegível e pode omitir o campo em servidores anteriores. A consulta não cria chave, não retorna segredo e não muda preferências; o perfil gerenciado é independente da disponibilidade de Included AI.
- `files`: arquivos que o app guarda, com `upload`, `getUrl`, `getUrls`, `download`, `get` e `delete`, mais os passos `requestUpload` e `confirmUpload`. Veja [Arquivos que o app guarda](#arquivos-que-o-app-guarda).
- `currentApp`: definição, arquivos, build e publicação do app da Function.
- `functionsAdmin`, `integrationAdmin`, `agents`, `agentConnections`, `agentCredentials`, `imports` e `dataSources`: administração dos recursos do app. `agentCredentials.providers(agentId?)` devolve numa chamada só os provedores em que o próximo turno pode rodar, com modelos e a última leitura da assinatura.

## Sessão de agente

A sessão vem do `@mitralab.io/sdk-core` e segue o T3, o harness que roda o agente. A box é o ambiente isolado onde o agente e o T3 rodam, um por chat, e é a fonte da verdade da conversa. A sessão não guarda fila própria: `queue`, `subagents` e `backgroundTasks` são o que a box informou por último.

```javascript
const { createClient } = require("@mitralab.io/functions-sdk")

exports.handler = async (event, context) => {
  const mitra = createClient()
  const session = mitra.agentTasks.session({ taskId: event.taskId })

  try {
    const result = await session.sendAndWait(event.prompt, { timeoutMs: 120000 })
    return { answer: result.content }
  } finally {
    session.close()
  }
}
```

Function que só dispara o prompt usa `send` e espera o evento `accepted` antes de chamar `session.close()` e retornar; antes dele, o prompt pode se perder.

- `send(prompt, options?)` manda na hora e devolve o `clientMessageId` da mensagem, ou `undefined` para texto em branco, que não sai. Sem turno rodando, a mensagem abre um turno. Com turno rodando e sem `mode`, o T3 decide como no composer dele: entra no turno em andamento quando o provedor aceita steer, ou espera na fila do T3. `mode: "steer"` pede o turno em andamento (o T3 recusa enquanto ele ainda não está rodando) e `mode: "queue"` pede a fila. Quando a mensagem vai pelo Copilot (socket reconectando ou chat sem canal direto), ela leva o mesmo `mode`, e sem `mode` o Copilot faz steer. `sendAndWait` aceita as mesmas opções e resolve com o turno que respondeu a mensagem. Se a sessão fecha com a mensagem ainda sem sair, ela vai ao Copilot uma vez, com o mesmo `mode`, e o `sendAndWait` dela é rejeitado com a sessão fechada. Desde a 0.3.13, `send` e `sendAndWait` aceitam `sealed: true`, o turno lacrado: a box roda aquele turno só com o MCP da Mitra, sem escrita, rede nem busca na web, para texto que vem de fora do chat, como a resposta de outro agente; o turno seguinte sem a opção volta ao normal. Ele só vai para a box que anuncia turno lacrado; sem isso, ou sem o canal da box, a mensagem é recusada com `AgentTaskTurnError` de `code: "SEALED_TURN_UNSUPPORTED"`, e o `sendInput`, que vai ao Copilot, recusa mensagem com `sealed`. Também desde a 0.3.13, `agentTasks.create`, `agentTasks.session`, `send` e `sendAndWait` aceitam `workspaceId` (UUID de workspace do Mitra novo, ou número inteiro positivo do Mitra antigo): a IA incluída desse workspace paga o chat, e o Copilot recusa quem não é dev dele. O chat do T3 informa o workspace na criação.
- Pelo canal da box, `session({ taskId })` só fica `idle` depois que a box manda o estado (`stateSent`), com `queue` e `subagents` já preenchidos; até lá os eventos ficam segurados e saem em ordem. Box que não manda esse estado é esperada por 2 s.
- `queue` é a fila do T3 como a box informa, de qualquer cliente do chat, com `id` (o `clientMessageId`), `text`, `position` e `queueHeld`; o evento `queueChange` avisa quando ela muda. `steerQueueItem(id)` leva um item para o turno em andamento, `editQueueItem(id, text)`, `removeQueueItem(id)` e `clearQueue()` mexem na fila, e `resumeQueue()` retoma a fila que o Stop segurou. A fila muda quando a box responde, não antes.
- Quando o T3 coloca a mensagem no turno em andamento, sai o evento `steered`, com `text` e `messageId`, sem turno novo; o `turnEnd` daquele turno responde a ela.
- `backgroundTasks` é o trabalho que o provedor mantém em segundo plano (comando, Monitor ou subagente), como a box informou por último, com o evento `backgroundTasks`. É estado, não histórico.
- `subagents` guarda o último estado de cada subagente, com os eventos `subagent`, `subagentDelta` e `subagentTool`. `stopSubagent(subagentId)` para só ele e deixa o turno seguir.
- Os comandos da fila e o `stopSubagent` vão só pelo canal da box: com ele fora, sai um evento `error` e nada é enviado. Desde a 0.3.14, `steerQueueItem`, `removeQueueItem`, `editQueueItem` e `resumeQueue` chamados com turno rodando e o canal religando esperam o canal e saem nele, na ordem em que foram chamados, só no mesmo turno: reconexão que desiste ou turno que termina na espera dá o `error` de antes, e sessão fechada na espera não manda nada.
- `history` cresce ao vivo enquanto o turno roda, uma peça por item na ordem da box, e é o mesmo que volta ao recarregar o chat. A pergunta entra no ponto em que a box a pegou; até lá ela está em `queue`. Os kinds que já existiam mantêm o formato da 0.2.13, com a chamada e o resultado de uma ferramenta em dois itens `tool`. A 0.3.0 soma os kinds `reasoning`, `approval` e `userInputRequest`, e o texto de subagente como item `agent` com `parentToolId`: quem filtra o histórico por kind precisa tratar os novos. A 0.3.3 soma o kind `notification` (`CoreAgentTimelineItem` com `kind: "notification"`): o fim de um trabalho em segundo plano, como o T3 o reporta, com `payload` no lugar de `text` (`source`, `outcome`, `summary` e `detail`). Também chega como evento `notification`; desde a 0.3.4 o item traz também `source`, `outcome`, `summary` e `detail` soltos, iguais aos do evento. Quem lê `item.text` num ramo genérico precisa tratar esse kind. Na 0.3.12, `history` guardou só a linha do próprio chat; desde a 0.3.13 as peças de um subagente voltam a entrar nele, como na 0.3.11, com `parentToolId` e na ordem da box, e a página conta só as linhas do chat: as do subagente no mesmo trecho vêm junto.
- Depois de recarregar o chat (F5) num turno longo, o subagente que ainda roda e cuja chamada ficou fora da página carregada volta a ter o card em `history`, com o estado da box, antes da linha mais antiga; o `loadOlder` que traz a linha dele toma o lugar do card, sem card duplicado. Precisa da box que manda `opening` no estado do subagente.
- `loadSubagent(toolId, { limit?, before? })` lê as peças do subagente que aquela chamada de ferramenta criou e resolve com `AgentSubagentHistory` (`items` na ordem da box, `hasOlder` e o `before` da página anterior).
- `loadOlder()` lê a página anterior à linha mais antiga de `history`, com o tamanho que `loadHistory` usou, e põe antes dela, emitindo `historyLoaded`. Desde a 0.3.12 a leitura vai por turno inteiro: uma página que começa no meio de um turno segue até a mensagem da pessoa que o abriu. `hasOlder` diz se a última página lida tinha mais. Precisa do Copilot com mitra-copilot#549.
- `turnEnd` e o resultado de `sendAndWait` trazem sempre `compactions` (`AgentTurnCompaction[]`), vazio quando a box não compactou o contexto no turno. Uma comparação profunda do resultado inteiro contra um literal precisa do campo novo.
- Desde a 0.3.14, o evento de turno (`AgentTurnEvent`) traz `wakeId`, o despertar que abriu o turno quando a box o abriu sozinha (fim de trabalho em segundo plano ou despertar do provedor), `null` no turno aberto por mensagem; e o fim do turno (`AgentTurnEndedEvent`) traz `backgroundAfter`, quantos trabalhos em segundo plano ainda rodam quando o turno termina (`0` sem nenhum, `null` quando a box não disse). Os dois são opcionais.

Os tipos `AgentQueueItem`, `AgentBackgroundTask`, `AgentSubagent`, `AgentSubagentFrame`, `AgentSubagentHistory`, `AgentTaskTurn`, `AgentTaskLastTurn`, `AgentTaskTurnStateEntry`, `AgentTurnCompaction` e `AgentSendOptions` saem deste pacote. O comportamento completo, com reconexão e replay, está no [README do Core](https://www.npmjs.com/package/@mitralab.io/sdk-core).

## Arquivos que o app guarda

O `files` fala com as rotas de arquivo do Data Manager com o token e o app da Function. Os bytes não passam pela plataforma: vão e voltam do S3 por um link assinado que vale poucos minutos. O app guarda o `fileId`, nunca o link.

Arquivo `RESTRICTED` é entregue pela Function: o Data Manager dá o link a ela, e a regra de quem pode ver fica no código do app. Confira a regra antes de pedir o link:

```javascript
const { createClient } = require("@mitralab.io/functions-sdk")

exports.handler = async (event, context) => {
  const mitra = createClient()
  const contract = await mitra.entities.Contract.get(event.contractId)
  if (contract.manager_id !== context.userId) return { error: "FORBIDDEN" }

  const { url, expiresAt } = await mitra.files.getUrl(contract.file_id)
  return { url, expiresAt }
}
```

O link de `RESTRICTED` sai porque o token da Function traz `FILE_READ_RESTRICTED`, que o IAM dá só ao papel de backend. Na execução pública, que roda sem usuário, o arquivo `RESTRICTED` responde `404`.

Para o que a Function gera, como um relatório, use `appOwned: true`: o arquivo fica do app, sem dono, e precisa ser `APP`. Só Server Function pode pedir isso.

```javascript
const { createClient } = require("@mitralab.io/functions-sdk")

exports.handler = async (event) => {
  const mitra = createClient()
  const { data: orders } = await mitra.entities.Order.filter({ month: event.month })
  const csv = ["id,total", ...orders.map((order) => `${order.id},${order.total}`)].join("\n")

  const file = await mitra.files.upload(new Blob([csv], { type: "text/csv" }), {
    name: `pedidos-${event.month}.csv`,
    kind: "PERMANENT",
    visibility: "APP",
    appOwned: true,
  })
  await mitra.entities.Report.create({ month: event.month, file_id: file.id })
  return { fileId: file.id }
}
```

- `upload(blob, options)` pede o envio, manda os bytes ao link e confirma, e só resolve com o arquivo `READY`.
- Os bytes do `upload` e do `download` vão ao S3 pelo `fetch` global, nunca pelo `fetch` passado ao `createClient`: o link já é a credencial, e um `fetch` que acrescenta `Authorization` mandaria o token da Function ao S3.
- O link não aparece em erro. Falha no envio ao S3, na confirmação ou no download chega como `FileTransferError`, com o `step` (`send`, `confirm` ou `download`) e o `fileId`; falha no pedido de envio ou de link chega como `MitraApiError`.
- Falha no envio (`send`) apaga o arquivo `PENDING`, e `cleanedUp` diz se conseguiu. Falha na confirmação (`confirm`) não apaga, porque os bytes podem já estar no S3: o `cause` é o `MitraApiError` da confirmação, e você confirma de novo com `confirmUpload(fileId)` ou apaga com `delete(fileId)`.

Os detalhes, como o `signal` para dar prazo à transferência, o `getUrls` em lote e o que o `cause` do `send` e do `download` guarda, estão em [Arquivos de app](https://github.com/mitralab-dev/mitra-core-sdk#arquivos-de-app), no README do Core. Os tipos `FileMetadata`, `FileUploadOptions`, `FileReadUrl`, `FileTransferError` e os demais do módulo saem deste pacote.

## Configuração

`createClient(config?)` usa o campo de `config` e, quando ele falta, a variável de ambiente. Em teste, `createClientFromEnvironment(env)` lê só do objeto que você passar.

| Campo         | Variável                                       | Obrigatório                    | Uso                                                                                                                                                   |
| ------------- | ---------------------------------------------- | ------------------------------ | ----------------------------------------------------------------------------------------------------------------------------------------------------- |
| `apiUrl`      | `MITRA_API_URL` ou `MITRA_BASE_URL`            | sim                            | URL HTTP ou HTTPS do API gateway da Mitra, sem credencial, query ou fragmento                                                                         |
| `accessToken` | `MITRA_PLATFORM_ACCESS_TOKEN` ou `MITRA_TOKEN` | sim, exceto com API key        | token do runtime, enviado como `Bearer`                                                                                                               |
| `appId`       | `MITRA_APP_ID` ou `MITRA_PROJECT_ID`           | sim                            | app em que o cliente atua                                                                                                                             |
| `apiKey`      | `MITRA_API_KEY`                                | só em `createClientFromApiKey` | chave do app, para processo fora do runtime                                                                                                           |
| `timeoutMs`   |                                                | não                            | prazo por requisição; sem ele, o SDK não impõe prazo, e dentro de uma Function vale o limite de tempo dela                                            |
| `fetch`       |                                                | não                            | implementação de `fetch` para as chamadas à API da Mitra; sem ela, usa a global. A box do agente e os links assinados de `files` usam sempre a global |
| `WebSocket`   |                                                | não                            | implementação de WebSocket, como a do pacote `ws`, para a sessão de agente usar socket; sem ela, vale o WebSocket global, se houver, ou HTTP          |

## Erros

`MitraApiError` traz `status`, `code`, `details`, `requestId`, `retryable` e `retryAfterSeconds`. O token não aparece na mensagem nem nos detalhes. `retryAfterSeconds` é quanto o servidor pediu para esperar, lido de `retry_after_seconds` no corpo ou do header `Retry-After` em segundos; sem valor inteiro válido, fica vazio.

| Erro                                           | Quando                                                                | O que fazer                                                                                                                             |
| ---------------------------------------------- | --------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------- |
| `MitraConfigurationError`                      | configuração ausente ou inválida, ou `apps` usado com outro app       | confira variáveis e argumentos; para o próprio app, use `currentApp`                                                                    |
| `MitraApiError` `401` ou `403`                 | o token não dá acesso ao recurso                                      | confira as permissões do app; nem todo módulo está liberado para o token do runtime                                                     |
| `MitraApiError` `429` ou `5xx`                 | limite de requisições ou falha no servidor                            | repita só se a operação puder ser repetida; espere `retryAfterSeconds`, se vier                                                         |
| `REQUEST_TIMEOUT`, `NETWORK_ERROR`             | prazo estourado ou falha de rede, com `status` `0`                    | aumente `timeoutMs` ou repita, se a operação permitir                                                                                   |
| `INVALID_CREDENTIALS`, `AUTHENTICATION_FAILED` | a troca da API key falhou                                             | confira a chave e o `appId`                                                                                                             |
| `INVALID_RESPONSE`                             | resposta fora do formato esperado                                     | atualize o SDK; se continuar, abra uma issue                                                                                            |
| `AgentTaskTurnError`                           | o turno do agente foi recusado ou terminou com erro                   | leia o `code` e decida se manda de novo                                                                                                 |
| `FileTransferError`                            | `files.upload` ou `files.download` falhou depois de o arquivo existir | veja o `step`: no `send`, apague se `cleanedUp` for `false`; no `confirm`, confirme de novo ou apague; no `download`, repita o download |

## Boas práticas

- Crie o cliente dentro do handler. O token do runtime vale para aquela execução e dura pouco.
- O SDK faz uma tentativa por requisição e não repete, para não gravar duas vezes. `retryable` é só uma dica. O cliente por API key é a exceção: num `401`, ele pega um token novo e repete aquela requisição uma vez.
- Para o app da Function, use `currentApp`. `apps` só aceita o próprio app, e `apps.list()` e `apps.create()` não existem aqui.
- Function que só dispara um prompt para um agente pode retornar depois do evento `accepted`. Antes dele, o prompt pode se perder.
- `cancel()` chamado enquanto o prompt ainda está a caminho espera a box aceitar a mensagem e só então interrompe o turno; aguarde a promessa dele antes de dar o chat por parado. Se a box recusar a mensagem, nenhum stop sai e o evento `cancelled` não é emitido, então o stop não interrompe um turno seguinte.
- API key fica em variável de ambiente de processo de servidor, nunca em código de browser nem no repositório.

## Migração do `mitra-sdk`

Os exports do SDK legado continuam neste pacote, marcados `@deprecated`, para código de Function existente trocar a dependência sem reescrever os imports. `createClient()` configura o legado com o mesmo token e o mesmo app. Os tipos do Core que têm nome igual a um tipo legado saem com prefixo `Core`, como `CoreAgentConnection`.

## Migração para o Core 0.3.8 (Functions 0.3.8)

O Functions 0.3.8 fixa `@mitralab.io/sdk-core` em `0.3.9`, que traz o `aiProviders.get()` tipado da 0.3.8. O Core 0.3.8 também remove APIs públicas de administração de e-mail e login, conforme [mitra-core-sdk#135](https://github.com/mitralab-dev/mitra-core-sdk/pull/135), e o Functions herda essas quebras:

- **Templates de e-mail:** saem de `messenger` os métodos `listEmailTemplates`, `getEmailTemplateType`, `getEmailTemplate`, `upsertEmailTemplate`, `previewEmailTemplate` e `deleteEmailTemplate`.
- **Remetentes e configurações:** saem `listEmailSenders`, `registerEmailSender`, `resendEmailSenderVerification`, `confirmEmailSender`, `getEmailSettings` e `updateEmailSettings`.
- **Tipos de e-mail:** deixam de ser exportados `EmailTemplate`, `EmailTemplateInput`, `EmailTemplatePreview`, `EmailTemplateType`, `EmailTemplateTypeCatalog`, `EmailTemplateUpsertResult`, `EmailTemplateVariable`, `EmailSender`, `EmailSenderInput`, `EmailSettings`, `EmailSettingsInput` e `EffectiveEmailSender`.
- **Login do app:** `emailLoginEnabled` e `passwordLoginEnabled` saem de `AppUpdateInput`, usado por `apps.update()` e `currentApp.update()`, e de `AppDefinition` e `AppSummary`. O servidor pode continuar retornando esses campos, mas o SDK não os tipa nem valida. `allowSignup` continua disponível.

Antes de atualizar, migre as chamadas administrativas de e-mail para as rotas REST do Messenger e a configuração de login para as do Code Studio. Nos apps do editor Infusion, essas chamadas usam o token de sessão obtido no login (`allTokens`), conforme o PR do Core. Não substitua esse token pelo token da Function: a autorização de cada rota continua sendo a do serviço. Remova os imports dos tipos retirados e use os contratos das rotas REST na integração administrativa. `messenger.notify()` e `messenger.sendEmail()` continuam no SDK para o backend do app.

Se você também usa o Core diretamente, troque `createMessengerModule(transport, errors, getAppId)` por `createMessengerModule(transport, errors)`. Essa factory não é exportada pelo Functions, que usa `createSdkCore`; os argumentos de `createClient`, `createClientFromEnvironment` e `createClientFromApiKey` não mudam.

## Desenvolvimento

```bash
npm ci
npm run check
```

O `check` roda format, lint, typecheck, testes, build, a conferência dos exports e do contrato com o Core, e um smoke test do pacote. A publicação no npm sai do workflow Release.
