# TsgcAIAgentTool

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets

## Properties

| Property | Type |
| --- | --- |
| `string Description { get; set; }` | `string` |
| `bool Enabled { get; set; }` | `bool` |
| `string InputSchema { get; set; }` | `string` |
| `TsgcWSAPI_Client_MCP MCPClient { get; }` | [TsgcWSAPI_Client_MCP](TsgcWSAPI_Client_MCP.md) |
| `string Name { get; set; }` | `string` |
| `TsgcAIAgentToolParams Parameters { get; set; }` | `TsgcAIAgentToolParams` |
| `bool ReadOnly { get; set; }` | `bool` |

## Events

| Event | Handler |
| --- | --- |
| `OnExecute` | `TsgcAIAgentToolExecuteEvent` |

## Methods

| Method | Returns |
| --- | --- |
| `TsgcAIAgentToolParam AddParam(string aName, TsgcAIAgentToolParamType aType, string aDescription, bool aRequired)` | `TsgcAIAgentToolParam` |
| `void Assign(TsgcAIAgentTool aSource)` | `void` |

