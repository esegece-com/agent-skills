# TsgcWSAPI_Client_MCP

kind: class
unit: sgcAI_MCP_Client

## Properties

| Delphi | Type |
| --- | --- |
| `MCPOptions: TsgcAI_MCP_Client_Options` | [TsgcAI_MCP_Client_Options](./TsgcAI_MCP_Client_Options.md) |
| `Session: TsgcAI_MCP_Session_Type (read-only)` | [TsgcAI_MCP_Session_Type](./TsgcAI_MCP_Session_Type.md) |
| `NegotiatedEra: TsgcAI_MCP_ProtocolEra (read-only)` | [TsgcAI_MCP_ProtocolEra](./TsgcAI_MCP_ProtocolEra.md) |
| `NegotiatedProtocolVersion: string (read-only)` | `string` |
| `ServerDiscover: TsgcAI_MCP_Response_ServerDiscover (read-only)` | [TsgcAI_MCP_Response_ServerDiscover](./TsgcAI_MCP_Response_ServerDiscover.md) |
| `Client: TsgcWSComponent_WSClient` | [TsgcWSComponent_WSClient](./TsgcWSComponent_WSClient.md) |
| `Throttle: TsgcWSAPIThrottle_Options` | [TsgcWSAPIThrottle_Options](./TsgcWSAPIThrottle_Options.md) |
| `URL: String (read-only)` | `String` |
| `RawMessages: Boolean` | `Boolean` |
| `QueueMessages: Boolean` | `Boolean` |
| `LastError: string (read-only)` | `string` |
| `Version: String (read-only)` | `String` |

## Events

