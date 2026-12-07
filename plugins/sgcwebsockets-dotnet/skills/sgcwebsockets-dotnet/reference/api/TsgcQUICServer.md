# TsgcQUICServer

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets
delphi unit: sgcQUIC

Add `using esegece.sgcWebSockets;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Overview

TsgcQUICServer is a low-level QUIC server: it listens for QUIC connections over UDP and exchanges raw application bytes over QUIC streams.

TsgcQUICServer implements the server side of QUIC (RFC 9000, with TLS 1.3 per RFC 9001 and loss recovery per RFC 9002). QUIC is a connection-oriented, multiplexed, always-encrypted transport that runs over UDP. This component exposes it as a **byte transport**: it hands you the bytes a peer sends and lets you write bytes back. It does not implement any application protocol on top. For HTTP/3, use TsgcHTTP3Server, which descends from this component.

What the component gives you:

- **A UDP listener.** QUIC has no TCP socket. Start creates a UDP socket, binds it, and runs a background thread that drives the QUIC event loop: accepting connections, advancing handshakes and reading streams. Remember to open the **UDP** port in the firewall, UDP and TCP are filtered independently.
- **Mandatory TLS 1.3.** QUIC has no plaintext mode, so a certificate and a private key are always required. Configure them through QUICOptions.SSLOptions. Without them, `Start` raises.
- **ALPN.** QUIC mandates ALPN, so the server negotiates an application protocol during the handshake. The built-in selection callback prefers `h3` and otherwise accepts the peer's first offer, and it is not configurable. A peer that offers nothing is rejected.
- **Streams and multiplexing.** One connection carries many independent, ordered streams, so a slow stream does not block the others (no head-of-line blocking). By default the server keeps things simple and uses the first stream the peer opens as the connection's single default data stream. Set AlwaysMultiStream to work with all of them.
- **A per-connection model.** Every accepted peer is a TsgcQUICServerConnection, which is passed to every event and is the handle you write back on.

**The QUIC server runs on the OpenSSL 3.5+ built-in QUIC engine by default.** It calls `OSSL_QUIC_server_method` and `SSL_new_listener` when the loaded OpenSSL library exports them. Otherwise it falls back to the sgc QUIC engine, and with `QUICOptions.SSLOptions.IOHandler = iohNativeTLS` it always uses the sgc engine with the TLS 1.3 handshake on the native TLS engine. The read-only QUICMode property reports the engine selected at start. See QUIC for the engine comparison.

Follow these steps to configure the component:

**1.** Create a new instance of **TsgcQUICServer**.

**2.** Set the listening **Port**. It defaults to `80`, inherited from the UDP base class, so always set it (`4433` and `443` are the usual QUIC choices).

**3.** Set the certificate and private key on **QUICOptions.SSLOptions**. Both are PEM files and both are mandatory. For a test certificate:

**4.** Handle **OnQUICConnect** and **OnQUICData**, and call **Start** inside a `try..except`, because configuration errors surface there.

```csharp
TsgcQUICServer oServer = new TsgcQUICServer();
oServer.Port = 4433;
oServer.QUICOptions.SSLOptions.CertFile = "server.crt";
oServer.QUICOptions.SSLOptions.KeyFile = "server.key";
oServer.OnQUICConnect += OnQUICConnectEvent;
oServer.OnQUICData += OnQUICDataEvent;
oServer.Start();

