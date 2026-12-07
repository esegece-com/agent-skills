# TsgcWSAPIServer_MCP

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets
delphi unit: sgcAI

Add `using esegece.sgcWebSockets;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Properties

| Property | Type |
| --- | --- |
| `TsgcWSMCPServerEndpoint_Options EndpointOptions { get; set; }` | [TsgcWSMCPServerEndpoint_Options](../types/TsgcWSMCPServerEndpoint_Options.md) |
| `int ListenersCount { get; }` | `int` |
| `TsgcAI_MCP_Server_Options MCPOptions { get; set; }` | [TsgcAI_MCP_Server_Options](../types/TsgcAI_MCP_Server_Options.md) |
| `TsgcAI_MCP_Server MCPServer { get; }` | [TsgcAI_MCP_Server](../types/TsgcAI_MCP_Server.md) |
| `TsgcAI_MCP_PromptsList Prompts { get; }` | [TsgcAI_MCP_PromptsList](../types/TsgcAI_MCP_PromptsList.md) |
| `TsgcAI_MCP_ResourceTemplatesList ResourceTemplates { get; }` | [TsgcAI_MCP_ResourceTemplatesList](../types/TsgcAI_MCP_ResourceTemplatesList.md) |
| `TsgcAI_MCP_ResourcesList Resources { get; }` | [TsgcAI_MCP_ResourcesList](../types/TsgcAI_MCP_ResourcesList.md) |
| `TsgcWSComponent_Server Server { get; set; }` | [TsgcWSComponent_Server](../types/TsgcWSComponent_Server.md) |
| `int TasksCount { get; }` | `int` |
| `TsgcAI_MCP_ToolsList Tools { get; }` | [TsgcAI_MCP_ToolsList](../types/TsgcAI_MCP_ToolsList.md) |
| `TsgcWSMCPServerTransport_Options TransportOptions { get; }` | [TsgcWSMCPServerTransport_Options](../types/TsgcWSMCPServerTransport_Options.md) |

## Events

| Event | Handler |
| --- | --- |
| `OnMCPCancelled` | [TsgcAI_MCP_Server_OnCancelledEvent](../types/TsgcAI_MCP_Server_OnCancelledEvent.md) |
| `OnMCPCompletionComplete` | [TsgcAI_MCP_Server_OnCompletionCompleteEvent](../types/TsgcAI_MCP_Server_OnCompletionCompleteEvent.md) |
| `OnMCPException` | [TsgcMCPServerOnExceptionEvent](../types/TsgcMCPServerOnExceptionEvent.md) |
| `OnMCPHTTPRequest` | [TsgcMCPServerOnHTTPRequestEvent](../types/TsgcMCPServerOnHTTPRequestEvent.md) |
| `OnMCPHTTPResponse` | [TsgcMCPServerOnHTTPResponseEvent](../types/TsgcMCPServerOnHTTPResponseEvent.md) |
| `OnMCPInitialize` | [TsgcAI_MCP_Server_OnInitializeEvent](../types/TsgcAI_MCP_Server_OnInitializeEvent.md) |
| `OnMCPLoggingSetLevel` | [TsgcAI_MCP_Server_OnLoggingSetLevelEvent](../types/TsgcAI_MCP_Server_OnLoggingSetLevelEvent.md) |
| `OnMCPProgress` | [TsgcAI_MCP_Server_OnProgressEvent](../types/TsgcAI_MCP_Server_OnProgressEvent.md) |
| `OnMCPRequestPrompt` | [TsgcAI_MCP_Server_OnRequestPromptEvent](../types/TsgcAI_MCP_Server_OnRequestPromptEvent.md) |
| `OnMCPRequestResource` | [TsgcAI_MCP_Server_OnRequestResourceEvent](../types/TsgcAI_MCP_Server_OnRequestResourceEvent.md) |
| `OnMCPRequestResourceTemplatesList` | [TsgcAI_MCP_Server_OnRequestResourceTemplatesListEvent](../types/TsgcAI_MCP_Server_OnRequestResourceTemplatesListEvent.md) |
| `OnMCPRequestTool` | [TsgcAI_MCP_Server_OnRequestToolEvent](../types/TsgcAI_MCP_Server_OnRequestToolEvent.md) |
| `OnMCPResourceSubscribe` | [TsgcAI_MCP_Server_OnResourceSubscribeEvent](../types/TsgcAI_MCP_Server_OnResourceSubscribeEvent.md) |
| `OnMCPResourceUnsubscribe` | [TsgcAI_MCP_Server_OnResourceUnsubscribeEvent](../types/TsgcAI_MCP_Server_OnResourceUnsubscribeEvent.md) |
| `OnMCPResponseElicitationCreate` | [TsgcAI_MCP_Server_OnResponseElicitationCreateMessageEvent](../types/TsgcAI_MCP_Server_OnResponseElicitationCreateMessageEvent.md) |
| `OnMCPResponseRootsList` | [TsgcAI_MCP_Server_OnResponseRootsListEvent](../types/TsgcAI_MCP_Server_OnResponseRootsListEvent.md) |
| `OnMCPResponseSamplingCreateMessage` | [TsgcAI_MCP_Server_OnResponseSamplingCreateMessageEvent](../types/TsgcAI_MCP_Server_OnResponseSamplingCreateMessageEvent.md) |
| `OnMCPSessionEnd` | [TsgcAI_MCP_Server_OnSessionEndEvent](../types/TsgcAI_MCP_Server_OnSessionEndEvent.md) |
| `OnMCPSessionNew` | [TsgcAI_MCP_Server_OnSessionNewEvent](../types/TsgcAI_MCP_Server_OnSessionNewEvent.md) |
| `OnMCPTaskCancel` | [TsgcAI_MCP_Server_OnTaskCancelEvent](../types/TsgcAI_MCP_Server_OnTaskCancelEvent.md) |
| `OnMCPTaskUpdate` | [TsgcAI_MCP_Server_OnTaskUpdateEvent](../types/TsgcAI_MCP_Server_OnTaskUpdateEvent.md) |

## Methods

| Method | Returns |
| --- | --- |
| `void CheckClientCapability(TsgcAI_MCP_Session aSession, string aCapability)` | `void` |
| `void CloseSubscriptions()` | `void` |
| `TsgcAI_MCP_Task CreateTask(TsgcAI_MCP_Session aSession, TsgcAI_MCP_Response aResponse)` | [TsgcAI_MCP_Task](../types/TsgcAI_MCP_Task.md) |
| `void Dispose()` | `void` |
| `bool HasClientCapability(TsgcAI_MCP_Session aSession, string aCapability)` | `bool` |
| `void NotifySubscriptions(string aMethod, string aUri)` | `void` |
| `void OnMCPRequestNotificationEvent(object Sender, TsgcAI_MCP_Session aSession, string aText)` | `void` |
| `void OnMCPSubscriptionsListenEvent(object Sender, TsgcAI_MCP_Session aSession, TsgcAI_MCP_Server_Listener aListener)` | `void` |
| `void OnMCPTaskCancelEvent(object Sender, TsgcAI_MCP_Task aTask)` | `void` |
| `void OnMCPTaskUpdateEvent(object Sender, TsgcAI_MCP_Task aTask, string aInputResponses)` | `void` |
| `bool RequestElicitationCreate(string aSessionId, TsgcAI_MCP_Request_ElicitationCreate aRequest)` | `bool` |
| `bool RequestRootsList(string aSessionId)` | `bool` |
| `bool RequestSamplingCreateMessage(string aSessionId, TsgcAI_MCP_Request_SamplingCreateMessage aRequest)` | `bool` |
| `void SendLogMessage(TsgcAI_MCP_LoggingLevel aLevel, string aLogger, string aData)` | `void` |
| `void SendLogMessage(TsgcAI_MCP_Session aSession, TsgcAI_MCP_LoggingLevel aLevel, string aLogger, string aData)` | `void` |
| `void SendNotificationProgress(TsgcAI_MCP_Session aSession, string aProgressToken, double aProgress, double aTotal, string aMessage)` | `void` |
| `void SendNotificationPromptsListChanged()` | `void` |
| `void SendNotificationResourcesListChanged()` | `void` |
| `void SendNotificationResourcesUpdated(string aUri)` | `void` |
| `void SendNotificationToolsListChanged()` | `void` |

