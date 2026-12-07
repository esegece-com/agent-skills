# TsgcQUICServer

unit: sgcQUIC
Edition: All-Access

Add `sgcQUIC` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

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

```pascal
openssl req -x509 -newkey rsa:2048 -keyout server.key -out server.crt -days 365 -nodes -subj "/CN=localhost"
```

**4.** Handle **OnQUICConnect** and **OnQUICData**, and call **Start** inside a `try..except`, because configuration errors surface there.

```pascal
oServer := TsgcQUICServer.Create(nil);
oServer.Port := 4433;
oServer.QUICOptions.SSLOptions.CertFile := 'server.crt';
oServer.QUICOptions.SSLOptions.KeyFile := 'server.key';
oServer.OnQUICConnect := OnQUICConnectEvent;
oServer.OnQUICData := OnQUICDataEvent;
oServer.Start;

procedure TfrmServer.OnQUICDataEvent(Sender: TObject;
  const aConnection: TsgcQUICServerConnection; const aData: TBytes);
begin
  // echo the received bytes back to the peer
  oServer.WriteData(aConnection, aData);
end;
```

```cpp
oServer = new TsgcQUICServer(NULL);
oServer->Port = 4433;
oServer->QUICOptions->SSLOptions->CertFile = "server.crt";
oServer->QUICOptions->SSLOptions->KeyFile = "server.key";
oServer->OnQUICConnect = OnQUICConnectEvent;
oServer->OnQUICData = OnQUICDataEvent;
oServer->Start();

void __fastcall TfrmServer::OnQUICDataEvent(TObject *Sender,
  const TsgcQUICServerConnection *aConnection, const TBytes aData)
{
  // echo the received bytes back to the peer
  oServer->WriteData(aConnection, aData);
}
```

**Threading.** Every event is raised on the server's background listener thread, and that single thread drives the event loop for all connections. So keep handlers short, and marshal to the main thread before touching the UI.

**Lifecycle.** Use Start and Stop, or the Active property, which they are implemented on top of and which reports the real listener state. OnStartup and OnShutdown are raised around those transitions, so you can act from a handler or after the call returns, whichever suits you.

## Properties

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `QUICOptions: TsgcQUICServerOptions` | [TsgcQUICServerOptions](../types/TsgcQUICServerOptions.md) | `__property TsgcQUICServerOptions * QUICOptions;` | Server configuration: the mandatory TLS certificate and private key, and the connection limit. |
| `Version: String (read-only)` | `String` | `__property UnicodeString Version /* read-only */;` | The sgcWebSockets library version this component was built from. |
| `QUICMode: TsgcQUICMode (read-only)` | [TsgcQUICMode](../types/TsgcQUICMode.md) | `__property TsgcQUICMode QUICMode /* read-only */;` | Read-only. The QUIC engine the server selected when it started. |
| `Connections: TObjectList<TsgcQUICServerConnection> (read-only)` | `TObjectList` | `__property TObjectList<TsgcQUICServerConnection> * Connections /* read-only */;` | The list of QUIC connections currently accepted by the server. |
| `AlwaysMultiStream: Boolean` | `Boolean` | `__property bool AlwaysMultiStream;` | Enables multi-stream mode, so the server accepts and reads every stream the peer opens, not just the first one. |
| `LogFile: TsgcUDPLogFile` | [TsgcUDPLogFile](../types/TsgcUDPLogFile.md) | `__property TsgcUDPLogFile * LogFile;` |  |
| `WatchDog: TsgcUDPWatchDogServer_Options` | [TsgcUDPWatchDogServer_Options](../types/TsgcUDPWatchDogServer_Options.md) | `__property TsgcUDPWatchDogServer_Options * WatchDog;` |  |
| `Host: String` | `String` | `__property UnicodeString Host;` | Bind address for the listener. It accepts an IPv4 address, an IPv6 address or a host name, and binds every interface when it is left empty. |
| `Port: Integer` | `Integer` | `__property int Port;` | UDP port the server binds to and listens on for incoming QUIC connections. |
| `Bindings: TIdSocketHandles` | [TIdSocketHandles](../types/TIdSocketHandles.md) | `__property TIdSocketHandles * Bindings;` |  |
| `DTLS: Boolean` | `Boolean` | `__property bool DTLS;` |  |
| `DTLSOptions: TsgcUDPDTLS_Options` | [TsgcUDPDTLS_Options](../types/TsgcUDPDTLS_Options.md) | `__property TsgcUDPDTLS_Options * DTLSOptions;` |  |
| `UseNagle: Boolean` | `Boolean` | `__property bool UseNagle;` |  |
| `IPVersion: TIdIPVersion` | [TIdIPVersion](../types/TIdIPVersion.md) | `__property TIdIPVersion IPVersion;` |  |
| `ConnectTimeout: Integer` | `Integer` | `__property int ConnectTimeout;` |  |
| `WriteTimeout: Integer` | `Integer` | `__property int WriteTimeout;` |  |
| `ReadTimeout: Integer` | `Integer` | `__property int ReadTimeout;` |  |
| `Active: Boolean` | `Boolean` | `__property bool Active;` | Reports and drives the QUIC listener. Setting it is equivalent to calling Start or Stop. |

