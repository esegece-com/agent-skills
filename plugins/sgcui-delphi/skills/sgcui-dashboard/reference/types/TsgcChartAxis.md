# TsgcChartAxis

kind: class
unit: sgcCharts_Axis

## Properties

| Delphi | Type |
| --- | --- |
| `Zoomed: Boolean (read-only)` | `Boolean` |
| `VisibleMin: Double (read-only)` | `Double` |
| `VisibleMax: Double (read-only)` | `Double` |
| `TickCount: Integer (read-only)` | `Integer` |
| `TickValue[Index: Integer]: Double (read-only)` | `Double` |
| `TickLabel[Index: Integer]: string (read-only)` | `string` |
| `Step: Double (read-only)` | `Double` |
| `DateTimeUnit: TsgcChartDateTimeUnit (read-only)` | [TsgcChartDateTimeUnit](./TsgcChartDateTimeUnit.md) |
| `FormatSettings: TFormatSettings (read-only)` | `TFormatSettings` |
| `Name: string` | `string` |
| `Pane: string` | `string` |
| `AxisType: TsgcChartAxisType` | [TsgcChartAxisType](./TsgcChartAxisType.md) |
| `Position: TsgcChartAxisPosition` | [TsgcChartAxisPosition](./TsgcChartAxisPosition.md) |
| `Title: string` | `string` |
| `TitleStyle: TsgcUITextStyle` | [TsgcUITextStyle](./TsgcUITextStyle.md) |
| `LabelStyle: TsgcUITextStyle` | [TsgcUITextStyle](./TsgcUITextStyle.md) |
| `Visible: Boolean` | `Boolean` |
| `Automatic: Boolean` | `Boolean` |
| `Minimum: Double` | `Double` |
| `Maximum: Double` | `Double` |
| `Inverted: Boolean` | `Boolean` |
| `LabelFormat: string` | `string` |
| `GridVisible: Boolean` | `Boolean` |
| `GridColor: TsgcUIColor` | `TsgcUIColor` |
| `LineColor: TsgcUIColor` | `TsgcUIColor` |
| `TickLength: Double` | `Double` |
| `MinTickSpacing: Double` | `Double` |
| `Categories: TStrings` | `TStrings` |

## Methods

```pascal
procedure Assign(Source: TPersistent);
function IsHorizontal: Boolean;
procedure SetDataRange(aMin, aMax: Double; aExact: Boolean = False);
procedure ClearDataRange;
procedure SetDataMargin(aLow, aHigh: Double);
procedure SetDataCategories(aList: TStrings);
procedure ClearDataCategories;
procedure ZoomRange(aMin, aMax: Double);
procedure ResetZoom;
procedure Calculate(aCanvas: TsgcUICanvas; aPixelLength: Double; aScale: Double = 1);
function ValueToPixel(aValue, aStart, aLength: Double): Double;
function PixelToValue(aPixel, aStart, aLength: Double): Double;
function MeasureSize(aCanvas: TsgcUICanvas; aScale: Double = 1): Double;
procedure Draw(aCanvas: TsgcUICanvas; const aAxisRect, aPlotRect: TsgcUIRect; aScale: Double = 1);
procedure Draw(aCanvas: TsgcUICanvas; const aAxisRect, aPlotRect, aBounds: TsgcUIRect; aScale: Double = 1);
procedure DrawGrid(aCanvas: TsgcUICanvas; const aPlotRect: TsgcUIRect; aScale: Double = 1);
```

