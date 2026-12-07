# TsgcQUICClient

unit: sgcQUIC
Edition: All-Access

Add `sgcQUIC` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Overview

TsgcQUICClient is a low-level QUIC transport client (RFC 9000) that opens a QUIC connection to a server over UDP and exchanges raw bytes over QUIC streams.

**QUIC** is the transport protocol standardised in **RFC 9000**, with its TLS integration in **RFC 9001** and its loss detection and congestion control in **RFC 9002**. It is the transport HTTP/3 runs on. Compared with TCP plus TLS it changes four things that matter to an application:

- **It runs over UDP.** QUIC lives in user space on top of UDP datagrams, so it does not depend on the operating system TCP stack and can be deployed without kernel changes. The trade-off is that a network which blocks or rate-limits UDP will block QUIC.
- **TLS 1.3 is built in, not layered on.** There is no such thing as an unencrypted QUIC connection: the handshake is part of the transport, and even most of the packet header is protected. This also collapses the round trips, a fresh connection is established in 1-RTT instead of the TCP handshake followed by a separate TLS handshake.
- **Streams are multiplexed inside one connection.** A connection carries many independent streams, each ordered and flow-controlled on its own. A packet lost on one stream does not stall the others, which removes the head-of-line blocking that HTTP/2 suffers from when multiplexing over a single TCP connection. Streams can be bidirectional or unidirectional, and either side can open them.
- **Connections are identified by a connection id, not by the 4-tuple.** This is what lets QUIC survive a change of IP address or port in the protocol design.

TsgcQUICClient exposes this transport directly, as raw bytes on streams. It does **not** speak HTTP/3 or any other application protocol: use TsgcHTTP3Client when you want HTTP semantics over QUIC. Reach for TsgcQUICClient when you are carrying your own protocol over QUIC, or testing a QUIC endpoint.

**Scope worth knowing before you start.** The component is a thin client over the QUIC transport, and two of its limits surprise people:

- There is **no read path until you call EnableMultiStream**. A plain client can connect and send, but nothing it receives is reported. OnQUICStreamData is the only data-received event, and it stays inert until multi-stream mode is switched on. There is no OnQUICData on the client, unlike TsgcQUICServer.
- **ALPN is fixed to `h3`** and cannot be configured. 0-RTT resumption and connection migration are implemented in the underlying transport class but are not surfaced as properties on this component.

### The two QUIC engines

The library can drive QUIC through either of two engines. **The engine follows SSLQUICOptions.IOHandler**:

1. With `iohOpenSSL` (the default), if the OpenSSL build exports `OSSL_QUIC_client_method`, the **builtin engine** (`qmBuiltin`) is used. Here OpenSSL 3.5 or later owns the whole QUIC connection and the library drives it through the OpenSSL stream API.
2. Otherwise, if the build exports the OpenSSL 3.5 QUIC TLS API (`SSL_set_quic_tls_cbs`), the **sgc engine** (`qmCustom`) is used as the fallback. This is the pure Pascal QUIC stack in the `sgcQUIC_*` units: it builds and parses the packets itself and uses OpenSSL only to drive the TLS 1.3 handshake. If neither API is available, for example with a quictls build, initialising the connection raises an exception.
3. With `iohNativeTLS` the sgc engine is always used and the TLS 1.3 handshake runs on the native TLS engine, with session tickets, resumption and 0-RTT. The packet protection is native too, so OpenSSL is not loaded at all.

With the OpenSSL 3.5 binaries bundled with the demos `qmBuiltin` is selected. `IsOpenSSL_QUIC_Available` and `IsOpenSSL_QUIC_TLS_Available`, declared in `sgcIdSSLOpenSSLHeaders`, report which of the two OpenSSL APIs the loaded library exports. The engines compare as follows:

| Feature | qmBuiltin (OpenSSL 3.5+) | qmCustom (sgc engine) |
| --- | --- | --- |
| Connect, disconnect, send on the default stream | Yes | Yes |
| EnableMultiStream | Yes | Yes |
| OpenStream / WriteStreamData | Yes | Yes |
| OnQUICStreamData (the read path) | Yes, after EnableMultiStream | Yes, after EnableMultiStream |
| QUICOptions.Settings tuning | Mostly negotiated by OpenSSL, values not consulted | Yes, drives the Pascal stack |