## Events

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `OnQUICConnect: TsgcQUICServerConnectEvent` | [TsgcQUICServerConnectEvent](../types/TsgcQUICServerConnectEvent.md) | `__property TsgcQUICServerConnectEvent OnQUICConnect;` | Fires when a new QUIC connection has been accepted and its first stream is ready. |
| `OnQUICDisconnect: TsgcQUICServerDisconnectEvent` | [TsgcQUICServerDisconnectEvent](../types/TsgcQUICServerDisconnectEvent.md) | `__property TsgcQUICServerDisconnectEvent OnQUICDisconnect;` | Fires when a QUIC connection has been closed, reporting the error code and reason. |
| `OnQUICData: TsgcQUICServerDataEvent` | [TsgcQUICServerDataEvent](../types/TsgcQUICServerDataEvent.md) | `__property TsgcQUICServerDataEvent OnQUICData;` | Fires when application data is received from a peer over its default QUIC stream. |
| `OnQUICException: TsgcQUICServerExceptionEvent` | [TsgcQUICServerExceptionEvent](../types/TsgcQUICServerExceptionEvent.md) | `__property TsgcQUICServerExceptionEvent OnQUICException;` | Fires when an unhandled exception occurs while servicing a QUIC connection or the listener. |
| `OnStartup: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnStartup;` | Fires when the server has started listening for QUIC connections. |
| `OnShutdown: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnShutdown;` | Fires when the server has stopped listening and released its resources. |
| `OnQUICStreamData: TsgcQUICServerStreamDataEvent` | [TsgcQUICServerStreamDataEvent](../types/TsgcQUICServerStreamDataEvent.md) | `__property TsgcQUICServerStreamDataEvent OnQUICStreamData;` | Fires with bytes read from an additional QUIC stream, tagged with its stream id. Requires multi-stream mode. |
| `OnBeforeWatchDog: TsgcUDPOnBeforeWatchDogEvent` | [TsgcUDPOnBeforeWatchDogEvent](../types/TsgcUDPOnBeforeWatchDogEvent.md) | `__property TsgcUDPOnBeforeWatchDogEvent OnBeforeWatchDog;` |  |

## Methods

Delphi

```pascal
function ConnectionCount: Integer;
procedure Start;
procedure Stop;
procedure WriteData(const aConnection: TsgcQUICServerConnection; const aData: TBytes);
function OpenStream(const aConnection: TsgcQUICServerConnection; aUnidirectional: Boolean): TsgcQUICServerStream;
procedure WriteStreamData(const aStream: TsgcQUICServerStream; const aData: TBytes);
procedure ConcludeStream(const aConnection: TsgcQUICServerConnection; const aStream: TsgcQUICServerStream);
procedure ClearDTLS;
function AddBinding(const aIPAddress: string; aPort: Integer; const aName: string = ''): TIdSocketHandle;
function RemoveBinding(const aIPAddress: string; aPort: Integer): Boolean;
function GetBinding(const aIPAddress: string; aPort: Integer): TIdSocketHandle;
procedure ReStart;
procedure BeforeDestruction;
procedure EnterCS;
procedure LeaveCS;
```

C++Builder

