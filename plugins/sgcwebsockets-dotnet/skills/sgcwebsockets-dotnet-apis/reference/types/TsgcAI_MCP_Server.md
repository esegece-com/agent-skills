# TsgcAI_MCP_Server

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets

## Properties

| Property | Type |
| --- | --- |
| `int ListenersCount { get; }` | `int` |
| `TsgcAI_MCP_LoggingLevel LoggingLevel { get; set; }` | [TsgcAI_MCP_LoggingLevel](TsgcAI_MCP_LoggingLevel.md) |
| `TsgcAI_MCP_Server_Options MCPOptions { get; set; }` | [TsgcAI_MCP_Server_Options](TsgcAI_MCP_Server_Options.md) |
| `TsgcAI_MCP_PromptsList Prompts { get; set; }` | [TsgcAI_MCP_PromptsList](TsgcAI_MCP_PromptsList.md) |
| `TsgcAI_MCP_ResourceTemplatesList ResourceTemplates { get; set; }` | [TsgcAI_MCP_ResourceTemplatesList](TsgcAI_MCP_ResourceTemplatesList.md) |
| `TsgcAI_MCP_ResourcesList Resources { get; set; }` | [TsgcAI_MCP_ResourcesList](TsgcAI_MCP_ResourcesList.md) |
| `TsgcAI_MCP_Sessions Sessions { get; set; }` | [TsgcAI_MCP_Sessions](TsgcAI_MCP_Sessions.md) |
| `int TasksCount { get; }` | `int` |
| `TsgcAI_MCP_ToolsList Tools { get; set; }` | [TsgcAI_MCP_ToolsList](TsgcAI_MCP_ToolsList.md) |

## Events

| Event | Handler |
| --- | --- |
| `OnMCPCancelled` | [TsgcAI_MCP_Server_OnCancelledEvent](TsgcAI_MCP_Server_OnCancelledEvent.md) |
| `OnMCPCompletionComplete` | [TsgcAI_MCP_Server_OnCompletionCompleteEvent](TsgcAI_MCP_Server_OnCompletionCompleteEvent.md) |
| `OnMCPInitialize` | [TsgcAI_MCP_Server_OnInitializeEvent](TsgcAI_MCP_Server_OnInitializeEvent.md) |
| `OnMCPLoggingSetLevel` | [TsgcAI_MCP_Server_OnLoggingSetLevelEvent](TsgcAI_MCP_Server_OnLoggingSetLevelEvent.md) |
| `OnMCPProgress` | [TsgcAI_MCP_Server_OnProgressEvent](TsgcAI_MCP_Server_OnProgressEvent.md) |
| `OnMCPRequestNotification` | [TsgcAI_MCP_Server_OnRequestNotificationEvent](TsgcAI_MCP_Server_OnRequestNotificationEvent.md) |
| `OnMCPRequestPrompt` | [TsgcAI_MCP_Server_OnRequestPromptEvent](TsgcAI_MCP_Server_OnRequestPromptEvent.md) |
| `OnMCPRequestResource` | [TsgcAI_MCP_Server_OnRequestResourceEvent](TsgcAI_MCP_Server_OnRequestResourceEvent.md) |
| `OnMCPRequestResourceTemplatesList` | [TsgcAI_MCP_Server_OnRequestResourceTemplatesListEvent](TsgcAI_MCP_Server_OnRequestResourceTemplatesListEvent.md) |
| `OnMCPRequestTool` | [TsgcAI_MCP_Server_OnRequestToolEvent](TsgcAI_MCP_Server_OnRequestToolEvent.md) |
| `OnMCPResourceSubscribe` | [TsgcAI_MCP_Server_OnResourceSubscribeEvent](TsgcAI_MCP_Server_OnResourceSubscribeEvent.md) |
| `OnMCPResourceUnsubscribe` | [TsgcAI_MCP_Server_OnResourceUnsubscribeEvent](TsgcAI_MCP_Server_OnResourceUnsubscribeEvent.md) |
| `OnMCPResponseElicitationCreate` | [TsgcAI_MCP_Server_OnResponseElicitationCreateMessageEvent](TsgcAI_MCP_Server_OnResponseElicitationCreateMessageEvent.md) |
| `OnMCPResponseRootsList` | [TsgcAI_MCP_Server_OnResponseRootsListEvent](TsgcAI_MCP_Server_OnResponseRootsListEvent.md) |
| `OnMCPResponseSamplingCreateMessage` | [TsgcAI_MCP_Server_OnResponseSamplingCreateMessageEvent](TsgcAI_MCP_Server_OnResponseSamplingCreateMessageEvent.md) |
| `OnMCPSessionEnd` | [TsgcAI_MCP_Server_OnSessionEndEvent](TsgcAI_MCP_Server_OnSessionEndEvent.md) |
| `OnMCPSessionNew` | [TsgcAI_MCP_Server_OnSessionNewEvent](TsgcAI_MCP_Server_OnSessionNewEvent.md) |
| `OnMCPSubscriptionsListen` | [TsgcAI_MCP_Server_OnSubscriptionsListenEvent](TsgcAI_MCP_Server_OnSubscriptionsListenEvent.md) |
| `OnMCPTaskCancel` | [TsgcAI_MCP_Server_OnTaskCancelEvent](TsgcAI_MCP_Server_OnTaskCancelEvent.md) |
| `OnMCPTaskUpdate` | [TsgcAI_MCP_Server_OnTaskUpdateEvent](TsgcAI_MCP_Server_OnTaskUpdateEvent.md) |
| `OnStdioWrite` | [TsgcAI_MCP_Server_OnStdioWriteEvent](TsgcAI_MCP_Server_OnStdioWriteEvent.md) |

