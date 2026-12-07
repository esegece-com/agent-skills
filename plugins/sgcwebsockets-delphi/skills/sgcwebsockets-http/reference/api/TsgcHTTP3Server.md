# TsgcHTTP3Server

unit: sgcQUIC
Edition: All-Access

Add `sgcQUIC` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Overview

TsgcHTTP3Server implements an HTTP/3 server (RFC 9114) that serves HTTP requests over QUIC.

TsgcHTTP3Server implements an HTTP/3 server as defined in **RFC 9114**. HTTP/3 carries HTTP requests and responses over **QUIC**, a UDP-based transport with TLS 1.3 built into it, so every connection is encrypted and multiplexed without head-of-line blocking: a lost packet stalls only the request stream it belonged to, not the whole connection. By default the server runs on the native QUIC listener provided by OpenSSL 3.5 or later, and falls back to the sgc QUIC engine when that listener is not available (see QUICMode), so no external HTTP/3 library is required.

The component owns the whole HTTP/3 stack above QUIC: it opens the control and QPACK streams, exchanges SETTINGS, decodes QPACK header sections, reassembles the request frames on each stream and raises one event per complete request. Requests are multiplexed, so several may be in flight on a single connection, each on its own QUIC stream.

**TLS is mandatory.** QUIC has no plaintext mode, so the server cannot start without a certificate and a matching private key. Clients validate that certificate exactly as they would an HTTPS certificate, which means a self-signed certificate works only with clients configured to trust it. HTTP/3 also runs over UDP rather than TCP, so the listening port must be open for UDP in any firewall in between.

Follow the steps below to configure this component:

**1.** Create a new instance of **TsgcHTTP3Server** and set the Port the server will listen on. HTTP/3 uses UDP, and the inherited default port is not meaningful for HTTP/3, so always set it. Port `443` is the usual choice in production, since it lets the same authority be advertised through the `Alt-Svc` header of an HTTPS site.

**2.** Set the certificate and private key in QUICOptions.SSLOptions. Both are PEM files and both are required, because QUIC always negotiates TLS 1.3.

**3.** Handle the OnH3Request event and call Start. The aResponse parameter is created by the server with StatusCode preset to 200; set its StatusCode, ContentType and Data, and the server QPACK-encodes and sends it automatically when the handler returns. There is no need to call SendResponse. example:

```pascal
    oServer := TsgcHTTP3Server.Create(nil);
    oServer.Port := 443;
    oServer.QUICOptions.SSLOptions.CertFile := 'cert.pem';
    oServer.QUICOptions.SSLOptions.KeyFile := 'key.pem';
    oServer.OnH3Request := OnH3RequestEvent;
    oServer.Start;

    procedure OnH3RequestEvent(Sender: TObject; const aConnection:
        TsgcQUICServerConnection; const aRequest: TsgcHTTP3Request;
        const aResponse: TsgcHTTP3Response);
    begin
      aResponse.StatusCode := 200;
      aResponse.ContentType := 'text/plain; charset=utf-8';
      aResponse.Data := TEncoding.UTF8.GetBytes('Hello HTTP/3');
    end;
```

```cpp
    TsgcHTTP3Server *oServer = new TsgcHTTP3Server(NULL);
    oServer->Port = 443;
    oServer->QUICOptions->SSLOptions->CertFile = "cert.pem";
    oServer->QUICOptions->SSLOptions->KeyFile = "key.pem";
    oServer->OnH3Request = OnH3RequestEvent;
    oServer->Start();

    void __fastcall OnH3RequestEvent(TObject *Sender, const
        TsgcQUICServerConnection *aConnection, const TsgcHTTP3Request *aRequest,
        const TsgcHTTP3Response *aResponse)
    {
      aResponse->StatusCode = 200;
      aResponse->ContentType = "text/plain; charset=utf-8";
      aResponse->Data = TEncoding::UTF8->GetBytes("Hello HTTP/3");
    }
```

**Building the response**

A request is answered by filling the `TsgcHTTP3Response` the server hands to OnH3Request. The object is owned by the server, so fill it and do not free it.

| Member | Type | Description |
| --- | --- | --- |
| `StatusCode` | `Integer` | Sent as the `:status` pseudo-header. Preset to `200`. |
| `ContentType` | `string` | Sent as the `content-type` header when not empty. |
| `Data` | `TBytes` | The response body. Encode strings explicitly, normally with `TEncoding.UTF8.GetBytes`. |
| `Headers` | `TStringList` | Extra response headers, one entry per header in `name=value` form. |
| `ContentLength` | `Int64` | Not used when sending: `content-length` is computed from the length of Data. |

The server writes `:status` and adds `content-type` and `content-length` for you, so those never need to be added by hand. Custom headers use `name=value` and not `name: value`. Pseudo-headers and the connection-specific headers forbidden by RFC 9114 (`connection`, `keep-alive`, `proxy-connection`, `transfer-encoding` and `upgrade`) are dropped rather than sent. A response to a HEAD request is sent as a header section only, with the body suppressed automatically. See OnH3Request for the full request and response reference.