See QUIC for the full engine comparison.

### Quick start

**1.** Create a **TsgcQUICClient** and set **Host** and **Port** of the QUIC server. QUIC runs over UDP, so Port is a UDP port, commonly 443.

**2.** Configure TLS through **SSLQUICOptions**. Verification is **off** by default, so turn `VerifyCertificate` on and point `RootCertFile` at your CA for anything but a throwaway test. With verification on the certificate must now also match the host you are connecting to, so a self-signed certificate, or one issued for a different name, is rejected where it used to be accepted.

**3.** Handle **OnQUICConnect**, **OnQUICDisconnect** and **OnQUICException**. Handling OnQUICException is not optional: connect failures do not raise, they are reported there, and Connect merely returns False.

**4.** Open the connection with **Connect** (blocking, returns a result) or **Start** / `Active := True` (non-blocking).

**5.** If you need to **receive** anything, call **EnableMultiStream** once connected and handle **OnQUICStreamData**. To send, use **WriteData** for the default stream, or **OpenStream** plus **WriteStreamData** for a specific one.

```pascal
oClient := TsgcQUICClient.Create(nil);
oClient.Host := 'www.example.com';
oClient.Port := 443;

oClient.SSLQUICOptions.VerifyCertificate := True;
oClient.SSLQUICOptions.RootCertFile := 'ca.pem';
oClient.SSLQUICOptions.ConnectTimeout := 10000;

oClient.OnQUICConnect := OnQUICConnectEvent;
oClient.OnQUICStreamData := OnQUICStreamDataEvent;
oClient.OnQUICException := OnQUICExceptionEvent;

if oClient.Connect then
  oClient.WriteData('Hello QUIC');
```

```cpp
oClient = new TsgcQUICClient(NULL);
oClient->Host = "www.example.com";
oClient->Port = 443;

oClient->SSLQUICOptions->VerifyCertificate = true;
oClient->SSLQUICOptions->RootCertFile = "ca.pem";
oClient->SSLQUICOptions->ConnectTimeout = 10000;

oClient->OnQUICConnect = OnQUICConnectEvent;
oClient->OnQUICStreamData = OnQUICStreamDataEvent;
oClient->OnQUICException = OnQUICExceptionEvent;

if (oClient->Connect())
  oClient->WriteData("Hello QUIC");
```

## Properties

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `Active: Boolean` | `Boolean` | `__property bool Active;` | Opens or closes the QUIC connection to the remote server. |
| `Host: String` | `String` | `__property UnicodeString Host;` | IP address or DNS name of the QUIC server the client will connect to. |
| `Port: Integer` | `Integer` | `__property int Port;` | UDP port used to connect to the QUIC server. |
| `QUICOptions: TsgcQUICClient_Options` | [TsgcQUICClient_Options](../types/TsgcQUICClient_Options.md) | `__property TsgcQUICClient_Options * QUICOptions;` | Transport tuning for the QUIC connection, exposed through a single Settings sub-object. |
| `SSLQUIC: Boolean` | `Boolean` | `__property bool SSLQUIC;` | Enables the TLS 1.3 secure layer that QUIC requires. |
| `SSLQUICOptions: TsgcSSLQUICClient_Options` | [TsgcSSLQUICClient_Options](../types/TsgcSSLQUICClient_Options.md) | `__property TsgcSSLQUICClient_Options * SSLQUICOptions;` | TLS 1.3 settings for the QUIC connection: certificates, peer verification, handshake timeout and the OpenSSL backend. |
| `Version: String (read-only)` | `String` | `__property UnicodeString Version /* read-only */;` | Read-only version of the sgcWebSockets library the component was built with. |
| `Proxy: TsgcUDPProxy_Options` | [TsgcUDPProxy_Options](../types/TsgcUDPProxy_Options.md) | `__property TsgcUDPProxy_Options * Proxy;` | Routes the underlying UDP socket through a SOCKS proxy server. |
| `LogFile: TsgcUDPLogFile` | [TsgcUDPLogFile](../types/TsgcUDPLogFile.md) | `__property TsgcUDPLogFile * LogFile;` | Writes the raw UDP datagrams exchanged with the QUIC server to a text file for debugging. |
| `IPVersion: TIdIPVersion` | [TIdIPVersion](../types/TIdIPVersion.md) | `__property TIdIPVersion IPVersion;` | Address family of the inherited Indy UDP socket. The QUIC connection picks its own family from Host, so this property does not change it. |
| `DTLS: Boolean` | `Boolean` | `__property bool DTLS;` |  |
| `DTLSOptions: TsgcUDPDTLSClient_Options` | [TsgcUDPDTLSClient_Options](../types/TsgcUDPDTLSClient_Options.md) | `__property TsgcUDPDTLSClient_Options * DTLSOptions;` |  |
| `UseNagle: Boolean` | `Boolean` | `__property bool UseNagle;` |  |
| `UDPMode: TsgcUDPMode` | [TsgcUDPMode](../types/TsgcUDPMode.md) | `__property TsgcUDPMode UDPMode;` |  |