```cpp
int __fastcall ConnectionCount();
void __fastcall Start();
void __fastcall Stop();
void __fastcall WriteData(TsgcQUICServerConnection * const aConnection, const System::DynamicArray<System::Byte> aData);
TsgcQUICServerStream * __fastcall OpenStream(TsgcQUICServerConnection * const aConnection, bool aUnidirectional);
void __fastcall WriteStreamData(TsgcQUICServerStream * const aStream, const System::DynamicArray<System::Byte> aData);
void __fastcall ConcludeStream(TsgcQUICServerConnection * const aConnection, TsgcQUICServerStream * const aStream);
void __fastcall ClearDTLS();
TIdSocketHandle * __fastcall AddBinding(const UnicodeString aIPAddress, int aPort, const UnicodeString aName = '');
bool __fastcall RemoveBinding(const UnicodeString aIPAddress, int aPort);
TIdSocketHandle * __fastcall GetBinding(const UnicodeString aIPAddress, int aPort);
void __fastcall ReStart();
void __fastcall BeforeDestruction();
void __fastcall EnterCS();
void __fastcall LeaveCS();
```

| Methods | Description |
| --- | --- |
| `ConnectionCount` | Returns the number of QUIC connections the server is currently tracking. |
| `Start` | Loads OpenSSL, creates the QUIC listener and begins accepting incoming connections. |
| `Stop` | Stops listening, closes every active connection and releases the QUIC listener. |
| `WriteData` | Sends application bytes to a connected peer over its default QUIC stream. |
| `OpenStream` | Opens a new server-initiated QUIC stream on an existing connection. |
| `WriteStreamData` | Writes application bytes to one specific QUIC stream. |

## Method details

### ConnectionCount

Returns the number of QUIC connections the server is currently tracking.

```pascal
function ConnectionCount: Integer;
```

```cpp
int __fastcall ConnectionCount();
```

**Returns:** The number of connections the server is currently tracking, or `0` when it is stopped or no peer is connected (`Integer`).

**Remarks**

Returns the number of entries in the server's Connections list, so it counts the sessions the listener thread is servicing. Unlike reading `Connections.Count`, it does not force the list to be created when the server has never accepted anything.

**A connection is counted from the moment it is accepted, which is before OnQUICConnect fires for it.** The connect notification is deliberately deferred until the peer opens its first stream, so during that window the connection is already counted but has not been announced. It is removed from the count when the session closes.

This is also the value the server compares against QUICOptions`.MaxConnections` when deciding whether to accept a new connection, so with a limit of `N` the count never exceeds `N`.

**Example**

```pascal
Log('Active QUIC connections: ' + IntToStr(oServer.ConnectionCount));
```

```cpp
Log("Active QUIC connections: " + IntToStr(oServer->ConnectionCount()));
```

### Start

Loads OpenSSL, creates the QUIC listener and begins accepting incoming connections.

```pascal
procedure Start;
```

```cpp
void __fastcall Start();
```

**Remarks**

