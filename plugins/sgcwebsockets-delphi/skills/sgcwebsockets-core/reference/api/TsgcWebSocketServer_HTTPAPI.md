# TsgcWebSocketServer_HTTPAPI

unit: sgcWebSocket
Edition: Enterprise

Add `sgcWebSocket` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Overview

The HTTP Server API enables applications to communicate over HTTP without using Microsoft Internet Information Server (IIS).

The HTTP Server API enables applications to communicate over HTTP without using Microsoft Internet Information Server (IIS). Applications can register to receive HTTP requests for particular URLs, receive WebSocket requests, and send WebSocket responses. The HTTP Server API includes SSL support so that applications can exchange data over secure HTTP connections without IIS. It is also designed to work with I/O completion ports.

The server supports the following protocols:

- WebSockets (Requires Windows 8 or later)
- HTTP 1.1
- HTTP/2 (Requires Windows 2016+ or Windows 10+).

By default, this component requires that your application run as Administrator mode, for URL registration. **If the URL has already been registered using an external tool like netsh, you can run without Admin rights, disable the property BindingOptions.ConfigureSSLCertificate to allow starting the application without admin rights.**

Set FastMM4/FastMM5 as the first unit of your project.

Follow the steps below to configure this component:

**1.** Drop a TsgcWebSocketServer_HTTPAPI component in the form

**2.** Define the listening address and port:

```pascal
    Server.Host := '127.0.0.1';
    Server.Port := 80;
```

```cpp
    Server->Host = "127.0.0.1";
    Server->Port = 80;
```

**3.** Set Specifications allowed, by default, all specifications are allowed.

**RFC6455:** is standard and recommended WebSocket specification.

**Hixie76:** it's a draft and it's only recommended to establish Hixie76 connections if you want to provide support to old browsers like Safari 4.2

**5.** Create a procedure and set property Active = true

### URL Reservation

The HTTP.SYS server uses URL reservation to assign which URL endpoints will be used by the HTTP.SYS server.

Basic URL Reservation

This is the most easy simple mode to configure the Server, basically you only set the Host and Port that the HTTP.SYS server will handle.

Example: if your server runs on the IP 127.0.0.1 and Port 80, just set the following properties

```pascal
    Server.Host := '127.0.0.1';
    Server.Port := 80;
```

```cpp
    Server->Host = "127.0.0.1";
    Server->Port = 80;
```

If the server runs in more than one IP and you want bind to multiple IPS, use the **NewBinding** Method. First clear the Host and Bindings property and then use the NewBinding method to define all Server Bindings.

```pascal
    Server.Host := '';
    Server.Bindings.Clear;
    Server.Bindings.NewBinding('127.0.0.1', 80, '');
    Server.Bindings.NewBinding('80.50.55.11', 80, '');
```

```cpp
    Server->Host = "";
    Server->Bindings->Clear;
    Server->Bindings->NewBinding("127.0.0.1", 80, "");
    Server->Bindings->NewBinding("80.50.55.11", 80, "");
```

If the server requires SSL connections, do the following to define the Host and Port which will be used to handle SSL connections.

```pascal
    Server.Host := '127.0.0.1';
    Server.Port := 443;
    Server.SSL := True;
    Server.SSLOptions.Hash := 'CERTIFICATE_HASH';
```

```cpp
    Server->Host = "127.0.0.1";
    Server->Port = 443;
    Server->SSL = true;
    Server->SSLOptions->Hash = "CERTIFICATE_HASH";
```

If the server requires SSL connections with multiple IP Addresses, first clear the Host and Bindings property and the register the new Bindings.

```pascal
    Server.Host := '';
    Server.Bindings.Clear;
    Server.Bindings.NewBinding('127.0.0.1', 443, '', true, 'CERTIFICATE_HASH1');
    Server.Bindings.NewBinding('80.50.55.11', 443, '', true, 'CERTIFICATE_HASH2');
```

```cpp
    Server->Host = '';
    Server->Bindings->Clear;
    Server->Bindings->NewBinding("127.0.0.1", 443, "", true, "CERTIFICATE_HASH1");
    Server->Bindings->NewBinding("80.50.55.11", 443, "", true, "CERTIFICATE_HASH2");
```

