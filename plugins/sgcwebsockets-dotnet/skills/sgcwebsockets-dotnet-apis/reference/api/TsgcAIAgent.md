# TsgcAIAgent

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets
delphi unit: sgcAI

Add `using esegece.sgcWebSockets;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Properties

| Property | Type |
| --- | --- |
| `TsgcAI_Chat Chat { get; set; }` | [TsgcAI_Chat](../types/TsgcAI_Chat.md) |
| `TsgcAIAgentMCPClients MCPClients { get; }` | [TsgcAIAgentMCPClients](../types/TsgcAIAgentMCPClients.md) |
| `TsgcAIAgentOptions Options { get; set; }` | [TsgcAIAgentOptions](../types/TsgcAIAgentOptions.md) |
| `bool Running { get; }` | `bool` |
| `int StepCount { get; }` | `int` |
| `TsgcAIAgentStopReason StopReason { get; }` | [TsgcAIAgentStopReason](../types/TsgcAIAgentStopReason.md) |
| `TsgcAIAgentTools Tools { get; set; }` | [TsgcAIAgentTools](../types/TsgcAIAgentTools.md) |

## Events

| Event | Handler |
| --- | --- |
| `OnStep` | [TsgcAIAgentStepEvent](../types/TsgcAIAgentStepEvent.md) |
| `OnToolApproval` | [TsgcAIAgentToolApprovalEvent](../types/TsgcAIAgentToolApprovalEvent.md) |
| `OnToolCall` | [TsgcAIAgentToolCallEvent](../types/TsgcAIAgentToolCallEvent.md) |
| `OnUsage` | [TsgcAIChatUsageEvent](../types/TsgcAIChatUsageEvent.md) |

## Methods

| Method | Returns |
| --- | --- |
| `void Cancel()` | `void` |
| `string Run(string aPrompt)` | `string` |