**Server push, tunnels and graceful shutdown**

**Server push.** Call PushPromise from inside OnH3Request to promise an associated resource and deliver it on a server-initiated push stream. It returns `False` when the client has granted no push budget through MAX_PUSH_ID, which is normal and must be checked. Current mainstream browsers do not implement HTTP/3 server push, so it is useful mainly with clients you control.

**Extended CONNECT and tunnels.** Answering a CONNECT request with a 2xx status turns its request stream into a tunnel: the stream stays open, subsequent DATA frames stop being a request body and arrive at OnH3TunnelData, and TunnelSend writes bytes back. Set `Settings.EnableConnectProtocol` to advertise Extended CONNECT (RFC 9220), which lets a client send a CONNECT carrying a `:protocol` pseudo-header. Setting `H3Settings.Settings.WebTransportMaxSessions` above zero additionally enables WebTransport and raises OnWebTransportSession for each session, which is accepted unless the handler rejects it.

**Graceful shutdown.** Stop closes connections immediately. To drain instead, send SendGoAway on each connection first: it tells the peer the last request stream the server will handle, so clients stop opening new streams and can retry the rest elsewhere, while in-flight requests finish. Call Stop once they have.

## Properties

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `H3Settings: TsgcHTTP3ServerSettings` | [TsgcHTTP3ServerSettings](../types/TsgcHTTP3ServerSettings.md) | `__property TsgcHTTP3ServerSettings * H3Settings;` | HTTP/3 protocol settings advertised to peers in the SETTINGS frame. |
| `QUICOptions: TsgcQUICServerOptions` | [TsgcQUICServerOptions](../types/TsgcQUICServerOptions.md) | `__property TsgcQUICServerOptions * QUICOptions;` | QUIC transport options, including the TLS 1.3 certificate, private key and connection limits. |
| `Version: String (read-only)` | `String` | `__property UnicodeString Version /* read-only */;` |  |
| `Settings: TsgcHTTP3Settings (read-only)` | [TsgcHTTP3Settings](../types/TsgcHTTP3Settings.md) | `__property TsgcHTTP3Settings * Settings /* read-only */;` | Shortcut to the HTTP/3 SETTINGS the server advertises, equivalent to H3Settings.Settings. |
| `QUICMode: TsgcQUICMode (read-only)` | [TsgcQUICMode](../types/TsgcQUICMode.md) | `__property TsgcQUICMode QUICMode /* read-only */;` | Read-only. The QUIC engine the HTTP/3 server selected when it started. |
| `Connections: TObjectList<TsgcQUICServerConnection> (read-only)` | `TObjectList` | `__property TObjectList<TsgcQUICServerConnection> * Connections /* read-only */;` |  |
| `AlwaysMultiStream: Boolean` | `Boolean` | `__property bool AlwaysMultiStream;` |  |
| `LogFile: TsgcUDPLogFile` | [TsgcUDPLogFile](../types/TsgcUDPLogFile.md) | `__property TsgcUDPLogFile * LogFile;` |  |
| `WatchDog: TsgcUDPWatchDogServer_Options` | [TsgcUDPWatchDogServer_Options](../types/TsgcUDPWatchDogServer_Options.md) | `__property TsgcUDPWatchDogServer_Options * WatchDog;` |  |
| `Host: String` | `String` | `__property UnicodeString Host;` |  |
| `Port: Integer` | `Integer` | `__property int Port;` | UDP port the HTTP/3 server listens on. |
| `Bindings: TIdSocketHandles` | [TIdSocketHandles](../types/TIdSocketHandles.md) | `__property TIdSocketHandles * Bindings;` |  |
| `DTLS: Boolean` | `Boolean` | `__property bool DTLS;` |  |
| `DTLSOptions: TsgcUDPDTLS_Options` | [TsgcUDPDTLS_Options](../types/TsgcUDPDTLS_Options.md) | `__property TsgcUDPDTLS_Options * DTLSOptions;` |  |
| `UseNagle: Boolean` | `Boolean` | `__property bool UseNagle;` |  |
| `IPVersion: TIdIPVersion` | [TIdIPVersion](../types/TIdIPVersion.md) | `__property TIdIPVersion IPVersion;` |  |
| `ConnectTimeout: Integer` | `Integer` | `__property int ConnectTimeout;` |  |
| `WriteTimeout: Integer` | `Integer` | `__property int WriteTimeout;` |  |
| `ReadTimeout: Integer` | `Integer` | `__property int ReadTimeout;` |  |
| `Active: Boolean` | `Boolean` | `__property bool Active;` | Starts or stops the HTTP/3 server listener. |

