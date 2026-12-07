# TsgcHTTP3Client

unit: sgcQUIC
Edition: All-Access

Add `sgcQUIC` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Overview

TsgcHTTP3Client is an HTTP/3 client (RFC 9114) that sends requests over QUIC, supporting the ten HTTP verbs synchronously and asynchronously, server push, Extended CONNECT tunnels and WebTransport.

**HTTP/3** (RFC 9114) is the third major revision of HTTP. It keeps the semantics you already know, the same verbs, status codes and headers, but replaces the transport underneath. Instead of TCP it runs over **QUIC** (RFC 9000), a UDP-based transport with TLS 1.3 built into the handshake.

That change buys three things. Encryption is **mandatory**, so there is no plaintext HTTP/3 and no TLS version to negotiate. Streams are independent, so a lost packet on one request no longer stalls every other request sharing the connection, which is the head-of-line blocking that limits HTTP/2. And the handshake is shorter, so a connection is usable sooner.

Two practical consequences are worth knowing before you start. HTTP/3 travels over **UDP**, so a firewall that only opens TCP 443 blocks it even though the port number is the same as HTTPS. And headers are compressed with **QPACK** (RFC 9204) rather than HPACK, which the component handles for you and reports on through QPACKDynamicInserts.

**HTTP Verbs**

The client implements the ten verbs below. The list is exhaustive: it is the `Th3Methods` enumeration the component encodes into the `:method` pseudo-header of every request.

| Verb | Synchronous | Asynchronous | Stream overload | Default aContentType | Typical use |
| --- | --- | --- | --- | --- | --- |
| `GET` | Get | GetAsync | `Get(aURL, aResponseContent)` | — | Retrieve a resource. No request body. |
| `POST` | Post | PostAsync | `Post(aURL, aSource, aResponseContent)` | `application/x-www-form-urlencoded` | Submit data, typically to create a record or invoke an action. |
| `PUT` | Put | PutAsync | `Put(aURL, aSource, aResponseContent)` | `application/json` | Replace the target resource. Idempotent. |
| `DELETE` | Delete | DeleteAsync | `Delete(aURL, aResponseContent)` | — | Remove the target resource. No request body. |
| `HEAD` | Head | — | — | — | Read status and headers only, no body. Returns `TsgcHTTP3Response`. |
| `PATCH` | Patch | PatchAsync | `Patch(aURL, aSource, aResponseContent)` | `application/json` | Apply a partial update to the target resource. |
| `OPTIONS` | RequestOptions | OptionsAsync | `RequestOptions(aURL, aResponseContent)` | — | Inspect the methods and capabilities a resource supports. |
| `TRACE` | Trace | TraceAsync | `Trace(aURL, aResponseContent)` | — | Loop-back diagnostic. Often disabled by servers. |
| `CONNECT` | Connect | ConnectAsync | — | — | Request a tunnel. See ExtendedConnect for a tunnel that stays open. |
| `QUERY` | Query | QueryAsync | `Query(aURL, aSource, aResponseContent)` | `application/x-www-form-urlencoded` | Safe, idempotent request that carries a body. Suits search and filter payloads. |

Two naming points are worth knowing. **OPTIONS** is sent by the method named RequestOptions, because `Options` collides with an existing identifier in Delphi and C++Builder; its asynchronous counterpart keeps the protocol name and is OptionsAsync. **CONNECT** is sent by the `Connect(aURL)` overload, which is a different method from the `Connect(aHost, aPort)` overload that opens the QUIC connection.

**HEAD** is the exception to the pattern: it returns a `TsgcHTTP3Response` rather than a string, and it has neither an asynchronous variant nor a stream overload. Every other verb except CONNECT also has a **stream overload** that reads the request body from a stream and writes the response body into one, which avoids building large strings in memory. Stream overloads always send `content-type: application/octet-stream`.

**Synchronous and Asynchronous requests**

Every verb can be sent two ways. A **synchronous** call blocks the calling thread until the response is complete and returns the body directly, bounded by ReadTimeout. An **asynchronous** call returns immediately, runs the request on a background thread and delivers the reply on OnResponse.

When you use the asynchronous methods, always handle OnError: a background request has no caller to raise to, so without that handler a failure is silent. Remember also that the events fire on the background worker thread, so synchronise before touching VCL or FMX controls.

Follow the steps below to send a synchronous request:

**1.** Create a new instance of **TsgcHTTP3Client**. There is no host to assign: Host and Port are read-only and report the current connection.

**2.** Call a verb method with an absolute URL. The connection is opened on demand from that URL, so calling Connect first is optional. Call Disconnect when finished. example:

```pascal
    oClient := TsgcHTTP3Client.Create(nil);

    try

      vResponse := oClient.Get('https://www.example.com/');

      ShowMessage(vResponse);

      oClient.Disconnect;

    finally

      oClient.Free;

    end;
```

```cpp
    TsgcHTTP3Client *oClient = new TsgcHTTP3Client(NULL);

    try

    {

      UnicodeString vResponse = oClient->Get("https://www.example.com/");

      ShowMessage(vResponse);

      oClient->Disconnect();

    }

    __finally

    {

      delete oClient;

    }
```

To send the request asynchronously, assign OnResponse and call GetAsync; the call returns immediately and the response is delivered on the event. Decode the body with `GetDataAsString`, which honours the charset in the `content-type` header. example:

```pascal
    oClient := TsgcHTTP3Client.Create(nil);

    oClient.OnResponse := OnResponseEvent;

    oClient.OnError := OnErrorEvent;

    oClient.GetAsync('https://www.example.com/');



    procedure TfrmMain.OnResponseEvent(Sender: TObject;

      const aResponse: TsgcHTTP3Response);

    begin

      // fires on the background thread

      Log(aResponse.GetDataAsString);

    end;
```

```cpp
    TsgcHTTP3Client *oClient = new TsgcHTTP3Client(NULL);

    oClient->OnResponse = OnResponseEvent;

    oClient->OnError = OnErrorEvent;

    oClient->GetAsync("https://www.example.com/");



    void __fastcall TfrmMain::OnResponseEvent(TObject *Sender,

      TsgcHTTP3Response *aResponse)

    {

      // fires on the background thread

      Log(aResponse->GetDataAsString());

    }
```

**Server Push**

Server push lets the server send a resource the client never asked for, expecting it will be needed (RFC 9114 Section 4.6). Push is **disabled** until the client opts in by calling SetMaxPushId, which announces the highest push ID it will accept.

Each push then arrives in two stages. OnPushPromise fires first with the request headers the push will answer, which is the moment to refuse it with CancelPush when the resource is already cached. If it is not refused, the complete pushed response arrives on OnPush with the same push ID.

**Extended CONNECT and WebTransport**

Extended CONNECT (RFC 9220, the HTTP/3 counterpart of RFC 8441) turns a request stream into a bidirectional tunnel for another protocol. Call ExtendedConnect with the protocol token; it returns True on a 2xx status and keeps the stream open. Write to the tunnel with TunnelSend, and read from it by calling TunnelPump, which surfaces incoming bytes on OnTunnelData. The server must advertise `SETTINGS_ENABLE_CONNECT_PROTOCOL`, otherwise the call returns False.

**WebTransport** is that mechanism with the `webtransport` protocol token and a session object on top. WebTransportConnect performs the handshake and returns a `TsgcWebTransportSession`, and ServerSupportsWebTransport tells you in advance whether the server supports it. Peer-opened streams are only harvested while WebTransportProcessEvents is being called.

WebTransport sessions carry **streams only**. Datagrams require the RFC 9221 QUIC DATAGRAM extension, which the OpenSSL 3.5 builtin QUIC engine that ships with the library does not provide, so sending a datagram raises `TsgcQUICException` rather than lose the payload quietly.

