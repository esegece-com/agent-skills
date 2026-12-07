# TsgcKeyboardModel

kind: class
unit: sgcEditors_Keyboard

## Properties

| Delphi | Type |
| --- | --- |
| `Layout: string` | `string` |
| `Layouts: TStrings` | `TStrings` |
| `Page: TsgcKeyboardPage` | [TsgcKeyboardPage](./TsgcKeyboardPage.md) |
| `Shift: Boolean` | `Boolean` |
| `CapsLock: Boolean` | `Boolean` |
| `AltGr: Boolean` | `Boolean` |
| `DeadKey: TsgcKeyboardText (read-only)` | `TsgcKeyboardText` |
| `KeySize: Integer` | `Integer` |
| `RightToLeft: Boolean` | `Boolean` |
| `ShowLayoutKey: Boolean` | `Boolean` |
| `ShowHideKey: Boolean` | `Boolean` |
| `ShowNumericKey: Boolean` | `Boolean` |
| `PressedKey: Integer (read-only)` | `Integer` |
| `HighlightKey: Integer (read-only)` | `Integer` |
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
| `OnKeyText: TsgcKeyboardTextEvent` | [TsgcKeyboardTextEvent](./TsgcKeyboardTextEvent.md) |
| `OnKeyAction: TsgcKeyboardActionEvent` | [TsgcKeyboardActionEvent](./TsgcKeyboardActionEvent.md) |
| `OnLayoutChange: TNotifyEvent` | `TNotifyEvent` |
| `OnModelChange: TsgcEditorModelChangeEvent` | [TsgcEditorModelChangeEvent](./TsgcEditorModelChangeEvent.md) |
| `OnMeasure: TsgcEditorMeasureEvent` | [TsgcEditorMeasureEvent](./TsgcEditorMeasureEvent.md) |

## Methods

```pascal
procedure Assign(Source: TPersistent);
procedure SetViewSize(aWidth, aHeight: Double);
procedure PreferredSize(out aWidth, aHeight: Integer);
function LayoutObject: TsgcKeyboardLayout;
function KeyCount: Integer;
function KeyKind(aIndex: Integer): TsgcKeyboardKeyKind;
function KeyRow(aIndex: Integer): Integer;
function KeyRect(aIndex: Integer): TsgcUIRect;
function KeyAtPos(aX, aY: Double): Integer;
function KeyText(aIndex: Integer): TsgcKeyboardText;
function KeyOutput(aIndex: Integer; aLevel: TsgcKeyboardLevel): TsgcKeyboardText;
function KeyCaption(aIndex: Integer): TsgcKeyboardText;
function KeyName(aIndex: Integer): string;
function KeyEnabled(aIndex: Integer): Boolean;
function KeyActive(aIndex: Integer): Boolean;
function KeyIndexOfKind(aKind: TsgcKeyboardKeyKind; aFrom: Integer = 0): Integer;
function KeyIndexOfText(const aText: TsgcKeyboardText): Integer;
function Level: TsgcKeyboardLevel;
function PressKey(aIndex: Integer): Boolean;
procedure Reset;
function KeyDown(var aKey: Word; aShift: TShiftState): Boolean;
function KeyPress(var aKey: Char): Boolean;
function KeyUp(var aKey: Word; aShift: TShiftState): Boolean;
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

