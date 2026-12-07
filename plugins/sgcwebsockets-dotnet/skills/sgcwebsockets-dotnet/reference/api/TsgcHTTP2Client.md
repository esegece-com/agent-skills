# TsgcHTTP2Client

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets
delphi unit: sgcHTTP

Add `using esegece.sgcWebSockets;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Properties

| Property | Type |
| --- | --- |
| `bool Active { get; set; }` | `bool` |
| `TsgcHTTP2_Authentication_Options Authentication { get; set; }` | [TsgcHTTP2_Authentication_Options](../types/TsgcHTTP2_Authentication_Options.md) |
| `int ConnectTimeout { get; set; }` | `int` |
| `TsgcHTTP2ConnectionClient HTTP2Connection { get; }` | [TsgcHTTP2ConnectionClient](../types/TsgcHTTP2ConnectionClient.md) |
| `TsgcWSHTTP2Client_Options HTTP2Options { get; set; }` | [TsgcWSHTTP2Client_Options](../types/TsgcWSHTTP2Client_Options.md) |
| `TsgcTCPHeartBeat_Options HeartBeat { get; set; }` | [TsgcTCPHeartBeat_Options](../types/TsgcTCPHeartBeat_Options.md) |
| `string Host { get; set; }` | `string` |
| `TwsIPVersion IPVersion { get; set; }` | [TwsIPVersion](../types/TwsIPVersion.md) |
| `TsgcTCPLogFile LogFile { get; set; }` | [TsgcTCPLogFile](../types/TsgcTCPLogFile.md) |
| `TwsNotifyEvent NotifyEvents { get; set; }` | [TwsNotifyEvent](../types/TwsNotifyEvent.md) |
| `int Port { get; set; }` | `int` |
| `TsgcHTTPProxy_Options Proxy { get; set; }` | [TsgcHTTPProxy_Options](../types/TsgcHTTPProxy_Options.md) |
| `int ReadTimeout { get; set; }` | `int` |
| `TsgcHTTP2Request Request { get; set; }` | [TsgcHTTP2Request](../types/TsgcHTTP2Request.md) |
| `int RequestMaxRetries { get; set; }` | `int` |
| `TsgcHTTP2Response Response { get; }` | [TsgcHTTP2Response](../types/TsgcHTTP2Response.md) |
| `TsgcHTTP2Settings Settings { get; set; }` | [TsgcHTTP2Settings](../types/TsgcHTTP2Settings.md) |
| `bool TLS { get; set; }` | `bool` |
| `TsgcHTTPTLS_Options TLSOptions { get; set; }` | [TsgcHTTPTLS_Options](../types/TsgcHTTPTLS_Options.md) |
| `TsgcTCPThrottle Throttle { get; set; }` | [TsgcTCPThrottle](../types/TsgcTCPThrottle.md) |
| `string Version { get; }` | `string` |
| `TsgcTCPWatchDog_Options WatchDog { get; set; }` | [TsgcTCPWatchDog_Options](../types/TsgcTCPWatchDog_Options.md) |

## Events

| Event | Handler |
| --- | --- |
| `OnHTTP2Authorization` | [TsgcHTTP2ClientAuthorizationEvent](../types/TsgcHTTP2ClientAuthorizationEvent.md) |
| `OnHTTP2BeforeRequest` | [TsgcHTTPClientBeforeRequestEvent](../types/TsgcHTTPClientBeforeRequestEvent.md) |
| `OnHTTP2Connect` | [TsgcHTTP2ClientConnectEvent](../types/TsgcHTTP2ClientConnectEvent.md) |
| `OnHTTP2Disconnect` | [TsgcHTTP2ClientDisconnectEvent](../types/TsgcHTTP2ClientDisconnectEvent.md) |
| `OnHTTP2Exception` | [TsgcHTTP2ClientExceptionEvent](../types/TsgcHTTP2ClientExceptionEvent.md) |
| `OnHTTP2GoAway` | [TsgcHTTP2ClientGoAwayEvent](../types/TsgcHTTP2ClientGoAwayEvent.md) |
| `OnHTTP2PendingRequests` | [TsgcHTTP2ClientPendingRequestsEvent](../types/TsgcHTTP2ClientPendingRequestsEvent.md) |
| `OnHTTP2PushPromise` | [TsgcHTTP2ClientPushPromiseEvent](../types/TsgcHTTP2ClientPushPromiseEvent.md) |
| `OnHTTP2RSTStream` | [TsgcHTTP2ClientRSTStreamEvent](../types/TsgcHTTP2ClientRSTStreamEvent.md) |
| `OnHTTP2Response` | [TsgcHTTP2ClientResponseEvent](../types/TsgcHTTP2ClientResponseEvent.md) |
| `OnHTTP2ResponseFragment` | [TsgcHTTP2ClientResponseFragmentEvent](../types/TsgcHTTP2ClientResponseFragmentEvent.md) |
| `OnSSLAfterCreateHandler` | [TsgcHTTPSSLAfterCreateHandlerEvent](../types/TsgcHTTPSSLAfterCreateHandlerEvent.md) |
| `OnSSLGetHandler` | [TsgcHTTPSSLGetHandlerEvent](../types/TsgcHTTPSSLGetHandlerEvent.md) |

## Methods

| Method | Returns |
| --- | --- |
| `void Close(Th2ErrorCodes aCode, string aDescription)` | `void` |
| `string Connect(string aURL)` | `string` |
| `void Connect(string aURL, Stream aResponseContent)` | `void` |
| `void ConnectAsync(string aURL)` | `void` |
| `string Delete(string aURL)` | `string` |
| `void Delete(string aURL, Stream aResponseContent)` | `void` |
| `void DeleteAsync(string aURL)` | `void` |
| `void Disconnect()` | `void` |
| `void Dispose()` | `void` |
| `string Get(string aURL)` | `string` |
| `void Get(string aURL, Stream aResponseContent)` | `void` |
| `void GetAsync(string aURL)` | `void` |
| `Task<string> GetFuture(string aURL, CancellationToken aCancellationToken)` | `Task<string>` |
| `void Head(string aURL)` | `void` |
| `string Options(string aURL)` | `string` |
| `void Options(string aURL, Stream aResponseContent)` | `void` |
| `void OptionsAsync(string aURL)` | `void` |
| `string Patch(string aURL, Stream aSource)` | `string` |
| `void Patch(string aURL, Stream aSource, Stream aResponseContent)` | `void` |
| `void PatchAsync(string aURL, Stream aSource)` | `void` |
| `void Ping()` | `void` |
| `string Post(string aURL, Stream aSource)` | `string` |
| `void Post(string aURL, Stream aSource, Stream aResponseContent)` | `void` |
| `void PostAsync(string aURL, Stream aSource)` | `void` |
| `Task<string> PostFuture(string aURL, Stream aData, CancellationToken aCancellationToken)` | `Task<string>` |
| `string Put(string aURL, Stream aSource)` | `string` |
| `void Put(string aURL, Stream aSource, Stream aResponseContent)` | `void` |
| `void PutAsync(string aURL, Stream aSource)` | `void` |
| `string Query(string aURL, Stream aSource)` | `string` |
| `void Query(string aURL, Stream aSource, Stream aResponseContent)` | `void` |
| `void QueryAsync(string aURL, Stream aSource)` | `void` |
| `string Trace(string aURL)` | `string` |
| `void Trace(string aURL, Stream aResponseContent)` | `void` |
| `void TraceAsync(string aURL)` | `void` |

