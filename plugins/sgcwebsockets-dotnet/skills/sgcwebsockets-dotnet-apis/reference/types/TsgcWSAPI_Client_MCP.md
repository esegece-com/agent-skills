# TsgcWSAPI_Client_MCP

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets

## Properties

| Property | Type |
| --- | --- |
| `object Client { get; set; }` | `object` |
| `TsgcAI_MCP_Client_Options MCPOptions { get; set; }` | [TsgcAI_MCP_Client_Options](TsgcAI_MCP_Client_Options.md) |
| `TsgcAI_MCP_ProtocolEra NegotiatedEra { get; }` | [TsgcAI_MCP_ProtocolEra](TsgcAI_MCP_ProtocolEra.md) |
| `string NegotiatedProtocolVersion { get; }` | `string` |
| `TwsNotifyEvent NotifyEvents { get; set; }` | [TwsNotifyEvent](TwsNotifyEvent.md) |
| `TsgcAI_MCP_Response_ServerDiscover ServerDiscover { get; }` | [TsgcAI_MCP_Response_ServerDiscover](TsgcAI_MCP_Response_ServerDiscover.md) |
| `TsgcAI_MCP_Session_Type Session { get; }` | [TsgcAI_MCP_Session_Type](TsgcAI_MCP_Session_Type.md) |
| `string URL { get; }` | `string` |

## Events

| Event | Handler |
| --- | --- |
| `OnError` | [TsgcWSErrorEvent](esegece.sgcWebSockets.TsgcWSErrorEvent.md) |
| `OnMCPAuthorizationCredentials` | [TsgcAI_MCP_Client_OnAuthorizationCredentialsEvent](TsgcAI_MCP_Client_OnAuthorizationCredentialsEvent.md) |
| `OnMCPAuthorizationURL` | [TsgcAI_MCP_Client_OnAuthorizationURLEvent](TsgcAI_MCP_Client_OnAuthorizationURLEvent.md) |
| `OnMCPCompletionComplete` | [TsgcAI_MCP_Client_OnCompletionCompleteEvent](TsgcAI_MCP_Client_OnCompletionCompleteEvent.md) |
| `OnMCPDiscover` | [TsgcAI_MCP_Client_OnDiscoverEvent](TsgcAI_MCP_Client_OnDiscoverEvent.md) |
| `OnMCPElicitationCreate` | [TsgcAI_MCP_Client_OnElicitationCreateEvent](TsgcAI_MCP_Client_OnElicitationCreateEvent.md) |
| `OnMCPInitialize` | [TsgcAI_MCP_Client_OnInitializeEvent](TsgcAI_MCP_Client_OnInitializeEvent.md) |
| `OnMCPInputRequired` | [TsgcAI_MCP_Client_OnInputRequiredEvent](TsgcAI_MCP_Client_OnInputRequiredEvent.md) |
| `OnMCPListChanged` | [TsgcAI_MCP_Client_OnListChangedEvent](TsgcAI_MCP_Client_OnListChangedEvent.md) |
| `OnMCPListPrompts` | [TsgcAI_MCP_Client_OnListPromptsEvent](TsgcAI_MCP_Client_OnListPromptsEvent.md) |
| `OnMCPListResourceTemplates` | [TsgcAI_MCP_Client_OnListResourceTemplatesEvent](TsgcAI_MCP_Client_OnListResourceTemplatesEvent.md) |
| `OnMCPListResources` | [TsgcAI_MCP_Client_OnListResourcesEvent](TsgcAI_MCP_Client_OnListResourcesEvent.md) |
| `OnMCPListRoots` | [TsgcAI_MCP_Client_OnListRootsEvent](TsgcAI_MCP_Client_OnListRootsEvent.md) |
| `OnMCPListTools` | [TsgcAI_MCP_Client_OnListToolsEvent](TsgcAI_MCP_Client_OnListToolsEvent.md) |
| `OnMCPLoggingMessage` | [TsgcAI_MCP_Client_OnLoggingMessageEvent](TsgcAI_MCP_Client_OnLoggingMessageEvent.md) |
| `OnMCPPing` | [TsgcAI_MCP_Client_OnPingEvent](TsgcAI_MCP_Client_OnPingEvent.md) |
| `OnMCPProgress` | [TsgcAI_MCP_Client_OnProgressEvent](TsgcAI_MCP_Client_OnProgressEvent.md) |
| `OnMCPResourcesUpdated` | [TsgcAI_MCP_Client_OnResourcesUpdatedEvent](TsgcAI_MCP_Client_OnResourcesUpdatedEvent.md) |
| `OnMCPResponsePrompt` | [TsgcAI_MCP_Client_OnResponsePromptEvent](TsgcAI_MCP_Client_OnResponsePromptEvent.md) |
| `OnMCPResponseResource` | [TsgcAI_MCP_Client_OnResponseResourceEvent](TsgcAI_MCP_Client_OnResponseResourceEvent.md) |
| `OnMCPResponseTool` | [TsgcAI_MCP_Client_OnResponseToolEvent](TsgcAI_MCP_Client_OnResponseToolEvent.md) |
| `OnMCPSamplingCreateMessage` | [TsgcAI_MCP_Client_OnSamplingCreateMessageEvent](TsgcAI_MCP_Client_OnSamplingCreateMessageEvent.md) |
| `OnMCPStreamMessage` | [TsgcAI_MCP_Client_OnStreamMessageEvent](TsgcAI_MCP_Client_OnStreamMessageEvent.md) |
| `OnMCPSubscriptionAcknowledged` | [TsgcAI_MCP_Client_OnSubscriptionAcknowledgedEvent](TsgcAI_MCP_Client_OnSubscriptionAcknowledgedEvent.md) |
| `OnMCPSubscriptionClosed` | [TsgcAI_MCP_Client_OnSubscriptionClosedEvent](TsgcAI_MCP_Client_OnSubscriptionClosedEvent.md) |
| `OnMCPTaskCompleted` | [TsgcAI_MCP_Client_OnTaskEvent](TsgcAI_MCP_Client_OnTaskEvent.md) |
| `OnMCPTaskCreated` | [TsgcAI_MCP_Client_OnTaskEvent](TsgcAI_MCP_Client_OnTaskEvent.md) |
| `OnMCPTaskStatus` | [TsgcAI_MCP_Client_OnTaskEvent](TsgcAI_MCP_Client_OnTaskEvent.md) |
| `OnMCPToolChanged` | [TsgcAI_MCP_Client_OnToolChangedEvent](TsgcAI_MCP_Client_OnToolChangedEvent.md) |

