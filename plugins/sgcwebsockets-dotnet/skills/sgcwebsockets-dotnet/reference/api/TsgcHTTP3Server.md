# TsgcHTTP3Server

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets
delphi unit: sgcQUIC

Add `using esegece.sgcWebSockets;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Properties

| Property | Type |
| --- | --- |
| `bool Active { get; set; }` | `bool` |
| `TsgcHTTP3ServerSettings H3Settings { get; set; }` | [TsgcHTTP3ServerSettings](../types/TsgcHTTP3ServerSettings.md) |
| `string Host { get; set; }` | `string` |
| `TwsNotifyEvent NotifyEvents { get; set; }` | [TwsNotifyEvent](../types/TwsNotifyEvent.md) |
| `int Port { get; set; }` | `int` |
| `TsgcQUICServerOptions QUICOptions { get; }` | [TsgcQUICServerOptions](../types/TsgcQUICServerOptions.md) |
| `TsgcHTTP3Settings Settings { get; }` | [TsgcHTTP3Settings](../types/TsgcHTTP3Settings.md) |
| `TsgcHTTP3SSLOptions TLSOptions { get; set; }` | [TsgcHTTP3SSLOptions](../types/TsgcHTTP3SSLOptions.md) |
| `string Version { get; }` | `string` |

## Events

| Event | Handler |
| --- | --- |
| `OnH3Connect` | [TsgcQUICServerConnectEvent](../types/TsgcQUICServerConnectEvent.md) |
| `OnH3Disconnect` | [TsgcQUICServerDisconnectEvent](../types/TsgcQUICServerDisconnectEvent.md) |
| `OnH3Exception` | [TsgcQUICServerExceptionEvent](../types/TsgcQUICServerExceptionEvent.md) |
| `OnH3Request` | [TsgcHTTP3RequestEvent](../types/TsgcHTTP3RequestEvent.md) |
| `OnH3TunnelData` | [TsgcHTTP3ServerTunnelDataEvent](../types/TsgcHTTP3ServerTunnelDataEvent.md) |
| `OnShutdown` | `EventHandler` |
| `OnStartup` | `EventHandler` |
| `OnWebTransportSession` | [TsgcHTTP3WebTransportSessionEvent](../types/TsgcHTTP3WebTransportSessionEvent.md) |

## Methods

| Method | Returns |
| --- | --- |
| `int ConnectionCount()` | `int` |
| `void Dispose()` | `void` |
| `bool PushPromise(TsgcQUICServerConnection aConnection, string aPromisedPath, TsgcHTTP3Response aPushResponse)` | `bool` |
| `int QPACKBlockedResumed()` | `int` |
| `int QPACKDynamicInserts()` | `int` |
| `void SendDatagram(TsgcQUICServerConnection aQUICConn, byte[] aData)` | `void` |
| `void SendGoAway(TsgcQUICServerConnection aQUICConn, long aLastStreamId)` | `void` |
| `void SendResponse(TsgcQUICServerConnection aQUICConn, long aStreamId, TsgcHTTP3Response aResponse)` | `void` |
| `void Start()` | `void` |
| `void Stop()` | `void` |
| `void TunnelSend(TsgcQUICServerConnection aConnection, long aStreamId, byte[] aData)` | `void` |

