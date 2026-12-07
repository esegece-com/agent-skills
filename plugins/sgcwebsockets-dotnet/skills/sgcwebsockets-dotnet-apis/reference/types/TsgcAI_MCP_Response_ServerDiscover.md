# TsgcAI_MCP_Response_ServerDiscover

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets

## Properties

| Property | Type |
| --- | --- |
| `TsgcAI_MCP_CacheScope CacheScope { get; set; }` | [TsgcAI_MCP_CacheScope](TsgcAI_MCP_CacheScope.md) |
| `bool Cacheable { get; set; }` | `bool` |
| `TsgcAI_MCP_Response_Result_Capabilities Capabilities { get; set; }` | [TsgcAI_MCP_Response_Result_Capabilities](TsgcAI_MCP_Response_Result_Capabilities.md) |
| `string Id { get; set; }` | `string` |
| `TsgcAI_MCP_JSON_ID_Type IdType { get; set; }` | [TsgcAI_MCP_JSON_ID_Type](TsgcAI_MCP_JSON_ID_Type.md) |
| `string InputRequests { get; set; }` | `string` |
| `TsgcAI_MCP_InputRequests InputRequired { get; }` | [TsgcAI_MCP_InputRequests](TsgcAI_MCP_InputRequests.md) |
| `string Instructions { get; set; }` | `string` |
| `bool Modern { get; set; }` | `bool` |
| `string Raw { get; }` | `string` |
| `string RequestState { get; set; }` | `string` |
| `TsgcAI_MCP_ResultType ResultType { get; set; }` | [TsgcAI_MCP_ResultType](TsgcAI_MCP_ResultType.md) |
| `TsgcAI_MCP_Response_Params_Initialize_ServerInfo ServerInfoMeta { get; set; }` | [TsgcAI_MCP_Response_Params_Initialize_ServerInfo](TsgcAI_MCP_Response_Params_Initialize_ServerInfo.md) |
| `List<string> SupportedVersions { get; }` | `List<string>` |
| `long TTLMs { get; set; }` | `long` |
| `string TaskResult { get; set; }` | `string` |
| `string Version { get; set; }` | `string` |

## Methods

| Method | Returns |
| --- | --- |
| `void Read(string aValue)` | `void` |
| `string Write()` | `string` |

