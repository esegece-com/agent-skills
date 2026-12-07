# TsgcCurrencyEditModel

kind: class
unit: sgcEditors_Currency

## Properties

| Delphi | Type |
| --- | --- |
| `IsEmpty: Boolean (read-only)` | `Boolean` |
| `FormatSettings: TFormatSettings` | `TFormatSettings` |
| `Value: Currency` | `Currency` |
| `Decimals: Integer` | `Integer` |
| `CurrencySymbol: string` | `string` |
| `CurrencyCode: string` | `string` |
| `SymbolMode: TsgcEditorCurrencySymbolMode` | [TsgcEditorCurrencySymbolMode](./TsgcEditorCurrencySymbolMode.md) |
| `PositivePattern: Integer` | `Integer` |
| `NegativePattern: Integer` | `Integer` |
| `MinValue: Currency` | `Currency` |
| `MaxValue: Currency` | `Currency` |
| `AllowNegative: Boolean` | `Boolean` |
| `AllowEmpty: Boolean` | `Boolean` |
| `UseGrouping: Boolean` | `Boolean` |
| `AllButtons[aIndex: Integer]: TsgcEditorButton (read-only)` | [TsgcEditorButton](./TsgcEditorButton.md) |
| `HotButton: Integer` | `Integer` |
| `PressedButton: Integer (read-only)` | `Integer` |
| `ViewWidth: Double (read-only)` | `Double` |
| `ViewHeight: Double (read-only)` | `Double` |
| `Text: string` | `string` |
| `ShowText: Boolean` | `Boolean` |
| `Buttons: TsgcEditorButtons` | [TsgcEditorButtons](./TsgcEditorButtons.md) |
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
| `OnParseError: TsgcEditorCurrencyParseErrorEvent` | [TsgcEditorCurrencyParseErrorEvent](./TsgcEditorCurrencyParseErrorEvent.md) |
| `OnButtonClick: TsgcEditorButtonClickEvent` | [TsgcEditorButtonClickEvent](./TsgcEditorButtonClickEvent.md) |
| `OnDrawButton: TsgcEditorDrawButtonEvent` | [TsgcEditorDrawButtonEvent](./TsgcEditorDrawButtonEvent.md) |
| `OnModelChange: TsgcEditorModelChangeEvent` | [TsgcEditorModelChangeEvent](./TsgcEditorModelChangeEvent.md) |
| `OnMeasure: TsgcEditorMeasureEvent` | [TsgcEditorMeasureEvent](./TsgcEditorMeasureEvent.md) |

## Methods

```pascal
procedure Assign(Source: TPersistent);
function DisplayText: string;
function EditText: string;
function SymbolText: string;
function SymbolBefore: Boolean;
function SymbolRect: TsgcUIRect;
function EditRect: TsgcUIRect;
function InsertChar(var aSelStart, aSelLength: Integer; aChar: Char): Boolean;
function DeleteBack(var aSelStart, aSelLength: Integer): Boolean;
function DeleteForward(var aSelStart, aSelLength: Integer): Boolean;
function Commit: Boolean;
function CommitText(const aText: string): Boolean;
procedure Clear;
function KeyDown(var aKey: Word; aShift: TShiftState): Boolean;
procedure SetViewSize(aWidth, aHeight: Double);
function ButtonCount: Integer;
function ButtonRect(aIndex: Integer): TsgcUIRect;
function ButtonAt(aX, aY: Double): Integer;
function TextRect: TsgcUIRect;
function ClickButton(aButton: TsgcEditorButton): Boolean;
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