## Properties

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `Active: Boolean` | `Boolean` | `__property bool Active;` | Starts or stops the HTTP.sys listener, registering the configured URL with the Windows kernel driver. |
| `Host: string` | `string` | `__property UnicodeString Host;` | Hostname or IP address used to build the URL registered with the http.sys driver. |
| `Port: Integer` | `Integer` | `__property int Port;` | TCP port that, combined with `Host`, forms the URL the http.sys driver reserves for the server. |
| `Authentication: TsgcWSAuthenticationServer_Options` | [TsgcWSAuthenticationServer_Options](../types/TsgcWSAuthenticationServer_Options.md) | `__property TsgcWSAuthenticationServer_Options * Authentication;` | Enables and configures user/password authentication for incoming WebSocket and HTTP requests. |
| `HeartBeat: TsgcWSHeartBeat_Options` | [TsgcWSHeartBeat_Options](../types/TsgcWSHeartBeat_Options.md) | `__property TsgcWSHeartBeat_Options * HeartBeat;` | Sends periodic ping frames to keep idle WebSocket connections alive and detect dead peers. |
| `Extensions: TsgcWSExtensions` | [TsgcWSExtensions](../types/TsgcWSExtensions.md) | `__property TsgcWSExtensions * Extensions;` | Configures WebSocket protocol extensions such as per-message deflate compression. |
| `Options: TsgcWSOptionsServer` | [TsgcWSOptionsServer](../types/TsgcWSOptionsServer.md) | `__property TsgcWSOptionsServer * Options;` | Bundles miscellaneous server behaviour flags: fragment handling, write timeouts, HTTP test pages and UTF-8 validation. |
| `QueueOptions: TsgcWSQueueServer_Options` | [TsgcWSQueueServer_Options](../types/TsgcWSQueueServer_Options.md) | `__property TsgcWSQueueServer_Options * QueueOptions;` | Serialises outbound messages through an internal per-connection queue to prevent contention between threads. |
| `SecurityOptions: TsgcWSSecurity_Options` | [TsgcWSSecurity_Options](../types/TsgcWSSecurity_Options.md) | `__property TsgcWSSecurity_Options * SecurityOptions;` | Defines handshake admission rules: allowed origins and RFC 6455 handshake validation. |
| `Specifications: TsgcWSSpecifications` | [TsgcWSSpecifications](../types/TsgcWSSpecifications.md) | `__property TsgcWSSpecifications * Specifications;` | Enables or disables the WebSocket protocol specifications the server will accept. |
| `LogFile: TsgcWSLogFile` | [TsgcWSLogFile](../types/TsgcWSLogFile.md) | `__property TsgcWSLogFile * LogFile;` | Writes every incoming and outgoing socket message to a log file for debugging and auditing. |
| `SSL: Boolean` | `Boolean` | `__property bool SSL;` | Enables TLS/SSL on the http.sys listener so that clients can connect using `wss://` or `https://`. |
| `SSLOptions: TsgcWSSSL_Options_HTTPAPI` | [TsgcWSSSL_Options_HTTPAPI](../types/TsgcWSSSL_Options_HTTPAPI.md) | `__property TsgcWSSSL_Options_HTTPAPI * SSLOptions;` | Identifies the Windows Certificate Store entry that http.sys binds to the listener when SSL is enabled. |
| `WatchDog: TsgcWSWatchDogServer_Options` | [TsgcWSWatchDogServer_Options](../types/TsgcWSWatchDogServer_Options.md) | `__property TsgcWSWatchDogServer_Options * WatchDog;` | Automatically restarts the server after an unexpected shutdown or listener failure. |
| `Timeouts: TsgcWSTimeouts_HTTPAPI` | [TsgcWSTimeouts_HTTPAPI](../types/TsgcWSTimeouts_HTTPAPI.md) | `__property TsgcWSTimeouts_HTTPAPI * Timeouts;` | Overrides the default http.sys request, entity-body, keep-alive and send-rate timeouts. |
| `Asynchronous: Boolean` | `Boolean` | `__property bool Asynchronous;` | Enables fire-and-forget sends: the caller returns immediately and completion is signalled through the `OnAsynchronous` event. |
| `BindingOptions: TsgcWSBindings_Options_HTTPAPI` | [TsgcWSBindings_Options_HTTPAPI](../types/TsgcWSBindings_Options_HTTPAPI.md) | `__property TsgcWSBindings_Options_HTTPAPI * BindingOptions;` | Fine-tunes how URL reservations and SSL certificates are registered with the http.sys driver at start-up. |
| `MaxConnections: Integer` | `Integer` | `__property int MaxConnections;` | Maximum number of concurrent client connections accepted by the http.sys listener (zero means unlimited). |
| `MaxBandwidth: Integer` | `Integer` | `__property int MaxBandwidth;` | Maximum allowed bandwidth in bytes per second across all connections (zero means unlimited). |
| `ThreadPoolSize: Integer` | `Integer` | `__property int ThreadPoolSize;` | Number of worker threads serving the http.sys request queue through IOCP. |
| `ReadBufferSize: Integer` | `Integer` | `__property int ReadBufferSize;` | Size in bytes of the receive buffer allocated per pending overlapped read against the http.sys request queue. |
| `FineTune: TsgcServerHTTPAPI_FineTune` | [TsgcServerHTTPAPI_FineTune](../types/TsgcServerHTTPAPI_FineTune.md) | `__property TsgcServerHTTPAPI_FineTune * FineTune;` | Low-level kernel-mode knobs that shape how http.sys queues, dispatches and completes requests. |
| `HTTPUploadFiles: TsgcHTTPUploadFilesServer` | [TsgcHTTPUploadFilesServer](../types/TsgcHTTPUploadFilesServer.md) | `__property TsgcHTTPUploadFilesServer * HTTPUploadFiles;` | Controls how files uploaded through HTTP POST are buffered (memory or file stream) and saved to disk. |
| `Firewall: TsgcWSFirewall` | [TsgcWSFirewall](../types/TsgcWSFirewall.md) | `__property TsgcWSFirewall * Firewall;` | Assigns a firewall component that filters incoming connections by IP, region or custom rules. |
| `RateLimiter: TsgcWSRateLimiter` | [TsgcWSRateLimiter](../types/TsgcWSRateLimiter.md) | `__property TsgcWSRateLimiter * RateLimiter;` | Assigns a rate-limiter component that caps request and message rates per client or per IP. |
| `APIKeyManager: TsgcWSAPIKeyManager` | [TsgcWSAPIKeyManager](../types/TsgcWSAPIKeyManager.md) | `__property TsgcWSAPIKeyManager * APIKeyManager;` | Optional API-key manager component used to validate incoming API keys before accepting a connection. |
| `Version: String (read-only)` | `String` | `__property UnicodeString Version /* read-only */;` | Read-only string with the sgcWebSockets library version embedded in the binary. |
| `Groups: TsgcWSServerGroups` | [TsgcWSServerGroups](../types/TsgcWSServerGroups.md) | `__property TsgcWSServerGroups * Groups;` |  |
| `WriteTimeoutInterval: Integer` | `Integer` | `__property int WriteTimeoutInterval;` |  |
| `HTTPCompression: TsgcHTTPCompression_Options` | [TsgcHTTPCompression_Options](../types/TsgcHTTPCompression_Options.md) | `__property TsgcHTTPCompression_Options * HTTPCompression;` |  |
| `Bindings: TsgcWSBindings` | [TsgcWSBindings](../types/TsgcWSBindings.md) | `__property TsgcWSBindings * Bindings;` |  |
| `ConnectionsByGUID[const Guid: String]: TsgcWSConnectionServer_Base (read-only)` | [TsgcWSConnectionServer_Base](../types/TsgcWSConnectionServer_Base.md) | `__property TsgcWSConnectionServer_Base * ConnectionsByGUID[const Guid: String] /* read-only */;` |  |
| `Connections[Index: Integer]: TsgcWSConnectionServer_Base (read-only)` | [TsgcWSConnectionServer_Base](../types/TsgcWSConnectionServer_Base.md) | `__property TsgcWSConnectionServer_Base * Connections[Index: Integer] /* read-only */;` |  |
| `Count: Integer (read-only)` | `Integer` | `__property int Count /* read-only */;` |  |
| `MaxMessageSize: Int64` | `Int64` | `__property long long MaxMessageSize;` | Maximum size in bytes of an inbound WebSocket message; protects the server from memory-exhaustion attacks. |
| `FallBack: TsgcWSFallBack_Options` | [TsgcWSFallBack_Options](../types/TsgcWSFallBack_Options.md) | `__property TsgcWSFallBack_Options * FallBack;` |  |
| `Optimizations: TsgcWSOptimization_Options` | [TsgcWSOptimization_Options](../types/TsgcWSOptimization_Options.md) | `__property TsgcWSOptimization_Options * Optimizations;` |  |
| `TCPKeepAlive: TsgcTCPKeepAlive` | [TsgcTCPKeepAlive](../types/TsgcTCPKeepAlive.md) | `__property TsgcTCPKeepAlive * TCPKeepAlive;` |  |
| `QueueMessages: Boolean` | `Boolean` | `__property bool QueueMessages;` |  |
| `LastError: string (read-only)` | `string` | `__property UnicodeString LastError /* read-only */;` |  |