## Properties

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `Host: string (read-only)` | `string` | `__property UnicodeString Host /* read-only */;` | IP address or DNS name of the HTTP/3 server the client is connected to. |
| `Port: Integer (read-only)` | `Integer` | `__property int Port /* read-only */;` | UDP port of the HTTP/3 (QUIC) server the client is connected to. |
| `UserAgent: string` | `string` | `__property UnicodeString UserAgent;` | Value sent in the user-agent header of every HTTP/3 request. |
| `ConnectTimeout: Integer` | `Integer` | `__property int ConnectTimeout;` | Maximum time in milliseconds the client waits for the QUIC connection to be established. |
| `ReadTimeout: Integer` | `Integer` | `__property int ReadTimeout;` | Maximum time in milliseconds the client waits for a response to arrive. |
| `MaxResponseSize: Int64` | `Int64` | `__property long long MaxResponseSize;` | Maximum number of response body bytes accepted per request, or 0 for no limit. |
| `TLSOptions: TsgcHTTP3SSLOptions` | [TsgcHTTP3SSLOptions](../types/TsgcHTTP3SSLOptions.md) | `__property TsgcHTTP3SSLOptions * TLSOptions;` | TLS 1.3 parameters used by the QUIC connection. |
| `Settings: TsgcHTTP3Settings` | [TsgcHTTP3Settings](../types/TsgcHTTP3Settings.md) | `__property TsgcHTTP3Settings * Settings;` | HTTP/3 SETTINGS parameters the client announces to the server. |
| `Version: String (read-only)` | `String` | `__property UnicodeString Version /* read-only */;` | Version of the sgcWebSockets library. |
| `PeerSettings: TsgcHTTP3Settings (read-only)` | [TsgcHTTP3Settings](../types/TsgcHTTP3Settings.md) | `__property TsgcHTTP3Settings * PeerSettings /* read-only */;` | HTTP/3 SETTINGS parameters received from the server. |
| `WebTransportSessions: TsgcWebTransportSessions (read-only)` | [TsgcWebTransportSessions](../types/TsgcWebTransportSessions.md) | `__property TsgcWebTransportSessions * WebTransportSessions /* read-only */;` | Collection of WebTransport sessions currently established on this client. |
| `NextStreamId: Int64 (read-only)` | `Int64` | `__property long long NextStreamId /* read-only */;` | QUIC stream ID that will be assigned to the next request. |
| `PeerControlStreamId: Int64 (read-only)` | `Int64` | `__property long long PeerControlStreamId /* read-only */;` | Stream ID of the unidirectional control stream opened by the server. |

## Events

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `OnResponse: TsgcHTTP3ResponseEvent` | [TsgcHTTP3ResponseEvent](../types/TsgcHTTP3ResponseEvent.md) | `__property TsgcHTTP3ResponseEvent OnResponse;` | Fires when a complete HTTP/3 response has been received. |
| `OnError: TsgcHTTP3ErrorEvent` | [TsgcHTTP3ErrorEvent](../types/TsgcHTTP3ErrorEvent.md) | `__property TsgcHTTP3ErrorEvent OnError;` | Fires when a request or connection error occurs. |
| `OnConnect: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnConnect;` | Fires after the HTTP/3 connection has been established. |
| `OnDisconnect: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnDisconnect;` | Fires after the HTTP/3 connection has been closed. |
| `OnGoAway: TsgcHTTP3GoAwayEvent` | [TsgcHTTP3GoAwayEvent](../types/TsgcHTTP3GoAwayEvent.md) | `__property TsgcHTTP3GoAwayEvent OnGoAway;` | Fires when the server sends a GOAWAY frame announcing a graceful shutdown. |
| `OnPushPromise: TsgcHTTP3PushPromiseEvent` | [TsgcHTTP3PushPromiseEvent](../types/TsgcHTTP3PushPromiseEvent.md) | `__property TsgcHTTP3PushPromiseEvent OnPushPromise;` | Fires when the server promises to push a resource, before the pushed response arrives. |
| `OnHTTP3Exception: TsgcHTTP3ExceptionEvent` | [TsgcHTTP3ExceptionEvent](../types/TsgcHTTP3ExceptionEvent.md) | `__property TsgcHTTP3ExceptionEvent OnHTTP3Exception;` | Fires when an exception is raised while processing the HTTP/3 connection. |
| `OnHTTP3BeforeRequest: TsgcHTTP3BeforeRequestEvent` | [TsgcHTTP3BeforeRequestEvent](../types/TsgcHTTP3BeforeRequestEvent.md) | `__property TsgcHTTP3BeforeRequestEvent OnHTTP3BeforeRequest;` | Fires before a request is sent, allowing the header list to be inspected or modified. |
| `OnAltSvc: TsgcAltSvcEvent` | [TsgcAltSvcEvent](../types/TsgcAltSvcEvent.md) | `__property TsgcAltSvcEvent OnAltSvc;` | Fires when the server advertises alternative services through the alt-svc header. |
| `OnPush: TsgcHTTP3PushEvent` | [TsgcHTTP3PushEvent](../types/TsgcHTTP3PushEvent.md) | `__property TsgcHTTP3PushEvent OnPush;` | Fires when a complete pushed response has been received from the server. |
| `OnTunnelData: TsgcHTTP3TunnelDataEvent` | [TsgcHTTP3TunnelDataEvent](../types/TsgcHTTP3TunnelDataEvent.md) | `__property TsgcHTTP3TunnelDataEvent OnTunnelData;` | Fires for every DATA frame that arrives on an established Extended CONNECT tunnel. |

## Methods

Delphi

```pascal
procedure Connect(const aHost: string; aPort: Integer = 443);
procedure Disconnect;
function Connected: Boolean;
function Get(const aURL: string): string;
procedure Get(const aURL: string; const aResponseContent: TStream);
function Post(const aURL: string; const aData: string; const aContentType: string = 'application/x-www-form-urlencoded'): string;
procedure Post(const aURL: string; const aSource: TStream; const aResponseContent: TStream);
function Put(const aURL: string; const aData: string; const aContentType: string = 'application/json'): string;
procedure Put(const aURL: string; const aSource: TStream; const aResponseContent: TStream);
function Delete(const aURL: string): string;
procedure Delete(const aURL: string; const aResponseContent: TStream);
function Head(const aURL: string): TsgcHTTP3Response;
function Patch(const aURL: string; const aData: string; const aContentType: string = 'application/json'): string;
procedure Patch(const aURL: string; const aSource: TStream; const aResponseContent: TStream);
function RequestOptions(const aURL: string): string;
procedure RequestOptions(const aURL: string; const aResponseContent: TStream);
function Trace(const aURL: string): string;
procedure Trace(const aURL: string; const aResponseContent: TStream);
function Connect(const aURL: string): string;
function Query(const aURL: string; const aData: string; const aContentType: string = 'application/x-www-form-urlencoded'): string;
procedure Query(const aURL: string; const aSource: TStream; const aResponseContent: TStream);
procedure GetAsync(const aURL: string);
procedure PostAsync(const aURL: string; const aData: string; const aContentType: string = 'application/x-www-form-urlencoded');
procedure PutAsync(const aURL: string; const aData: string; const aContentType: string = 'application/json');
procedure DeleteAsync(const aURL: string);
procedure PatchAsync(const aURL: string; const aData: string; const aContentType: string = 'application/json');
procedure OptionsAsync(const aURL: string);
procedure TraceAsync(const aURL: string);
procedure ConnectAsync(const aURL: string);
procedure QueryAsync(const aURL: string; const aData: string; const aContentType: string = 'application/x-www-form-urlencoded');
procedure CancelPush(aPushId: Int64);
procedure SetMaxPushId(aMaxPushId: Int64);
function ExtendedConnect(const aURL, aProtocol: string): Boolean;
procedure TunnelSend(const aData: TBytes);
procedure TunnelPump(aTimeoutMs: Integer);
function ServerSupportsWebTransport: Boolean;
function QPACKDynamicInserts: Integer;
function BlockedThenResumedCount: Integer;
function WebTransportConnect(const aURL: string): TsgcWebTransportSession;
procedure WebTransportProcessEvents;
```

C++Builder

