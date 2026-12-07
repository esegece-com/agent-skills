# TsgcEditorsToggleSwitch

kind: class
unit: sgcEditors_ToggleSwitch

## Properties

| Delphi | Type |
| --- | --- |
| `ThumbPosition: Double (read-only)` | `Double` |
| `Dragging: Boolean (read-only)` | `Boolean` |
| `Pressed: Boolean (read-only)` | `Boolean` |
| `ViewWidth: Double (read-only)` | `Double` |
| `ViewHeight: Double (read-only)` | `Double` |
| `Checked: Boolean` | `Boolean` |
| `OffText: string` | `string` |
| `ShowText: Boolean` | `Boolean` |
| `Caption: string` | `string` |
| `CaptionPosition: TsgcToggleSwitchCaptionPosition` | [TsgcToggleSwitchCaptionPosition](./TsgcToggleSwitchCaptionPosition.md) |
| `Animated: Boolean` | `Boolean` |
| `TrackOnColor: TsgcUIColor` | `TsgcUIColor` |
| `TrackOffColor: TsgcUIColor` | `TsgcUIColor` |
| `ThumbColor: TsgcUIColor` | `TsgcUIColor` |
| `TextColor: TsgcUIColor` | `TsgcUIColor` |
| `SwitchWidth: Integer` | `Integer` |
| `SwitchHeight: Integer` | `Integer` |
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
| `OnChanging: TsgcToggleSwitchChangingEvent` | [TsgcToggleSwitchChangingEvent](./TsgcToggleSwitchChangingEvent.md) |
| `OnText: string` | `string` |
| `OnModelChange: TsgcEditorModelChangeEvent` | [TsgcEditorModelChangeEvent](./TsgcEditorModelChangeEvent.md) |
| `OnMeasure: TsgcEditorMeasureEvent` | [TsgcEditorMeasureEvent](./TsgcEditorMeasureEvent.md) |

## Methods

```pascal
procedure Assign(Source: TPersistent);
procedure SetViewSize(aWidth, aHeight: Double);
function CanEdit: Boolean;
function UserSetChecked(aValue: Boolean): Boolean;
function Toggle: Boolean;
function SwitchRect: TsgcUIRect;
function ThumbRect: TsgcUIRect;
function CaptionRect: TsgcUIRect;
function HitTest(aX, aY: Double): Integer;
function TrackOnColorValue: TsgcUIColor;
function TrackOffColorValue: TsgcUIColor;
function ThumbColorValue: TsgcUIColor;
function TextColorValue: TsgcUIColor;
procedure StartAnimation;
function AnimationTick(aElapsed: Double): Boolean;
procedure FinishAnimation;
function Animating: Boolean;
function KeyDown(var aKey: Word; aShift: TShiftState): Boolean;
function KeyPress(var aKey: Char): Boolean;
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
function MouseWheel(aShift: TShiftState; aWheelDelta: Integer; aX, aY: Double): Boolean;
procedure SaveToPNG(aStream: TStream; aWidth, aHeight: Integer; aScale: Double = 1);
procedure SaveToPNG(const aFileName: string; aWidth, aHeight: Integer; aScale: Double = 1);
procedure SaveToSVG(aStream: TStream; aWidth, aHeight: Integer; aScale: Double = 1);
procedure SaveToSVG(const aFileName: string; aWidth, aHeight: Integer; aScale: Double = 1);
```

