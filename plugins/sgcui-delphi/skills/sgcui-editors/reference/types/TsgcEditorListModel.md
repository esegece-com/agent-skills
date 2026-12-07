# TsgcEditorListModel

kind: class
unit: sgcEditors_List

## Properties

| Delphi | Type |
| --- | --- |
| `ItemIndex: Integer` | `Integer` |
| `HighlightIndex: Integer` | `Integer` |
| `TopIndex: Integer` | `Integer` |
| `ViewWidth: Double (read-only)` | `Double` |
| `ViewHeight: Double (read-only)` | `Double` |
| `Items: TStrings` | `TStrings` |
| `Filter: string` | `string` |
| `MatchMode: TsgcEditorMatchMode` | [TsgcEditorMatchMode](./TsgcEditorMatchMode.md) |
| `CaseSensitive: Boolean` | `Boolean` |
| `MaxItems: Integer` | `Integer` |
| `MaxVisibleRows: Integer` | `Integer` |
| `RowHeight: Double` | `Double` |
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
| `OnSelect: TsgcEditorListSelectEvent` | [TsgcEditorListSelectEvent](./TsgcEditorListSelectEvent.md) |
| `OnModelChange: TsgcEditorModelChangeEvent` | [TsgcEditorModelChangeEvent](./TsgcEditorModelChangeEvent.md) |
| `OnMeasure: TsgcEditorMeasureEvent` | [TsgcEditorMeasureEvent](./TsgcEditorMeasureEvent.md) |

## Methods

```pascal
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
function PreferredWidth: Double;
function HasScrollBar: Boolean;
function RowRect(aViewIndex: Integer): TsgcUIRect;
function ScrollThumbRect: TsgcUIRect;
function ItemAtPos(aX, aY: Double): Integer;
procedure MakeVisible(aViewIndex: Integer);
function MoveHighlight(aDelta: Integer): Boolean;
function SelectHighlighted: Boolean;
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

