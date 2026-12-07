# TsgcQUICServer

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets
delphi unit: sgcQUIC

Add `using esegece.sgcWebSockets;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Properties

| Property | Type |
| --- | --- |
| `bool Active { get; set; }` | `bool` |
| `bool AlwaysMultiStream { get; set; }` | `bool` |
| `IReadOnlyList<TsgcQUICServerConnection> Connections { get; }` | `IReadOnlyList<TsgcQUICServerConnection>` |
| `string Host { get; set; }` | `string` |
| `TwsNotifyEvent NotifyEvents { get; set; }` | [TwsNotifyEvent](../types/TwsNotifyEvent.md) |
| `int Port { get; set; }` | `int` |
| `TsgcQUICServerOptions QUICOptions { get; set; }` | [TsgcQUICServerOptions](../types/TsgcQUICServerOptions.md) |
| `string Version { get; }` | `string` |

## Events

| Event | Handler |
| --- | --- |
| `OnQUICConnect` | [TsgcQUICServerConnectEvent](../types/TsgcQUICServerConnectEvent.md) |
| `OnQUICData` | [TsgcQUICServerDataEvent](../types/TsgcQUICServerDataEvent.md) |
| `OnQUICDisconnect` | [TsgcQUICServerDisconnectEvent](../types/TsgcQUICServerDisconnectEvent.md) |
| `OnQUICException` | [TsgcQUICServerExceptionEvent](../types/TsgcQUICServerExceptionEvent.md) |
| `OnQUICStreamData` | [TsgcQUICServerStreamDataEvent](../types/TsgcQUICServerStreamDataEvent.md) |
| `OnShutdown` | `EventHandler` |
| `OnStartup` | `EventHandler` |

## Methods

| Method | Returns |
| --- | --- |
| `void ConcludeStream(TsgcQUICServerConnection aConnection, TsgcQUICServerStream aStream)` | `void` |
| `int ConnectionCount()` | `int` |
| `void Dispose()` | `void` |
| `TsgcQUICServerStream OpenStream(TsgcQUICServerConnection aConnection, bool aUnidirectional)` | [TsgcQUICServerStream](../types/TsgcQUICServerStream.md) |
| `void Start()` | `void` |
| `void Stop()` | `void` |
| `void WriteData(TsgcQUICServerConnection aConnection, byte[] aData)` | `void` |
| `void WriteStreamData(TsgcQUICServerStream aStream, byte[] aData)` | `void` |

