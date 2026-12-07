# TsgcAI_MCP_Task

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets

## Properties

| Property | Type |
| --- | --- |
| `bool IsCancelled { get; }` | `bool` |
| `string Method { get; }` | `string` |
| `string Name { get; }` | `string` |
| `string Principal { get; }` | `string` |
| `TsgcAI_MCP_TaskStatus Status { get; }` | [TsgcAI_MCP_TaskStatus](TsgcAI_MCP_TaskStatus.md) |
| `string StatusMessage { get; }` | `string` |
| `string TaskId { get; }` | `string` |

## Methods

| Method | Returns |
| --- | --- |
| `bool Complete(string aResultJSON)` | `bool` |
| `bool Complete(TsgcAI_MCP_Response_ToolsCall aResponse)` | `bool` |
| `bool Fail(int aCode, string aMessage, string aDataJSON)` | `bool` |
| `bool RequireInput(TsgcAI_MCP_InputRequests aInputRequests)` | `bool` |
| `void SetStatusMessage(string aMessage)` | `void` |

