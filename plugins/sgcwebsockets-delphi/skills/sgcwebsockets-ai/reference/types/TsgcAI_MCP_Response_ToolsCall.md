# TsgcAI_MCP_Response_ToolsCall

kind: class
unit: sgcAI_MCP_Classes

## Properties

| Delphi | Type |
| --- | --- |
| `Result: TsgcAI_MCP_Response_ToolsCall_Result` | [TsgcAI_MCP_Response_ToolsCall_Result](./TsgcAI_MCP_Response_ToolsCall_Result.md) |
| `Id: string` | `string` |
| `IdType: TsgcAI_MCP_JSON_ID_Type` | [TsgcAI_MCP_JSON_ID_Type](./TsgcAI_MCP_JSON_ID_Type.md) |
| `Modern: Boolean` | `Boolean` |
| `ResultType: TsgcAI_MCP_ResultType` | [TsgcAI_MCP_ResultType](./TsgcAI_MCP_ResultType.md) |
| `ServerInfoMeta: TsgcAI_MCP_Response_Params_Initialize_ServerInfo` | [TsgcAI_MCP_Response_Params_Initialize_ServerInfo](./TsgcAI_MCP_Response_Params_Initialize_ServerInfo.md) |
| `TTLMs: Int64` | `Int64` |
| `CacheScope: TsgcAI_MCP_CacheScope` | [TsgcAI_MCP_CacheScope](./TsgcAI_MCP_CacheScope.md) |
| `Cacheable: Boolean` | `Boolean` |
| `InputRequests: string` | `string` |
| `RequestState: string` | `string` |
| `InputRequired: TsgcAI_MCP_InputRequests (read-only)` | [TsgcAI_MCP_InputRequests](./TsgcAI_MCP_InputRequests.md) |
| `TaskResult: string` | `string` |
| `IsError: Boolean` | `Boolean` |
| `ErrorCode: Integer` | `Integer` |
| `ErrorMessage: string` | `string` |
| `ErrorData: string` | `string` |
| `Version: string` | `string` |
| `Raw: string (read-only)` | `string` |

## Methods

```pascal
procedure Read(const aValue: string);
function Write: string;
```

