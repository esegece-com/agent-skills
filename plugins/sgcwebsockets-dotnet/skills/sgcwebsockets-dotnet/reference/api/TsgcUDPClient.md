# TsgcUDPClient

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets
delphi unit: sgcP2P

Add `using esegece.sgcWebSockets;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Properties

| Property | Type |
| --- | --- |
| `bool DTLS { get; set; }` | `bool` |
| `TsgcUDPDTLSClient_Options DTLSOptions { get; set; }` | [TsgcUDPDTLSClient_Options](../types/TsgcUDPDTLSClient_Options.md) |
| `string Host { get; set; }` | `string` |
| `TwsIPVersion IPVersion { get; set; }` | [TwsIPVersion](../types/TwsIPVersion.md) |
| `string LastError { get; }` | `string` |
| `TsgcUDPLogFile LogFile { get; set; }` | [TsgcUDPLogFile](../types/TsgcUDPLogFile.md) |
| `TwsNotifyEvent NotifyEvents { get; set; }` | [TwsNotifyEvent](../types/TwsNotifyEvent.md) |
| `int Port { get; set; }` | `int` |
| `TsgcUDPProxy_Options Proxy { get; set; }` | [TsgcUDPProxy_Options](../types/TsgcUDPProxy_Options.md) |
| `bool QueueMessages { get; set; }` | `bool` |
| `TsgcUDPRetransmissionClient_Options RetransmissionOptions { get; }` | [TsgcUDPRetransmissionClient_Options](../types/TsgcUDPRetransmissionClient_Options.md) |
| `TsgcUDPMode UDPMode { get; set; }` | [TsgcUDPMode](../types/TsgcUDPMode.md) |
| `bool UseNagle { get; set; }` | `bool` |
| `string Version { get; }` | `string` |

## Events

| Event | Handler |
| --- | --- |
| `OnBinary` | [TsgcWSBinaryEvent](../types/TsgcWSBinaryEvent.md) |
| `OnConnect` | [TsgcWSConnectEvent](../types/TsgcWSConnectEvent.md) |
| `OnDTLSVerifyPeer` | [TsgcUDPDTLSVerifyPeerEvent](../types/TsgcUDPDTLSVerifyPeerEvent.md) |
| `OnDisconnect` | [TsgcWSDisconnectEvent](../types/TsgcWSDisconnectEvent.md) |
| `OnError` | [TsgcWSErrorEvent](../types/esegece.sgcWebSockets.TsgcWSErrorEvent.md) |
| `OnException` | [TsgcExceptionEvent](../types/TsgcExceptionEvent.md) |
| `OnFragmented` | [TsgcWSFragmentedEvent](../types/TsgcWSFragmentedEvent.md) |
| `OnMessage` | [TsgcWSMessageEvent](../types/TsgcWSMessageEvent.md) |
| `OnQueueDrained` | [TsgcWSQueueDrainedEvent](../types/TsgcWSQueueDrainedEvent.md) |
| `OnSendBufferFull` | [TsgcWSSendBufferFullEvent](../types/TsgcWSSendBufferFullEvent.md) |
| `OnUDPException` | [TsgcUDPExceptionEvent](../types/TsgcUDPExceptionEvent.md) |
| `OnUDPRead` | [TsgcUDPReadEvent](../types/TsgcUDPReadEvent.md) |

## Methods

| Method | Returns |
| --- | --- |
| `void AddBytes(byte[] aBytes)` | `void` |
| `void AddCommand(TsgcUDPCommands aCommand)` | `void` |
| `void ClearDTLS()` | `void` |
| `void Close()` | `void` |
| `void Dispose()` | `void` |
| `void EnterCS()` | `void` |
| `void LeaveCS()` | `void` |
| `void QueueClear()` | `void` |
| `void SetNotifyEvents(TwsNotifyEvent Value)` | `void` |
| `void WriteData(string aValue)` | `void` |
| `void WriteData(byte[] aValue)` | `void` |
| `void WriteData(string aIPAddress, int aPort, string aValue)` | `void` |
| `void WriteData(string aIPAddress, int aPort, byte[] aValue)` | `void` |