## Events

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `OnStartup: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnStartup;` | Fires after the HTTP API server has started and is ready to accept connections. |
| `OnShutdown: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnShutdown;` | Fires after the HTTP API server has stopped and no more requests are accepted. |
| `OnBeforeBinding: TsgcWSHTTPAPIBeforeBinding` | [TsgcWSHTTPAPIBeforeBinding](../types/TsgcWSHTTPAPIBeforeBinding.md) | `__property TsgcWSHTTPAPIBeforeBinding OnBeforeBinding;` | Fires before the server binds to the configured URL, so the list of bindings can be inspected or customized. |
| `OnConnect: TsgcWSConnectEvent` | [TsgcWSConnectEvent](../types/TsgcWSConnectEvent.md) | `__property TsgcWSConnectEvent OnConnect;` | Fires every time a WebSocket connection is established with a client. |
| `OnMessage: TsgcWSMessageEvent` | [TsgcWSMessageEvent](../types/TsgcWSMessageEvent.md) | `__property TsgcWSMessageEvent OnMessage;` | Fires every time a client sends a text message and it is received by the server. |
| `OnBinary: TsgcWSBinaryEvent` | [TsgcWSBinaryEvent](../types/TsgcWSBinaryEvent.md) | `__property TsgcWSBinaryEvent OnBinary;` | Fires every time a client sends a binary message and it is received by the server. |
| `OnFragmented: TsgcWSFragmentedEvent` | [TsgcWSFragmentedEvent](../types/TsgcWSFragmentedEvent.md) | `__property TsgcWSFragmentedEvent OnFragmented;` | Fires when a fragment of a message is received (only when Options.FragmentedMessages is frgAll or frgOnlyFragmented). |
| `OnDisconnect: TsgcWSDisconnectEvent` | [TsgcWSDisconnectEvent](../types/TsgcWSDisconnectEvent.md) | `__property TsgcWSDisconnectEvent OnDisconnect;` | Fires every time a WebSocket connection with a client is dropped. |
| `OnError: TsgcWSErrorEvent` | [TsgcWSErrorEvent](../types/TsgcWSErrorEvent.md) | `__property TsgcWSErrorEvent OnError;` | Fires whenever a WebSocket protocol error occurs, such as a mal-formed handshake. |
| `OnHandshake: TsgcWSHandshakeEvent` | [TsgcWSHandshakeEvent](../types/TsgcWSHandshakeEvent.md) | `__property TsgcWSHandshakeEvent OnHandshake;` | Fires after the handshake is evaluated on the server side and before the response is sent. |
| `OnException: TsgcExceptionEvent` | [TsgcExceptionEvent](../types/TsgcExceptionEvent.md) | `__property TsgcExceptionEvent OnException;` | Fires whenever an unhandled exception is raised while processing a client connection. |
| `OnAuthentication: TsgcWSAuthenticationEvent` | [TsgcWSAuthenticationEvent](../types/TsgcWSAuthenticationEvent.md) | `__property TsgcWSAuthenticationEvent OnAuthentication;` | Fires when authentication is enabled so the application can check user and password and accept or reject the connection. |
| `OnNegotiateAuthentication: TsgcWSNegotiateAuthenticationEvent` | [TsgcWSNegotiateAuthenticationEvent](../types/TsgcWSNegotiateAuthenticationEvent.md) | `__property TsgcWSNegotiateAuthenticationEvent OnNegotiateAuthentication;` | Fires when a Kerberos or NTLM (Negotiate) exchange completes so the application can accept or reject the authenticated principal. |
| `OnUnknownProtocol: TsgcWSUnknownProtocolEvent` | [TsgcWSUnknownProtocolEvent](../types/TsgcWSUnknownProtocolEvent.md) | `__property TsgcWSUnknownProtocolEvent OnUnknownProtocol;` | Not currently supported by the HTTP API server; declared for API compatibility with TsgcWebSocketServer. |
| `OnAsynchronous: TsgcWSHTTPAPIAsynchronousEvent` | [TsgcWSHTTPAPIAsynchronousEvent](../types/TsgcWSHTTPAPIAsynchronousEvent.md) | `__property TsgcWSHTTPAPIAsynchronousEvent OnAsynchronous;` | Fires when an asynchronous send operation initiated by the HTTP API server has completed. |
| `OnBeforeHeartBeat: TsgcWSOnBeforeHeartBeatEvent` | [TsgcWSOnBeforeHeartBeatEvent](../types/TsgcWSOnBeforeHeartBeatEvent.md) | `__property TsgcWSOnBeforeHeartBeatEvent OnBeforeHeartBeat;` | Fires before each HeartBeat ping so the application can implement a custom keep-alive. |
| `OnBeforeForwardHTTP: TsgcWSHTTPAPIBeforeForwardHTTP` | [TsgcWSHTTPAPIBeforeForwardHTTP](../types/TsgcWSHTTPAPIBeforeForwardHTTP.md) | `__property TsgcWSHTTPAPIBeforeForwardHTTP OnBeforeForwardHTTP;` | Fires before an HTTP request is dispatched so it can be forwarded (reverse-proxied) to another HTTP server. |
| `OnAfterForwardHTTP: TsgcWSHTTPAPIAfterForwardHTTP` | [TsgcWSHTTPAPIAfterForwardHTTP](../types/TsgcWSHTTPAPIAfterForwardHTTP.md) | `__property TsgcWSHTTPAPIAfterForwardHTTP OnAfterForwardHTTP;` | Fires after an HTTP request has been forwarded so the application can inspect the result or an error returned by the upstream server. |
| `OnHTTPRequest: TsgcWSHTTPAPIRequestEvent` | [TsgcWSHTTPAPIRequestEvent](../types/TsgcWSHTTPAPIRequestEvent.md) | `__property TsgcWSHTTPAPIRequestEvent OnHTTPRequest;` | Fires when the server receives an HTTP request so the application can build the response. |
| `OnTCPConnect: TsgcWSHTTPAPITCPConnect` | [TsgcWSHTTPAPITCPConnect](../types/TsgcWSHTTPAPITCPConnect.md) | `__property TsgcWSHTTPAPITCPConnect OnTCPConnect;` | Fires after a client connects at TCP level and before the WebSocket handshake, so the connection can be accepted or rejected. |
| `OnHTTPUploadBeforeSaveFile: TsgcWSHTTPUploadBeforeSaveFileEvent` | [TsgcWSHTTPUploadBeforeSaveFileEvent](../types/TsgcWSHTTPUploadBeforeSaveFileEvent.md) | `__property TsgcWSHTTPUploadBeforeSaveFileEvent OnHTTPUploadBeforeSaveFile;` | Fires before a file extracted from a multipart/form-data upload is saved to disk so the name and path can be customized. |
| `OnHTTPUploadAfterSaveFile: TsgcWSHTTPUploadAfterSaveFileEvent` | [TsgcWSHTTPUploadAfterSaveFileEvent](../types/TsgcWSHTTPUploadAfterSaveFileEvent.md) | `__property TsgcWSHTTPUploadAfterSaveFileEvent OnHTTPUploadAfterSaveFile;` | Fires after a file extracted from a multipart/form-data upload has been saved to disk. |
| `OnHTTPUploadReadInput: TsgcWSHTTPUploadReadInputEvent` | [TsgcWSHTTPUploadReadInputEvent](../types/TsgcWSHTTPUploadReadInputEvent.md) | `__property TsgcWSHTTPUploadReadInputEvent OnHTTPUploadReadInput;` | Fires when the multipart/form-data decoder reads a non-file input field so its value can be captured. |
| `OnHTTPUploadBeforeCreatePostStream: TsgcWSHTTPBeforeCreatePostStream` | [TsgcWSHTTPBeforeCreatePostStream](../types/TsgcWSHTTPBeforeCreatePostStream.md) | `__property TsgcWSHTTPBeforeCreatePostStream OnHTTPUploadBeforeCreatePostStream;` | Fires after the request headers have been read and before the POST stream is created so the upload can be accepted or rejected. |
| `OnSendBufferFull: TsgcWSSendBufferFullEvent` | [TsgcWSSendBufferFullEvent](../types/TsgcWSSendBufferFullEvent.md) | `__property TsgcWSSendBufferFullEvent OnSendBufferFull;` |  |
| `OnQueueDrained: TsgcWSQueueDrainedEvent` | [TsgcWSQueueDrainedEvent](../types/TsgcWSQueueDrainedEvent.md) | `__property TsgcWSQueueDrainedEvent OnQueueDrained;` |  |