## Events

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `OnQUICConnect: TsgcQUICConnectEvent` | [TsgcQUICConnectEvent](../types/TsgcQUICConnectEvent.md) | `__property TsgcQUICConnectEvent OnQUICConnect;` | Fires once the QUIC connection has been established and the client is ready to send data. |
| `OnQUICDisconnect: TsgcQUICDisconnectEvent` | [TsgcQUICDisconnectEvent](../types/TsgcQUICDisconnectEvent.md) | `__property TsgcQUICDisconnectEvent OnQUICDisconnect;` | Fires when the QUIC connection has been closed, reporting the close code and reason. |
| `OnQUICException: TsgcQUICExceptionEvent` | [TsgcQUICExceptionEvent](../types/TsgcQUICExceptionEvent.md) | `__property TsgcQUICExceptionEvent OnQUICException;` | Fires when an exception is raised on the QUIC connection so the application can handle it instead of losing it. |
| `OnQUICStreamData: TsgcQUICClientStreamDataEvent` | [TsgcQUICClientStreamDataEvent](../types/TsgcQUICClientStreamDataEvent.md) | `__property TsgcQUICClientStreamDataEvent OnQUICStreamData;` | Fires with the bytes read from an additional QUIC stream once multi-stream mode has been enabled. |

## Methods

Delphi

```pascal
function Connect(const aTimeout: Integer = 10000): Boolean;
function Disconnect(const aTimeout: Integer = 10000): Boolean;
function Connected: Boolean;
procedure Start;
procedure Stop;
procedure ClearSSLQUIC;
procedure WriteData(const aValue: String);
procedure WriteData(const aValue: TBytes);
procedure EnableMultiStream;
function OpenStream(aUnidirectional: Boolean = False): TsgcQUICClientStream;
procedure WriteStreamData(const aStream: TsgcQUICClientStream; const aData: TBytes);
procedure AddCommand(const aCommand: TsgcUDPCommands);
procedure AddBytes(const ABytes: TIdBytes);
procedure ClearDTLS;
procedure WriteData(const aIPAddress: string; aPort: Word; const aValue: string);
procedure WriteData(const aIPAddress: string; aPort: Word; const aValue: TBytes);
procedure BeforeDestruction;
procedure EnterCS;
procedure LeaveCS;
```

C++Builder

```cpp
bool __fastcall Connect(const int aTimeout = 10000);
bool __fastcall Disconnect(const int aTimeout = 10000);
bool __fastcall Connected();
void __fastcall Start();
void __fastcall Stop();
void __fastcall ClearSSLQUIC();
void __fastcall WriteData(const UnicodeString aValue);
void __fastcall WriteData(const System::DynamicArray<System::Byte> aValue);
void __fastcall EnableMultiStream();
TsgcQUICClientStream * __fastcall OpenStream(bool aUnidirectional = False);
void __fastcall WriteStreamData(TsgcQUICClientStream * const aStream, const System::DynamicArray<System::Byte> aData);
void __fastcall AddCommand(const TsgcUDPCommands aCommand);
void __fastcall AddBytes(const TIdBytes ABytes);
void __fastcall ClearDTLS();
void __fastcall WriteData(const UnicodeString aIPAddress, unsigned short aPort, const UnicodeString aValue);
void __fastcall WriteData(const UnicodeString aIPAddress, unsigned short aPort, const System::DynamicArray<System::Byte> aValue);
void __fastcall BeforeDestruction();
void __fastcall EnterCS();
void __fastcall LeaveCS();
```

