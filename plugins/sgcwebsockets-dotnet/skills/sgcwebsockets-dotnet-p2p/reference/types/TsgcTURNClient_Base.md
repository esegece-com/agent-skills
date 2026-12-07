# TsgcTURNClient_Base

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets

## Properties

| Property | Type |
| --- | --- |
| `TsgcTURNClient_Allocation Allocation { get; set; }` | [TsgcTURNClient_Allocation](TsgcTURNClient_Allocation.md) |
| `string Host { get; set; }` | `string` |
| `TwsIPVersion IPVersion { get; set; }` | [TwsIPVersion](TwsIPVersion.md) |
| `string LastError { get; }` | `string` |
| `TsgcSTUNLogFile LogFile { get; set; }` | [TsgcSTUNLogFile](TsgcSTUNLogFile.md) |
| `TwsNotifyEvent NotifyEvents { get; set; }` | [TwsNotifyEvent](TwsNotifyEvent.md) |
| `int Port { get; set; }` | `int` |
| `bool QueueMessages { get; set; }` | `bool` |
| `TsgcSTUNPRetransmissionClient_Options RetransmissionOptions { get; set; }` | [TsgcSTUNPRetransmissionClient_Options](TsgcSTUNPRetransmissionClient_Options.md) |
| `TsgcSTUNClient_Options STUNOptions { get; set; }` | [TsgcSTUNClient_Options](TsgcSTUNClient_Options.md) |
| `TsgcTURNClient_Options TURNOptions { get; set; }` | [TsgcTURNClient_Options](TsgcTURNClient_Options.md) |
| `TsgcSTUNTransport Transport { get; set; }` | [TsgcSTUNTransport](TsgcSTUNTransport.md) |
| `string Version { get; }` | `string` |

## Events

| Event | Handler |
| --- | --- |
| `OnBinary` | [TsgcWSBinaryEvent](TsgcWSBinaryEvent.md) |
| `OnConnect` | [TsgcWSConnectEvent](TsgcWSConnectEvent.md) |
| `OnDTLSRead` | [TsgcSTUNDTLSReadEvent](TsgcSTUNDTLSReadEvent.md) |
| `OnDisconnect` | [TsgcWSDisconnectEvent](TsgcWSDisconnectEvent.md) |
| `OnError` | [TsgcWSErrorEvent](esegece.sgcWebSockets.TsgcWSErrorEvent.md) |
| `OnException` | [TsgcExceptionEvent](TsgcExceptionEvent.md) |
| `OnFragmented` | [TsgcWSFragmentedEvent](TsgcWSFragmentedEvent.md) |
| `OnMessage` | [TsgcWSMessageEvent](TsgcWSMessageEvent.md) |
| `OnQueueDrained` | [TsgcWSQueueDrainedEvent](TsgcWSQueueDrainedEvent.md) |
| `OnSTUNBeforeSend` | [TsgcSTUNBeforeSendEvent](TsgcSTUNBeforeSendEvent.md) |
| `OnSTUNException` | [TsgcSTUNExceptionEvent](TsgcSTUNExceptionEvent.md) |
| `OnSTUNResponseError` | [TsgcSTUNResponseErrorEvent](TsgcSTUNResponseErrorEvent.md) |
| `OnSTUNResponseSuccess` | [TsgcSTUNResponseSuccessEvent](TsgcSTUNResponseSuccessEvent.md) |
| `OnSendBufferFull` | [TsgcWSSendBufferFullEvent](TsgcWSSendBufferFullEvent.md) |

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

