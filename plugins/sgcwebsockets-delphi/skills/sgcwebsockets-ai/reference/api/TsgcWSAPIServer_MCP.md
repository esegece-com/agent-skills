# TsgcWSAPIServer_MCP

unit: sgcAI
Edition: Enterprise

Add `sgcAI` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Properties

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `MCPServer: TsgcAI_MCP_Server` | [TsgcAI_MCP_Server](../types/TsgcAI_MCP_Server.md) | `__property TsgcAI_MCP_Server * MCPServer;` |  |
| `MCPOptions: TsgcAI_MCP_Server_Options` | [TsgcAI_MCP_Server_Options](../types/TsgcAI_MCP_Server_Options.md) | `__property TsgcAI_MCP_Server_Options * MCPOptions;` | Core MCP server settings: ServerInfo, SessionTimeout, authentication policies and the MCP 2026-07-28 options. |
| `EndpointOptions: TsgcWSMCPServerEndpoint_Options` | [TsgcWSMCPServerEndpoint_Options](../types/TsgcWSMCPServerEndpoint_Options.md) | `__property TsgcWSMCPServerEndpoint_Options * EndpointOptions;` | HTTP endpoint (path) that receives MCP JSON-RPC traffic; defaults to `/mcp`. |
| `TransportOptions: TsgcWSMCPServerTransport_Options` | [TsgcWSMCPServerTransport_Options](../types/TsgcWSMCPServerTransport_Options.md) | `__property TsgcWSMCPServerTransport_Options * TransportOptions;` | Enable/disable the HTTP and HTTP Streamable transports exposed by the server. |
| `Server: TsgcWSComponent_Server` | [TsgcWSComponent_Server](../types/TsgcWSComponent_Server.md) | `__property TsgcWSComponent_Server * Server;` | HTTP server instance that hosts the MCP endpoint (TsgcWebSocketHTTP_Server or TsgcWebSocketServer_HTTPAPI). |
| `Version: String (read-only)` | `String` | `__property UnicodeString Version /* read-only */;` | Returns the current version string of the sgcWebSockets library. |
| `Tools: TsgcAI_MCP_ToolsList (read-only)` | [TsgcAI_MCP_ToolsList](../types/TsgcAI_MCP_ToolsList.md) | `__property TsgcAI_MCP_ToolsList * Tools /* read-only */;` |  |
| `Prompts: TsgcAI_MCP_PromptsList (read-only)` | [TsgcAI_MCP_PromptsList](../types/TsgcAI_MCP_PromptsList.md) | `__property TsgcAI_MCP_PromptsList * Prompts /* read-only */;` |  |
| `Resources: TsgcAI_MCP_ResourcesList (read-only)` | [TsgcAI_MCP_ResourcesList](../types/TsgcAI_MCP_ResourcesList.md) | `__property TsgcAI_MCP_ResourcesList * Resources /* read-only */;` |  |
| `ResourceTemplates: TsgcAI_MCP_ResourceTemplatesList (read-only)` | [TsgcAI_MCP_ResourceTemplatesList](../types/TsgcAI_MCP_ResourceTemplatesList.md) | `__property TsgcAI_MCP_ResourceTemplatesList * ResourceTemplates /* read-only */;` |  |
| `ListenersCount: Integer (read-only)` | `Integer` | `__property int ListenersCount /* read-only */;` | Number of `subscriptions/listen` streams currently open. |
| `TasksCount: Integer (read-only)` | `Integer` | `__property int TasksCount /* read-only */;` | Number of tasks of the MCP tasks extension stored by the server. |
| `RawMessages: Boolean` | `Boolean` | `__property bool RawMessages;` |  |
| `QueueMessages: Boolean` | `Boolean` | `__property bool QueueMessages;` |  |
| `LastError: string (read-only)` | `string` | `__property UnicodeString LastError /* read-only */;` |  |

