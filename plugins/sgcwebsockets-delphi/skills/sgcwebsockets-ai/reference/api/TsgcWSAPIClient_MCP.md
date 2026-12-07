# TsgcWSAPIClient_MCP

unit: sgcAI
Edition: Enterprise

Add `sgcAI` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Overview

TsgcWSAPIClient_MCP component.

**TsgcWSAPIClient_MCP** implements a Model Context Protocol (MCP) consumer on top of sgcWebSockets networking components. It takes care of session negotiation, JSON-RPC request/response marshalling and convenience events so Delphi & Cbuilder applications can discover prompts, resources and tools exposed by any MCP-compliant server.

The client supports servers of the protocol version 2026-07-28 and of older versions, selecting the era automatically. See Protocol Versions, Multi Round-Trip Requests, Subscriptions, Tasks and Authorization.

### Configuration

- **Drop the component:** place **TsgcWSAPIClient_MCP** on a form/data-module.

- **Point to an MCP endpoint:** set **MCPOptions.HttpOptions.URL** to the server HTTP URL that exposes the protocol (for example `https://localhost:5001/mcp`). Configure TLS and logging through the nested **TLSOptions** and **LogOptions** objects if needed.

- **Or connect over stdio:** set **MCPOptions.Transport** to `aimcptrStdio` and configure **MCPOptions.StdioOptions** (*Command*, *Arguments*, *WorkingDir*, *Environment*) with the server executable to launch. The client spawns the process and exchanges newline-delimited JSON-RPC over its standard input/output, with no HTTP URL required. This is how you connect to a local MCP server spawned as a subprocess.

- **Describe the client:** populate **MCPOptions.ClientInfo** with the product *Name*, human-readable *Title* and semantic *Version*. These values are forwarded during the **initialize** handshake.

- **Secure the session:** configure **MCPOptions.AuthenticationOptions** when the server expects an API key or a custom HTTP header. The credentials are attached to every HTTP request, including streaming upgrades.

- **Tune keep-alive:** use **MCPOptions.HeartBeat** to enable the automatic `ping` cycle and define the preferred interval (seconds). The component internally calls **Ping** when the internal keep-alive timer fires.

- **Handle events:** subscribe to the events described later in order to log responses, accept/reject sessions or post-process payloads returned by the server.

## Properties

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `MCPOptions: TsgcAI_MCP_Client_Options` | [TsgcAI_MCP_Client_Options](../types/TsgcAI_MCP_Client_Options.md) | `__property TsgcAI_MCP_Client_Options * MCPOptions;` | Centralises every runtime option for the MCP client (endpoint URL, TLS, authentication, client identity, heartbeat, transport, protocol era, multi round-trip requests, tasks, authorization). |
| `Version: String (read-only)` | `String` | `__property UnicodeString Version /* read-only */;` | Read-only semantic version of the MCP client component. |
| `Session: TsgcAI_MCP_Session_Type (read-only)` | [TsgcAI_MCP_Session_Type](../types/TsgcAI_MCP_Session_Type.md) | `__property TsgcAI_MCP_Session_Type Session /* read-only */;` |  |
| `NegotiatedEra: TsgcAI_MCP_ProtocolEra (read-only)` | [TsgcAI_MCP_ProtocolEra](../types/TsgcAI_MCP_ProtocolEra.md) | `__property TsgcAI_MCP_ProtocolEra NegotiatedEra /* read-only */;` | Protocol era negotiated by the last **Initialize** (public, read only). |
| `NegotiatedProtocolVersion: string (read-only)` | `string` | `__property UnicodeString NegotiatedProtocolVersion /* read-only */;` | Protocol version negotiated by the last **Initialize** (public, read only). |
| `ServerDiscover: TsgcAI_MCP_Response_ServerDiscover (read-only)` | [TsgcAI_MCP_Response_ServerDiscover](../types/TsgcAI_MCP_Response_ServerDiscover.md) | `__property TsgcAI_MCP_Response_ServerDiscover * ServerDiscover /* read-only */;` | Result of `server/discover` received by the last **Initialize** (public, read only). |
| `Client: TsgcWSComponent_WSClient` | [TsgcWSComponent_WSClient](../types/TsgcWSComponent_WSClient.md) | `__property TsgcWSComponent_WSClient * Client;` |  |
| `Throttle: TsgcWSAPIThrottle_Options` | [TsgcWSAPIThrottle_Options](../types/TsgcWSAPIThrottle_Options.md) | `__property TsgcWSAPIThrottle_Options * Throttle;` |  |
| `URL: String (read-only)` | `String` | `__property UnicodeString URL /* read-only */;` |  |
| `RawMessages: Boolean` | `Boolean` | `__property bool RawMessages;` |  |
| `QueueMessages: Boolean` | `Boolean` | `__property bool QueueMessages;` |  |
| `LastError: string (read-only)` | `string` | `__property UnicodeString LastError /* read-only */;` |  |

