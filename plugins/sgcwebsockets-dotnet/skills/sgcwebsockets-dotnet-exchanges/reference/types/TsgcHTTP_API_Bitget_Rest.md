# TsgcHTTP_API_Bitget_Rest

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
| `string GetAccountAssets(string aProductType, string aCoin)` | `string` |
| `string GetOrderBook(string aSymbol, string aProductType, string aLimit)` | `string` |
| `string GetServerTime()` | `string` |
| `string GetTickers(string aProductType, string aSymbol)` | `string` |

