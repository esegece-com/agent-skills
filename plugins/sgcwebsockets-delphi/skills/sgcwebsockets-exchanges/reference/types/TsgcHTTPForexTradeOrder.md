# TsgcHTTPForexTradeOrder

kind: class
unit: sgcHTTP_API_Forex

## Properties

| Delphi | Type |
| --- | --- |
| `MarketId: Int64` | `Int64` |
| `MarketName: string` | `string` |
| `TradingAccountId: Int64` | `Int64` |
| `Currency: string` | `string` |
| `Direction: TsgcForexDirection` | [TsgcForexDirection](./TsgcForexDirection.md) |
| `Quantity: Double` | `Double` |
| `BidPrice: Double` | `Double` |
| `OfferPrice: Double` | `Double` |
| `AuditId: string` | `string` |
| `QuoteId: string` | `string` |
| `Reference: string` | `string` |
| `OrderId: Int64` | `Int64` |
| `IfDone: TsgcHTTPForexIfDone (read-only)` | [TsgcHTTPForexIfDone](./TsgcHTTPForexIfDone.md) |
| `Close: string` | `string` |
| `OrderReference: string` | `string` |
| `Source: string` | `string` |
| `PositionMethodId: TsgcForexPositionMethodId` | [TsgcForexPositionMethodId](./TsgcForexPositionMethodId.md) |
| `PriceTolerance: Integer` | `Integer` |
| `AutoRollover: Boolean` | `Boolean` |
| `LastChangedDateTimeUTC: TDateTime` | `TDateTime` |
| `Applicability: TsgcForexApplicability` | [TsgcForexApplicability](./TsgcForexApplicability.md) |
| `ExpiryDateTimeUTC: TDateTime` | `TDateTime` |
| `TriggerPrice: Double` | `Double` |

## Methods

```pascal
function GetJSON: string;
```

