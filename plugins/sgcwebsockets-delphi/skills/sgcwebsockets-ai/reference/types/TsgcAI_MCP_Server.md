# TsgcAI_MCP_Server

kind: class
unit: sgcAI_MCP_Server

## Properties

| Delphi | Type |
| --- | --- |
| `MCPOptions: TsgcAI_MCP_Server_Options` | [TsgcAI_MCP_Server_Options](./TsgcAI_MCP_Server_Options.md) |
| `LoggingLevel: TsgcAI_MCP_LoggingLevel` | [TsgcAI_MCP_LoggingLevel](./TsgcAI_MCP_LoggingLevel.md) |
| `Tools: TsgcAI_MCP_ToolsList` | [TsgcAI_MCP_ToolsList](./TsgcAI_MCP_ToolsList.md) |
| `Prompts: TsgcAI_MCP_PromptsList` | [TsgcAI_MCP_PromptsList](./TsgcAI_MCP_PromptsList.md) |
| `Resources: TsgcAI_MCP_ResourcesList` | [TsgcAI_MCP_ResourcesList](./TsgcAI_MCP_ResourcesList.md) |
| `ResourceTemplates: TsgcAI_MCP_ResourceTemplatesList` | [TsgcAI_MCP_ResourceTemplatesList](./TsgcAI_MCP_ResourceTemplatesList.md) |
| `Sessions: TsgcAI_MCP_Sessions` | [TsgcAI_MCP_Sessions](./TsgcAI_MCP_Sessions.md) |
| `TasksCount: Integer (read-only)` | `Integer` |
| `ListenersCount: Integer (read-only)` | `Integer` |
| `Version: String (read-only)` | `String` |

## Events

| Delphi | Type |
| --- | --- |
| `OnMCPTaskCancel: TsgcAI_MCP_Server_OnTaskCancelEvent` | [TsgcAI_MCP_Server_OnTaskCancelEvent](./TsgcAI_MCP_Server_OnTaskCancelEvent.md) |
| `OnMCPTaskUpdate: TsgcAI_MCP_Server_OnTaskUpdateEvent` | [TsgcAI_MCP_Server_OnTaskUpdateEvent](./TsgcAI_MCP_Server_OnTaskUpdateEvent.md) |
| `OnMCPSubscriptionsListen: TsgcAI_MCP_Server_OnSubscriptionsListenEvent` | [TsgcAI_MCP_Server_OnSubscriptionsListenEvent](./TsgcAI_MCP_Server_OnSubscriptionsListenEvent.md) |
| `OnMCPInitialize: TsgcAI_MCP_Server_OnInitializeEvent` | [TsgcAI_MCP_Server_OnInitializeEvent](./TsgcAI_MCP_Server_OnInitializeEvent.md) |
| `OnMCPSessionNew: TsgcAI_MCP_Server_OnSessionNewEvent` | [TsgcAI_MCP_Server_OnSessionNewEvent](./TsgcAI_MCP_Server_OnSessionNewEvent.md) |
| `OnMCPSessionEnd: TsgcAI_MCP_Server_OnSessionEndEvent` | [TsgcAI_MCP_Server_OnSessionEndEvent](./TsgcAI_MCP_Server_OnSessionEndEvent.md) |
| `OnMCPRequestPrompt: TsgcAI_MCP_Server_OnRequestPromptEvent` | [TsgcAI_MCP_Server_OnRequestPromptEvent](./TsgcAI_MCP_Server_OnRequestPromptEvent.md) |
| `OnMCPRequestResource: TsgcAI_MCP_Server_OnRequestResourceEvent` | [TsgcAI_MCP_Server_OnRequestResourceEvent](./TsgcAI_MCP_Server_OnRequestResourceEvent.md) |
| `OnMCPRequestTool: TsgcAI_MCP_Server_OnRequestToolEvent` | [TsgcAI_MCP_Server_OnRequestToolEvent](./TsgcAI_MCP_Server_OnRequestToolEvent.md) |
| `OnMCPResponseRootsList: TsgcAI_MCP_Server_OnResponseRootsListEvent` | [TsgcAI_MCP_Server_OnResponseRootsListEvent](./TsgcAI_MCP_Server_OnResponseRootsListEvent.md) |
| `OnMCPResponseSamplingCreateMessage: TsgcAI_MCP_Server_OnResponseSamplingCreateMessageEvent` | [TsgcAI_MCP_Server_OnResponseSamplingCreateMessageEvent](./TsgcAI_MCP_Server_OnResponseSamplingCreateMessageEvent.md) |
| `OnMCPResponseElicitationCreate: TsgcAI_MCP_Server_OnResponseElicitationCreateMessageEvent` | [TsgcAI_MCP_Server_OnResponseElicitationCreateMessageEvent](./TsgcAI_MCP_Server_OnResponseElicitationCreateMessageEvent.md) |
| `OnMCPRequestResourceTemplatesList: TsgcAI_MCP_Server_OnRequestResourceTemplatesListEvent` | [TsgcAI_MCP_Server_OnRequestResourceTemplatesListEvent](./TsgcAI_MCP_Server_OnRequestResourceTemplatesListEvent.md) |
| `OnMCPResourceSubscribe: TsgcAI_MCP_Server_OnResourceSubscribeEvent` | [TsgcAI_MCP_Server_OnResourceSubscribeEvent](./TsgcAI_MCP_Server_OnResourceSubscribeEvent.md) |
| `OnMCPResourceUnsubscribe: TsgcAI_MCP_Server_OnResourceUnsubscribeEvent` | [TsgcAI_MCP_Server_OnResourceUnsubscribeEvent](./TsgcAI_MCP_Server_OnResourceUnsubscribeEvent.md) |
| `OnMCPLoggingSetLevel: TsgcAI_MCP_Server_OnLoggingSetLevelEvent` | [TsgcAI_MCP_Server_OnLoggingSetLevelEvent](./TsgcAI_MCP_Server_OnLoggingSetLevelEvent.md) |
| `OnMCPCompletionComplete: TsgcAI_MCP_Server_OnCompletionCompleteEvent` | [TsgcAI_MCP_Server_OnCompletionCompleteEvent](./TsgcAI_MCP_Server_OnCompletionCompleteEvent.md) |
| `OnMCPProgress: TsgcAI_MCP_Server_OnProgressEvent` | [TsgcAI_MCP_Server_OnProgressEvent](./TsgcAI_MCP_Server_OnProgressEvent.md) |
| `OnMCPCancelled: TsgcAI_MCP_Server_OnCancelledEvent` | [TsgcAI_MCP_Server_OnCancelledEvent](./TsgcAI_MCP_Server_OnCancelledEvent.md) |
| `OnStdioWrite: TsgcAI_MCP_Server_OnStdioWriteEvent` | [TsgcAI_MCP_Server_OnStdioWriteEvent](./TsgcAI_MCP_Server_OnStdioWriteEvent.md) |
| `OnMCPRequestNotification: TsgcAI_MCP_Server_OnRequestNotificationEvent` | [TsgcAI_MCP_Server_OnRequestNotificationEvent](./TsgcAI_MCP_Server_OnRequestNotificationEvent.md) |

