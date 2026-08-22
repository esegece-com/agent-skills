# TsgcHTTP_API_CryptoCom_Rest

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
| `string GetAccountSummary(string aCurrency)` | `string` |
| `string GetInstruments()` | `string` |
| `string GetOrderBook(string aInstrumentName, int aDepth)` | `string` |
| `string GetTicker(string aInstrumentName)` | `string` |
| `string GetTrades(string aInstrumentName, int aCount)` | `string` |