```cpp
void __fastcall Connect(const UnicodeString aHost, int aPort = 443);
void __fastcall Disconnect();
bool __fastcall Connected();
UnicodeString __fastcall Get(const UnicodeString aURL);
void __fastcall Get(const UnicodeString aURL, TStream * const aResponseContent);
UnicodeString __fastcall Post(const UnicodeString aURL, const UnicodeString aData, const UnicodeString aContentType = 'application/x-www-form-urlencoded');
void __fastcall Post(const UnicodeString aURL, TStream * const aSource, TStream * const aResponseContent);
UnicodeString __fastcall Put(const UnicodeString aURL, const UnicodeString aData, const UnicodeString aContentType = 'application/json');
void __fastcall Put(const UnicodeString aURL, TStream * const aSource, TStream * const aResponseContent);
UnicodeString __fastcall Delete(const UnicodeString aURL);
void __fastcall Delete(const UnicodeString aURL, TStream * const aResponseContent);
TsgcHTTP3Response * __fastcall Head(const UnicodeString aURL);
UnicodeString __fastcall Patch(const UnicodeString aURL, const UnicodeString aData, const UnicodeString aContentType = 'application/json');
void __fastcall Patch(const UnicodeString aURL, TStream * const aSource, TStream * const aResponseContent);
UnicodeString __fastcall RequestOptions(const UnicodeString aURL);
void __fastcall RequestOptions(const UnicodeString aURL, TStream * const aResponseContent);
UnicodeString __fastcall Trace(const UnicodeString aURL);
void __fastcall Trace(const UnicodeString aURL, TStream * const aResponseContent);
UnicodeString __fastcall Connect(const UnicodeString aURL);
UnicodeString __fastcall Query(const UnicodeString aURL, const UnicodeString aData, const UnicodeString aContentType = 'application/x-www-form-urlencoded');
void __fastcall Query(const UnicodeString aURL, TStream * const aSource, TStream * const aResponseContent);
void __fastcall GetAsync(const UnicodeString aURL);
void __fastcall PostAsync(const UnicodeString aURL, const UnicodeString aData, const UnicodeString aContentType = 'application/x-www-form-urlencoded');
void __fastcall PutAsync(const UnicodeString aURL, const UnicodeString aData, const UnicodeString aContentType = 'application/json');
void __fastcall DeleteAsync(const UnicodeString aURL);
void __fastcall PatchAsync(const UnicodeString aURL, const UnicodeString aData, const UnicodeString aContentType = 'application/json');
void __fastcall OptionsAsync(const UnicodeString aURL);
void __fastcall TraceAsync(const UnicodeString aURL);
void __fastcall ConnectAsync(const UnicodeString aURL);
void __fastcall QueryAsync(const UnicodeString aURL, const UnicodeString aData, const UnicodeString aContentType = 'application/x-www-form-urlencoded');
void __fastcall CancelPush(long long aPushId);
void __fastcall SetMaxPushId(long long aMaxPushId);
bool __fastcall ExtendedConnect(const UnicodeString aURL, const UnicodeString aProtocol);
void __fastcall TunnelSend(const System::DynamicArray<System::Byte> aData);
void __fastcall TunnelPump(int aTimeoutMs);
bool __fastcall ServerSupportsWebTransport();
int __fastcall QPACKDynamicInserts();
int __fastcall BlockedThenResumedCount();
TsgcWebTransportSession * __fastcall WebTransportConnect(const UnicodeString aURL);
void __fastcall WebTransportProcessEvents();
```

| Methods | Description |
| --- | --- |
| `Connect` | Opens the QUIC connection to a host, or sends an HTTP/3 CONNECT request to establish a tunnel. |
| `Disconnect` | Closes the HTTP/3 connection and the underlying QUIC transport. |
| `Connected` | Returns True when the HTTP/3 connection is currently open. |
| `Get` | Sends a synchronous HTTP/3 GET request, returning the response body as a string or writing it to a stream. |
| `Post` | Sends a synchronous HTTP/3 POST request with a request body. |
| `Put` | Sends a synchronous HTTP/3 PUT request with a request body. |
| `Delete` | Sends a synchronous HTTP/3 DELETE request to remove the target resource. |
| `Head` | Sends a synchronous HTTP/3 HEAD request and returns the response object with the status and headers. |
| `Patch` | Sends a synchronous HTTP/3 PATCH request carrying a partial-update payload. |
| `RequestOptions` | Sends a synchronous HTTP/3 OPTIONS request to inspect the communication options of a resource. |
| `Trace` | Sends a synchronous HTTP/3 TRACE request used as an application-layer loop-back test. |
| `Query` | Sends a synchronous HTTP/3 QUERY request, a safe and idempotent verb that carries a request body. |
| `GetAsync` | Sends a non-blocking HTTP/3 GET request; the reply arrives on OnResponse. |
| `PostAsync` | Sends a non-blocking HTTP/3 POST request; the reply arrives on OnResponse. |
| `PutAsync` | Sends a non-blocking HTTP/3 PUT request; the reply arrives on OnResponse. |
| `DeleteAsync` | Sends a non-blocking HTTP/3 DELETE request; the reply arrives on OnResponse. |
| `PatchAsync` | Sends a non-blocking HTTP/3 PATCH request; the reply arrives on OnResponse. |
| `OptionsAsync` | Sends a non-blocking HTTP/3 OPTIONS request; the reply arrives on OnResponse. |
| `TraceAsync` | Sends a non-blocking HTTP/3 TRACE request; the reply arrives on OnResponse. |
| `ConnectAsync` | Sends a non-blocking HTTP/3 CONNECT request; the reply arrives on OnResponse. |
| `QueryAsync` | Sends a non-blocking HTTP/3 QUERY request; the reply arrives on OnResponse. |
| `CancelPush` | Sends a CANCEL_PUSH frame that refuses a server push identified by its push ID. |
| `SetMaxPushId` | Sends a MAX_PUSH_ID frame that raises the highest push ID the client will accept. |
| `ExtendedConnect` | Performs an Extended CONNECT handshake (RFC 9220) and keeps the request stream open as a tunnel. |
| `TunnelSend` | Sends raw bytes as an HTTP/3 DATA frame on an open Extended CONNECT tunnel. |
| `TunnelPump` | Pumps the QUIC event loop so tunnel data is read and delivered on OnTunnelData. |
| `ServerSupportsWebTransport` | Returns True when the server SETTINGS advertised WebTransport support. |
| `QPACKDynamicInserts` | Returns how many QPACK dynamic-table insertions the request encoder has performed. |
| `BlockedThenResumedCount` | Returns how many response header sections were blocked on QPACK inserts and later resumed. |
| `WebTransportConnect` | Establishes a WebTransport session over an Extended CONNECT request. |
| `WebTransportProcessEvents` | Pumps the QUIC connection once so peer-opened WebTransport streams are harvested. |

## Method details

### Connect

Opens the QUIC connection to a host, or sends an HTTP/3 CONNECT request to establish a tunnel.

```pascal
procedure Connect(const aHost: string; aPort: Integer = 443);
function Connect(const aURL: string): string;
```

```cpp
void __fastcall Connect(const UnicodeString aHost, int aPort = 443);
UnicodeString __fastcall Connect(const UnicodeString aURL);
```

**Returns:** None. On success Connected returns True and OnConnect fires.

**Remarks**

Connect is overloaded and serves two distinct purposes. The **host overload** is a connection method: it opens the QUIC connection, performs the TLS 1.3 handshake, negotiates the `h3` ALPN and opens the HTTP/3 control and QPACK streams. The **URL overload** is the HTTP CONNECT verb: it sends a request whose `:method` pseudo-header is `CONNECT` and returns the response body as a string.

The host overload does not normally need to be called explicitly, because every verb method opens the connection on demand from the URL. Call it when you want to control exactly when the handshake happens, or to fail fast before issuing requests. It also populates the read-only Host and Port properties.

To establish a tunnel or a WebTransport session, prefer ExtendedConnect, which sends the `:protocol` pseudo-header defined by RFC 9220 and keeps the request stream open. The plain CONNECT verb overload here simply issues the request and reads the response as an ordinary body.

Use Disconnect to close the connection and Connected to test its state.

**Example**

