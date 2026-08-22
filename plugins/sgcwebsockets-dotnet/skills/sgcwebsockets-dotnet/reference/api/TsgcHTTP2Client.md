# TsgcHTTP2Client

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets
delphi unit: sgcHTTP

Add `using esegece.sgcWebSockets;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Properties

| Property | Type |
| --- | --- |
| `int ConnectTimeout { get; set; }` | `int` |
| `string ID { get; set; }` | `string` |
| `long MaxResponseSize { get; set; }` | `long` |
| `bool NoInsecureRedirect { get; set; }` | `bool` |
| `int ReadTimeout { get; set; }` | `int` |
| `bool StripAuthOnCrossHostRedirect { get; set; }` | `bool` |
| `TsgcHTTP2Client_TLSOptions TLSOptions { get; set; }` | [TsgcHTTP2Client_TLSOptions](../types/TsgcHTTP2Client_TLSOptions.md) |
| `string Version { get; }` | `string` |
| `TsgcHTTP2Client_WatchDogOptions WatchDogOptions { get; set; }` | [TsgcHTTP2Client_WatchDogOptions](../types/TsgcHTTP2Client_WatchDogOptions.md) |

## Events

| Event | Handler |
| --- | --- |
| `OnConnect` | [TsgcHTTP2ConnectEvent](../types/TsgcHTTP2ConnectEvent.md) |
| `OnDisconnect` | [TsgcHTTP2DisconnectEvent](../types/TsgcHTTP2DisconnectEvent.md) |
| `OnException` | [TsgcHTTP2ExceptionEvent](../types/TsgcHTTP2ExceptionEvent.md) |
| `OnGoAway` | [TsgcHTTP2GoAwayEvent](../types/TsgcHTTP2GoAwayEvent.md) |
| `OnResponse` | [TsgcHTTP2ResponseEvent](../types/TsgcHTTP2ResponseEvent.md) |

## Methods

| Method | Returns |
| --- | --- |
| `string Connect(string aURL)` | `string` |
| `int ConnectAsync(string aURL)` | `int` |
| `string Delete(string aURL)` | `string` |
| `int Disconnect()` | `int` |
| `string Get(string aURL)` | `string` |
| `int GetAsync(string aURL)` | `int` |
| `int Head(string aURL)` | `int` |
| `string Options(string aURL)` | `string` |
| `string Patch(string aURL, string aBody)` | `string` |
| `int Ping()` | `int` |
| `string Post(string aURL, string aBody)` | `string` |
| `int PostAsync(string aURL, string aBody)` | `int` |
| `string Put(string aURL, string aBody)` | `string` |

