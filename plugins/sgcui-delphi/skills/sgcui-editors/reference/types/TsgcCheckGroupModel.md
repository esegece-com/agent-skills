# TsgcCheckGroupModel

kind: class
unit: sgcEditors_CheckGroup

## Properties

| Delphi | Type |
| --- | --- |
| `Count: Integer (read-only)` | `Integer` |
| `Checked[Index: Integer]: Boolean` | `Boolean` |
| `FocusedIndex: Integer` | `Integer` |
| `FocusedLink: Integer` | `Integer` |
| `PressedIndex: Integer (read-only)` | `Integer` |
| `ViewWidth: Double (read-only)` | `Double` |
| `ViewHeight: Double (read-only)` | `Double` |
| `Items: TsgcCheckGroupItems` | [TsgcCheckGroupItems](./TsgcCheckGroupItems.md) |
| `Caption: string` | `string` |
| `Columns: Integer` | `Integer` |
| `ShowCheckAll: Boolean` | `Boolean` |
| `ValueFormat: TsgcCheckGroupValueFormat` | [TsgcCheckGroupValueFormat](./TsgcCheckGroupValueFormat.md) |
| `Delimiter: Char` | `Char` |
| `Value: string` | `string` |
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
| `OnGetItemImage: TsgcCheckGroupItemImageEvent` | [TsgcCheckGroupItemImageEvent](./TsgcCheckGroupItemImageEvent.md) |
| `OnModelChange: TsgcEditorModelChangeEvent` | [TsgcEditorModelChangeEvent](./TsgcEditorModelChangeEvent.md) |
| `OnMeasure: TsgcEditorMeasureEvent` | [TsgcEditorMeasureEvent](./TsgcEditorMeasureEvent.md) |

## Methods

```pascal
procedure Assign(Source: TPersistent);
procedure SetViewSize(aWidth, aHeight: Double);
function RowHeight: Double;
function HeaderHeight: Double;
function RowsPerColumn: Integer;
function ColumnWidth: Double;
function PreferredHeight: Double;
function ItemRect(aIndex: Integer): TsgcUIRect;
function BoxRect(aIndex: Integer): TsgcUIRect;
function FocusRect(aIndex: Integer): TsgcUIRect;
function SwatchRect(aIndex: Integer): TsgcUIRect;
function ImageRect(aIndex: Integer): TsgcUIRect;
function HitTest(aX, aY: Double): Integer;
function ItemAt(aX, aY: Double): Integer;
function ActiveIndex: Integer;
function LinkRect(aLink: Integer): TsgcUIRect;
function LinkText(aLink: Integer): string;
function LinksActive: Boolean;
procedure CheckAll(aChecked: Boolean);
procedure Toggle(aIndex: Integer);
function CheckedCount: Integer;
function KeyDown(var aKey: Word; aShift: TShiftState): Boolean;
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
function KeyPress(var aKey: Char): Boolean;
function MouseWheel(aShift: TShiftState; aWheelDelta: Integer; aX, aY: Double): Boolean;
function MouseLeave: Boolean;
procedure SaveToPNG(aStream: TStream; aWidth, aHeight: Integer; aScale: Double = 1);
procedure SaveToPNG(const aFileName: string; aWidth, aHeight: Integer; aScale: Double = 1);
procedure SaveToSVG(aStream: TStream; aWidth, aHeight: Integer; aScale: Double = 1);
procedure SaveToSVG(const aFileName: string; aWidth, aHeight: Integer; aScale: Double = 1);
```

