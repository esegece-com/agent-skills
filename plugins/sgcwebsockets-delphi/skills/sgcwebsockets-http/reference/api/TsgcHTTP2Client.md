# TsgcHTTP2Client

unit: sgcHTTP
Edition: Enterprise

Add `sgcHTTP` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Overview

TsgcHTTP2Client implements Client HTTP/2 Component and can connect to HTTP/2 servers.

TsgcHTTP2Client implements Client HTTP/2 Component and can connect to HTTP/2 servers. Follow the steps below to configure this component:

**1.** Create a new instance of **TsgcHTTP2Client** component.

**2.** Send the request to server and process the response using OnHTTP2Response event. example:

```pascal
    oClient := TsgcHTTP2Client.Create(nil);
    oClient.OnHTTP2Response := OnHTTP2ResponseEvent;
    oClient.Get('https://www.google.com');

    procedure OnHTTP2ResponseEvent(Sender: TObject; const
        Connection: TsgcHTTP2ConnectionClient; const Request:
        TsgcHTTP2RequestProperty; const Response: TsgcHTTP2ResponseProperty);
    begin
      ShowMessage(Response.DataString);
    end;
```

```cpp
    TsgcHTTP2Client *oClient = new TsgcHTTP2Client();
    oClient->OnHTTP2Response = OnHTTP2ResponseEvent;
    oClient->Get("https://www.google.com");

    void OnHTTP2ResponseEvent(TObject *Sender, const
        TsgcHTTP2ConnectionClient *Connection, const TsgcHTTP2RequestProperty *Request,
    	const TsgcHTTP2ResponseProperty *Response)
    {
      ShowMessage(Response->DataString);
    }
```

## Properties

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `Active: Boolean` | `Boolean` | `__property bool Active;` | Opens or closes the HTTP/2 connection to the remote server. |
| `Host: String` | `String` | `__property UnicodeString Host;` | IP address or DNS name of the HTTP/2 server the client will connect to. |
| `Port: Integer` | `Integer` | `__property int Port;` | TCP port used to connect to the HTTP/2 server. |
| `ConnectTimeout: Integer` | `Integer` | `__property int ConnectTimeout;` | Maximum time in milliseconds the client waits for the TCP/TLS connection and HTTP/2 preface to complete. |
| `ReadTimeout: Integer` | `Integer` | `__property int ReadTimeout;` | Maximum time in milliseconds that a synchronous HTTP/2 request waits without receiving any data for its response. |
| `TLS: Boolean` | `Boolean` | `__property bool TLS;` | Enables a secure TLS connection, which is normally required by HTTP/2 servers. |
| `Proxy: TsgcTCPProxy_Options` | [TsgcTCPProxy_Options](../types/TsgcTCPProxy_Options.md) | `__property TsgcTCPProxy_Options * Proxy;` | Routes the HTTP/2 connection through an HTTP CONNECT tunnel or SOCKS proxy server. |
| `IPVersion: TIdIPVersion` | [TIdIPVersion](../types/TIdIPVersion.md) | `__property TIdIPVersion IPVersion;` | Selects the IP protocol version (IPv4 or IPv6) used for the HTTP/2 TCP connection. |
| `NotifyEvents: TwsNotifyEvent` | [TwsNotifyEvent](../types/TwsNotifyEvent.md) | `__property TwsNotifyEvent NotifyEvents;` | Controls how HTTP/2 events are dispatched to the main thread. |
| `LogFile: TsgcTCPLogFile` | [TsgcTCPLogFile](../types/TsgcTCPLogFile.md) | `__property TsgcTCPLogFile * LogFile;` | Persists inbound and outbound HTTP/2 frames to a file, useful for wire-level debugging. |
| `HeartBeat: TsgcTCPHeartBeat_Options` | [TsgcTCPHeartBeat_Options](../types/TsgcTCPHeartBeat_Options.md) | `__property TsgcTCPHeartBeat_Options * HeartBeat;` | Sends periodic HTTP/2 PING frames to keep the connection alive. |
| `WatchDog: TsgcTCPWatchDog_Options` | [TsgcTCPWatchDog_Options](../types/TsgcTCPWatchDog_Options.md) | `__property TsgcTCPWatchDog_Options * WatchDog;` | Automatically reconnects to the HTTP/2 server after an unexpected disconnection. |
| `Throttle: TsgcTCPThrottle` | [TsgcTCPThrottle](../types/TsgcTCPThrottle.md) | `__property TsgcTCPThrottle * Throttle;` | Limits the number of bits per second sent or received by the HTTP/2 socket. |
| `TLSOptions: TsgcTCPTLS_Options` | [TsgcTCPTLS_Options](../types/TsgcTCPTLS_Options.md) | `__property TsgcTCPTLS_Options * TLSOptions;` | Configures certificates, TLS version, ALPN, IOHandler and other secure-connection details used for HTTP/2 over TLS. |
| `Request: TsgcHTTP2Request` | [TsgcHTTP2Request](../types/TsgcHTTP2Request.md) | `__property TsgcHTTP2Request * Request;` | Default HTTP/2 request parameters (headers, user-agent, accept, content-type) applied to every outgoing request. |
| `Settings: TsgcHTTP2Settings` | [TsgcHTTP2Settings](../types/TsgcHTTP2Settings.md) | `__property TsgcHTTP2Settings * Settings;` | HTTP/2 SETTINGS frame parameters (RFC 7540 section 6.5) announced to the server at connection time. |
| `Authentication: TsgcHTTP2_Authentication_Options` | [TsgcHTTP2_Authentication_Options](../types/TsgcHTTP2_Authentication_Options.md) | `__property TsgcHTTP2_Authentication_Options * Authentication;` | Configures the credentials used to authenticate HTTP/2 requests, including OAuth2 and JWT tokens. |
| `HTTP2Options: TsgcWSHTTP2Client_Options` | [TsgcWSHTTP2Client_Options](../types/TsgcWSHTTP2Client_Options.md) | `__property TsgcWSHTTP2Client_Options * HTTP2Options;` | Client-side tuning options for HTTP/2, including how fragmented DATA frames are delivered to the application. |
| `Version: String (read-only)` | `String` | `__property UnicodeString Version /* read-only */;` | Read-only string that returns the current sgcWebSockets library version. |
| `HTTP2Connection: TsgcHTTP2ConnectionClient (read-only)` | [TsgcHTTP2ConnectionClient](../types/TsgcHTTP2ConnectionClient.md) | `__property TsgcHTTP2ConnectionClient * HTTP2Connection /* read-only */;` |  |
| `RequestMaxRetries: Integer` | `Integer` | `__property int RequestMaxRetries;` |  |
| `Response: TsgcHTTP2Response (read-only)` | [TsgcHTTP2Response](../types/TsgcHTTP2Response.md) | `__property TsgcHTTP2Response * Response /* read-only */;` |  |
| `TCPKeepAlive: TsgcTCPKeepAlive` | [TsgcTCPKeepAlive](../types/TsgcTCPKeepAlive.md) | `__property TsgcTCPKeepAlive * TCPKeepAlive;` |  |
| `Connection: TsgcTCPConnection (read-only)` | [TsgcTCPConnection](../types/TsgcTCPConnection.md) | `__property TsgcTCPConnection * Connection /* read-only */;` |  |
| `UseNagle: Boolean` | `Boolean` | `__property bool UseNagle;` |  |
| `WriteTimeout: Integer` | `Integer` | `__property int WriteTimeout;` |  |
| `TCPMode: TsgcTCPMode` | [TsgcTCPMode](../types/TsgcTCPMode.md) | `__property TsgcTCPMode TCPMode;` |  |
| `BoundPortMax: TIdPort` | `TIdPort` | `__property TIdPort BoundPortMax;` |  |
| `BoundPortMin: TIdPort` | `TIdPort` | `__property TIdPort BoundPortMin;` |  |
| `LingerState: Integer` | `Integer` | `__property int LingerState;` |  |
| `QueueMessages: Boolean` | `Boolean` | `__property bool QueueMessages;` |  |

