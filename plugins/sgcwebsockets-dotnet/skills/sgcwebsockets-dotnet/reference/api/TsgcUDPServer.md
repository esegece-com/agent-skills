# TsgcUDPServer

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets
delphi unit: sgcP2P

Add `using esegece.sgcWebSockets;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Properties

| Property | Type |
| --- | --- |
| `bool Active { get; set; }` | `bool` |
| `TsgcWSBindings Bindings { get; set; }` | [TsgcWSBindings](../types/TsgcWSBindings.md) |
| `int ConnectTimeout { get; set; }` | `int` |
| `bool DTLS { get; set; }` | `bool` |
| `TsgcUDPDTLS_Options DTLSOptions { get; set; }` | [TsgcUDPDTLS_Options](../types/TsgcUDPDTLS_Options.md) |
| `string Host { get; set; }` | `string` |
| `TwsIPVersion IPVersion { get; set; }` | [TwsIPVersion](../types/TwsIPVersion.md) |
| `string LastError { get; }` | `string` |
| `TsgcUDPLogFile LogFile { get; set; }` | [TsgcUDPLogFile](../types/TsgcUDPLogFile.md) |
| `TwsNotifyEvent NotifyEvents { get; set; }` | [TwsNotifyEvent](../types/TwsNotifyEvent.md) |
| `int Port { get; set; }` | `int` |
| `bool QueueMessages { get; set; }` | `bool` |
| `int ReadTimeout { get; set; }` | `int` |
| `bool UseNagle { get; set; }` | `bool` |
| `string Version { get; }` | `string` |
| `TsgcUDPWatchDogServer_Options WatchDog { get; set; }` | [TsgcUDPWatchDogServer_Options](../types/TsgcUDPWatchDogServer_Options.md) |
| `int WriteTimeout { get; set; }` | `int` |

## Events

| Event | Handler |
| --- | --- |
| `OnBeforeWatchDog` | [TsgcUDPOnBeforeWatchDogEvent](../types/TsgcUDPOnBeforeWatchDogEvent.md) |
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
| `OnShutdown` | `EventHandler` |
| `OnStartup` | `EventHandler` |
| `OnUDPException` | [TsgcUDPExceptionEvent](../types/TsgcUDPExceptionEvent.md) |
| `OnUDPRead` | [TsgcUDPReadEvent](../types/TsgcUDPReadEvent.md) |

## Methods

| Method | Returns |
| --- | --- |
| `void AddBinding(string aIPAddress, int aPort, string aName)` | `void` |
| `void ClearDTLS()` | `void` |
| `void Dispose()` | `void` |
| `void EnterCS()` | `void` |
| `TsgcWSBinding GetBinding(string aIPAddress, int aPort)` | [TsgcWSBinding](../types/TsgcWSBinding.md) |
| `void LeaveCS()` | `void` |
| `void QueueClear()` | `void` |
| `void ReStart()` | `void` |
| `bool RemoveBinding(string aIPAddress, int aPort)` | `bool` |
| `void SetNotifyEvents(TwsNotifyEvent Value)` | `void` |
| `void Start()` | `void` |
| `void Stop()` | `void` |
| `void WriteData(string aIPAddress, int aPort, string aValue)` | `void` |
| `void WriteData(string aIPAddress, int aPort, byte[] aValue)` | `void` |
| `void WriteData(string aSourceIP, int aSourcePort, string aIPAddress, int aPort, string aValue)` | `void` |
| `void WriteData(string aSourceIP, int aSourcePort, string aIPAddress, int aPort, byte[] aValue)` | `void` |

