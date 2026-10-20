# TsgcFMXPivotGrid

kind: class
unit: sgcPivotGrid_FMX

## Properties

| Delphi | Type |
| --- | --- |
| `Renderer: TsgcPivotGridRenderer (read-only)` | [TsgcPivotGridRenderer](./TsgcPivotGridRenderer.md) |
| `TopRow: Integer` | `Integer` |
| `ScrollX: Integer` | `Integer` |
| `SelectedRow: Integer` | `Integer` |
| `SelectedCol: Integer` | `Integer` |
| `VertBarVisible: Boolean (read-only)` | `Boolean` |
| `HorzBarVisible: Boolean (read-only)` | `Boolean` |
| `Pivot: TsgcPivotEngine` | [TsgcPivotEngine](./TsgcPivotEngine.md) |
| `RowLayout: TsgcPivotRowLayout` | [TsgcPivotRowLayout](./TsgcPivotRowLayout.md) |
| `RowHeight: Integer` | `Integer` |
| `HeaderHeight: Integer` | `Integer` |
| `IndentWidth: Integer` | `Integer` |
| `MinColumnWidth: Integer` | `Integer` |
| `MaxColumnWidth: Integer` | `Integer` |
| `AutoColumnWidths: Boolean` | `Boolean` |
| `GridLines: Boolean` | `Boolean` |
| `AlternateRows: Boolean` | `Boolean` |
| `TotalsBold: Boolean` | `Boolean` |
| `ShowExpandButtons: Boolean` | `Boolean` |
| `Theme: TsgcUITheme` | [TsgcUITheme](./TsgcUITheme.md) |
| `AccentColor: TsgcUIColor` | `TsgcUIColor` |
| `FontSize: Double` | `Double` |
| `FormatRules: TsgcPivotFormatRules` | [TsgcPivotFormatRules](./TsgcPivotFormatRules.md) |
| `PrintSettings: TsgcUIPageSettings` | [TsgcUIPageSettings](./TsgcUIPageSettings.md) |
| `MaxFPS: Integer` | `Integer` |
| `Align` |  |
| `Anchors: TAnchors` | `TAnchors` |
| `CanFocus` |  |
| `ClipChildren: Boolean` | `Boolean` |
| `ClipParent: Boolean` | `Boolean` |
| `Cursor: TCursor` | `TCursor` |
| `Enabled: Boolean` | `Boolean` |
| `Locked: Boolean` | `Boolean` |
| `Height` |  |
| `HitTest` |  |
| `Padding` |  |
| `Opacity` |  |
| `Margins` |  |
| `PopupMenu` |  |
| `Position` |  |
| `Size` |  |
| `TabOrder: TTabOrder` | `TTabOrder` |
| `TabStop: Boolean` | `Boolean` |
| `Visible: Boolean` | `Boolean` |
| `Width` |  |
| `ParentShowHint: Boolean` | `Boolean` |
| `ShowHint: Boolean` | `Boolean` |
| `FrameCount: Cardinal (read-only)` | `Cardinal` |
| `OverlayFrameCount: Cardinal (read-only)` | `Cardinal` |
| `BiDiMode: TBiDiMode` | `TBiDiMode` |
| `ParentBiDiMode: Boolean` | `Boolean` |
| `AccessibleName: string` | `string` |
| `AccessibleDescription: string` | `string` |

## Events

| Delphi | Type |
| --- | --- |
| `OnCellClick: TsgcFMXPivotHitEvent` | [TsgcFMXPivotHitEvent](./TsgcFMXPivotHitEvent.md) |
| `OnCellDblClick: TsgcFMXPivotHitEvent` | [TsgcFMXPivotHitEvent](./TsgcFMXPivotHitEvent.md) |
| `OnDrillDown: TsgcFMXPivotDrillDownEvent` | [TsgcFMXPivotDrillDownEvent](./TsgcFMXPivotDrillDownEvent.md) |
| `OnExpandChange: TsgcFMXPivotExpandEvent` | [TsgcFMXPivotExpandEvent](./TsgcFMXPivotExpandEvent.md) |
| `OnGetCellStyle: TsgcPivotCellStyleEvent` | [TsgcPivotCellStyleEvent](./TsgcPivotCellStyleEvent.md) |
| `OnGetCellText: TsgcPivotCellTextEvent` | [TsgcPivotCellTextEvent](./TsgcPivotCellTextEvent.md) |
| `OnSelectionChange: TNotifyEvent` | `TNotifyEvent` |
| `OnColumnResized: TsgcFMXPivotHitEvent` | [TsgcFMXPivotHitEvent](./TsgcFMXPivotHitEvent.md) |
| `OnClick: TNotifyEvent` | `TNotifyEvent` |
| `OnEnter: TNotifyEvent` | `TNotifyEvent` |
| `OnExit: TNotifyEvent` | `TNotifyEvent` |
| `OnKeyDown: TKeyEvent` | `TKeyEvent` |
| `OnKeyUp: TKeyEvent` | `TKeyEvent` |
| `OnMouseDown: TMouseEvent` | `TMouseEvent` |
| `OnMouseMove: TMouseMoveEvent` | `TMouseMoveEvent` |
| `OnMouseUp: TMouseEvent` | `TMouseEvent` |
| `OnMouseWheel: TMouseWheelEvent` | `TMouseWheelEvent` |
| `OnMouseEnter: TNotifyEvent` | `TNotifyEvent` |
| `OnMouseLeave: TNotifyEvent` | `TNotifyEvent` |
| `OnPainting` |  |
| `OnPaint` |  |
| `OnResize: TNotifyEvent` | `TNotifyEvent` |
| `OnResized` |  |

## Methods

```pascal
function HitAt(X, Y: Single): TsgcPivotHitInfo;
procedure ScrollToCell(aRowItem, aDataCol: Integer);
procedure Recalculate;
procedure SaveToPNG(const aFileName: string; aWidth: Integer = 0; aHeight: Integer = 0);
procedure SaveToSVG(const aFileName: string; aWidth: Integer = 0; aHeight: Integer = 0);
procedure SaveToCSV(const aFileName: string);
procedure SaveToJSON(const aFileName: string);
procedure SaveToHTML(const aFileName: string);
procedure SaveToXLSX(aStream: TStream; const aSheetName: string = '');
function CreatePrintSource: TsgcUIPageSource;
procedure Print(aShowDialog: Boolean = True);
function ShowPrintPreview: Boolean;
procedure ExportToPDF(const aFileName: string);
function SaveLayoutToString: string;
procedure LoadLayoutFromString(const aJSON: string);
procedure SaveLayoutToFile(const aFileName: string);
procedure LoadLayoutFromFile(const aFileName: string);
class function DetectPixelOrder(var aData: TBitmapData) : TsgcUIFMXPixelOrder;
class procedure CopyToBitmapData(aRasterizer: TsgcUIRasterizer; var aData: TBitmapData);
procedure ContentChanged;
procedure OverlayChanged;
function ResolvedBiDiMode: TBiDiMode;
function LogicalPoint(X, Y: Single): TPointF;
function GetAccRoot: TsgcUIAccElement;
```

