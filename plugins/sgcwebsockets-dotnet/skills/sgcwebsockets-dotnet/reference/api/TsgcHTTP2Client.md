# TsgcHTTP2Client

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets
delphi unit: sgcHTTP

Add `using esegece.sgcWebSockets;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Overview

TsgcHTTP2Client implements Client HTTP/2 Component and can connect to HTTP/2 servers.

TsgcHTTP2Client implements Client HTTP/2 Component and can connect to HTTP/2 servers. Follow the steps below to configure this component:

**1.** Create a new instance of **TsgcHTTP2Client** component.

**2.** Send the request to server and process the response using OnHTTP2Response event. example:

```csharp
    TsgcHTTP2Client oClient = new TsgcHTTP2Client();
    oClient.OnHTTP2Response += OnHTTP2ResponseEvent;
    oClient.Get("https://www.google.com");

    void OnHTTP2ResponseEvent(object Sender,
        TsgcHTTP2ConnectionClient Connection, TsgcHTTP2RequestProperty Request,
    	TsgcHTTP2ResponseProperty Response)
    {
      MessageBox.Show(Response.DataString);
    }
```

## Properties

| Property | Type | Description |
| --- | --- | --- |
| `bool Active { get; set; }` | `bool` | Opens or closes the HTTP/2 connection to the remote server. |
| `TsgcHTTP2_Authentication_Options Authentication { get; set; }` | [TsgcHTTP2_Authentication_Options](../types/TsgcHTTP2_Authentication_Options.md) | Configures the credentials used to authenticate HTTP/2 requests, including OAuth2 and JWT tokens. |
| `int ConnectTimeout { get; set; }` | `int` | Maximum time in milliseconds the client waits for the TCP/TLS connection and HTTP/2 preface to complete. |
| `TsgcHTTP2ConnectionClient HTTP2Connection { get; }` | [TsgcHTTP2ConnectionClient](../types/TsgcHTTP2ConnectionClient.md) | |
| `TsgcWSHTTP2Client_Options HTTP2Options { get; set; }` | [TsgcWSHTTP2Client_Options](../types/TsgcWSHTTP2Client_Options.md) | Client-side tuning options for HTTP/2, including how fragmented DATA frames are delivered to the application. |
| `TsgcTCPHeartBeat_Options HeartBeat { get; set; }` | [TsgcTCPHeartBeat_Options](../types/TsgcTCPHeartBeat_Options.md) | Sends periodic HTTP/2 PING frames to keep the connection alive. |
| `string Host { get; set; }` | `string` | IP address or DNS name of the HTTP/2 server the client will connect to. |
| `TwsIPVersion IPVersion { get; set; }` | [TwsIPVersion](../types/TwsIPVersion.md) | Selects the IP protocol version (IPv4 or IPv6) used for the HTTP/2 TCP connection. |
| `TsgcTCPLogFile LogFile { get; set; }` | [TsgcTCPLogFile](../types/TsgcTCPLogFile.md) | Persists inbound and outbound HTTP/2 frames to a file, useful for wire-level debugging. |
| `TwsNotifyEvent NotifyEvents { get; set; }` | [TwsNotifyEvent](../types/TwsNotifyEvent.md) | Controls how HTTP/2 events are dispatched to the main thread. |
| `int Port { get; set; }` | `int` | TCP port used to connect to the HTTP/2 server. |
| `TsgcHTTPProxy_Options Proxy { get; set; }` | [TsgcHTTPProxy_Options](../types/TsgcHTTPProxy_Options.md) | Routes the HTTP/2 connection through an HTTP CONNECT tunnel or SOCKS proxy server. |
| `int ReadTimeout { get; set; }` | `int` | Maximum time in milliseconds that a synchronous HTTP/2 request waits without receiving any data for its response. |
| `TsgcHTTP2Request Request { get; set; }` | [TsgcHTTP2Request](../types/TsgcHTTP2Request.md) | Default HTTP/2 request parameters (headers, user-agent, accept, content-type) applied to every outgoing request. |
| `int RequestMaxRetries { get; set; }` | `int` | |
| `TsgcHTTP2Response Response { get; }` | [TsgcHTTP2Response](../types/TsgcHTTP2Response.md) | |
| `TsgcHTTP2Settings Settings { get; set; }` | [TsgcHTTP2Settings](../types/TsgcHTTP2Settings.md) | HTTP/2 SETTINGS frame parameters (RFC 7540 section 6.5) announced to the server at connection time. |
| `bool TLS { get; set; }` | `bool` | Enables a secure TLS connection, which is normally required by HTTP/2 servers. |
| `TsgcHTTPTLS_Options TLSOptions { get; set; }` | [TsgcHTTPTLS_Options](../types/TsgcHTTPTLS_Options.md) | Configures certificates, TLS version, ALPN, IOHandler and other secure-connection details used for HTTP/2 over TLS. |
| `TsgcTCPThrottle Throttle { get; set; }` | [TsgcTCPThrottle](../types/TsgcTCPThrottle.md) | Limits the number of bits per second sent or received by the HTTP/2 socket. |
| `string Version { get; }` | `string` | Read-only string that returns the current sgcWebSockets library version. |
| `TsgcTCPWatchDog_Options WatchDog { get; set; }` | [TsgcTCPWatchDog_Options](../types/TsgcTCPWatchDog_Options.md) | Automatically reconnects to the HTTP/2 server after an unexpected disconnection. |

## Events

| Event | Handler | Description |
| --- | --- | --- |
| `OnHTTP2Authorization` | [TsgcHTTP2ClientAuthorizationEvent](../types/TsgcHTTP2ClientAuthorizationEvent.md) | Fires when the server requires authentication so the application can supply credentials or a bearer token. |
| `OnHTTP2BeforeRequest` | [TsgcHTTPClientBeforeRequestEvent](../types/TsgcHTTPClientBeforeRequestEvent.md) | Fires just before request headers are sent so the application can add or modify them. |
| `OnHTTP2Connect` | [TsgcHTTP2ClientConnectEvent](../types/TsgcHTTP2ClientConnectEvent.md) | Fires just after the client connects successfully to the HTTP/2 server. |
| `OnHTTP2Disconnect` | [TsgcHTTP2ClientDisconnectEvent](../types/TsgcHTTP2ClientDisconnectEvent.md) | Fires when the HTTP/2 connection has been closed. |
| `OnHTTP2Exception` | [TsgcHTTP2ClientExceptionEvent](../types/TsgcHTTP2ClientExceptionEvent.md) | Fires when an exception is raised on the HTTP/2 connection so the application can handle it. |
| `OnHTTP2GoAway` | [TsgcHTTP2ClientGoAwayEvent](../types/TsgcHTTP2ClientGoAwayEvent.md) | Fires when the server sends a GoAway frame signalling the connection is being shut down. |
| `OnHTTP2PendingRequests` | [TsgcHTTP2ClientPendingRequestsEvent](../types/TsgcHTTP2ClientPendingRequestsEvent.md) | Fires after a disconnection when there are pending requests so the application can reconnect or clear the queue. |
| `OnHTTP2PushPromise` | [TsgcHTTP2ClientPushPromiseEvent](../types/TsgcHTTP2ClientPushPromiseEvent.md) | Fires when the server pushes a resource so the client can accept or cancel it. |
| `OnHTTP2RSTStream` | [TsgcHTTP2ClientRSTStreamEvent](../types/TsgcHTTP2ClientRSTStreamEvent.md) | Fires when the server resets a specific HTTP/2 stream. |
| `OnHTTP2Response` | [TsgcHTTP2ClientResponseEvent](../types/TsgcHTTP2ClientResponseEvent.md) | Fires when the client receives the full response (status, headers and body) from the server. |
| `OnHTTP2ResponseFragment` | [TsgcHTTP2ClientResponseFragmentEvent](../types/TsgcHTTP2ClientResponseFragmentEvent.md) | Fires for each streamed response fragment when FragmentedData delivers data as it arrives. |
| `OnSSLAfterCreateHandler` | [TsgcHTTPSSLAfterCreateHandlerEvent](../types/TsgcHTTPSSLAfterCreateHandlerEvent.md) | Fires after the SSL handler has been created so its properties can be customized. |
| `OnSSLGetHandler` | [TsgcHTTPSSLGetHandlerEvent](../types/TsgcHTTPSSLGetHandlerEvent.md) | Fires before the SSL handler is created so a custom handler instance can be supplied. |

## Methods

| Method | Returns | Description |
| --- | --- | --- |
| `void Close(Th2ErrorCodes aCode, string aDescription)` | `void` | Performs a graceful HTTP/2 shutdown by sending a GOAWAY frame to the server. |
| `string Connect(string aURL)` | `string` | Establishes the HTTP/2 session and performs a blocking GET to the supplied URL. |
| `void Connect(string aURL, Stream aResponseContent)` | `void` | Establishes the HTTP/2 session and performs a blocking GET to the supplied URL. |
| `void ConnectAsync(string aURL)` | `void` | Opens the HTTP/2 session and sends a non-blocking GET; the response is routed to OnHTTP2Response. |
| `string Delete(string aURL)` | `string` | Performs a synchronous HTTP/2 DELETE to remove the resource identified by the URL. |
| `void Delete(string aURL, Stream aResponseContent)` | `void` | Performs a synchronous HTTP/2 DELETE to remove the resource identified by the URL. |
| `void DeleteAsync(string aURL)` | `void` | Sends a non-blocking HTTP/2 DELETE; the server reply is delivered on OnHTTP2Response. |
| `void Disconnect()` | `void` | Immediately closes the underlying TCP/TLS socket without sending a GOAWAY frame. |
| `void Dispose()` | `void` | |
| `string Get(string aURL)` | `string` | Performs a synchronous HTTP/2 GET and blocks until the full response has been received. |
| `void Get(string aURL, Stream aResponseContent)` | `void` | Performs a synchronous HTTP/2 GET and blocks until the full response has been received. |
| `void GetAsync(string aURL)` | `void` | |
| `Task<string> GetFuture(string aURL, CancellationToken aCancellationToken)` | `Task<string>` | Runs an HTTP/2 GET on a background thread and returns a future that resolves to the response body. |
| `void Head(string aURL)` | `void` | Performs a synchronous HTTP/2 HEAD request, returning only the response headers without any body. |
| `string Options(string aURL)` | `string` | Performs a synchronous HTTP/2 OPTIONS request to discover the communication options of a resource. |
| `void Options(string aURL, Stream aResponseContent)` | `void` | Performs a synchronous HTTP/2 OPTIONS request to discover the communication options of a resource. |
| `void OptionsAsync(string aURL)` | `void` | Sends a non-blocking HTTP/2 OPTIONS request; the reply is delivered on OnHTTP2Response. |
| `string Patch(string aURL, Stream aSource)` | `string` | Performs a synchronous HTTP/2 PATCH, applying a partial modification to the target resource. |
| `void Patch(string aURL, Stream aSource, Stream aResponseContent)` | `void` | Performs a synchronous HTTP/2 PATCH, applying a partial modification to the target resource. |
| `void PatchAsync(string aURL, Stream aSource)` | `void` | Sends a non-blocking HTTP/2 PATCH; the reply is delivered asynchronously on OnHTTP2Response. |
| `void Ping()` | `void` | Sends an HTTP/2 PING frame to the server to verify connectivity and measure latency. |
| `string Post(string aURL, Stream aSource)` | `string` | Performs a synchronous HTTP/2 POST, uploading a stream and blocking until the response is received. |
| `void Post(string aURL, Stream aSource, Stream aResponseContent)` | `void` | Performs a synchronous HTTP/2 POST, uploading a stream and blocking until the response is received. |
| `void PostAsync(string aURL, Stream aSource)` | `void` | Sends a non-blocking HTTP/2 POST; the response arrives later via the OnHTTP2Response event. |
| `Task<string> PostFuture(string aURL, Stream aData, CancellationToken aCancellationToken)` | `Task<string>` | Runs an HTTP/2 POST on a background thread and returns a future that resolves to the response body. |
| `string Put(string aURL, Stream aSource)` | `string` | Performs a synchronous HTTP/2 PUT, replacing the resource at the URL with the uploaded content. |
| `void Put(string aURL, Stream aSource, Stream aResponseContent)` | `void` | Performs a synchronous HTTP/2 PUT, replacing the resource at the URL with the uploaded content. |
| `void PutAsync(string aURL, Stream aSource)` | `void` | Sends a non-blocking HTTP/2 PUT; the server's reply is delivered on OnHTTP2Response. |
| `string Query(string aURL, Stream aSource)` | `string` | |
| `void Query(string aURL, Stream aSource, Stream aResponseContent)` | `void` | |
| `void QueryAsync(string aURL, Stream aSource)` | `void` | |
| `string Trace(string aURL)` | `string` | Performs a synchronous HTTP/2 TRACE request used to debug the request path between client and server. |
| `void Trace(string aURL, Stream aResponseContent)` | `void` | Performs a synchronous HTTP/2 TRACE request used to debug the request path between client and server. |
| `void TraceAsync(string aURL)` | `void` | Sends a non-blocking HTTP/2 TRACE request; the echoed payload arrives on OnHTTP2Response. |

## Method details

### Close

Performs a graceful HTTP/2 shutdown by sending a GOAWAY frame to the server.

```csharp
void Close(Th2ErrorCodes aCode, string aDescription);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aCode` | `Th2ErrorCodes` | HTTP/2 error code written into the GOAWAY frame. Defaults to h2erNO_ERROR to signal a clean shutdown. |
| `aDescription` | `string` | Optional debug text copied into the Additional Debug Data field of the GOAWAY frame; pass an empty string when no reason is required. |

**Remarks**

Unlike `Disconnect`, `Close` notifies the peer with a GOAWAY frame so already-opened streams can finish before the transport is torn down. Call it when you want to release the HTTP/2 session cleanly while honouring in-flight requests.

### Connect

Establishes the HTTP/2 session and performs a blocking GET to the supplied URL.

```csharp
string Connect(string aURL);
void Connect(string aURL, Stream aResponseContent);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aURL` | `string` | Absolute URL of the target resource. The scheme (https / http) selects between TLS-secured h2 and cleartext h2c. |
| `aResponseContent` | `Stream` | Caller-supplied stream that receives the response body; the position is advanced as bytes are written. Useful for large payloads or direct file output. |

**Returns:** Response body received from the server decoded as a string. (`string`)

**Remarks**

This overload opens the TCP/TLS transport, performs the ALPN/Upgrade negotiation, issues the initial GET request and returns once the entire response has been read. Use it when you need the full payload in memory as a string.

This streaming overload behaves identically to the string-returning variant but writes the response directly to the supplied `TStream`, avoiding intermediate string allocation. Prefer it when the response does not need to be held in memory.

### ConnectAsync

Opens the HTTP/2 session and sends a non-blocking GET; the response is routed to OnHTTP2Response.

```csharp
void ConnectAsync(string aURL);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aURL` | `string` | Absolute URL used for the initial GET request. The scheme determines whether the transport is TLS-encrypted (h2) or cleartext (h2c). |

**Remarks**

Unlike `Connect`, this variant returns immediately after dispatching the request. The response body and headers are delivered asynchronously through the `OnHTTP2Response` event, keeping the calling thread free to issue additional requests on the same multiplexed session.

### Delete

Performs a synchronous HTTP/2 DELETE to remove the resource identified by the URL.

```csharp
string Delete(string aURL);
void Delete(string aURL, Stream aResponseContent);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aURL` | `string` | Absolute URL of the resource to delete on the server. |
| `aResponseContent` | `Stream` | Stream that collects the server's response body verbatim. |

**Returns:** Response body (often a JSON status document) decoded as a string. (`string`)

**Remarks**

DELETE requests typically carry no body. A successful call usually returns `204 No Content` with an empty string, or `200 OK` with a confirmation document depending on the server.

Stream-based variant that captures the response into a caller-supplied `TStream`. Choose this overload when the deletion response may be large or needs to be persisted directly to disk.

### DeleteAsync

Sends a non-blocking HTTP/2 DELETE; the server reply is delivered on OnHTTP2Response.

```csharp
void DeleteAsync(string aURL);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aURL` | `string` | Absolute URL of the resource to delete on the server. |

**Remarks**

Non-blocking variant of `Delete`. Returns immediately after scheduling the HEADERS frame; the outcome (usually `204 No Content`) is reported asynchronously through `OnHTTP2Response`. Ideal when removing many resources in parallel over the same multiplexed session.

### Disconnect

Immediately closes the underlying TCP/TLS socket without sending a GOAWAY frame.

```csharp
void Disconnect();
```

**Remarks**

This is an abrupt shutdown: any in-flight streams are aborted and pending writes are discarded. When a clean notification to the peer is required, call `Close` first so a GOAWAY frame is sent, and only then tear down the transport with `Disconnect`. Fires `OnHTTP2Disconnect`.

### Get

Performs a synchronous HTTP/2 GET and blocks until the full response has been received.

```csharp
string Get(string aURL);
void Get(string aURL, Stream aResponseContent);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aURL` | `string` | Absolute URL of the resource to fetch. Query-string parameters should already be encoded. |
| `aResponseContent` | `Stream` | Caller-owned stream that receives the raw response bytes as they arrive. |

**Returns:** Response body received from the server decoded as a string. (`string`)

**Remarks**

Use this overload when the response is textual (HTML, JSON, XML) and fits comfortably in memory. The method blocks until all DATA frames have been received and returns the concatenated body.

Stream-oriented variant intended for binary downloads or large payloads where holding the body as a string is undesirable. The response is written sequentially into `aResponseContent` (for example a `TFileStream`).

### GetFuture

Runs an HTTP/2 GET on a background thread and returns a future that resolves to the response body.

```csharp
Task<string> GetFuture(string aURL, CancellationToken aCancellationToken);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aURL` | `string` | Absolute URL of the resource to retrieve. |

**Returns:** An `IsgcFuture<string>` that resolves to the response body. Call `Await` to block until the response arrives, `ThenProc` to consume the body in a continuation, `OnError` to handle failures, and `Cancel` to abort the request. (`Task<string>`)

**Remarks**

GetFuture is the future-style counterpart of the synchronous Get: the request runs on a background thread and the method returns immediately, so the calling thread is never blocked. Unlike ConnectAsync and the other Async verbs, no event handler is required: the response is delivered through the returned future. Calling `Cancel` disconnects the client, so a request still waiting for its response is aborted instead of running to completion; an aborted or failed request rejects the future with an exception delivered to `OnError` (or re-raised by `Await`). Requires Delphi 2010 or later (and C++Builder 2010 or later); it is not available in the .NET edition.

### Head

Performs a synchronous HTTP/2 HEAD request, returning only the response headers without any body.

```csharp
void Head(string aURL);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aURL` | `string` | Absolute URL whose metadata (status, length, content type, cache validators) should be retrieved. |

**Remarks**

HEAD is identical to GET except that the server must not return a message body. It is useful for checking resource existence, reading `content-length` or `last-modified`, or validating cache entries without paying the cost of the full download. The response headers become available on `Request.Headers` once the call returns.

### Options

Performs a synchronous HTTP/2 OPTIONS request to discover the communication options of a resource.

```csharp
string Options(string aURL);
void Options(string aURL, Stream aResponseContent);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aURL` | `string` | Absolute URL of the resource whose capabilities are being queried, or `*` to query the server as a whole. |
| `aResponseContent` | `Stream` | Caller-owned stream that receives the response body, if the server returns any. |

**Returns:** Response body returned by the server as a string; the useful information is usually in the response headers. (`string`)

**Remarks**

OPTIONS is commonly used by browsers for CORS preflight and by clients to probe which methods are accepted. Inspect `Request.Headers` after the call to read the `allow`, `access-control-allow-*` and related headers.

Stream-based variant of OPTIONS. Use it when the response payload should be routed to an arbitrary `TStream` rather than materialised as a string.

### OptionsAsync

Sends a non-blocking HTTP/2 OPTIONS request; the reply is delivered on OnHTTP2Response.

```csharp
void OptionsAsync(string aURL);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aURL` | `string` | Absolute URL of the resource whose supported methods should be probed, or `*` to query the server as a whole. |

**Remarks**

Non-blocking variant of `Options`. Dispatches the request and returns instantly; the allowed-methods header and any CORS information arrive through `OnHTTP2Response`. Often used by long-lived UI clients that discover API capabilities on startup.

### Patch

Performs a synchronous HTTP/2 PATCH, applying a partial modification to the target resource.

```csharp
string Patch(string aURL, Stream aSource);
void Patch(string aURL, Stream aSource, Stream aResponseContent);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aURL` | `string` | Absolute URL of the resource to be partially updated. |
| `aSource` | `Stream` | Stream holding the patch document (for example a JSON Patch or JSON Merge Patch body). |
| `aResponseContent` | `Stream` | Stream that captures the raw response from the server. |

**Returns:** Response body returned by the server decoded as a string. (`string`)

**Remarks**

Unlike PUT, PATCH sends only the fields that should change. Ensure `Request.ContentType` matches the patch format expected by the server (e.g. `application/json-patch+json` or `application/merge-patch+json`).

Fully streamed variant. Suitable when the patch document or the response representation is large enough that a string round-trip would be wasteful.

### PatchAsync

Sends a non-blocking HTTP/2 PATCH; the reply is delivered asynchronously on OnHTTP2Response.

```csharp
void PatchAsync(string aURL, Stream aSource);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aURL` | `string` | Absolute URL of the resource to be partially updated. |
| `aSource` | `Stream` | Stream holding the patch document (for example a JSON Patch or JSON Merge Patch body). |

**Remarks**

Non-blocking variant of `Patch`. Queues the request for delivery and returns immediately; the server response reaches the application via `OnHTTP2Response`. Remember to set `Request.ContentType` to a valid patch media type before the call.

### Ping

Sends an HTTP/2 PING frame to the server to verify connectivity and measure latency.

```csharp
void Ping();
```

**Remarks**

The HTTP/2 PING frame carries an 8-byte opaque payload that the peer must echo back with the ACK flag set. It is independent from the stream layer, so it can be issued at any time — even while multiplexed requests are in flight — and is typically used as a keep-alive or RTT probe alongside the `HeartBeat` property.

### Post

Performs a synchronous HTTP/2 POST, uploading a stream and blocking until the response is received.

```csharp
string Post(string aURL, Stream aSource);
void Post(string aURL, Stream aSource, Stream aResponseContent);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aURL` | `string` | Absolute URL that will receive the POST request. |
| `aSource` | `Stream` | Stream containing the request body to upload. Its `Size` sets the `content-length` pseudo-header. |
| `aResponseContent` | `Stream` | Stream that will receive the server's raw response bytes; useful for binary or large replies. |

**Returns:** Response body received from the server decoded as a string. (`string`)

**Remarks**

Use this overload for textual exchanges such as JSON or form data where the full response can be returned as a string. Configure `Request.ContentType` before calling to advertise the body's media type.

Fully stream-based variant: both the request payload and the server response are handled through `TStream` instances, avoiding the overhead of a string conversion on either side. Prefer this overload for file uploads that return binary payloads.

### PostAsync

Sends a non-blocking HTTP/2 POST; the response arrives later via the OnHTTP2Response event.

```csharp
void PostAsync(string aURL, Stream aSource);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aURL` | `string` | Absolute URL that will receive the POST request. |
| `aSource` | `Stream` | Stream supplying the request body to upload. It is consumed as the frame is written and may be freed once this method returns. |

**Remarks**

Returns immediately after the request has been scheduled on the HTTP/2 session. Because HTTP/2 multiplexes many streams over a single connection, several async calls may be in flight at once; assign an `OnHTTP2Response` handler before invoking this method to collect the replies.

### PostFuture

Runs an HTTP/2 POST on a background thread and returns a future that resolves to the response body.

```csharp
Task<string> PostFuture(string aURL, Stream aData, CancellationToken aCancellationToken);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aURL` | `string` | Absolute URL that will receive the POST request. |
| `aData` | `Stream` | Stream supplying the request body. Keep the stream alive until the future completes; it is read from the background thread while the request is sent. |

**Returns:** An `IsgcFuture<string>` that resolves to the response body. Call `Await` to block until the response arrives, `ThenProc` to consume the body in a continuation, `OnError` to handle failures, and `Cancel` to abort the request. (`Task<string>`)

**Remarks**

PostFuture is the future-style counterpart of the synchronous Post: the request runs on a background thread and the method returns immediately, so the calling thread is never blocked. Unlike PostAsync, no event handler is required: the response is delivered through the returned future. Calling `Cancel` disconnects the client, so a request still waiting for its response is aborted instead of running to completion; an aborted or failed request rejects the future with an exception delivered to `OnError` (or re-raised by `Await`). Requires Delphi 2010 or later (and C++Builder 2010 or later); it is not available in the .NET edition.

### Put

Performs a synchronous HTTP/2 PUT, replacing the resource at the URL with the uploaded content.

```csharp
string Put(string aURL, Stream aSource);
void Put(string aURL, Stream aSource, Stream aResponseContent);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aURL` | `string` | Absolute URL identifying the resource that will be created or replaced. |
| `aSource` | `Stream` | Stream supplying the full representation of the resource to store. |
| `aResponseContent` | `Stream` | Stream that captures the raw response body from the server. |

**Returns:** Response body received from the server decoded as a string. (`string`)

**Remarks**

PUT is idempotent: calling it repeatedly with the same body yields the same resource state on the server. This overload is suited to JSON / text payloads whose textual response can be consumed as a string.

Stream-to-stream variant recommended for binary resource uploads, such as image or file replacements, where both the request and the response are best handled without string conversion.

### PutAsync

Sends a non-blocking HTTP/2 PUT; the server's reply is delivered on OnHTTP2Response.

```csharp
void PutAsync(string aURL, Stream aSource);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aURL` | `string` | Absolute URL identifying the resource that will be created or replaced. |
| `aSource` | `Stream` | Stream supplying the full representation of the resource to store. |

**Remarks**

Non-blocking variant of `Put`. The call returns as soon as the stream has been serialised into HTTP/2 DATA frames; confirmation (status code, headers and body) is handed back later on `OnHTTP2Response`. Useful in UI-driven code paths that must not freeze.

### Trace

Performs a synchronous HTTP/2 TRACE request used to debug the request path between client and server.

```csharp
string Trace(string aURL);
void Trace(string aURL, Stream aResponseContent);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aURL` | `string` | Absolute URL to target. The request headers (potentially modified by proxies in the path) will be echoed back by the origin server. |
| `aResponseContent` | `Stream` | Stream that captures the echoed `message/http` response body. |

**Returns:** Response body containing the echoed request, as a `message/http` document. (`string`)

**Remarks**

TRACE performs a message loop-back test: the server replies with the exact request line and headers it received, making it useful for diagnosing which proxies or gateways alter traffic. Many servers disable TRACE for security reasons, so be prepared to receive `405 Method Not Allowed`.

Stream-based overload. Convenient when the echoed request is long (for example when many proxy `via` headers have been added) and you prefer to persist it to disk or a memory buffer for later analysis.

### TraceAsync

Sends a non-blocking HTTP/2 TRACE request; the echoed payload arrives on OnHTTP2Response.

```csharp
void TraceAsync(string aURL);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aURL` | `string` | Absolute URL to target. The request headers seen by the origin server (after traversing any proxies) will be echoed back. |

**Remarks**

Non-blocking variant of `Trace`. Useful when several TRACE probes are fired against different endpoints without blocking the caller; each reply surfaces through `OnHTTP2Response`. Remember that many servers reject TRACE for security reasons.