## Methods

| Method | Returns |
| --- | --- |
| `TsgcAI_MCP_Response_ToolsCall CallTool(string aName, IsgcJSON aArguments)` | [TsgcAI_MCP_Response_ToolsCall](TsgcAI_MCP_Response_ToolsCall.md) |
| `void ClearPins()` | `void` |
| `void Complete(string aRefType, string aRefName, string aArgumentName, string aArgumentValue)` | `void` |
| `void Discover()` | `void` |
| `void Dispose()` | `void` |
| `IsgcJSON GetJSONInstance()` | [IsgcJSON](IsgcJSON.md) |
| `TsgcAI_MCP_Response_ToolsList GetToolsList(string aCursor)` | [TsgcAI_MCP_Response_ToolsList](TsgcAI_MCP_Response_ToolsList.md) |
| `bool Initialize()` | `bool` |
| `bool IsToolBlocked(string aName)` | `bool` |
| `void ListPrompts(string aCursor)` | `void` |
| `void ListResourceTemplates(string aCursor)` | `void` |
| `void ListResources(string aCursor)` | `void` |
| `void ListTools(string aCursor)` | `void` |
| `void PinTool(string aName)` | `void` |
| `void Ping()` | `void` |
| `void RequestPrompt(string aName, IsgcJSON aArguments)` | `void` |
| `void RequestResource(string aUri)` | `void` |
| `void RequestTool(string aName, IsgcJSON aArguments)` | `void` |
| `void SetLoggingLevel(TsgcAI_MCP_LoggingLevel aLevel)` | `void` |
| `void SubscribeResource(string aUri)` | `void` |
| `void SubscriptionsCancel(string aSubscriptionId)` | `void` |
| `string SubscriptionsListen(bool aToolsListChanged, bool aPromptsListChanged, bool aResourcesListChanged, IEnumerable<string> aResourceURIs)` | `string` |
| `void TasksCancel(string aTaskId)` | `void` |
| `TsgcAI_MCP_TaskStatus TasksGet(string aTaskId)` | [TsgcAI_MCP_TaskStatus](TsgcAI_MCP_TaskStatus.md) |
| `void TasksUpdate(string aTaskId, TsgcAI_MCP_Client_InputRequests aInputResponses)` | `void` |
| `void TasksUpdate(string aTaskId, string aInputResponses)` | `void` |
| `void UnpinTool(string aName)` | `void` |
| `void UnsubscribeResource(string aUri)` | `void` |