## Methods

| Method | Returns |
| --- | --- |
| `void CheckClientCapability(TsgcAI_MCP_Session aSession, string aCapability)` | `void` |
| `void CloseSubscriptions()` | `void` |
| `TsgcAI_MCP_Task CreateTask(TsgcAI_MCP_Session aSession, TsgcAI_MCP_Response aResponse)` | [TsgcAI_MCP_Task](TsgcAI_MCP_Task.md) |
| `bool HasClientCapability(TsgcAI_MCP_Session aSession, string aCapability)` | `bool` |
| `void NotifySubscriptions(string aMethod, string aUri)` | `void` |
| `void ProcessRequest(TsgcAI_MCP_Session aSession)` | `void` |
| `void ProcessResponse(TsgcAI_MCP_Session aSession)` | `void` |
| `void RemoveListener(TsgcAI_MCP_Server_Listener aListener)` | `void` |
| `string RequestElicitationCreate(TsgcAI_MCP_Session aSession, TsgcAI_MCP_Request_ElicitationCreate aRequest)` | `string` |
| `string RequestRootsList(TsgcAI_MCP_Session aSession)` | `string` |
| `string RequestSamplingCreateMessage(TsgcAI_MCP_Session aSession, TsgcAI_MCP_Request_SamplingCreateMessage aRequest)` | `string` |
| `void SendLogMessage(TsgcAI_MCP_LoggingLevel aLevel, string aLogger, string aData)` | `void` |
| `void SendLogMessage(TsgcAI_MCP_Session aSession, TsgcAI_MCP_LoggingLevel aLevel, string aLogger, string aData)` | `void` |
| `void SendNotificationCancelled(string aRequestId, string aReason)` | `void` |
| `void SendNotificationProgress(string aProgressToken, double aProgress, double aTotal, string aMessage)` | `void` |
| `void SendNotificationProgress(TsgcAI_MCP_Session aSession, string aProgressToken, double aProgress, double aTotal, string aMessage)` | `void` |
| `void SendNotificationPromptsListChanged()` | `void` |
| `void SendNotificationResourcesListChanged()` | `void` |
| `void SendNotificationResourcesUpdated(string aUri)` | `void` |
| `void SendNotificationToolsListChanged()` | `void` |