## Methods

Delphi

```pascal
function ShareList: TList;
procedure UnShareList;
function LockList:;
procedure UnLockList;
procedure ReloadCertificates;
function LockList: TList<TsgcWSConnection>;
function LockList: TList;
procedure DisconnectAll;
function ShareList: TList<TsgcWSConnection>;
procedure OnServerAuthenticationEvent(Connection: TsgcWSConnection; aUser, aPassword: String; var Authenticated: Boolean);
procedure Start;
procedure Stop;
procedure ReStart;
procedure Broadcast(const aMessage: string; const aChannel: string = ''; const aProtocol: string = ''; const Exclude: String = ''; const Include: String = '');
procedure Broadcast(aStream: TStream; const aChannel: string = ''; const aProtocol: string = ''; const Exclude: String = ''; const Include: String = ''; const aSize: Integer = 0; const aStreaming: TwsStreaming = stmNone);
function WriteData(const aGUID, aMessage: string): Boolean;
function WriteData(const aGUID: String; aStream: TStream; aSize: Integer = 0; const aStreaming: TwsStreaming = stmNone): Boolean;
procedure Ping;
procedure SetNotifyEvents(const Value: TwsNotifyEvent);
procedure RegisterProtocol(aObject: TsgcWSProtocol);
procedure RegisterProtocol(aProtocol: String);
procedure UnRegisterProtocol(aObject: TsgcWSProtocol);
procedure UnRegisterProtocol(aProtocol: String);
function LockList: TList <;
procedure EnterCS;
procedure LeaveCS;
function AssignedCS: Boolean;
procedure BeforeDestruction;
procedure QueueClear;
```