```pascal
// host overload: open the QUIC connection

oClient.Connect('www.example.com', 443);

if oClient.Connected then

  vResponse := oClient.Get('https://www.example.com/');



// URL overload: the CONNECT verb

vResponse := oClient.Connect('https://www.example.com/tunnel');
```

```cpp
// host overload: open the QUIC connection

oClient->Connect("www.example.com", 443);

if (oClient->Connected())

  vResponse = oClient->Get("https://www.example.com/");



// URL overload: the CONNECT verb

vResponse = oClient->Connect("https://www.example.com/tunnel");
```

### Disconnect

Closes the HTTP/3 connection and the underlying QUIC transport.

```pascal
procedure Disconnect;
```

```cpp
void __fastcall Disconnect();
```

**Remarks**

Disconnect closes the QUIC connection together with the HTTP/3 control and QPACK streams, and any request still in flight is abandoned. OnDisconnect fires once the connection is closed and Connected returns False afterwards.

Calling Disconnect when the client is not connected is safe and does nothing.

**Example**

```pascal
oClient.Disconnect;
```

```cpp
oClient->Disconnect();
```

### Connected

Returns True when the HTTP/3 connection is currently open.

```pascal
function Connected: Boolean;
```

```cpp
bool __fastcall Connected();
```

**Returns:** True when the QUIC connection is established and the client can send requests, False otherwise. (`Boolean`)

**Remarks**

Connected reports the state of the underlying QUIC connection. It becomes True after a successful Connect and returns to False after Disconnect or when the peer closes the connection.

Connected is a method, not a property, so it must be called with parentheses in C++Builder and C#.

**Example**

```pascal
if oClient.Connected then

  oClient.Disconnect;
```

```cpp
if (oClient->Connected())

  oClient->Disconnect();
```

### Get

Sends a synchronous HTTP/3 GET request, returning the response body as a string or writing it to a stream.

```pascal
function Get(const aURL: string): string;
procedure Get(const aURL: string; const aResponseContent: TStream);
```

```cpp
UnicodeString __fastcall Get(const UnicodeString aURL);
void __fastcall Get(const UnicodeString aURL, TStream * const aResponseContent);
```

**Returns:** Response body received from the server, decoded as a string. (`string`)

**Remarks**

The call blocks the calling thread until the complete response has been received. When the client is not connected yet, the URL is used to open the QUIC connection first. For a non-blocking request use GetAsync, which delivers the reply on OnResponse.

GET retrieves a representation of the target resource and carries no request body. Use the string overload when the payload is textual (HTML, JSON, XML) and fits comfortably in memory, and the stream overload to download binary or large content straight into a `TFileStream` or `TMemoryStream` without building an intermediate string.

The amount of body data accepted can be capped with MaxResponseSize. This client does not follow redirects automatically, so a 3xx status must be handled by the caller.

**Example**

```pascal
vJSON := oClient.Get('https://api.example.com/v1/users');



// stream overload

oStream := TFileStream.Create('file.bin', fmCreate);

try

  oClient.Get('https://api.example.com/v1/file.bin', oStream);

finally

  oStream.Free;

end;
```

```cpp
UnicodeString vJSON = oClient->Get("https://api.example.com/v1/users");



// stream overload

TFileStream *oStream = new TFileStream("file.bin", fmCreate);

try

{

  oClient->Get("https://api.example.com/v1/file.bin", oStream);

}

__finally

{

  delete oStream;

}
```

### Post

Sends a synchronous HTTP/3 POST request with a request body.

```pascal
function Post(const aURL: string; const aData: string; const aContentType: string = 'application/x-www-form-urlencoded'): string;
procedure Post(const aURL: string; const aSource: TStream; const aResponseContent: TStream);
```

```cpp
UnicodeString __fastcall Post(const UnicodeString aURL, const UnicodeString aData, const UnicodeString aContentType = 'application/x-www-form-urlencoded');
void __fastcall Post(const UnicodeString aURL, TStream * const aSource, TStream * const aResponseContent);
```

**Returns:** Response body received from the server, decoded as a string. (`string`)

**Remarks**

The call blocks the calling thread until the complete response has been received. When the client is not connected yet, the URL is used to open the QUIC connection first. For a non-blocking request use PostAsync, which delivers the reply on OnResponse.

POST submits data to the target resource, typically to create a record or to invoke a server-side action. The string overload encodes `aData` as UTF-8 and defaults `aContentType` to `application/x-www-form-urlencoded`, so pass `application/json` explicitly when posting JSON.

The stream overload always sends `content-type: application/octet-stream`. It does not accept an `aContentType` parameter, so when the server requires a specific media type use the string overload instead.

**Example**

```pascal
vBody := '{"name": "John"}';

vResponse := oClient.Post('https://api.example.com/v1/users', vBody,

  'application/json');
```

```cpp
UnicodeString vBody = "{\"name\": \"John\"}";

UnicodeString vResponse = oClient->Post("https://api.example.com/v1/users",

  vBody, "application/json");
```

### Put

Sends a synchronous HTTP/3 PUT request with a request body.

```pascal
function Put(const aURL: string; const aData: string; const aContentType: string = 'application/json'): string;
procedure Put(const aURL: string; const aSource: TStream; const aResponseContent: TStream);
```

```cpp
UnicodeString __fastcall Put(const UnicodeString aURL, const UnicodeString aData, const UnicodeString aContentType = 'application/json');
void __fastcall Put(const UnicodeString aURL, TStream * const aSource, TStream * const aResponseContent);
```

**Returns:** Response body received from the server, decoded as a string. (`string`)

**Remarks**

The call blocks the calling thread until the complete response has been received. When the client is not connected yet, the URL is used to open the QUIC connection first. For a non-blocking request use PutAsync, which delivers the reply on OnResponse.

PUT replaces the target resource with the supplied representation and is idempotent, so repeating an identical PUT has the same effect as sending it once. The string overload defaults `aContentType` to `application/json`.

The stream overload always sends `content-type: application/octet-stream`. It does not accept an `aContentType` parameter, so when the server requires a specific media type use the string overload instead.

**Example**

```pascal
vBody := '{"name": "John"}';

// aContentType defaults to application/json

vResponse := oClient.Put('https://api.example.com/v1/users/1', vBody);
```

```cpp
UnicodeString vBody = "{\"name\": \"John\"}";

UnicodeString vResponse = oClient->Put("https://api.example.com/v1/users/1", vBody);
```

### Delete

Sends a synchronous HTTP/3 DELETE request to remove the target resource.

```pascal
function Delete(const aURL: string): string;
procedure Delete(const aURL: string; const aResponseContent: TStream);
```

```cpp
UnicodeString __fastcall Delete(const UnicodeString aURL);
void __fastcall Delete(const UnicodeString aURL, TStream * const aResponseContent);
```

**Returns:** Response body received from the server, decoded as a string. (`string`)

**Remarks**

The call blocks the calling thread until the complete response has been received. When the client is not connected yet, the URL is used to open the QUIC connection first. For a non-blocking request use DeleteAsync, which delivers the reply on OnResponse.

DELETE asks the server to remove the target resource and carries no request body. Many APIs answer with `204 No Content` and an empty body, so inspect the status code rather than the returned string to decide whether the call succeeded. Read the status from OnResponse or use Head to confirm the resource is gone.

**Example**

```pascal
vResponse := oClient.Delete('https://api.example.com/v1/users/1');
```

```cpp
UnicodeString vResponse = oClient->Delete("https://api.example.com/v1/users/1");
```

### Head

Sends a synchronous HTTP/3 HEAD request and returns the response object with the status and headers.

```pascal
function Head(const aURL: string): TsgcHTTP3Response;
```

```cpp
TsgcHTTP3Response * __fastcall Head(const UnicodeString aURL);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aURL` | `const string` | Absolute URL of the resource whose headers are requested. |

**Returns:** The response object, exposing the status code and the response headers. (`TsgcHTTP3Response`)

**Remarks**

HEAD requests only the metadata of a resource: the server returns the status and headers but no body, exactly as it would for a Get on the same URL. Use it to check whether a resource exists, to read its `content-length` or `content-type`, or to test cache validators without transferring the payload.