## Events

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `OnHTTP2Connect: TsgcHTTP2ClientConnectEvent` | [TsgcHTTP2ClientConnectEvent](../types/TsgcHTTP2ClientConnectEvent.md) | `__property TsgcHTTP2ClientConnectEvent OnHTTP2Connect;` | Fires just after the client connects successfully to the HTTP/2 server. |
| `OnHTTP2GoAway: TsgcHTTP2ClientGoAwayEvent` | [TsgcHTTP2ClientGoAwayEvent](../types/TsgcHTTP2ClientGoAwayEvent.md) | `__property TsgcHTTP2ClientGoAwayEvent OnHTTP2GoAway;` | Fires when the server sends a GoAway frame signalling the connection is being shut down. |
| `OnHTTP2RSTStream: TsgcHTTP2ClientRSTStreamEvent` | [TsgcHTTP2ClientRSTStreamEvent](../types/TsgcHTTP2ClientRSTStreamEvent.md) | `__property TsgcHTTP2ClientRSTStreamEvent OnHTTP2RSTStream;` | Fires when the server resets a specific HTTP/2 stream. |
| `OnHTTP2Response: TsgcHTTP2ClientResponseEvent` | [TsgcHTTP2ClientResponseEvent](../types/TsgcHTTP2ClientResponseEvent.md) | `__property TsgcHTTP2ClientResponseEvent OnHTTP2Response;` | Fires when the client receives the full response (status, headers and body) from the server. |
| `OnHTTP2ResponseFragment: TsgcHTTP2ClientResponseFragmentEvent` | [TsgcHTTP2ClientResponseFragmentEvent](../types/TsgcHTTP2ClientResponseFragmentEvent.md) | `__property TsgcHTTP2ClientResponseFragmentEvent OnHTTP2ResponseFragment;` | Fires for each streamed response fragment when FragmentedData delivers data as it arrives. |
| `OnHTTP2PushPromise: TsgcHTTP2ClientPushPromiseEvent` | [TsgcHTTP2ClientPushPromiseEvent](../types/TsgcHTTP2ClientPushPromiseEvent.md) | `__property TsgcHTTP2ClientPushPromiseEvent OnHTTP2PushPromise;` | Fires when the server pushes a resource so the client can accept or cancel it. |
| `OnHTTP2Disconnect: TsgcHTTP2ClientDisconnectEvent` | [TsgcHTTP2ClientDisconnectEvent](../types/TsgcHTTP2ClientDisconnectEvent.md) | `__property TsgcHTTP2ClientDisconnectEvent OnHTTP2Disconnect;` | Fires when the HTTP/2 connection has been closed. |
| `OnHTTP2Exception: TsgcHTTP2ClientExceptionEvent` | [TsgcHTTP2ClientExceptionEvent](../types/TsgcHTTP2ClientExceptionEvent.md) | `__property TsgcHTTP2ClientExceptionEvent OnHTTP2Exception;` | Fires when an exception is raised on the HTTP/2 connection so the application can handle it. |
| `OnHTTP2PendingRequests: TsgcHTTP2ClientPendingRequestsEvent` | [TsgcHTTP2ClientPendingRequestsEvent](../types/TsgcHTTP2ClientPendingRequestsEvent.md) | `__property TsgcHTTP2ClientPendingRequestsEvent OnHTTP2PendingRequests;` | Fires after a disconnection when there are pending requests so the application can reconnect or clear the queue. |
| `OnHTTP2Authorization: TsgcHTTP2ClientAuthorizationEvent` | [TsgcHTTP2ClientAuthorizationEvent](../types/TsgcHTTP2ClientAuthorizationEvent.md) | `__property TsgcHTTP2ClientAuthorizationEvent OnHTTP2Authorization;` | Fires when the server requires authentication so the application can supply credentials or a bearer token. |
| `OnHTTP2BeforeRequest: TsgcHTTPClientBeforeRequestEvent` | [TsgcHTTPClientBeforeRequestEvent](../types/TsgcHTTPClientBeforeRequestEvent.md) | `__property TsgcHTTPClientBeforeRequestEvent OnHTTP2BeforeRequest;` | Fires just before request headers are sent so the application can add or modify them. |
| `OnSSLGetHandler: TsgcTCPOnSSLGetHandler` | [TsgcTCPOnSSLGetHandler](../types/TsgcTCPOnSSLGetHandler.md) | `__property TsgcTCPOnSSLGetHandler OnSSLGetHandler;` | Fires before the SSL handler is created so a custom handler instance can be supplied. |
| `OnSSLAfterCreateHandler: TsgcTCPOnSSLAfterCreateHandler` | [TsgcTCPOnSSLAfterCreateHandler](../types/TsgcTCPOnSSLAfterCreateHandler.md) | `__property TsgcTCPOnSSLAfterCreateHandler OnSSLAfterCreateHandler;` | Fires after the SSL handler has been created so its properties can be customized. |
| `OnSSLVerifyPeer: TsgcOnSSLVerifyPeer` | [TsgcOnSSLVerifyPeer](../types/TsgcOnSSLVerifyPeer.md) | `__property TsgcOnSSLVerifyPeer OnSSLVerifyPeer;` |  |
| `OnSChannelVerifyPeer: TsgcSChannelOnVerifyPeerEvent` | [TsgcSChannelOnVerifyPeerEvent](../types/TsgcSChannelOnVerifyPeerEvent.md) | `__property TsgcSChannelOnVerifyPeerEvent OnSChannelVerifyPeer;` |  |
| `OnAndroidTLSVerifyPeer: TsgcAndroidTLSOnVerifyPeerEvent` | [TsgcAndroidTLSOnVerifyPeerEvent](../types/TsgcAndroidTLSOnVerifyPeerEvent.md) | `__property TsgcAndroidTLSOnVerifyPeerEvent OnAndroidTLSVerifyPeer;` |  |
| `OnAppleTLSVerifyPeer: TsgcAppleTLSOnVerifyPeerEvent` | [TsgcAppleTLSOnVerifyPeerEvent](../types/TsgcAppleTLSOnVerifyPeerEvent.md) | `__property TsgcAppleTLSOnVerifyPeerEvent OnAppleTLSVerifyPeer;` |  |