## Events

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `OnMCPInitialize: TsgcAI_MCP_Client_OnInitializeEvent` | [TsgcAI_MCP_Client_OnInitializeEvent](../types/TsgcAI_MCP_Client_OnInitializeEvent.md) | `__property TsgcAI_MCP_Client_OnInitializeEvent OnMCPInitialize;` | Fires when the server replies to the `initialize` handshake; inspect capabilities and set `Accept := False` to abort. |
| `OnMCPPing: TsgcAI_MCP_Client_OnPingEvent` | [TsgcAI_MCP_Client_OnPingEvent](../types/TsgcAI_MCP_Client_OnPingEvent.md) | `__property TsgcAI_MCP_Client_OnPingEvent OnMCPPing;` | Fires when the server acknowledges a `ping`. Useful for round-trip telemetry. |
| `OnMCPListTools: TsgcAI_MCP_Client_OnListToolsEvent` | [TsgcAI_MCP_Client_OnListToolsEvent](../types/TsgcAI_MCP_Client_OnListToolsEvent.md) | `__property TsgcAI_MCP_Client_OnListToolsEvent OnMCPListTools;` | Receives the tools catalogue returned by `tools/list`. |
| `OnMCPResponseTool: TsgcAI_MCP_Client_OnResponseToolEvent` | [TsgcAI_MCP_Client_OnResponseToolEvent](../types/TsgcAI_MCP_Client_OnResponseToolEvent.md) | `__property TsgcAI_MCP_Client_OnResponseToolEvent OnMCPResponseTool;` | Delivers the result of a `tools/call` invocation. |
| `OnMCPListPrompts: TsgcAI_MCP_Client_OnListPromptsEvent` | [TsgcAI_MCP_Client_OnListPromptsEvent](../types/TsgcAI_MCP_Client_OnListPromptsEvent.md) | `__property TsgcAI_MCP_Client_OnListPromptsEvent OnMCPListPrompts;` | Receives the prompt templates catalogue returned by `prompts/list`. |
| `OnMCPResponsePrompt: TsgcAI_MCP_Client_OnResponsePromptEvent` | [TsgcAI_MCP_Client_OnResponsePromptEvent](../types/TsgcAI_MCP_Client_OnResponsePromptEvent.md) | `__property TsgcAI_MCP_Client_OnResponsePromptEvent OnMCPResponsePrompt;` | Delivers the rendered prompt content returned by `prompts/get`. |
| `OnMCPListResources: TsgcAI_MCP_Client_OnListResourcesEvent` | [TsgcAI_MCP_Client_OnListResourcesEvent](../types/TsgcAI_MCP_Client_OnListResourcesEvent.md) | `__property TsgcAI_MCP_Client_OnListResourcesEvent OnMCPListResources;` | Receives the resources catalogue returned by `resources/list`. |
| `OnMCPResponseResource: TsgcAI_MCP_Client_OnResponseResourceEvent` | [TsgcAI_MCP_Client_OnResponseResourceEvent](../types/TsgcAI_MCP_Client_OnResponseResourceEvent.md) | `__property TsgcAI_MCP_Client_OnResponseResourceEvent OnMCPResponseResource;` | Delivers the payload returned by `resources/read`, including streamed chunks. |
| `OnMCPListRoots: TsgcAI_MCP_Client_OnListRootsEvent` | [TsgcAI_MCP_Client_OnListRootsEvent](../types/TsgcAI_MCP_Client_OnListRootsEvent.md) | `__property TsgcAI_MCP_Client_OnListRootsEvent OnMCPListRoots;` | Fires when the server asks the client for its filesystem roots (`roots/list`). |
| `OnMCPSamplingCreateMessage: TsgcAI_MCP_Client_OnSamplingCreateMessageEvent` | [TsgcAI_MCP_Client_OnSamplingCreateMessageEvent](../types/TsgcAI_MCP_Client_OnSamplingCreateMessageEvent.md) | `__property TsgcAI_MCP_Client_OnSamplingCreateMessageEvent OnMCPSamplingCreateMessage;` | Fires when the server asks the client to sample an LLM (`sampling/createMessage`). |
| `OnMCPElicitationCreate: TsgcAI_MCP_Client_OnElicitationCreateEvent` | [TsgcAI_MCP_Client_OnElicitationCreateEvent](../types/TsgcAI_MCP_Client_OnElicitationCreateEvent.md) | `__property TsgcAI_MCP_Client_OnElicitationCreateEvent OnMCPElicitationCreate;` | Fires when the server asks the user for additional input (`elicitation/create`). |
| `OnMCPStreamMessage: TsgcAI_MCP_Client_OnStreamMessageEvent` | [TsgcAI_MCP_Client_OnStreamMessageEvent](../types/TsgcAI_MCP_Client_OnStreamMessageEvent.md) | `__property TsgcAI_MCP_Client_OnStreamMessageEvent OnMCPStreamMessage;` | Fires once for each event the server sends on the streamable HTTP event stream, with the JSON-RPC message of that event. Set `Cancel := True` to stop reading the stream. |
| `OnMCPLoggingMessage: TsgcAI_MCP_Client_OnLoggingMessageEvent` | [TsgcAI_MCP_Client_OnLoggingMessageEvent](../types/TsgcAI_MCP_Client_OnLoggingMessageEvent.md) | `__property TsgcAI_MCP_Client_OnLoggingMessageEvent OnMCPLoggingMessage;` |  |
| `OnMCPProgress: TsgcAI_MCP_Client_OnProgressEvent` | [TsgcAI_MCP_Client_OnProgressEvent](../types/TsgcAI_MCP_Client_OnProgressEvent.md) | `__property TsgcAI_MCP_Client_OnProgressEvent OnMCPProgress;` |  |
| `OnMCPDiscover: TsgcAI_MCP_Client_OnDiscoverEvent` | [TsgcAI_MCP_Client_OnDiscoverEvent](../types/TsgcAI_MCP_Client_OnDiscoverEvent.md) | `__property TsgcAI_MCP_Client_OnDiscoverEvent OnMCPDiscover;` | Fires when the server answers `server/discover` (protocol version 2026-07-28). |
| `OnMCPListChanged: TsgcAI_MCP_Client_OnListChangedEvent` | [TsgcAI_MCP_Client_OnListChangedEvent](../types/TsgcAI_MCP_Client_OnListChangedEvent.md) | `__property TsgcAI_MCP_Client_OnListChangedEvent OnMCPListChanged;` | Fires when the server notifies that the tools, prompts or resources list changed. |
| `OnMCPInputRequired: TsgcAI_MCP_Client_OnInputRequiredEvent` | [TsgcAI_MCP_Client_OnInputRequiredEvent](../types/TsgcAI_MCP_Client_OnInputRequiredEvent.md) | `__property TsgcAI_MCP_Client_OnInputRequiredEvent OnMCPInputRequired;` | Fires when the server answers with `input_required` and the client must provide the requested inputs. |
| `OnMCPSubscriptionAcknowledged: TsgcAI_MCP_Client_OnSubscriptionAcknowledgedEvent` | [TsgcAI_MCP_Client_OnSubscriptionAcknowledgedEvent](../types/TsgcAI_MCP_Client_OnSubscriptionAcknowledgedEvent.md) | `__property TsgcAI_MCP_Client_OnSubscriptionAcknowledgedEvent OnMCPSubscriptionAcknowledged;` | Fires when the server accepts a subscription opened with `subscriptions/listen`. |
| `OnMCPSubscriptionClosed: TsgcAI_MCP_Client_OnSubscriptionClosedEvent` | [TsgcAI_MCP_Client_OnSubscriptionClosedEvent](../types/TsgcAI_MCP_Client_OnSubscriptionClosedEvent.md) | `__property TsgcAI_MCP_Client_OnSubscriptionClosedEvent OnMCPSubscriptionClosed;` | Fires when a subscription ends. |
| `OnMCPResourcesUpdated: TsgcAI_MCP_Client_OnResourcesUpdatedEvent` | [TsgcAI_MCP_Client_OnResourcesUpdatedEvent](../types/TsgcAI_MCP_Client_OnResourcesUpdatedEvent.md) | `__property TsgcAI_MCP_Client_OnResourcesUpdatedEvent OnMCPResourcesUpdated;` | Fires when a watched resource changed (`notifications/resources/updated`). |
| `OnMCPTaskCreated: TsgcAI_MCP_Client_OnTaskEvent` | [TsgcAI_MCP_Client_OnTaskEvent](../types/TsgcAI_MCP_Client_OnTaskEvent.md) | `__property TsgcAI_MCP_Client_OnTaskEvent OnMCPTaskCreated;` | Fires when a `tools/call` returns a task handle instead of the tool result. |
| `OnMCPTaskStatus: TsgcAI_MCP_Client_OnTaskEvent` | [TsgcAI_MCP_Client_OnTaskEvent](../types/TsgcAI_MCP_Client_OnTaskEvent.md) | `__property TsgcAI_MCP_Client_OnTaskEvent OnMCPTaskStatus;` | Fires when the status of a task changes. |
| `OnMCPTaskCompleted: TsgcAI_MCP_Client_OnTaskEvent` | [TsgcAI_MCP_Client_OnTaskEvent](../types/TsgcAI_MCP_Client_OnTaskEvent.md) | `__property TsgcAI_MCP_Client_OnTaskEvent OnMCPTaskCompleted;` | Fires when a task reaches a terminal status (completed, failed or cancelled). |
| `OnMCPToolChanged: TsgcAI_MCP_Client_OnToolChangedEvent` | [TsgcAI_MCP_Client_OnToolChangedEvent](../types/TsgcAI_MCP_Client_OnToolChangedEvent.md) | `__property TsgcAI_MCP_Client_OnToolChangedEvent OnMCPToolChanged;` | Raised when a listed tool no longer matches its pin, or is new and not pinned automatically. |
| `OnMCPAuthorizationURL: TsgcAI_MCP_Client_OnAuthorizationURLEvent` | [TsgcAI_MCP_Client_OnAuthorizationURLEvent](../types/TsgcAI_MCP_Client_OnAuthorizationURLEvent.md) | `__property TsgcAI_MCP_Client_OnAuthorizationURLEvent OnMCPAuthorizationURL;` | Fires with the URL the user must open to authorize the client. |
| `OnMCPAuthorizationCredentials: TsgcAI_MCP_Client_OnAuthorizationCredentialsEvent` | [TsgcAI_MCP_Client_OnAuthorizationCredentialsEvent](../types/TsgcAI_MCP_Client_OnAuthorizationCredentialsEvent.md) | `__property TsgcAI_MCP_Client_OnAuthorizationCredentialsEvent OnMCPAuthorizationCredentials;` | Fires to load or store the credentials of an authorization server. |
| `OnMCPListResourceTemplates: TsgcAI_MCP_Client_OnListResourceTemplatesEvent` | [TsgcAI_MCP_Client_OnListResourceTemplatesEvent](../types/TsgcAI_MCP_Client_OnListResourceTemplatesEvent.md) | `__property TsgcAI_MCP_Client_OnListResourceTemplatesEvent OnMCPListResourceTemplates;` |  |
| `OnMCPCompletionComplete: TsgcAI_MCP_Client_OnCompletionCompleteEvent` | [TsgcAI_MCP_Client_OnCompletionCompleteEvent](../types/TsgcAI_MCP_Client_OnCompletionCompleteEvent.md) | `__property TsgcAI_MCP_Client_OnCompletionCompleteEvent OnMCPCompletionComplete;` |  |
| `OnConnect: TsgcWSConnectEvent` | [TsgcWSConnectEvent](../types/TsgcWSConnectEvent.md) | `__property TsgcWSConnectEvent OnConnect;` |  |
| `OnDisconnect: TsgcWSDisconnectEvent` | [TsgcWSDisconnectEvent](../types/TsgcWSDisconnectEvent.md) | `__property TsgcWSDisconnectEvent OnDisconnect;` |  |
| `OnMessage: TsgcWSMessageEvent` | [TsgcWSMessageEvent](../types/TsgcWSMessageEvent.md) | `__property TsgcWSMessageEvent OnMessage;` |  |
| `OnBinary: TsgcWSBinaryEvent` | [TsgcWSBinaryEvent](../types/TsgcWSBinaryEvent.md) | `__property TsgcWSBinaryEvent OnBinary;` |  |
| `OnFragmented: TsgcWSFragmentedEvent` | [TsgcWSFragmentedEvent](../types/TsgcWSFragmentedEvent.md) | `__property TsgcWSFragmentedEvent OnFragmented;` |  |
| `OnError: TsgcWSErrorEvent` | [TsgcWSErrorEvent](../types/TsgcWSErrorEvent.md) | `__property TsgcWSErrorEvent OnError;` |  |
| `OnException: TsgcExceptionEvent` | [TsgcExceptionEvent](../types/TsgcExceptionEvent.md) | `__property TsgcExceptionEvent OnException;` |  |
| `OnSendBufferFull: TsgcWSSendBufferFullEvent` | [TsgcWSSendBufferFullEvent](../types/TsgcWSSendBufferFullEvent.md) | `__property TsgcWSSendBufferFullEvent OnSendBufferFull;` |  |
| `OnQueueDrained: TsgcWSQueueDrainedEvent` | [TsgcWSQueueDrainedEvent](../types/TsgcWSQueueDrainedEvent.md) | `__property TsgcWSQueueDrainedEvent OnQueueDrained;` |  |