## Events

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `OnH3Request: TsgcHTTP3RequestEvent` | [TsgcHTTP3RequestEvent](../types/TsgcHTTP3RequestEvent.md) | `__property TsgcHTTP3RequestEvent OnH3Request;` | Fires when a complete HTTP/3 request is received so the application can fill the response. |
| `OnH3Connect: TsgcQUICServerConnectEvent` | [TsgcQUICServerConnectEvent](../types/TsgcQUICServerConnectEvent.md) | `__property TsgcQUICServerConnectEvent OnH3Connect;` | Fires when a client establishes an HTTP/3 connection. |
| `OnH3Disconnect: TsgcQUICServerDisconnectEvent` | [TsgcQUICServerDisconnectEvent](../types/TsgcQUICServerDisconnectEvent.md) | `__property TsgcQUICServerDisconnectEvent OnH3Disconnect;` | Fires when an HTTP/3 connection is closed. |
| `OnH3Exception: TsgcQUICServerExceptionEvent` | [TsgcQUICServerExceptionEvent](../types/TsgcQUICServerExceptionEvent.md) | `__property TsgcQUICServerExceptionEvent OnH3Exception;` | Fires when an unhandled exception occurs while serving an HTTP/3 connection. |
| `OnWebTransportSession: TsgcHTTP3WebTransportSessionEvent` | [TsgcHTTP3WebTransportSessionEvent](../types/TsgcHTTP3WebTransportSessionEvent.md) | `__property TsgcHTTP3WebTransportSessionEvent OnWebTransportSession;` | Fires when a peer requests a WebTransport session through an Extended CONNECT, so the session can be accepted or rejected. |
| `OnStartup: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnStartup;` | Fires when the HTTP/3 server starts and is ready to accept connections. |
| `OnShutdown: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnShutdown;` | Fires when the HTTP/3 server stops and no longer accepts connections. |
| `OnH3TunnelData: TsgcHTTP3ServerTunnelDataEvent` | [TsgcHTTP3ServerTunnelDataEvent](../types/TsgcHTTP3ServerTunnelDataEvent.md) | `__property TsgcHTTP3ServerTunnelDataEvent OnH3TunnelData;` | Fires when payload arrives on an established CONNECT tunnel stream. |
| `OnQUICStreamData: TsgcQUICServerStreamDataEvent` | [TsgcQUICServerStreamDataEvent](../types/TsgcQUICServerStreamDataEvent.md) | `__property TsgcQUICServerStreamDataEvent OnQUICStreamData;` |  |
| `OnQUICConnect: TsgcQUICServerConnectEvent` | [TsgcQUICServerConnectEvent](../types/TsgcQUICServerConnectEvent.md) | `__property TsgcQUICServerConnectEvent OnQUICConnect;` |  |
| `OnQUICDisconnect: TsgcQUICServerDisconnectEvent` | [TsgcQUICServerDisconnectEvent](../types/TsgcQUICServerDisconnectEvent.md) | `__property TsgcQUICServerDisconnectEvent OnQUICDisconnect;` |  |
| `OnQUICData: TsgcQUICServerDataEvent` | [TsgcQUICServerDataEvent](../types/TsgcQUICServerDataEvent.md) | `__property TsgcQUICServerDataEvent OnQUICData;` |  |
| `OnQUICException: TsgcQUICServerExceptionEvent` | [TsgcQUICServerExceptionEvent](../types/TsgcQUICServerExceptionEvent.md) | `__property TsgcQUICServerExceptionEvent OnQUICException;` |  |
| `OnBeforeWatchDog: TsgcUDPOnBeforeWatchDogEvent` | [TsgcUDPOnBeforeWatchDogEvent](../types/TsgcUDPOnBeforeWatchDogEvent.md) | `__property TsgcUDPOnBeforeWatchDogEvent OnBeforeWatchDog;` |  |

## Methods

Delphi