## Methods

Delphi

```pascal
procedure ConnectAsync(const aURL: string);
function Connect(const aURL: string): string;
procedure Connect(Const aURL: string; const aResponseContent: TStream);
procedure DeleteAsync(const aURL: string);
function Delete(const aURL: string): string;
procedure Delete(Const aURL: string; const aResponseContent: TStream);
procedure OptionsAsync(const aURL: string);
function Options(const aURL: string): string;
procedure Options(Const aURL: string; const aResponseContent: TStream);
procedure GetAsync(const aURL: string);
function Get(const aURL: string): string;
procedure Get(Const aURL: string; const aResponseContent: TStream);
procedure PostAsync(const aURL: string; const aSource: TStream; aCorrelationId: Int64 = 0);
function Post(const aURL: string; const aSource: TStream): string;
procedure Post(const aURL: string; const aSource: TStream; const aResponseContent: TStream);
procedure PutAsync(const aURL: string; const aSource: TStream);
function Put(const aURL: string; const aSource: TStream): string;
procedure Put(const aURL: string; const aSource: TStream; const aResponseContent: TStream);
procedure PatchAsync(const aURL: string; const aSource: TStream);
function Patch(const aURL: string; const aSource: TStream): string;
procedure Patch(const aURL: string; const aSource: TStream; const aResponseContent: TStream);
procedure QueryAsync(const aURL: string; const aSource: TStream);
function Query(const aURL: string; const aSource: TStream): string;
procedure Query(const aURL: string; const aSource: TStream; const aResponseContent: TStream);
procedure TraceAsync(const aURL: string);
function Trace(Const aURL: string): string;
procedure Trace(Const aURL: string; const aResponseContent: TStream);
procedure Head(const aURL: string);
procedure Ping;
procedure Close(aCode: Th2ErrorCodes = h2erNO_ERROR; const aDescription: String = '');
procedure Disconnect;
function GetFuture(const aURL: string): IsgcFuture<string>;
function PostFuture(const aURL: string; aData: TStream): IsgcFuture<string>;
procedure AddCommand(const aCommand: TsgcTCPCommands);
procedure AddBytes(const ABytes: TIdBytes);
procedure BeforeDestruction;
function Connect(const aTimeout: Integer = 10000): Boolean;
function Disconnect(const aTimeout: Integer = 10000): Boolean;
procedure QueueClear;
```

C++Builder