## Methods

Delphi

```pascal
procedure Discover;
function SubscriptionsListen(aToolsListChanged, aPromptsListChanged, aResourcesListChanged: Boolean; const aResourceURIs: TStrings = nil): string;
procedure SubscriptionsCancel(const aSubscriptionId: string);
function TasksGet(const aTaskId: string): TsgcAI_MCP_TaskStatus;
procedure TasksUpdate(const aTaskId: string; const aInputResponses: TsgcAI_MCP_Client_InputRequests);
procedure TasksUpdate(const aTaskId, aInputResponses: string);
procedure TasksCancel(const aTaskId: string);
procedure Ping;
function Initialize: Boolean;
procedure ListTools(const aCursor: string = '');
procedure RequestTool(const aName: string; const aArguments: IsgcJSON = nil);
procedure ListPrompts(const aCursor: string = '');
procedure RequestPrompt(const aName: string; const aArguments: IsgcJSON = nil);
procedure ListResources(const aCursor: string = '');
procedure RequestResource(const aUri: string);
procedure ListResourceTemplates(const aCursor: string = '');
procedure SubscribeResource(const aUri: string);
procedure UnsubscribeResource(const aUri: string);
procedure SetLoggingLevel(aLevel: TsgcAI_MCP_LoggingLevel);
procedure Complete(const aRefType, aRefName, aArgumentName, aArgumentValue: string);
function GetToolsList(const aCursor: string = ''): TsgcAI_MCP_Response_ToolsList;
function CallTool(const aName: string; const aArguments: IsgcJSON = nil): TsgcAI_MCP_Response_ToolsCall;
function IsToolBlocked(const aName: string): Boolean;
procedure PinTool(const aName: string);
procedure UnpinTool(const aName: string);
procedure ClearPins;
procedure BeforeDestruction;
procedure QueueClear;
```

