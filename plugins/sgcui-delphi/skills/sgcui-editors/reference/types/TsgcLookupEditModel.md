# TsgcLookupEditModel

kind: class
unit: sgcEditors_Lookup

## Properties

| Delphi | Type |
| --- | --- |
| `List: TsgcLookupListModel (read-only)` | [TsgcLookupListModel](./TsgcLookupListModel.md) |
| `ItemIndex: Integer` | `Integer` |
| `Cells[aRow, aColumn: Integer]: string (read-only)` | `string` |
| `Text: string (read-only)` | `string` |
| `DroppedDown: Boolean` | `Boolean` |
| `DropDownButton: TsgcEditorButton (read-only)` | [TsgcEditorButton](./TsgcEditorButton.md) |
| `Items: TStrings` | `TStrings` |
| `ColumnDelimiter: Char` | `Char` |
| `Columns: TsgcLookupColumns` | [TsgcLookupColumns](./TsgcLookupColumns.md) |
| `KeyColumn: Integer` | `Integer` |
| `DisplayColumn: Integer` | `Integer` |
| `KeyValue: string` | `string` |
| `MatchMode: TsgcEditorMatchMode` | [TsgcEditorMatchMode](./TsgcEditorMatchMode.md) |
| `CaseSensitive: Boolean` | `Boolean` |
| `DropDownRows: Integer` | `Integer` |
| `DropDownWidth: Integer` | `Integer` |
| `ShowHeader: Boolean` | `Boolean` |
| `PickOnly: Boolean` | `Boolean` |
| `AllButtons[aIndex: Integer]: TsgcEditorButton (read-only)` | [TsgcEditorButton](./TsgcEditorButton.md) |
| `HotButton: Integer` | `Integer` |
| `PressedButton: Integer (read-only)` | `Integer` |
| `ViewWidth: Double (read-only)` | `Double` |
| `ViewHeight: Double (read-only)` | `Double` |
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
| `OnGetItems: TsgcEditorLookupGetItemsEvent` | [TsgcEditorLookupGetItemsEvent](./TsgcEditorLookupGetItemsEvent.md) |
| `OnNotInList: TsgcEditorLookupNotInListEvent` | [TsgcEditorLookupNotInListEvent](./TsgcEditorLookupNotInListEvent.md) |
| `OnButtonClick: TsgcEditorButtonClickEvent` | [TsgcEditorButtonClickEvent](./TsgcEditorButtonClickEvent.md) |
| `OnDrawButton: TsgcEditorDrawButtonEvent` | [TsgcEditorDrawButtonEvent](./TsgcEditorDrawButtonEvent.md) |
| `OnModelChange: TsgcEditorModelChangeEvent` | [TsgcEditorModelChangeEvent](./TsgcEditorModelChangeEvent.md) |
| `OnMeasure: TsgcEditorMeasureEvent` | [TsgcEditorMeasureEvent](./TsgcEditorMeasureEvent.md) |

## Methods

```pascal
procedure Assign(Source: TPersistent);
function RowCount: Integer;
function FindKey(const aKey: string): Integer;
function FindDisplay(const aText: string): Integer;
function ApplyFilter(const aText: string): Boolean;
function Commit(const aText: string): Boolean;
function PickChar(aChar: Char): Boolean;
function PickClear: Boolean;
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

