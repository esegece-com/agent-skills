# TsgcChartColorScale

kind: class
unit: sgcCharts_ColorScale

## Properties

| Delphi | Type |
| --- | --- |
| `LUT[aIndex: Integer]: TsgcUIColor (read-only)` | `TsgcUIColor` |
| `RangeMin: Double (read-only)` | `Double` |
| `RangeMax: Double (read-only)` | `Double` |
| `MinColor: TsgcUIColor` | `TsgcUIColor` |
| `MidColor: TsgcUIColor` | `TsgcUIColor` |
| `MaxColor: TsgcUIColor` | `TsgcUIColor` |
| `Steps: Integer` | `Integer` |
| `Automatic: Boolean` | `Boolean` |
| `Minimum: Double` | `Double` |
| `Maximum: Double` | `Double` |
| `NullColor: TsgcUIColor` | `TsgcUIColor` |

## Events

| Delphi | Type |
| --- | --- |
| `OnChange: TNotifyEvent` | `TNotifyEvent` |

## Methods

```pascal
procedure Assign(Source: TPersistent);
procedure Prepare(aDefaultMinColor, aDefaultMaxColor: TsgcUIColor; const aDataMin, aDataMax: Double);
function IndexOf(const aValue: Double): Integer;
function ColorOf(const aValue: Double): TsgcUIColor;
procedure DrawBar(aCanvas: TsgcUICanvas; aLeft, aTop, aRight, aBottom: Double; aVertical: Boolean);
procedure MeasureColorBar(aCanvas: TsgcUICanvas; const aFont: TsgcUIFontStyle; aScale: Double; aVertical: Boolean; const aMinText, aMaxText: string; out aWidth, aHeight: Double);
procedure DrawColorBar(aCanvas: TsgcUICanvas; const aRect: TsgcUIRect; const aFont: TsgcUIFontStyle; aScale: Double; aVertical: Boolean; const aMinText, aMaxText: string);
```

