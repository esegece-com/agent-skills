# TsgcFMXPivotGrid

unit: sgcPivotGrid_FMX

Add `sgcPivotGrid_FMX` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Properties

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `Renderer: TsgcPivotGridRenderer (read-only)` | [TsgcPivotGridRenderer](../types/TsgcPivotGridRenderer.md) | `__property TsgcPivotGridRenderer * Renderer /* read-only */;` |
| `TopRow: Integer` | `Integer` | `__property int TopRow;` |
| `ScrollX: Integer` | `Integer` | `__property int ScrollX;` |
| `SelectedRow: Integer` | `Integer` | `__property int SelectedRow;` |
| `SelectedCol: Integer` | `Integer` | `__property int SelectedCol;` |
| `VertBarVisible: Boolean (read-only)` | `Boolean` | `__property bool VertBarVisible /* read-only */;` |
| `HorzBarVisible: Boolean (read-only)` | `Boolean` | `__property bool HorzBarVisible /* read-only */;` |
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
| `Align` |  | `__property Align;` |
| `Anchors: TAnchors` | `TAnchors` | `__property TAnchors Anchors;` |
| `CanFocus` |  | `__property CanFocus;` |
| `ClipChildren: Boolean` | `Boolean` | `__property bool ClipChildren;` |
| `ClipParent: Boolean` | `Boolean` | `__property bool ClipParent;` |
| `Cursor: TCursor` | `TCursor` | `__property TCursor Cursor;` |
| `Enabled: Boolean` | `Boolean` | `__property bool Enabled;` |
| `Locked: Boolean` | `Boolean` | `__property bool Locked;` |
| `Height` |  | `__property Height;` |
| `HitTest` |  | `__property HitTest;` |
| `Padding` |  | `__property Padding;` |
| `Opacity` |  | `__property Opacity;` |
| `Margins` |  | `__property Margins;` |
| `PopupMenu` |  | `__property PopupMenu;` |
| `Position` |  | `__property Position;` |
| `Size` |  | `__property Size;` |
| `TabOrder: TTabOrder` | `TTabOrder` | `__property TTabOrder TabOrder;` |
| `TabStop: Boolean` | `Boolean` | `__property bool TabStop;` |
| `Visible: Boolean` | `Boolean` | `__property bool Visible;` |
| `Width` |  | `__property Width;` |
| `ParentShowHint: Boolean` | `Boolean` | `__property bool ParentShowHint;` |
| `ShowHint: Boolean` | `Boolean` | `__property bool ShowHint;` |
| `FrameCount: Cardinal (read-only)` | `Cardinal` | `__property unsigned int FrameCount /* read-only */;` |
| `OverlayFrameCount: Cardinal (read-only)` | `Cardinal` | `__property unsigned int OverlayFrameCount /* read-only */;` |
| `BiDiMode: TBiDiMode` | `TBiDiMode` | `__property TBiDiMode BiDiMode;` |
| `ParentBiDiMode: Boolean` | `Boolean` | `__property bool ParentBiDiMode;` |
| `AccessibleName: string` | `string` | `__property UnicodeString AccessibleName;` |
| `AccessibleDescription: string` | `string` | `__property UnicodeString AccessibleDescription;` |

## Events

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `OnCellClick: TsgcFMXPivotHitEvent` | [TsgcFMXPivotHitEvent](../types/TsgcFMXPivotHitEvent.md) | `__property TsgcFMXPivotHitEvent OnCellClick;` |
| `OnCellDblClick: TsgcFMXPivotHitEvent` | [TsgcFMXPivotHitEvent](../types/TsgcFMXPivotHitEvent.md) | `__property TsgcFMXPivotHitEvent OnCellDblClick;` |
| `OnDrillDown: TsgcFMXPivotDrillDownEvent` | [TsgcFMXPivotDrillDownEvent](../types/TsgcFMXPivotDrillDownEvent.md) | `__property TsgcFMXPivotDrillDownEvent OnDrillDown;` |
| `OnExpandChange: TsgcFMXPivotExpandEvent` | [TsgcFMXPivotExpandEvent](../types/TsgcFMXPivotExpandEvent.md) | `__property TsgcFMXPivotExpandEvent OnExpandChange;` |
| `OnGetCellStyle: TsgcPivotCellStyleEvent` | [TsgcPivotCellStyleEvent](../types/TsgcPivotCellStyleEvent.md) | `__property TsgcPivotCellStyleEvent OnGetCellStyle;` |
| `OnGetCellText: TsgcPivotCellTextEvent` | [TsgcPivotCellTextEvent](../types/TsgcPivotCellTextEvent.md) | `__property TsgcPivotCellTextEvent OnGetCellText;` |
| `OnSelectionChange: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnSelectionChange;` |
| `OnColumnResized: TsgcFMXPivotHitEvent` | [TsgcFMXPivotHitEvent](../types/TsgcFMXPivotHitEvent.md) | `__property TsgcFMXPivotHitEvent OnColumnResized;` |
| `OnClick: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnClick;` |
| `OnEnter: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnEnter;` |
| `OnExit: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnExit;` |
| `OnKeyDown: TKeyEvent` | `TKeyEvent` | `__property TKeyEvent OnKeyDown;` |
| `OnKeyUp: TKeyEvent` | `TKeyEvent` | `__property TKeyEvent OnKeyUp;` |
| `OnMouseDown: TMouseEvent` | `TMouseEvent` | `__property TMouseEvent OnMouseDown;` |
| `OnMouseMove: TMouseMoveEvent` | `TMouseMoveEvent` | `__property TMouseMoveEvent OnMouseMove;` |
| `OnMouseUp: TMouseEvent` | `TMouseEvent` | `__property TMouseEvent OnMouseUp;` |
| `OnMouseWheel: TMouseWheelEvent` | `TMouseWheelEvent` | `__property TMouseWheelEvent OnMouseWheel;` |
| `OnMouseEnter: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnMouseEnter;` |
| `OnMouseLeave: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnMouseLeave;` |
| `OnPainting` |  | `__property OnPainting;` |
| `OnPaint` |  | `__property OnPaint;` |
| `OnResize: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnResize;` |
| `OnResized` |  | `__property OnResized;` |

## Methods

Delphi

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

C++Builder

```cpp
TsgcPivotHitInfo __fastcall HitAt(float X, float Y);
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
static TsgcUIFMXPixelOrder __fastcall DetectPixelOrder(TBitmapData &aData);
static void __fastcall CopyToBitmapData(TsgcUIRasterizer * aRasterizer, TBitmapData &aData);
void __fastcall ContentChanged();
void __fastcall OverlayChanged();
TBiDiMode __fastcall ResolvedBiDiMode();
TPointF __fastcall LogicalPoint(float X, float Y);
TsgcUIAccElement * __fastcall GetAccRoot();
```

