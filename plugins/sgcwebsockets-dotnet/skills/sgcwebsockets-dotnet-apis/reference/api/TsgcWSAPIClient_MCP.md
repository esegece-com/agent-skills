# TsgcWSAPIClient_MCP

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets
delphi unit: sgcAI

Add `using esegece.sgcWebSockets;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Overview

TsgcWSAPIClient_MCP component.

**TsgcWSAPIClient_MCP** implements a Model Context Protocol (MCP) consumer on top of sgcWebSockets networking components. It takes care of session negotiation, JSON-RPC request/response marshalling and convenience events so Delphi & Cbuilder applications can discover prompts, resources and tools exposed by any MCP-compliant server.

The client supports servers of the protocol version 2026-07-28 and of older versions, selecting the era automatically. See Protocol Versions, Multi Round-Trip Requests, Subscriptions, Tasks and Authorization.

### Configuration

- **Drop the component:** place **TsgcWSAPIClient_MCP** on a form/data-module.

- **Point to an MCP endpoint:** set **MCPOptions.HttpOptions.URL** to the server HTTP URL that exposes the protocol (for example `https://localhost:5001/mcp`). Configure TLS and logging through the nested **TLSOptions** and **LogOptions** objects if needed.

- **Or connect over stdio:** set **MCPOptions.Transport** to `aimcptrStdio` and configure **MCPOptions.StdioOptions** (Command, Arguments, WorkingDir, Environment) with the server executable to launch. The client spawns the process and exchanges newline-delimited JSON-RPC over its standard input/output, with no HTTP URL required. This is how you connect to a local MCP server spawned as a subprocess.

- **Describe the client:** populate **MCPOptions.ClientInfo** with the product Name, human-readable Title and semantic Version. These values are forwarded during the **initialize** handshake.

- **Secure the session:** configure **MCPOptions.AuthenticationOptions** when the server expects an API key or a custom HTTP header. The credentials are attached to every HTTP request, including streaming upgrades.

- **Tune keep-alive:** use **MCPOptions.HeartBeat** to enable the automatic `ping` cycle and define the preferred interval (seconds). The component internally calls **Ping** when the internal keep-alive timer fires.

- **Handle events:** subscribe to the events described later in order to log responses, accept/reject sessions or post-process payloads returned by the server.

## Properties

| Property | Type | Description |
| --- | --- | --- |
| `object Client { get; set; }` | `object` | |
| `TsgcAI_MCP_Client_Options MCPOptions { get; set; }` | [TsgcAI_MCP_Client_Options](../types/TsgcAI_MCP_Client_Options.md) | Centralises every runtime option for the MCP client (endpoint URL, TLS, authentication, client identity, heartbeat, transport, protocol era, multi round-trip requests, tasks, authorization). |
| `TsgcAI_MCP_ProtocolEra NegotiatedEra { get; }` | [TsgcAI_MCP_ProtocolEra](../types/TsgcAI_MCP_ProtocolEra.md) | Protocol era negotiated by the last **Initialize** (public, read only). |
| `string NegotiatedProtocolVersion { get; }` | `string` | Protocol version negotiated by the last **Initialize** (public, read only). |
| `TwsNotifyEvent NotifyEvents { get; set; }` | [TwsNotifyEvent](../types/TwsNotifyEvent.md) | |
| `TsgcAI_MCP_Response_ServerDiscover ServerDiscover { get; }` | [TsgcAI_MCP_Response_ServerDiscover](../types/TsgcAI_MCP_Response_ServerDiscover.md) | Result of `server/discover` received by the last **Initialize** (public, read only). |
| `TsgcAI_MCP_Session_Type Session { get; }` | [TsgcAI_MCP_Session_Type](../types/TsgcAI_MCP_Session_Type.md) | |
| `string URL { get; }` | `string` | |

## Events