C++Builder

```cpp
TList * __fastcall ShareList();
void __fastcall UnShareList();
void __fastcall LockList();
void __fastcall UnLockList();
void __fastcall ReloadCertificates();
TList<TsgcWSConnection> * __fastcall LockList();
TList * __fastcall LockList();
void __fastcall DisconnectAll();
TList<TsgcWSConnection> * __fastcall ShareList();
void __fastcall OnServerAuthenticationEvent(TsgcWSConnection * Connection, UnicodeString aUser, UnicodeString aPassword, bool &Authenticated);
void __fastcall Start();
void __fastcall Stop();
void __fastcall ReStart();
void __fastcall Broadcast(const UnicodeString aMessage, const UnicodeString aChannel = '', const UnicodeString aProtocol = '', const UnicodeString Exclude = '', const UnicodeString Include = '');
void __fastcall Broadcast(TStream * aStream, const UnicodeString aChannel = '', const UnicodeString aProtocol = '', const UnicodeString Exclude = '', const UnicodeString Include = '', const int aSize = 0, const TwsStreaming aStreaming = stmNone);
bool __fastcall WriteData(const UnicodeString aGUID, const UnicodeString aMessage);
bool __fastcall WriteData(const UnicodeString aGUID, TStream * aStream, int aSize = 0, const TwsStreaming aStreaming = stmNone);
void __fastcall Ping();
void __fastcall SetNotifyEvents(const TwsNotifyEvent Value);
void __fastcall RegisterProtocol(TsgcWSProtocol * aObject);
void __fastcall RegisterProtocol(UnicodeString aProtocol);
void __fastcall UnRegisterProtocol(TsgcWSProtocol * aObject);
void __fastcall UnRegisterProtocol(UnicodeString aProtocol);
TList < * __fastcall LockList();
void __fastcall EnterCS();
void __fastcall LeaveCS();
bool __fastcall AssignedCS();
void __fastcall BeforeDestruction();
void __fastcall QueueClear();
```

| Methods | Description |
| --- | --- |
| `ShareList` | Acquires a shared (read-only) lock on the internal connection list and returns it for concurrent enumeration. |
| `UnShareList` | Releases the shared (read-only) lock previously acquired by ShareList. |
| `ReloadCertificates` | Rebinds the renewed TLS certificate of the HTTP.sys SSL bindings without stopping the server; established connections are not affected. |
| `DisconnectAll` | Disconnects every active WebSocket connection while keeping the HTTP.sys server listening for new connections. |
| `Start` | Starts the HTTP.sys server from a secondary thread so the calling thread is not blocked while URL groups and bindings are registered. |
| `Stop` | Stops the HTTP.sys server from a secondary thread so the calling thread is not blocked while connections are closed and the request queue is released. |
| `ReStart` | Stops and then restarts the HTTP.sys server from a secondary thread, useful after changing bindings, ports or SSL certificates at runtime. |
| `Broadcast` | Sends the same message to all connected clients, optionally filtered by channel, protocol, or connection GUID list. |
| `WriteData` | Sends a message to a single client identified by its connection GUID. |
| `Ping` | Sends a WebSocket ping frame to every connected client. |

