# TsgcQUICClient

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets
delphi unit: sgcQUIC

Add `using esegece.sgcWebSockets;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Properties

| Property | Type |
| --- | --- |
| `bool Active { get; set; }` | `bool` |
| `string Host { get; set; }` | `string` |
| `TwsNotifyEvent NotifyEvents { get; set; }` | [TwsNotifyEvent](../types/TwsNotifyEvent.md) |
| `int Port { get; set; }` | `int` |
| `TsgcQUICClient_Options QUICOptions { get; set; }` | [TsgcQUICClient_Options](../types/TsgcQUICClient_Options.md) |
| `bool SSLQUIC { get; set; }` | `bool` |
| `TsgcSSLQUICClient_Options SSLQUICOptions { get; set; }` | [TsgcSSLQUICClient_Options](../types/TsgcSSLQUICClient_Options.md) |
| `string Version { get; }` | `string` |

## Events

| Event | Handler |
| --- | --- |
| `OnQUICConnect` | [TsgcQUICConnectEvent](../types/TsgcQUICConnectEvent.md) |
| `OnQUICDisconnect` | [TsgcQUICDisconnectEvent](../types/TsgcQUICDisconnectEvent.md) |
| `OnQUICException` | [TsgcQUICExceptionEvent](../types/TsgcQUICExceptionEvent.md) |
| `OnQUICStreamData` | [TsgcQUICClientStreamDataEvent](../types/TsgcQUICClientStreamDataEvent.md) |

## Methods

| Method | Returns |
| --- | --- |
| `void ClearSSLQUIC()` | `void` |
| `bool Connect(int aTimeout)` | `bool` |
| `bool Connected()` | `bool` |
| `bool Disconnect(int aTimeout)` | `bool` |
| `void Dispose()` | `void` |
| `void EnableMultiStream()` | `void` |
| `TsgcQUICClientStream OpenStream(bool aUnidirectional)` | [TsgcQUICClientStream](../types/TsgcQUICClientStream.md) |
| `void Start()` | `void` |
| `void Stop()` | `void` |
| `void WriteData(string aValue)` | `void` |
| `void WriteData(byte[] aValue)` | `void` |
| `void WriteStreamData(TsgcQUICClientStream aStream, byte[] aData)` | `void` |

