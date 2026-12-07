# TsgcAI_MCP_Task

kind: class
unit: sgcAI_MCP_Server

## Properties

| Delphi | Type |
| --- | --- |
| `TaskId: string (read-only)` | `string` |
| `Method: string (read-only)` | `string` |
| `Name: string (read-only)` | `string` |
| `Principal: string (read-only)` | `string` |
| `Status: TsgcAI_MCP_TaskStatus (read-only)` | [TsgcAI_MCP_TaskStatus](./TsgcAI_MCP_TaskStatus.md) |
| `StatusMessage: string (read-only)` | `string` |
| `IsCancelled: Boolean (read-only)` | `Boolean` |

## Methods

```pascal
function Complete(const aResponse: TsgcAI_MCP_Response_ToolsCall): Boolean;
function Complete(const aResultJSON: string): Boolean;
function Fail(aCode: Integer; const aMessage: string; const aDataJSON: string = ''): Boolean;
function RequireInput(const aInputRequests: TsgcAI_MCP_InputRequests): Boolean;
procedure SetStatusMessage(const aMessage: string);
```