| Methods | Description |
| --- | --- |
| `Connect` | Opens the QUIC connection to the server and blocks until it is established or the timeout expires. |
| `Disconnect` | Closes the QUIC connection to the server. |
| `Connected` | Returns whether the QUIC connection is currently established. |
| `Start` | Starts the background client thread and begins connecting without blocking. |
| `Stop` | Stops the background client thread and closes the connection. |
| `ClearSSLQUIC` | Releases the TLS 1.3 session and the cached secure-connection state of the QUIC connection. |
| `WriteData` | Sends data to the server over the default QUIC stream. |
| `EnableMultiStream` | Switches the live connection into multi-stream mode so peer-opened streams are harvested and OnQUICStreamData fires. |
| `OpenStream` | Opens a new client-initiated QUIC stream on the active connection and returns its wrapper. |
| `WriteStreamData` | Writes application bytes to a specific QUIC stream opened with OpenStream. |

## Method details

### Connect

Opens the QUIC connection to the server and blocks until it is established or the timeout expires.

```pascal
function Connect(const aTimeout: Integer = 10000): Boolean;
```

```cpp
bool __fastcall Connect(const int aTimeout = 10000);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aTimeout` | `Integer` | Maximum time in milliseconds to wait for the connection to be established. Defaults to 10000 (10 seconds). Pass `0` to start the connection and return immediately without waiting, in which case the result is always False. |

**Returns:** True if the QUIC connection was established before the timeout expired, otherwise False. (`Boolean`)

**Remarks**

Connect sets Active to True, which opens the QUIC connection to Host and Port and performs the TLS 1.3 handshake, then polls until the connection is ready or `aTimeout` elapses. When it succeeds the OnQUICConnect event fires. Use Start instead when a non-blocking open is preferred.

**A False result tells you nothing about why the connection failed, and no exception escapes.** Failures are caught and reported through OnQUICException, so handle that event if you need the reason. Two timeouts are in play here and both are applied. `aTimeout` bounds the whole call, from opening the connection to it being ready to use. `SSLQUICOptions.ConnectTimeout` bounds the TLS 1.3 handshake inside it, and it is now enforced by the transport, so an unreachable server fails at the configured value, 10000 ms by default, instead of after about thirty seconds as it did before.

**Example**

```pascal
if oClient.Connect then
  oClient.WriteData(TEncoding.UTF8.GetBytes('Hello QUIC'));
```

```cpp
if (oClient->Connect())
  oClient->WriteData(TEncoding::UTF8->GetBytes("Hello QUIC"));
```

### Disconnect

Closes the QUIC connection to the server.

```pascal
function Disconnect(const aTimeout: Integer = 10000): Boolean;
```

```cpp
bool __fastcall Disconnect(const int aTimeout = 10000);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aTimeout` | `Integer` | Maximum time in milliseconds to wait for the connection to close. Defaults to 10000 (10 seconds). |

**Returns:** True if the QUIC connection was closed before the timeout expired, otherwise False. (`Boolean`)

**Remarks**

Disconnect closes the QUIC connection to the server and blocks until it has been closed or `aTimeout` elapses. When the connection is closed the OnQUICDisconnect event fires. Use Stop instead when a non-blocking close is preferred. Setting Active to `False` performs the equivalent close through the property.

**Upgrading.** In earlier builds this contract did not hold in practice. The close went through an internal wait for a reply the server was under no obligation to send, so the call blocked instead of returning and reported failure even after a clean close. It now returns as described above, and True means the connection really was closed within `aTimeout`.

**Example**

```pascal
oClient.Disconnect;
```

```cpp
oClient->Disconnect();
```

### Connected

Returns whether the QUIC connection is currently established.

```pascal
function Connected: Boolean;
```

```cpp
bool __fastcall Connected();
```

