# TsgcTURNClient

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets
delphi unit: sgcP2P

Add `using esegece.sgcWebSockets;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Properties

| Property | Type |
| --- | --- |
| `TsgcTURNClient_Allocation Allocation { get; set; }` | [TsgcTURNClient_Allocation](../types/TsgcTURNClient_Allocation.md) |
| `string Host { get; set; }` | `string` |
| `TwsIPVersion IPVersion { get; set; }` | [TwsIPVersion](../types/TwsIPVersion.md) |
| `string LastError { get; }` | `string` |
| `TsgcSTUNLogFile LogFile { get; set; }` | [TsgcSTUNLogFile](../types/TsgcSTUNLogFile.md) |
| `TwsNotifyEvent NotifyEvents { get; set; }` | [TwsNotifyEvent](../types/TwsNotifyEvent.md) |
| `int Port { get; set; }` | `int` |
| `bool QueueMessages { get; set; }` | `bool` |
| `TsgcSTUNPRetransmissionClient_Options RetransmissionOptions { get; set; }` | [TsgcSTUNPRetransmissionClient_Options](../types/TsgcSTUNPRetransmissionClient_Options.md) |
| `TsgcSTUNClient_Options STUNOptions { get; set; }` | [TsgcSTUNClient_Options](../types/TsgcSTUNClient_Options.md) |
| `TsgcTURNClient_Options TURNOptions { get; set; }` | [TsgcTURNClient_Options](../types/TsgcTURNClient_Options.md) |
| `TsgcSTUNTransport Transport { get; set; }` | [TsgcSTUNTransport](../types/TsgcSTUNTransport.md) |
| `string Version { get; }` | `string` |

## Events

| Event | Handler |
| --- | --- |
| `OnBinary` | [TsgcWSBinaryEvent](../types/TsgcWSBinaryEvent.md) |
| `OnConnect` | [TsgcWSConnectEvent](../types/TsgcWSConnectEvent.md) |
| `OnDTLSRead` | [TsgcSTUNDTLSReadEvent](../types/TsgcSTUNDTLSReadEvent.md) |
| `OnDisconnect` | [TsgcWSDisconnectEvent](../types/TsgcWSDisconnectEvent.md) |
| `OnError` | [TsgcWSErrorEvent](../types/esegece.sgcWebSockets.TsgcWSErrorEvent.md) |
| `OnException` | [TsgcExceptionEvent](../types/TsgcExceptionEvent.md) |
| `OnFragmented` | [TsgcWSFragmentedEvent](../types/TsgcWSFragmentedEvent.md) |
| `OnMessage` | [TsgcWSMessageEvent](../types/TsgcWSMessageEvent.md) |
| `OnQueueDrained` | [TsgcWSQueueDrainedEvent](../types/TsgcWSQueueDrainedEvent.md) |
| `OnSTUNBeforeSend` | [TsgcSTUNBeforeSendEvent](../types/TsgcSTUNBeforeSendEvent.md) |
| `OnSTUNException` | [TsgcSTUNExceptionEvent](../types/TsgcSTUNExceptionEvent.md) |
| `OnSTUNResponseError` | [TsgcSTUNResponseErrorEvent](../types/TsgcSTUNResponseErrorEvent.md) |
| `OnSTUNResponseSuccess` | [TsgcSTUNResponseSuccessEvent](../types/TsgcSTUNResponseSuccessEvent.md) |
| `OnSendBufferFull` | [TsgcWSSendBufferFullEvent](../types/TsgcWSSendBufferFullEvent.md) |

## Methods

| Method | Returns |
| --- | --- |
| `void Allocate()` | `void` |
| `void ChannelBind(string aPeerIP, int aPeerPort)` | `void` |
| `void Clear()` | `void` |
| `void Close()` | `void` |
| `void CreatePermission(string aPeerIP)` | `void` |
| `void Dispose()` | `void` |
| `bool GetLocalSocketBinding(out string aIPAddress, out int aPort)` | `bool` |
| `void QueueClear()` | `void` |
| `void Refresh(int aLifetime)` | `void` |
| `bool SendBindingRequest(string aHost, int aPort)` | `bool` |
| `void SendChannelData(int aChannelID, string aData)` | `void` |
| `void SendChannelData(int aChannelID, byte[] aData)` | `void` |
| `void SendIndication(string aPeerIP, int aPeerPort, string aData)` | `void` |
| `void SendIndication(string aPeerIP, int aPeerPort, byte[] aData)` | `void` |
| `bool SendRequest()` | `bool` |
| `void SetNotifyEvents(TwsNotifyEvent Value)` | `void` |
| `void WriteData(byte[] aBytes)` | `void` |
| `void WriteData(string aIPAddress, int aPort, byte[] aBytes)` | `void` |