The call blocks until the response has been received and returns a `TsgcHTTP3Response` whose `StatusCode` and `Headers` are populated. Unlike the other verbs, Head returns the response object itself rather than a string, and it has no asynchronous counterpart and no stream overload.

**Example**

```pascal
oResponse := oClient.Head('https://api.example.com/v1/file.bin');

ShowMessage(IntToStr(oResponse.StatusCode));

ShowMessage(oResponse.Headers.Values['content-length']);
```

```cpp
TsgcHTTP3Response *oResponse = oClient->Head("https://api.example.com/v1/file.bin");

ShowMessage(IntToStr(oResponse->StatusCode));

ShowMessage(oResponse->Headers->Values["content-length"]);
```

### Patch

Sends a synchronous HTTP/3 PATCH request carrying a partial-update payload.

```pascal
function Patch(const aURL: string; const aData: string; const aContentType: string = 'application/json'): string;
procedure Patch(const aURL: string; const aSource: TStream; const aResponseContent: TStream);
```

```cpp
UnicodeString __fastcall Patch(const UnicodeString aURL, const UnicodeString aData, const UnicodeString aContentType = 'application/json');
void __fastcall Patch(const UnicodeString aURL, TStream * const aSource, TStream * const aResponseContent);
```

**Returns:** Response body received from the server, decoded as a string. (`string`)

**Remarks**

The call blocks the calling thread until the complete response has been received. When the client is not connected yet, the URL is used to open the QUIC connection first. For a non-blocking request use PatchAsync, which delivers the reply on OnResponse.

PATCH applies a partial modification to the target resource, so only the changed fields travel in the body. Unlike Put it is not required to be idempotent. The string overload defaults `aContentType` to `application/json`.

The stream overload always sends `content-type: application/octet-stream`. It does not accept an `aContentType` parameter, so when the server requires a specific media type use the string overload instead.

**Example**

```pascal
vBody := '{"email": "john@example.com"}';

vResponse := oClient.Patch('https://api.example.com/v1/users/1', vBody);
```

```cpp
UnicodeString vBody = "{\"email\": \"john@example.com\"}";

UnicodeString vResponse = oClient->Patch("https://api.example.com/v1/users/1", vBody);
```

### RequestOptions

Sends a synchronous HTTP/3 OPTIONS request to inspect the communication options of a resource.

```pascal
function RequestOptions(const aURL: string): string;
procedure RequestOptions(const aURL: string; const aResponseContent: TStream);
```

```cpp
UnicodeString __fastcall RequestOptions(const UnicodeString aURL);
void __fastcall RequestOptions(const UnicodeString aURL, TStream * const aResponseContent);
```

**Returns:** Response body received from the server, decoded as a string. (`string`)

**Remarks**

The call blocks the calling thread until the complete response has been received. When the client is not connected yet, the URL is used to open the QUIC connection first. For a non-blocking request use OptionsAsync, which delivers the reply on OnResponse.

OPTIONS asks the server which methods and capabilities the target resource supports. The answer is normally carried in the `allow` response header, plus the CORS `access-control-allow-*` headers when the request is a preflight.

The method is named **RequestOptions** rather than `Options` because `Options` collides with an existing identifier in Delphi and C++Builder. The asynchronous counterpart keeps the protocol name and is called OptionsAsync.

**Example**

```pascal
vResponse := oClient.RequestOptions('https://api.example.com/v1/users');
```

```cpp
UnicodeString vResponse = oClient->RequestOptions("https://api.example.com/v1/users");
```

### Trace

Sends a synchronous HTTP/3 TRACE request used as an application-layer loop-back test.

```pascal
function Trace(const aURL: string): string;
procedure Trace(const aURL: string; const aResponseContent: TStream);
```

```cpp
UnicodeString __fastcall Trace(const UnicodeString aURL);
void __fastcall Trace(const UnicodeString aURL, TStream * const aResponseContent);
```

**Returns:** Response body received from the server, decoded as a string. (`string`)

**Remarks**

The call blocks the calling thread until the complete response has been received. When the client is not connected yet, the URL is used to open the QUIC connection first. For a non-blocking request use TraceAsync, which delivers the reply on OnResponse.

TRACE asks the server to echo the received request back to the client, which makes it useful to see what proxies on the path added or rewrote. Many servers disable TRACE for security reasons and answer `405 Method Not Allowed`.

**Example**

```pascal
vResponse := oClient.Trace('https://www.example.com/');
```

```cpp
UnicodeString vResponse = oClient->Trace("https://www.example.com/");
```

### Query

Sends a synchronous HTTP/3 QUERY request, a safe and idempotent verb that carries a request body.

```pascal
function Query(const aURL: string; const aData: string; const aContentType: string = 'application/x-www-form-urlencoded'): string;
procedure Query(const aURL: string; const aSource: TStream; const aResponseContent: TStream);
```

```cpp
UnicodeString __fastcall Query(const UnicodeString aURL, const UnicodeString aData, const UnicodeString aContentType = 'application/x-www-form-urlencoded');
void __fastcall Query(const UnicodeString aURL, TStream * const aSource, TStream * const aResponseContent);
```

**Returns:** Response body received from the server, decoded as a string. (`string`)

**Remarks**

The call blocks the calling thread until the complete response has been received. When the client is not connected yet, the URL is used to open the QUIC connection first. For a non-blocking request use QueryAsync, which delivers the reply on OnResponse.

QUERY is the IETF HTTP QUERY method. It behaves like Get in that it is safe and idempotent and only asks the server for data, but unlike GET it carries a request body. That makes it the right verb for search and filter operations whose criteria are too large or too structured to fit in a query string, and which would otherwise be forced onto Post and lose cacheability.

The string overload encodes `aData` as UTF-8 and defaults `aContentType` to `application/x-www-form-urlencoded`. The stream overload always sends `content-type: application/octet-stream`. It does not accept an `aContentType` parameter, so when the server requires a specific media type use the string overload instead.

QUERY is a recent addition to HTTP, so confirm the target server implements it before relying on it. A server that does not recognise the method normally answers `405 Method Not Allowed` or `501 Not Implemented`.

**Example**

```pascal
vBody := '{"filter": {"city": "Madrid"}}';

vResponse := oClient.Query('https://api.example.com/v1/search', vBody,

  'application/json');
```

```cpp
UnicodeString vBody = "{\"filter\": {\"city\": \"Madrid\"}}";

UnicodeString vResponse = oClient->Query("https://api.example.com/v1/search",

  vBody, "application/json");
```

### GetAsync

Sends a non-blocking HTTP/3 GET request; the reply arrives on OnResponse.

```pascal
procedure GetAsync(const aURL: string);
```

```cpp
void __fastcall GetAsync(const UnicodeString aURL);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aURL` | `const string` | Absolute URL of the target resource. |

**Remarks**

The request runs on a background thread and the method returns immediately. The reply is delivered on OnResponse, and a failure is reported on OnError.

GET retrieves a representation of the target resource and carries no request body.

The synchronous counterpart is Get, which blocks and returns the body directly.

The events fire on the background worker thread that carried out the request, not on the main thread. Synchronise before touching VCL or FMX controls from the handler.

**Example**

```pascal
oClient.OnResponse := OnResponseEvent;

oClient.GetAsync('https://api.example.com/v1/items');
```

```cpp
oClient->OnResponse = OnResponseEvent;

oClient->GetAsync("https://api.example.com/v1/items");
```

### PostAsync

Sends a non-blocking HTTP/3 POST request; the reply arrives on OnResponse.

```pascal
procedure PostAsync(const aURL: string; const aData: string; const aContentType: string = 'application/x-www-form-urlencoded');
```

```cpp
void __fastcall PostAsync(const UnicodeString aURL, const UnicodeString aData, const UnicodeString aContentType = 'application/x-www-form-urlencoded');
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aURL` | `const string` | Absolute URL of the target resource. |
| `aData` | `const string` | Request body. It is encoded as UTF-8 before being sent. |
| `aContentType` | `const string` | Value of the `content-type` request header. Defaults to `application/x-www-form-urlencoded`. |