## Events

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `OnMCPException: TsgcMCPServerOnExceptionEvent` | [TsgcMCPServerOnExceptionEvent](../types/TsgcMCPServerOnExceptionEvent.md) | `__property TsgcMCPServerOnExceptionEvent OnMCPException;` | Invoked when an unhandled exception reaches the server; allows overriding the HTTP response code. |
| `OnMCPInitialize: TsgcAI_MCP_Server_OnInitializeEvent` | [TsgcAI_MCP_Server_OnInitializeEvent](../types/TsgcAI_MCP_Server_OnInitializeEvent.md) | `__property TsgcAI_MCP_Server_OnInitializeEvent OnMCPInitialize;` | Fired during the MCP handshake so server capabilities and ServerInfo can be customised per session. |
| `OnMCPSessionNew: TsgcAI_MCP_Server_OnSessionNewEvent` | [TsgcAI_MCP_Server_OnSessionNewEvent](../types/TsgcAI_MCP_Server_OnSessionNewEvent.md) | `__property TsgcAI_MCP_Server_OnSessionNewEvent OnMCPSessionNew;` | Raised every time a new MCP session is created. |
| `OnMCPSessionEnd: TsgcAI_MCP_Server_OnSessionEndEvent` | [TsgcAI_MCP_Server_OnSessionEndEvent](../types/TsgcAI_MCP_Server_OnSessionEndEvent.md) | `__property TsgcAI_MCP_Server_OnSessionEndEvent OnMCPSessionEnd;` | Triggered when a session is closed or expires through SessionTimeout. |
| `OnMCPRequestTool: TsgcAI_MCP_Server_OnRequestToolEvent` | [TsgcAI_MCP_Server_OnRequestToolEvent](../types/TsgcAI_MCP_Server_OnRequestToolEvent.md) | `__property TsgcAI_MCP_Server_OnRequestToolEvent OnMCPRequestTool;` | Raised when a client issues `tools/call`; populate the response with the tool’s result. |
| `OnMCPRequestPrompt: TsgcAI_MCP_Server_OnRequestPromptEvent` | [TsgcAI_MCP_Server_OnRequestPromptEvent](../types/TsgcAI_MCP_Server_OnRequestPromptEvent.md) | `__property TsgcAI_MCP_Server_OnRequestPromptEvent OnMCPRequestPrompt;` | Raised when a client issues `prompts/get`; fill the messages returned for that prompt template. |
| `OnMCPRequestResource: TsgcAI_MCP_Server_OnRequestResourceEvent` | [TsgcAI_MCP_Server_OnRequestResourceEvent](../types/TsgcAI_MCP_Server_OnRequestResourceEvent.md) | `__property TsgcAI_MCP_Server_OnRequestResourceEvent OnMCPRequestResource;` | Raised when a client issues `resources/read`; stream the resource content back to the caller. |
| `OnMCPResponseRootsList: TsgcAI_MCP_Server_OnResponseRootsListEvent` | [TsgcAI_MCP_Server_OnResponseRootsListEvent](../types/TsgcAI_MCP_Server_OnResponseRootsListEvent.md) | `__property TsgcAI_MCP_Server_OnResponseRootsListEvent OnMCPResponseRootsList;` | Receives the client’s reply to **RequestRootsList**, exposing the shared roots. |
| `OnMCPResponseSamplingCreateMessage: TsgcAI_MCP_Server_OnResponseSamplingCreateMessageEvent` | [TsgcAI_MCP_Server_OnResponseSamplingCreateMessageEvent](../types/TsgcAI_MCP_Server_OnResponseSamplingCreateMessageEvent.md) | `__property TsgcAI_MCP_Server_OnResponseSamplingCreateMessageEvent OnMCPResponseSamplingCreateMessage;` | Receives the client’s reply to **RequestSamplingCreateMessage** with the generated message. |
| `OnMCPResponseElicitationCreate: TsgcAI_MCP_Server_OnResponseElicitationCreateMessageEvent` | [TsgcAI_MCP_Server_OnResponseElicitationCreateMessageEvent](../types/TsgcAI_MCP_Server_OnResponseElicitationCreateMessageEvent.md) | `__property TsgcAI_MCP_Server_OnResponseElicitationCreateMessageEvent OnMCPResponseElicitationCreate;` | Receives the client’s reply to **RequestElicitationCreate** with the elicited values. |
| `OnMCPTaskCancel: TsgcAI_MCP_Server_OnTaskCancelEvent` | [TsgcAI_MCP_Server_OnTaskCancelEvent](../types/TsgcAI_MCP_Server_OnTaskCancelEvent.md) | `__property TsgcAI_MCP_Server_OnTaskCancelEvent OnMCPTaskCancel;` | Raised when a client cancels a task with `tasks/cancel`. |
| `OnMCPTaskUpdate: TsgcAI_MCP_Server_OnTaskUpdateEvent` | [TsgcAI_MCP_Server_OnTaskUpdateEvent](../types/TsgcAI_MCP_Server_OnTaskUpdateEvent.md) | `__property TsgcAI_MCP_Server_OnTaskUpdateEvent OnMCPTaskUpdate;` | Raised when a client sends the requested input of a task with `tasks/update`. |
| `OnMCPHTTPRequest: TsgcMCPServerOnHTTPRequestEvent` | [TsgcMCPServerOnHTTPRequestEvent](../types/TsgcMCPServerOnHTTPRequestEvent.md) | `__property TsgcMCPServerOnHTTPRequestEvent OnMCPHTTPRequest;` | Fires when an HTTP request reaches the MCP endpoint; set `Handled := True` to supply a custom response. |
| `OnMCPHTTPResponse: TsgcMCPServerOnHTTPResponseEvent` | [TsgcMCPServerOnHTTPResponseEvent](../types/TsgcMCPServerOnHTTPResponseEvent.md) | `__property TsgcMCPServerOnHTTPResponseEvent OnMCPHTTPResponse;` | Fires after the HTTP response has been serialized; use it to add headers or log the exchange. |
| `OnMCPRequestResourceTemplatesList: TsgcAI_MCP_Server_OnRequestResourceTemplatesListEvent` | [TsgcAI_MCP_Server_OnRequestResourceTemplatesListEvent](../types/TsgcAI_MCP_Server_OnRequestResourceTemplatesListEvent.md) | `__property TsgcAI_MCP_Server_OnRequestResourceTemplatesListEvent OnMCPRequestResourceTemplatesList;` |  |
| `OnMCPResourceSubscribe: TsgcAI_MCP_Server_OnResourceSubscribeEvent` | [TsgcAI_MCP_Server_OnResourceSubscribeEvent](../types/TsgcAI_MCP_Server_OnResourceSubscribeEvent.md) | `__property TsgcAI_MCP_Server_OnResourceSubscribeEvent OnMCPResourceSubscribe;` |  |
| `OnMCPResourceUnsubscribe: TsgcAI_MCP_Server_OnResourceUnsubscribeEvent` | [TsgcAI_MCP_Server_OnResourceUnsubscribeEvent](../types/TsgcAI_MCP_Server_OnResourceUnsubscribeEvent.md) | `__property TsgcAI_MCP_Server_OnResourceUnsubscribeEvent OnMCPResourceUnsubscribe;` |  |
| `OnMCPLoggingSetLevel: TsgcAI_MCP_Server_OnLoggingSetLevelEvent` | [TsgcAI_MCP_Server_OnLoggingSetLevelEvent](../types/TsgcAI_MCP_Server_OnLoggingSetLevelEvent.md) | `__property TsgcAI_MCP_Server_OnLoggingSetLevelEvent OnMCPLoggingSetLevel;` |  |
| `OnMCPCompletionComplete: TsgcAI_MCP_Server_OnCompletionCompleteEvent` | [TsgcAI_MCP_Server_OnCompletionCompleteEvent](../types/TsgcAI_MCP_Server_OnCompletionCompleteEvent.md) | `__property TsgcAI_MCP_Server_OnCompletionCompleteEvent OnMCPCompletionComplete;` |  |
| `OnMCPProgress: TsgcAI_MCP_Server_OnProgressEvent` | [TsgcAI_MCP_Server_OnProgressEvent](../types/TsgcAI_MCP_Server_OnProgressEvent.md) | `__property TsgcAI_MCP_Server_OnProgressEvent OnMCPProgress;` |  |
| `OnMCPCancelled: TsgcAI_MCP_Server_OnCancelledEvent` | [TsgcAI_MCP_Server_OnCancelledEvent](../types/TsgcAI_MCP_Server_OnCancelledEvent.md) | `__property TsgcAI_MCP_Server_OnCancelledEvent OnMCPCancelled;` |  |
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
function RequestRootsList(const aSessionId: string): Boolean;
function RequestSamplingCreateMessage(const aSessionId: string; const aRequest: TsgcAI_MCP_Request_SamplingCreateMessage): Boolean;
function RequestElicitationCreate(const aSessionId: string; const aRequest: TsgcAI_MCP_Request_ElicitationCreate): Boolean;
procedure SendNotificationToolsListChanged;
procedure SendNotificationPromptsListChanged;
procedure SendNotificationResourcesListChanged;
procedure SendNotificationResourcesUpdated(const aUri: string);
procedure SendLogMessage(aLevel: TsgcAI_MCP_LoggingLevel; const aLogger, aData: string);
procedure SendNotificationProgress(const aSession: TsgcAI_MCP_Session; const aProgressToken: string; aProgress, aTotal: Double; const aMessage: string = '');
procedure CloseSubscriptions;
function CreateTask(const aSession: TsgcAI_MCP_Session; const aResponse: TsgcAI_MCP_Response): TsgcAI_MCP_Task;
procedure NotifySubscriptions(const aMethod: string; const aUri: string = '');
function HasClientCapability(const aSession: TsgcAI_MCP_Session; const aCapability: string): Boolean;
procedure CheckClientCapability(const aSession: TsgcAI_MCP_Session; const aCapability: string);
procedure KeepAlive(const aConnection: TsgcWSConnection; const aMessage: string);
procedure BeforeDestruction;
procedure QueueClear;
```

C++Builder

```cpp
bool __fastcall RequestRootsList(const UnicodeString aSessionId);
bool __fastcall RequestSamplingCreateMessage(const UnicodeString aSessionId, TsgcAI_MCP_Request_SamplingCreateMessage * const aRequest);
bool __fastcall RequestElicitationCreate(const UnicodeString aSessionId, TsgcAI_MCP_Request_ElicitationCreate * const aRequest);
void __fastcall SendNotificationToolsListChanged();
void __fastcall SendNotificationPromptsListChanged();
void __fastcall SendNotificationResourcesListChanged();
void __fastcall SendNotificationResourcesUpdated(const UnicodeString aUri);
void __fastcall SendLogMessage(TsgcAI_MCP_LoggingLevel aLevel, const UnicodeString aLogger, const UnicodeString aData);
void __fastcall SendNotificationProgress(TsgcAI_MCP_Session * const aSession, const UnicodeString aProgressToken, double aProgress, double aTotal, const UnicodeString aMessage = '');
void __fastcall CloseSubscriptions();
TsgcAI_MCP_Task * __fastcall CreateTask(TsgcAI_MCP_Session * const aSession, TsgcAI_MCP_Response * const aResponse);
void __fastcall NotifySubscriptions(const UnicodeString aMethod, const UnicodeString aUri = '');
bool __fastcall HasClientCapability(TsgcAI_MCP_Session * const aSession, const UnicodeString aCapability);
void __fastcall CheckClientCapability(TsgcAI_MCP_Session * const aSession, const UnicodeString aCapability);
void __fastcall KeepAlive(TsgcWSConnection * const aConnection, const UnicodeString aMessage);
void __fastcall BeforeDestruction();
void __fastcall QueueClear();
```

| Methods | Description |
| --- | --- |
| `RequestRootsList` | Sends a `roots/list` request to the MCP client identified by the session. |
| `RequestSamplingCreateMessage` | Sends a `sampling/createMessage` request so the client’s LLM can produce a completion. |
| `RequestElicitationCreate` | Sends an `elicitation/create` request asking the client to collect structured input from the user. |
| `SendNotificationToolsListChanged` | Broadcasts `notifications/tools/list_changed` so clients refresh their tool catalogue. |
| `SendNotificationPromptsListChanged` | Broadcasts `notifications/prompts/list_changed` so clients refresh their prompt catalogue. |
| `SendNotificationResourcesListChanged` | Broadcasts `notifications/resources/list_changed` so clients refresh their resource catalogue. |
| `SendNotificationResourcesUpdated` | Notifies subscribed clients that a specific resource URI has been updated. |
| `SendLogMessage` | Sends a `notifications/message` log entry to every session whose logging level allows it. |
| `SendNotificationProgress` | Sends a `notifications/progress` notification for the request being processed. |
| `CloseSubscriptions` | Gracefully closes every open `subscriptions/listen` stream. |
| `CreateTask` | Turns the current `tools/call` into a background task of the MCP tasks extension. |
| `NotifySubscriptions` | Sends a notification to every open subscription that watches it. |
| `HasClientCapability` | Returns True when the client of the request declared a capability. |
| `CheckClientCapability` | Raises the error -32021 when the client of the request did not declare a capability. |
| `KeepAlive` | Sends a keep-alive frame on the supplied connection to prevent idle disconnection. |