C++Builder

```cpp
void __fastcall Discover();
UnicodeString __fastcall SubscriptionsListen(bool aToolsListChanged, bool aPromptsListChanged, bool aResourcesListChanged, TStrings * const aResourceURIs = nil);
void __fastcall SubscriptionsCancel(const UnicodeString aSubscriptionId);
TsgcAI_MCP_TaskStatus __fastcall TasksGet(const UnicodeString aTaskId);
void __fastcall TasksUpdate(const UnicodeString aTaskId, TsgcAI_MCP_Client_InputRequests * const aInputResponses);
void __fastcall TasksUpdate(const UnicodeString aTaskId, const UnicodeString aInputResponses);
void __fastcall TasksCancel(const UnicodeString aTaskId);
void __fastcall Ping();
bool __fastcall Initialize();
void __fastcall ListTools(const UnicodeString aCursor = '');
void __fastcall RequestTool(const UnicodeString aName, const _di_IsgcJSON aArguments = nil);
void __fastcall ListPrompts(const UnicodeString aCursor = '');
void __fastcall RequestPrompt(const UnicodeString aName, const _di_IsgcJSON aArguments = nil);
void __fastcall ListResources(const UnicodeString aCursor = '');
void __fastcall RequestResource(const UnicodeString aUri);
void __fastcall ListResourceTemplates(const UnicodeString aCursor = '');
void __fastcall SubscribeResource(const UnicodeString aUri);
void __fastcall UnsubscribeResource(const UnicodeString aUri);
void __fastcall SetLoggingLevel(TsgcAI_MCP_LoggingLevel aLevel);
void __fastcall Complete(const UnicodeString aRefType, const UnicodeString aRefName, const UnicodeString aArgumentName, const UnicodeString aArgumentValue);
TsgcAI_MCP_Response_ToolsList * __fastcall GetToolsList(const UnicodeString aCursor = '');
TsgcAI_MCP_Response_ToolsCall * __fastcall CallTool(const UnicodeString aName, const _di_IsgcJSON aArguments = nil);
bool __fastcall IsToolBlocked(const UnicodeString aName);
void __fastcall PinTool(const UnicodeString aName);
void __fastcall UnpinTool(const UnicodeString aName);
void __fastcall ClearPins();
void __fastcall BeforeDestruction();
void __fastcall QueueClear();
```

