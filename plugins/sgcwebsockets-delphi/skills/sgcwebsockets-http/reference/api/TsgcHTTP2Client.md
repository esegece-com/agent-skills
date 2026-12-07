# TsgcHTTP2Client

unit: sgcHTTP
Edition: Enterprise

Add `sgcHTTP` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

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
procedure DeleteAsync(const aURL: string);
function Delete(const aURL: string): string;
procedure OptionsAsync(const aURL: string);
function Options(const aURL: string): string;
procedure GetAsync(const aURL: string);
function Get(const aURL: string): string;
procedure PostAsync(const aURL: string; const aSource: TStream; aCorrelationId: Int64 = 0);
function Post(const aURL: string; const aSource: TStream): string;
procedure PutAsync(const aURL: string; const aSource: TStream);
function Put(const aURL: string; const aSource: TStream): string;
procedure PatchAsync(const aURL: string; const aSource: TStream);
function Patch(const aURL: string; const aSource: TStream): string;
procedure QueryAsync(const aURL: string; const aSource: TStream);
function Query(const aURL: string; const aSource: TStream): string;
procedure TraceAsync(const aURL: string);
function Trace(Const aURL: string): string;
procedure Head(const aURL: string);
procedure Ping;
procedure Close(aCode: Th2ErrorCodes = h2erNO_ERROR; const aDescription: String = '');
procedure Disconnect;
function GetFuture(const aURL: string): IsgcFuture<string>;
function PostFuture(const aURL: string; aData: TStream): IsgcFuture<string>;
procedure AddCommand(const aCommand: TsgcTCPCommands);
procedure AddBytes(const ABytes: TIdBytes);
procedure BeforeDestruction;
procedure QueueClear;
```

C++Builder

```cpp
void __fastcall ConnectAsync(const UnicodeString aURL);
UnicodeString __fastcall Connect(const UnicodeString aURL);
void __fastcall DeleteAsync(const UnicodeString aURL);
UnicodeString __fastcall Delete(const UnicodeString aURL);
void __fastcall OptionsAsync(const UnicodeString aURL);
UnicodeString __fastcall Options(const UnicodeString aURL);
void __fastcall GetAsync(const UnicodeString aURL);
UnicodeString __fastcall Get(const UnicodeString aURL);
void __fastcall PostAsync(const UnicodeString aURL, TStream * const aSource, long long aCorrelationId = 0);
UnicodeString __fastcall Post(const UnicodeString aURL, TStream * const aSource);
void __fastcall PutAsync(const UnicodeString aURL, TStream * const aSource);
UnicodeString __fastcall Put(const UnicodeString aURL, TStream * const aSource);
void __fastcall PatchAsync(const UnicodeString aURL, TStream * const aSource);
UnicodeString __fastcall Patch(const UnicodeString aURL, TStream * const aSource);
void __fastcall QueryAsync(const UnicodeString aURL, TStream * const aSource);
UnicodeString __fastcall Query(const UnicodeString aURL, TStream * const aSource);
void __fastcall TraceAsync(const UnicodeString aURL);
UnicodeString __fastcall Trace(const UnicodeString aURL);
void __fastcall Head(const UnicodeString aURL);
void __fastcall Ping();
void __fastcall Close(Th2ErrorCodes aCode = h2erNO_ERROR, const UnicodeString aDescription = '');
void __fastcall Disconnect();
IsgcFuture<string> __fastcall GetFuture(const UnicodeString aURL);
IsgcFuture<string> __fastcall PostFuture(const UnicodeString aURL, TStream * aData);
void __fastcall AddCommand(const TsgcTCPCommands aCommand);
void __fastcall AddBytes(const TIdBytes ABytes);
void __fastcall BeforeDestruction();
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

