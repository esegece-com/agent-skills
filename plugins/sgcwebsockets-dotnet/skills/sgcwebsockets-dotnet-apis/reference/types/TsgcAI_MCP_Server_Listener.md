# TsgcAI_MCP_Server_Listener

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets

## Properties

| Property | Type |
| --- | --- |
| `bool Completed { get; }` | `bool` |
| `TsgcAI_MCP_JSON_ID_Type IdType { get; set; }` | [TsgcAI_MCP_JSON_ID_Type](TsgcAI_MCP_JSON_ID_Type.md) |
| `bool PromptsListChanged { get; set; }` | `bool` |
| `List<string> ResourceSubscriptions { get; }` | `List<string>` |
| `bool ResourcesListChanged { get; set; }` | `bool` |
| `string SubscriptionId { get; set; }` | `string` |
| `bool ToolsListChanged { get; set; }` | `bool` |
| `TsgcAI_MCP_Transport Transport { get; set; }` | [TsgcAI_MCP_Transport](TsgcAI_MCP_Transport.md) |

## Methods

| Method | Returns |
| --- | --- |
| `void Complete()` | `void` |
| `bool Dequeue(List<string> aList)` | `bool` |
| `void Enqueue(string aText)` | `void` |
| `string GetAcknowledged()` | `string` |
| `string GetCompleteResponse()` | `string` |
| `string GetNotification(string aMethod, string aUri)` | `string` |
| `bool Matches(string aMethod, string aUri)` | `bool` |

