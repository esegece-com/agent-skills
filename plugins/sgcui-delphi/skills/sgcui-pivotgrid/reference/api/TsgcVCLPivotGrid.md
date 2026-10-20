# TsgcVCLPivotGrid

unit: sgcPivotGrid_VCL

Add `sgcPivotGrid_VCL` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Properties

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `Renderer: TsgcPivotGridRenderer (read-only)` | [TsgcPivotGridRenderer](../types/TsgcPivotGridRenderer.md) | `__property TsgcPivotGridRenderer * Renderer /* read-only */;` |
| `TopRow: Integer` | `Integer` | `__property int TopRow;` |
| `ScrollX: Integer` | `Integer` | `__property int ScrollX;` |
| `SelectedRow: Integer` | `Integer` | `__property int SelectedRow;` |
| `SelectedCol: Integer` | `Integer` | `__property int SelectedCol;` |
| `Align` |  | `__property Align;` |
| `Anchors: TAnchors` | `TAnchors` | `__property TAnchors Anchors;` |
| `Constraints: TSizeConstraints` | `TSizeConstraints` | `__property TSizeConstraints * Constraints;` |
| `Enabled: Boolean` | `Boolean` | `__property bool Enabled;` |
| `PopupMenu` |  | `__property PopupMenu;` |
| `ShowHint: Boolean` | `Boolean` | `__property bool ShowHint;` |
| `ParentShowHint: Boolean` | `Boolean` | `__property bool ParentShowHint;` |
| `TabOrder: TTabOrder` | `TTabOrder` | `__property TTabOrder TabOrder;` |
| `TabStop: Boolean` | `Boolean` | `__property bool TabStop;` |
| `Visible: Boolean` | `Boolean` | `__property bool Visible;` |
| `BorderStyle: TBorderStyle` | `TBorderStyle` | `__property TBorderStyle BorderStyle;` |
| `Pivot: TsgcPivotEngine` | [TsgcPivotEngine](../types/TsgcPivotEngine.md) | `__property TsgcPivotEngine * Pivot;` |
| `RowLayout: TsgcPivotRowLayout` | [TsgcPivotRowLayout](../types/TsgcPivotRowLayout.md) | `__property TsgcPivotRowLayout RowLayout;` |
| `RowHeight: Integer` | `Integer` | `__property int RowHeight;` |
| `HeaderHeight: Integer` | `Integer` | `__property int HeaderHeight;` |
| `IndentWidth: Integer` | `Integer` | `__property int IndentWidth;` |
| `MinColumnWidth: Integer` | `Integer` | `__property int MinColumnWidth;` |
| `MaxColumnWidth: Integer` | `Integer` | `__property int MaxColumnWidth;` |
| `AutoColumnWidths: Boolean` | `Boolean` | `__property bool AutoColumnWidths;` |
| `GridLines: Boolean` | `Boolean` | `__property bool GridLines;` |
| `AlternateRows: Boolean` | `Boolean` | `__property bool AlternateRows;` |
| `TotalsBold: Boolean` | `Boolean` | `__property bool TotalsBold;` |
| `ShowExpandButtons: Boolean` | `Boolean` | `__property bool ShowExpandButtons;` |
| `Theme: TsgcUITheme` | [TsgcUITheme](../types/TsgcUITheme.md) | `__property TsgcUITheme Theme;` |
| `AccentColor: TsgcUIColor` | `TsgcUIColor` | `__property TsgcUIColor AccentColor;` |
| `FontSize: Double` | `Double` | `__property double FontSize;` |
| `FormatRules: TsgcPivotFormatRules` | [TsgcPivotFormatRules](../types/TsgcPivotFormatRules.md) | `__property TsgcPivotFormatRules * FormatRules;` |
| `PrintSettings: TsgcUIPageSettings` | [TsgcUIPageSettings](../types/TsgcUIPageSettings.md) | `__property TsgcUIPageSettings * PrintSettings;` |
| `MaxFPS: Integer` | `Integer` | `__property int MaxFPS;` |
| `FrameCount: Cardinal (read-only)` | `Cardinal` | `__property unsigned int FrameCount /* read-only */;` |
| `OverlayFrameCount: Cardinal (read-only)` | `Cardinal` | `__property unsigned int OverlayFrameCount /* read-only */;` |
| `BiDiMode: TBiDiMode` | `TBiDiMode` | `__property TBiDiMode BiDiMode;` |
| `ParentBiDiMode: Boolean` | `Boolean` | `__property bool ParentBiDiMode;` |
| `AccessibleName: string` | `string` | `__property UnicodeString AccessibleName;` |
| `AccessibleDescription: string` | `string` | `__property UnicodeString AccessibleDescription;` |

