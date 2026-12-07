# TsgcEditorsTimeSpan

kind: class
unit: sgcEditors_TimeSpan

## Properties

| Delphi | Type |
| --- | --- |
| `Text: string (read-only)` | `string` |
| `Days: Integer (read-only)` | `Integer` |
| `Hours: Integer (read-only)` | `Integer` |
| `Minutes: Integer (read-only)` | `Integer` |
| `Seconds: Integer (read-only)` | `Integer` |
| `Milliseconds: Integer (read-only)` | `Integer` |
| `FocusedSegment: TsgcTimeSpanSegment` | [TsgcTimeSpanSegment](./TsgcTimeSpanSegment.md) |
| `PressedPart: Integer (read-only)` | `Integer` |
| `ViewWidth: Double (read-only)` | `Double` |
| `ViewHeight: Double (read-only)` | `Double` |
| `Value: Int64` | `Int64` |
| `MinValue: Int64` | `Int64` |
| `MaxValue: Int64` | `Int64` |
| `Segments: TsgcTimeSpanSegments` | `TsgcTimeSpanSegments` |
| `DisplayFormat: TsgcTimeSpanDisplayFormat` | [TsgcTimeSpanDisplayFormat](./TsgcTimeSpanDisplayFormat.md) |
| `AllowNegative: Boolean` | `Boolean` |
| `Increment: Integer` | `Integer` |
| `ShowButtons: Boolean` | `Boolean` |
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
| `OnModelChange: TsgcEditorModelChangeEvent` | [TsgcEditorModelChangeEvent](./TsgcEditorModelChangeEvent.md) |
| `OnMeasure: TsgcEditorMeasureEvent` | [TsgcEditorMeasureEvent](./TsgcEditorMeasureEvent.md) |

## Methods

```pascal
procedure Assign(Source: TPersistent);
procedure SetViewSize(aWidth, aHeight: Double);
function CanEdit: Boolean;
function FormatValue(aValue: Int64): string;
function SegmentValue(aSegment: TsgcTimeSpanSegment): Int64;
function SetSegmentValue(aSegment: TsgcTimeSpanSegment; aValue: Int64): Boolean;
function StepSegment(aSegment: TsgcTimeSpanSegment; aCount: Integer): Boolean;
function FirstSegment: TsgcTimeSpanSegment;
function LastSegment: TsgcTimeSpanSegment;
function WantsTab(aShift: TShiftState): Boolean;
function AutoRepeat(aPart, aCount: Integer): Boolean;
function TextRect: TsgcUIRect;
function SegmentRect(aSegment: TsgcTimeSpanSegment): TsgcUIRect;
function UpRect: TsgcUIRect;
function DownRect: TsgcUIRect;
function HitTest(aX, aY: Double): Integer;
function KeyDown(var aKey: Word; aShift: TShiftState): Boolean;
function KeyPress(var aKey: Char): Boolean;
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
function MouseLeave: Boolean;
procedure SaveToPNG(aStream: TStream; aWidth, aHeight: Integer; aScale: Double = 1);
procedure SaveToPNG(const aFileName: string; aWidth, aHeight: Integer; aScale: Double = 1);
procedure SaveToSVG(aStream: TStream; aWidth, aHeight: Integer; aScale: Double = 1);
procedure SaveToSVG(const aFileName: string; aWidth, aHeight: Integer; aScale: Double = 1);
```