```pascal
procedure SendResponse(const aQUICConn: TsgcQUICServerConnection; aStreamId: Int64; const aResponse: TsgcHTTP3Response);
function PushPromise(const aConnection: TsgcQUICServerConnection; const aPromisedPath: string; const aPushResponse: TsgcHTTP3Response): Boolean;
procedure SendGoAway(const aQUICConn: TsgcQUICServerConnection; aLastStreamId: Int64);
function QPACKDynamicInserts: Integer;
function QPACKBlockedResumed: Integer;
procedure TunnelSend(const aConnection: TsgcQUICServerConnection; aStreamId: Int64; const aData: TBytes);
procedure SendDatagram(const aQUICConn: TsgcQUICServerConnection; const aData: TBytes);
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
void __fastcall SendResponse(TsgcQUICServerConnection * const aQUICConn, long long aStreamId, TsgcHTTP3Response * const aResponse);
bool __fastcall PushPromise(TsgcQUICServerConnection * const aConnection, const UnicodeString aPromisedPath, TsgcHTTP3Response * const aPushResponse);
void __fastcall SendGoAway(TsgcQUICServerConnection * const aQUICConn, long long aLastStreamId);
int __fastcall QPACKDynamicInserts();
int __fastcall QPACKBlockedResumed();
void __fastcall TunnelSend(TsgcQUICServerConnection * const aConnection, long long aStreamId, const System::DynamicArray<System::Byte> aData);
void __fastcall SendDatagram(TsgcQUICServerConnection * const aQUICConn, const System::DynamicArray<System::Byte> aData);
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
| `SendResponse` | Sends an HTTP/3 response (HEADERS and DATA frames) on a request stream. |
| `PushPromise` | Pushes an associated resource to the client (PUSH_PROMISE plus a server-initiated push stream). |
| `SendGoAway` | Sends a GOAWAY frame to gracefully wind down an HTTP/3 connection. |
| `QPACKDynamicInserts` | Reports how many QPACK dynamic-table insertions the response encoders have performed. |
| `QPACKBlockedResumed` | Reports how many request header sections were blocked on QPACK inserts and later resumed. |
| `TunnelSend` | Sends bytes back on an established CONNECT tunnel stream. |
| `SendDatagram` | Extension point for emitting a WebTransport/HTTP3 datagram. The base implementation does nothing. |
| `Start` | Starts the QUIC listener and begins accepting HTTP/3 connections. |
| `Stop` | Stops the listener and closes all active connections. |

## Method details

### SendResponse

Sends an HTTP/3 response (HEADERS and DATA frames) on a request stream.

```pascal
procedure SendResponse(const aQUICConn: TsgcQUICServerConnection; aStreamId: Int64; const aResponse: TsgcHTTP3Response);
```

```cpp
void __fastcall SendResponse(TsgcQUICServerConnection * const aQUICConn, long long aStreamId, TsgcHTTP3Response * const aResponse);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aQUICConn` | `const TsgcQUICServerConnection` | QUIC connection the response is written to. Nothing is sent when the connection is not one the HTTP/3 layer knows about. |
| `aStreamId` | `Int64` | Identifier of the request stream the response belongs to. The response is written to that specific QUIC stream when the transport tracks it, otherwise to the connection's default stream. |
| `aResponse` | `const TsgcHTTP3Response` | Response to send. Set StatusCode, ContentType, optional Headers and the Data body before calling. See OnH3Request for how a response is built. |

**Remarks**

**In the normal request flow you do not call SendResponse.** The server creates a `TsgcHTTP3Response` with StatusCode preset to 200, raises OnH3Request so the application can fill it, and sends it automatically when the handler returns. Calling SendResponse from inside OnH3Request would send a second response on the same stream. The method is exposed for advanced scenarios in which a response has to be produced outside that flow.

SendResponse QPACK-encodes the response header section into a HEADERS frame, appends a DATA frame when the response carries a body and writes both on the request stream. It composes the header section for you:

- `:status` is written from `aResponse.StatusCode`.
- `content-type` is added when `aResponse.ContentType` is not empty.
- `content-length` is added automatically from the actual length of `aResponse.Data`. The `ContentLength` property of the response object is not used for this.
- Every entry of `aResponse.Headers` is appended, lowercased, in `name=value` form.

Two classes of header are dropped rather than sent, because RFC 9114 forbids them on the wire: pseudo-headers, that is any entry whose name starts with `:`, and the connection-specific headers `connection`, `keep-alive`, `proxy-connection`, `transfer-encoding` and `upgrade`. Set the status through StatusCode rather than by adding a `:status` entry yourself.

A response to a HEAD request is sent as a header section only. The DATA frame is suppressed even when `aResponse.Data` is set, as RFC 9114 section 4.1.1 requires, so a HEAD handler may fill the body exactly like a GET handler and let the server strip it.

Before the HEADERS frame goes out, any pending QPACK encoder-stream instructions produced while encoding this response are flushed on the server's QPACK encoder stream, so a client that decodes with the dynamic table can resolve the references.

**.NET difference.** The .NET implementation declares SendResponse with a connection id string instead of a connection object, and the method is currently a no-op, so no response is written. The HTTP/3 framing and QPACK layer does exist in .NET, and the server uses it for the SETTINGS handshake and for Extended CONNECT / WebTransport, but SendResponse was never wired to it: the method body ignores its arguments and returns. Use the Delphi/C++Builder implementation to send HTTP/3 responses.

**Example**

```pascal
oResponse := TsgcHTTP3Response.Create;
try
  oResponse.StatusCode := 200;
  oResponse.ContentType := 'text/plain';
  // custom headers use name=value
  oResponse.Headers.Add('cache-control=no-store');
  oResponse.Data := TEncoding.UTF8.GetBytes('Hello HTTP/3');
  oServer.SendResponse(aConnection, aStreamId, oResponse);
finally
  oResponse.Free;
