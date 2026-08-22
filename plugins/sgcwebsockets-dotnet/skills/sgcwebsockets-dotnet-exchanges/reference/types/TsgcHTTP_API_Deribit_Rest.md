# TsgcHTTP_API_Deribit_Rest

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets

## Properties

| Property | Type |
| --- | --- |
| `string ID { get; set; }` | `string` |
| `string Version { get; }` | `string` |

## Methods

| Method | Returns |
| --- | --- |
| `string Authenticate()` | `string` |
| `string GetAccountSummary(string aCurrency, bool aExtended)` | `string` |
| `string GetInstruments(string aCurrency, string aKind)` | `string` |
| `string GetOrderBook(string aInstrumentName, int aDepth)` | `string` |
| `string GetTicker(string aInstrumentName)` | `string` |
| `string GetTrades(string aInstrumentName, int aCount)` | `string` |