## Method details

### ShareList

Acquires a shared (read-only) lock on the internal connection list and returns it for concurrent enumeration.

```pascal
function ShareList: TList;
function ShareList: TList<TsgcWSConnection>;
```

```cpp
TList * __fastcall ShareList();
TList<TsgcWSConnection> * __fastcall ShareList();
```

**Returns:** The live `TList` of `TsgcWSConnection` instances held by the server. The caller must treat the list as read-only and must release the lock by calling UnShareList once finished. (`TList`)

**Remarks**

ShareList acquires the list's internal SRW (Slim Reader/Writer) lock in shared mode, allowing multiple threads to enumerate the connection table at the same time without blocking each other. Use it when you only need to read connection state (iterate, count, look up a GUID) — it is significantly cheaper than LockList, which takes the exclusive writer lock and serialises access. Never add, remove or mutate items while holding the shared lock; upgrade to LockList instead. Every call to ShareList must be paired with exactly one call to UnShareList, ideally inside a `try..finally` block, or the list stays locked and new connections cannot be registered.

**Example**

```pascal
oList := oServer.ShareList;
try
  for i := 0 to oList.Count - 1 do
    DoSomething(TsgcWSConnection(oList[i]));
finally
  oServer.UnShareList;
end;
```

```cpp
oList = oServer->ShareList();
try {
  for (int i = 0; i < oList->Count; i++)
    DoSomething((TsgcWSConnection*)oList->Items[i]);
}
__finally {
  oServer->UnShareList();
}
```

### UnShareList

Releases the shared (read-only) lock previously acquired by ShareList.

```pascal
procedure UnShareList;
```

```cpp
void __fastcall UnShareList();
```

**Remarks**

UnShareList releases the shared SRW lock taken by ShareList so that other readers can finish and writers (new connections, disconnects, LockList) can acquire the exclusive lock again. Every call to ShareList must be paired with exactly one call to UnShareList; place the call in the `finally` branch of a `try..finally` block so the lock is released even when the reader code raises an exception. Calling UnShareList without an outstanding ShareList produces undefined behavior.

**Example**

```pascal
oList := oServer.ShareList;
try
  // read-only iteration
finally
  oServer.UnShareList;
end;
```

```cpp
oList = oServer->ShareList();
try {
  // read-only iteration
}
__finally {
  oServer->UnShareList();
}
```

### ReloadCertificates

Rebinds the renewed TLS certificate of the HTTP.sys SSL bindings without stopping the server; established connections are not affected.

```pascal
procedure ReloadCertificates;
```

```cpp
void __fastcall ReloadCertificates();
```

**Remarks**

