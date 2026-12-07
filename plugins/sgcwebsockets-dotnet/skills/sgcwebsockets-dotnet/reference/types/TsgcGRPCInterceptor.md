# TsgcGRPCInterceptor

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets

## Methods

| Method | Returns |
| --- | --- |
| `void AfterStreamClose(TsgcGRPCInterceptorContext aContext, TsgcGRPCStatusCode aStatusCode, string aStatusMessage)` | `void` |
| `void AfterUnaryCall(TsgcGRPCInterceptorContext aContext, TsgcGRPCResponse aResponse)` | `void` |
| `void BeforeStreamOpen(TsgcGRPCInterceptorContext aContext)` | `void` |
| `void BeforeUnaryCall(TsgcGRPCInterceptorContext aContext)` | `void` |
| `void OnError(TsgcGRPCInterceptorContext aContext, TsgcGRPCStatusCode aStatusCode, string aStatusMessage)` | `void` |
| `void OnStreamMessage(TsgcGRPCInterceptorContext aContext, TsgcGRPCStreamMessage aMessage)` | `void` |

