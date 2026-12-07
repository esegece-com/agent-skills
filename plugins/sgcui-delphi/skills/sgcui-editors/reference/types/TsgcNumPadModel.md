# TsgcNumPadModel

kind: class
unit: sgcEditors_NumPad

## Properties

| Delphi | Type |
| --- | --- |
| `Buffer: string (read-only)` | `string` |
| `MinValue: string` | `string` |
| `MaxValue: string` | `string` |
| `Decimals: Integer` | `Integer` |
| `ShowLimits: Boolean` | `Boolean` |
| `ShowSign: Boolean` | `Boolean` |
| `CurrentText: string` | `string` |
| `DecimalSeparator: Char` | `Char` |
| `KeySize: Integer` | `Integer` |
| `RightToLeft: Boolean` | `Boolean` |
| `PressedKey: Integer (read-only)` | `Integer` |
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
| `OnEnterKey: TNotifyEvent` | `TNotifyEvent` |
| `OnEscapeKey: TNotifyEvent` | `TNotifyEvent` |
| `OnModelChange: TsgcEditorModelChangeEvent` | [TsgcEditorModelChangeEvent](./TsgcEditorModelChangeEvent.md) |
| `OnMeasure: TsgcEditorMeasureEvent` | [TsgcEditorMeasureEvent](./TsgcEditorMeasureEvent.md) |

## Methods

```pascal
procedure Assign(Source: TPersistent);
procedure SetViewSize(aWidth, aHeight: Double);
procedure PreferredSize(out aWidth, aHeight: Integer);
function DisplayRect: TsgcUIRect;
function KeyRect(aKey: TsgcEditorNumPadKey): TsgcUIRect;
function KeyAtPos(aX, aY: Double): Integer;
function KeyEnabled(aKey: TsgcEditorNumPadKey): Boolean;
function KeyName(aKey: TsgcEditorNumPadKey): string;
function DisplayText: string;
function LimitsText: string;
function PressKey(aKey: TsgcEditorNumPadKey): Boolean;
function Validate(out aValue: Double): Boolean;
procedure Reset;
function KeyDown(var aKey: Word; aShift: TShiftState): Boolean;
function KeyPress(var aKey: Char): Boolean;
function MouseDown(aButton: TsgcEditorMouseButton; aShift: TShiftState; aX, aY: Double): Boolean;
function MouseMove(aShift: TShiftState; aX, aY: Double): Boolean;
function MouseUp(aButton: TsgcEditorMouseButton; aShift: TShiftState; aX, aY: Double): Boolean;
procedure Render(aCanvas: TsgcUICanvas; aWidth, aHeight: Integer; aScale: Double = 1);
procedure RenderOverlay(aCanvas: TsgcUICanvas; aWidth, aHeight: Integer; aScale: Double = 1);
procedure BeginUpdate;
procedure EndUpdate;
function IsUpdating: Boolean;
function IsInvalid: Boolean;
function MeasureText(const aText: string; const aFont: TsgcUIFontStyle): Double;
function MouseWheel(aShift: TShiftState; aWheelDelta: Integer; aX, aY: Double): Boolean;
function MouseLeave: Boolean;
procedure SaveToPNG(aStream: TStream; aWidth, aHeight: Integer; aScale: Double = 1);
procedure SaveToPNG(const aFileName: string; aWidth, aHeight: Integer; aScale: Double = 1);
procedure SaveToSVG(aStream: TStream; aWidth, aHeight: Integer; aScale: Double = 1);
procedure SaveToSVG(const aFileName: string; aWidth, aHeight: Integer; aScale: Double = 1);
```

