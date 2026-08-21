# TsgcHTTPForexStopLimitOrder

kind: class
unit: sgcHTTP_API_Forex

## Properties

| Delphi | Type |
| --- | --- |
| `MarketId: Int64` | `Int64` |
| `MarketName: string` | `string` |
| `TradingAccountId: Int64` | `Int64` |
| `Direction: TsgcForexDirection` | [TsgcForexDirection](./TsgcForexDirection.md) |
| `Quantity: Double` | `Double` |
| `TriggerPrice: Double` | `Double` |
| `BidPrice: Double` | `Double` |
| `OfferPrice: Double` | `Double` |
| `Applicability: TsgcForexApplicability` | [TsgcForexApplicability](./TsgcForexApplicability.md) |
| `ExpiryDateTimeUTC: TDateTime` | `TDateTime` |
| `OrderId: Int64` | `Int64` |
| `IfDone: TsgcHTTPForexIfDone (read-only)` | [TsgcHTTPForexIfDone](./TsgcHTTPForexIfDone.md) |
| `OcoOrder: Int64` | `Int64` |
| `AuditId: string` | `string` |
| `Reference: string` | `string` |
| `PositionMethodId: TsgcForexPositionMethodId` | [TsgcForexPositionMethodId](./TsgcForexPositionMethodId.md) |
| `AutoRollover: Boolean` | `Boolean` |
| `QuoteId: string` | `string` |

## Methods

```pascal
function GetJSON: string;
```