| Event | Handler | Description |
| --- | --- | --- |
| `OnError` | [TsgcWSErrorEvent](../types/esegece.sgcWebSockets.TsgcWSErrorEvent.md) | |
| `OnMCPAuthorizationCredentials` | [TsgcAI_MCP_Client_OnAuthorizationCredentialsEvent](../types/TsgcAI_MCP_Client_OnAuthorizationCredentialsEvent.md) | Fires to load or store the credentials of an authorization server. |
| `OnMCPAuthorizationURL` | [TsgcAI_MCP_Client_OnAuthorizationURLEvent](../types/TsgcAI_MCP_Client_OnAuthorizationURLEvent.md) | Fires with the URL the user must open to authorize the client. |
| `OnMCPCompletionComplete` | [TsgcAI_MCP_Client_OnCompletionCompleteEvent](../types/TsgcAI_MCP_Client_OnCompletionCompleteEvent.md) | |
| `OnMCPDiscover` | [TsgcAI_MCP_Client_OnDiscoverEvent](../types/TsgcAI_MCP_Client_OnDiscoverEvent.md) | Fires when the server answers `server/discover` (protocol version 2026-07-28). |
| `OnMCPElicitationCreate` | [TsgcAI_MCP_Client_OnElicitationCreateEvent](../types/TsgcAI_MCP_Client_OnElicitationCreateEvent.md) | Fires when the server asks the user for additional input (`elicitation/create`). |
| `OnMCPInitialize` | [TsgcAI_MCP_Client_OnInitializeEvent](../types/TsgcAI_MCP_Client_OnInitializeEvent.md) | Fires when the server replies to the `initialize` handshake; inspect capabilities and set `Accept := False` to abort. |
| `OnMCPInputRequired` | [TsgcAI_MCP_Client_OnInputRequiredEvent](../types/TsgcAI_MCP_Client_OnInputRequiredEvent.md) | Fires when the server answers with `input_required` and the client must provide the requested inputs. |
| `OnMCPListChanged` | [TsgcAI_MCP_Client_OnListChangedEvent](../types/TsgcAI_MCP_Client_OnListChangedEvent.md) | Fires when the server notifies that the tools, prompts or resources list changed. |
| `OnMCPListPrompts` | [TsgcAI_MCP_Client_OnListPromptsEvent](../types/TsgcAI_MCP_Client_OnListPromptsEvent.md) | Receives the prompt templates catalogue returned by `prompts/list`. |
| `OnMCPListResourceTemplates` | [TsgcAI_MCP_Client_OnListResourceTemplatesEvent](../types/TsgcAI_MCP_Client_OnListResourceTemplatesEvent.md) | |
| `OnMCPListResources` | [TsgcAI_MCP_Client_OnListResourcesEvent](../types/TsgcAI_MCP_Client_OnListResourcesEvent.md) | Receives the resources catalogue returned by `resources/list`. |
| `OnMCPListRoots` | [TsgcAI_MCP_Client_OnListRootsEvent](../types/TsgcAI_MCP_Client_OnListRootsEvent.md) | Fires when the server asks the client for its filesystem roots (`roots/list`). |
| `OnMCPListTools` | [TsgcAI_MCP_Client_OnListToolsEvent](../types/TsgcAI_MCP_Client_OnListToolsEvent.md) | Receives the tools catalogue returned by `tools/list`. |
| `OnMCPLoggingMessage` | [TsgcAI_MCP_Client_OnLoggingMessageEvent](../types/TsgcAI_MCP_Client_OnLoggingMessageEvent.md) | |
| `OnMCPPing` | [TsgcAI_MCP_Client_OnPingEvent](../types/TsgcAI_MCP_Client_OnPingEvent.md) | Fires when the server acknowledges a `ping`. Useful for round-trip telemetry. |
| `OnMCPProgress` | [TsgcAI_MCP_Client_OnProgressEvent](../types/TsgcAI_MCP_Client_OnProgressEvent.md) | |
| `OnMCPResourcesUpdated` | [TsgcAI_MCP_Client_OnResourcesUpdatedEvent](../types/TsgcAI_MCP_Client_OnResourcesUpdatedEvent.md) | Fires when a watched resource changed (`notifications/resources/updated`). |
| `OnMCPResponsePrompt` | [TsgcAI_MCP_Client_OnResponsePromptEvent](../types/TsgcAI_MCP_Client_OnResponsePromptEvent.md) | Delivers the rendered prompt content returned by `prompts/get`. |
| `OnMCPResponseResource` | [TsgcAI_MCP_Client_OnResponseResourceEvent](../types/TsgcAI_MCP_Client_OnResponseResourceEvent.md) | Delivers the payload returned by `resources/read`, including streamed chunks. |
| `OnMCPResponseTool` | [TsgcAI_MCP_Client_OnResponseToolEvent](../types/TsgcAI_MCP_Client_OnResponseToolEvent.md) | Delivers the result of a `tools/call` invocation. |
| `OnMCPSamplingCreateMessage` | [TsgcAI_MCP_Client_OnSamplingCreateMessageEvent](../types/TsgcAI_MCP_Client_OnSamplingCreateMessageEvent.md) | Fires when the server asks the client to sample an LLM (`sampling/createMessage`). |
| `OnMCPStreamMessage` | [TsgcAI_MCP_Client_OnStreamMessageEvent](../types/TsgcAI_MCP_Client_OnStreamMessageEvent.md) | Fires once for each event the server sends on the streamable HTTP event stream, with the JSON-RPC message of that event. Set `Cancel := True` to stop reading the stream. |
| `OnMCPSubscriptionAcknowledged` | [TsgcAI_MCP_Client_OnSubscriptionAcknowledgedEvent](../types/TsgcAI_MCP_Client_OnSubscriptionAcknowledgedEvent.md) | Fires when the server accepts a subscription opened with `subscriptions/listen`. |
| `OnMCPSubscriptionClosed` | [TsgcAI_MCP_Client_OnSubscriptionClosedEvent](../types/TsgcAI_MCP_Client_OnSubscriptionClosedEvent.md) | Fires when a subscription ends. |
| `OnMCPTaskCompleted` | [TsgcAI_MCP_Client_OnTaskEvent](../types/TsgcAI_MCP_Client_OnTaskEvent.md) | Fires when a task reaches a terminal status (completed, failed or cancelled). |
| `OnMCPTaskCreated` | [TsgcAI_MCP_Client_OnTaskEvent](../types/TsgcAI_MCP_Client_OnTaskEvent.md) | Fires when a `tools/call` returns a task handle instead of the tool result. |
| `OnMCPTaskStatus` | [TsgcAI_MCP_Client_OnTaskEvent](../types/TsgcAI_MCP_Client_OnTaskEvent.md) | Fires when the status of a task changes. |
| `OnMCPToolChanged` | [TsgcAI_MCP_Client_OnToolChangedEvent](../types/TsgcAI_MCP_Client_OnToolChangedEvent.md) | Raised when a listed tool no longer matches its pin, or is new and not pinned automatically. |

