# TsgcHTTP_WebPush_Client

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets

## Properties

| Property | Type |
| --- | --- |
| `string ID { get; set; }` | `string` |
| `int MaxChunkSize { get; set; }` | `int` |
| `long MaxResponseSize { get; set; }` | `long` |
| `bool NoInsecureRedirect { get; set; }` | `bool` |
| `bool RejectPublicSuffixCookies { get; set; }` | `bool` |
| `bool StripAuthOnCrossHostRedirect { get; set; }` | `bool` |
| `bool UseChunkedTransferEncoding { get; set; }` | `bool` |
| `bool UseExpect100Continue { get; set; }` | `bool` |
| `TsgcHTTPWebPush_VAPID_Options VAPID { get; set; }` | [TsgcHTTPWebPush_VAPID_Options](TsgcHTTPWebPush_VAPID_Options.md) |
| `string Version { get; }` | `string` |
| `TsgcHTTPWebPush_Options WebPushOptions { get; set; }` | [TsgcHTTPWebPush_Options](TsgcHTTPWebPush_Options.md) |

## Events

| Event | Handler |
| --- | --- |
| `OnException` | [TsgcHTTPWebPushExceptionHandler](TsgcHTTPWebPushExceptionHandler.md) |

## Methods

| Method | Returns |
| --- | --- |
| `void SendNotification(string Endpoint, string PublicKey, string AuthSecret, string Text)` | `void` |

