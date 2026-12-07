# TsgcGRPCClient

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets
delphi unit: sgcHTTP

Add `using esegece.sgcWebSockets;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Overview

TsgcGRPCClient implements a gRPC client over HTTP/2 (using TsgcHTTP2Client as transport) and supports the four gRPC RPC patterns.

TsgcGRPCClient implements a gRPC client that runs over HTTP/2. Follow the steps below to configure this component:

**1.** Assign a **TsgcHTTP2Client** instance to the **Client** property; this component is used as the HTTP/2 transport. Set the Host, Port and TLS of the transport to point to the gRPC server.

**2.** Handle the responses using the **OnGRPCResponse** event, then connect and call a unary method. example:

```csharp
    TsgcHTTP2Client oHTTP2 = new TsgcHTTP2Client();
    oHTTP2.Host = "grpc.example.com";
    oHTTP2.Port = 443;
    oHTTP2.TLS = true;

    TsgcGRPCClient oGRPC = new TsgcGRPCClient();
    oGRPC.Client = oHTTP2;
    oGRPC.OnGRPCResponse += OnGRPCResponseEvent;
    oGRPC.CallAsync("helloworld.Greeter", "SayHello", vRequestBytes);

    void OnGRPCResponseEvent(object Sender, TsgcGRPCResponse aResponse)
    {
      if (aResponse.StatusCode == grpcOK)
        MessageBox.Show(aResponse.DataString);
    }
```

## Properties

| Property | Type |
| --- | --- |
| `TsgcGRPCChannelOptions ChannelOptions { get; set; }` | [TsgcGRPCChannelOptions](../types/TsgcGRPCClient_Base.TsgcGRPCChannelOptions.md) |
| `TsgcHTTP2CLient_Base Client { get; set; }` | [TsgcHTTP2CLient_Base](../types/TsgcHTTP2CLient_Base.md) |
| `TsgcGRPCMetadata DefaultMetadata { get; }` | [TsgcGRPCMetadata](../types/TsgcGRPCMetadata.md) |
| `TsgcGRPCInterceptorChain Interceptors { get; }` | [TsgcGRPCInterceptorChain](../types/TsgcGRPCInterceptorChain.md) |
| `string LastError { get; }` | `string` |
| `TsgcGRPCMetricsCollector MetricsCollector { get; }` | [TsgcGRPCMetricsCollector](../types/TsgcGRPCMetricsCollector.md) |
| `TwsNotifyEvent NotifyEvents { get; set; }` | [TwsNotifyEvent](../types/TwsNotifyEvent.md) |
| `bool QueueMessages { get; set; }` | `bool` |
| `TsgcGRPCRetryPolicy RetryPolicy { get; }` | [TsgcGRPCRetryPolicy](../types/TsgcGRPCRetryPolicy.md) |
| `TsgcGRPCServiceConfig ServiceConfig { get; }` | [TsgcGRPCServiceConfig](../types/TsgcGRPCServiceConfig.md) |

## Events

| Event | Handler |
| --- | --- |
| `OnBinary` | [TsgcWSBinaryEvent](../types/TsgcWSBinaryEvent.md) |
| `OnConnect` | [TsgcWSConnectEvent](../types/TsgcWSConnectEvent.md) |
| `OnDisconnect` | [TsgcWSDisconnectEvent](../types/TsgcWSDisconnectEvent.md) |
| `OnError` | [TsgcWSErrorEvent](../types/esegece.sgcWebSockets.TsgcWSErrorEvent.md) |
| `OnException` | [TsgcExceptionEvent](../types/TsgcExceptionEvent.md) |
| `OnFragmented` | [TsgcWSFragmentedEvent](../types/TsgcWSFragmentedEvent.md) |
| `OnGRPCBeforeRequest` | [TsgcGRPCClientBeforeRequestEvent](../types/TsgcGRPCClientBeforeRequestEvent.md) |
| `OnGRPCConnect` | [TsgcGRPCClientConnectEvent](../types/TsgcGRPCClientConnectEvent.md) |
| `OnGRPCDisconnect` | [TsgcGRPCClientDisconnectEvent](../types/TsgcGRPCClientDisconnectEvent.md) |
| `OnGRPCError` | [TsgcGRPCClientErrorEvent](../types/TsgcGRPCClientErrorEvent.md) |
| `OnGRPCException` | [TsgcGRPCClientExceptionEvent](../types/TsgcGRPCClientExceptionEvent.md) |
| `OnGRPCResponse` | [TsgcGRPCClientResponseEvent](../types/TsgcGRPCClientResponseEvent.md) |
| `OnGRPCStreamEnd` | [TsgcGRPCClientStreamEndEvent](../types/TsgcGRPCClientStreamEndEvent.md) |
| `OnGRPCStreamMessage` | [TsgcGRPCClientStreamMessageEvent](../types/TsgcGRPCClientStreamMessageEvent.md) |
| `OnMessage` | [TsgcWSMessageEvent](../types/TsgcWSMessageEvent.md) |
| `OnQueueDrained` | [TsgcWSQueueDrainedEvent](../types/TsgcWSQueueDrainedEvent.md) |
| `OnSendBufferFull` | [TsgcWSSendBufferFullEvent](../types/TsgcWSSendBufferFullEvent.md) |

## Methods

| Method | Returns |
| --- | --- |
| `TsgcGRPCResponse Call(string aService, string aMethod, byte[] aRequestData, TsgcGRPCCallOptions aCallOptions)` | [TsgcGRPCResponse](../types/TsgcGRPCResponse.md) |
| `void CallAsync(string aService, string aMethod, byte[] aRequestData, TsgcGRPCCallOptions aCallOptions)` | `void` |
| `string CallString(string aService, string aMethod, string aRequestData)` | `string` |
| `void CancelCall(int aStreamId)` | `void` |
| `void CloseBidiStream(int aStreamId)` | `void` |
| `TsgcGRPCResponse CloseClientStream(int aStreamId)` | [TsgcGRPCResponse](../types/TsgcGRPCResponse.md) |
| `void CloseClientStreamAsync(int aStreamId)` | `void` |
| `void Dispose()` | `void` |
| `int OpenBidiStream(string aService, string aMethod, TsgcGRPCCallOptions aCallOptions)` | `int` |
| `int OpenClientStream(string aService, string aMethod, TsgcGRPCCallOptions aCallOptions)` | `int` |
| `void QueueClear()` | `void` |
| `void SendBidiMessage(int aStreamId, byte[] aData, bool aCompress)` | `void` |
| `void SendStreamMessage(int aStreamId, byte[] aData, bool aCompress)` | `void` |
| `void ServerStreamingCall(string aService, string aMethod, byte[] aRequestData, TsgcGRPCCallOptions aCallOptions)` | `void` |
| `void SetNotifyEvents(TwsNotifyEvent Value)` | `void` |