end;
```

```cpp
TsgcHTTP3Response *oResponse = new TsgcHTTP3Response();
try
{
  oResponse->StatusCode = 200;
  oResponse->ContentType = "text/plain";
  // custom headers use name=value
  oResponse->Headers->Add("cache-control=no-store");
  oResponse->Data = TEncoding::UTF8->GetBytes("Hello HTTP/3");
  oServer->SendResponse(aConnection, aStreamId, oResponse);
}
__finally
{
  delete oResponse;
}
```

### PushPromise

Pushes an associated resource to the client (PUSH_PROMISE plus a server-initiated push stream).

```pascal
function PushPromise(const aConnection: TsgcQUICServerConnection; const aPromisedPath: string; const aPushResponse: TsgcHTTP3Response): Boolean;
```

```cpp
bool __fastcall PushPromise(TsgcQUICServerConnection * const aConnection, const UnicodeString aPromisedPath, TsgcHTTP3Response * const aPushResponse);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aConnection` | `const TsgcQUICServerConnection` | QUIC connection the push is sent on. Pass the aConnection parameter received in OnH3Request. |
| `aPromisedPath` | `const string` | Path of the resource being promised, for example `/style.css`. The server synthesizes the promised request for you as a GET on this path. |
| `aPushResponse` | `const TsgcHTTP3Response` | Response delivered on the push stream. Set StatusCode, ContentType, optional Headers and the Data body before calling. |

**Returns:** `True` when the push was written to the connection. `False` when the client granted no push budget, that is, it never sent a MAX_PUSH_ID frame or the granted budget is already exhausted, and also when the connection is unknown or the push stream could not be opened. (`Boolean`)

**Remarks**

PushPromise implements HTTP/3 server push as described in **RFC 9114** sections 4.6, 7.2.5 and 7.2.7. It performs two steps. First it writes a PUSH_PROMISE frame on the request stream that is currently being dispatched, carrying a synthesized GET header section for `aPromisedPath` (`:method=GET`, `:scheme=https`, `:authority` copied from the request being processed, and `:path=aPromisedPath`). Then it opens a server-initiated unidirectional QUIC stream of type `0x01`, prefixes it with the assigned Push ID and delivers `aPushResponse` there as a HEADERS frame followed by a DATA frame when the response has a body.

**PushPromise must be called from inside the OnH3Request handler.** The PUSH_PROMISE frame has to travel on the request stream that triggered the push, and the server only tracks that stream while the event is being dispatched. Calling PushPromise outside OnH3Request has no correct stream to write the promise to.

Push IDs are assigned automatically and incremented on each successful call, so the application never manages them. A client controls how many resources may be pushed by sending MAX_PUSH_ID on its control stream. Until it does, the server has no budget and PushPromise returns `False` without sending anything, which is the correct behavior rather than an error. Always check the result instead of assuming the push was delivered.

Note that HTTP/3 server push is not implemented by current mainstream browsers, so this method is useful mainly with clients you control, such as TsgcHTTP3Client, which surfaces pushes through its OnPushPromise event.

This member is currently available in the Delphi/C++Builder implementation only.

**Example**

```pascal
procedure OnH3RequestEvent(Sender: TObject; const aConnection:
    TsgcQUICServerConnection; const aRequest: TsgcHTTP3Request;
    const aResponse: TsgcHTTP3Response);
var
  oPush: TsgcHTTP3Response;
begin
  if aRequest.Path = '/index.html' then
  begin
    // push the stylesheet the page is going to ask for
    oPush := TsgcHTTP3Response.Create;
    try
      oPush.StatusCode := 200;
      oPush.ContentType := 'text/css';
      oPush.Data := TEncoding.UTF8.GetBytes('body { margin: 0; }');
      if not TsgcHTTP3Server(Sender).PushPromise(aConnection, '/style.css', oPush) then
        Log('client granted no push budget, skipping push');
    finally
      oPush.Free;
    end;

    aResponse.StatusCode := 200;
    aResponse.ContentType := 'text/html';
    aResponse.Data := TEncoding.UTF8.GetBytes(
      '<html><link rel="stylesheet" href="/style.css"></html>');
  end
  else
    aResponse.StatusCode := 404;