**Remarks**

The request runs on a background thread and the method returns immediately. The reply is delivered on OnResponse, and a failure is reported on OnError.

POST submits data to the target resource, typically to create a record or to invoke a server-side action.

The synchronous counterpart is Post, which blocks and returns the body directly.

The events fire on the background worker thread that carried out the request, not on the main thread. Synchronise before touching VCL or FMX controls from the handler.

**Example**

```pascal
oClient.OnResponse := OnResponseEvent;

oClient.PostAsync('https://api.example.com/v1/items', '{}');
```

```cpp
oClient->OnResponse = OnResponseEvent;

oClient->PostAsync("https://api.example.com/v1/items", "{}");
```

### PutAsync

Sends a non-blocking HTTP/3 PUT request; the reply arrives on OnResponse.

```pascal
procedure PutAsync(const aURL: string; const aData: string; const aContentType: string = 'application/json');
```

```cpp
void __fastcall PutAsync(const UnicodeString aURL, const UnicodeString aData, const UnicodeString aContentType = 'application/json');
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aURL` | `const string` | Absolute URL of the target resource. |
| `aData` | `const string` | Request body. It is encoded as UTF-8 before being sent. |
| `aContentType` | `const string` | Value of the `content-type` request header. Defaults to `application/json`. |

**Remarks**

The request runs on a background thread and the method returns immediately. The reply is delivered on OnResponse, and a failure is reported on OnError.

PUT replaces the target resource with the supplied representation.

The synchronous counterpart is Put, which blocks and returns the body directly.

The events fire on the background worker thread that carried out the request, not on the main thread. Synchronise before touching VCL or FMX controls from the handler.

**Example**

```pascal
oClient.OnResponse := OnResponseEvent;

oClient.PutAsync('https://api.example.com/v1/items', '{}');
```

```cpp
oClient->OnResponse = OnResponseEvent;

oClient->PutAsync("https://api.example.com/v1/items", "{}");
```

### DeleteAsync

Sends a non-blocking HTTP/3 DELETE request; the reply arrives on OnResponse.

```pascal
procedure DeleteAsync(const aURL: string);
```

```cpp
void __fastcall DeleteAsync(const UnicodeString aURL);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aURL` | `const string` | Absolute URL of the target resource. |

**Remarks**

The request runs on a background thread and the method returns immediately. The reply is delivered on OnResponse, and a failure is reported on OnError.

DELETE asks the server to remove the target resource and carries no request body.

The synchronous counterpart is Delete, which blocks and returns the body directly.

The events fire on the background worker thread that carried out the request, not on the main thread. Synchronise before touching VCL or FMX controls from the handler.

**Example**

```pascal
oClient.OnResponse := OnResponseEvent;

oClient.DeleteAsync('https://api.example.com/v1/items');
```

```cpp
oClient->OnResponse = OnResponseEvent;

oClient->DeleteAsync("https://api.example.com/v1/items");
```

### PatchAsync

Sends a non-blocking HTTP/3 PATCH request; the reply arrives on OnResponse.

```pascal
procedure PatchAsync(const aURL: string; const aData: string; const aContentType: string = 'application/json');
```

```cpp
void __fastcall PatchAsync(const UnicodeString aURL, const UnicodeString aData, const UnicodeString aContentType = 'application/json');
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aURL` | `const string` | Absolute URL of the target resource. |
| `aData` | `const string` | Request body. It is encoded as UTF-8 before being sent. |
| `aContentType` | `const string` | Value of the `content-type` request header. Defaults to `application/json`. |

**Remarks**

The request runs on a background thread and the method returns immediately. The reply is delivered on OnResponse, and a failure is reported on OnError.

PATCH applies a partial modification to the target resource.

The synchronous counterpart is Patch, which blocks and returns the body directly.

The events fire on the background worker thread that carried out the request, not on the main thread. Synchronise before touching VCL or FMX controls from the handler.

**Example**

```pascal
oClient.OnResponse := OnResponseEvent;

oClient.PatchAsync('https://api.example.com/v1/items', '{}');
```

```cpp
oClient->OnResponse = OnResponseEvent;

oClient->PatchAsync("https://api.example.com/v1/items", "{}");
```

### OptionsAsync

Sends a non-blocking HTTP/3 OPTIONS request; the reply arrives on OnResponse.

```pascal
procedure OptionsAsync(const aURL: string);
```

```cpp
void __fastcall OptionsAsync(const UnicodeString aURL);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aURL` | `const string` | Absolute URL of the target resource. |

**Remarks**

The request runs on a background thread and the method returns immediately. The reply is delivered on OnResponse, and a failure is reported on OnError.

OPTIONS asks the server which methods and capabilities the target resource supports. Note the synchronous counterpart is named RequestOptions, because `Options` collides with an existing identifier in Delphi and C++Builder.

The synchronous counterpart is RequestOptions, which blocks and returns the body directly.

The events fire on the background worker thread that carried out the request, not on the main thread. Synchronise before touching VCL or FMX controls from the handler.

**Example**

```pascal
oClient.OnResponse := OnResponseEvent;

oClient.OptionsAsync('https://api.example.com/v1/items');
```

```cpp
oClient->OnResponse = OnResponseEvent;

oClient->OptionsAsync("https://api.example.com/v1/items");
```

### TraceAsync

Sends a non-blocking HTTP/3 TRACE request; the reply arrives on OnResponse.

```pascal
procedure TraceAsync(const aURL: string);
```

```cpp
void __fastcall TraceAsync(const UnicodeString aURL);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aURL` | `const string` | Absolute URL of the target resource. |

**Remarks**

The request runs on a background thread and the method returns immediately. The reply is delivered on OnResponse, and a failure is reported on OnError.

TRACE asks the server to echo the received request back to the client. Many servers disable it and answer `405 Method Not Allowed`.

The synchronous counterpart is Trace, which blocks and returns the body directly.

The events fire on the background worker thread that carried out the request, not on the main thread. Synchronise before touching VCL or FMX controls from the handler.

**Example**

```pascal
oClient.OnResponse := OnResponseEvent;

oClient.TraceAsync('https://api.example.com/v1/items');
```

```cpp
oClient->OnResponse = OnResponseEvent;

oClient->TraceAsync("https://api.example.com/v1/items");
```

### ConnectAsync

Sends a non-blocking HTTP/3 CONNECT request; the reply arrives on OnResponse.

```pascal
procedure ConnectAsync(const aURL: string);
```

```cpp
void __fastcall ConnectAsync(const UnicodeString aURL);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aURL` | `const string` | Absolute URL of the target resource. |

**Remarks**

The request runs on a background thread and the method returns immediately. The reply is delivered on OnResponse, and a failure is reported on OnError.

CONNECT requests a tunnel to the target resource. To establish an Extended CONNECT tunnel that stays open, use ExtendedConnect instead.

The synchronous counterpart is Connect, which blocks and returns the body directly.

The events fire on the background worker thread that carried out the request, not on the main thread. Synchronise before touching VCL or FMX controls from the handler.

**Example**

```pascal
oClient.OnResponse := OnResponseEvent;

oClient.ConnectAsync('https://api.example.com/v1/items');
```

```cpp
oClient->OnResponse = OnResponseEvent;

oClient->ConnectAsync("https://api.example.com/v1/items");
```

### QueryAsync

Sends a non-blocking HTTP/3 QUERY request; the reply arrives on OnResponse.

```pascal
procedure QueryAsync(const aURL: string; const aData: string; const aContentType: string = 'application/x-www-form-urlencoded');
```

```cpp
void __fastcall QueryAsync(const UnicodeString aURL, const UnicodeString aData, const UnicodeString aContentType = 'application/x-www-form-urlencoded');
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aURL` | `const string` | Absolute URL of the target resource. |
| `aData` | `const string` | Request body. It is encoded as UTF-8 before being sent. |
| `aContentType` | `const string` | Value of the `content-type` request header. Defaults to `application/x-www-form-urlencoded`. |

