# TsgcChartDrawings

kind: class
unit: sgcCharts_Drawing

## Properties

| Delphi | Type |
| --- | --- |
| `Selected: Integer` | `Integer` |
| `Items[Index: Integer]: TsgcChartDrawing` | [TsgcChartDrawing](./TsgcChartDrawing.md) |

## Events

| Delphi | Type |
| --- | --- |
| `OnChange: TNotifyEvent` | `TNotifyEvent` |

## Methods

```pascal
function Add: TsgcChartDrawing;
function AnchorPixels(aIndex: Integer; out aX1, aY1, aX2, aY2: Double; out aPlot: TsgcUIRect): Boolean;
function PixelToValue(aIndex: Integer; X, Y: Double; out aX, aY: Double): Boolean;
function HitTest(X, Y: Double; out aHandle: Integer): Integer;
function DeleteSelected: Boolean;
procedure Draw(aCanvas: TsgcUICanvas; aScale: Double);
procedure DrawSelection(aCanvas: TsgcUICanvas; aScale: Double);
function SaveToJSON: string;
procedure LoadFromJSON(const aJSON: string);
```

