# TsgcAI_MCP_Client_Task

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets

## Properties

| Property | Type |
| --- | --- |
| `string CreatedAt { get; }` | `string` |
| `string Error { get; }` | `string` |
| `string InputRequests { get; }` | `string` |
| `string LastUpdatedAt { get; }` | `string` |
| `int PollIntervalMs { get; }` | `int` |
| `string Result { get; }` | `string` |
| `TsgcAI_MCP_TaskStatus Status { get; }` | [TsgcAI_MCP_TaskStatus](TsgcAI_MCP_TaskStatus.md) |
| `string StatusMessage { get; }` | `string` |
| `long TTLMs { get; }` | `long` |
| `string TaskId { get; }` | `string` |
| `string Text { get; }` | `string` |
| `string ToolName { get; }` | `string` |

## Methods

| Method | Returns |
| --- | --- |
| `bool IsTerminal()` | `bool` |
| `void Read(string aTask)` | `void` |