## Events

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `OnCellClick: TsgcVCLPivotHitEvent` | [TsgcVCLPivotHitEvent](../types/TsgcVCLPivotHitEvent.md) | `__property TsgcVCLPivotHitEvent OnCellClick;` |
| `OnCellDblClick: TsgcVCLPivotHitEvent` | [TsgcVCLPivotHitEvent](../types/TsgcVCLPivotHitEvent.md) | `__property TsgcVCLPivotHitEvent OnCellDblClick;` |
| `OnDrillDown: TsgcVCLPivotDrillDownEvent` | [TsgcVCLPivotDrillDownEvent](../types/TsgcVCLPivotDrillDownEvent.md) | `__property TsgcVCLPivotDrillDownEvent OnDrillDown;` |
| `OnExpandChange: TsgcVCLPivotExpandEvent` | [TsgcVCLPivotExpandEvent](../types/TsgcVCLPivotExpandEvent.md) | `__property TsgcVCLPivotExpandEvent OnExpandChange;` |
| `OnGetCellStyle: TsgcPivotCellStyleEvent` | [TsgcPivotCellStyleEvent](../types/TsgcPivotCellStyleEvent.md) | `__property TsgcPivotCellStyleEvent OnGetCellStyle;` |
| `OnGetCellText: TsgcPivotCellTextEvent` | [TsgcPivotCellTextEvent](../types/TsgcPivotCellTextEvent.md) | `__property TsgcPivotCellTextEvent OnGetCellText;` |
| `OnSelectionChange: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnSelectionChange;` |
| `OnColumnResized: TsgcVCLPivotHitEvent` | [TsgcVCLPivotHitEvent](../types/TsgcVCLPivotHitEvent.md) | `__property TsgcVCLPivotHitEvent OnColumnResized;` |

## Methods

Delphi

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

C++Builder

```cpp
TsgcPivotHitInfo __fastcall HitTest(int X, int Y);
void __fastcall ScrollToCell(int aRowItem, int aDataCol);
void __fastcall Recalculate();
void __fastcall SaveToPNG(const UnicodeString aFileName, int aWidth = 0, int aHeight = 0);
void __fastcall SaveToSVG(const UnicodeString aFileName, int aWidth = 0, int aHeight = 0);
void __fastcall SaveToCSV(const UnicodeString aFileName);
void __fastcall SaveToJSON(const UnicodeString aFileName);
void __fastcall SaveToHTML(const UnicodeString aFileName);
void __fastcall SaveToXLSX(TStream * aStream, const UnicodeString aSheetName = '');
TsgcUIPageSource * __fastcall CreatePrintSource();
void __fastcall Print(bool aShowDialog = True);
bool __fastcall ShowPrintPreview();
void __fastcall ExportToPDF(const UnicodeString aFileName);
UnicodeString __fastcall SaveLayoutToString();
void __fastcall LoadLayoutFromString(const UnicodeString aJSON);
void __fastcall SaveLayoutToFile(const UnicodeString aFileName);
void __fastcall LoadLayoutFromFile(const UnicodeString aFileName);
void __fastcall ContentChanged();
void __fastcall OverlayChanged();
TPoint __fastcall ClientToLogical(const TPoint &aPoint);
TRect __fastcall LogicalToClient(const TRect &aRect);
TsgcUIAccElement * __fastcall GetAccRoot();
```

