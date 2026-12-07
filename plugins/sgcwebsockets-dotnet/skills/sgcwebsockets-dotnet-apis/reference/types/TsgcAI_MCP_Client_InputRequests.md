# TsgcAI_MCP_Client_InputRequests

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets

## Properties

| Property | Type |
| --- | --- |
| `int Count { get; }` | `int` |
| `IReadOnlyList<string> Keys { get; }` | `IReadOnlyList<string>` |
| `IReadOnlyList<string> Methods { get; }` | `IReadOnlyList<string>` |
| `IReadOnlyList<string> Params { get; }` | `IReadOnlyList<string>` |
| `IReadOnlyList<string> Responses { get; }` | `IReadOnlyList<string>` |

## Methods

| Method | Returns |
| --- | --- |
| `void Add(string aKey, string aMethod, string aParams)` | `void` |
| `void Clear()` | `void` |
| `string GetInputResponsesJSON()` | `string` |
| `int IndexOfKey(string aKey)` | `int` |
| `bool IsCompleted()` | `bool` |
| `void Read(string aInputRequests)` | `void` |
| `void SetElicitationAccept(string aKey, string aContentJSON)` | `void` |
| `void SetElicitationDecline(string aKey)` | `void` |
| `void SetResponse(string aKey, string aResultJSON)` | `void` |
| `void SetRoots(string aKey, string aRootsJSON)` | `void` |