| Methods | Description |
| --- | --- |
| `Discover` | Sends a `server/discover` request and raises **OnMCPDiscover** with the result. |
| `SubscriptionsListen` | Opens a `subscriptions/listen` stream to receive notifications and returns the subscription id. |
| `SubscriptionsCancel` | Cancels a subscription opened with **SubscriptionsListen**. |
| `TasksGet` | Requests the status of a task (`tasks/get`) and returns it. |
| `TasksUpdate` | Sends the answers of the inputs requested by a task (`tasks/update`). |
| `TasksCancel` | Asks the server to cancel a task (`tasks/cancel`). |
| `Ping` | Issues a JSON-RPC `ping` request to keep the session alive. |
| `Initialize` | Performs the MCP handshake and establishes the JSON-RPC session with the server. |
| `ListTools` | Requests the catalogue of tools published by the server (`tools/list`). |
| `RequestTool` | Invokes a named tool on the server (`tools/call`) with optional JSON arguments. |
| `ListPrompts` | Retrieves the available prompt templates from the server (`prompts/list`). |
| `RequestPrompt` | Obtains the rendered content of a prompt template (`prompts/get`). |
| `ListResources` | Enumerates resource descriptors published by the server (`resources/list`). |
| `RequestResource` | Reads the contents of a resource identified by URI (`resources/read`). |
| `ListResourceTemplates` | Enumerates resource template descriptors (`resources/templates/list`). |
| `SubscribeResource` | Subscribes to change notifications for a specific resource (`resources/subscribe`). |
| `UnsubscribeResource` | Cancels a previous resource subscription (`resources/unsubscribe`). |
| `Complete` | Requests argument autocomplete suggestions from the server (`completion/complete`). |
| `GetToolsList` | Requests the tools catalogue (`tools/list`) and returns it, with tool pinning applied. |
| `CallTool` | Invokes a tool (`tools/call`) and returns the result. |
| `IsToolBlocked` | Tells whether tool pinning blocks a tool. |
| `PinTool` | Trusts the current definition of a tool. |
| `UnpinTool` | Forgets the pin of a tool. |
| `ClearPins` | Forgets every tool pin. |

## Method details

### Discover

Sends a `server/discover` request and raises **OnMCPDiscover** with the result.

```pascal
procedure Discover;
```

```cpp
void __fastcall Discover();
```

**Remarks**

Reads the server features of the protocol version 2026-07-28: supported versions, capabilities and instructions. **Initialize** already sends `server/discover` in the modern era, so call this method only to read the features again. The result of **Initialize** is kept in **ServerDiscover**.

See Protocol Versions.

**Example**

```pascal
MCP.OnMCPDiscover := MCPDiscover;
MCP.Discover;
```

### SubscriptionsListen

Opens a `subscriptions/listen` stream to receive notifications and returns the subscription id.

```pascal
function SubscriptionsListen(aToolsListChanged, aPromptsListChanged, aResourcesListChanged: Boolean; const aResourceURIs: TStrings = nil): string;
```

```cpp
UnicodeString __fastcall SubscriptionsListen(bool aToolsListChanged, bool aPromptsListChanged, bool aResourcesListChanged, TStrings * const aResourceURIs = nil);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aToolsListChanged` | `Boolean` | Receive `notifications/tools/list_changed`. |
| `aPromptsListChanged` | `Boolean` | Receive `notifications/prompts/list_changed`. |
| `aResourcesListChanged` | `Boolean` | Receive `notifications/resources/list_changed`. |
| `aResourceURIs` | `const TStrings` | Optional list of resource URIs whose `notifications/resources/updated` you want to receive. |

**Remarks**

Requires the protocol version 2026-07-28; in the legacy era the method raises an exception. The server acknowledges the subscription with **OnMCPSubscriptionAcknowledged**; list changes are raised with **OnMCPListChanged** and resource updates with **OnMCPResourcesUpdated**. With HTTP each subscription runs in its own background thread; with stdio it shares the pipe of the server process.

See Subscriptions.

**Example**

```pascal
vId := MCP.SubscriptionsListen(True, True, False);
```

### SubscriptionsCancel

Cancels a subscription opened with **SubscriptionsListen**.

```pascal
procedure SubscriptionsCancel(const aSubscriptionId: string);
```

```cpp
void __fastcall SubscriptionsCancel(const UnicodeString aSubscriptionId);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aSubscriptionId` | `const string` | Id returned by **SubscriptionsListen**. |

**Remarks**

Requires the protocol version 2026-07-28; in the legacy era the method raises an exception. With HTTP the stream is closed; with stdio the client sends `notifications/cancelled`. **OnMCPSubscriptionClosed** is raised when the subscription ends. All subscriptions are cancelled automatically by **Initialize** and when the component is destroyed.

See Subscriptions.

**Example**

```pascal
MCP.SubscriptionsCancel(vId);
```

### TasksGet

Requests the status of a task (`tasks/get`) and returns it.

```pascal
function TasksGet(const aTaskId: string): TsgcAI_MCP_TaskStatus;
```

```cpp
TsgcAI_MCP_TaskStatus __fastcall TasksGet(const UnicodeString aTaskId);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aTaskId` | `const string` | Id of the task, from **OnMCPTaskCreated**. |

**Remarks**

Requires the protocol version 2026-07-28; in the legacy era the method raises an exception. Raises **OnMCPTaskStatus** with the full task and returns `aimcptskWorking`, `aimcptskInputRequired`, `aimcptskCompleted`, `aimcptskFailed` or `aimcptskCancelled`. Use it when **MCPOptions.Tasks.AutoPoll** is False.

See Tasks.

**Example**

```pascal
if MCP.TasksGet(FTaskId) = aimcptskCompleted then
  Log('done');
```

### TasksUpdate

Sends the answers of the inputs requested by a task (`tasks/update`).

```pascal
procedure TasksUpdate(const aTaskId: string; const aInputResponses: TsgcAI_MCP_Client_InputRequests);
procedure TasksUpdate(const aTaskId, aInputResponses: string);
```

```cpp
void __fastcall TasksUpdate(const UnicodeString aTaskId, TsgcAI_MCP_Client_InputRequests * const aInputResponses);
void __fastcall TasksUpdate(const UnicodeString aTaskId, const UnicodeString aInputResponses);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aTaskId` | `const string` | Id of the task. |
| `aInputResponses` | `TsgcAI_MCP_Client_InputRequests or string` | Answers of the requested inputs, as an input requests object or as raw JSON. |

**Remarks**

Requires the protocol version 2026-07-28; in the legacy era the method raises an exception. The poller calls it automatically when a task is `input_required` and the inputs are answered by the legacy handlers or **OnMCPInputRequired**. Call it yourself when **MCPOptions.Tasks.AutoPoll** is False. The string overload takes the raw JSON object with one member per input key.

See Tasks.

**Example**

