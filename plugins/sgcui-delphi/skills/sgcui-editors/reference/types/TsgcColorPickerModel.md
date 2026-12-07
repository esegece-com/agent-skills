# TsgcColorPickerModel

kind: class
unit: sgcEditors_Color

## Properties

| Delphi | Type |
| --- | --- |
| `HSV: TsgcEditorHSV (read-only)` | [TsgcEditorHSV](./TsgcEditorHSV.md) |
| `Alpha: Byte` | `Byte` |
| `ActivePart: Integer` | `Integer` |
| `FocusedSwatch: Integer` | `Integer` |
| `HotSwatch: Integer (read-only)` | `Integer` |
| `DragPart: Integer (read-only)` | `Integer` |
| `ShowText: Boolean` | `Boolean` |
| `ViewWidth: Double (read-only)` | `Double` |
| `ViewHeight: Double (read-only)` | `Double` |
| `Parts: TsgcEditorColorParts` | `TsgcEditorColorParts` |
| `Swatches: TStrings` | `TStrings` |
| `SwatchSize: Double` | `Double` |
| `SwatchColumns: Integer` | `Integer` |
| `SelectedColor: TsgcUIColor` | `TsgcUIColor` |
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
| `OnSelect: TNotifyEvent` | `TNotifyEvent` |
| `OnModelChange: TsgcEditorModelChangeEvent` | [TsgcEditorModelChangeEvent](./TsgcEditorModelChangeEvent.md) |
| `OnMeasure: TsgcEditorMeasureEvent` | [TsgcEditorMeasureEvent](./TsgcEditorMeasureEvent.md) |

## Methods

```pascal
procedure Assign(Source: TPersistent);
procedure SetViewSize(aWidth, aHeight: Double);
function EffectiveParts: TsgcEditorColorParts;
function SwatchCount: Integer;
function SwatchColor(aIndex: Integer): TsgcUIColor;
function SelectedSwatch: Integer;
function SwatchesRect: TsgcUIRect;
function SwatchRect(aIndex: Integer): TsgcUIRect;
function SVRect: TsgcUIRect;
function HueRect: TsgcUIRect;
function AlphaRect: TsgcUIRect;
function PreviewRect: TsgcUIRect;
function HexRect: TsgcUIRect;
function TextRect: TsgcUIRect;
function SwatchAt(aX, aY: Double): Integer;
function HitTest(aX, aY: Double): Integer;
function HexText: string;
function CommitHex(const aText: string): Boolean;
function WantsTab(aShift: TShiftState): Boolean;
function Dragging: Boolean;
function KeyDown(var aKey: Word; aShift: TShiftState): Boolean;
function MouseDown(aButton: TsgcEditorMouseButton; aShift: TShiftState; aX, aY: Double): Boolean;
function MouseMove(aShift: TShiftState; aX, aY: Double): Boolean;
function MouseUp(aButton: TsgcEditorMouseButton; aShift: TShiftState; aX, aY: Double): Boolean;
function MouseLeave: Boolean;
procedure Render(aCanvas: TsgcUICanvas; aWidth, aHeight: Integer; aScale: Double = 1);
procedure RenderOverlay(aCanvas: TsgcUICanvas; aWidth, aHeight: Integer; aScale: Double = 1);
procedure BeginUpdate;
procedure EndUpdate;
function IsUpdating: Boolean;
function IsInvalid: Boolean;
function MeasureText(const aText: string; const aFont: TsgcUIFontStyle): Double;
function KeyPress(var aKey: Char): Boolean;
function MouseWheel(aShift: TShiftState; aWheelDelta: Integer; aX, aY: Double): Boolean;
procedure SaveToPNG(aStream: TStream; aWidth, aHeight: Integer; aScale: Double = 1);
procedure SaveToPNG(const aFileName: string; aWidth, aHeight: Integer; aScale: Double = 1);
procedure SaveToSVG(aStream: TStream; aWidth, aHeight: Integer; aScale: Double = 1);
procedure SaveToSVG(const aFileName: string; aWidth, aHeight: Integer; aScale: Double = 1);
```