## Methods

| Method | Returns | Description |
| --- | --- | --- |
| `TsgcAI_MCP_Response_ToolsCall CallTool(string aName, IsgcJSON aArguments)` | [TsgcAI_MCP_Response_ToolsCall](../types/TsgcAI_MCP_Response_ToolsCall.md) | Invokes a tool (`tools/call`) and returns the result. |
| `void ClearPins()` | `void` | Forgets every tool pin. |
| `void Complete(string aRefType, string aRefName, string aArgumentName, string aArgumentValue)` | `void` | Requests argument autocomplete suggestions from the server (`completion/complete`). |
| `void Discover()` | `void` | Sends a `server/discover` request and raises **OnMCPDiscover** with the result. |
| `void Dispose()` | `void` | |
| `IsgcJSON GetJSONInstance()` | [IsgcJSON](../types/IsgcJSON.md) | |
| `TsgcAI_MCP_Response_ToolsList GetToolsList(string aCursor)` | [TsgcAI_MCP_Response_ToolsList](../types/TsgcAI_MCP_Response_ToolsList.md) | Requests the tools catalogue (`tools/list`) and returns it, with tool pinning applied. |
| `bool Initialize()` | `bool` | Performs the MCP handshake and establishes the JSON-RPC session with the server. |
| `bool IsToolBlocked(string aName)` | `bool` | Tells whether tool pinning blocks a tool. |
| `void ListPrompts(string aCursor)` | `void` | Retrieves the available prompt templates from the server (`prompts/list`). |
| `void ListResourceTemplates(string aCursor)` | `void` | Enumerates resource template descriptors (`resources/templates/list`). |
| `void ListResources(string aCursor)` | `void` | Enumerates resource descriptors published by the server (`resources/list`). |
| `void ListTools(string aCursor)` | `void` | Requests the catalogue of tools published by the server (`tools/list`). |
| `void PinTool(string aName)` | `void` | Trusts the current definition of a tool. |
| `void Ping()` | `void` | Issues a JSON-RPC `ping` request to keep the session alive. |
| `void RequestPrompt(string aName, IsgcJSON aArguments)` | `void` | Obtains the rendered content of a prompt template (`prompts/get`). |
| `void RequestResource(string aUri)` | `void` | Reads the contents of a resource identified by URI (`resources/read`). |
| `void RequestTool(string aName, IsgcJSON aArguments)` | `void` | Invokes a named tool on the server (`tools/call`) with optional JSON arguments. |
| `void SetLoggingLevel(TsgcAI_MCP_LoggingLevel aLevel)` | `void` | |
| `void SubscribeResource(string aUri)` | `void` | Subscribes to change notifications for a specific resource (`resources/subscribe`). |
| `void SubscriptionsCancel(string aSubscriptionId)` | `void` | Cancels a subscription opened with **SubscriptionsListen**. |
| `string SubscriptionsListen(bool aToolsListChanged, bool aPromptsListChanged, bool aResourcesListChanged, IEnumerable<string> aResourceURIs)` | `string` | Opens a `subscriptions/listen` stream to receive notifications and returns the subscription id. |
| `void TasksCancel(string aTaskId)` | `void` | Asks the server to cancel a task (`tasks/cancel`). |
| `TsgcAI_MCP_TaskStatus TasksGet(string aTaskId)` | [TsgcAI_MCP_TaskStatus](../types/TsgcAI_MCP_TaskStatus.md) | Requests the status of a task (`tasks/get`) and returns it. |
| `void TasksUpdate(string aTaskId, TsgcAI_MCP_Client_InputRequests aInputResponses)` | `void` | Sends the answers of the inputs requested by a task (`tasks/update`). |
| `void TasksUpdate(string aTaskId, string aInputResponses)` | `void` | Sends the answers of the inputs requested by a task (`tasks/update`). |
| `void UnpinTool(string aName)` | `void` | Forgets the pin of a tool. |
| `void UnsubscribeResource(string aUri)` | `void` | Cancels a previous resource subscription (`resources/unsubscribe`). |