```cpp
void __fastcall ConnectAsync(const UnicodeString aURL);
UnicodeString __fastcall Connect(const UnicodeString aURL);
void __fastcall Connect(const UnicodeString aURL, TStream * const aResponseContent);
void __fastcall DeleteAsync(const UnicodeString aURL);
UnicodeString __fastcall Delete(const UnicodeString aURL);
void __fastcall Delete(const UnicodeString aURL, TStream * const aResponseContent);
void __fastcall OptionsAsync(const UnicodeString aURL);
UnicodeString __fastcall Options(const UnicodeString aURL);
void __fastcall Options(const UnicodeString aURL, TStream * const aResponseContent);
void __fastcall GetAsync(const UnicodeString aURL);
UnicodeString __fastcall Get(const UnicodeString aURL);
void __fastcall Get(const UnicodeString aURL, TStream * const aResponseContent);
void __fastcall PostAsync(const UnicodeString aURL, TStream * const aSource, long long aCorrelationId = 0);
UnicodeString __fastcall Post(const UnicodeString aURL, TStream * const aSource);
void __fastcall Post(const UnicodeString aURL, TStream * const aSource, TStream * const aResponseContent);
void __fastcall PutAsync(const UnicodeString aURL, TStream * const aSource);
UnicodeString __fastcall Put(const UnicodeString aURL, TStream * const aSource);
void __fastcall Put(const UnicodeString aURL, TStream * const aSource, TStream * const aResponseContent);
void __fastcall PatchAsync(const UnicodeString aURL, TStream * const aSource);
UnicodeString __fastcall Patch(const UnicodeString aURL, TStream * const aSource);
void __fastcall Patch(const UnicodeString aURL, TStream * const aSource, TStream * const aResponseContent);
void __fastcall QueryAsync(const UnicodeString aURL, TStream * const aSource);
UnicodeString __fastcall Query(const UnicodeString aURL, TStream * const aSource);
void __fastcall Query(const UnicodeString aURL, TStream * const aSource, TStream * const aResponseContent);
void __fastcall TraceAsync(const UnicodeString aURL);
UnicodeString __fastcall Trace(const UnicodeString aURL);
void __fastcall Trace(const UnicodeString aURL, TStream * const aResponseContent);
void __fastcall Head(const UnicodeString aURL);
void __fastcall Ping();
void __fastcall Close(Th2ErrorCodes aCode = h2erNO_ERROR, const UnicodeString aDescription = '');
void __fastcall Disconnect();
IsgcFuture<string> __fastcall GetFuture(const UnicodeString aURL);
IsgcFuture<string> __fastcall PostFuture(const UnicodeString aURL, TStream * aData);
void __fastcall AddCommand(const TsgcTCPCommands aCommand);
void __fastcall AddBytes(const TIdBytes ABytes);
void __fastcall BeforeDestruction();
bool __fastcall Connect(const int aTimeout = 10000);
bool __fastcall Disconnect(const int aTimeout = 10000);
void __fastcall QueueClear();
```

| Methods | Description |
| --- | --- |
| `ConnectAsync` | Opens the HTTP/2 session and sends a non-blocking GET; the response is routed to OnHTTP2Response. |
| `Connect` | Establishes the HTTP/2 session and performs a blocking GET to the supplied URL. |
| `DeleteAsync` | Sends a non-blocking HTTP/2 DELETE; the server reply is delivered on OnHTTP2Response. |
| `Delete` | Performs a synchronous HTTP/2 DELETE to remove the resource identified by the URL. |
| `OptionsAsync` | Sends a non-blocking HTTP/2 OPTIONS request; the reply is delivered on OnHTTP2Response. |
| `Options` | Performs a synchronous HTTP/2 OPTIONS request to discover the communication options of a resource. |
| `Get` | Performs a synchronous HTTP/2 GET and blocks until the full response has been received. |
| `PostAsync` | Sends a non-blocking HTTP/2 POST; the response arrives later via the OnHTTP2Response event. |
| `Post` | Performs a synchronous HTTP/2 POST, uploading a stream and blocking until the response is received. |
| `PutAsync` | Sends a non-blocking HTTP/2 PUT; the server's reply is delivered on OnHTTP2Response. |
| `Put` | Performs a synchronous HTTP/2 PUT, replacing the resource at the URL with the uploaded content. |
| `PatchAsync` | Sends a non-blocking HTTP/2 PATCH; the reply is delivered asynchronously on OnHTTP2Response. |
| `Patch` | Performs a synchronous HTTP/2 PATCH, applying a partial modification to the target resource. |
| `TraceAsync` | Sends a non-blocking HTTP/2 TRACE request; the echoed payload arrives on OnHTTP2Response. |
| `Trace` | Performs a synchronous HTTP/2 TRACE request used to debug the request path between client and server. |
| `Head` | Performs a synchronous HTTP/2 HEAD request, returning only the response headers without any body. |
| `Ping` | Sends an HTTP/2 PING frame to the server to verify connectivity and measure latency. |
| `Close` | Performs a graceful HTTP/2 shutdown by sending a GOAWAY frame to the server. |
| `Disconnect` | Immediately closes the underlying TCP/TLS socket without sending a GOAWAY frame. |
| `GetFuture` | Runs an HTTP/2 GET on a background thread and returns a future that resolves to the response body. |
| `PostFuture` | Runs an HTTP/2 POST on a background thread and returns a future that resolves to the response body. |

## Method details

### ConnectAsync

Opens the HTTP/2 session and sends a non-blocking GET; the response is routed to OnHTTP2Response.

```pascal
procedure ConnectAsync(const aURL: string);
```

```cpp
void __fastcall ConnectAsync(const UnicodeString aURL);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aURL` | `const string` | Absolute URL used for the initial GET request. The scheme determines whether the transport is TLS-encrypted (h2) or cleartext (h2c). |

**Remarks**

Unlike `Connect`, this variant returns immediately after dispatching the request. The response body and headers are delivered asynchronously through the `OnHTTP2Response` event, keeping the calling thread free to issue additional requests on the same multiplexed session.

**Example**

```pascal
oClient.OnHTTP2Response := OnHTTP2ResponseEvent;
oClient.ConnectAsync('https://api.example.com/status');
```

### Connect