```pascal
MCP.TasksUpdate(FTaskId, '{"confirm":{"action":"accept","content":{"ok":true}}}');
```

### TasksCancel

Asks the server to cancel a task (`tasks/cancel`).

```pascal
procedure TasksCancel(const aTaskId: string);
```

```cpp
void __fastcall TasksCancel(const UnicodeString aTaskId);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aTaskId` | `const string` | Id of the task. |

**Remarks**

Requires the protocol version 2026-07-28; in the legacy era the method raises an exception. The poller of the task is stopped. The final status is reported by the server as `cancelled`.

See Tasks.

**Example**

```pascal
MCP.TasksCancel(FTaskId);
```

### Ping

Issues a JSON-RPC `ping` request to keep the session alive.

```pascal
procedure Ping;
```

```cpp
void __fastcall Ping();
```

**Remarks**

Sends a `ping` JSON-RPC request and raises **OnMCPPing** when the server replies. The session must be in `aimcpstInitialized` state. When **MCPOptions.HeartBeat.Enabled** is True the component fires this method automatically at the configured interval, so manual calls are only required when implementing custom watchdog logic or measuring round-trip latency.

**Example**

```pascal
MCP.OnMCPPing := OnPingHandler;
MCP.Ping;
// inside the handler
procedure TMainForm.OnPingHandler(Sender: TObject;
  const aRequest: TsgcAI_MCP_Request_Ping;
  const aResponse: TsgcAI_MCP_Response_Ping);
begin
  Log('ping ack: ' + aResponse.Write);
end;
```

### Initialize

Performs the MCP handshake and establishes the JSON-RPC session with the server.

```pascal
function Initialize: Boolean;
```

```cpp
bool __fastcall Initialize();
```

**Returns:** True when the server accepts the handshake and the session has been fully negotiated; False when the request is refused or the OnMCPInitialize handler sets Accept := False. (`Boolean`)

**Remarks**

Sends the JSON-RPC `initialize` request using the identity declared in **MCPOptions.ClientInfo** and the protocol version supported by the component. The **OnMCPInitialize** event is fired so the application can inspect server capabilities and optionally abort the handshake. When accepted, the client posts the `notifications/initialized` notification, stores the server session id, and transitions the **Session** property to `aimcpstInitialized`. Calling **Initialize** on an already initialised session re-uses it, which makes the call idempotent and safe to invoke before any catalogue or execution request.

**Example**

```pascal
MCP.MCPOptions.HttpOptions.URL := 'https://localhost:5001/mcp';
MCP.MCPOptions.ClientInfo.Name := 'DemoClient';
MCP.MCPOptions.ClientInfo.Version := '1.0.0';
if MCP.Initialize then
  MCP.ListTools;
```

### ListTools

Requests the catalogue of tools published by the server (`tools/list`).

```pascal
procedure ListTools(const aCursor: string = '');
```

```cpp
void __fastcall ListTools(const UnicodeString aCursor = '');
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aCursor` | `const string` | Optional pagination cursor returned by a previous `tools/list` response. Leave empty to request the first page. |

**Remarks**

Sends the JSON-RPC `tools/list` request. The reply is dispatched through **OnMCPListTools** as a **TsgcAI_MCP_Response_ToolsList** instance that exposes each tool Name, Title, Description and JSON schema. Use the `nextCursor` field of the response to iterate paginated catalogues. The session must be in `aimcpstInitialized` state; otherwise the call raises an exception.

**Example**

```pascal
MCP.OnMCPListTools := procedure(Sender: TObject;
  const aRequest: TsgcAI_MCP_Request_ToolsList;
  const aResponse: TsgcAI_MCP_Response_ToolsList)
begin
  MemoLog.Lines.Text := aResponse.Write;
end;
MCP.ListTools;
```

### RequestTool

Invokes a named tool on the server (`tools/call`) with optional JSON arguments.

```pascal
procedure RequestTool(const aName: string; const aArguments: IsgcJSON = nil);
```

```cpp
void __fastcall RequestTool(const UnicodeString aName, const _di_IsgcJSON aArguments = nil);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aName` | `const string` | Identifier of the tool to invoke, as published by the server in its `tools/list` catalogue. |
| `aArguments` | `const IsgcJSON` | Optional JSON payload carrying the arguments required by the tool. Pass `nil` when the tool takes no arguments. |

**Remarks**