## Method details

### CallTool

Invokes a tool (`tools/call`) and returns the result.

```csharp
TsgcAI_MCP_Response_ToolsCall CallTool(string aName, IsgcJSON aArguments);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aName` | `string` | Name of the tool. |
| `aArguments` | `IsgcJSON` | Arguments of the tool, or `nil` when it takes none. |

**Returns:** The parsed `tools/call` response, owned by the caller. (`TsgcAI_MCP_Response_ToolsCall`)

**Remarks**

The synchronous version of RequestTool: it sends the same request and returns the response instead of raising **OnMCPResponseTool**. The caller frees the result. With the tasks extension enabled, a task created by the server is handled as with RequestTool.

When tool pinning is enabled and the tool is blocked, an exception is raised before anything is sent. See Tool Pinning.

### ClearPins

Forgets every tool pin.

```csharp
void ClearPins();
```

**Remarks**

Removes every pin and every seen fingerprint, also from **MCPOptions.ToolPinning.FileName** when it is set. The next list treats every tool as new.

### Complete

Requests argument autocomplete suggestions from the server (`completion/complete`).

```csharp
void Complete(string aRefType, string aRefName, string aArgumentName, string aArgumentValue);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aRefType` | `string` | Kind of the referenced object the user is editing. Typical values are `ref/prompt` or `ref/resource`. |
| `aRefName` | `string` | Name or URI of the referenced prompt or resource template whose argument is being completed. |
| `aArgumentName` | `string` | Name of the argument the user is currently typing. |
| `aArgumentValue` | `string` | Partial value already typed by the user. The server uses it as the prefix when ranking suggestions. |

**Remarks**

Sends the JSON-RPC `completion/complete` request. The response carries a list of suggested values (capped by the server, normally at 100 entries) along with a hasMore flag. Results are surfaced through the **OnMCPCompletionComplete** handler. The session must be in `aimcpstInitialized` state and the server must advertise the completions capability during `initialize`.

### Discover

Sends a `server/discover` request and raises **OnMCPDiscover** with the result.

```csharp
void Discover();
```