Establishes the HTTP/2 session and performs a blocking GET to the supplied URL.

```pascal
function Connect(const aURL: string): string;
procedure Connect(Const aURL: string; const aResponseContent: TStream);
function Connect(const aTimeout: Integer = 10000): Boolean;
```

```cpp
UnicodeString __fastcall Connect(const UnicodeString aURL);
void __fastcall Connect(const UnicodeString aURL, TStream * const aResponseContent);
bool __fastcall Connect(const int aTimeout = 10000);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aURL` | `const string` | Absolute URL of the target resource. The scheme (https / http) selects between TLS-secured h2 and cleartext h2c. |
| `aResponseContent` | `const TStream` | Caller-supplied stream that receives the response body; the position is advanced as bytes are written. Useful for large payloads or direct file output. |

**Returns:** Response body received from the server decoded as a string. (`string`)

**Remarks**

This overload opens the TCP/TLS transport, performs the ALPN/Upgrade negotiation, issues the initial GET request and returns once the entire response has been read. Use it when you need the full payload in memory as a string.

This streaming overload behaves identically to the string-returning variant but writes the response directly to the supplied `TStream`, avoiding intermediate string allocation. Prefer it when the response does not need to be held in memory.

**Example**

```pascal
vResponse := oClient.Connect('https://api.example.com/status');
```

```pascal
oStream := TFileStream.Create('out.bin', fmCreate);
try
  oClient.Connect('https://api.example.com/download', oStream);
finally
  oStream.Free;
end;
```

### DeleteAsync

Sends a non-blocking HTTP/2 DELETE; the server reply is delivered on OnHTTP2Response.

```pascal
procedure DeleteAsync(const aURL: string);
```

```cpp
void __fastcall DeleteAsync(const UnicodeString aURL);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aURL` | `const string` | Absolute URL of the resource to delete on the server. |

**Remarks**

Non-blocking variant of `Delete`. Returns immediately after scheduling the HEADERS frame; the outcome (usually `204 No Content`) is reported asynchronously through `OnHTTP2Response`. Ideal when removing many resources in parallel over the same multiplexed session.

**Example**

```pascal
oClient.OnHTTP2Response := OnHTTP2ResponseEvent;
oClient.DeleteAsync('https://api.example.com/users/42');
```

### Delete

Performs a synchronous HTTP/2 DELETE to remove the resource identified by the URL.

```pascal
function Delete(const aURL: string): string;
procedure Delete(Const aURL: string; const aResponseContent: TStream);
```

```cpp
UnicodeString __fastcall Delete(const UnicodeString aURL);
void __fastcall Delete(const UnicodeString aURL, TStream * const aResponseContent);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aURL` | `const string` | Absolute URL of the resource to delete on the server. |
| `aResponseContent` | `const TStream` | Stream that collects the server's response body verbatim. |

**Returns:** Response body (often a JSON status document) decoded as a string. (`string`)

**Remarks**

DELETE requests typically carry no body. A successful call usually returns `204 No Content` with an empty string, or `200 OK` with a confirmation document depending on the server.

Stream-based variant that captures the response into a caller-supplied `TStream`. Choose this overload when the deletion response may be large or needs to be persisted directly to disk.

**Example**

```pascal
vResponse := oClient.Delete('https://api.example.com/users/42');
```

```pascal
oOut := TMemoryStream.Create;
try
  oClient.Delete('https://api.example.com/users/42', oOut);
finally
  oOut.Free;
end;
```

### OptionsAsync

Sends a non-blocking HTTP/2 OPTIONS request; the reply is delivered on OnHTTP2Response.

```pascal
procedure OptionsAsync(const aURL: string);
```

```cpp
void __fastcall OptionsAsync(const UnicodeString aURL);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aURL` | `const string` | Absolute URL of the resource whose supported methods should be probed, or `*` to query the server as a whole. |

**Remarks**

Non-blocking variant of `Options`. Dispatches the request and returns instantly; the allowed-methods header and any CORS information arrive through `OnHTTP2Response`. Often used by long-lived UI clients that discover API capabilities on startup.

**Example**

```pascal
oClient.OnHTTP2Response := OnHTTP2ResponseEvent;
oClient.OptionsAsync('https://api.example.com/v1/users');
```

### Options

Performs a synchronous HTTP/2 OPTIONS request to discover the communication options of a resource.

```pascal
function Options(const aURL: string): string;
procedure Options(Const aURL: string; const aResponseContent: TStream);
```

```cpp
UnicodeString __fastcall Options(const UnicodeString aURL);
void __fastcall Options(const UnicodeString aURL, TStream * const aResponseContent);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aURL` | `const string` | Absolute URL of the resource whose capabilities are being queried, or `*` to query the server as a whole. |
| `aResponseContent` | `const TStream` | Caller-owned stream that receives the response body, if the server returns any. |

**Returns:** Response body returned by the server as a string; the useful information is usually in the response headers. (`string`)

**Remarks**

OPTIONS is commonly used by browsers for CORS preflight and by clients to probe which methods are accepted. Inspect `Request.Headers` after the call to read the `allow`, `access-control-allow-*` and related headers.

Stream-based variant of OPTIONS. Use it when the response payload should be routed to an arbitrary `TStream` rather than materialised as a string.

**Example**

```pascal
vResponse := oClient.Options('https://api.example.com/v1/users');
```

```pascal
oOut := TMemoryStream.Create;
try
  oClient.Options('https://api.example.com/v1/users', oOut);
finally
  oOut.Free;
end;
```

### Get

Performs a synchronous HTTP/2 GET and blocks until the full response has been received.

```pascal
function Get(const aURL: string): string;
procedure Get(Const aURL: string; const aResponseContent: TStream);
```

