# TsgcHTTP3Client

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets
delphi unit: sgcQUIC

Add `using esegece.sgcWebSockets;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Properties

| Property | Type |
| --- | --- |
| `int ConnectTimeout { get; set; }` | `int` |
| `string Host { get; }` | `string` |
| `long MaxResponseSize { get; set; }` | `long` |
| `long NextStreamId { get; }` | `long` |
| `TwsNotifyEvent NotifyEvents { get; set; }` | [TwsNotifyEvent](../types/TwsNotifyEvent.md) |
| `long PeerControlStreamId { get; }` | `long` |
| `TsgcHTTP3Settings PeerSettings { get; }` | [TsgcHTTP3Settings](../types/TsgcHTTP3Settings.md) |
| `int Port { get; }` | `int` |
| `int ReadTimeout { get; set; }` | `int` |
| `bool ServerSupportsWebTransport { get; }` | `bool` |
| `TsgcHTTP3Settings Settings { get; set; }` | [TsgcHTTP3Settings](../types/TsgcHTTP3Settings.md) |
| `TsgcHTTP3SSLOptions TLSOptions { get; set; }` | [TsgcHTTP3SSLOptions](../types/TsgcHTTP3SSLOptions.md) |
| `string UserAgent { get; set; }` | `string` |
| `string Version { get; }` | `string` |
| `TsgcWebTransportSessions WebTransportSessions { get; }` | [TsgcWebTransportSessions](../types/TsgcWebTransportSessions.md) |

## Events

| Event | Handler |
| --- | --- |
| `OnAltSvc` | [TsgcAltSvcEvent](../types/TsgcAltSvcEvent.md) |
| `OnConnect` | `EventHandler` |
| `OnDisconnect` | `EventHandler` |
| `OnError` | [TsgcHTTP3ErrorEvent](../types/TsgcHTTP3ErrorEvent.md) |
| `OnGoAway` | [TsgcHTTP3GoAwayEvent](../types/TsgcHTTP3GoAwayEvent.md) |
| `OnHTTP3BeforeRequest` | [TsgcHTTP3BeforeRequestEvent](../types/TsgcHTTP3BeforeRequestEvent.md) |
| `OnHTTP3Exception` | [TsgcHTTP3ExceptionEvent](../types/TsgcHTTP3ExceptionEvent.md) |
| `OnPush` | [TsgcHTTP3PushEvent](../types/TsgcHTTP3PushEvent.md) |
| `OnPushPromise` | [TsgcHTTP3PushPromiseEvent](../types/TsgcHTTP3PushPromiseEvent.md) |
| `OnResponse` | [TsgcHTTP3ResponseEvent](../types/TsgcHTTP3ResponseEvent.md) |
| `OnTunnelData` | [TsgcHTTP3TunnelDataEvent](../types/TsgcHTTP3TunnelDataEvent.md) |

## Methods

| Method | Returns |
| --- | --- |
| `int BlockedThenResumedCount()` | `int` |
| `void CancelPush(long aPushId)` | `void` |
| `void Connect(string aHost, int aPort)` | `void` |
| `string Connect(string aURL)` | `string` |
| `void ConnectAsync(string aURL)` | `void` |
| `bool Connected()` | `bool` |
| `string Delete(string aURL)` | `string` |
| `void Delete(string aURL, Stream aResponseContent)` | `void` |
| `void DeleteAsync(string aURL)` | `void` |
| `void Disconnect()` | `void` |
| `void Dispose()` | `void` |
| `bool ExtendedConnect(string aURL, string aProtocol)` | `bool` |
| `string Get(string aURL)` | `string` |
| `void Get(string aURL, Stream aResponseContent)` | `void` |
| `void GetAsync(string aURL)` | `void` |
| `TsgcHTTP3Response Head(string aURL)` | [TsgcHTTP3Response](../types/TsgcHTTP3Response.md) |
| `void OptionsAsync(string aURL)` | `void` |
| `string Patch(string aURL, string aData, string aContentType)` | `string` |
| `void Patch(string aURL, Stream aSource, Stream aResponseContent)` | `void` |
| `void PatchAsync(string aURL, string aData, string aContentType)` | `void` |
| `string Post(string aURL, string aData, string aContentType)` | `string` |
| `void Post(string aURL, Stream aSource, Stream aResponseContent)` | `void` |
| `void PostAsync(string aURL, string aData, string aContentType)` | `void` |
| `string Put(string aURL, string aData, string aContentType)` | `string` |
| `void Put(string aURL, Stream aSource, Stream aResponseContent)` | `void` |
| `void PutAsync(string aURL, string aData, string aContentType)` | `void` |
| `int QPACKDynamicInserts()` | `int` |
| `string Query(string aURL, string aData, string aContentType)` | `string` |
| `void Query(string aURL, Stream aSource, Stream aResponseContent)` | `void` |
| `void QueryAsync(string aURL, string aData, string aContentType)` | `void` |
| `string RequestOptions(string aURL)` | `string` |
| `void RequestOptions(string aURL, Stream aResponseContent)` | `void` |
| `void SetMaxPushId(long aMaxPushId)` | `void` |
| `string Trace(string aURL)` | `string` |
| `void Trace(string aURL, Stream aResponseContent)` | `void` |
| `void TraceAsync(string aURL)` | `void` |
| `void TunnelPump(int aTimeoutMs)` | `void` |
| `void TunnelSend(byte[] aData)` | `void` |
| `TsgcWebTransportSession WebTransportConnect(string aURL)` | [TsgcWebTransportSession](../types/TsgcWebTransportSession.md) |
| `void WebTransportProcessEvents()` | `void` |