Call ReloadCertificates after a certificate renewal (for example an ACME or Let's Encrypt renewal) to install the new certificate without a restart. Assign the new SSLOptions.Hash (and CertStoreName if the certificate lives in another store) and then call ReloadCertificates. It can be called from any thread while the server is active. If the server is not active, or SSL is disabled, the call does nothing. When BindingOptions.ConfigureSSLCertificate is True (the default), ReloadCertificates rebinds the certificate of each SSL binding atomically where Windows supports it. It requires the same administrator rights as starting the server with SSL. Established connections are untouched and new TLS handshakes use the new certificate. If the new certificate cannot be bound an exception is raised and the server keeps serving the previous certificate. When ConfigureSSLCertificate is False the binding is managed outside the component (netsh), so ReloadCertificates raises an exception and the binding must be updated with netsh. In .NET, the http.sys server runs on HttpListener, which cannot rebind the certificate: the binding is always managed with netsh, so while the server is active with https ReloadCertificates raises NotSupportedException and the certificate must be renewed with netsh http update sslcert. See Secure Connections.

**Example**

```pascal
procedure TForm1.RenewCertificate;
begin
  try
    oServer.SSLOptions.Hash := 'A1B2C3D4E5F60718293A4B5C6D7E8F9012345678';
    oServer.ReloadCertificates;
  except
    on E: Exception do
      ShowMessage('Certificate reload failed: ' + E.Message);
  end;
end;
```

```cpp
void __fastcall TForm1::RenewCertificate()
{
  try
  {
    oServer->SSLOptions->Hash = "A1B2C3D4E5F60718293A4B5C6D7E8F9012345678";
    oServer->ReloadCertificates();
  }
  catch (Exception &E)
  {
    ShowMessage("Certificate reload failed: " + E.Message);
  }
}
```

### DisconnectAll

Disconnects every active WebSocket connection while keeping the HTTP.sys server listening for new connections.

```pascal
procedure DisconnectAll;
```

```cpp
void __fastcall DisconnectAll();
```

**Remarks**

DisconnectAll walks the internal connection list under a shared lock and closes each active WebSocket context, dropping the underlying HTTP.sys request without sending a WebSocket Close frame. The server keeps listening for new incoming connections; this method does not stop or unbind the server. OnDisconnect fires once for each client that is closed. The method is invoked automatically when the server stops, but you can call it at any time to forcibly clear the session table (for example after a configuration change or when draining the pool before a ReStart).

**Example**

```pascal
oServer.DisconnectAll;
```

```cpp
oServer->DisconnectAll();
```

### Start

Starts the HTTP.sys server from a secondary thread so the calling thread is not blocked while URL groups and bindings are registered.

```pascal
procedure Start;
```

```cpp
void __fastcall Start();
```

**Remarks**

Start spawns an internal worker thread that sets Active := True, so the caller (typically the main UI thread) returns immediately instead of freezing while HTTP.sys opens the request queue, registers the URL group and configures each binding. The server is not guaranteed to be listening when Start returns; subscribe to OnStartup to be notified once the server is accepting connections. Set Host and Port (or populate Bindings) before calling Start. When `BindingOptions.ConfigureSSLCertificate` is True the process must run with administrator rights because the URL reservation is created on the fly; disable that option when the URL has already been reserved with `netsh` to start without elevation. Use the Active property directly if you prefer a synchronous start that runs on the calling thread.

**Example**

```pascal
oServer := TsgcWebSocketServer_HTTPAPI.Create(nil);
oServer.Host := '127.0.0.1';
oServer.Port := 80;
oServer.Start();
```

```cpp
oServer = new TsgcWebSocketServer_HTTPAPI(NULL);
oServer->Host = "127.0.0.1";
oServer->Port = 80;
oServer->Start();
```

### Stop

Stops the HTTP.sys server from a secondary thread so the calling thread is not blocked while connections are closed and the request queue is released.

```pascal
procedure Stop;
```

```cpp
void __fastcall Stop();
```

**Remarks**

Stop spawns an internal worker thread that sets Active := False, so the caller returns immediately instead of blocking while every active WebSocket connection is torn down. The server calls DisconnectAll internally to drop open clients, removes the registered URL group and closes the HTTP.sys request queue. Subscribe to OnShutdown to be notified once the server has fully stopped and no further requests are accepted. Use the Active property directly if you prefer a synchronous shutdown that runs on the calling thread.

**Example**

```pascal
oServer.Stop();
```

```cpp
oServer->Stop();
```

### ReStart

Stops and then restarts the HTTP.sys server from a secondary thread, useful after changing bindings, ports or SSL certificates at runtime.

```pascal
procedure ReStart;
```

```cpp
void __fastcall ReStart();
```

**Remarks**

ReStart chains a Stop followed by a Start inside an internal worker thread, so the caller is not blocked while connections are closed and URL groups are re-registered. It is the recommended way to apply configuration changes that require the server to re-bind its URLs at runtime, such as changing Host, Port, Bindings or a certificate hash. The OnShutdown event fires once the old listener stops, and OnStartup fires again once the new listener is accepting connections. When changing bindings call `Bindings.Clear` after stopping so the old entries are not reused.

**Example**

```pascal
oServer.Port := 8080;
oServer.ReStart();
```

```cpp
oServer->Port = 8080;
oServer->ReStart();
```

### Broadcast

Sends the same message to all connected clients, optionally filtered by channel, protocol, or connection GUID list.

```pascal
procedure Broadcast(const aMessage: string; const aChannel: string = ''; const aProtocol: string = ''; const Exclude: String = ''; const Include: String = '');
procedure Broadcast(aStream: TStream; const aChannel: string = ''; const aProtocol: string = ''; const Exclude: String = ''; const Include: String = ''; const aSize: Integer = 0; const aStreaming: TwsStreaming = stmNone);
```

```cpp
void __fastcall Broadcast(const UnicodeString aMessage, const UnicodeString aChannel = '', const UnicodeString aProtocol = '', const UnicodeString Exclude = '', const UnicodeString Include = '');
void __fastcall Broadcast(TStream * aStream, const UnicodeString aChannel = '', const UnicodeString aProtocol = '', const UnicodeString Exclude = '', const UnicodeString Include = '', const int aSize = 0, const TwsStreaming aStreaming = stmNone);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aMessage` | `const string` | Text payload delivered to each matching client as a WebSocket text frame. |
| `aChannel` | `const string` | When non-empty, the message is sent only to clients subscribed to the given channel. |
| `aProtocol` | `const string` | When non-empty, the message is sent only to clients using the given WebSocket sub-protocol. |
| `Exclude` | `const String` | Comma-separated list of connection GUIDs that must be skipped by this broadcast. |
| `Include` | `const String` | Comma-separated list of connection GUIDs restricting the broadcast to that subset; ignored when empty. |
| `aStream` | `TStream` | Source stream whose contents are delivered to each matching client as a WebSocket binary frame. The caller remains the owner of the stream. |
| `aSize` | `const Integer` | Optional fragment size in bytes; when greater than zero each client receives the stream split into fragments of this size. Use 0 (the default) to send the whole stream as a single frame. |
| `aStreaming` | `const TwsStreaming` | Streaming mode for fragmented transmission (`stmNone`, `stmStart`, `stmContinue`, `stmFinish`). Defaults to `stmNone`, which sends a complete standalone message. |

**Remarks**

This overload sends a text frame to every active WebSocket connection that matches the supplied filters. Filters are combined with AND semantics: a connection receives the message only when it satisfies every non-empty filter, and is never reached when its GUID appears in `Exclude`. When Asynchronous is enabled the call returns before each HTTP.sys write completes and the OnAsynchronous event reports completion; when disabled the call runs on the caller's thread and returns once the frames are queued for each socket. Per-connection write errors are reported through OnException without aborting the broadcast.

This overload broadcasts the stream contents as a binary frame to every connection that passes the channel, protocol, Include and Exclude filters. The stream is read from its current position; the server does not take ownership, so the caller must keep the stream alive until Broadcast returns (or, when Asynchronous is enabled, until the OnAsynchronous event reports completion). Use `aSize` together with `aStreaming` to stream very large payloads as multiple WebSocket fragments instead of one oversized frame, which is especially useful on HTTP.sys where the kernel buffers the outbound data.

**Example**

```pascal
oServer.Broadcast('Hello From Server');
```

```cpp
oServer->Broadcast("Hello From Server");
```

```pascal
oStream := TMemoryStream.Create;
try
  oStream.LoadFromFile('payload.bin');
  oServer.Broadcast(oStream);
finally
  oStream.Free;
end;
```

```cpp
oStream = new TMemoryStream();
try {
  oStream->LoadFromFile("payload.bin");
  oServer->Broadcast(oStream);
}
__finally {
  delete oStream;
}
```

### WriteData

Sends a message to a single client identified by its connection GUID.

```pascal
function WriteData(const aGUID, aMessage: string): Boolean;
function WriteData(const aGUID: String; aStream: TStream; aSize: Integer = 0; const aStreaming: TwsStreaming = stmNone): Boolean;
```

```cpp
bool __fastcall WriteData(const UnicodeString aGUID, const UnicodeString aMessage);
bool __fastcall WriteData(const UnicodeString aGUID, TStream * aStream, int aSize = 0, const TwsStreaming aStreaming = stmNone);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aGUID` | `const string` | Identifier of the target connection as assigned by the server when the client handshake completed. |
| `aMessage` | `const string` | Text payload to deliver to that client as a WebSocket text frame. |
| `aStream` | `TStream` | Source stream whose contents are sent to the client as a WebSocket binary frame. The caller remains the owner of the stream. |
| `aSize` | `Integer` | Optional fragment size in bytes; when greater than zero the stream is split into multiple fragments of this size. Use 0 (the default) to send the whole stream as a single frame. |
| `aStreaming` | `const TwsStreaming` | Streaming mode for fragmented transmission (`stmNone`, `stmStart`, `stmContinue`, `stmFinish`). Defaults to `stmNone`, which sends a complete standalone message. |

**Returns:** `True` when a connection with the given GUID was located and the frame was handed to its HTTP.sys socket; `False` when no matching active connection exists. (`Boolean`)

**Remarks**

This overload looks up the connection whose GUID matches `aGUID` and sends the text message to that single client. The GUID is the value exposed by `TsgcWSConnection.Guid`, typically captured in OnConnect and stored by the application. When QueueOptions.Text is set to a value other than `qmNone` the frame is queued and dispatched from the connection thread rather than the caller's thread, which prevents locks when several threads send to the same client. When Asynchronous is enabled the method returns before HTTP.sys has finished writing the frame; completion is reported through OnAsynchronous. Use Broadcast to reach every active client in one call.

This overload targets a single client with a binary payload read from the supplied stream. The stream is consumed from its current position and the server does not take ownership, so the caller must keep it alive until WriteData returns (or, when queuing or when Asynchronous is enabled, until the send has actually completed). When QueueOptions.Binary is set to a value other than `qmNone` the frame is queued and dispatched from the connection thread rather than the caller's thread. Use `aSize` together with `aStreaming` when sending very large payloads that should be fragmented across multiple WebSocket frames rather than buffered as one oversized message in HTTP.sys.

**Example**

```pascal
oServer.WriteData('guid', 'My First sgcWebSockets Message!.');
```

```cpp
oServer->WriteData("guid", "My First sgcWebSockets Message!.");
```

```pascal
oStream := TMemoryStream.Create;
try
  oStream.LoadFromFile('payload.bin');
  oServer.WriteData('guid', oStream);
finally
  oStream.Free;
end;
```

```cpp
oStream = new TMemoryStream();
try {
  oStream->LoadFromFile("payload.bin");
  oServer->WriteData("guid", oStream);
}
__finally {
  delete oStream;
}
```

### Ping

Sends a WebSocket ping frame to every connected client.

```pascal
procedure Ping;
```

```cpp
void __fastcall Ping();
```

**Remarks**

Ping iterates the active connection list and sends an empty WebSocket ping frame to each client, returning once the frames are handed to the underlying HTTP.sys sockets. It is a convenient way to keep idle connections alive or to probe liveness manually in addition to the automatic HeartBeat mechanism. When the HeartBeat timeout is configured, the server closes any connection that does not answer within the window; without a timeout the call is fire-and-forget and any pong replies are delivered asynchronously through the standard connection events. Exceptions raised while writing are routed to OnException.

**Example**

```pascal
oServer.Ping;
```

```cpp
oServer->Ping();
```

