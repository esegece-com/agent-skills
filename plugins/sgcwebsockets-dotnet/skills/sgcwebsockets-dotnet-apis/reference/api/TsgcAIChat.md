# TsgcAIChat

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets
delphi unit: sgcAI

Add `using esegece.sgcWebSockets;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Properties

| Property | Type |
| --- | --- |
| `TsgcAIChatOptions ChatOptions { get; set; }` | [TsgcAIChatOptions](../types/TsgcAIChatOptions.md) |
| `TsgcAIChatFallbacks Fallbacks { get; set; }` | [TsgcAIChatFallbacks](../types/TsgcAIChatFallbacks.md) |
| `TsgcAIChatGuardrails_Base Guardrails { get; set; }` | [TsgcAIChatGuardrails_Base](../types/TsgcAIChatGuardrails_Base.md) |
| `string LastFinishReason { get; }` | `string` |
| `TsgcAIChatUsage LastUsage { get; }` | [TsgcAIChatUsage](../types/TsgcAIChatUsage.md) |
| `int MaxHistoryMessages { get; set; }` | `int` |
| `List<string> ModelAliases { get; set; }` | `List<string>` |
| `TsgcAIChatProvider Provider { get; set; }` | [TsgcAIChatProvider](../types/TsgcAIChatProvider.md) |
| `List<string> ProviderApiKeys { get; set; }` | `List<string>` |
| `string SessionId { get; set; }` | `string` |
| `string SystemMessage { get; set; }` | `string` |
| `TsgcAIChatUsageMeter_Base UsageMeter { get; set; }` | [TsgcAIChatUsageMeter_Base](../types/TsgcAIChatUsageMeter_Base.md) |
| `string UserId { get; set; }` | `string` |

## Events

| Event | Handler |
| --- | --- |
| `OnChatError` | [TsgcAIChatErrorEvent](../types/TsgcAIChatErrorEvent.md) |
| `OnChatMessage` | [TsgcAIChatMessageEvent](../types/TsgcAIChatMessageEvent.md) |
| `OnChatStream` | [TsgcAIChatStreamEvent](../types/TsgcAIChatStreamEvent.md) |
| `OnChatUsage` | [TsgcAIChatUsageEvent](../types/TsgcAIChatUsageEvent.md) |
| `OnFallback` | [TsgcAIChatFallbackEvent](../types/TsgcAIChatFallbackEvent.md) |

## Methods

| Method | Returns |
| --- | --- |
| `void AddToolResult(string aToolCallId, string aToolName, string aResult)` | `void` |
| `string Chat(string aMessage)` | `string` |
| `Task<string> ChatAsync(string aMessage, CancellationToken aCancellationToken)` | `Task<string>` |
| `string ChatJSON(string aMessage)` | `string` |
| `string ChatJSONWithAttachments(string aMessage, TsgcAIChatAttachments aAttachments)` | `string` |
| `string ChatStream(string aMessage)` | `string` |
| `string ChatWithAttachments(string aMessage, TsgcAIChatAttachments aAttachments)` | `string` |
| `string ChatWithDocument(string aMessage, string aFileName)` | `string` |
| `string ChatWithDocumentBase64(string aMessage, string aBase64, string aMediaType)` | `string` |
| `string ChatWithImage(string aMessage, string aImageFileName)` | `string` |
| `string ChatWithImageBase64(string aMessage, string aImageBase64, string aImageMediaType)` | `string` |
| `string ChatWithSystem(string aSystem, string aMessage)` | `string` |
| `string ChatWithTools(string aMessage, TsgcAIChatToolDefinitions aTools, TsgcAIChatToolCalls aToolCalls)` | `string` |
| `void ClearHistory()` | `void` |
| `void Dispose()` | `void` |
| `TsgcAIChatHistory GetHistory()` | [TsgcAIChatHistory](../types/TsgcAIChatHistory.md) |
| `void LoadModelAliasesFromFile(string aFileName)` | `void` |
| `void LoadModelAliasesFromJSON(string aJSON)` | `void` |
| `void LoadModelAliasesFromURL(string aURL)` | `void` |
| `string ResolveModel(string aModel, out TsgcAIChatProvider aProvider)` | `string` |

