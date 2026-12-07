# TsgcAIAgentTool

kind: class
unit: sgcAI_Agent

## Properties

| Delphi | Type |
| --- | --- |
| `MCPClient: TsgcWSAPI_Client_MCP (read-only)` | [TsgcWSAPI_Client_MCP](./TsgcWSAPI_Client_MCP.md) |
| `Name: string` | `string` |
| `Description: string` | `string` |
| `Parameters: TsgcAIAgentToolParams` | [TsgcAIAgentToolParams](./TsgcAIAgentToolParams.md) |
| `InputSchema: string` | `string` |
| `ReadOnly: Boolean` | `Boolean` |
| `Enabled: Boolean` | `Boolean` |

## Events

| Delphi | Type |
| --- | --- |
| `OnExecute: TsgcAIAgentToolExecuteEvent` | [TsgcAIAgentToolExecuteEvent](./TsgcAIAgentToolExecuteEvent.md) |

## Methods

```pascal
procedure Assign(Source: TPersistent);
function AddParam(const aName: string; aType: TsgcAIAgentToolParamType; const aDescription: string; aRequired: Boolean = True) : TsgcAIAgentToolParam;
```

