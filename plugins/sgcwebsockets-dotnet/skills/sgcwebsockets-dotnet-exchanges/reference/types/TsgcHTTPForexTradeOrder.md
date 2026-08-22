# TsgcHTTPForexTradeOrder

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets

## Properties

| Property | Type |
| --- | --- |
| `TsgcForexApplicability Applicability { get; set; }` | [TsgcForexApplicability](TsgcForexApplicability.md) |
| `string AuditId { get; set; }` | `string` |
| `bool AutoRollover { get; set; }` | `bool` |
| `double BidPrice { get; set; }` | `double` |
| `string Close { get; set; }` | `string` |
| `string Currency { get; set; }` | `string` |
| `TsgcForexDirection Direction { get; set; }` | [TsgcForexDirection](TsgcForexDirection.md) |
| `DateTime ExpiryDateTimeUTC { get; set; }` | `DateTime` |
| `TsgcHTTPForexIfDone IfDone { get; set; }` | [TsgcHTTPForexIfDone](TsgcHTTPForexIfDone.md) |
| `DateTime LastChangedDateTimeUTC { get; set; }` | `DateTime` |
| `long MarketId { get; set; }` | `long` |
| `string MarketName { get; set; }` | `string` |
| `double OfferPrice { get; set; }` | `double` |
| `long OrderId { get; set; }` | `long` |
| `string OrderReference { get; set; }` | `string` |
| `TsgcForexPositionMethodId PositionMethodId { get; set; }` | [TsgcForexPositionMethodId](TsgcForexPositionMethodId.md) |
| `int PriceTolerance { get; set; }` | `int` |
| `double Quantity { get; set; }` | `double` |
| `string QuoteId { get; set; }` | `string` |
| `string Reference { get; set; }` | `string` |
| `string Source { get; set; }` | `string` |
| `long TradingAccountId { get; set; }` | `long` |
| `double TriggerPrice { get; set; }` | `double` |

## Methods

| Method | Returns |
| --- | --- |
| `string GetJSON()` | `string` |