void OnQUICDataEvent(object Sender, TsgcQUICServerConnection aConnection, byte[] aData)
{
  // echo the received bytes back to the peer
  oServer.WriteData(aConnection, aData);
}
```

**Threading.** Every event is raised on the server's background listener thread, and that single thread drives the event loop for all connections. So keep handlers short, and marshal to the main thread before touching the UI.

**Lifecycle.** Use Start and Stop, or the Active property, which they are implemented on top of and which reports the real listener state. OnStartup and OnShutdown are raised around those transitions, so you can act from a handler or after the call returns, whichever suits you.

## Properties

| Property | Type | Description |
| --- | --- | --- |
| `bool Active { get; set; }` | `bool` | Reports and drives the QUIC listener. Setting it is equivalent to calling Start or Stop. |
| `bool AlwaysMultiStream { get; set; }` | `bool` | Enables multi-stream mode, so the server accepts and reads every stream the peer opens, not just the first one. |
| `IReadOnlyList<TsgcQUICServerConnection> Connections { get; }` | `IReadOnlyList<TsgcQUICServerConnection>` | The list of QUIC connections currently accepted by the server. |
| `string Host { get; set; }` | `string` | Bind address for the listener. It accepts an IPv4 address, an IPv6 address or a host name, and binds every interface when it is left empty. |
| `TwsNotifyEvent NotifyEvents { get; set; }` | [TwsNotifyEvent](../types/TwsNotifyEvent.md) | |
| `int Port { get; set; }` | `int` | UDP port the server binds to and listens on for incoming QUIC connections. |
| `TsgcQUICServerOptions QUICOptions { get; set; }` | [TsgcQUICServerOptions](../types/TsgcQUICServerOptions.md) | Server configuration: the mandatory TLS certificate and private key, and the connection limit. |
| `string Version { get; }` | `string` | The sgcWebSockets library version this component was built from. |

## Events

| Event | Handler | Description |
| --- | --- | --- |
| `OnQUICConnect` | [TsgcQUICServerConnectEvent](../types/TsgcQUICServerConnectEvent.md) | Fires when a new QUIC connection has been accepted and its first stream is ready. |
| `OnQUICData` | [TsgcQUICServerDataEvent](../types/TsgcQUICServerDataEvent.md) | Fires when application data is received from a peer over its default QUIC stream. |
| `OnQUICDisconnect` | [TsgcQUICServerDisconnectEvent](../types/TsgcQUICServerDisconnectEvent.md) | Fires when a QUIC connection has been closed, reporting the error code and reason. |
| `OnQUICException` | [TsgcQUICServerExceptionEvent](../types/TsgcQUICServerExceptionEvent.md) | Fires when an unhandled exception occurs while servicing a QUIC connection or the listener. |
| `OnQUICStreamData` | [TsgcQUICServerStreamDataEvent](../types/TsgcQUICServerStreamDataEvent.md) | Fires with bytes read from an additional QUIC stream, tagged with its stream id. Requires multi-stream mode. |
| `OnShutdown` | `EventHandler` | Fires when the server has stopped listening and released its resources. |
| `OnStartup` | `EventHandler` | Fires when the server has started listening for QUIC connections. |

## Methods

| Method | Returns | Description |
| --- | --- | --- |
| `void ConcludeStream(TsgcQUICServerConnection aConnection, TsgcQUICServerStream aStream)` | `void` | |
| `int ConnectionCount()` | `int` | Returns the number of QUIC connections the server is currently tracking. |
| `void Dispose()` | `void` | |
| `TsgcQUICServerStream OpenStream(TsgcQUICServerConnection aConnection, bool aUnidirectional)` | [TsgcQUICServerStream](../types/TsgcQUICServerStream.md) | Opens a new server-initiated QUIC stream on an existing connection. |
| `void Start()` | `void` | Loads OpenSSL, creates the QUIC listener and begins accepting incoming connections. |
| `void Stop()` | `void` | Stops listening, closes every active connection and releases the QUIC listener. |
| `void WriteData(TsgcQUICServerConnection aConnection, byte[] aData)` | `void` | Sends application bytes to a connected peer over its default QUIC stream. |
| `void WriteStreamData(TsgcQUICServerStream aStream, byte[] aData)` | `void` | Writes application bytes to one specific QUIC stream. |

## Method details

### ConnectionCount

Returns the number of QUIC connections the server is currently tracking.

```csharp
int ConnectionCount();
```

**Returns:** The number of connections the server is currently tracking, or `0` when it is stopped or no peer is connected (`Integer`). (`int`)

**Remarks**

Returns the number of entries in the server's Connections list, so it counts the sessions the listener thread is servicing. Unlike reading `Connections.Count`, it does not force the list to be created when the server has never accepted anything.

**A connection is counted from the moment it is accepted, which is before OnQUICConnect fires for it.** The connect notification is deliberately deferred until the peer opens its first stream, so during that window the connection is already counted but has not been announced. It is removed from the count when the session closes.

This is also the value the server compares against QUICOptions`.MaxConnections` when deciding whether to accept a new connection, so with a limit of `N` the count never exceeds `N`.

**Example**

```csharp
Log("Active QUIC connections: " + oServer.ConnectionCount());
```

### OpenStream

Opens a new server-initiated QUIC stream on an existing connection.

```csharp
TsgcQUICServerStream OpenStream(TsgcQUICServerConnection aConnection, bool aUnidirectional);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aConnection` | `TsgcQUICServerConnection` | The connection to open the stream on, typically the connection passed to an event handler. It must be connected, the call returns `nil` otherwise. |
| `aUnidirectional` | `bool` | `True` opens a one-way (server to client) stream, `False` opens a bidirectional stream that the peer can also write on. |

**Returns:** The wrapper for the new stream, which is also added to the connection's `Streams` list, or `nil` on failure (TsgcQUICServerStream). (`TsgcQUICServerStream`)

**Remarks**

QUIC lets either endpoint open streams. `OpenStream` creates an additional stream on `aConnection`, separate from the default data stream that the peer opened and that WriteData targets. Pass the returned wrapper to WriteStreamData to send bytes on it.

The method returns `nil` rather than raising an exception when it cannot open the stream: when `aConnection` is `nil` or not connected, or when the loaded OpenSSL build does not export the QUIC stream API. Always test the result before using it.

The returned stream is owned by the connection and freed with it, so never free it yourself. Its `StreamId` is read back from OpenSSL and is `-1` when the id could not be determined. A server-opened **unidirectional** stream is write-only, the transport never reads it, so it raises no OnQUICStreamData. A server-opened **bidirectional** stream is read, so the peer's replies on it do arrive through that event.

Reading additional streams requires multi-stream mode, see AlwaysMultiStream. Opening and writing one does not, `OpenStream` works on a plain single-stream connection too, you simply will not receive anything back on it. Server-initiated streams are what higher level transports such as WebTransport build on.

This method is currently available in the Delphi/C++Builder implementation only. The .NET implementation exposes no `OpenStream`.

### Start

Loads OpenSSL, creates the QUIC listener and begins accepting incoming connections.

```csharp
void Start();
```

**Remarks**

Start performs the full server bring-up: it validates that QUICOptions`.SSLOptions.CertFile` and `KeyFile` are set, loads the OpenSSL library, creates the SSL context, registers the ALPN selection callback (QUIC mandates ALPN, the callback prefers `h3` and otherwise takes the peer's first offer), builds the QUIC listener bound to Port over UDP, and launches a background thread that drives the QUIC event loop: accepting connections, advancing handshakes and reading stream data. After it returns, OnQUICConnect fires for each accepted connection.

An exception is raised when the certificate or private key is missing or cannot be loaded, when the key does not match the certificate, when the UDP port cannot be bound, when Host cannot be resolved, or when the installed OpenSSL is older than 3.5 (the version that introduced the `SSL_new_listener` QUIC server API). Wrap the call in a `try..except`, the misconfiguration cases all surface here. Start runs on the caller's thread and raises directly, so these exceptions do not reach OnQUICException.

The listener binds the address in Host. A value holding a colon is an IPv6 literal, and any other value, an IPv4 literal or a host name, is resolved over both families. An empty `Host` binds the dual-stack IPv6 wildcard, which accepts IPv4 and IPv6 peers alike, and falls back to `0.0.0.0` only on a machine with no IPv6 stack. Start is implemented as `Active := True`, so the two are interchangeable, `Active` reports `True` after a successful start, and calling Start on an already started server does nothing. Once the listener is bound and the event loop is running, OnStartup is raised, before Start returns.

**Example**

```csharp
oServer.Port = 4433;
oServer.QUICOptions.SSLOptions.CertFile = "cert.pem";
oServer.QUICOptions.SSLOptions.KeyFile = "key.pem";
oServer.Start();
```

### Stop

Stops listening, closes every active connection and releases the QUIC listener.

```csharp
void Stop();
```

**Remarks**

Stop reverses Start: it terminates the background listener thread first (so no thread touches the connections while they are released), marks every active connection as disconnected, clears the connection list (freeing each connection and its SSL object), and finally frees the QUIC listener and the SSL context. It is safe to call even if the server was never started, and it is invoked automatically when the component is destroyed.

Because the connections are cleared rather than closed one by one, OnQUICDisconnect is **not** raised for the connections dropped by Stop. Do any per-session cleanup before calling it, or from the component's destructor path, not from that event. Every TsgcQUICServerConnection instance is invalid once Stop returns.

Stop is implemented as `Active := False`, so the two are interchangeable and `Active` reports `False` once it returns. When the server was actually listening, OnShutdown is raised at the end of the teardown, before Stop returns. Stopping an already stopped server does nothing and stays silent, so the event is not raised twice.

**Example**

```csharp
oServer.Stop();
```

### WriteData

Sends application bytes to a connected peer over its default QUIC stream.

```csharp
void WriteData(TsgcQUICServerConnection aConnection, byte[] aData);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aConnection` | `TsgcQUICServerConnection` | Target connection, typically the Connection passed to an event handler such as OnQUICConnect or OnQUICData. |
| `aData` | `byte[]` | Bytes to send to the peer over its default QUIC stream. |

**Remarks**

Writes the supplied bytes to the peer-initiated default stream that was accepted for the connection. Because that stream is opened by the peer, data cannot be written before the peer has opened it, which is why OnQUICConnect is deferred until the first stream is ready; calling `WriteData` from that event (or from OnQUICData) is always safe. The call is non-blocking: the bytes are queued and flushed through the QUIC event loop. To use additional or server-initiated streams, open them with OpenStream and write with WriteStreamData instead.

**Example**

```csharp
void OnQUICDataEvent(object Sender, TsgcQUICServerConnection aConnection, byte[] aData)
{
  // echo the received bytes back to the peer
  oServer.WriteData(aConnection, aData);
}
```

### WriteStreamData

Writes application bytes to one specific QUIC stream.

```csharp
void WriteStreamData(TsgcQUICServerStream aStream, byte[] aData);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aStream` | `TsgcQUICServerStream` | The target stream, either one returned by OpenStream or one found with `aConnection.FindStreamById`. The call does nothing when it is `nil` or has no OpenSSL handle. |
| `aData` | `byte[]` | The bytes to send. An empty array is a no-op. |

**Remarks**

Sends `aData` on the individual stream identified by `aStream`. Unlike WriteData, which always targets the connection's default data stream, this method addresses one specific stream, which is what multi-stream transports such as WebTransport need.

The write is non-blocking. If the stream cannot accept the bytes yet, the server drives the QUIC event loop and retries, up to 100 attempts with a 1 ms pause between them, then flushes the queued bytes to the network. If the stream is still not writable after those attempts the method gives up silently, so the data is not sent and no exception is raised. This bound exists so a stalled peer cannot hang the pump thread forever.

Writing to a peer-opened unidirectional stream is not valid QUIC, the peer owns the write side. Only write to a stream whose `Unidirectional` is `False`, or to a unidirectional stream that **you** opened with `OpenStream`.

This method is currently available in the Delphi/C++Builder implementation only. The .NET implementation exposes no `WriteStreamData`.

