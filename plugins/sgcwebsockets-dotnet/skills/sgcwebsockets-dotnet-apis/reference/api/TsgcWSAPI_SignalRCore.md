# TsgcWSAPI_SignalRCore

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets
delphi unit: sgcWebSocket_APIs

Add `using esegece.sgcWebSockets;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Properties

| Property | Type |
| --- | --- |
| `TsgcWSComponent_WSClient Client { get; set; }` | [TsgcWSComponent_WSClient](../types/TsgcWSComponent_WSClient.md) |
| `string LastError { get; }` | `string` |
| `TwsNotifyEvent NotifyEvents { get; set; }` | [TwsNotifyEvent](../types/TwsNotifyEvent.md) |
| `bool QueueMessages { get; set; }` | `bool` |
| `bool RawMessages { get; set; }` | `bool` |
| `TsgcWSSignalRCore_Options SignalRCore { get; set; }` | [TsgcWSSignalRCore_Options](../types/TsgcWSSignalRCore_Options.md) |
| `TsgcWSAPIThrottle_Options Throttle { get; set; }` | [TsgcWSAPIThrottle_Options](../types/TsgcWSAPIThrottle_Options.md) |
| `string URL { get; }` | `string` |
| `string Version { get; }` | `string` |

## Events

| Event | Handler |
| --- | --- |
| `OnBinary` | [TsgcWSBinaryEvent](../types/TsgcWSBinaryEvent.md) |
| `OnConnect` | [TsgcWSConnectEvent](../types/TsgcWSConnectEvent.md) |
| `OnDisconnect` | [TsgcWSDisconnectEvent](../types/TsgcWSDisconnectEvent.md) |
| `OnError` | [TsgcWSErrorEvent](../types/esegece.sgcWebSockets.TsgcWSErrorEvent.md) |
| `OnException` | [TsgcExceptionEvent](../types/TsgcExceptionEvent.md) |
| `OnFragmented` | [TsgcWSFragmentedEvent](../types/TsgcWSFragmentedEvent.md) |
| `OnMessage` | [TsgcWSMessageEvent](../types/TsgcWSMessageEvent.md) |
| `OnQueueDrained` | [TsgcWSQueueDrainedEvent](../types/TsgcWSQueueDrainedEvent.md) |
| `OnSendBufferFull` | [TsgcWSSendBufferFullEvent](../types/TsgcWSSendBufferFullEvent.md) |
| `OnSignalRCoreBeforeConnect` | [TsgcWSSignalRCoreBeforeConnectEvent](../types/TsgcWSSignalRCoreBeforeConnectEvent.md) |
| `OnSignalRCoreCancelInvocation` | [TsgcWSSignalRCoreCancelInvocationEvent](../types/TsgcWSSignalRCoreCancelInvocationEvent.md) |
| `OnSignalRCoreClose` | [TsgcWSSignalRCoreCloseEvent](../types/TsgcWSSignalRCoreCloseEvent.md) |
| `OnSignalRCoreCompletion` | [TsgcWSSignalRCoreCompletionEvent](../types/TsgcWSSignalRCoreCompletionEvent.md) |
| `OnSignalRCoreConnect` | [TsgcWSSignalRCoreConnectEvent](../types/TsgcWSSignalRCoreConnectEvent.md) |
| `OnSignalRCoreDisconnect` | [TsgcWSSignalRCoreDisconnectEvent](../types/TsgcWSSignalRCoreDisconnectEvent.md) |
| `OnSignalRCoreError` | [TsgcWSSignalRCoreErrorEvent](../types/TsgcWSSignalRCoreErrorEvent.md) |
| `OnSignalRCoreInvocation` | [TsgcWSSignalRCoreInvocationEvent](../types/TsgcWSSignalRCoreInvocationEvent.md) |
| `OnSignalRCoreKeepAlive` | [TsgcWSSignalRCoreKeepAliveEvent](../types/TsgcWSSignalRCoreKeepAliveEvent.md) |
| `OnSignalRCoreMessagePack` | [TsgcWSSignalRCoreMessagePackEvent](../types/TsgcWSSignalRCoreMessagePackEvent.md) |
| `OnSignalRCoreStreamInvocation` | [TsgcWSSignalRCoreStreamInvocationEvent](../types/TsgcWSSignalRCoreStreamInvocationEvent.md) |
| `OnSignalRCoreStreamItem` | [TsgcWSSignalRCoreStreamItemEvent](../types/TsgcWSSignalRCoreStreamItemEvent.md) |

## Methods

| Method | Returns |
| --- | --- |
| `void CancelInvocation(string aInvocationId)` | `void` |
| `void Close(string aReason)` | `void` |
| `void CompletionError(string aInvocationId, string aError)` | `void` |
| `void CompletionResult(string aInvocationId, string aResult)` | `void` |
| `void Dispose()` | `void` |
| `bool DoKeepAlive()` | `bool` |
| `void Invoke(string aTarget, object[] aArguments, string aInvocationId)` | `void` |
| `bool InvokeAndWait(string aTarget, object[] aArguments, string aInvocationId, out TSignalRCore_Completion Completion, int aTimeout)` | `bool` |
| `void InvokeStream(string aTarget, object[] aArguments, string aInvocationId)` | `void` |
| `bool InvokeStreamAndWait(string aTarget, object[] aArguments, string aInvocationId, out TSignalRCore_Completion Completion, int aTimeout)` | `bool` |
| `void Ping()` | `void` |
| `void QueueClear()` | `void` |
| `void ReConnect(string aConnectionId)` | `void` |
| `void SetNotifyEvents(TwsNotifyEvent Value)` | `void` |
| `void StreamItem(string aInvocationId, string aItem)` | `void` |
| `void WriteData(string aText)` | `void` |
| `void WriteData(Stream aStream)` | `void` |
| `void WriteData(Stream aStream, int aSize, TwsStreaming aStreaming)` | `void` |

