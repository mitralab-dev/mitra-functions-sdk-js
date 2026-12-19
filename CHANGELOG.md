# Changelog

All notable changes to this project are documented in this file.

## 0.3.13

- Depend on `@mitralab.io/sdk-core@0.3.17` (mitralab-dev/mitra-functions-sdk-js#125), skipping
  Core `0.3.15` and `0.3.16` here.
- From Core `0.3.17`: `send` and `sendAndWait` take `sealed?: boolean`, the sealed turn: the box
  runs that turn as text from outside the chat, with only the Mitra MCP (no writes, network or web
  search), and the next turn without it is normal again. It goes only to a box that announces
  sealed turns; otherwise, and without the box channel, the message is refused with
  `AgentTaskTurnError` and `code: "SEALED_TURN_UNSUPPORTED"`. `agentTasks.sendInput`, which goes to
  the Copilot, refuses a message with `sealed`.
- From Core `0.3.16`: `workspaceId?: string | number` in `agentTasks.create`, `agentTasks.session`
  and the session's `send` and `sendAndWait`, the workspace whose included AI pays for the chat (a
  UUID for the new Mitra, a positive integer for the old one). The Copilot refuses a person who is
  not a developer of that workspace. A T3 chat names its workspace at creation.
- From Core `0.3.15`: nothing for a Function. Its `retryUnanswered` is an option of
  `createAgentTaskSessionManager`, which this SDK does not set, so a message whose steps before
  sending got no response still fails at once, as in `0.3.12`.
- All three additions are optional: a Function that does not pass them runs as in `0.3.12`.
- Pin the SDK-PARITY-001 corpus to Core `0.3.17`, SHA-256
  `6933f3f229b82de503bd5ff60ae5a5271fc50039f3f6f68c74179d540be14ca7`, from immutable Core commit
  `2aebef9ae56da32832319796217efb6728a752e6`. Run the HTTP adapter cases against this corpus.

## 0.3.12

