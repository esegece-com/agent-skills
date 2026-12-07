# TsgcWSAPIClient_MCP

unit: sgcAI
Edition: Enterprise

Add `sgcAI` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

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
function GetToolsList(const aCursor: string = '') : TsgcAI_MCP_Response_ToolsList;
function CallTool(const aName: string; const aArguments: IsgcJSON = nil) : TsgcAI_MCP_Response_ToolsCall;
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

