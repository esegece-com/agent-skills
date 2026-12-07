# TsgcGaugeFeedBinding

kind: class
unit: sgcGaugesWS_Source

## Properties

| Delphi | Type |
| --- | --- |
| `GaugeModel: TsgcCustomGauge` | [TsgcCustomGauge](./TsgcCustomGauge.md) |
| `Source: TsgcGaugeFeedSource (read-only)` | [TsgcGaugeFeedSource](./TsgcGaugeFeedSource.md) |
| `Active: Boolean` | `Boolean` |
| `EventName: string` | `string` |
| `FilterPath: string` | `string` |
| `FilterValue: string` | `string` |
| `Gauge: TComponent` | `TComponent` |
| `PointerIndex: Integer` | `Integer` |
| `Topic: string` | `string` |
| `ValueMap: TStrings` | `TStrings` |
| `ValuePath: string` | `string` |

## Methods

```pascal
procedure Assign(Source: TPersistent);
function ResolveGauge: TsgcCustomGauge;
```

