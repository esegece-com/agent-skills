# TsgcPropertyGridModel

kind: class
unit: sgcEditors_PropertyGrid_View

## Properties

| Delphi | Type |
| --- | --- |
| `Inspector: TsgcPropertyGridInspector (read-only)` | [TsgcPropertyGridInspector](./TsgcPropertyGridInspector.md) |
| `SelectedRow: TsgcPropertyGridRow` | [TsgcPropertyGridRow](./TsgcPropertyGridRow.md) |
| `TopIndex: Integer` | `Integer` |
| `EditDropDown: Boolean (read-only)` | `Boolean` |
| `ShowToolbar: Boolean` | `Boolean` |
| `ShowSearch: Boolean` | `Boolean` |
| `ShowDescription: Boolean` | `Boolean` |
| `DescriptionHeight: Integer` | `Integer` |
| `SplitterPosition: Integer` | `Integer` |
| `RowHeight: Integer` | `Integer` |
| `BooleanStyle: TsgcPropertyGridBooleanStyle` | [TsgcPropertyGridBooleanStyle](./TsgcPropertyGridBooleanStyle.md) |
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
| `OnEditRequest: TsgcPropertyGridEditRequestEvent` | [TsgcPropertyGridEditRequestEvent](./TsgcPropertyGridEditRequestEvent.md) |
| `OnButtonRequest: TsgcPropertyGridRowEvent` | [TsgcPropertyGridRowEvent](./TsgcPropertyGridRowEvent.md) |
| `OnCancelEdit: TNotifyEvent` | `TNotifyEvent` |
| `OnSelectionChange: TNotifyEvent` | `TNotifyEvent` |
| `OnModelChange: TsgcEditorModelChangeEvent` | [TsgcEditorModelChangeEvent](./TsgcEditorModelChangeEvent.md) |
| `OnMeasure: TsgcEditorMeasureEvent` | [TsgcEditorMeasureEvent](./TsgcEditorMeasureEvent.md) |

## Methods

```pascal
procedure Assign(Source: TPersistent);
procedure SetBounds(aWidth, aHeight: Double);
procedure Render(aCanvas: TsgcUICanvas; aWidth, aHeight: Integer; aScale: Double = 1);
procedure RenderOverlay(aCanvas: TsgcUICanvas; aWidth, aHeight: Integer; aScale: Double = 1);
function KeyDown(var aKey: Word; aShift: TShiftState): Boolean;
function KeyPress(var aKey: Char): Boolean;
function MouseDown(aButton: TsgcEditorMouseButton; aShift: TShiftState; aX, aY: Double): Boolean;
function MouseMove(aShift: TShiftState; aX, aY: Double): Boolean;
function MouseUp(aButton: TsgcEditorMouseButton; aShift: TShiftState; aX, aY: Double): Boolean;
function MouseWheel(aShift: TShiftState; aWheelDelta: Integer; aX, aY: Double): Boolean;
function MouseLeave: Boolean;
function PartAt(aX, aY: Double; out aRow: TsgcPropertyGridRow): Integer;
function RowRect(aRow: TsgcPropertyGridRow): TsgcUIRect;
function ValueRect(aRow: TsgcPropertyGridRow): TsgcUIRect;
function ButtonRect(aRow: TsgcPropertyGridRow): TsgcUIRect;
function ExpanderRect(aRow: TsgcPropertyGridRow): TsgcUIRect;
function CheckRect(aRow: TsgcPropertyGridRow): TsgcUIRect;
function SearchRect: TsgcUIRect;
function ViewButtonRect(aView: TsgcPropertyGridView): TsgcUIRect;
function DescriptionRect: TsgcUIRect;
function ListRect: TsgcUIRect;
function ScrollThumbRect: TsgcUIRect;
function HasScrollBar: Boolean;
function ActualRowHeight: Double;
function SplitterX: Double;
procedure ScrollIntoView(aRow: TsgcPropertyGridRow);
function PageRows: Integer;
function CanEdit(aRow: TsgcPropertyGridRow): Boolean;
function HasEditor(aRow: TsgcPropertyGridRow): Boolean;
function ToggleCheck(aRow: TsgcPropertyGridRow): Boolean;
procedure BeginEdit(aRow: TsgcPropertyGridRow);
procedure EndEdit;
function Editing: Boolean;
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

