# TsgcHTTP2ConnectionClient

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets

## Properties

| Property | Type |
| --- | --- |
| `string Host { get; }` | `string` |
| `bool NoInsecureRedirect { get; set; }` | `bool` |
| `int Port { get; }` | `int` |
| `TsgcHTTP2Response Response { get; }` | [TsgcHTTP2Response](TsgcHTTP2Response.md) |
| `bool StripAuthOnCrossHostRedirect { get; set; }` | `bool` |
| `bool TLS { get; set; }` | `bool` |

## Methods

| Method | Returns |
| --- | --- |
| `void CancelStream(int aStreamIdentifier, Th2ErrorCodes aError)` | `void` |
| `void Close(Th2ErrorCodes aCode, string aDescription)` | `void` |
| `void Disconnect()` | `void` |
| `void Ping()` | `void` |