## Methods

```pascal
procedure SendNotificationToolsListChanged;
procedure SendNotificationPromptsListChanged;
procedure SendNotificationResourcesListChanged;
procedure SendNotificationResourcesUpdated(const aUri: string);
procedure SendLogMessage(aLevel: TsgcAI_MCP_LoggingLevel; const aLogger, aData: string);
procedure SendLogMessage(const aSession: TsgcAI_MCP_Session; aLevel: TsgcAI_MCP_LoggingLevel; const aLogger, aData: string);
procedure SendNotificationProgress(const aProgressToken: string; aProgress, aTotal: Double; const aMessage: string = '');
procedure SendNotificationProgress(const aSession: TsgcAI_MCP_Session; const aProgressToken: string; aProgress, aTotal: Double; const aMessage: string = '');
function HasClientCapability(const aSession: TsgcAI_MCP_Session; const aCapability: string): Boolean;
procedure CheckClientCapability(const aSession: TsgcAI_MCP_Session; const aCapability: string);
procedure SendNotificationCancelled(const aRequestId: string; const aReason: string = '');
function RequestRootsList(const aSession: TsgcAI_MCP_Session): string;
function RequestSamplingCreateMessage(const aSession: TsgcAI_MCP_Session; const aRequest: TsgcAI_MCP_Request_SamplingCreateMessage): string;
function RequestElicitationCreate(const aSession: TsgcAI_MCP_Session; const aRequest: TsgcAI_MCP_Request_ElicitationCreate): string;
function CreateTask(const aSession: TsgcAI_MCP_Session; const aResponse: TsgcAI_MCP_Response): TsgcAI_MCP_Task;
procedure NotifySubscriptions(const aMethod: string; const aUri: string = '');
procedure RemoveListener(const aListener: TsgcAI_MCP_Server_Listener);
procedure CloseSubscriptions;
procedure ProcessRequest(const aSession: TsgcAI_MCP_Session);
procedure ProcessResponse(const aSession: TsgcAI_MCP_Session);
```

