# TsgcSliderModel

kind: class
unit: sgcEditors_Slider

## Properties

| Delphi | Type |
| --- | --- |
| `Labels[aIndex: Integer]: TsgcSliderLabel (read-only)` | [TsgcSliderLabel](./TsgcSliderLabel.md) |
| `ActiveThumb: Integer` | `Integer` |
| `DragThumb: Integer (read-only)` | `Integer` |
| `ViewWidth: Double (read-only)` | `Double` |
| `ViewHeight: Double (read-only)` | `Double` |
| `FormatSettings: TFormatSettings` | `TFormatSettings` |
| `Min: Double` | `Double` |
| `Max: Double` | `Double` |
| `Value: Double` | `Double` |
| `EndValue: Double` | `Double` |
| `RangeMode: Boolean` | `Boolean` |
| `MinRange: Double` | `Double` |
| `Step: Double` | `Double` |
| `LargeStep: Double` | `Double` |
| `Orientation: TsgcEditorOrientation` | [TsgcEditorOrientation](./TsgcEditorOrientation.md) |
| `TickInterval: Double` | `Double` |
| `TickPlacement: TsgcEditorTickPlacement` | [TsgcEditorTickPlacement](./TsgcEditorTickPlacement.md) |
| `ShowLabels: Boolean` | `Boolean` |
| `LabelFormat: string` | `string` |
| `ShowValueTip: Boolean` | `Boolean` |
| `Painter: TsgcEditorsPainter (read-only)` | [TsgcEditorsPainter](./TsgcEditorsPainter.md) |
| `Focused: Boolean` | `Boolean` |
| `HotPart: Integer` | `Integer` |
| `ErrorText: string` | `string` |
| `Required: Boolean` | `Boolean` |
| `Theme: TsgcUITheme` | [TsgcUITheme](./TsgcUITheme.md) |
| `AccentColor: TsgcUIColor` | `TsgcUIColor` |
| `Enabled: Boolean` | `Boolean` |
| `ReadOnly: Boolean` | `Boolean` |
| `TextStyle: TsgcUITextStyle` | [TsgcUITextStyle](./TsgcUITextStyle.md) |

## Events

| Delphi | Type |
| --- | --- |
| `OnChangeComplete: TNotifyEvent` | `TNotifyEvent` |
| `OnFormatLabel: TsgcSliderFormatLabelEvent` | [TsgcSliderFormatLabelEvent](./TsgcSliderFormatLabelEvent.md) |
| `OnModelChange: TsgcEditorModelChangeEvent` | [TsgcEditorModelChangeEvent](./TsgcEditorModelChangeEvent.md) |
| `OnMeasure: TsgcEditorMeasureEvent` | [TsgcEditorMeasureEvent](./TsgcEditorMeasureEvent.md) |

## Methods

```pascal
procedure Assign(Source: TPersistent);
procedure SetViewSize(aWidth, aHeight: Double);
function IsRange: Boolean;
function ThumbValue(aThumb: Integer): Double;
function SmallStep: Double;
function PageStep: Double;
function ValueToPos(aValue: Double): Double;
function PosToValue(aPos: Double): Double;
procedure ThumbCenter(aThumb: Integer; out aX, aY: Double);
function HitTest(aX, aY: Double): Integer;
function FormatValue(aValue: Double): string;
function LabelCount: Integer;
function WantsTab(aShift: TShiftState): Boolean;
function Dragging: Boolean;
function KeyDown(var aKey: Word; aShift: TShiftState): Boolean;
function KeyUp(var aKey: Word; aShift: TShiftState): Boolean;
function MouseDown(aButton: TsgcEditorMouseButton; aShift: TShiftState; aX, aY: Double): Boolean;
function MouseMove(aShift: TShiftState; aX, aY: Double): Boolean;
function MouseUp(aButton: TsgcEditorMouseButton; aShift: TShiftState; aX, aY: Double): Boolean;
function MouseWheel(aShift: TShiftState; aWheelDelta: Integer; aX, aY: Double): Boolean;
procedure Render(aCanvas: TsgcUICanvas; aWidth, aHeight: Integer; aScale: Double = 1);
procedure RenderOverlay(aCanvas: TsgcUICanvas; aWidth, aHeight: Integer; aScale: Double = 1);
procedure BeginUpdate;
procedure EndUpdate;
function IsUpdating: Boolean;
function IsInvalid: Boolean;
function MeasureText(const aText: string; const aFont: TsgcUIFontStyle): Double;
function KeyPress(var aKey: Char): Boolean;
function MouseLeave: Boolean;
procedure SaveToPNG(aStream: TStream; aWidth, aHeight: Integer; aScale: Double = 1);
procedure SaveToPNG(const aFileName: string; aWidth, aHeight: Integer; aScale: Double = 1);
procedure SaveToSVG(aStream: TStream; aWidth, aHeight: Integer; aScale: Double = 1);
procedure SaveToSVG(const aFileName: string; aWidth, aHeight: Integer; aScale: Double = 1);
```