Issues the JSON-RPC `tools/call` request. The server executes the tool and returns structured content (text, images, or embedded resources). Results are delivered through **OnMCPResponseTool** as a **TsgcAI_MCP_Response_ToolsCall** instance. The session must be in `aimcpstInitialized` state. Build *aArguments* using the helpers exposed by **TsgcJSON**/**IsgcJSON** and reuse a single instance across calls by clearing it between requests.

**Example**

```pascal
var
  oArgs: IsgcJSON;
begin
  oArgs := TsgcJSON.Create(nil);
  oArgs.AddPair('city', 'Barcelona');
  MCP.RequestTool('GetTemperature', oArgs);
end;
```

### ListPrompts

Retrieves the available prompt templates from the server (`prompts/list`).

```pascal
procedure ListPrompts(const aCursor: string = '');
```

```cpp
void __fastcall ListPrompts(const UnicodeString aCursor = '');
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aCursor` | `const string` | Optional pagination cursor returned by a previous `prompts/list` response. Leave empty to request the first page. |

**Remarks**

Sends the JSON-RPC `prompts/list` request. The reply is dispatched through **OnMCPListPrompts** as a **TsgcAI_MCP_Response_PromptsList** instance describing each prompt Name, Title, Description and declared arguments. The session must be in `aimcpstInitialized` state. Use the returned cursor to iterate paginated catalogues on servers that expose large prompt libraries.

**Example**

```pascal
MCP.OnMCPListPrompts := procedure(Sender: TObject;
  const aRequest: TsgcAI_MCP_Request_PromptsList;
  const aResponse: TsgcAI_MCP_Response_PromptsList)
begin
  MemoPrompts.Lines.Text := aResponse.Write;
end;
MCP.ListPrompts;
```

### RequestPrompt

Obtains the rendered content of a prompt template (`prompts/get`).

```pascal
procedure RequestPrompt(const aName: string; const aArguments: IsgcJSON = nil);
```

```cpp
void __fastcall RequestPrompt(const UnicodeString aName, const _di_IsgcJSON aArguments = nil);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aName` | `const string` | Identifier of the prompt to render, as published by the server in its `prompts/list` catalogue. |
| `aArguments` | `const IsgcJSON` | Optional JSON payload supplying the values declared by the prompt. Pass `nil` for prompts that take no arguments. |

**Remarks**

Sends the JSON-RPC `prompts/get` request. The server substitutes the supplied arguments into the template and returns a sequence of role-tagged messages. Results arrive through **OnMCPResponsePrompt** as a **TsgcAI_MCP_Response_PromptsGet** instance. The session must be in `aimcpstInitialized` state.

**Example**

```pascal
var
  oArgs: IsgcJSON;
begin
  oArgs := TsgcJSON.Create(nil);
  oArgs.AddPair('code', 'ShowMessage(''Hello World'')');
  MCP.RequestPrompt('CodeReview', oArgs);
end;
```

### ListResources

Enumerates resource descriptors published by the server (`resources/list`).

```pascal
procedure ListResources(const aCursor: string = '');
```

```cpp
void __fastcall ListResources(const UnicodeString aCursor = '');
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aCursor` | `const string` | Optional pagination cursor returned by a previous `resources/list` response. Leave empty to request the first page. |

**Remarks**

Sends the JSON-RPC `resources/list` request. The reply is dispatched through **OnMCPListResources** as a **TsgcAI_MCP_Response_ResourcesList** instance describing each resource URI, MIME type, and annotations. The session must be in `aimcpstInitialized` state. Use the returned cursor to iterate large catalogues.

**Example**

```pascal
MCP.OnMCPListResources := procedure(Sender: TObject;
  const aRequest: TsgcAI_MCP_Request_ResourcesList;
  const aResponse: TsgcAI_MCP_Response_ResourcesList)
begin
  MemoResources.Lines.Text := aResponse.Write;
end;
MCP.ListResources;
```

### RequestResource

Reads the contents of a resource identified by URI (`resources/read`).

```pascal
procedure RequestResource(const aUri: string);
```

```cpp
void __fastcall RequestResource(const UnicodeString aUri);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aUri` | `const string` | URI of the resource to read, as advertised by the server in its `resources/list` catalogue (for example `file:///project/src/main.rs`). |

**Remarks**

Sends the JSON-RPC `resources/read` request. The server returns one or more resource entries, each carrying either textual content or Base64-encoded binary data. Responses are dispatched through **OnMCPResponseResource** and streamed chunks are surfaced through **OnMCPStreamMessage** when **MCPOptions.Transport** is `aimcptrHttpStreamable`. The session must be in `aimcpstInitialized` state.

**Example**

```pascal
MCP.RequestResource('file:///project/src/main.rs');
```

### ListResourceTemplates

Enumerates resource template descriptors (`resources/templates/list`).

```pascal
procedure ListResourceTemplates(const aCursor: string = '');
```

```cpp
void __fastcall ListResourceTemplates(const UnicodeString aCursor = '');
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aCursor` | `const string` | Optional pagination cursor returned by a previous `resources/templates/list` response. Leave empty to request the first page. |

**Remarks**

Sends the JSON-RPC `resources/templates/list` request. Resource templates are URI patterns (RFC 6570) that the server can expand into concrete resources. The reply is dispatched through the **OnMCPListResourceTemplates** handler as a **TsgcAI_MCP_Response_ResourcesTemplatesList** instance. The session must be in `aimcpstInitialized` state.

**Example**

```pascal
MCP.ListResourceTemplates;
```

### SubscribeResource

Subscribes to change notifications for a specific resource (`resources/subscribe`).

```pascal
procedure SubscribeResource(const aUri: string);
```

```cpp
void __fastcall SubscribeResource(const UnicodeString aUri);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aUri` | `const string` | URI of the resource to watch. Must match one of the URIs advertised by the server in its `resources/list` catalogue. |

**Remarks**

Sends the JSON-RPC `resources/subscribe` request. When the server detects that the resource has changed it dispatches a `notifications/resources/updated` notification which the component surfaces through the **OnMCPResourcesUpdated** handler. Call **RequestResource** inside the notification to pull the fresh payload. The server must advertise the *resources.subscribe* capability during `initialize`; otherwise the request fails with a JSON-RPC error.

**Example**

```pascal
MCP.SubscribeResource('file:///project/config.yaml');
```

### UnsubscribeResource

Cancels a previous resource subscription (`resources/unsubscribe`).

```pascal
procedure UnsubscribeResource(const aUri: string);
```

```cpp
void __fastcall UnsubscribeResource(const UnicodeString aUri);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aUri` | `const string` | URI of the resource whose subscription should be terminated. Must match a URI previously passed to **SubscribeResource**. |

**Remarks**

Sends the JSON-RPC `resources/unsubscribe` request so the server stops emitting `notifications/resources/updated` notifications for the given URI. Call this method during teardown, when the user navigates away from the resource, or before closing the transport. Unsubscribing a URI that was never subscribed is a no-op at the client level and may return an error from the server.

**Example**

```pascal
MCP.UnsubscribeResource('file:///project/config.yaml');
```

### Complete

Requests argument autocomplete suggestions from the server (`completion/complete`).

```pascal
procedure Complete(const aRefType, aRefName, aArgumentName, aArgumentValue: string);
```

```cpp
void __fastcall Complete(const UnicodeString aRefType, const UnicodeString aRefName, const UnicodeString aArgumentName, const UnicodeString aArgumentValue);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aRefType` | `const string` | Kind of the referenced object the user is editing. Typical values are `ref/prompt` or `ref/resource`. |
| `aRefName` | `const string` | Name or URI of the referenced prompt or resource template whose argument is being completed. |
| `aArgumentName` | `const string` | Name of the argument the user is currently typing. |
| `aArgumentValue` | `const string` | Partial value already typed by the user. The server uses it as the prefix when ranking suggestions. |

**Remarks**

Sends the JSON-RPC `completion/complete` request. The response carries a list of suggested values (capped by the server, normally at 100 entries) along with a *hasMore* flag. Results are surfaced through the **OnMCPCompletionComplete** handler. The session must be in `aimcpstInitialized` state and the server must advertise the *completions* capability during `initialize`.

**Example**

```pascal
MCP.Complete('ref/prompt', 'CodeReview', 'language', 'pas');
```

### GetToolsList

Requests the tools catalogue (`tools/list`) and returns it, with tool pinning applied.

```pascal
function GetToolsList(const aCursor: string = ''): TsgcAI_MCP_Response_ToolsList;
```

```cpp
TsgcAI_MCP_Response_ToolsList * __fastcall GetToolsList(const UnicodeString aCursor = '');
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aCursor` | `const string` | Cursor of the page to request, from NextCursor of the previous page. Empty for the first page. |

**Returns:** The parsed `tools/list` response, owned by the caller. (`TsgcAI_MCP_Response_ToolsList`)

**Remarks**

The synchronous version of ListTools: it sends the same request and returns the response instead of raising **OnMCPListTools**. The caller frees the result. When **MCPOptions.ToolPinning.Enabled** is True, the pins are checked and the blocked tools are removed from *Tools*. Use *NextCursor* of the result to request the next page. See Tool Pinning.

**Example**

```pascal
MCP.MCPOptions.HttpOptions.URL := 'http://127.0.0.1:8080/mcp';
MCP.MCPOptions.ToolPinning.Enabled := True;
MCP.MCPOptions.ToolPinning.FileName := 'mcp_pins.json';
MCP.OnMCPToolChanged := MCPToolChanged;
if MCP.Initialize then
begin
  oTools := MCP.GetToolsList;
  try
    Memo1.Lines.Add(Format('%d trusted tools', [oTools.Tools.Count]));
  finally
    oTools.Free;
  end;
end;
```

### CallTool

Invokes a tool (`tools/call`) and returns the result.

```pascal
function CallTool(const aName: string; const aArguments: IsgcJSON = nil): TsgcAI_MCP_Response_ToolsCall;
```

```cpp
TsgcAI_MCP_Response_ToolsCall * __fastcall CallTool(const UnicodeString aName, const _di_IsgcJSON aArguments = nil);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aName` | `const string` | Name of the tool. |
| `aArguments` | `const IsgcJSON` | Arguments of the tool, or `nil` when it takes none. |

**Returns:** The parsed `tools/call` response, owned by the caller. (`TsgcAI_MCP_Response_ToolsCall`)

**Remarks**

The synchronous version of RequestTool: it sends the same request and returns the response instead of raising **OnMCPResponseTool**. The caller frees the result. With the tasks extension enabled, a task created by the server is handled as with RequestTool.

When tool pinning is enabled and the tool is blocked, an exception is raised before anything is sent. See Tool Pinning.

**Example**

```pascal
if not MCP.IsToolBlocked('add') then
begin
  oArgs := GetJSONInstance;
  oArgs.AddPair('a', 2);
  oArgs.AddPair('b', 3);
  oResponse := MCP.CallTool('add', oArgs);
  try
    Memo1.Lines.Add(oResponse.Raw);
  finally
    oResponse.Free;
  end;
end;
```

### IsToolBlocked

Tells whether tool pinning blocks a tool.

```pascal
function IsToolBlocked(const aName: string): Boolean;
```

```cpp
bool __fastcall IsToolBlocked(const UnicodeString aName);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aName` | `const string` | Name of the tool. |

**Returns:** True when the tool is blocked. (`Boolean`)

**Remarks**

True when the tool was listed and its fingerprint differs from its pin, or it has no pin because it is new and was not accepted. Always False while **MCPOptions.ToolPinning.Enabled** is False. See Tool Pinning.

**Example**

```pascal
if MCP.IsToolBlocked('add') then
  ShowMessage('The definition of "add" changed and must be reviewed');
```

### PinTool

Trusts the current definition of a tool.

```pascal
procedure PinTool(const aName: string);
```

```cpp
void __fastcall PinTool(const UnicodeString aName);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aName` | `const string` | Name of the tool. |

**Remarks**

Pins the fingerprint of the last list of the tool, so a blocked tool is unblocked. Call it after you reviewed the new definition. The pin is saved to **MCPOptions.ToolPinning.FileName** when it is set. Raises an exception for a tool that was never listed.

**Example**

```pascal
// the change of "add" was reviewed and is legitimate: trust it
MCP.PinTool('add');
```

### UnpinTool

Forgets the pin of a tool.

```pascal
procedure UnpinTool(const aName: string);
```

```cpp
void __fastcall UnpinTool(const UnicodeString aName);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aName` | `const string` | Name of the tool. |

**Remarks**

Removes the pin and the last seen fingerprint of the tool. The next list treats it as a new tool: it is pinned when **AutoPinNewTools** is True, otherwise it goes through OnMCPToolChanged.

**Example**

```pascal
// forget "add": the next list treats it as a new tool
MCP.UnpinTool('add');
```

### ClearPins

Forgets every tool pin.

```pascal
procedure ClearPins;
```

```cpp
void __fastcall ClearPins();
```

**Remarks**

Removes every pin and every seen fingerprint, also from **MCPOptions.ToolPinning.FileName** when it is set. The next list treats every tool as new.

**Example**

```pascal
// forget every pin, also in ToolPinning.FileName
MCP.ClearPins;
```

