# TsgcAI_MCP_Request_Initialize

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets

## Properties

| Property | Type |
| --- | --- |
| `TsgcAI_MCP_Request_Params_Initialize_Capabilities Capabilities { get; set; }` | [TsgcAI_MCP_Request_Params_Initialize_Capabilities](TsgcAI_MCP_Request_Params_Initialize_Capabilities.md) |
| `TsgcAI_MCP_Request_Params_Initialize_ClientInfo ClientInfo { get; set; }` | [TsgcAI_MCP_Request_Params_Initialize_ClientInfo](TsgcAI_MCP_Request_Params_Initialize_ClientInfo.md) |
| `string Id { get; set; }` | `string` |
| `TsgcAI_MCP_JSON_ID_Type IdType { get; set; }` | [TsgcAI_MCP_JSON_ID_Type](TsgcAI_MCP_JSON_ID_Type.md) |
| `string InputResponses { get; set; }` | `string` |
| `string MetaClientCapabilities { get; set; }` | `string` |
| `TsgcAI_MCP_Request_Params_Initialize_ClientInfo MetaClientInfo { get; set; }` | [TsgcAI_MCP_Request_Params_Initialize_ClientInfo](TsgcAI_MCP_Request_Params_Initialize_ClientInfo.md) |
| `string MetaLogLevel { get; set; }` | `string` |
| `string MetaProtocolVersion { get; set; }` | `string` |
| `string Method { get; set; }` | `string` |
| `IsgcObjectJSON Params { get; set; }` | [IsgcObjectJSON](IsgcObjectJSON.md) |
| `string ProgressToken { get; set; }` | `string` |
| `string ProtocolVersion { get; set; }` | `string` |
| `string Raw { get; }` | `string` |
| `string RequestState { get; set; }` | `string` |
| `string Version { get; set; }` | `string` |

## Methods

| Method | Returns |
| --- | --- |
| `bool HasInputResponse(string aKey)` | `bool` |
| `string InputResponse(string aKey)` | `string` |
| `void Read(string aValue)` | `void` |
| `string Write()` | `string` |

