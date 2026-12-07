# TsgcLookupListModel

kind: class
unit: sgcEditors_Lookup

## Properties

| Delphi | Type |
| --- | --- |
| `ShowHeader: Boolean` | `Boolean` |
| `ItemIndex: Integer` | `Integer` |
| `HighlightIndex: Integer` | `Integer` |
| `TopIndex: Integer` | `Integer` |
| `ViewWidth: Double (read-only)` | `Double` |
| `ViewHeight: Double (read-only)` | `Double` |
| `Items: TStrings` | `TStrings` |
| `Filter: string` | `string` |
| `MatchMode: TsgcEditorMatchMode` | `TsgcEditorMatchMode` |
| `CaseSensitive: Boolean` | `Boolean` |
| `MaxItems: Integer` | `Integer` |
| `MaxVisibleRows: Integer` | `Integer` |
| `RowHeight: Double` | `Double` |
| `Painter: TsgcEditorsPainter (read-only)` | `TsgcEditorsPainter` |
| `Focused: Boolean` | `Boolean` |
| `HotPart: Integer` | `Integer` |
| `ErrorText: string` | `string` |
| `Required: Boolean` | `Boolean` |
| `Theme: TsgcUITheme` | `TsgcUITheme` |
| `AccentColor: TsgcUIColor` | `TsgcUIColor` |
| `Enabled: Boolean` | `Boolean` |
| `ReadOnly: Boolean` | `Boolean` |
| `TextStyle: TsgcUITextStyle` | `TsgcUITextStyle` |

## Events

| Delphi | Type |
| --- | --- |
| `OnSelect: TsgcEditorListSelectEvent` | `TsgcEditorListSelectEvent` |
| `OnModelChange: TsgcEditorModelChangeEvent` | `TsgcEditorModelChangeEvent` |
| `OnMeasure: TsgcEditorMeasureEvent` | `TsgcEditorMeasureEvent` |

## Methods

```pascal
function RowCount: Integer;
function ColumnCount: Integer;
function Cell(aRow, aColumn: Integer): string;
function ColumnWidth(aColumn: Integer): Double;
function PreferredWidth: Double;
function HeaderHeight: Double;
function MouseDown(aButton: TsgcEditorMouseButton; aShift: TShiftState; aX, aY: Double): Boolean;
function MouseMove(aShift: TShiftState; aX, aY: Double): Boolean;
function MouseUp(aButton: TsgcEditorMouseButton; aShift: TShiftState; aX, aY: Double): Boolean;
function MouseWheel(aShift: TShiftState; aWheelDelta: Integer; aX, aY: Double): Boolean;
procedure Render(aCanvas: TsgcUICanvas; aWidth, aHeight: Integer; aScale: Double = 1);
procedure RenderOverlay(aCanvas: TsgcUICanvas; aWidth, aHeight: Integer; aScale: Double = 1);
procedure Assign(Source: TPersistent);
procedure SetViewSize(aWidth, aHeight: Double);
function ViewCount: Integer;
function ItemOfView(aViewIndex: Integer): Integer;
function ViewIndexOf(aItemIndex: Integer): Integer;
function ViewText(aViewIndex: Integer): string;
function ActualRowHeight: Double;
function VisibleRows: Integer;
function PageRows: Integer;
function PreferredHeight: Double;
function HasScrollBar: Boolean;
function RowRect(aViewIndex: Integer): TsgcUIRect;
function ScrollThumbRect: TsgcUIRect;
function ItemAtPos(aX, aY: Double): Integer;
procedure MakeVisible(aViewIndex: Integer);
function MoveHighlight(aDelta: Integer): Boolean;
function SelectHighlighted: Boolean;
function KeyDown(var aKey: Word; aShift: TShiftState): Boolean;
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