Start performs the full server bring-up: it validates that QUICOptions`.SSLOptions.CertFile` and `KeyFile` are set, loads the OpenSSL library, creates the SSL context, registers the ALPN selection callback (QUIC mandates ALPN, the callback prefers `h3` and otherwise takes the peer's first offer), builds the QUIC listener bound to Port over UDP, and launches a background thread that drives the QUIC event loop: accepting connections, advancing handshakes and reading stream data. After it returns, OnQUICConnect fires for each accepted connection.

An exception is raised when the certificate or private key is missing or cannot be loaded, when the key does not match the certificate, when the UDP port cannot be bound, when Host cannot be resolved, or when the installed OpenSSL is older than 3.5 (the version that introduced the `SSL_new_listener` QUIC server API). Wrap the call in a `try..except`, the misconfiguration cases all surface here. Start runs on the caller's thread and raises directly, so these exceptions do not reach OnQUICException.

The listener binds the address in Host. A value holding a colon is an IPv6 literal, and any other value, an IPv4 literal or a host name, is resolved over both families. An empty `Host` binds the dual-stack IPv6 wildcard, which accepts IPv4 and IPv6 peers alike, and falls back to `0.0.0.0` only on a machine with no IPv6 stack. Start is implemented as `Active := True`, so the two are interchangeable, `Active` reports `True` after a successful start, and calling Start on an already started server does nothing. Once the listener is bound and the event loop is running, OnStartup is raised, before Start returns.

**Example**

```pascal
oServer.Port := 4433;
oServer.QUICOptions.SSLOptions.CertFile := 'cert.pem';
oServer.QUICOptions.SSLOptions.KeyFile := 'key.pem';
oServer.Start;
```

```cpp
oServer->Port = 4433;
oServer->QUICOptions->SSLOptions->CertFile = "cert.pem";
oServer->QUICOptions->SSLOptions->KeyFile = "key.pem";
oServer->Start();
```

### Stop

Stops listening, closes every active connection and releases the QUIC listener.

```pascal
procedure Stop;
```

```cpp
void __fastcall Stop();
```

**Remarks**

Stop reverses Start: it terminates the background listener thread first (so no thread touches the connections while they are released), marks every active connection as disconnected, clears the connection list (freeing each connection and its SSL object), and finally frees the QUIC listener and the SSL context. It is safe to call even if the server was never started, and it is invoked automatically when the component is destroyed.

Because the connections are cleared rather than closed one by one, OnQUICDisconnect is **not** raised for the connections dropped by Stop. Do any per-session cleanup before calling it, or from the component's destructor path, not from that event. Every TsgcQUICServerConnection instance is invalid once Stop returns.

Stop is implemented as `Active := False`, so the two are interchangeable and `Active` reports `False` once it returns. When the server was actually listening, OnShutdown is raised at the end of the teardown, before Stop returns. Stopping an already stopped server does nothing and stays silent, so the event is not raised twice.

**Example**

```pascal
oServer.Stop;
```

```cpp
oServer->Stop();
```

### WriteData

Sends application bytes to a connected peer over its default QUIC stream.

```pascal
procedure WriteData(const aConnection: TsgcQUICServerConnection; const aData: TBytes);
```

```cpp
void __fastcall WriteData(TsgcQUICServerConnection * const aConnection, const System::DynamicArray<System::Byte> aData);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aConnection` | `const TsgcQUICServerConnection` | Target connection, typically the Connection passed to an event handler such as OnQUICConnect or OnQUICData. |
| `aData` | `const TBytes` | Bytes to send to the peer over its default QUIC stream. |

**Remarks**

Writes the supplied bytes to the peer-initiated default stream that was accepted for the connection. Because that stream is opened by the peer, data cannot be written before the peer has opened it, which is why OnQUICConnect is deferred until the first stream is ready; calling `WriteData` from that event (or from OnQUICData) is always safe. The call is non-blocking: the bytes are queued and flushed through the QUIC event loop. To use additional or server-initiated streams, open them with OpenStream and write with WriteStreamData instead.

**Example**

```pascal
procedure OnQUICDataEvent(Sender: TObject; const aConnection: TsgcQUICServerConnection; const aData: TBytes);
begin
  // echo the received bytes back to the peer
  oServer.WriteData(aConnection, aData);
end;
```

```cpp
void __fastcall OnQUICDataEvent(TObject *Sender, const TsgcQUICServerConnection *aConnection, const TBytes aData)
{
  // echo the received bytes back to the peer
  oServer->WriteData(aConnection, aData);
}
```

### OpenStream

Opens a new server-initiated QUIC stream on an existing connection.

```pascal
function OpenStream(const aConnection: TsgcQUICServerConnection; aUnidirectional: Boolean): TsgcQUICServerStream;
```

```cpp
TsgcQUICServerStream * __fastcall OpenStream(TsgcQUICServerConnection * const aConnection, bool aUnidirectional);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aConnection` | `const TsgcQUICServerConnection` | The connection to open the stream on, typically the connection passed to an event handler. It must be connected, the call returns `nil` otherwise. |
| `aUnidirectional` | `Boolean` | `True` opens a one-way (server to client) stream, `False` opens a bidirectional stream that the peer can also write on. |

**Returns:** The wrapper for the new stream, which is also added to the connection's `Streams` list, or `nil` on failure (TsgcQUICServerStream).

**Remarks**

QUIC lets either endpoint open streams. `OpenStream` creates an additional stream on `aConnection`, separate from the default data stream that the peer opened and that WriteData targets. Pass the returned wrapper to WriteStreamData to send bytes on it.

The method returns `nil` rather than raising an exception when it cannot open the stream: when `aConnection` is `nil` or not connected, or when the loaded OpenSSL build does not export the QUIC stream API. Always test the result before using it.

The returned stream is owned by the connection and freed with it, so never free it yourself. Its `StreamId` is read back from OpenSSL and is `-1` when the id could not be determined. A server-opened **unidirectional** stream is write-only, the transport never reads it, so it raises no OnQUICStreamData. A server-opened **bidirectional** stream is read, so the peer's replies on it do arrive through that event.

Reading additional streams requires multi-stream mode, see AlwaysMultiStream. Opening and writing one does not, `OpenStream` works on a plain single-stream connection too, you simply will not receive anything back on it. Server-initiated streams are what higher level transports such as WebTransport build on.

This method is currently available in the Delphi/C++Builder implementation only. The .NET implementation exposes no `OpenStream`.

**Example**

```pascal
var
  oStream: TsgcQUICServerStream;
begin
  oStream := oServer.OpenStream(aConnection, False);
  if Assigned(oStream) then
  begin
    Log('opened stream id ' + IntToStr(oStream.StreamId));
    oServer.WriteStreamData(oStream, TEncoding.UTF8.GetBytes('hello'));
  end
  else
    Log('could not open the stream');
end;
```

```cpp
TsgcQUICServerStream *oStream = oServer->OpenStream(aConnection, false);
if (oStream)
{
  Log("opened stream id " + IntToStr(oStream->StreamId));
  oServer->WriteStreamData(oStream, TEncoding::UTF8->GetBytes("hello"));
}
else
  Log("could not open the stream");
```

### WriteStreamData

Writes application bytes to one specific QUIC stream.

```pascal
procedure WriteStreamData(const aStream: TsgcQUICServerStream; const aData: TBytes);
```

```cpp
void __fastcall WriteStreamData(TsgcQUICServerStream * const aStream, const System::DynamicArray<System::Byte> aData);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aStream` | `const TsgcQUICServerStream` | The target stream, either one returned by OpenStream or one found with `aConnection.FindStreamById`. The call does nothing when it is `nil` or has no OpenSSL handle. |
| `aData` | `const TBytes` | The bytes to send. An empty array is a no-op. |

**Remarks**

Sends `aData` on the individual stream identified by `aStream`. Unlike WriteData, which always targets the connection's default data stream, this method addresses one specific stream, which is what multi-stream transports such as WebTransport need.

The write is non-blocking. If the stream cannot accept the bytes yet, the server drives the QUIC event loop and retries, up to 100 attempts with a 1 ms pause between them, then flushes the queued bytes to the network. If the stream is still not writable after those attempts the method gives up silently, so the data is not sent and no exception is raised. This bound exists so a stalled peer cannot hang the pump thread forever.

Writing to a peer-opened unidirectional stream is not valid QUIC, the peer owns the write side. Only write to a stream whose `Unidirectional` is `False`, or to a unidirectional stream that **you** opened with `OpenStream`.

This method is currently available in the Delphi/C++Builder implementation only. The .NET implementation exposes no `WriteStreamData`.

**Example**

```pascal
// push on a server-opened one-way stream
oStream := oServer.OpenStream(aConnection, True);
if Assigned(oStream) then
  oServer.WriteStreamData(oStream, TEncoding.UTF8.GetBytes('event: ping'));

// or answer on the stream the peer used, from OnQUICStreamData
procedure TfrmServer.OnQUICStreamDataEvent(Sender: TObject;
  const aConnection: TsgcQUICServerConnection; aStreamId: Int64;
  aUnidirectional: Boolean; const aData: TBytes);
var
  oStream: TsgcQUICServerStream;
begin
  if aUnidirectional then
    Exit; // the peer owns the write side of its uni stream
  oStream := aConnection.FindStreamById(aStreamId);
  if Assigned(oStream) then
    oServer.WriteStreamData(oStream, aData);
end;
```

```cpp
// push on a server-opened one-way stream
TsgcQUICServerStream *oStream = oServer->OpenStream(aConnection, true);
if (oStream)
  oServer->WriteStreamData(oStream, TEncoding::UTF8->GetBytes("event: ping"));

// or answer on the stream the peer used, from OnQUICStreamData
void __fastcall TfrmServer::OnQUICStreamDataEvent(TObject *Sender,
  const TsgcQUICServerConnection *aConnection, __int64 aStreamId,
  bool aUnidirectional, const TBytes aData)
{
  if (aUnidirectional)
    return;
  TsgcQUICServerStream *oFound = aConnection->FindStreamById(aStreamId);
  if (oFound)
    oServer->WriteStreamData(oFound, aData);
}
```