**Returns:** True while the QUIC connection is open and ready to send data, otherwise False. (`Boolean`)

**Remarks**

Connected reports the live state of the QUIC connection. It returns True once the connection has been established (after OnQUICConnect has fired) and False after it has been closed (after OnQUICDisconnect). Use it to check the link before calling WriteData, or to decide whether a Connect is still needed.

**Example**

```pascal
if not oClient.Connected then
  oClient.Connect;
oClient.WriteData(TEncoding.UTF8.GetBytes('Hello QUIC'));
```

```cpp
if (!oClient->Connected())
  oClient->Connect();
oClient->WriteData(TEncoding::UTF8->GetBytes("Hello QUIC"));
```

### Start

Starts the background client thread and begins connecting without blocking.

```pascal
procedure Start;
```

```cpp
void __fastcall Start();
```

**Remarks**

Start launches the client on a background thread and begins opening the QUIC connection to Host and Port without blocking the caller. The connection result is reported asynchronously through OnQUICConnect and OnQUICException. This is the non-blocking counterpart of Connect; setting Active to `True` performs the equivalent start through the property. Call Stop to shut the thread down.

**Example**

```pascal
oClient := TsgcQUICClient.Create(nil);
oClient.Host := 'www.example.com';
oClient.Port := 443;
oClient.Start;
```

```cpp
oClient = new TsgcQUICClient();
oClient->Host = "www.example.com";
oClient->Port = 443;
oClient->Start();
```

### Stop

Stops the background client thread and closes the connection.

```pascal
procedure Stop;
```

```cpp
void __fastcall Stop();
```

**Remarks**

Stop shuts down the background thread started by Start and closes the QUIC connection. When the connection closes the OnQUICDisconnect event fires. This is the non-blocking counterpart of Disconnect; setting Active to `False` performs the equivalent stop through the property.

**Example**

```pascal
oClient.Stop;
```

```cpp
oClient->Stop();
```

### ClearSSLQUIC

Releases the TLS 1.3 session and the cached secure-connection state of the QUIC connection.

```pascal
procedure ClearSSLQUIC;
```

```cpp
void __fastcall ClearSSLQUIC();
```

**Remarks**

ClearSSLQUIC discards the secure layer that the client keeps for the current endpoint: it deletes the cached QUIC connection held by the TLS handler and frees the associated OpenSSL objects. Use it when you want the next Connect to negotiate a completely fresh TLS 1.3 handshake instead of reusing whatever state is still cached, for example after changing SSLQUICOptions or after switching to a different Host.

Call it while the client is disconnected. It is not needed in the normal connect and disconnect cycle, the component clears the state itself when the component is destroyed.

This member is currently available in the Delphi/C++Builder implementation only. The .NET implementation builds on `System.Net.Quic`, which manages its own TLS state and exposes no equivalent.

**Example**

```pascal
oClient.Disconnect;
oClient.ClearSSLQUIC;

oClient.SSLQUICOptions.RootCertFile := 'other-ca.pem';
oClient.SSLQUICOptions.VerifyCertificate := True;
oClient.Connect;
```

```cpp
oClient->Disconnect();
oClient->ClearSSLQUIC();

oClient->SSLQUICOptions->RootCertFile = "other-ca.pem";
oClient->SSLQUICOptions->VerifyCertificate = true;
oClient->Connect();
```

### WriteData

Sends data to the server over the default QUIC stream.

```pascal
procedure WriteData(const aValue: String);
procedure WriteData(const aValue: TBytes);
procedure WriteData(const aIPAddress: string; aPort: Word; const aValue: string);
procedure WriteData(const aIPAddress: string; aPort: Word; const aValue: TBytes);
```

```cpp
void __fastcall WriteData(const UnicodeString aValue);
void __fastcall WriteData(const System::DynamicArray<System::Byte> aValue);
void __fastcall WriteData(const UnicodeString aIPAddress, unsigned short aPort, const UnicodeString aValue);
void __fastcall WriteData(const UnicodeString aIPAddress, unsigned short aPort, const System::DynamicArray<System::Byte> aValue);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aValue` | `const TBytes` | Raw bytes to send to the server over the default QUIC stream. |

**Remarks**

