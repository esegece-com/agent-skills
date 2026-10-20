# TsgcChartAnnotations

kind: class
unit: sgcCharts_Annotation

## Properties

| Delphi | Type |
| --- | --- |
| `ThemeColor: TsgcUIColor (read-only)` | `TsgcUIColor` |
| `ThemeFillColor: TsgcUIColor (read-only)` | `TsgcUIColor` |
| `ThemeBoxColor: TsgcUIColor (read-only)` | `TsgcUIColor` |
| `ThemeTextColor: TsgcUIColor (read-only)` | `TsgcUIColor` |
| `Items[Index: Integer]: TsgcChartAnnotation` | [TsgcChartAnnotation](./TsgcChartAnnotation.md) |

## Events

| Delphi | Type |
| --- | --- |
| `OnChange: TNotifyEvent` | `TNotifyEvent` |

## Methods

```pascal
function Add: TsgcChartAnnotation;
function AnchorPixels(aIndex: Integer; out aX1, aY1, aX2, aY2: Double; out aPlot: TsgcUIRect): Boolean;
procedure Draw(aCanvas: TsgcUICanvas; aScale: Double);
procedure ApplyThemeColors(aColor, aFillColor, aBoxColor, aTextColor: TsgcUIColor);
```

