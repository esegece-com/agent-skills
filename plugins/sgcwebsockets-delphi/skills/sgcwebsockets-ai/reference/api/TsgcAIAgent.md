# TsgcAIAgent

unit: sgcAI
Edition: Enterprise

Add `sgcAI` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Properties

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `Chat: TsgcAI_Chat` | [TsgcAI_Chat](../types/TsgcAI_Chat.md) | `__property TsgcAI_Chat * Chat;` | The TsgcAIChat that sends the model requests of every run. |
| `Tools: TsgcAIAgentTools` | [TsgcAIAgentTools](../types/TsgcAIAgentTools.md) | `__property TsgcAIAgentTools * Tools;` | Local tools offered to the model: name, parameters, read only flag and handler. |
| `Options: TsgcAIAgentOptions` | [TsgcAIAgentOptions](../types/TsgcAIAgentOptions.md) | `__property TsgcAIAgentOptions * Options;` | MaxSteps and ImportMCPTools. |
| `Version: String (read-only)` | `String` | `__property UnicodeString Version /* read-only */;` | Read-only component version string. |
| `Running: Boolean (read-only)` | `Boolean` | `__property bool Running /* read-only */;` | True while Run executes. |
| `StopReason: TsgcAIAgentStopReason (read-only)` | [TsgcAIAgentStopReason](../types/TsgcAIAgentStopReason.md) | `__property TsgcAIAgentStopReason StopReason /* read-only */;` | Why the last Run stopped: answer, MaxSteps, Cancel, token limit or error. |
| `StepCount: Integer (read-only)` | `Integer` | `__property int StepCount /* read-only */;` | Number of OnStep steps of the last Run. |
| `MCPClients: TsgcAIAgentMCPClients (read-only)` | [TsgcAIAgentMCPClients](../types/TsgcAIAgentMCPClients.md) | `__property TsgcAIAgentMCPClients * MCPClients /* read-only */;` | MCP clients whose tools are imported and offered to the model. |

## Events

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `OnStep: TsgcAIAgentStepEvent` | [TsgcAIAgentStepEvent](../types/TsgcAIAgentStepEvent.md) | `__property TsgcAIAgentStepEvent OnStep;` | Fired for every step of a run: model text, tool call, tool result, denied tool and final answer. |
| `OnToolCall: TsgcAIAgentToolCallEvent` | [TsgcAIAgentToolCallEvent](../types/TsgcAIAgentToolCallEvent.md) | `__property TsgcAIAgentToolCallEvent OnToolCall;` | Fired for a local tool that has no OnExecute handler and no method. |
| `OnToolApproval: TsgcAIAgentToolApprovalEvent` | [TsgcAIAgentToolApprovalEvent](../types/TsgcAIAgentToolApprovalEvent.md) | `__property TsgcAIAgentToolApprovalEvent OnToolApproval;` | Fired before a tool that needs approval runs. |
| `OnUsage: TsgcAIChatUsageEvent` | [TsgcAIChatUsageEvent](../types/TsgcAIChatUsageEvent.md) | `__property TsgcAIChatUsageEvent OnUsage;` | Fired with the tokens of every model request of a run. |

## Methods

Delphi

```pascal
function Run(const aPrompt: string): string;
procedure Cancel;
```

C++Builder

```cpp
UnicodeString __fastcall Run(const UnicodeString aPrompt);
void __fastcall Cancel();
```

| Methods | Description |
| --- | --- |
| `Run` | Sends a prompt, runs the tools the model asks for and returns the final answer. |
| `Cancel` | Stops the current run before the next model request or tool call. |

