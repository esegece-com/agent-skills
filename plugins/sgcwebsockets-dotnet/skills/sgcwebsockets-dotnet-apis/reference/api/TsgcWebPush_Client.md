# TsgcWebPush_Client

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets
delphi unit: sgcHTTP

Add `using esegece.sgcWebSockets;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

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
| `TsgcHTTPWebPush_VAPID_Options VAPID { get; set; }` | [TsgcHTTPWebPush_VAPID_Options](../types/TsgcHTTPWebPush_VAPID_Options.md) |
| `string Version { get; }` | `string` |
| `TsgcHTTPWebPush_Options WebPushOptions { get; set; }` | [TsgcHTTPWebPush_Options](../types/TsgcHTTPWebPush_Options.md) |

## Events

| Event | Handler |
| --- | --- |
| `OnException` | [TsgcHTTPWebPushExceptionHandler](../types/TsgcHTTPWebPushExceptionHandler.md) |

## Methods

| Method | Returns |
| --- | --- |
| `void SendNotification(string Endpoint, string PublicKey, string AuthSecret, string Text)` | `void` |