Writes the bytes to the default QUIC stream of the active connection. Use this overload when you already hold raw bytes, or when you need an encoding other than UTF-8. Call it once the connection is open, for example from the OnQUICConnect handler or after Connect has returned True.

The call is silently ignored when there is no live connection, so it reports no error if you write too early. It returns as soon as the bytes have been handed to the QUIC stream and does not wait for a reply, so a server that answers nothing no longer leaves the call blocked. In .NET a `null` array is treated as empty and write errors are routed to OnQUICException.

Encodes the text as **UTF-8** and writes it to the default QUIC stream of the active connection. This is the overload to use when you are sending text and UTF-8 is what you want on the wire. Reach for the `TBytes` overload when you have raw bytes, or when the payload must be encoded some other way. Call it once the connection is open, for example from the OnQUICConnect handler or after Connect has returned True.

The call is silently ignored when there is no live connection, so it reports no error if you write too early. It returns as soon as the text has been handed to the QUIC stream and does not wait for a reply, so a server that answers nothing no longer leaves the call blocked. In .NET a `null` value is treated as an empty string.

To send over a stream you opened with OpenStream rather than the default one, use WriteStreamData.

**Example**

```pascal
oClient.WriteData(TEncoding.UTF8.GetBytes('Hello QUIC'));
```

```cpp
oClient->WriteData(TEncoding::UTF8->GetBytes("Hello QUIC"));
```

```pascal
oClient.WriteData('Hello QUIC');
```

```cpp
oClient->WriteData("Hello QUIC");
```

### EnableMultiStream

Switches the live connection into multi-stream mode so peer-opened streams are harvested and OnQUICStreamData fires.

```pascal
procedure EnableMultiStream;
```

```cpp
void __fastcall EnableMultiStream();
```

**Remarks**

By default a QUIC client keeps a single default stream and has no read path at all. EnableMultiStream turns that around: it applies the OpenSSL incoming-stream accept policy to the connection and wires the stream-data callback, so that streams opened by the peer are harvested and every block of bytes read is reported through OnQUICStreamData. **Calling it is a precondition for receiving anything**, and for making OpenStream and WriteStreamData useful.

Call it **after the connection has been established**, for example inside the OnQUICConnect handler or straight after a successful Connect. It is silently ignored when there is no live connection, when SSLQUIC is False, or when the underlying UDP client has not been created yet, so calling it too early does nothing and reports no error.

The method works on both QUIC engines. On the builtin OpenSSL QUIC engine (`qmBuiltin`) it uses the OpenSSL stream API, and on the sgc engine (`qmCustom`) the streams are handled by the Pascal QUIC stack. See TsgcQUICClient for how the engine is selected.

This member is currently available in the Delphi/C++Builder implementation only. The .NET implementation opens exactly one bidirectional stream per connection and exposes no multi-stream API.

**Example**

```pascal
oClient.OnQUICConnect := OnQUICConnectEvent;
oClient.OnQUICStreamData := OnQUICStreamDataEvent;
oClient.Connect;

procedure OnQUICConnectEvent(Sender: TObject; const Connection: TsgcQUICConnection);
var
  oStream: TsgcQUICClientStream;
begin
  TsgcQUICClient(Sender).EnableMultiStream;

  oStream := TsgcQUICClient(Sender).OpenStream;
  if Assigned(oStream) then
    TsgcQUICClient(Sender).WriteStreamData(oStream,
      TEncoding.UTF8.GetBytes('Hello QUIC'));
end;
```

```cpp
oClient->OnQUICConnect = OnQUICConnectEvent;
oClient->OnQUICStreamData = OnQUICStreamDataEvent;
oClient->Connect();

void __fastcall TForm1::OnQUICConnectEvent(TObject *Sender, TsgcQUICConnection *Connection)
{
  TsgcQUICClient *oClient = (TsgcQUICClient*)Sender;
  oClient->EnableMultiStream();

  TsgcQUICClientStream *oStream = oClient->OpenStream();
  if (oStream)
    oClient->WriteStreamData(oStream, TEncoding::UTF8->GetBytes("Hello QUIC"));
}
```

### OpenStream

Opens a new client-initiated QUIC stream on the active connection and returns its wrapper.