**Remarks**

Reads the server features of the protocol version 2026-07-28: supported versions, capabilities and instructions. **Initialize** already sends `server/discover` in the modern era, so call this method only to read the features again. The result of **Initialize** is kept in **ServerDiscover**.

See Protocol Versions.

### GetToolsList

Requests the tools catalogue (`tools/list`) and returns it, with tool pinning applied.

```csharp
TsgcAI_MCP_Response_ToolsList GetToolsList(string aCursor);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aCursor` | `string` | Cursor of the page to request, from NextCursor of the previous page. Empty for the first page. |

**Returns:** The parsed `tools/list` response, owned by the caller. (`TsgcAI_MCP_Response_ToolsList`)

**Remarks**

The synchronous version of ListTools: it sends the same request and returns the response instead of raising **OnMCPListTools**. The caller frees the result. When **MCPOptions.ToolPinning.Enabled** is True, the pins are checked and the blocked tools are removed from Tools. Use NextCursor of the result to request the next page. See Tool Pinning.

### Initialize

Performs the MCP handshake and establishes the JSON-RPC session with the server.

```csharp
bool Initialize();
```

**Returns:** True when the server accepts the handshake and the session has been fully negotiated; False when the request is refused or the OnMCPInitialize handler sets Accept := False. (`bool`)

**Remarks**

Sends the JSON-RPC `initialize` request using the identity declared in **MCPOptions.ClientInfo** and the protocol version supported by the component. The **OnMCPInitialize** event is fired so the application can inspect server capabilities and optionally abort the handshake. When accepted, the client posts the `notifications/initialized` notification, stores the server session id, and transitions the **Session** property to `aimcpstInitialized`. Calling **Initialize** on an already initialised session re-uses it, which makes the call idempotent and safe to invoke before any catalogue or execution request.

### IsToolBlocked

Tells whether tool pinning blocks a tool.

```csharp
bool IsToolBlocked(string aName);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aName` | `string` | Name of the tool. |

**Returns:** True when the tool is blocked. (`bool`)

**Remarks**

True when the tool was listed and its fingerprint differs from its pin, or it has no pin because it is new and was not accepted. Always False while **MCPOptions.ToolPinning.Enabled** is False. See Tool Pinning.

### ListPrompts

Retrieves the available prompt templates from the server (`prompts/list`).

```csharp
void ListPrompts(string aCursor);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aCursor` | `string` | Optional pagination cursor returned by a previous `prompts/list` response. Leave empty to request the first page. |

**Remarks**

Sends the JSON-RPC `prompts/list` request. The reply is dispatched through **OnMCPListPrompts** as a **TsgcAI_MCP_Response_PromptsList** instance describing each prompt Name, Title, Description and declared arguments. The session must be in `aimcpstInitialized` state. Use the returned cursor to iterate paginated catalogues on servers that expose large prompt libraries.

### ListResourceTemplates

Enumerates resource template descriptors (`resources/templates/list`).

```csharp
void ListResourceTemplates(string aCursor);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aCursor` | `string` | Optional pagination cursor returned by a previous `resources/templates/list` response. Leave empty to request the first page. |

**Remarks**

Sends the JSON-RPC `resources/templates/list` request. Resource templates are URI patterns (RFC 6570) that the server can expand into concrete resources. The reply is dispatched through the **OnMCPListResourceTemplates** handler as a **TsgcAI_MCP_Response_ResourcesTemplatesList** instance. The session must be in `aimcpstInitialized` state.

### ListResources

Enumerates resource descriptors published by the server (`resources/list`).

```csharp
void ListResources(string aCursor);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aCursor` | `string` | Optional pagination cursor returned by a previous `resources/list` response. Leave empty to request the first page. |

**Remarks**

Sends the JSON-RPC `resources/list` request. The reply is dispatched through **OnMCPListResources** as a **TsgcAI_MCP_Response_ResourcesList** instance describing each resource URI, MIME type, and annotations. The session must be in `aimcpstInitialized` state. Use the returned cursor to iterate large catalogues.

### ListTools

Requests the catalogue of tools published by the server (`tools/list`).

```csharp
void ListTools(string aCursor);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aCursor` | `string` | Optional pagination cursor returned by a previous `tools/list` response. Leave empty to request the first page. |