| Delphi | Type |
| --- | --- |
| `OnMCPAuthorizationURL: TsgcAI_MCP_Client_OnAuthorizationURLEvent` | [TsgcAI_MCP_Client_OnAuthorizationURLEvent](./TsgcAI_MCP_Client_OnAuthorizationURLEvent.md) |
| `OnMCPAuthorizationCredentials: TsgcAI_MCP_Client_OnAuthorizationCredentialsEvent` | [TsgcAI_MCP_Client_OnAuthorizationCredentialsEvent](./TsgcAI_MCP_Client_OnAuthorizationCredentialsEvent.md) |
| `OnMCPToolChanged: TsgcAI_MCP_Client_OnToolChangedEvent` | [TsgcAI_MCP_Client_OnToolChangedEvent](./TsgcAI_MCP_Client_OnToolChangedEvent.md) |
| `OnMCPTaskCompleted: TsgcAI_MCP_Client_OnTaskEvent` | [TsgcAI_MCP_Client_OnTaskEvent](./TsgcAI_MCP_Client_OnTaskEvent.md) |
| `OnMCPTaskCreated: TsgcAI_MCP_Client_OnTaskEvent` | [TsgcAI_MCP_Client_OnTaskEvent](./TsgcAI_MCP_Client_OnTaskEvent.md) |
| `OnMCPTaskStatus: TsgcAI_MCP_Client_OnTaskEvent` | [TsgcAI_MCP_Client_OnTaskEvent](./TsgcAI_MCP_Client_OnTaskEvent.md) |
| `OnMCPInputRequired: TsgcAI_MCP_Client_OnInputRequiredEvent` | [TsgcAI_MCP_Client_OnInputRequiredEvent](./TsgcAI_MCP_Client_OnInputRequiredEvent.md) |
| `OnMCPSubscriptionAcknowledged: TsgcAI_MCP_Client_OnSubscriptionAcknowledgedEvent` | [TsgcAI_MCP_Client_OnSubscriptionAcknowledgedEvent](./TsgcAI_MCP_Client_OnSubscriptionAcknowledgedEvent.md) |
| `OnMCPSubscriptionClosed: TsgcAI_MCP_Client_OnSubscriptionClosedEvent` | [TsgcAI_MCP_Client_OnSubscriptionClosedEvent](./TsgcAI_MCP_Client_OnSubscriptionClosedEvent.md) |
| `OnMCPDiscover: TsgcAI_MCP_Client_OnDiscoverEvent` | [TsgcAI_MCP_Client_OnDiscoverEvent](./TsgcAI_MCP_Client_OnDiscoverEvent.md) |
| `OnMCPListChanged: TsgcAI_MCP_Client_OnListChangedEvent` | [TsgcAI_MCP_Client_OnListChangedEvent](./TsgcAI_MCP_Client_OnListChangedEvent.md) |
| `OnMCPInitialize: TsgcAI_MCP_Client_OnInitializeEvent` | [TsgcAI_MCP_Client_OnInitializeEvent](./TsgcAI_MCP_Client_OnInitializeEvent.md) |
| `OnMCPPing: TsgcAI_MCP_Client_OnPingEvent` | [TsgcAI_MCP_Client_OnPingEvent](./TsgcAI_MCP_Client_OnPingEvent.md) |
| `OnMCPListTools: TsgcAI_MCP_Client_OnListToolsEvent` | [TsgcAI_MCP_Client_OnListToolsEvent](./TsgcAI_MCP_Client_OnListToolsEvent.md) |
| `OnMCPResponseTool: TsgcAI_MCP_Client_OnResponseToolEvent` | [TsgcAI_MCP_Client_OnResponseToolEvent](./TsgcAI_MCP_Client_OnResponseToolEvent.md) |
| `OnMCPListPrompts: TsgcAI_MCP_Client_OnListPromptsEvent` | [TsgcAI_MCP_Client_OnListPromptsEvent](./TsgcAI_MCP_Client_OnListPromptsEvent.md) |
| `OnMCPResponsePrompt: TsgcAI_MCP_Client_OnResponsePromptEvent` | [TsgcAI_MCP_Client_OnResponsePromptEvent](./TsgcAI_MCP_Client_OnResponsePromptEvent.md) |
| `OnMCPSamplingCreateMessage: TsgcAI_MCP_Client_OnSamplingCreateMessageEvent` | [TsgcAI_MCP_Client_OnSamplingCreateMessageEvent](./TsgcAI_MCP_Client_OnSamplingCreateMessageEvent.md) |
| `OnMCPElicitationCreate: TsgcAI_MCP_Client_OnElicitationCreateEvent` | [TsgcAI_MCP_Client_OnElicitationCreateEvent](./TsgcAI_MCP_Client_OnElicitationCreateEvent.md) |
| `OnMCPListRoots: TsgcAI_MCP_Client_OnListRootsEvent` | [TsgcAI_MCP_Client_OnListRootsEvent](./TsgcAI_MCP_Client_OnListRootsEvent.md) |
| `OnMCPListResources: TsgcAI_MCP_Client_OnListResourcesEvent` | [TsgcAI_MCP_Client_OnListResourcesEvent](./TsgcAI_MCP_Client_OnListResourcesEvent.md) |
| `OnMCPResponseResource: TsgcAI_MCP_Client_OnResponseResourceEvent` | [TsgcAI_MCP_Client_OnResponseResourceEvent](./TsgcAI_MCP_Client_OnResponseResourceEvent.md) |
| `OnMCPListResourceTemplates: TsgcAI_MCP_Client_OnListResourceTemplatesEvent` | [TsgcAI_MCP_Client_OnListResourceTemplatesEvent](./TsgcAI_MCP_Client_OnListResourceTemplatesEvent.md) |
| `OnMCPLoggingMessage: TsgcAI_MCP_Client_OnLoggingMessageEvent` | [TsgcAI_MCP_Client_OnLoggingMessageEvent](./TsgcAI_MCP_Client_OnLoggingMessageEvent.md) |
| `OnMCPCompletionComplete: TsgcAI_MCP_Client_OnCompletionCompleteEvent` | [TsgcAI_MCP_Client_OnCompletionCompleteEvent](./TsgcAI_MCP_Client_OnCompletionCompleteEvent.md) |
| `OnMCPProgress: TsgcAI_MCP_Client_OnProgressEvent` | [TsgcAI_MCP_Client_OnProgressEvent](./TsgcAI_MCP_Client_OnProgressEvent.md) |
| `OnMCPResourcesUpdated: TsgcAI_MCP_Client_OnResourcesUpdatedEvent` | [TsgcAI_MCP_Client_OnResourcesUpdatedEvent](./TsgcAI_MCP_Client_OnResourcesUpdatedEvent.md) |
| `OnMCPStreamMessage: TsgcAI_MCP_Client_OnStreamMessageEvent` | [TsgcAI_MCP_Client_OnStreamMessageEvent](./TsgcAI_MCP_Client_OnStreamMessageEvent.md) |
| `OnConnect: TsgcWSConnectEvent` | [TsgcWSConnectEvent](./TsgcWSConnectEvent.md) |
| `OnDisconnect: TsgcWSDisconnectEvent` | [TsgcWSDisconnectEvent](./TsgcWSDisconnectEvent.md) |
| `OnMessage: TsgcWSMessageEvent` | [TsgcWSMessageEvent](./TsgcWSMessageEvent.md) |
| `OnBinary: TsgcWSBinaryEvent` | [TsgcWSBinaryEvent](./TsgcWSBinaryEvent.md) |
| `OnFragmented: TsgcWSFragmentedEvent` | [TsgcWSFragmentedEvent](./TsgcWSFragmentedEvent.md) |
| `OnError: TsgcWSErrorEvent` | [TsgcWSErrorEvent](./TsgcWSErrorEvent.md) |
| `OnException: TsgcExceptionEvent` | [TsgcExceptionEvent](./TsgcExceptionEvent.md) |
| `OnSendBufferFull: TsgcWSSendBufferFullEvent` | [TsgcWSSendBufferFullEvent](./TsgcWSSendBufferFullEvent.md) |
| `OnQueueDrained: TsgcWSQueueDrainedEvent` | [TsgcWSQueueDrainedEvent](./TsgcWSQueueDrainedEvent.md) |

## Methods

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