end;
```

```cpp
void __fastcall OnH3RequestEvent(TObject *Sender, const
    TsgcQUICServerConnection *aConnection, const TsgcHTTP3Request *aRequest,
    const TsgcHTTP3Response *aResponse)
{
  if (aRequest->Path == "/index.html")
  {
    // push the stylesheet the page is going to ask for
    TsgcHTTP3Response *oPush = new TsgcHTTP3Response();
    try
    {
      oPush->StatusCode = 200;
      oPush->ContentType = "text/css";
      oPush->Data = TEncoding::UTF8->GetBytes("body { margin: 0; }");
      if (!((TsgcHTTP3Server *)Sender)->PushPromise(aConnection, "/style.css", oPush))
        Log("client granted no push budget, skipping push");
    }
    __finally
    {
      delete oPush;
    }

    aResponse->StatusCode = 200;
    aResponse->ContentType = "text/html";
    aResponse->Data = TEncoding::UTF8->GetBytes(
      "<html><link rel=\"stylesheet\" href=\"/style.css\"></html>");
  }
  else
    aResponse->StatusCode = 404;
}
```

### SendGoAway

Sends a GOAWAY frame to gracefully wind down an HTTP/3 connection.

```pascal
procedure SendGoAway(const aQUICConn: TsgcQUICServerConnection; aLastStreamId: Int64);
```

```cpp
void __fastcall SendGoAway(TsgcQUICServerConnection * const aQUICConn, long long aLastStreamId);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aQUICConn` | `const TsgcQUICServerConnection` | QUIC connection that will be wound down. |
| `aLastStreamId` | `Int64` | Identifier of the last request stream the server is prepared to process. Requests on higher stream ids are not handled and may be retried by the client on a new connection. |

**Remarks**

SendGoAway emits an HTTP/3 GOAWAY frame (**RFC 9114** section 5.2) to begin a graceful shutdown of one connection. It tells the peer the highest-numbered request stream the server will still handle, so the client stops opening new request streams and can safely retry anything beyond `aLastStreamId` elsewhere without risking a duplicated non-idempotent request.

GOAWAY is advisory, not a close. It does not terminate the connection, cancel in-flight requests or stop the listener: requests at or below `aLastStreamId` continue to completion, and it is the application that decides when to close. The usual drain sequence is to send GOAWAY, let outstanding requests finish, and then Stop the server or let the client disconnect. This is what makes a clean restart or the removal of a node from a pool possible without resetting active requests.

The frame is written on the connection's default stream. It is sent per connection, so draining a whole server means calling SendGoAway for each connection currently served.

**.NET difference.** The .NET implementation declares SendGoAway with a connection id string instead of a connection object, and the method is currently a no-op, so no GOAWAY frame is written. The HTTP/3 control-stream framing does exist in .NET, and the server uses it to announce its own SETTINGS when WebTransport is enabled, but SendGoAway was never wired to it: the method body ignores its arguments and returns. Use the Delphi/C++Builder implementation to drain a connection with GOAWAY.

**Example**

```pascal
// stop accepting new requests, let the ones already in flight finish
oServer.SendGoAway(aConnection, aStreamId);
```

```cpp
// stop accepting new requests, let the ones already in flight finish
oServer->SendGoAway(aConnection, aStreamId);
```

### QPACKDynamicInserts

Reports how many QPACK dynamic-table insertions the response encoders have performed.

```pascal
function QPACKDynamicInserts: Integer;
```

```cpp
int __fastcall QPACKDynamicInserts();
```

**Returns:** The largest insertion count reported by any single connection's response encoder, or `0` when no connection has been established yet or no dynamic entry has been inserted. (`Integer`)

**Remarks**

QPACK (**RFC 9204**) compresses HTTP/3 header fields against a static table and an optional per-connection dynamic table. The server enables dynamic-table encoding on the response direction once a client advertises a non-zero QPACK table capacity in its SETTINGS frame, bounded by a local maximum of 4096 bytes. Each field the encoder adds to that table is an insertion, and QPACKDynamicInserts exposes the running count.

The value is the **maximum** across all current connections rather than a sum, because the dynamic table is per connection: it answers "how deeply has dynamic encoding been used on the busiest connection", which is the useful signal when checking that dynamic compression is engaging at all. A value that stays at zero while clients are sending traffic means responses are being encoded against the static table only, typically because the client advertised a QPACK capacity of zero.

This is a diagnostic counter intended for verification, tests and logging. It has no effect on the protocol, and it is reset implicitly when connections close and their encoders are released.

This member is currently available in the Delphi/C++Builder implementation only.

**Example**

```pascal
Log('QPACK dynamic inserts: ' + IntToStr(oServer.QPACKDynamicInserts));
```

```cpp
Log("QPACK dynamic inserts: " + IntToStr(oServer->QPACKDynamicInserts()));
```

### QPACKBlockedResumed

Reports how many request header sections were blocked on QPACK inserts and later resumed.

```pascal
function QPACKBlockedResumed: Integer;
```

```cpp
int __fastcall QPACKBlockedResumed();
```

**Returns:** The total number of request field sections, summed across every current connection, that were held waiting for QPACK encoder-stream instructions and afterwards decoded and dispatched. `0` when no request has ever blocked. (`Integer`)

**Remarks**

A QPACK encoder may reference dynamic-table entries in a header section before the instructions that create those entries have arrived, because the encoder stream and the request stream are separate QUIC streams with no ordering guarantee between them. **RFC 9204** section 2.2.1 calls such a request stream blocked. Rather than failing, the server buffers the header section (and any DATA or trailer frames that follow it on the same stream), waits for the client's QPACK encoder stream to deliver the missing inserts, then decodes the headers and replays the queued frames in order, so OnH3Request still sees a normal, correctly ordered request.

QPACKBlockedResumed counts how many times that recovery path completed. Unlike QPACKDynamicInserts, it is a sum across connections, since it measures total occurrences rather than the depth reached on one connection.

This is a diagnostic counter for verification, tests and logging; it does not affect the protocol. A non-zero value is normal against clients that use aggressive dynamic-table encoding, and simply confirms the blocked-stream handling is working. It never grows on clients that do not use the QPACK dynamic table.

This member is currently available in the Delphi/C++Builder implementation only.

**Example**

```pascal
Log('QPACK blocked-then-resumed sections: ' +
  IntToStr(oServer.QPACKBlockedResumed));