**Remarks**

Sends the JSON-RPC `tools/list` request. The reply is dispatched through **OnMCPListTools** as a **TsgcAI_MCP_Response_ToolsList** instance that exposes each tool Name, Title, Description and JSON schema. Use the `nextCursor` field of the response to iterate paginated catalogues. The session must be in `aimcpstInitialized` state; otherwise the call raises an exception.

### PinTool

Trusts the current definition of a tool.

```csharp
void PinTool(string aName);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aName` | `string` | Name of the tool. |

**Remarks**

Pins the fingerprint of the last list of the tool, so a blocked tool is unblocked. Call it after you reviewed the new definition. The pin is saved to **MCPOptions.ToolPinning.FileName** when it is set. Raises an exception for a tool that was never listed.

### Ping

Issues a JSON-RPC `ping` request to keep the session alive.

```csharp
void Ping();
```

**Remarks**

Sends a `ping` JSON-RPC request and raises **OnMCPPing** when the server replies. The session must be in `aimcpstInitialized` state. When **MCPOptions.HeartBeat.Enabled** is True the component fires this method automatically at the configured interval, so manual calls are only required when implementing custom watchdog logic or measuring round-trip latency.

### RequestPrompt

Obtains the rendered content of a prompt template (`prompts/get`).

```csharp
void RequestPrompt(string aName, IsgcJSON aArguments);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aName` | `string` | Identifier of the prompt to render, as published by the server in its `prompts/list` catalogue. |
| `aArguments` | `IsgcJSON` | Optional JSON payload supplying the values declared by the prompt. Pass `nil` for prompts that take no arguments. |

**Remarks**

Sends the JSON-RPC `prompts/get` request. The server substitutes the supplied arguments into the template and returns a sequence of role-tagged messages. Results arrive through **OnMCPResponsePrompt** as a **TsgcAI_MCP_Response_PromptsGet** instance. The session must be in `aimcpstInitialized` state.

### RequestResource

Reads the contents of a resource identified by URI (`resources/read`).

```csharp
void RequestResource(string aUri);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aUri` | `string` | URI of the resource to read, as advertised by the server in its `resources/list` catalogue (for example `file:///project/src/main.rs`). |

**Remarks**

Sends the JSON-RPC `resources/read` request. The server returns one or more resource entries, each carrying either textual content or Base64-encoded binary data. Responses are dispatched through **OnMCPResponseResource** and streamed chunks are surfaced through **OnMCPStreamMessage** when **MCPOptions.Transport** is `aimcptrHttpStreamable`. The session must be in `aimcpstInitialized` state.

### RequestTool

Invokes a named tool on the server (`tools/call`) with optional JSON arguments.

```csharp
void RequestTool(string aName, IsgcJSON aArguments);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aName` | `string` | Identifier of the tool to invoke, as published by the server in its `tools/list` catalogue. |
| `aArguments` | `IsgcJSON` | Optional JSON payload carrying the arguments required by the tool. Pass `nil` when the tool takes no arguments. |

**Remarks**