- Depend on `@mitralab.io/sdk-core@0.3.14` (mitralab-dev/mitra-functions-sdk-js#123).
- From Core `0.3.14`: a subagent still running whose spawn row is older than the page a reopen
  loads (F5 in a long turn) shows its card again in `history`, with the box's state, ahead of the
  oldest row, when the box sends `opening` (mitralab-dev/mitra-sandbox#906); the row `loadOlder`
  brings takes its place, with no second card. `AgentTurnEvent` gains the optional `wakeId` and
  `AgentTurnEndedEvent` the optional `backgroundAfter`.
- Pin the SDK-PARITY-001 corpus to Core `0.3.14`, SHA-256
  `b929c7b24cbd264efe99572892490c2586411476bcfe4097094269d1769f09c4`, from immutable Core commit
  `8a39e13c6347fd43970331d15a03abd643d717c4`. Run the HTTP adapter cases against this corpus.

### Behavior changes

- `steerQueueItem`, `removeQueueItem`, `editQueueItem` and `resumeQueue` called while a turn runs
  and its channel reconnects wait for the channel and go out on it, in the order they were called,
  and only in that same turn, instead of failing at once with "the box channel is not connected
  right now". A reconnect that gives up or a turn that ends during the wait leaves that error.
- The direct channel's redial emits `channelConnected` only once the new wire takes input.
- A tool call heard live whose row a later `loadOlder` brings keeps the subagent state the session
  heard when the Copilot had not recorded it yet, instead of the row's older one.

## 0.3.11

- Depend on `@mitralab.io/sdk-core@0.3.13` (mitralab-dev/mitra-functions-sdk-js#118).
- From Core `0.3.13`: `session({ taskId })` on the box channel goes `idle` only after the box's
  `stateSent`, with `queue` and `subagents` filled, holding the events until then and letting them
  out in order; a box that never sends it is waited for 2 s. On a reopen, `queue` is settled at
  `stateSent`. `agentTasks.listMessages` takes `count: "root"`.
- Pin the SDK-PARITY-001 corpus to Core `0.3.13`, SHA-256
  `b799e450ca67f4c16257bae5f28070f07996f81cb16c4cfbb86d136a5f18b601`, from immutable Core commit
  `7c955d66c6071e71c2d98971ff9aa6b74c1b8adf`. Run the HTTP adapter cases against this corpus.

### Behavior changes

- `history` keeps the subagent's rows again, as in 0.3.11, with `parentToolId` and in the box's
  order. Every read of the session's history asks for `count=root` instead of `thread=root`: the
  page counts only the chat's rows and the subagent's rows of the same stretch come with them.
- A running turn's live channel is reopened on every drop, no longer once per turn, with the box's
  replay from the newest `sequence` heard. The error "Agent live channel disconnected after one
  recovery." is gone.

## 0.3.10

- Depend on `@mitralab.io/sdk-core@0.3.12`, which also carries the `0.3.11` release
  (mitralab-dev/mitra-functions-sdk-js#116).
- Accept `GOOGLE` in `CopilotProvider`, for a Gemini API key or a Google account, through the
  existing `agentCredentials` and `agentConnections` methods where the Copilot has it on. Types
  only: this SDK keeps no provider list of its own.
- From Core `0.3.12`: `session.loadSubagent(toolId, { limit?, before? })` reads the pieces of the
  subagent that tool call spawned, `agentTasks.listMessages` takes `thread: "root"` and
  `parentToolId`, `send` and `sendAndWait` take `clientMessageId`, `session({ taskId, reopen: true })`
  reopens a session in `error`, the `delivery` event reports a message that has not reached the
  server after `deliveryDelayMs` (20 s by default), and `loadOlder` and the open read by whole turn.
- From Core `0.3.11`: `AgentTask.turn`, `agentTasks.turnStates(ids)`, the chat's own instructions
  (`AgentTaskCreateInput.instructions`, `AgentTask.instructions` and
  `agentTasks.setInstructions(id, instructions | null)`), `folderKey` on creation and on the task,
  and the `contextCompacted` session event.
- Re-export `AgentSubagentHistory`, `AgentTaskTurn`, `AgentTaskLastTurn`, `AgentTaskTurnStateEntry`
  and `AgentTurnCompaction`.
- Re-export the agent turn hook input from Core `0.3.11`: `AgentTurnEvent` (`AgentTurnStartedEvent`
  or `AgentTurnEndedEvent`), `AgentTurnEventUsage`, `AgentTurnEventCompaction` and the guard
  `isAgentTurnEvent`, for the Server Function an app registers as its agent turn hook. Types and a
  guard only, no request.
- Pin the SDK-PARITY-001 corpus to Core `0.3.12`, SHA-256
  `0b24ba6d7bdbcce4eb33d45c08be0e60509d7f8ac0a28e2599ae1fb1c5d997b6`, from immutable Core commit
  `e2286fcb92c81bcafaf8dcd75e9ec22ff1c84974`. Run the HTTP adapter cases against this corpus.

### Behavior changes

- `history` holds only the chat's own thread. A subagent's pieces (text, reasoning, tools,
  approvals and questions) no longer enter it, neither from the Copilot nor live; they still reach
  `subagentDelta`, `subagentTool`, `delta`, `tool` and `raw`, and a card reads them with
  `session.loadSubagent`. The tool call that spawned the subagent stays in `history`.
- `turnEnd` and the result of `sendAndWait` always carry `compactions`, empty when the box sent
  none, and a turn that ends with an error carries them in `AgentTaskTurnError.compactions` and in
  the `error` event that ended it. A deep comparison of the whole result against a literal needs
  the new field.

## 0.3.9

- Add `files`, the module for the files an app stores, from `@mitralab.io/sdk-core@0.3.10`,
  called with the Function token and app: `upload`, `getUrl`, `getUrls`, `download`, `get` and
  `delete`, plus the `requestUpload` and `confirmUpload` steps. `upload` takes `appOwned: true` for
  a file of the app, without an owner. The bytes go to the signed storage links through the global
  `fetch`, never through the `fetch` given to `createClient`, so a fetch that adds `Authorization`
  does not hand the Function token to storage (#105).
- Re-export `FileTransferError` and the file types: `FileCreator`, `FileDownloadOptions`,
  `FileKind`, `FileMetadata`, `FileReadUrl`, `FileReadUrlItem`, `FileReadUrlOptions`,
  `FileReadUrls`, `FilesModule`, `FileStatus`, `FileTransferErrorDetails`, `FileTransferStep`,
  `FileUpload`, `FileUploadInput`, `FileUploadOptions` and `FileVisibility`.
- Depend on `@mitralab.io/sdk-core@0.3.10`, the release that adds the `files` module.
- Pin the SDK-PARITY-001 corpus to Core `0.3.10`, SHA-256
  `7f32440fbc33ebceef13f2b6b8b0c05285588c6f6a94213d0d267bb2a27a58a6`, from immutable Core commit
  `c4bb0274f0a34f55941f55bf8c4967ed97e6890e`. Run the HTTP adapter cases against this corpus.

## 0.3.8

- Depend on `@mitralab.io/sdk-core@0.3.9`: a history reread while a turn runs no longer drops the
  older pages already read nor brings a live piece back to an older version, and a send the server
  refuses with its own sentence emits `error` with that sentence alone on both paths
  (mitra-core-sdk#145). Calling `loadHistory` again now merges into `history` when the new page
  reaches it, instead of resetting it.
- Typed `aiProviders.get()` and its optional `managedAiProfile`, from Core `0.3.8`.
- Pin the SDK-PARITY-001 corpus to Core `0.3.9`, SHA-256
  `c954e6cba5b7ee9622a1971eedc2001146ad0063b7d170f0913e0f1a234d4ee8`, from immutable Core commit
  `388c991461bbe227e437148c1c628b81404881c2`. Run the HTTP adapter cases against this corpus.

### Breaking changes

The Core update inherits the public API removals already merged in
mitralab-dev/mitra-core-sdk#135. Migrate administration of app email and login to the Messenger
and Code Studio REST routes before upgrading; see the README migration section.

- Remove `messenger.listEmailTemplates`, `getEmailTemplateType`, `getEmailTemplate`,
  `upsertEmailTemplate`, `previewEmailTemplate`, `deleteEmailTemplate`, `listEmailSenders`,
  `registerEmailSender`, `resendEmailSenderVerification`, `confirmEmailSender`, `getEmailSettings`
  and `updateEmailSettings`. `messenger.notify` and `messenger.sendEmail` stay.
- Stop re-exporting `EmailTemplate`, `EmailTemplateInput`, `EmailTemplatePreview`,
  `EmailTemplateType`, `EmailTemplateTypeCatalog`, `EmailTemplateUpsertResult`,
  `EmailTemplateVariable`, `EmailSender`, `EmailSenderInput`, `EmailSettings`,
  `EmailSettingsInput` and `EffectiveEmailSender` (#99).
- Remove `emailLoginEnabled` and `passwordLoginEnabled` from `AppUpdateInput`, `AppDefinition`
  and `AppSummary`. This affects `apps.update()` and `currentApp.update()` and app response types.
  The API may still return the fields, but the SDK no longer types or validates them.
  `allowSignup` stays.
- Core's `createMessengerModule(transport, errors?)` no longer accepts a third `getAppId`
  argument. This factory is not exported by Functions; consumers also using Core directly must
  remove that argument. Functions continues to compose the modules through `createSdkCore`.

## 0.3.7

- Depend on `@mitralab.io/sdk-core@0.3.7`: the turn's step list from T3 (Claude tasks and todos,
  Codex plan) arrives live as the `plan` event and stays in `history` as a `plan` item, in the
  same position after a reload. Older copilots and boxes without the list keep working, the item
  just does not show.
  The new `plan` item has `steps` and no `text`: code that switches over every item kind, or
  assumes every item has `text`, needs a `plan` branch.

## 0.3.6

- Depend on `@mitralab.io/sdk-core@0.3.6`: a session that loads the history while a turn runs, with
  a page that starts after that turn's question, no longer shows the question again at the end of
  `history`, nor twice after `loadOlder`.

## 0.3.5

- Depend on `@mitralab.io/sdk-core@0.3.5`: a second tab that sends a message to the queue of a chat
  whose turn runs now sees that turn end, and the `sendAndWait` of the queued message resolves only
  with its own turn; `FunctionVersion.code` accepts `null` when the Functions API redacts source.

## 0.3.4

- Depend on `@mitralab.io/sdk-core@0.3.4`: the `notification` history item carries `source`,
  `outcome`, `summary` and `detail` on top, as the live `notification` event does, with `payload`
  kept; and a redial the box opens with its state no longer leaves the session `streaming` with no
  `delta` and no `turnEnd`.

## 0.3.3

- Depend on `@mitralab.io/sdk-core@0.3.3`: background work that ended reaches the agent session as
  a `notification` event and a `notification` history item (`AgentTimelineItem` gains that member,
  with `payload` and no `text`), tool events and items carry the tool's `title`, and the README
  says a `send` without `mode` goes into the running turn.

## 0.3.2

- Depend on `@mitralab.io/sdk-core@0.3.2`: a message still pending when the agent session closes
  is handed to the Copilot by REST with its `mode` instead of being dropped, and `sendAndWait`
  rejects instead of hanging; `providerUsage` readings carry `provider` when the box sends it.

## 0.3.1

- Depend on `@mitralab.io/sdk-core@0.3.1`. `providers` and `loadOlder` need the Copilot with
  mitra-copilot#549.
- `agentCredentials.providers(agentId?, options?)`: the providers the next turn can run on, in one
  call to the Copilot's `GET /api/v1/models/providers`, each with `provider`, `providerName`,
  `models` and `usage` (null on an API key, a custom provider, before a turn reported a window and
  when the Copilot could not read it). Export `AgentReadyProvider`.
- `agentTasks.listMessages(id, { before })` reads only the rows before that message;
  `session.loadOlder()` puts the page before the oldest row of `history` in front of it, and
  `session.hasOlder` says whether the last page read had more.
- `messenger` manages the app's account email templates: `listEmailTemplates()`,
  `getEmailTemplateType(type)`, `getEmailTemplate(type)`, `upsertEmailTemplate(type, input)`,
  `previewEmailTemplate(type)` and `deleteEmailTemplate(type)`, for `SIGN_IN`, `SSO_GUIDANCE`,
  `APP_USER_INVITED` and `APP_ACCESS_REQUIRED`. The `appId` is the client's own. Export
  `EmailTemplate`, `EmailTemplateInput`, `EmailTemplatePreview`, `EmailTemplateType`,
  `EmailTemplateTypeCatalog`, `EmailTemplateUpsertResult` and `EmailTemplateVariable`.
- `messenger` manages the app's sender, for a person who is OWNER or ADMIN of the app's
  workspace: `listEmailSenders()`, `registerEmailSender({ email, displayName })`,
  `resendEmailSenderVerification(id)`, `confirmEmailSender(id, code)`, `getEmailSettings()` and
  `updateEmailSettings(input)`, with the client's own `appId`. Export `EffectiveEmailSender`,
  `EmailSender`, `EmailSenderInput`, `EmailSettings` and `EmailSettingsInput`.
- Export `AgentBackgroundTask`, `AgentSubagent`, `AgentSubagentStatus`, `AgentSubagentFrame` and
  `AgentMessageListOptions`, the Core `0.3.0` types behind `session.backgroundTasks`,
  `session.subagents`, the `subagent` of a history `tool` item and `agentTasks.listMessages`.
- README: an Agent session section with sending while a reply runs (`mode`), T3's queue,
  `backgroundTasks`, subagents, the live `history` with the kinds 0.3.0 adds to it, and
  `loadOlder`.
- Pin the SDK-PARITY-001 corpus to Core `0.3.1` with its digest and immutable source commit.

## 0.3.0

- Depend on `@mitralab.io/sdk-core@0.3.0`, the agent session that follows T3. A message sent while
  a reply runs no longer waits in a local queue of the SDK: it goes to the box at once with its
  `clientMessageId` and no mode by default, and T3 decides, steering it into the running turn or
  queueing it. `send(prompt, { mode: "queue" | "steer" })` asks on purpose, and `send` returns the
  message's `clientMessageId`. `session.history` is the live conversation in the box's order, asked
  with `kinds=all`, with a tool's call and result as two items, as in 0.2.13, the question as the
  person wrote it, and T3's approvals and mid-turn questions where they came. `queue` mirrors T3's
  queue, with `steerQueueItem`, `resumeQueue` and `backgroundTasks`. The history keeps the 0.2.13
  format; against an old box the new functions show nothing.
- Pin the SDK-PARITY-001 corpus to Core `0.3.0` with its digest and immutable source commit.

## 0.2.10

- Depend on `@mitralab.io/sdk-core@0.2.14`: `apps.update()` (and `currentApp.update()`) takes
  `emailLoginEnabled` and `passwordLoginEnabled`, sent to Code Studio only when supplied, so omission
  keeps the current value; `AppDefinition` and `AppSummary` carry both fields when Code Studio returns
  them. `messenger.sendEmail({ to, subject, html, text?, cc?, bcc?, replyTo? })` sends an email as
  the app's backend through Messenger, with no `from`.
- Pin the SDK-PARITY-001 corpus to Core `0.2.14` with its digest and immutable source commit.

## 0.2.10-beta.0

- `MitraApiError` gains `retryAfterSeconds`: how long the server asked to wait, read from
  `retry_after_seconds` in the error body or, without it, from the `Retry-After` header in
  seconds. A value that is not a non-negative integer, or a header in HTTP-date form, leaves it
  unset. Messenger answers the app's daily email quota with a `429` carrying both.

## 0.2.9

- Depend on `@mitralab.io/sdk-core@0.2.13`: `AgentTurnUsage` gains `contextTokens`, the tokens
  occupying the chat's context window at the end of the turn (subagents excluded), and
  `contextWindow`, the model's window size. Both are absent when the box does not report them.
- Pin the SDK-PARITY-001 corpus to Core `0.2.13` with its digest and immutable source commit.

## 0.2.8

Stable release of the 0.2.8-beta.0 line, already on the `beta` tag and running in the dev Functions
template. No change on top of the beta.

- `init()` resolves without any network call instead of fetching the app info route, which is rate
  limited per IP. `await client.init()`, `dataSourceId` and `MITRA_DATA_SOURCE_ID` still work.

## 0.2.8-beta.0

- `init()` resolves without any network call. It used to fetch `GET /code-studio/api/v1/apps/<id>/info`
  only to keep a data source id that no operation reads, and that public route is rate limited per
  IP, so Functions sharing an e2b host failed at startup with 429. `await client.init()` still works,
  and `dataSourceId` and `MITRA_DATA_SOURCE_ID` are still accepted.

## 0.2.7

Stable release of the 0.2.7-beta.0 line, already on the `beta` tag. This release only moves the
Core dependency to its stable number, so no runtime behavior in this package changes.

- Depend on `@mitralab.io/sdk-core@0.2.12`, the stable release of the 0.2.12-beta.1 surface: a
  `cancel()` pressed before the agent turn starts waits for the box to admit the prompt and goes out
  right after it.
- Pin the SDK-PARITY-001 corpus to Core `0.2.12` with its digest and immutable source commit.

## 0.2.7-beta.0

- Depend on `@mitralab.io/sdk-core@0.2.12-beta.1`: a `cancel()` pressed before the agent turn starts
  waits for the box to admit the prompt and goes out right after it, instead of being dropped while
  the answer kept coming. `cancelled` is only emitted once the stop was delivered.
- Pin the SDK-PARITY-001 corpus to Core `0.2.12-beta.1` with its digest and immutable source commit.

## 0.2.6

Stable release of the 0.2.6-beta.0 line, already on the `beta` tag. This release only moves the
Core dependency to its stable number, so no runtime behavior in this package changes.

- Depend on `@mitralab.io/sdk-core@0.2.11`, the stable release of the 0.2.11-beta.0 surface: the
  agent turn usage (`AgentTurnUsage`) on `AgentMessage.usage`, on the `agent` item of
  `loadHistory` and on `turnEnd` and `sendAndWait`.
- Pin the SDK-PARITY-001 corpus to Core `0.2.11` with its digest and immutable source commit.

## 0.2.6-beta.0

- Depend on `@mitralab.io/sdk-core@0.2.11-beta.0`: the Agent message that closed a turn carries
  `usage` (`AgentTurnUsage`) from the Copilot history, `loadHistory` keeps it on that `agent` item,
  and `turnEnd` and `sendAndWait` carry the turn's `usage` from `stepFinish`.
- Export `AgentTurnUsage` and `AgentTurnUsageRequest`.
- Pin the SDK-PARITY-001 corpus to Core `0.2.11-beta.0` with its digest and immutable source commit.

## 0.2.5

Stable release of the 0.2.5-beta.0 line, already on the `beta` tag. This release only moves the
Core dependency to its stable number, so no runtime behavior in this package changes.

- Depend on `@mitralab.io/sdk-core@0.2.10`, the stable release of the 0.2.10-beta.0 surface: the
  subscription usage in `agentCredentials.usage`, `agentConnections.usage` and the `providerUsage`
  session event.
- Pin the SDK-PARITY-001 corpus to Core `0.2.10` with its digest and immutable source commit.

## 0.2.5-beta.0

- Depend on `@mitralab.io/sdk-core@0.2.10-beta.0`: `agentCredentials.usage(provider, { scope })`
  and `agentConnections.usage(id, provider)` read the last subscription reading a chat on that
  credential reported, with no chat open, as `{ harness, observedAt, status, windows }`, or `null`
  while none has; the Agent session emits the same reading as `providerUsage` during a turn on the
  box.
- Export `CredentialUsage`, `CredentialUsageWindow` and `AgentProviderUsage`.
- Pin the SDK-PARITY-001 corpus to Core `0.2.10-beta.0` with its digest and immutable source commit.

## 0.2.4

Stable release of the 0.2.4-beta.0 line, already on the `beta` tag. This release only moves the
Core dependency to its stable number, so no runtime behavior in this package changes.

- Depend on `@mitralab.io/sdk-core@0.2.9`, the stable release of the 0.2.9-beta.1 surface: the
  chat's direct channel to its box as the Agent session transport, limited to business agent chats.
- Pin the SDK-PARITY-001 corpus to Core `0.2.9` with its digest and immutable source commit.

## 0.2.4-beta.0

- Depend on `@mitralab.io/sdk-core@0.2.9-beta.1`, which takes the chat's direct channel to its box
  as the Agent session transport. Sessions ask the Copilot for the channel and send to the box:
  over its WebSocket, or over its HTTP routes (POST to send, SSE to read) on a runtime without
  one. The Copilot SSE and `POST /inputs` stay as the fallback, announced by a `channelDeclined`
  raw event. Only an agent chat, a task with an `agentId`, goes to the box, also when opened by
  `taskId`; a chat without `agentId` stays on the Copilot and never asks for the channel. New agent
  chats are created with `runtime: "T3"` unless the session names a runtime.
- Wire the channel to the client's API URL. The box routes use `globalThis.fetch`, never the
  client's `fetch`, so a custom fetch that adds `Authorization` cannot send the token to the box.
  `auto` uses the box WebSocket when the runtime has one and HTTP otherwise, which is the case of
  the Serverless Functions runtime on Node 20. No WebSocket dependency is added.
- Accept an optional `WebSocket` implementation, such as `ws`, in the client configuration.
- `transport: "websocket"` no longer rejects: it now means the box socket, and falls back to the
  Copilot SSE with `channelDeclined` when no WebSocket is available.
- The new `accepted` session event fires when the box admits the turn, so a Function can send,
  await it, and return. `sendAndWait` is unchanged.
- Pin the SDK-PARITY-001 corpus to Core `0.2.9-beta.1` with its digest and immutable source commit.

## 0.2.3

Stable release of the 0.2.2-beta.0 and 0.2.3-beta.0 line. This release only moves the Core
dependency. The module layer forwards inputs verbatim, so no runtime behavior in this package
changes.

- Depend on `@mitralab.io/sdk-core@0.2.8`, the stable release of the 0.2.8-beta.0 surface: the
  credential scope, the person's custom providers on connections and credentials, the runtime on
  task creation, and no `model` field on Agent task creation or on the message send.
- Pin the SDK-PARITY-001 corpus to Core `0.2.8` with its digest and immutable source commit.

## 0.2.3-beta.0

This release only moves the Core dependency. The module layer forwards inputs verbatim, so no
runtime behavior in this package changes.

- Depend on `@mitralab.io/sdk-core@0.2.8-beta.0`, which drops the `model` field from Agent task
  creation and from the message send: a chat is created and a message is sent with `agentType`
  and `reasoningEffort` only, and a custom provider is chosen by the `agentType` the model
  catalog returns.
- Pin the SDK-PARITY-001 corpus to Core `0.2.8-beta.0` with its digest and immutable source commit.

## 0.2.0-beta.1

This release only moves the Core dependency. The module layer forwards `integrationAdmin` inputs
verbatim, so no runtime behavior in this package changes.

- Depend on `@mitralab.io/sdk-core@0.2.0-beta.1`, whose `integrationAdmin` accepts a template
  config defined inline (`fieldsSchemaInline`, `requestConfigInline`, `loginConfigInline`) instead
  of a catalog `templateId`, and reads configs back with a nullable `templateId`.
- Re-export the new Core `IntegrationFieldSchemaInput` type so consumers can describe inline
  fields without redeclaring the shape.
- Pin the SDK-PARITY-001 corpus to Core `0.2.0-beta.1` with its digest and immutable source commit.

## 0.2.0-beta.0

This working tree prepares the `0.2.0-beta.0` package. The immutable Core source pin
and npm lock integrity are finalized after `@mitralab.io/sdk-core@0.2.0-beta.0` is
published and before this package is released.

- Re-export exactly the runtime and type surface of `mitra-sdk@1.0.63-beta.39`,
  marked `@deprecated`, without adding browser-only interactions exports.
- Configure the legacy SDK from the same environment `createClient` resolves.
- Expose the complete native `sdk-core` module surface through direct service transports.
- Add authenticated Code Studio, Copilot, and Messenger transports.
- Add native live Agent sessions over authenticated HTTP input and SSE output channels.
- Forward Core Agent session transport preferences to the runtime SSE adapter.
- Add an anonymous Public Functions transport that omits authorization and app headers.
- Add anonymous polling for executions created by the public async Function route.
- Align the deprecated bridge with the `mitra-sdk` beta.39 version baked into the E2B runtime.
- Restrict Code Studio operations to the configured runtime app and add a `currentApp` facade.
- Align stable page and record envelopes with Core 0.2, bind app context to the configured app,
  and execute Custom Queries without a caller-selected Data Source.
- Leave request deadlines to the Server Function runtime by default while preserving opt-in
  `timeoutMs` deadlines.
- Document runtime authorization gaps and the pending Core 0.2.0-beta.0 release gate.

## 0.1.0

- Add environment-based Server Function client configuration.
- Add current user, entity, custom query, Server Function, and integration APIs.
- Add typed errors, request timeout, credential redaction, and package release automation.
- Compose shared API contracts and modules from `@mitralab.io/sdk-core`.
- Add commit- and digest-pinned SDK parity gates backed by the installed Core corpus.
