# TsgcMCPServerOnHTTPRequestEvent

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets

Delegate. Assign a method with this signature to the matching event.

```csharp
delegate void TsgcMCPServerOnHTTPRequestEvent(object Sender, TsgcAI_MCP_HTTPRequest aRequest, TsgcAI_MCP_HTTPResponse aResponse, ref bool Handled);
```

| Parameter | Type |
| --- | --- |
| `Sender` | `object` |
| `aRequest` | [TsgcAI_MCP_HTTPRequest](TsgcAI_MCP_HTTPRequest.md) |
| `aResponse` | [TsgcAI_MCP_HTTPResponse](TsgcAI_MCP_HTTPResponse.md) |
| `Handled` | `bool` |