```cpp
UnicodeString __fastcall Get(const UnicodeString aURL);
void __fastcall Get(const UnicodeString aURL, TStream * const aResponseContent);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aURL` | `const string` | Absolute URL of the resource to fetch. Query-string parameters should already be encoded. |
| `aResponseContent` | `const TStream` | Caller-owned stream that receives the raw response bytes as they arrive. |

**Returns:** Response body received from the server decoded as a string. (`string`)

**Remarks**

Use this overload when the response is textual (HTML, JSON, XML) and fits comfortably in memory. The method blocks until all DATA frames have been received and returns the concatenated body.

Stream-oriented variant intended for binary downloads or large payloads where holding the body as a string is undesirable. The response is written sequentially into `aResponseContent` (for example a `TFileStream`).

**Example**

```pascal
vJSON := oClient.Get('https://api.example.com/v1/users');
```

```pascal
oStream := TFileStream.Create('image.png', fmCreate);
try
  oClient.Get('https://api.example.com/image.png', oStream);
finally
  oStream.Free;
end;
```

### PostAsync

Sends a non-blocking HTTP/2 POST; the response arrives later via the OnHTTP2Response event.

```pascal
procedure PostAsync(const aURL: string; const aSource: TStream; aCorrelationId: Int64 = 0);
```

```cpp
void __fastcall PostAsync(const UnicodeString aURL, TStream * const aSource, long long aCorrelationId = 0);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aURL` | `const string` | Absolute URL that will receive the POST request. |
| `aSource` | `const TStream` | Stream supplying the request body to upload. It is consumed as the frame is written and may be freed once this method returns. |

**Remarks**

Returns immediately after the request has been scheduled on the HTTP/2 session. Because HTTP/2 multiplexes many streams over a single connection, several async calls may be in flight at once; assign an `OnHTTP2Response` handler before invoking this method to collect the replies.

**Example**

```pascal
oClient.OnHTTP2Response := OnHTTP2ResponseEvent;
oBody := TStringStream.Create('{"name":"John"}');
try
  oClient.Request.ContentType := 'application/json';
  oClient.PostAsync('https://api.example.com/users', oBody);
finally
  oBody.Free;
end;
```

### Post

Performs a synchronous HTTP/2 POST, uploading a stream and blocking until the response is received.

```pascal
function Post(const aURL: string; const aSource: TStream): string;
procedure Post(const aURL: string; const aSource: TStream; const aResponseContent: TStream);
```

```cpp
UnicodeString __fastcall Post(const UnicodeString aURL, TStream * const aSource);
void __fastcall Post(const UnicodeString aURL, TStream * const aSource, TStream * const aResponseContent);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aURL` | `const string` | Absolute URL that will receive the POST request. |
| `aSource` | `const TStream` | Stream containing the request body to upload. Its `Size` sets the `content-length` pseudo-header. |
| `aResponseContent` | `const TStream` | Stream that will receive the server's raw response bytes; useful for binary or large replies. |

**Returns:** Response body received from the server decoded as a string. (`string`)

**Remarks**

Use this overload for textual exchanges such as JSON or form data where the full response can be returned as a string. Configure `Request.ContentType` before calling to advertise the body's media type.

Fully stream-based variant: both the request payload and the server response are handled through `TStream` instances, avoiding the overhead of a string conversion on either side. Prefer this overload for file uploads that return binary payloads.

**Example**

```pascal
oBody := TStringStream.Create('{"name":"John"}');
try
  oClient.Request.ContentType := 'application/json';
  vResponse := oClient.Post('https://api.example.com/users', oBody);
finally
  oBody.Free;
end;
```

```pascal
oIn := TFileStream.Create('upload.bin', fmOpenRead);
oOut := TMemoryStream.Create;
try
  oClient.Post('https://api.example.com/upload', oIn, oOut);
finally
  oOut.Free;
  oIn.Free;
end;
```

### PutAsync

Sends a non-blocking HTTP/2 PUT; the server's reply is delivered on OnHTTP2Response.

```pascal
procedure PutAsync(const aURL: string; const aSource: TStream);
```

```cpp
void __fastcall PutAsync(const UnicodeString aURL, TStream * const aSource);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aURL` | `const string` | Absolute URL identifying the resource that will be created or replaced. |
| `aSource` | `const TStream` | Stream supplying the full representation of the resource to store. |

**Remarks**

Non-blocking variant of `Put`. The call returns as soon as the stream has been serialised into HTTP/2 DATA frames; confirmation (status code, headers and body) is handed back later on `OnHTTP2Response`. Useful in UI-driven code paths that must not freeze.

**Example**

```pascal
oClient.OnHTTP2Response := OnHTTP2ResponseEvent;
oBody := TStringStream.Create('{"status":"active"}');
try
  oClient.Request.ContentType := 'application/json';
  oClient.PutAsync('https://api.example.com/users/42', oBody);
finally
  oBody.Free;
end;
```

### Put

Performs a synchronous HTTP/2 PUT, replacing the resource at the URL with the uploaded content.

```pascal
function Put(const aURL: string; const aSource: TStream): string;
procedure Put(const aURL: string; const aSource: TStream; const aResponseContent: TStream);
```

```cpp
UnicodeString __fastcall Put(const UnicodeString aURL, TStream * const aSource);
void __fastcall Put(const UnicodeString aURL, TStream * const aSource, TStream * const aResponseContent);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aURL` | `const string` | Absolute URL identifying the resource that will be created or replaced. |
| `aSource` | `const TStream` | Stream supplying the full representation of the resource to store. |
| `aResponseContent` | `const TStream` | Stream that captures the raw response body from the server. |

**Returns:** Response body received from the server decoded as a string. (`string`)

**Remarks**

