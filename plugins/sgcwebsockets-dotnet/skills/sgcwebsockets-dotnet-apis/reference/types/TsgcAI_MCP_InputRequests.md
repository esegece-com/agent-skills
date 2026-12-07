# TsgcAI_MCP_InputRequests

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets

## Properties

| Property | Type |
| --- | --- |
| `IList<string> Capabilities { get; }` | `IList<string>` |
| `int Count { get; }` | `int` |
| `string RequestState { get; set; }` | `string` |
| `string Text { get; }` | `string` |

## Methods

| Method | Returns |
| --- | --- |
| `void AddElicitation(string aKey, string aMessage, string aRequestedSchemaJSON)` | `void` |
| `void AddElicitationURL(string aKey, string aMessage, string aURL)` | `void` |
| `void AddRequest(string aKey, string aMethod, string aParamsJSON)` | `void` |
| `void AddRoots(string aKey)` | `void` |
| `void AddSampling(string aKey, string aMessagesJSON, string aSystemPrompt, int aMaxTokens)` | `void` |
| `void Clear()` | `void` |
| `bool IsInputRequired()` | `bool` |

