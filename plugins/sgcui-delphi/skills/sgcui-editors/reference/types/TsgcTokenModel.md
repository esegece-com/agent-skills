# TsgcTokenModel

kind: class
unit: sgcEditors_Token

## Properties

| Delphi | Type |
| --- | --- |
| `InputText: string` | `string` |
| `FocusedChip: Integer` | `Integer` |
| `HotChip: Integer (read-only)` | `Integer` |
| `PressedChip: Integer (read-only)` | `Integer` |
| `DroppedDown: Boolean` | `Boolean` |
| `ScrollY: Double` | `Double` |
| `ShowText: Boolean` | `Boolean` |
| `AutoCompleteList: TsgcEditorListModel (read-only)` | [TsgcEditorListModel](./TsgcEditorListModel.md) |
| `ViewWidth: Double (read-only)` | `Double` |
| `ViewHeight: Double (read-only)` | `Double` |
| `Tokens: TStrings` | `TStrings` |
| `Delimiters: string` | `string` |
| `AllowDuplicates: Boolean` | `Boolean` |
| `CaseSensitive: Boolean` | `Boolean` |
| `MaxTokens: Integer` | `Integer` |
| `InvalidTokens: TsgcEditorInvalidTokens` | [TsgcEditorInvalidTokens](./TsgcEditorInvalidTokens.md) |
| `AutoCompleteItems: TStrings` | `TStrings` |
| `AutoCompleteMatch: TsgcEditorMatchMode` | [TsgcEditorMatchMode](./TsgcEditorMatchMode.md) |
| `AutoCompleteMinChars: Integer` | `Integer` |
| `AutoCompleteMaxItems: Integer` | `Integer` |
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
| `OnValidateToken: TsgcTokenValidateEvent` | [TsgcTokenValidateEvent](./TsgcTokenValidateEvent.md) |
| `OnTokenAdded: TsgcTokenEvent` | [TsgcTokenEvent](./TsgcTokenEvent.md) |
| `OnTokenRemoved: TsgcTokenEvent` | [TsgcTokenEvent](./TsgcTokenEvent.md) |
| `OnAutoComplete: TsgcTokenAutoCompleteEvent` | [TsgcTokenAutoCompleteEvent](./TsgcTokenAutoCompleteEvent.md) |
| `OnModelChange: TsgcEditorModelChangeEvent` | [TsgcEditorModelChangeEvent](./TsgcEditorModelChangeEvent.md) |
| `OnMeasure: TsgcEditorMeasureEvent` | [TsgcEditorMeasureEvent](./TsgcEditorMeasureEvent.md) |

## Methods

```pascal
procedure Assign(Source: TPersistent);
procedure SetViewSize(aWidth, aHeight: Double);
function AddToken(const aText: string): Boolean;
function RemoveToken(aIndex: Integer): Boolean;
procedure Clear;
function IndexOfToken(const aText: string): Integer;
function IsTokenInvalid(aIndex: Integer): Boolean;
function CommitInput: Boolean;
function ChipHeight: Double;
function ChipRect(aIndex: Integer): TsgcUIRect;
function RemoveRect(aIndex: Integer): TsgcUIRect;
function InputRect: TsgcUIRect;
function TextRect: TsgcUIRect;
function ContentHeight: Double;
function MaxScrollY: Double;
function HasScrollBar: Boolean;
function ScrollThumbRect: TsgcUIRect;
function HitTest(aX, aY: Double; out aChip: Integer): Integer;
function KeyDown(var aKey: Word; aShift: TShiftState): Boolean;
function KeyPress(var aKey: Char): Boolean;
function MouseDown(aButton: TsgcEditorMouseButton; aShift: TShiftState; aX, aY: Double): Boolean;
function MouseMove(aShift: TShiftState; aX, aY: Double): Boolean;
function MouseUp(aButton: TsgcEditorMouseButton; aShift: TShiftState; aX, aY: Double): Boolean;
function MouseWheel(aShift: TShiftState; aWheelDelta: Integer; aX, aY: Double): Boolean;
function MouseLeave: Boolean;
procedure Render(aCanvas: TsgcUICanvas; aWidth, aHeight: Integer; aScale: Double = 1);
procedure RenderOverlay(aCanvas: TsgcUICanvas; aWidth, aHeight: Integer; aScale: Double = 1);
procedure BeginUpdate;
procedure EndUpdate;
function IsUpdating: Boolean;
function IsInvalid: Boolean;
function MeasureText(const aText: string; const aFont: TsgcUIFontStyle): Double;
procedure SaveToPNG(aStream: TStream; aWidth, aHeight: Integer; aScale: Double = 1);
procedure SaveToPNG(const aFileName: string; aWidth, aHeight: Integer; aScale: Double = 1);
procedure SaveToSVG(aStream: TStream; aWidth, aHeight: Integer; aScale: Double = 1);
procedure SaveToSVG(const aFileName: string; aWidth, aHeight: Integer; aScale: Double = 1);
```

