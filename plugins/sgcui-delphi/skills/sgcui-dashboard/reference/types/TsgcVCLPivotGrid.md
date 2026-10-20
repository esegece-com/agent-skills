# TsgcVCLPivotGrid

kind: class
unit: sgcPivotGrid_VCL

## Properties

| Delphi | Type |
| --- | --- |
| `Renderer: TsgcPivotGridRenderer (read-only)` | [TsgcPivotGridRenderer](./TsgcPivotGridRenderer.md) |
| `TopRow: Integer` | `Integer` |
| `ScrollX: Integer` | `Integer` |
| `SelectedRow: Integer` | `Integer` |
| `SelectedCol: Integer` | `Integer` |
| `Align` |  |
| `Anchors: TAnchors` | `TAnchors` |
| `Constraints: TSizeConstraints` | `TSizeConstraints` |
| `Enabled: Boolean` | `Boolean` |
| `PopupMenu` |  |
| `ShowHint: Boolean` | `Boolean` |
| `ParentShowHint: Boolean` | `Boolean` |
| `TabOrder: TTabOrder` | `TTabOrder` |
| `TabStop: Boolean` | `Boolean` |
| `Visible: Boolean` | `Boolean` |
| `BorderStyle: TBorderStyle` | `TBorderStyle` |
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
| `FrameCount: Cardinal (read-only)` | `Cardinal` |
| `OverlayFrameCount: Cardinal (read-only)` | `Cardinal` |
| `BiDiMode: TBiDiMode` | `TBiDiMode` |
| `ParentBiDiMode: Boolean` | `Boolean` |
| `AccessibleName: string` | `string` |
| `AccessibleDescription: string` | `string` |

## Events

| Delphi | Type |
| --- | --- |
| `OnCellClick: TsgcVCLPivotHitEvent` | [TsgcVCLPivotHitEvent](./TsgcVCLPivotHitEvent.md) |
| `OnCellDblClick: TsgcVCLPivotHitEvent` | [TsgcVCLPivotHitEvent](./TsgcVCLPivotHitEvent.md) |
| `OnDrillDown: TsgcVCLPivotDrillDownEvent` | [TsgcVCLPivotDrillDownEvent](./TsgcVCLPivotDrillDownEvent.md) |
| `OnExpandChange: TsgcVCLPivotExpandEvent` | [TsgcVCLPivotExpandEvent](./TsgcVCLPivotExpandEvent.md) |
| `OnGetCellStyle: TsgcPivotCellStyleEvent` | [TsgcPivotCellStyleEvent](./TsgcPivotCellStyleEvent.md) |
| `OnGetCellText: TsgcPivotCellTextEvent` | [TsgcPivotCellTextEvent](./TsgcPivotCellTextEvent.md) |
| `OnSelectionChange: TNotifyEvent` | `TNotifyEvent` |
| `OnColumnResized: TsgcVCLPivotHitEvent` | [TsgcVCLPivotHitEvent](./TsgcVCLPivotHitEvent.md) |

## Methods

```pascal
function HitTest(X, Y: Integer): TsgcPivotHitInfo;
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
procedure ContentChanged;
procedure OverlayChanged;
function ClientToLogical(const aPoint: TPoint): TPoint;
function LogicalToClient(const aRect: TRect): TRect;
function GetAccRoot: TsgcUIAccElement;
```

