# TsgcEditorsFontPicker

kind: class
unit: sgcEditors_FontPicker

## Properties

| Delphi | Type |
| --- | --- |
| `List: TsgcFontPickerListModel (read-only)` | [TsgcFontPickerListModel](./TsgcFontPickerListModel.md) |
| `ItemIndex: Integer (read-only)` | `Integer` |
| `DroppedDown: Boolean` | `Boolean` |
| `DropDownButton: TsgcEditorButton (read-only)` | [TsgcEditorButton](./TsgcEditorButton.md) |
| `RecentFonts: TStrings` | `TStrings` |
| `FontsAssigned: Boolean (read-only)` | `Boolean` |
| `FontName: string` | `string` |
| `ShowPreview: Boolean` | `Boolean` |
| `PreviewText: string` | `string` |
| `RecentCount: Integer` | `Integer` |
| `FontFilter: TsgcFontPickerFilter` | [TsgcFontPickerFilter](./TsgcFontPickerFilter.md) |
| `Fonts: TStrings` | `TStrings` |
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
| `OnButtonClick: TsgcEditorButtonClickEvent` | [TsgcEditorButtonClickEvent](./TsgcEditorButtonClickEvent.md) |
| `OnDrawButton: TsgcEditorDrawButtonEvent` | [TsgcEditorDrawButtonEvent](./TsgcEditorDrawButtonEvent.md) |
| `OnModelChange: TsgcEditorModelChangeEvent` | [TsgcEditorModelChangeEvent](./TsgcEditorModelChangeEvent.md) |
| `OnMeasure: TsgcEditorMeasureEvent` | [TsgcEditorMeasureEvent](./TsgcEditorMeasureEvent.md) |

## Methods

```pascal
procedure Assign(Source: TPersistent);
procedure RefreshFonts;
function PreviewFace(const aName: string): TsgcUIFont;
function ApplyFilter(const aText: string): Boolean;
function Commit(const aText: string): Boolean;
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