Issues the JSON-RPC `tools/call` request. The server executes the tool and returns structured content (text, images, or embedded resources). Results are delivered through **OnMCPResponseTool** as a **TsgcAI_MCP_Response_ToolsCall** instance. The session must be in `aimcpstInitialized` state. Build aArguments using the helpers exposed by **TsgcJSON**/**IsgcJSON** and reuse a single instance across calls by clearing it between requests.

### SubscribeResource

Subscribes to change notifications for a specific resource (`resources/subscribe`).

```csharp
void SubscribeResource(string aUri);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aUri` | `string` | URI of the resource to watch. Must match one of the URIs advertised by the server in its `resources/list` catalogue. |

**Remarks**

Sends the JSON-RPC `resources/subscribe` request. When the server detects that the resource has changed it dispatches a `notifications/resources/updated` notification which the component surfaces through the **OnMCPResourcesUpdated** handler. Call **RequestResource** inside the notification to pull the fresh payload. The server must advertise the resources.subscribe capability during `initialize`; otherwise the request fails with a JSON-RPC error.

### SubscriptionsCancel

Cancels a subscription opened with **SubscriptionsListen**.

```csharp
void SubscriptionsCancel(string aSubscriptionId);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aSubscriptionId` | `string` | Id returned by **SubscriptionsListen**. |

**Remarks**

Requires the protocol version 2026-07-28; in the legacy era the method raises an exception. With HTTP the stream is closed; with stdio the client sends `notifications/cancelled`. **OnMCPSubscriptionClosed** is raised when the subscription ends. All subscriptions are cancelled automatically by **Initialize** and when the component is destroyed.

See Subscriptions.

### SubscriptionsListen

Opens a `subscriptions/listen` stream to receive notifications and returns the subscription id.

```csharp
string SubscriptionsListen(bool aToolsListChanged, bool aPromptsListChanged, bool aResourcesListChanged, IEnumerable<string> aResourceURIs);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aToolsListChanged` | `bool` | Receive `notifications/tools/list_changed`. |
| `aPromptsListChanged` | `bool` | Receive `notifications/prompts/list_changed`. |
| `aResourcesListChanged` | `bool` | Receive `notifications/resources/list_changed`. |
| `aResourceURIs` | `IEnumerable<string>` | Optional list of resource URIs whose `notifications/resources/updated` you want to receive. |

**Remarks**

Requires the protocol version 2026-07-28; in the legacy era the method raises an exception. The server acknowledges the subscription with **OnMCPSubscriptionAcknowledged**; list changes are raised with **OnMCPListChanged** and resource updates with **OnMCPResourcesUpdated**. With HTTP each subscription runs in its own background thread; with stdio it shares the pipe of the server process.

See Subscriptions.

### TasksCancel

Asks the server to cancel a task (`tasks/cancel`).

```csharp
void TasksCancel(string aTaskId);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aTaskId` | `string` | Id of the task. |

**Remarks**

Requires the protocol version 2026-07-28; in the legacy era the method raises an exception. The poller of the task is stopped. The final status is reported by the server as `cancelled`.

See Tasks.

### TasksGet

Requests the status of a task (`tasks/get`) and returns it.

```csharp
TsgcAI_MCP_TaskStatus TasksGet(string aTaskId);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aTaskId` | `string` | Id of the task, from **OnMCPTaskCreated**. |

**Remarks**

Requires the protocol version 2026-07-28; in the legacy era the method raises an exception. Raises **OnMCPTaskStatus** with the full task and returns `aimcptskWorking`, `aimcptskInputRequired`, `aimcptskCompleted`, `aimcptskFailed` or `aimcptskCancelled`. Use it when **MCPOptions.Tasks.AutoPoll** is False.

See Tasks.

### TasksUpdate

Sends the answers of the inputs requested by a task (`tasks/update`).

```csharp
void TasksUpdate(string aTaskId, TsgcAI_MCP_Client_InputRequests aInputResponses);
void TasksUpdate(string aTaskId, string aInputResponses);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aTaskId` | `string` | Id of the task. |
| `aInputResponses` | `TsgcAI_MCP_Client_InputRequests` | Answers of the requested inputs, as an input requests object or as raw JSON. |

**Remarks**

Requires the protocol version 2026-07-28; in the legacy era the method raises an exception. The poller calls it automatically when a task is `input_required` and the inputs are answered by the legacy handlers or **OnMCPInputRequired**. Call it yourself when **MCPOptions.Tasks.AutoPoll** is False. The string overload takes the raw JSON object with one member per input key.

See Tasks.

### UnpinTool

Forgets the pin of a tool.

```csharp
void UnpinTool(string aName);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aName` | `string` | Name of the tool. |

**Remarks**

Removes the pin and the last seen fingerprint of the tool. The next list treats it as a new tool: it is pinned when **AutoPinNewTools** is True, otherwise it goes through OnMCPToolChanged.

### UnsubscribeResource

Cancels a previous resource subscription (`resources/unsubscribe`).

```csharp
void UnsubscribeResource(string aUri);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aUri` | `string` | URI of the resource whose subscription should be terminated. Must match a URI previously passed to **SubscribeResource**. |

**Remarks**

Sends the JSON-RPC `resources/unsubscribe` request so the server stops emitting `notifications/resources/updated` notifications for the given URI. Call this method during teardown, when the user navigates away from the resource, or before closing the transport. Unsubscribing a URI that was never subscribed is a no-op at the client level and may return an error from the server.