```pascal
function OpenStream(aUnidirectional: Boolean = False): TsgcQUICClientStream;
```

```cpp
TsgcQUICClientStream * __fastcall OpenStream(bool aUnidirectional = False);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aUnidirectional` | `Boolean` | When True opens a unidirectional stream, which the client can only write to. When False (the default) opens a bidirectional stream, which can carry data in both directions. |

**Returns:** The wrapper for the newly opened stream, or `nil` when the stream could not be opened. (`TsgcQUICClientStream`)

**Remarks**

OpenStream creates a new client-initiated stream on the live connection and returns a `TsgcQUICClientStream` wrapper exposing `StreamId`, `Unidirectional` and `Incoming`. Pass the wrapper to WriteStreamData to send over it. Data that arrives back on the stream is reported through OnQUICStreamData, matched by `StreamId`.

**Always check the result for `nil`.** The method returns `nil` rather than raising when there is no live connection, when SSLQUIC is False, or when OpenSSL refuses to create the stream, for instance because the peer's stream limit has been reached.

Call EnableMultiStream first, on the established connection. Without it the connection is not in multi-stream mode and nothing read back on the stream is reported.

The returned wrapper is owned by the connection and is freed with it, do not free it yourself. Each QUIC stream is independently ordered, so a lost packet on one stream does not stall the others, which is the head-of-line blocking that HTTP/2 over TCP suffers from.

This member is currently available in the Delphi/C++Builder implementation only, and it requires the builtin OpenSSL QUIC engine.

**Example**

```pascal
var
  oStream: TsgcQUICClientStream;
begin
  oClient.EnableMultiStream;

  oStream := oClient.OpenStream; // bidirectional
  if Assigned(oStream) then
  begin
    Log('opened stream ' + IntToStr(oStream.StreamId));
    oClient.WriteStreamData(oStream, TEncoding.UTF8.GetBytes('Hello QUIC'));
  end
  else
    Log('could not open the stream');
end;
```

```cpp
oClient->EnableMultiStream();

TsgcQUICClientStream *oStream = oClient->OpenStream(); // bidirectional
if (oStream)
{
  Log("opened stream " + IntToStr(oStream->StreamId));
  oClient->WriteStreamData(oStream, TEncoding::UTF8->GetBytes("Hello QUIC"));
}
else
  Log("could not open the stream");
```

### WriteStreamData

Writes application bytes to a specific QUIC stream opened with OpenStream.

```pascal
procedure WriteStreamData(const aStream: TsgcQUICClientStream; const aData: TBytes);
```

```cpp
void __fastcall WriteStreamData(TsgcQUICClientStream * const aStream, const System::DynamicArray<System::Byte> aData);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aStream` | `const TsgcQUICClientStream` | The target stream, previously returned by OpenStream or received through OnQUICStreamData. Must not be a unidirectional stream opened by the peer, which the client cannot write to. |
| `aData` | `const TBytes` | Raw bytes to send over the stream. |

**Remarks**

WriteStreamData sends the supplied bytes over one specific QUIC stream instead of the default one. The call is silently ignored when there is no live connection or when SSLQUIC is False, so it reports no error if you call it before connecting.

Open the stream with OpenStream on an established connection, having called EnableMultiStream first. QUIC delivers each stream in order and independently of the others, so a lost packet on one stream does not delay the rest. QUIC does not preserve application message boundaries, so if your protocol needs framing you must add it yourself, the peer may read your bytes back in different sized chunks.

To send over the default stream instead, use WriteData.

This member is currently available in the Delphi/C++Builder implementation only, and it requires the builtin OpenSSL QUIC engine.

**Example**

```pascal
var
  oStream: TsgcQUICClientStream;
begin
  oClient.EnableMultiStream;

  oStream := oClient.OpenStream;
  if Assigned(oStream) then
    oClient.WriteStreamData(oStream, TEncoding.UTF8.GetBytes('Hello QUIC'));
end;
```

```cpp
oClient->EnableMultiStream();

TsgcQUICClientStream *oStream = oClient->OpenStream();
if (oStream)
  oClient->WriteStreamData(oStream, TEncoding::UTF8->GetBytes("Hello QUIC"));
```