PUT is idempotent: calling it repeatedly with the same body yields the same resource state on the server. This overload is suited to JSON / text payloads whose textual response can be consumed as a string.

Stream-to-stream variant recommended for binary resource uploads, such as image or file replacements, where both the request and the response are best handled without string conversion.

**Example**

```pascal
oBody := TStringStream.Create('{"status":"active"}');
try
  oClient.Request.ContentType := 'application/json';
  vResponse := oClient.Put('https://api.example.com/users/42', oBody);
finally
  oBody.Free;
end;
```

```pascal
oIn := TFileStream.Create('avatar.png', fmOpenRead);
oOut := TMemoryStream.Create;
try
  oClient.Put('https://api.example.com/users/42/avatar', oIn, oOut);
finally
  oOut.Free;
  oIn.Free;
end;
```

### PatchAsync

Sends a non-blocking HTTP/2 PATCH; the reply is delivered asynchronously on OnHTTP2Response.

```pascal
procedure PatchAsync(const aURL: string; const aSource: TStream);
```

```cpp
void __fastcall PatchAsync(const UnicodeString aURL, TStream * const aSource);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aURL` | `const string` | Absolute URL of the resource to be partially updated. |
| `aSource` | `const TStream` | Stream holding the patch document (for example a JSON Patch or JSON Merge Patch body). |

**Remarks**

Non-blocking variant of `Patch`. Queues the request for delivery and returns immediately; the server response reaches the application via `OnHTTP2Response`. Remember to set `Request.ContentType` to a valid patch media type before the call.

**Example**

```pascal
oClient.OnHTTP2Response := OnHTTP2ResponseEvent;
oBody := TStringStream.Create('{"email":"new@example.com"}');
try
  oClient.Request.ContentType := 'application/merge-patch+json';
  oClient.PatchAsync('https://api.example.com/users/42', oBody);
finally
  oBody.Free;
end;
```

### Patch

Performs a synchronous HTTP/2 PATCH, applying a partial modification to the target resource.

```pascal
function Patch(const aURL: string; const aSource: TStream): string;
procedure Patch(const aURL: string; const aSource: TStream; const aResponseContent: TStream);
```

```cpp
UnicodeString __fastcall Patch(const UnicodeString aURL, TStream * const aSource);
void __fastcall Patch(const UnicodeString aURL, TStream * const aSource, TStream * const aResponseContent);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aURL` | `const string` | Absolute URL of the resource to be partially updated. |
| `aSource` | `const TStream` | Stream holding the patch document (for example a JSON Patch or JSON Merge Patch body). |
| `aResponseContent` | `const TStream` | Stream that captures the raw response from the server. |

**Returns:** Response body returned by the server decoded as a string. (`string`)

**Remarks**

Unlike PUT, PATCH sends only the fields that should change. Ensure `Request.ContentType` matches the patch format expected by the server (e.g. `application/json-patch+json` or `application/merge-patch+json`).

Fully streamed variant. Suitable when the patch document or the response representation is large enough that a string round-trip would be wasteful.

**Example**

```pascal
oBody := TStringStream.Create('{"email":"new@example.com"}');
try
  oClient.Request.ContentType := 'application/merge-patch+json';
  vResponse := oClient.Patch('https://api.example.com/users/42', oBody);
finally
  oBody.Free;
end;
```

```pascal
oIn := TFileStream.Create('patch.json', fmOpenRead);
oOut := TMemoryStream.Create;
try
  oClient.Patch('https://api.example.com/users/42', oIn, oOut);
finally
  oOut.Free;
  oIn.Free;
end;
```

### TraceAsync

Sends a non-blocking HTTP/2 TRACE request; the echoed payload arrives on OnHTTP2Response.

```pascal
procedure TraceAsync(const aURL: string);
```

```cpp
void __fastcall TraceAsync(const UnicodeString aURL);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aURL` | `const string` | Absolute URL to target. The request headers seen by the origin server (after traversing any proxies) will be echoed back. |

**Remarks**

Non-blocking variant of `Trace`. Useful when several TRACE probes are fired against different endpoints without blocking the caller; each reply surfaces through `OnHTTP2Response`. Remember that many servers reject TRACE for security reasons.

**Example**

```pascal
oClient.OnHTTP2Response := OnHTTP2ResponseEvent;
oClient.TraceAsync('https://api.example.com/diag');
```

### Trace

Performs a synchronous HTTP/2 TRACE request used to debug the request path between client and server.

```pascal
function Trace(Const aURL: string): string;
procedure Trace(Const aURL: string; const aResponseContent: TStream);
```

```cpp
UnicodeString __fastcall Trace(const UnicodeString aURL);
void __fastcall Trace(const UnicodeString aURL, TStream * const aResponseContent);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aURL` | `const string` | Absolute URL to target. The request headers (potentially modified by proxies in the path) will be echoed back by the origin server. |
| `aResponseContent` | `const TStream` | Stream that captures the echoed `message/http` response body. |

**Returns:** Response body containing the echoed request, as a `message/http` document. (`string`)

**Remarks**

TRACE performs a message loop-back test: the server replies with the exact request line and headers it received, making it useful for diagnosing which proxies or gateways alter traffic. Many servers disable TRACE for security reasons, so be prepared to receive `405 Method Not Allowed`.

Stream-based overload. Convenient when the echoed request is long (for example when many proxy `via` headers have been added) and you prefer to persist it to disk or a memory buffer for later analysis.

**Example**

```pascal
vEcho := oClient.Trace('https://api.example.com/diag');
```

```pascal
oOut := TFileStream.Create('trace.log', fmCreate);
try
  oClient.Trace('https://api.example.com/diag', oOut);
finally
  oOut.Free;
end;
```

### Head

Performs a synchronous HTTP/2 HEAD request, returning only the response headers without any body.