```

```cpp
Log("QPACK blocked-then-resumed sections: " +
  IntToStr(oServer->QPACKBlockedResumed()));
```

### TunnelSend

Sends bytes back on an established CONNECT tunnel stream.

```pascal
procedure TunnelSend(const aConnection: TsgcQUICServerConnection; aStreamId: Int64; const aData: TBytes);
```

```cpp
void __fastcall TunnelSend(TsgcQUICServerConnection * const aConnection, long long aStreamId, const System::DynamicArray<System::Byte> aData);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aConnection` | `const TsgcQUICServerConnection` | QUIC connection that owns the tunnel. Nothing is sent when this is nil. |
| `aStreamId` | `Int64` | Identifier of the CONNECT request stream that became the tunnel. Use the aStreamId reported by OnH3TunnelData. |
| `aData` | `const TBytes` | Bytes to tunnel. They become the payload of a single DATA frame. An empty array sends nothing. |

**Remarks**

TunnelSend is the write side of an HTTP/3 tunnel established with CONNECT, either the plain CONNECT method of **RFC 9114** section 4.4 or the Extended CONNECT of **RFC 9220**. A CONNECT request that your OnH3Request handler answers with a 2xx status turns the request stream into a tunnel: the server keeps the stream open, stops treating incoming DATA frames as a request body and starts routing them to OnH3TunnelData. TunnelSend pushes bytes in the opposite direction, wrapping `aData` in a DATA frame on that same stream.

Bytes are sent exactly as supplied, with no framing of their own beyond the HTTP/3 DATA frame, so the tunneled protocol is entirely up to the application. There is no buffering or reassembly guarantee at the tunnel level either: a peer may read one TunnelSend call as several chunks, so a protocol carried over the tunnel needs its own message boundaries.

When the tunnel is on an additional request stream, the server writes to that specific QUIC stream. When it is on the connection's first (default) request stream, the write goes to the connection's default stream. Both cases are handled from the `aStreamId` you pass, so simply echoing back the id received from OnH3TunnelData is always correct.

This member is currently available in the Delphi/C++Builder implementation only.

**Example**

```pascal
// 1. accept the CONNECT so the stream becomes a tunnel
procedure OnH3RequestEvent(Sender: TObject; const aConnection:
    TsgcQUICServerConnection; const aRequest: TsgcHTTP3Request;
    const aResponse: TsgcHTTP3Response);
begin
  if aRequest.Method = h3meConnect then
    aResponse.StatusCode := 200 // 2xx establishes the tunnel
  else
    aResponse.StatusCode := 404;
end;

// 2. echo every byte that arrives on the tunnel back to the peer
procedure OnH3TunnelDataEvent(Sender: TObject; const aConnection:
    TsgcQUICServerConnection; aStreamId: Int64; const aData: TBytes);
begin
  TsgcHTTP3Server(Sender).TunnelSend(aConnection, aStreamId, aData);
end;
```

```cpp
// 1. accept the CONNECT so the stream becomes a tunnel
void __fastcall OnH3RequestEvent(TObject *Sender, const
    TsgcQUICServerConnection *aConnection, const TsgcHTTP3Request *aRequest,
    const TsgcHTTP3Response *aResponse)
{
  if (aRequest->Method == h3meConnect)
    aResponse->StatusCode = 200; // 2xx establishes the tunnel
  else
    aResponse->StatusCode = 404;
}

