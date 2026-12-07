# TsgcHTTP3Client

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets
delphi unit: sgcQUIC

Add `using esegece.sgcWebSockets;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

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

```csharp
    TsgcHTTP3Client oClient = new TsgcHTTP3Client();

    string vResponse = oClient.Get("https://www.example.com/");

    MessageBox.Show(vResponse);

    oClient.Disconnect();
```

To send the request asynchronously, assign OnResponse and call GetAsync; the call returns immediately and the response is delivered on the event. Decode the body with `GetDataAsString`, which honours the charset in the `content-type` header. example:

```csharp
    TsgcHTTP3Client oClient = new TsgcHTTP3Client();

    oClient.OnResponse += OnResponseEvent;

    oClient.OnError += OnErrorEvent;

    oClient.GetAsync("https://www.example.com/");



    void OnResponseEvent(object Sender, TsgcHTTP3Response aResponse)

    {

        // fires on the background thread

        Console.WriteLine(aResponse.GetDataAsString());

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

| Property | Type | Description |
| --- | --- | --- |
| `int ConnectTimeout { get; set; }` | `int` | Maximum time in milliseconds the client waits for the QUIC connection to be established. |
| `string Host { get; }` | `string` | IP address or DNS name of the HTTP/3 server the client is connected to. |
| `long MaxResponseSize { get; set; }` | `long` | Maximum number of response body bytes accepted per request, or 0 for no limit. |
| `long NextStreamId { get; }` | `long` | QUIC stream ID that will be assigned to the next request. |
| `TwsNotifyEvent NotifyEvents { get; set; }` | [TwsNotifyEvent](../types/TwsNotifyEvent.md) | |
| `long PeerControlStreamId { get; }` | `long` | Stream ID of the unidirectional control stream opened by the server. |
| `TsgcHTTP3Settings PeerSettings { get; }` | [TsgcHTTP3Settings](../types/TsgcHTTP3Settings.md) | HTTP/3 SETTINGS parameters received from the server. |
| `int Port { get; }` | `int` | UDP port of the HTTP/3 (QUIC) server the client is connected to. |
| `int ReadTimeout { get; set; }` | `int` | Maximum time in milliseconds the client waits for a response to arrive. |
| `bool ServerSupportsWebTransport { get; }` | `bool` | Returns True when the server SETTINGS advertised WebTransport support. |
| `TsgcHTTP3Settings Settings { get; set; }` | [TsgcHTTP3Settings](../types/TsgcHTTP3Settings.md) | HTTP/3 SETTINGS parameters the client announces to the server. |
| `TsgcHTTP3SSLOptions TLSOptions { get; set; }` | [TsgcHTTP3SSLOptions](../types/TsgcHTTP3SSLOptions.md) | TLS 1.3 parameters used by the QUIC connection. |
| `string UserAgent { get; set; }` | `string` | Value sent in the user-agent header of every HTTP/3 request. |
| `string Version { get; }` | `string` | Version of the sgcWebSockets library. |
| `TsgcWebTransportSessions WebTransportSessions { get; }` | [TsgcWebTransportSessions](../types/TsgcWebTransportSessions.md) | Collection of WebTransport sessions currently established on this client. |

## Events

| Event | Handler | Description |
| --- | --- | --- |
| `OnAltSvc` | [TsgcAltSvcEvent](../types/TsgcAltSvcEvent.md) | Fires when the server advertises alternative services through the alt-svc header. |
| `OnConnect` | `EventHandler` | Fires after the HTTP/3 connection has been established. |
| `OnDisconnect` | `EventHandler` | Fires after the HTTP/3 connection has been closed. |
| `OnError` | [TsgcHTTP3ErrorEvent](../types/TsgcHTTP3ErrorEvent.md) | Fires when a request or connection error occurs. |
| `OnGoAway` | [TsgcHTTP3GoAwayEvent](../types/TsgcHTTP3GoAwayEvent.md) | Fires when the server sends a GOAWAY frame announcing a graceful shutdown. |
| `OnHTTP3BeforeRequest` | [TsgcHTTP3BeforeRequestEvent](../types/TsgcHTTP3BeforeRequestEvent.md) | Fires before a request is sent, allowing the header list to be inspected or modified. |
| `OnHTTP3Exception` | [TsgcHTTP3ExceptionEvent](../types/TsgcHTTP3ExceptionEvent.md) | Fires when an exception is raised while processing the HTTP/3 connection. |
| `OnPush` | [TsgcHTTP3PushEvent](../types/TsgcHTTP3PushEvent.md) | Fires when a complete pushed response has been received from the server. |
| `OnPushPromise` | [TsgcHTTP3PushPromiseEvent](../types/TsgcHTTP3PushPromiseEvent.md) | Fires when the server promises to push a resource, before the pushed response arrives. |
| `OnResponse` | [TsgcHTTP3ResponseEvent](../types/TsgcHTTP3ResponseEvent.md) | Fires when a complete HTTP/3 response has been received. |
| `OnTunnelData` | [TsgcHTTP3TunnelDataEvent](../types/TsgcHTTP3TunnelDataEvent.md) | Fires for every DATA frame that arrives on an established Extended CONNECT tunnel. |

## Methods

| Method | Returns | Description |
| --- | --- | --- |
| `int BlockedThenResumedCount()` | `int` | Returns how many response header sections were blocked on QPACK inserts and later resumed. |
| `void CancelPush(long aPushId)` | `void` | Sends a CANCEL_PUSH frame that refuses a server push identified by its push ID. |
| `void Connect(string aHost, int aPort)` | `void` | Opens the QUIC connection to a host, or sends an HTTP/3 CONNECT request to establish a tunnel. |
| `string Connect(string aURL)` | `string` | Opens the QUIC connection to a host, or sends an HTTP/3 CONNECT request to establish a tunnel. |
| `void ConnectAsync(string aURL)` | `void` | Sends a non-blocking HTTP/3 CONNECT request; the reply arrives on OnResponse. |
| `bool Connected()` | `bool` | Returns True when the HTTP/3 connection is currently open. |
| `string Delete(string aURL)` | `string` | Sends a synchronous HTTP/3 DELETE request to remove the target resource. |
| `void Delete(string aURL, Stream aResponseContent)` | `void` | Sends a synchronous HTTP/3 DELETE request to remove the target resource. |
| `void DeleteAsync(string aURL)` | `void` | Sends a non-blocking HTTP/3 DELETE request; the reply arrives on OnResponse. |
| `void Disconnect()` | `void` | Closes the HTTP/3 connection and the underlying QUIC transport. |
| `void Dispose()` | `void` | |
| `bool ExtendedConnect(string aURL, string aProtocol)` | `bool` | Performs an Extended CONNECT handshake (RFC 9220) and keeps the request stream open as a tunnel. |
| `string Get(string aURL)` | `string` | Sends a synchronous HTTP/3 GET request, returning the response body as a string or writing it to a stream. |
| `void Get(string aURL, Stream aResponseContent)` | `void` | Sends a synchronous HTTP/3 GET request, returning the response body as a string or writing it to a stream. |
| `void GetAsync(string aURL)` | `void` | Sends a non-blocking HTTP/3 GET request; the reply arrives on OnResponse. |
| `TsgcHTTP3Response Head(string aURL)` | [TsgcHTTP3Response](../types/TsgcHTTP3Response.md) | Sends a synchronous HTTP/3 HEAD request and returns the response object with the status and headers. |
| `void OptionsAsync(string aURL)` | `void` | Sends a non-blocking HTTP/3 OPTIONS request; the reply arrives on OnResponse. |
| `string Patch(string aURL, string aData, string aContentType)` | `string` | Sends a synchronous HTTP/3 PATCH request carrying a partial-update payload. |
| `void Patch(string aURL, Stream aSource, Stream aResponseContent)` | `void` | Sends a synchronous HTTP/3 PATCH request carrying a partial-update payload. |
| `void PatchAsync(string aURL, string aData, string aContentType)` | `void` | Sends a non-blocking HTTP/3 PATCH request; the reply arrives on OnResponse. |
| `string Post(string aURL, string aData, string aContentType)` | `string` | Sends a synchronous HTTP/3 POST request with a request body. |
| `void Post(string aURL, Stream aSource, Stream aResponseContent)` | `void` | Sends a synchronous HTTP/3 POST request with a request body. |
| `void PostAsync(string aURL, string aData, string aContentType)` | `void` | Sends a non-blocking HTTP/3 POST request; the reply arrives on OnResponse. |
| `string Put(string aURL, string aData, string aContentType)` | `string` | Sends a synchronous HTTP/3 PUT request with a request body. |
| `void Put(string aURL, Stream aSource, Stream aResponseContent)` | `void` | Sends a synchronous HTTP/3 PUT request with a request body. |
| `void PutAsync(string aURL, string aData, string aContentType)` | `void` | Sends a non-blocking HTTP/3 PUT request; the reply arrives on OnResponse. |
| `int QPACKDynamicInserts()` | `int` | Returns how many QPACK dynamic-table insertions the request encoder has performed. |
| `string Query(string aURL, string aData, string aContentType)` | `string` | Sends a synchronous HTTP/3 QUERY request, a safe and idempotent verb that carries a request body. |
| `void Query(string aURL, Stream aSource, Stream aResponseContent)` | `void` | Sends a synchronous HTTP/3 QUERY request, a safe and idempotent verb that carries a request body. |
| `void QueryAsync(string aURL, string aData, string aContentType)` | `void` | Sends a non-blocking HTTP/3 QUERY request; the reply arrives on OnResponse. |
| `string RequestOptions(string aURL)` | `string` | Sends a synchronous HTTP/3 OPTIONS request to inspect the communication options of a resource. |
| `void RequestOptions(string aURL, Stream aResponseContent)` | `void` | Sends a synchronous HTTP/3 OPTIONS request to inspect the communication options of a resource. |
| `void SetMaxPushId(long aMaxPushId)` | `void` | Sends a MAX_PUSH_ID frame that raises the highest push ID the client will accept. |
| `string Trace(string aURL)` | `string` | Sends a synchronous HTTP/3 TRACE request used as an application-layer loop-back test. |
| `void Trace(string aURL, Stream aResponseContent)` | `void` | Sends a synchronous HTTP/3 TRACE request used as an application-layer loop-back test. |
| `void TraceAsync(string aURL)` | `void` | Sends a non-blocking HTTP/3 TRACE request; the reply arrives on OnResponse. |
| `void TunnelPump(int aTimeoutMs)` | `void` | Pumps the QUIC event loop so tunnel data is read and delivered on OnTunnelData. |
| `void TunnelSend(byte[] aData)` | `void` | Sends raw bytes as an HTTP/3 DATA frame on an open Extended CONNECT tunnel. |
| `TsgcWebTransportSession WebTransportConnect(string aURL)` | [TsgcWebTransportSession](../types/TsgcWebTransportSession.md) | Establishes a WebTransport session over an Extended CONNECT request. |
| `void WebTransportProcessEvents()` | `void` | Pumps the QUIC connection once so peer-opened WebTransport streams are harvested. |

## Method details

### BlockedThenResumedCount

Returns how many response header sections were blocked on QPACK inserts and later resumed.

```csharp
int BlockedThenResumedCount();
```

**Returns:** Number of response field sections that had to wait for QPACK encoder-stream insertions before they could be decoded. (`int`)

**Remarks**

A QPACK header block can reference dynamic-table entries that have not arrived yet, because the encoder stream and the request streams are delivered independently over QUIC. RFC 9204 Section 2.2.1 calls such a stream **blocked**. The client buffers the header block, and any DATA or trailer frames that follow it, until the missing insertions arrive on the encoder stream, then decodes it and delivers the response as usual.

This counter reports how many response header sections went through that block-and-resume path. Blocking is normal and handled transparently, so a non-zero value is not an error. A persistently high count means the peer encoder is referencing very recent insertions and adding latency, which can be reduced by lowering `QPACKBlockedStreams` in Settings.

The counter starts at zero when the component is created and is not reset per request. Use it together with QPACKDynamicInserts when verifying compression behaviour.

This member is currently available in the Delphi/C++Builder implementation only.

### CancelPush

Sends a CANCEL_PUSH frame that refuses a server push identified by its push ID.

```csharp
void CancelPush(long aPushId);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aPushId` | `long` | Push ID to refuse, as reported by OnPushPromise. |

**Remarks**

CancelPush sends a CANCEL_PUSH frame on the client control stream, as defined in RFC 9114 Section 7.2.3. It tells the server that the client is not interested in a push it promised, so the server can stop sending it or never start.

The typical flow is to inspect the promised request headers on OnPushPromise, decide the resource is already cached or not wanted, and call CancelPush with that push ID. A push that is not cancelled is delivered on OnPush.

The call does nothing when the control stream is not open yet, which means the client must be connected before cancelling a push.

**Example**

```csharp
void OnPushPromiseEvent(object Sender, long aPushId, List<string> aHeaders)

{

    // refuse every promised push

    oClient.CancelPush(aPushId);

}
```

### Connect

Opens the QUIC connection to a host, or sends an HTTP/3 CONNECT request to establish a tunnel.

```csharp
void Connect(string aHost, int aPort);
string Connect(string aURL);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aHost` | `string` | IP address or DNS name of the HTTP/3 server. An IPv6 literal is accepted, an address that contains a colon is read as IPv6. When the host travels inside an absolute URL, the IPv6 literal must be bracketed, for example `https://[::1]:443/`. |
| `aPort` | `int` | UDP port of the QUIC listener. Defaults to `443`. |
| `aURL` | `string` | Absolute URL of the target resource. |

**Returns:** None. On success Connected returns True and OnConnect fires. Response body received from the server, decoded as a string. (`string`)

**Remarks**

Connect is overloaded and serves two distinct purposes. The **host overload** is a connection method: it opens the QUIC connection, performs the TLS 1.3 handshake, negotiates the `h3` ALPN and opens the HTTP/3 control and QPACK streams. The **URL overload** is the HTTP CONNECT verb: it sends a request whose `:method` pseudo-header is `CONNECT` and returns the response body as a string.

The host overload does not normally need to be called explicitly, because every verb method opens the connection on demand from the URL. Call it when you want to control exactly when the handshake happens, or to fail fast before issuing requests. It also populates the read-only Host and Port properties.

To establish a tunnel or a WebTransport session, prefer ExtendedConnect, which sends the `:protocol` pseudo-header defined by RFC 9220 and keeps the request stream open. The plain CONNECT verb overload here simply issues the request and reads the response as an ordinary body.

Use Disconnect to close the connection and Connected to test its state.

**Example**

```csharp
// host overload: open the QUIC connection

oClient.Connect("www.example.com", 443);

if (oClient.Connected())

    vResponse = oClient.Get("https://www.example.com/");



// URL overload: the CONNECT verb

vResponse = oClient.Connect("https://www.example.com/tunnel");
```

### ConnectAsync

Sends a non-blocking HTTP/3 CONNECT request; the reply arrives on OnResponse.

```csharp
void ConnectAsync(string aURL);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aURL` | `string` | Absolute URL of the target resource. |

**Remarks**

The request runs on a background thread and the method returns immediately. The reply is delivered on OnResponse, and a failure is reported on OnError.

CONNECT requests a tunnel to the target resource. To establish an Extended CONNECT tunnel that stays open, use ExtendedConnect instead.

The synchronous counterpart is Connect, which blocks and returns the body directly.

The events fire on the background worker thread that carried out the request, not on the main thread. Synchronise before touching VCL or FMX controls from the handler.

**Example**

```csharp
oClient.OnResponse += OnResponseEvent;

oClient.ConnectAsync("https://api.example.com/v1/items");
```

### Connected

Returns True when the HTTP/3 connection is currently open.

```csharp
bool Connected();
```

**Returns:** True when the QUIC connection is established and the client can send requests, False otherwise. (`bool`)

**Remarks**

Connected reports the state of the underlying QUIC connection. It becomes True after a successful Connect and returns to False after Disconnect or when the peer closes the connection.

Connected is a method, not a property, so it must be called with parentheses in C++Builder and C#.

**Example**

```csharp
if (oClient.Connected())

    oClient.Disconnect();
```

### Delete

Sends a synchronous HTTP/3 DELETE request to remove the target resource.

```csharp
string Delete(string aURL);
void Delete(string aURL, Stream aResponseContent);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aURL` | `string` | Absolute URL of the target resource. |
| `aResponseContent` | `Stream` | Stream that receives the response body. |

**Returns:** Response body received from the server, decoded as a string. None. The response body is written to `aResponseContent`. (`string`)

**Remarks**

The call blocks the calling thread until the complete response has been received. When the client is not connected yet, the URL is used to open the QUIC connection first. For a non-blocking request use DeleteAsync, which delivers the reply on OnResponse.

DELETE asks the server to remove the target resource and carries no request body. Many APIs answer with `204 No Content` and an empty body, so inspect the status code rather than the returned string to decide whether the call succeeded. Read the status from OnResponse or use Head to confirm the resource is gone.

**Example**

```csharp
string vResponse = oClient.Delete("https://api.example.com/v1/users/1");
```

### DeleteAsync

Sends a non-blocking HTTP/3 DELETE request; the reply arrives on OnResponse.

```csharp
void DeleteAsync(string aURL);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aURL` | `string` | Absolute URL of the target resource. |

**Remarks**

The request runs on a background thread and the method returns immediately. The reply is delivered on OnResponse, and a failure is reported on OnError.

DELETE asks the server to remove the target resource and carries no request body.

The synchronous counterpart is Delete, which blocks and returns the body directly.

The events fire on the background worker thread that carried out the request, not on the main thread. Synchronise before touching VCL or FMX controls from the handler.

**Example**

```csharp
oClient.OnResponse += OnResponseEvent;

oClient.DeleteAsync("https://api.example.com/v1/items");
```

### Disconnect

Closes the HTTP/3 connection and the underlying QUIC transport.

```csharp
void Disconnect();
```

**Remarks**

Disconnect closes the QUIC connection together with the HTTP/3 control and QPACK streams, and any request still in flight is abandoned. OnDisconnect fires once the connection is closed and Connected returns False afterwards.

Calling Disconnect when the client is not connected is safe and does nothing.

**Example**

```csharp
oClient.Disconnect();
```

### ExtendedConnect

Performs an Extended CONNECT handshake (RFC 9220) and keeps the request stream open as a tunnel.

```csharp
bool ExtendedConnect(string aURL, string aProtocol);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aURL` | `string` | Absolute URL of the tunnel endpoint. Its host, port and path fill the `:authority` and `:path` pseudo-headers. |
| `aProtocol` | `string` | Value of the `:protocol` pseudo-header, for example `websocket` or `webtransport`. |

**Returns:** True when the server answered with a 2xx status and the tunnel is established, False when the server does not support Extended CONNECT or rejected the request. (`bool`)

**Remarks**

ExtendedConnect implements the Extended CONNECT method defined in RFC 9220 for HTTP/3, the counterpart of RFC 8441 for HTTP/2. It opens or reuses the QUIC connection to the host in `aURL` and sends a request whose pseudo-headers are `:method=CONNECT`, `:protocol=aProtocol`, `:scheme=https`, plus `:authority` and `:path` taken from the URL.

The server must have advertised `SETTINGS_ENABLE_CONNECT_PROTOCOL` in its SETTINGS frame, otherwise the method returns False without sending anything. The client waits for the peer SETTINGS to arrive first, bounded by ConnectTimeout, and the advertised value can be inspected through PeerSettings.

The call then blocks until the response headers arrive, bounded by ReadTimeout. Unlike an ordinary request it does not wait for the stream to finish, because a tunnel keeps the request stream open (RFC 9114 Section 4.4). On a 2xx status the stream is retained as a tunnel and True is returned; any other status returns False.

Once the tunnel is up, write to it with TunnelSend and read from it by calling TunnelPump, which surfaces incoming bytes on OnTunnelData. To establish a WebTransport session use WebTransportConnect, which performs this handshake with the `webtransport` protocol and wraps the result in a session object.

This member is currently available in the Delphi/C++Builder implementation only.

### Get

Sends a synchronous HTTP/3 GET request, returning the response body as a string or writing it to a stream.

```csharp
string Get(string aURL);
void Get(string aURL, Stream aResponseContent);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aURL` | `string` | Absolute URL of the target resource. |
| `aResponseContent` | `Stream` | Stream that receives the response body. |

**Returns:** Response body received from the server, decoded as a string. None. The response body is written to `aResponseContent`. (`string`)

**Remarks**

The call blocks the calling thread until the complete response has been received. When the client is not connected yet, the URL is used to open the QUIC connection first. For a non-blocking request use GetAsync, which delivers the reply on OnResponse.

GET retrieves a representation of the target resource and carries no request body. Use the string overload when the payload is textual (HTML, JSON, XML) and fits comfortably in memory, and the stream overload to download binary or large content straight into a `TFileStream` or `TMemoryStream` without building an intermediate string.

The amount of body data accepted can be capped with MaxResponseSize. This client does not follow redirects automatically, so a 3xx status must be handled by the caller.

**Example**

```csharp
string vJSON = oClient.Get("https://api.example.com/v1/users");



// stream overload

using (var oStream = File.Create("file.bin"))

    oClient.Get("https://api.example.com/v1/file.bin", oStream);
```

### GetAsync

Sends a non-blocking HTTP/3 GET request; the reply arrives on OnResponse.

```csharp
void GetAsync(string aURL);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aURL` | `string` | Absolute URL of the target resource. |

**Remarks**

The request runs on a background thread and the method returns immediately. The reply is delivered on OnResponse, and a failure is reported on OnError.

GET retrieves a representation of the target resource and carries no request body.

The synchronous counterpart is Get, which blocks and returns the body directly.

The events fire on the background worker thread that carried out the request, not on the main thread. Synchronise before touching VCL or FMX controls from the handler.

**Example**

```csharp
oClient.OnResponse += OnResponseEvent;

oClient.GetAsync("https://api.example.com/v1/items");
```

### Head

Sends a synchronous HTTP/3 HEAD request and returns the response object with the status and headers.

```csharp
TsgcHTTP3Response Head(string aURL);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aURL` | `string` | Absolute URL of the resource whose headers are requested. |

**Returns:** The response object, exposing the status code and the response headers. (`TsgcHTTP3Response`)

**Remarks**

HEAD requests only the metadata of a resource: the server returns the status and headers but no body, exactly as it would for a Get on the same URL. Use it to check whether a resource exists, to read its `content-length` or `content-type`, or to test cache validators without transferring the payload.

The call blocks until the response has been received and returns a `TsgcHTTP3Response` whose `StatusCode` and `Headers` are populated. Unlike the other verbs, Head returns the response object itself rather than a string, and it has no asynchronous counterpart and no stream overload.

**Example**

```csharp
TsgcHTTP3Response oResponse = oClient.Head("https://api.example.com/v1/file.bin");

Console.WriteLine(oResponse.StatusCode);
```

### OptionsAsync

Sends a non-blocking HTTP/3 OPTIONS request; the reply arrives on OnResponse.

```csharp
void OptionsAsync(string aURL);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aURL` | `string` | Absolute URL of the target resource. |

**Remarks**

The request runs on a background thread and the method returns immediately. The reply is delivered on OnResponse, and a failure is reported on OnError.

OPTIONS asks the server which methods and capabilities the target resource supports. Note the synchronous counterpart is named RequestOptions, because `Options` collides with an existing identifier in Delphi and C++Builder.

The synchronous counterpart is RequestOptions, which blocks and returns the body directly.

The events fire on the background worker thread that carried out the request, not on the main thread. Synchronise before touching VCL or FMX controls from the handler.

**Example**

```csharp
oClient.OnResponse += OnResponseEvent;

oClient.OptionsAsync("https://api.example.com/v1/items");
```

### Patch

Sends a synchronous HTTP/3 PATCH request carrying a partial-update payload.

```csharp
string Patch(string aURL, string aData, string aContentType);
void Patch(string aURL, Stream aSource, Stream aResponseContent);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aURL` | `string` | Absolute URL of the target resource. |
| `aData` | `string` | Request body. It is encoded as UTF-8 before being sent in the HTTP/3 DATA frame. |
| `aContentType` | `string` | Value of the `content-type` request header. Defaults to `application/json`. |
| `aSource` | `Stream` | Stream read in full from position 0 and sent as the request body. May be `nil` to send an empty body. |
| `aResponseContent` | `Stream` | Stream that receives the response body. |

**Returns:** Response body received from the server, decoded as a string. None. The response body is written to `aResponseContent`. (`string`)

**Remarks**

The call blocks the calling thread until the complete response has been received. When the client is not connected yet, the URL is used to open the QUIC connection first. For a non-blocking request use PatchAsync, which delivers the reply on OnResponse.

PATCH applies a partial modification to the target resource, so only the changed fields travel in the body. Unlike Put it is not required to be idempotent. The string overload defaults `aContentType` to `application/json`.

The stream overload always sends `content-type: application/octet-stream`. It does not accept an `aContentType` parameter, so when the server requires a specific media type use the string overload instead.

**Example**

```csharp
string vBody = "{\"email\": \"john@example.com\"}";

string vResponse = oClient.Patch("https://api.example.com/v1/users/1", vBody);
```

### PatchAsync

Sends a non-blocking HTTP/3 PATCH request; the reply arrives on OnResponse.

```csharp
void PatchAsync(string aURL, string aData, string aContentType);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aURL` | `string` | Absolute URL of the target resource. |
| `aData` | `string` | Request body. It is encoded as UTF-8 before being sent. |
| `aContentType` | `string` | Value of the `content-type` request header. Defaults to `application/json`. |

**Remarks**

The request runs on a background thread and the method returns immediately. The reply is delivered on OnResponse, and a failure is reported on OnError.

PATCH applies a partial modification to the target resource.

The synchronous counterpart is Patch, which blocks and returns the body directly.

The events fire on the background worker thread that carried out the request, not on the main thread. Synchronise before touching VCL or FMX controls from the handler.

**Example**

```csharp
oClient.OnResponse += OnResponseEvent;

oClient.PatchAsync("https://api.example.com/v1/items", "{}");
```

### Post

Sends a synchronous HTTP/3 POST request with a request body.

```csharp
string Post(string aURL, string aData, string aContentType);
void Post(string aURL, Stream aSource, Stream aResponseContent);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aURL` | `string` | Absolute URL of the target resource. |
| `aData` | `string` | Request body. It is encoded as UTF-8 before being sent in the HTTP/3 DATA frame. |
| `aContentType` | `string` | Value of the `content-type` request header. Defaults to `application/x-www-form-urlencoded`. |
| `aSource` | `Stream` | Stream read in full from position 0 and sent as the request body. May be `nil` to send an empty body. |
| `aResponseContent` | `Stream` | Stream that receives the response body. |

**Returns:** Response body received from the server, decoded as a string. None. The response body is written to `aResponseContent`. (`string`)

**Remarks**

The call blocks the calling thread until the complete response has been received. When the client is not connected yet, the URL is used to open the QUIC connection first. For a non-blocking request use PostAsync, which delivers the reply on OnResponse.

POST submits data to the target resource, typically to create a record or to invoke a server-side action. The string overload encodes `aData` as UTF-8 and defaults `aContentType` to `application/x-www-form-urlencoded`, so pass `application/json` explicitly when posting JSON.

The stream overload always sends `content-type: application/octet-stream`. It does not accept an `aContentType` parameter, so when the server requires a specific media type use the string overload instead.

**Example**

```csharp
string vBody = "{\"name\": \"John\"}";

string vResponse = oClient.Post("https://api.example.com/v1/users", vBody,

  "application/json");
```

### PostAsync

Sends a non-blocking HTTP/3 POST request; the reply arrives on OnResponse.

```csharp
void PostAsync(string aURL, string aData, string aContentType);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aURL` | `string` | Absolute URL of the target resource. |
| `aData` | `string` | Request body. It is encoded as UTF-8 before being sent. |
| `aContentType` | `string` | Value of the `content-type` request header. Defaults to `application/x-www-form-urlencoded`. |

**Remarks**

The request runs on a background thread and the method returns immediately. The reply is delivered on OnResponse, and a failure is reported on OnError.

POST submits data to the target resource, typically to create a record or to invoke a server-side action.

The synchronous counterpart is Post, which blocks and returns the body directly.

The events fire on the background worker thread that carried out the request, not on the main thread. Synchronise before touching VCL or FMX controls from the handler.

**Example**

```csharp
oClient.OnResponse += OnResponseEvent;

oClient.PostAsync("https://api.example.com/v1/items", "{}");
```

### Put

Sends a synchronous HTTP/3 PUT request with a request body.

```csharp
string Put(string aURL, string aData, string aContentType);
void Put(string aURL, Stream aSource, Stream aResponseContent);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aURL` | `string` | Absolute URL of the target resource. |
| `aData` | `string` | Request body. It is encoded as UTF-8 before being sent in the HTTP/3 DATA frame. |
| `aContentType` | `string` | Value of the `content-type` request header. Defaults to `application/json`. |
| `aSource` | `Stream` | Stream read in full from position 0 and sent as the request body. May be `nil` to send an empty body. |
| `aResponseContent` | `Stream` | Stream that receives the response body. |

**Returns:** Response body received from the server, decoded as a string. None. The response body is written to `aResponseContent`. (`string`)

**Remarks**

The call blocks the calling thread until the complete response has been received. When the client is not connected yet, the URL is used to open the QUIC connection first. For a non-blocking request use PutAsync, which delivers the reply on OnResponse.

PUT replaces the target resource with the supplied representation and is idempotent, so repeating an identical PUT has the same effect as sending it once. The string overload defaults `aContentType` to `application/json`.

The stream overload always sends `content-type: application/octet-stream`. It does not accept an `aContentType` parameter, so when the server requires a specific media type use the string overload instead.

**Example**

```csharp
string vBody = "{\"name\": \"John\"}";

string vResponse = oClient.Put("https://api.example.com/v1/users/1", vBody);
```

### PutAsync

Sends a non-blocking HTTP/3 PUT request; the reply arrives on OnResponse.

```csharp
void PutAsync(string aURL, string aData, string aContentType);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aURL` | `string` | Absolute URL of the target resource. |
| `aData` | `string` | Request body. It is encoded as UTF-8 before being sent. |
| `aContentType` | `string` | Value of the `content-type` request header. Defaults to `application/json`. |

**Remarks**

The request runs on a background thread and the method returns immediately. The reply is delivered on OnResponse, and a failure is reported on OnError.

PUT replaces the target resource with the supplied representation.

The synchronous counterpart is Put, which blocks and returns the body directly.

The events fire on the background worker thread that carried out the request, not on the main thread. Synchronise before touching VCL or FMX controls from the handler.

**Example**

```csharp
oClient.OnResponse += OnResponseEvent;

oClient.PutAsync("https://api.example.com/v1/items", "{}");
```

### QPACKDynamicInserts

Returns how many QPACK dynamic-table insertions the request encoder has performed.

```csharp
int QPACKDynamicInserts();
```

**Returns:** Total number of entries the encoder has inserted into the QPACK dynamic table on this connection. (`int`)

**Remarks**

QPACK (RFC 9204) is the header-compression scheme of HTTP/3. Beyond a static table of common header fields, it keeps a dynamic table of entries seen on the connection so later requests can reference them by index instead of resending the literal text. This method reports how many such insertions the client encoder has made since the connection was opened.

The counter is a diagnostic aid: a healthy value that grows over the first requests and then levels off means repeated headers are being compressed by reference. A value that stays at zero means every header is being sent literally, which usually indicates the peer advertised a `SETTINGS_QPACK_MAX_TABLE_CAPACITY` of zero. Compare it against PeerSettings to confirm.

The counter is never reset while the connection is open and starts again from zero on a new connection.

This member is currently available in the Delphi/C++Builder implementation only.

### Query

Sends a synchronous HTTP/3 QUERY request, a safe and idempotent verb that carries a request body.

```csharp
string Query(string aURL, string aData, string aContentType);
void Query(string aURL, Stream aSource, Stream aResponseContent);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aURL` | `string` | Absolute URL of the target resource. |
| `aData` | `string` | Request body. It is encoded as UTF-8 before being sent in the HTTP/3 DATA frame. |
| `aContentType` | `string` | Value of the `content-type` request header. Defaults to `application/x-www-form-urlencoded`. |
| `aSource` | `Stream` | Stream read in full from position 0 and sent as the request body. May be `nil` to send an empty body. |
| `aResponseContent` | `Stream` | Stream that receives the response body. |

**Returns:** Response body received from the server, decoded as a string. None. The response body is written to `aResponseContent`. (`string`)

**Remarks**

The call blocks the calling thread until the complete response has been received. When the client is not connected yet, the URL is used to open the QUIC connection first. For a non-blocking request use QueryAsync, which delivers the reply on OnResponse.

QUERY is the IETF HTTP QUERY method. It behaves like Get in that it is safe and idempotent and only asks the server for data, but unlike GET it carries a request body. That makes it the right verb for search and filter operations whose criteria are too large or too structured to fit in a query string, and which would otherwise be forced onto Post and lose cacheability.

The string overload encodes `aData` as UTF-8 and defaults `aContentType` to `application/x-www-form-urlencoded`. The stream overload always sends `content-type: application/octet-stream`. It does not accept an `aContentType` parameter, so when the server requires a specific media type use the string overload instead.

QUERY is a recent addition to HTTP, so confirm the target server implements it before relying on it. A server that does not recognise the method normally answers `405 Method Not Allowed` or `501 Not Implemented`.

**Example**

```csharp
string vBody = "{\"filter\": {\"city\": \"Madrid\"}}";

string vResponse = oClient.Query("https://api.example.com/v1/search", vBody,

  "application/json");
```

### QueryAsync

Sends a non-blocking HTTP/3 QUERY request; the reply arrives on OnResponse.

```csharp
void QueryAsync(string aURL, string aData, string aContentType);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aURL` | `string` | Absolute URL of the target resource. |
| `aData` | `string` | Request body. It is encoded as UTF-8 before being sent. |
| `aContentType` | `string` | Value of the `content-type` request header. Defaults to `application/x-www-form-urlencoded`. |

**Remarks**

The request runs on a background thread and the method returns immediately. The reply is delivered on OnResponse, and a failure is reported on OnError.

QUERY is the IETF HTTP QUERY method: a safe, idempotent request that carries a body, suited to search and filter payloads that do not fit a query string.

The synchronous counterpart is Query, which blocks and returns the body directly.

The events fire on the background worker thread that carried out the request, not on the main thread. Synchronise before touching VCL or FMX controls from the handler.

**Example**

```csharp
oClient.OnResponse += OnResponseEvent;

oClient.QueryAsync("https://api.example.com/v1/items", "{}");
```

### RequestOptions

Sends a synchronous HTTP/3 OPTIONS request to inspect the communication options of a resource.

```csharp
string RequestOptions(string aURL);
void RequestOptions(string aURL, Stream aResponseContent);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aURL` | `string` | Absolute URL of the target resource. |
| `aResponseContent` | `Stream` | Stream that receives the response body. |

**Returns:** Response body received from the server, decoded as a string. None. The response body is written to `aResponseContent`. (`string`)

**Remarks**

The call blocks the calling thread until the complete response has been received. When the client is not connected yet, the URL is used to open the QUIC connection first. For a non-blocking request use OptionsAsync, which delivers the reply on OnResponse.

OPTIONS asks the server which methods and capabilities the target resource supports. The answer is normally carried in the `allow` response header, plus the CORS `access-control-allow-*` headers when the request is a preflight.

The method is named **RequestOptions** rather than `Options` because `Options` collides with an existing identifier in Delphi and C++Builder. The asynchronous counterpart keeps the protocol name and is called OptionsAsync.

**Example**

```csharp
string vResponse = oClient.RequestOptions("https://api.example.com/v1/users");
```

### SetMaxPushId

Sends a MAX_PUSH_ID frame that raises the highest push ID the client will accept.

```csharp
void SetMaxPushId(long aMaxPushId);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aMaxPushId` | `long` | Highest push ID the server is allowed to use. Pass `0` to allow a single push (push ID 0), or a higher value to allow more. |

**Remarks**

SetMaxPushId sends a MAX_PUSH_ID frame on the client control stream, as defined in RFC 9114 Section 7.2.7. Server push is disabled until the client sends this frame, because a server may only push with an ID lower than or equal to the value the client announced. Call it to opt in to server push.

The value is cumulative and may only grow over the life of the connection: a server treats a MAX_PUSH_ID that lowers the limit as a connection error. To stop an individual push that has already been promised, use CancelPush instead.

The method can be called before Connect. When the control stream is not open yet the value is stored and the frame is sent automatically once the connection has been established.

**Example**

```csharp
// accept pushes with ids 0..9

oClient.SetMaxPushId(9);

oClient.Connect("www.example.com", 443);
```

### Trace

Sends a synchronous HTTP/3 TRACE request used as an application-layer loop-back test.

```csharp
string Trace(string aURL);
void Trace(string aURL, Stream aResponseContent);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aURL` | `string` | Absolute URL of the target resource. |
| `aResponseContent` | `Stream` | Stream that receives the response body. |

**Returns:** Response body received from the server, decoded as a string. None. The response body is written to `aResponseContent`. (`string`)

**Remarks**

The call blocks the calling thread until the complete response has been received. When the client is not connected yet, the URL is used to open the QUIC connection first. For a non-blocking request use TraceAsync, which delivers the reply on OnResponse.

TRACE asks the server to echo the received request back to the client, which makes it useful to see what proxies on the path added or rewrote. Many servers disable TRACE for security reasons and answer `405 Method Not Allowed`.

**Example**

```csharp
string vResponse = oClient.Trace("https://www.example.com/");
```

### TraceAsync

Sends a non-blocking HTTP/3 TRACE request; the reply arrives on OnResponse.

```csharp
void TraceAsync(string aURL);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aURL` | `string` | Absolute URL of the target resource. |

**Remarks**

The request runs on a background thread and the method returns immediately. The reply is delivered on OnResponse, and a failure is reported on OnError.

TRACE asks the server to echo the received request back to the client. Many servers disable it and answer `405 Method Not Allowed`.

The synchronous counterpart is Trace, which blocks and returns the body directly.

The events fire on the background worker thread that carried out the request, not on the main thread. Synchronise before touching VCL or FMX controls from the handler.

**Example**

```csharp
oClient.OnResponse += OnResponseEvent;

oClient.TraceAsync("https://api.example.com/v1/items");
```

### TunnelPump

Pumps the QUIC event loop so tunnel data is read and delivered on OnTunnelData.

```csharp
void TunnelPump(int aTimeoutMs);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aTimeoutMs` | `int` | How long to pump, in milliseconds. Pass `0` or a negative value for a single non-blocking pass. |

**Remarks**

A tunnel has no background reader thread, so incoming DATA frames are only picked up while the caller drives the QUIC event loop. TunnelPump does exactly that: it reads from the connection until `aTimeoutMs` has elapsed, firing OnTunnelData for each DATA frame that arrives on the tunnel stream.

Call it periodically from a timer or a dedicated thread for as long as the tunnel is open. Passing `0` performs a single non-blocking read pass, which suits a tight polling loop that also has other work to do.

The method returns immediately when the client is not connected.

This member is currently available in the Delphi/C++Builder implementation only.

### TunnelSend

Sends raw bytes as an HTTP/3 DATA frame on an open Extended CONNECT tunnel.

```csharp
void TunnelSend(byte[] aData);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aData` | `byte[]` | Raw bytes to tunnel. They are wrapped in a single HTTP/3 DATA frame and written to the tunnel stream. |

**Remarks**

TunnelSend writes tunnelled bytes to the stream opened by ExtendedConnect, wrapping them in a DATA frame as required by RFC 9114 Section 4.4. The payload is passed through unchanged, so the framing of whatever protocol runs inside the tunnel is the caller responsibility.

The method is a no-op when no tunnel is established, so check that ExtendedConnect returned True before calling it.

To receive the bytes coming back, call TunnelPump and handle OnTunnelData.

This member is currently available in the Delphi/C++Builder implementation only.

### WebTransportConnect

Establishes a WebTransport session over an Extended CONNECT request.

```csharp
TsgcWebTransportSession WebTransportConnect(string aURL);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aURL` | `string` | Absolute URL of the WebTransport endpoint, for example `https://www.example.com/wt`. |

**Returns:** The established session, or `nil` when the server did not answer with status 200. (`TsgcWebTransportSession`)

**Remarks**

WebTransportConnect performs the WebTransport handshake described in the WebTransport over HTTP/3 draft: it sends an Extended CONNECT request with `:method=CONNECT` and `:protocol=webtransport`, and on `:status=200` wraps the resulting stream in a `TsgcWebTransportSession`. The session ID is the QUIC stream ID of the CONNECT stream.

A WebTransport session uses a dedicated QUIC connection, so any existing connection is closed first and multi-stream mode is enabled on the new one. The call blocks waiting for the server status, bounded by ConnectTimeout, and returns `nil` on any status other than 200. Check ServerSupportsWebTransport first to fail early.

The session supports **streams only**. Datagrams require the RFC 9221 QUIC DATAGRAM extension, which the OpenSSL builtin QUIC engine does not provide. Established sessions are tracked in WebTransportSessions.

Peer-opened streams are not harvested automatically. Call WebTransportProcessEvents periodically while the session is active so incoming streams surface on the session events.

In the .NET implementation this method is available on `net8.0` and later only, and it returns a nullable reference. WebTransport support is compiled in only when the `SGC_WEBTRANSPORT` conditional define is enabled.

**Example**

```csharp
var oSession = oClient.WebTransportConnect("https://www.example.com/wt");

if (oSession != null)

{

    // drive the session so peer streams are harvested

    oClient.WebTransportProcessEvents();

}
```

### WebTransportProcessEvents

Pumps the QUIC connection once so peer-opened WebTransport streams are harvested.

```csharp
void WebTransportProcessEvents();
```

**Remarks**

A WebTransport session has no background reader, so streams the server opens are only picked up while the caller drives the connection. WebTransportProcessEvents performs a single pump: it reads pending QUIC packets, harvests peer-opened streams and routes their data to the matching session, which then raises its own stream events.

Call it periodically from a timer or a worker thread for as long as a session established by WebTransportConnect is active. Unlike TunnelPump it takes no timeout and always returns immediately after one pass, so it is the caller responsibility to keep calling it.

WebTransport support is compiled in only when the `SGC_WEBTRANSPORT` conditional define is enabled.

**Example**

```csharp
void Timer1_Tick(object sender, EventArgs e)

{

    oClient.WebTransportProcessEvents();

}
```

