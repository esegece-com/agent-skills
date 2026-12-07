# TsgcHTTP1Client

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets

## Properties

| Property | Type |
| --- | --- |
| `bool AllowCookies { get; set; }` | `bool` |
| `TsgcIdHTTPAuthentication_Options Authentication { get; set; }` | `TsgcIdHTTPAuthentication_Options` |
| `int ConnectTimeout { get; set; }` | `int` |
| `string ForcedHost { get; set; }` | `string` |
| `bool HandleRedirects { get; set; }` | `bool` |
| `bool KeepAlive { get; set; }` | `bool` |
| `bool Log { get; set; }` | `bool` |
| `TsgcHttpLogFile LogOptions { get; set; }` | `TsgcHttpLogFile` |
| `bool NoInsecureRedirect { get; set; }` | `bool` |
| `TwsNotifyEvent NotifyEvents { get; set; }` | [TwsNotifyEvent](TwsNotifyEvent.md) |
| `TsgcHTTPProxy_Options Proxy { get; set; }` | [TsgcHTTPProxy_Options](TsgcHTTPProxy_Options.md) |
| `int ReadTimeout { get; set; }` | `int` |
| `int RedirectMaximum { get; set; }` | `int` |
| `bool RejectPublicSuffixCookies { get; set; }` | `bool` |
| `TsgcHTTPClientRequest Request { get; set; }` | `TsgcHTTPClientRequest` |
| `TsgcHTTPResponse Response { get; set; }` | `TsgcHTTPResponse` |
| `TsgcIdHTTPRetry_Options RetryOptions { get; set; }` | `TsgcIdHTTPRetry_Options` |
| `bool StripAuthOnCrossHostRedirect { get; set; }` | `bool` |
| `TsgcHTTPTLS_Options TLSOptions { get; set; }` | [TsgcHTTPTLS_Options](TsgcHTTPTLS_Options.md) |
| `bool UseChunkedTransferEncoding { get; set; }` | `bool` |
| `bool UseExpect100Continue { get; set; }` | `bool` |
| `string Version { get; }` | `string` |

## Events

| Event | Handler |
| --- | --- |
| `OnAsyncException` | `TsgcThreadExceptionEvent` |
| `OnAsyncResult` | `TsgcHTTPAsyncResultEvent` |
| `OnSChannelVerifyPeer` | [TsgcSChannelOnVerifyPeerEvent](TsgcSChannelOnVerifyPeerEvent.md) |
| `OnSSEMessage` | `TsgcHTTPSSEMessageEvent` |
| `OnSSLAfterCreateHandler` | [TsgcHTTPSSLAfterCreateHandlerEvent](TsgcHTTPSSLAfterCreateHandlerEvent.md) |
| `OnSSLGetHandler` | [TsgcHTTPSSLGetHandlerEvent](TsgcHTTPSSLGetHandlerEvent.md) |
| `OnSSLVerifyPeer` | `TsgcHTTPSSLVerifyPeerEvent` |

## Methods

| Method | Returns |
| --- | --- |
| `string Delete(string AURL)` | `string` |
| `void Delete(string AURL, Stream AResponseContent)` | `void` |
| `string Delete(string AURL, string aBody)` | `string` |
| `void DeleteAsync(string AURL, Stream AResponseContent)` | `void` |
| `void Disconnect()` | `void` |
| `void Dispose()` | `void` |
| `string Get(string AURL)` | `string` |
| `void Get(string AURL, Stream AResponseContent)` | `void` |
| `void GetAsync(string AURL, Stream AResponseContent)` | `void` |
| `Task<string> GetFuture(string AURL, CancellationToken aCancellationToken)` | `Task<string>` |
| `void GetSSE(string AURL, string aCharset)` | `void` |
| `void Head(string AURL)` | `void` |
| `string Options(string AURL)` | `string` |
| `void Options(string AURL, Stream AResponseContent)` | `void` |
| `void OptionsAsync(string AURL, Stream AResponseContent)` | `void` |
| `string Patch(string AURL, Stream aSource)` | `string` |
| `string Post(string AURL, Stream aSource)` | `string` |
| `string Post(string AURL, List<string> aSource)` | `string` |
| `void Post(string AURL, Stream aSource, Stream AResponseContent)` | `void` |
| `void PostAsync(string AURL, Stream aSource, Stream AResponseContent)` | `void` |
| `Task<string> PostFuture(string AURL, Stream aData, CancellationToken aCancellationToken)` | `Task<string>` |
| `void PostSSE(string AURL, Stream aBody, string aCharset)` | `void` |
| `string Put(string AURL, Stream aSource)` | `string` |
| `void Put(string AURL, Stream aSource, Stream AResponseContent)` | `void` |
| `void PutAsync(string AURL, Stream aSource, Stream AResponseContent)` | `void` |
| `string Query(string AURL, Stream aSource)` | `string` |
| `void Query(string AURL, Stream aSource, Stream AResponseContent)` | `void` |
| `void QueryAsync(string AURL, Stream aSource, Stream AResponseContent)` | `void` |
| `string Trace(string AURL)` | `string` |