// 2. echo every byte that arrives on the tunnel back to the peer
void __fastcall OnH3TunnelDataEvent(TObject *Sender, const
    TsgcQUICServerConnection *aConnection, __int64 aStreamId,
    const System::DynamicArray<System::Byte> aData)
{
  ((TsgcHTTP3Server *)Sender)->TunnelSend(aConnection, aStreamId, aData);
}
```

### SendDatagram

Extension point for emitting a WebTransport/HTTP3 datagram. The base implementation does nothing.

```pascal
procedure SendDatagram(const aQUICConn: TsgcQUICServerConnection; const aData: TBytes);
```

```cpp
void __fastcall SendDatagram(TsgcQUICServerConnection * const aQUICConn, const System::DynamicArray<System::Byte> aData);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aQUICConn` | `const TsgcQUICServerConnection` | QUIC connection the datagram would be emitted on. |
| `aData` | `const TBytes` | Datagram payload, already prefixed with the Quarter-Stream-ID by the WebTransport session that produced it. |

**Remarks**

**The base implementation of SendDatagram is intentionally a no-op: calling it sends nothing.** It exists as the seam a datagram-capable QUIC backend would override, not as a working datagram API. Documented here so the behavior is not mistaken for a bug.

The reason is a transport limitation. The HTTP/3 server is built on the QUIC engine that ships inside OpenSSL, and that engine does not implement the unreliable DATAGRAM extension of **RFC 9221**, which WebTransport datagrams (**RFC 9297**) require. Writing datagram bytes onto a reliable QUIC stream instead would corrupt the HTTP/3 framing on that stream, so the method deliberately discards them rather than sending something malformed. The encode and demultiplex logic in the WebTransport layer is complete and remains in place for a future QUIC backend that exposes a datagram write path, which would override this method.

The practical consequence is that WebTransport streams work while WebTransport datagrams do not. Nothing is lost quietly, though: TsgcWebTransportSession.SendDatagram raises `TsgcQUICException` rather than hand a payload to a writer that would drop it, so in practice this method is never reached from a session on the shipping backend. A descendant that overrides it must also set DatagramsSupported to `True` on each session, which is what lets the session encode and call through to here. Use WebTransport streams for data that must actually reach the peer.

SendDatagram is compiled only when the `SGC_WEBTRANSPORT` conditional define is enabled.

This member is currently available in the Delphi/C++Builder implementation only.

**Example**

```pascal
// A datagram-capable QUIC backend overrides the method; the base class
// discards the payload.
type
  TMyHTTP3Server = class(TsgcHTTP3Server)
  public
    procedure SendDatagram(const aQUICConn: TsgcQUICServerConnection;
      const aData: TBytes); override;
  end;

procedure TMyHTTP3Server.SendDatagram(const aQUICConn:
    TsgcQUICServerConnection; const aData: TBytes);
begin
  // write aData as a QUIC DATAGRAM frame using a datagram-capable transport
end;
```

```cpp
// A datagram-capable QUIC backend overrides the method; the base class
// discards the payload.
class TMyHTTP3Server : public TsgcHTTP3Server
{
public:
  virtual void __fastcall SendDatagram(const TsgcQUICServerConnection *aQUICConn,
      const System::DynamicArray<System::Byte> aData)
  {
    // write aData as a QUIC DATAGRAM frame using a datagram-capable transport
  }
};
```

### Start

Starts the QUIC listener and begins accepting HTTP/3 connections.

```pascal
procedure Start;
```

```cpp
void __fastcall Start();
```

**Remarks**

Start loads OpenSSL, builds the QUIC server context from the certificate and private key in QUICOptions.SSLOptions, binds a UDP socket to Port and launches the background listener thread that accepts connections, services the QUIC event loop and dispatches OnH3Request. OnStartup is raised once the listener is up.

Start is equivalent to setting Active to `True`, and it returns as soon as the listener is running: connections are served on the background thread, not by this call. Calling Start on an already running server does nothing.

Everything the listener reads must be configured beforehand: Port, the certificate and key, and any H3Settings you want advertised to clients. The certificate and key are **mandatory**, because QUIC always runs TLS 1.3; if either is missing, unreadable or the two do not match, Start raises an exception.

The transport is the QUIC engine built into **OpenSSL 3.5** or later, which the server uses directly for its listener. There is no fallback: an older OpenSSL has no QUIC listener API, so Start fails against one. Call Stop to shut the server down.

This method is inherited from TsgcQUICServer.

**Example**

```pascal
oServer := TsgcHTTP3Server.Create(nil);
oServer.Port := 443;
oServer.QUICOptions.SSLOptions.CertFile := 'cert.pem';
oServer.QUICOptions.SSLOptions.KeyFile := 'key.pem';
oServer.OnH3Request := OnH3RequestEvent;
oServer.Start;
```

```cpp
oServer = new TsgcHTTP3Server(NULL);
oServer->Port = 443;
oServer->QUICOptions->SSLOptions->CertFile = "cert.pem";
oServer->QUICOptions->SSLOptions->KeyFile = "key.pem";
oServer->OnH3Request = OnH3RequestEvent;
oServer->Start();
```

### Stop

Stops the listener and closes all active connections.

```pascal
procedure Stop;
```

```cpp
void __fastcall Stop();
```

**Remarks**

Stop terminates the background listener thread, closes every active QUIC connection and releases the OpenSSL context and the listener socket bound to Port. OnShutdown is raised once the listener is down, and OnH3Disconnect fires for the connections that are torn down. After Stop returns the server accepts no connections; call Start again to resume serving.

Stop is equivalent to setting Active to `False`, and it is called automatically when the component is destroyed, so an owned component does not need an explicit Stop before it is freed.

Stop is abrupt by design: it closes connections rather than waiting for in-flight requests to complete. To drain a server cleanly, send SendGoAway on each connection first, which tells clients to stop opening request streams and lets outstanding requests finish, and call Stop once they have.

This method is inherited from TsgcQUICServer.

**Example**

```pascal
oServer.Stop;
```

```cpp
oServer->Stop();
```

