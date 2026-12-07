# TsgcEditorsCheckList

kind: class
unit: sgcEditors_CheckList

## Properties

| Delphi | Type |
| --- | --- |
| `Count: Integer (read-only)` | `Integer` |
| `State[Index: Integer]: TsgcCheckListState` | [TsgcCheckListState](./TsgcCheckListState.md) |
| `Checked[Index: Integer]: Boolean` | `Boolean` |
| `ItemEnabled[Index: Integer]: Boolean` | `Boolean` |
| `ItemIndex: Integer` | `Integer` |
| `Filter: string` | `string` |
| `FilterActive: Boolean` | `Boolean` |
| `ScrollPos: Double` | `Double` |
| `PressedPart: Integer (read-only)` | `Integer` |
| `ViewWidth: Double (read-only)` | `Double` |
| `ViewHeight: Double (read-only)` | `Double` |
| `Items: TStrings` | `TStrings` |
| `AllowGrayed: Boolean` | `Boolean` |
| `ShowCheckAll: Boolean` | `Boolean` |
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
| `OnClickCheck: TsgcCheckListClickCheckEvent` | [TsgcCheckListClickCheckEvent](./TsgcCheckListClickCheckEvent.md) |
| `OnModelChange: TsgcEditorModelChangeEvent` | [TsgcEditorModelChangeEvent](./TsgcEditorModelChangeEvent.md) |
| `OnMeasure: TsgcEditorMeasureEvent` | [TsgcEditorMeasureEvent](./TsgcEditorMeasureEvent.md) |

## Methods

```pascal
procedure Assign(Source: TPersistent);
procedure SetViewSize(aWidth, aHeight: Double);
function RowHeight: Double;
function ViewCount: Integer;
function ItemOfView(aViewIndex: Integer): Integer;
function ViewIndexOf(aItemIndex: Integer): Integer;
function FilterRect: TsgcUIRect;
function CheckAllRect: TsgcUIRect;
function RowsRect: TsgcUIRect;
function RowRect(aViewIndex: Integer): TsgcUIRect;
function BoxRect(aViewIndex: Integer): TsgcUIRect;
function CheckAllBoxRect: TsgcUIRect;
function HasScrollBar: Boolean;
function MaxScroll: Double;
function ScrollThumbRect: TsgcUIRect;
function FirstVisible: Integer;
function LastVisible: Integer;
function HitTest(aX, aY: Double): Integer;
function ItemAt(aX, aY: Double): Integer;
procedure MakeVisible(aIndex: Integer);
function CheckAllState: TsgcCheckListState;
procedure CheckAll;
procedure UncheckAll;
function CheckedCount: Integer;
function UserToggle(aIndex: Integer): Boolean;
function UserToggleAll: Boolean;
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

