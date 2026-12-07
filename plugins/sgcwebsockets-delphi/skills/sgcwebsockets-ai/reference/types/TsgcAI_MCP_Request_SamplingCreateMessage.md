# TsgcAI_MCP_Request_SamplingCreateMessage

kind: class
unit: sgcAI_MCP_Classes

## Properties

| Delphi | Type |
| --- | --- |
| `Params: TsgcAI_MCP_Request_SamplingCreateMessage_Params` | [TsgcAI_MCP_Request_SamplingCreateMessage_Params](./TsgcAI_MCP_Request_SamplingCreateMessage_Params.md) |
| `Id: string` | `string` |
| `IdType: TsgcAI_MCP_JSON_ID_Type` | [TsgcAI_MCP_JSON_ID_Type](./TsgcAI_MCP_JSON_ID_Type.md) |
| `ProgressToken: string` | `string` |
| `MetaProtocolVersion: string` | `string` |
| `MetaClientInfo: TsgcAI_MCP_Request_Params_Initialize_ClientInfo` | [TsgcAI_MCP_Request_Params_Initialize_ClientInfo](./TsgcAI_MCP_Request_Params_Initialize_ClientInfo.md) |
| `MetaClientCapabilities: string` | `string` |
| `MetaLogLevel: string` | `string` |
| `InputResponses: string` | `string` |
| `RequestState: string` | `string` |
| `Method: string` | `string` |
| `Version: string` | `string` |
| `Raw: string (read-only)` | `string` |

## Methods

```pascal
function HasInputResponse(const aKey: string): Boolean;
function InputResponse(const aKey: string): string;
procedure Read(const aValue: string);
function Write: string;
```