**Remarks**

The request runs on a background thread and the method returns immediately. The reply is delivered on OnResponse, and a failure is reported on OnError.

QUERY is the IETF HTTP QUERY method: a safe, idempotent request that carries a body, suited to search and filter payloads that do not fit a query string.

The synchronous counterpart is Query, which blocks and returns the body directly.

The events fire on the background worker thread that carried out the request, not on the main thread. Synchronise before touching VCL or FMX controls from the handler.

**Example**

```pascal
oClient.OnResponse := OnResponseEvent;

oClient.QueryAsync('https://api.example.com/v1/items', '{}');
```

```cpp
oClient->OnResponse = OnResponseEvent;

oClient->QueryAsync("https://api.example.com/v1/items", "{}");
```

### CancelPush

Sends a CANCEL_PUSH frame that refuses a server push identified by its push ID.

```pascal
procedure CancelPush(aPushId: Int64);
```

```cpp
void __fastcall CancelPush(long long aPushId);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aPushId` | `Int64` | Push ID to refuse, as reported by OnPushPromise. |

**Remarks**

CancelPush sends a CANCEL_PUSH frame on the client control stream, as defined in RFC 9114 Section 7.2.3. It tells the server that the client is not interested in a push it promised, so the server can stop sending it or never start.

The typical flow is to inspect the promised request headers on OnPushPromise, decide the resource is already cached or not wanted, and call CancelPush with that push ID. A push that is not cancelled is delivered on OnPush.

The call does nothing when the control stream is not open yet, which means the client must be connected before cancelling a push.

**Example**

```pascal
procedure OnPushPromiseEvent(Sender: TObject; aPushId: Int64;

  const aHeaders: TStringList);

begin

  // refuse every promised push

  oClient.CancelPush(aPushId);

end;
```

```cpp
void __fastcall OnPushPromiseEvent(TObject *Sender, __int64 aPushId,

  TStringList *aHeaders)

{

  // refuse every promised push

  oClient->CancelPush(aPushId);

}
```

### SetMaxPushId

Sends a MAX_PUSH_ID frame that raises the highest push ID the client will accept.

```pascal
procedure SetMaxPushId(aMaxPushId: Int64);
```

```cpp
void __fastcall SetMaxPushId(long long aMaxPushId);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aMaxPushId` | `Int64` | Highest push ID the server is allowed to use. Pass `0` to allow a single push (push ID 0), or a higher value to allow more. |

**Remarks**

SetMaxPushId sends a MAX_PUSH_ID frame on the client control stream, as defined in RFC 9114 Section 7.2.7. Server push is disabled until the client sends this frame, because a server may only push with an ID lower than or equal to the value the client announced. Call it to opt in to server push.

The value is cumulative and may only grow over the life of the connection: a server treats a MAX_PUSH_ID that lowers the limit as a connection error. To stop an individual push that has already been promised, use CancelPush instead.

The method can be called before Connect. When the control stream is not open yet the value is stored and the frame is sent automatically once the connection has been established.

**Example**

```pascal
oClient.OnPush := OnPushEvent;

// accept pushes with ids 0..9

oClient.SetMaxPushId(9);

oClient.Connect('www.example.com', 443);
```

```cpp
oClient->OnPush = OnPushEvent;

// accept pushes with ids 0..9

oClient->SetMaxPushId(9);

oClient->Connect("www.example.com", 443);
```

### ExtendedConnect

Performs an Extended CONNECT handshake (RFC 9220) and keeps the request stream open as a tunnel.

```pascal
function ExtendedConnect(const aURL, aProtocol: string): Boolean;
```

```cpp
bool __fastcall ExtendedConnect(const UnicodeString aURL, const UnicodeString aProtocol);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aURL` | `const string` | Absolute URL of the tunnel endpoint. Its host, port and path fill the `:authority` and `:path` pseudo-headers. |
| `aProtocol` | `const string` | Value of the `:protocol` pseudo-header, for example `websocket` or `webtransport`. |

**Returns:** True when the server answered with a 2xx status and the tunnel is established, False when the server does not support Extended CONNECT or rejected the request. (`Boolean`)

**Remarks**

ExtendedConnect implements the Extended CONNECT method defined in RFC 9220 for HTTP/3, the counterpart of RFC 8441 for HTTP/2. It opens or reuses the QUIC connection to the host in `aURL` and sends a request whose pseudo-headers are `:method=CONNECT`, `:protocol=aProtocol`, `:scheme=https`, plus `:authority` and `:path` taken from the URL.

The server must have advertised `SETTINGS_ENABLE_CONNECT_PROTOCOL` in its SETTINGS frame, otherwise the method returns False without sending anything. The client waits for the peer SETTINGS to arrive first, bounded by ConnectTimeout, and the advertised value can be inspected through PeerSettings.

The call then blocks until the response headers arrive, bounded by ReadTimeout. Unlike an ordinary request it does not wait for the stream to finish, because a tunnel keeps the request stream open (RFC 9114 Section 4.4). On a 2xx status the stream is retained as a tunnel and True is returned; any other status returns False.

Once the tunnel is up, write to it with TunnelSend and read from it by calling TunnelPump, which surfaces incoming bytes on OnTunnelData. To establish a WebTransport session use WebTransportConnect, which performs this handshake with the `webtransport` protocol and wraps the result in a session object.

This member is currently available in the Delphi/C++Builder implementation only.

**Example**

```pascal
if oClient.ExtendedConnect('https://www.example.com/tunnel', 'websocket') then

begin

  oClient.OnTunnelData := OnTunnelDataEvent;

  oClient.TunnelSend(TEncoding.UTF8.GetBytes('hello'));

  oClient.TunnelPump(1000);

end;
```

```cpp
if (oClient->ExtendedConnect("https://www.example.com/tunnel", "websocket"))

{

  oClient->OnTunnelData = OnTunnelDataEvent;

  oClient->TunnelSend(TEncoding::UTF8->GetBytes("hello"));

  oClient->TunnelPump(1000);

}
```

### TunnelSend

Sends raw bytes as an HTTP/3 DATA frame on an open Extended CONNECT tunnel.

```pascal
procedure TunnelSend(const aData: TBytes);
```

```cpp
void __fastcall TunnelSend(const System::DynamicArray<System::Byte> aData);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aData` | `const TBytes` | Raw bytes to tunnel. They are wrapped in a single HTTP/3 DATA frame and written to the tunnel stream. |

**Remarks**

TunnelSend writes tunnelled bytes to the stream opened by ExtendedConnect, wrapping them in a DATA frame as required by RFC 9114 Section 4.4. The payload is passed through unchanged, so the framing of whatever protocol runs inside the tunnel is the caller responsibility.

The method is a no-op when no tunnel is established, so check that ExtendedConnect returned True before calling it.

To receive the bytes coming back, call TunnelPump and handle OnTunnelData.

This member is currently available in the Delphi/C++Builder implementation only.

**Example**

```pascal
oClient.TunnelSend(TEncoding.UTF8.GetBytes('PING'));
```

```cpp
oClient->TunnelSend(TEncoding::UTF8->GetBytes("PING"));
```

### TunnelPump

Pumps the QUIC event loop so tunnel data is read and delivered on OnTunnelData.

```pascal
procedure TunnelPump(aTimeoutMs: Integer);
```

```cpp
void __fastcall TunnelPump(int aTimeoutMs);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aTimeoutMs` | `Integer` | How long to pump, in milliseconds. Pass `0` or a negative value for a single non-blocking pass. |

**Remarks**

A tunnel has no background reader thread, so incoming DATA frames are only picked up while the caller drives the QUIC event loop. TunnelPump does exactly that: it reads from the connection until `aTimeoutMs` has elapsed, firing OnTunnelData for each DATA frame that arrives on the tunnel stream.

Call it periodically from a timer or a dedicated thread for as long as the tunnel is open. Passing `0` performs a single non-blocking read pass, which suits a tight polling loop that also has other work to do.

The method returns immediately when the client is not connected.

This member is currently available in the Delphi/C++Builder implementation only.

**Example**

