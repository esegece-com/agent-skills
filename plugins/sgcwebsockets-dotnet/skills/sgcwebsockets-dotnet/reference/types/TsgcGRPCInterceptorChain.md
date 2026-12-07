# TsgcGRPCInterceptorChain

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets

## Methods

| Method | Returns |
| --- | --- |
| `void Add(TsgcGRPCInterceptor aInterceptor)` | `void` |
| `void Clear()` | `void` |
| `int Count()` | `int` |
| `void ExecuteAfterStreamClose(TsgcGRPCInterceptorContext aContext, TsgcGRPCStatusCode aStatusCode, string aStatusMessage)` | `void` |
| `void ExecuteAfterUnaryCall(TsgcGRPCInterceptorContext aContext, TsgcGRPCResponse aResponse)` | `void` |
| `void ExecuteBeforeStreamOpen(TsgcGRPCInterceptorContext aContext)` | `void` |
| `void ExecuteBeforeUnaryCall(TsgcGRPCInterceptorContext aContext)` | `void` |
| `void ExecuteOnError(TsgcGRPCInterceptorContext aContext, TsgcGRPCStatusCode aStatusCode, string aStatusMessage)` | `void` |
| `void ExecuteOnStreamMessage(TsgcGRPCInterceptorContext aContext, TsgcGRPCStreamMessage aMessage)` | `void` |
| `TsgcGRPCInterceptor GetInterceptor(int aIndex)` | [TsgcGRPCInterceptor](TsgcGRPCInterceptor.md) |
| `void Remove(TsgcGRPCInterceptor aInterceptor)` | `void` |

