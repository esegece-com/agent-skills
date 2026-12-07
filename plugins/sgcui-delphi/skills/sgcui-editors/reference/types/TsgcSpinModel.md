# TsgcSpinModel

kind: class
unit: sgcEditors_Spin

## Properties

| Delphi | Type |
| --- | --- |
| `Text: string (read-only)` | `string` |
| `IsEmpty: Boolean (read-only)` | `Boolean` |
| `PressedPart: Integer (read-only)` | `Integer` |
| `ShowText: Boolean` | `Boolean` |
| `ViewWidth: Double (read-only)` | `Double` |
| `ViewHeight: Double (read-only)` | `Double` |
| `FormatSettings: TFormatSettings` | `TFormatSettings` |
| `Value: Double` | `Double` |
| `MinValue: Double` | `Double` |
| `MaxValue: Double` | `Double` |
| `Increment: Double` | `Double` |
| `LargeIncrement: Double` | `Double` |
| `ValueType: TsgcEditorSpinValueType` | [TsgcEditorSpinValueType](./TsgcEditorSpinValueType.md) |
| `Decimals: Integer` | `Integer` |
| `DisplayFormat: string` | `string` |
| `Units: string` | `string` |
| `Buttons: TsgcEditorSpinButtons` | [TsgcEditorSpinButtons](./TsgcEditorSpinButtons.md) |
| `Wrap: Boolean` | `Boolean` |
| `AllowEmpty: Boolean` | `Boolean` |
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
| `OnParseError: TsgcSpinParseErrorEvent` | [TsgcSpinParseErrorEvent](./TsgcSpinParseErrorEvent.md) |
| `OnValidate: TsgcSpinValidateEvent` | [TsgcSpinValidateEvent](./TsgcSpinValidateEvent.md) |
| `OnModelChange: TsgcEditorModelChangeEvent` | [TsgcEditorModelChangeEvent](./TsgcEditorModelChangeEvent.md) |
| `OnMeasure: TsgcEditorMeasureEvent` | [TsgcEditorMeasureEvent](./TsgcEditorMeasureEvent.md) |

## Methods

```pascal
procedure Assign(Source: TPersistent);
procedure SetViewSize(aWidth, aHeight: Double);
function FormatValue(aValue: Double): string;
function ParseText(const aText: string; out aValue: Double): Boolean;
function CommitText(const aText: string): Boolean;
procedure Clear;
function StepBy(aDelta: Double): Boolean;
function SmallStep: Double;
function PageStep: Double;
function AccelerationFactor(aCount: Integer): Integer;
function AutoRepeat(aPart, aCount: Integer): Boolean;
function TextRect: TsgcUIRect;
function UnitsRect: TsgcUIRect;
function UpRect: TsgcUIRect;
function DownRect: TsgcUIRect;
function HitTest(aX, aY: Double): Integer;
function KeyDown(var aKey: Word; aShift: TShiftState): Boolean;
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

