# TsgcHTTP3Client

unit: sgcQUIC
Edition: All-Access

Add `sgcQUIC` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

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
function Post(const aURL: string; const aData: string; const aContentType: string = 'application/x-www-form-urlencoded') : string;
function Put(const aURL: string; const aData: string; const aContentType: string = 'application/json'): string;
function Delete(const aURL: string): string;
function Head(const aURL: string): TsgcHTTP3Response;
function Patch(const aURL: string; const aData: string; const aContentType: string = 'application/json'): string;
function RequestOptions(const aURL: string): string;
function Trace(const aURL: string): string;
function Query(const aURL: string; const aData: string; const aContentType: string = 'application/x-www-form-urlencoded') : string;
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
UnicodeString __fastcall Post(const UnicodeString aURL, const UnicodeString aData, const UnicodeString aContentType = 'application/x-www-form-urlencoded');
UnicodeString __fastcall Put(const UnicodeString aURL, const UnicodeString aData, const UnicodeString aContentType = 'application/json');
UnicodeString __fastcall Delete(const UnicodeString aURL);
TsgcHTTP3Response * __fastcall Head(const UnicodeString aURL);
UnicodeString __fastcall Patch(const UnicodeString aURL, const UnicodeString aData, const UnicodeString aContentType = 'application/json');
UnicodeString __fastcall RequestOptions(const UnicodeString aURL);
UnicodeString __fastcall Trace(const UnicodeString aURL);
UnicodeString __fastcall Query(const UnicodeString aURL, const UnicodeString aData, const UnicodeString aContentType = 'application/x-www-form-urlencoded');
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