```pascal
procedure Head(const aURL: string);
```

```cpp
void __fastcall Head(const UnicodeString aURL);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aURL` | `const string` | Absolute URL whose metadata (status, length, content type, cache validators) should be retrieved. |

**Remarks**

HEAD is identical to GET except that the server must not return a message body. It is useful for checking resource existence, reading `content-length` or `last-modified`, or validating cache entries without paying the cost of the full download. The response headers become available on `Request.Headers` once the call returns.

**Example**

```pascal
oClient.Head('https://api.example.com/download/large.bin');
vSize := oClient.Request.Headers.Values['content-length'];
```

### Ping

Sends an HTTP/2 PING frame to the server to verify connectivity and measure latency.

```pascal
procedure Ping;
```

```cpp
void __fastcall Ping();
```

**Remarks**

The HTTP/2 PING frame carries an 8-byte opaque payload that the peer must echo back with the ACK flag set. It is independent from the stream layer, so it can be issued at any time — even while multiplexed requests are in flight — and is typically used as a keep-alive or RTT probe alongside the `HeartBeat` property.

**Example**

```pascal
oClient.Ping;
```

### Close

Performs a graceful HTTP/2 shutdown by sending a GOAWAY frame to the server.

```pascal
procedure Close(aCode: Th2ErrorCodes = h2erNO_ERROR; const aDescription: String = '');
```

```cpp
void __fastcall Close(Th2ErrorCodes aCode = h2erNO_ERROR, const UnicodeString aDescription = '');
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aCode` | `Th2ErrorCodes` | HTTP/2 error code written into the GOAWAY frame. Defaults to h2erNO_ERROR to signal a clean shutdown. |
| `aDescription` | `const String` | Optional debug text copied into the Additional Debug Data field of the GOAWAY frame; pass an empty string when no reason is required. |

**Remarks**

Unlike `Disconnect`, `Close` notifies the peer with a GOAWAY frame so already-opened streams can finish before the transport is torn down. Call it when you want to release the HTTP/2 session cleanly while honouring in-flight requests.

**Example**

```pascal
oClient.Close(h2erNO_ERROR, 'client shutting down');
```

### Disconnect

Immediately closes the underlying TCP/TLS socket without sending a GOAWAY frame.

```pascal
procedure Disconnect;
function Disconnect(const aTimeout: Integer = 10000): Boolean;
```

```cpp
void __fastcall Disconnect();
bool __fastcall Disconnect(const int aTimeout = 10000);
```

**Remarks**

This is an abrupt shutdown: any in-flight streams are aborted and pending writes are discarded. When a clean notification to the peer is required, call `Close` first so a GOAWAY frame is sent, and only then tear down the transport with `Disconnect`. Fires `OnHTTP2Disconnect`.

**Example**

```pascal
oClient.Disconnect;
```

### GetFuture

Runs an HTTP/2 GET on a background thread and returns a future that resolves to the response body.

```pascal
function GetFuture(const aURL: string): IsgcFuture<string>;
```

```cpp
IsgcFuture<string> __fastcall GetFuture(const UnicodeString aURL);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aURL` | `const string` | Absolute URL of the resource to retrieve. |

**Returns:** An `IsgcFuture<string>` that resolves to the response body. Call `Await` to block until the response arrives, `ThenProc` to consume the body in a continuation, `OnError` to handle failures, and `Cancel` to abort the request.

**Remarks**

GetFuture is the future-style counterpart of the synchronous Get: the request runs on a background thread and the method returns immediately, so the calling thread is never blocked. Unlike ConnectAsync and the other Async verbs, no event handler is required: the response is delivered through the returned future. Calling `Cancel` disconnects the client, so a request still waiting for its response is aborted instead of running to completion; an aborted or failed request rejects the future with an exception delivered to `OnError` (or re-raised by `Await`). Requires Delphi 2010 or later (and C++Builder 2010 or later); it is not available in the .NET edition.

**Example**

```pascal
oClient.GetFuture('https://www.esegece.com')
  .ThenProc(procedure(const aBody: string)
    begin
      WriteLn(aBody);
    end)
  .OnError(procedure(E: Exception)
    begin
      WriteLn('Request failed: ' + E.Message);
    end);
```

### PostFuture

Runs an HTTP/2 POST on a background thread and returns a future that resolves to the response body.

```pascal
function PostFuture(const aURL: string; aData: TStream): IsgcFuture<string>;
```

```cpp
IsgcFuture<string> __fastcall PostFuture(const UnicodeString aURL, TStream * aData);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aURL` | `const string` | Absolute URL that will receive the POST request. |
| `aData` | `TStream` | Stream supplying the request body. Keep the stream alive until the future completes; it is read from the background thread while the request is sent. |

**Returns:** An `IsgcFuture<string>` that resolves to the response body. Call `Await` to block until the response arrives, `ThenProc` to consume the body in a continuation, `OnError` to handle failures, and `Cancel` to abort the request.

**Remarks**

PostFuture is the future-style counterpart of the synchronous Post: the request runs on a background thread and the method returns immediately, so the calling thread is never blocked. Unlike PostAsync, no event handler is required: the response is delivered through the returned future. Calling `Cancel` disconnects the client, so a request still waiting for its response is aborted instead of running to completion; an aborted or failed request rejects the future with an exception delivered to `OnError` (or re-raised by `Await`). Requires Delphi 2010 or later (and C++Builder 2010 or later); it is not available in the .NET edition.

**Example**

```pascal
oBody := TStringStream.Create('{"name":"John"}');
oClient.Request.ContentType := 'application/json';
oFuture := oClient.PostFuture('https://api.example.com/users', oBody);
try
  WriteLn(oFuture.Await);
finally
  oBody.Free;
end;
```

