# TsgcEditorsDualList

kind: class
unit: sgcEditors_DualList

## Properties

| Delphi | Type |
| --- | --- |
| `Items[aList: Integer]: TStrings (read-only)` | `TStrings` |
| `ItemSelected[aList, aIndex: Integer]: Boolean` | `Boolean` |
| `Filter[aList: Integer]: string` | `string` |
| `TopIndex[aList: Integer]: Integer` | `Integer` |
| `FocusIndex[aList: Integer]: Integer` | `Integer` |
| `FocusList: Integer` | `Integer` |
| `Dragging: Boolean (read-only)` | `Boolean` |
| `DropList: Integer (read-only)` | `Integer` |
| `DropIndex: Integer (read-only)` | `Integer` |
| `ViewWidth: Double (read-only)` | `Double` |
| `ViewHeight: Double (read-only)` | `Double` |
| `AvailableItems: TStrings` | `TStrings` |
| `SelectedItems: TStrings` | `TStrings` |
| `AvailableCaption: string` | `string` |
| `SelectedCaption: string` | `string` |
| `ShowCaptions: Boolean` | `Boolean` |
| `ShowReorderButtons: Boolean` | `Boolean` |
| `SortAvailable: Boolean` | `Boolean` |
| `ShowFilter: Boolean` | `Boolean` |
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
| `OnMoving: TsgcDualListMovingEvent` | [TsgcDualListMovingEvent](./TsgcDualListMovingEvent.md) |
| `OnModelChange: TsgcEditorModelChangeEvent` | [TsgcEditorModelChangeEvent](./TsgcEditorModelChangeEvent.md) |
| `OnMeasure: TsgcEditorMeasureEvent` | [TsgcEditorMeasureEvent](./TsgcEditorMeasureEvent.md) |

## Methods

```pascal
procedure Assign(Source: TPersistent);
procedure SetViewSize(aWidth, aHeight: Double);
function CanEdit: Boolean;
function MoveToSelected: Boolean;
function MoveAllToSelected: Boolean;
function MoveToAvailable: Boolean;
function MoveAllToAvailable: Boolean;
function MoveUp: Boolean;
function MoveDown: Boolean;
procedure SelectAll(aList: Integer);
procedure ClearSelection(aList: Integer);
function SelectedCount(aList: Integer): Integer;
function ViewCount(aList: Integer): Integer;
function ViewItem(aList, aViewIndex: Integer): Integer;
function PageRows(aList: Integer): Integer;
function RowHeight: Double;
function HasScrollBar(aList: Integer): Boolean;
procedure ScrollIntoView(aList, aItem: Integer);
function ButtonVisible(aButton: Integer): Boolean;
function ButtonEnabled(aButton: Integer): Boolean;
function ClickButton(aButton: Integer): Boolean;
function ButtonCaption(aButton: Integer): string;
function ListCaption(aList: Integer): string;
function CaptionRect(aList: Integer): TsgcUIRect;
function FilterRect(aList: Integer): TsgcUIRect;
function ListRect(aList: Integer): TsgcUIRect;
function RowsRect(aList: Integer): TsgcUIRect;
function RowRect(aList, aItem: Integer): TsgcUIRect;
function ScrollThumbRect(aList: Integer): TsgcUIRect;
function ButtonRect(aButton: Integer): TsgcUIRect;
function HitTest(aX, aY: Double; out aList, aItem: Integer): Integer;
function WantsTab(aShift: TShiftState): Boolean;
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