```pascal
// drive the tunnel for one second

oClient.TunnelPump(1000);



// or a single non-blocking pass inside a loop

while vRunning do

begin

  oClient.TunnelPump(0);

  Application.ProcessMessages;

end;
```

```cpp
// drive the tunnel for one second

oClient->TunnelPump(1000);



// or a single non-blocking pass inside a loop

while (vRunning)

{

  oClient->TunnelPump(0);

  Application->ProcessMessages();

}
```

### ServerSupportsWebTransport

Returns True when the server SETTINGS advertised WebTransport support.

```pascal
function ServerSupportsWebTransport: Boolean;
```

```cpp
bool __fastcall ServerSupportsWebTransport();
```

**Returns:** True when the peer advertised both Extended CONNECT and at least one WebTransport session, False otherwise. (`Boolean`)

**Remarks**

The result is computed from the SETTINGS frame the server sent on its control stream: it is True when `SETTINGS_ENABLE_CONNECT_PROTOCOL` is set and `SETTINGS_WEBTRANSPORT_MAX_SESSIONS` is greater than zero. Both values can be read individually through PeerSettings.

The value is only meaningful once the first peer SETTINGS frame has been processed, which happens shortly after Connect. Test it before calling WebTransportConnect to avoid a handshake that is certain to fail.

In Delphi and C++Builder this member is a function and must be called with parentheses in C++. In the .NET implementation it is a read-only property, and it reports whether a `WebTransportConnect` call has already succeeded and confirmed support, rather than being computed from the SETTINGS alone.

WebTransport support is compiled in only when the `SGC_WEBTRANSPORT` conditional define is enabled.

**Example**

```pascal
oClient.Connect('www.example.com', 443);

if oClient.ServerSupportsWebTransport then

  oSession := oClient.WebTransportConnect('https://www.example.com/wt');
```

```cpp
oClient->Connect("www.example.com", 443);

if (oClient->ServerSupportsWebTransport())

  oSession = oClient->WebTransportConnect("https://www.example.com/wt");
```

### QPACKDynamicInserts

Returns how many QPACK dynamic-table insertions the request encoder has performed.

```pascal
function QPACKDynamicInserts: Integer;
```

```cpp
int __fastcall QPACKDynamicInserts();
```

**Returns:** Total number of entries the encoder has inserted into the QPACK dynamic table on this connection. (`Integer`)

**Remarks**

QPACK (RFC 9204) is the header-compression scheme of HTTP/3. Beyond a static table of common header fields, it keeps a dynamic table of entries seen on the connection so later requests can reference them by index instead of resending the literal text. This method reports how many such insertions the client encoder has made since the connection was opened.

The counter is a diagnostic aid: a healthy value that grows over the first requests and then levels off means repeated headers are being compressed by reference. A value that stays at zero means every header is being sent literally, which usually indicates the peer advertised a `SETTINGS_QPACK_MAX_TABLE_CAPACITY` of zero. Compare it against PeerSettings to confirm.

The counter is never reset while the connection is open and starts again from zero on a new connection.

This member is currently available in the Delphi/C++Builder implementation only.

**Example**

```pascal
oClient.Get('https://www.example.com/a');

oClient.Get('https://www.example.com/b');

ShowMessage(Format('QPACK inserts: %d', [oClient.QPACKDynamicInserts]));
```

```cpp
oClient->Get("https://www.example.com/a");

oClient->Get("https://www.example.com/b");

ShowMessage(IntToStr(oClient->QPACKDynamicInserts()));
```

### BlockedThenResumedCount

Returns how many response header sections were blocked on QPACK inserts and later resumed.

```pascal
function BlockedThenResumedCount: Integer;
```

```cpp
int __fastcall BlockedThenResumedCount();
```

**Returns:** Number of response field sections that had to wait for QPACK encoder-stream insertions before they could be decoded. (`Integer`)

**Remarks**

A QPACK header block can reference dynamic-table entries that have not arrived yet, because the encoder stream and the request streams are delivered independently over QUIC. RFC 9204 Section 2.2.1 calls such a stream **blocked**. The client buffers the header block, and any DATA or trailer frames that follow it, until the missing insertions arrive on the encoder stream, then decodes it and delivers the response as usual.

This counter reports how many response header sections went through that block-and-resume path. Blocking is normal and handled transparently, so a non-zero value is not an error. A persistently high count means the peer encoder is referencing very recent insertions and adding latency, which can be reduced by lowering `QPACKBlockedStreams` in Settings.

The counter starts at zero when the component is created and is not reset per request. Use it together with QPACKDynamicInserts when verifying compression behaviour.

This member is currently available in the Delphi/C++Builder implementation only.

**Example**

```pascal
ShowMessage(Format('blocked then resumed: %d',

  [oClient.BlockedThenResumedCount]));
```

```cpp
ShowMessage(IntToStr(oClient->BlockedThenResumedCount()));
```

### WebTransportConnect

Establishes a WebTransport session over an Extended CONNECT request.

```pascal
function WebTransportConnect(const aURL: string): TsgcWebTransportSession;
```

```cpp
TsgcWebTransportSession * __fastcall WebTransportConnect(const UnicodeString aURL);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aURL` | `const string` | Absolute URL of the WebTransport endpoint, for example `https://www.example.com/wt`. |

**Returns:** The established session, or `nil` when the server did not answer with status 200. (`TsgcWebTransportSession`)

**Remarks**

WebTransportConnect performs the WebTransport handshake described in the WebTransport over HTTP/3 draft: it sends an Extended CONNECT request with `:method=CONNECT` and `:protocol=webtransport`, and on `:status=200` wraps the resulting stream in a `TsgcWebTransportSession`. The session ID is the QUIC stream ID of the CONNECT stream.

A WebTransport session uses a dedicated QUIC connection, so any existing connection is closed first and multi-stream mode is enabled on the new one. The call blocks waiting for the server status, bounded by ConnectTimeout, and returns `nil` on any status other than 200. Check ServerSupportsWebTransport first to fail early.

The session supports **streams only**. Datagrams require the RFC 9221 QUIC DATAGRAM extension, which the OpenSSL builtin QUIC engine does not provide. Established sessions are tracked in WebTransportSessions.

Peer-opened streams are not harvested automatically. Call WebTransportProcessEvents periodically while the session is active so incoming streams surface on the session events.

In the .NET implementation this method is available on `net8.0` and later only, and it returns a nullable reference. WebTransport support is compiled in only when the `SGC_WEBTRANSPORT` conditional define is enabled.

**Example**

```pascal
oSession := oClient.WebTransportConnect('https://www.example.com/wt');

if Assigned(oSession) then

begin

  // drive the session so peer streams are harvested

  oClient.WebTransportProcessEvents;

end;
```

```cpp
TsgcWebTransportSession *oSession =

  oClient->WebTransportConnect("https://www.example.com/wt");

if (oSession != NULL)

{

  // drive the session so peer streams are harvested

  oClient->WebTransportProcessEvents();

}
```

### WebTransportProcessEvents

Pumps the QUIC connection once so peer-opened WebTransport streams are harvested.

```pascal
procedure WebTransportProcessEvents;
```

```cpp
void __fastcall WebTransportProcessEvents();
```

**Remarks**

A WebTransport session has no background reader, so streams the server opens are only picked up while the caller drives the connection. WebTransportProcessEvents performs a single pump: it reads pending QUIC packets, harvests peer-opened streams and routes their data to the matching session, which then raises its own stream events.

Call it periodically from a timer or a worker thread for as long as a session established by WebTransportConnect is active. Unlike TunnelPump it takes no timeout and always returns immediately after one pass, so it is the caller responsibility to keep calling it.

WebTransport support is compiled in only when the `SGC_WEBTRANSPORT` conditional define is enabled.

**Example**

```pascal
procedure TfrmMain.Timer1Timer(Sender: TObject);

begin

  oClient.WebTransportProcessEvents;

end;
```

```cpp
void __fastcall TfrmMain::Timer1Timer(TObject *Sender)

{

  oClient->WebTransportProcessEvents();

}
```

