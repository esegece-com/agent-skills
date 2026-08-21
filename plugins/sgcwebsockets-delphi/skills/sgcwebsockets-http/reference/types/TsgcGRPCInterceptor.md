# TsgcGRPCInterceptor

kind: class
unit: sgcGRPC_Interceptors

## Methods

```pascal
procedure BeforeUnaryCall(const aContext : TsgcGRPCInterceptorContext);
procedure AfterUnaryCall(const aContext: TsgcGRPCInterceptorContext; const aResponse: TsgcGRPCResponse);
procedure BeforeStreamOpen(const aContext : TsgcGRPCInterceptorContext);
procedure OnStreamMessage(const aContext: TsgcGRPCInterceptorContext; const aMessage: TsgcGRPCStreamMessage);
procedure AfterStreamClose(const aContext: TsgcGRPCInterceptorContext; aStatusCode: TsgcGRPCStatusCode; const aStatusMessage: string);
procedure OnError(const aContext: TsgcGRPCInterceptorContext; aStatusCode: TsgcGRPCStatusCode; const aStatusMessage: string);
```

