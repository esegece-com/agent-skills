# TsgcFMXDashboardChartTile

unit: sgcDashboardCharts_Tile_FMX

Add `sgcDashboardCharts_Tile_FMX` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Properties

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `Chart: TsgcFMXChart (read-only)` | [TsgcFMXChart](../types/TsgcFMXChart.md) | `__property TsgcFMXChart * Chart /* read-only */;` |
| `ArgumentColumn: string` | `string` | `__property UnicodeString ArgumentColumn;` |
| `ValueColumns: TStrings` | `TStrings` | `__property TStrings * ValueColumns;` |
| `Aggregate: TsgcDashboardAggregate` | [TsgcDashboardAggregate](../types/TsgcDashboardAggregate.md) | `__property TsgcDashboardAggregate Aggregate;` |
| `ChartKind: TsgcChartTableLinkKind` | [TsgcChartTableLinkKind](../types/TsgcChartTableLinkKind.md) | `__property TsgcChartTableLinkKind ChartKind;` |
| `View: TsgcDashboardDataView (read-only)` | [TsgcDashboardDataView](../types/TsgcDashboardDataView.md) | `__property TsgcDashboardDataView * View /* read-only */;` |
| `DataSource: TsgcDashboardDataSource` | [TsgcDashboardDataSource](../types/TsgcDashboardDataSource.md) | `__property TsgcDashboardDataSource * DataSource;` |
| `CrossFilterSource: Boolean` | `Boolean` | `__property bool CrossFilterSource;` |
| `CrossFilterTarget: Boolean` | `Boolean` | `__property bool CrossFilterTarget;` |
| `Dashboard: TsgcFMXDashboard (read-only)` | [TsgcFMXDashboard](../types/TsgcFMXDashboard.md) | `__property TsgcFMXDashboard * Dashboard /* read-only */;` |
| `RuntimeCreated: Boolean (read-only)` | `Boolean` | `__property bool RuntimeCreated /* read-only */;` |
| `CompactCell: TsgcDashboardTileCell` | [TsgcDashboardTileCell](../types/TsgcDashboardTileCell.md) | `__property TsgcDashboardTileCell * CompactCell;` |
| `MediumCell: TsgcDashboardTileCell` | [TsgcDashboardTileCell](../types/TsgcDashboardTileCell.md) | `__property TsgcDashboardTileCell * MediumCell;` |
| `Title: string` | `string` | `__property UnicodeString Title;` |
| `ShowHeader: Boolean` | `Boolean` | `__property bool ShowHeader;` |
| `ContentPadding: Integer` | `Integer` | `__property int ContentPadding;` |
| `Col: Integer` | `Integer` | `__property int Col;` |
| `Row: Integer` | `Integer` | `__property int Row;` |
| `ColSpan: Integer` | `Integer` | `__property int ColSpan;` |
| `RowSpan: Integer` | `Integer` | `__property int RowSpan;` |
| `ParentTheme: Boolean` | `Boolean` | `__property bool ParentTheme;` |
| `Theme: TsgcUITheme` | [TsgcUITheme](../types/TsgcUITheme.md) | `__property TsgcUITheme Theme;` |
| `Anchors: TAnchors` | `TAnchors` | `__property TAnchors Anchors;` |
| `ClipChildren: Boolean` | `Boolean` | `__property bool ClipChildren;` |
| `ClipParent: Boolean` | `Boolean` | `__property bool ClipParent;` |
| `Cursor: TCursor` | `TCursor` | `__property TCursor Cursor;` |
| `Enabled: Boolean` | `Boolean` | `__property bool Enabled;` |
| `Locked: Boolean` | `Boolean` | `__property bool Locked;` |
| `Height` |  | `__property Height;` |
| `Hint: string` | `string` | `__property UnicodeString Hint;` |
| `HitTest` |  | `__property HitTest;` |
| `Padding` |  | `__property Padding;` |
| `Opacity` |  | `__property Opacity;` |
| `Margins` |  | `__property Margins;` |
| `PopupMenu` |  | `__property PopupMenu;` |
| `Position` |  | `__property Position;` |
| `Size` |  | `__property Size;` |
| `Visible: Boolean` | `Boolean` | `__property bool Visible;` |
| `Width` |  | `__property Width;` |
| `ParentShowHint: Boolean` | `Boolean` | `__property bool ParentShowHint;` |
| `ShowHint: Boolean` | `Boolean` | `__property bool ShowHint;` |
| `FrameCount: Cardinal (read-only)` | `Cardinal` | `__property unsigned int FrameCount /* read-only */;` |
| `OverlayFrameCount: Cardinal (read-only)` | `Cardinal` | `__property unsigned int OverlayFrameCount /* read-only */;` |
| `MaxFPS: Integer` | `Integer` | `__property int MaxFPS;` |
| `BiDiMode: TBiDiMode` | `TBiDiMode` | `__property TBiDiMode BiDiMode;` |
| `ParentBiDiMode: Boolean` | `Boolean` | `__property bool ParentBiDiMode;` |
| `AccessibleName: string` | `string` | `__property UnicodeString AccessibleName;` |
| `AccessibleDescription: string` | `string` | `__property UnicodeString AccessibleDescription;` |

## Events

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `OnSeriesClick: TsgcChartHitEvent` | [TsgcChartHitEvent](../types/TsgcChartHitEvent.md) | `__property TsgcChartHitEvent OnSeriesClick;` |
| `OnClick: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnClick;` |
| `OnDblClick: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnDblClick;` |
| `OnMouseDown: TMouseEvent` | `TMouseEvent` | `__property TMouseEvent OnMouseDown;` |
| `OnMouseMove: TMouseMoveEvent` | `TMouseMoveEvent` | `__property TMouseMoveEvent OnMouseMove;` |
| `OnMouseUp: TMouseEvent` | `TMouseEvent` | `__property TMouseEvent OnMouseUp;` |
| `OnMouseEnter: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnMouseEnter;` |
| `OnMouseLeave: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnMouseLeave;` |
| `OnPainting` |  | `__property OnPainting;` |
| `OnPaint` |  | `__property OnPaint;` |
| `OnResize: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnResize;` |
| `OnResized` |  | `__property OnResized;` |

## Methods

Delphi

```pascal
function DataTileKind: string;
procedure DataTileColumns(aList: TStrings);
procedure DoChartSeriesClick(Sender: TObject; const aHit: TsgcChartHitInfo);
function DataTileSource: TsgcDashboardDataSource;
function DataTileValueText: string;
procedure GetDesignProperties(aList: TsgcDashboardDesignProperties);
function SetDesignProperty(const aName, aValue: string): Boolean;
function GetCell: TsgcDashboardCell;
procedure SetCell(const aCell: TsgcDashboardCell);
function GetBreakpointCell(aBreakpoint: TsgcDashboardBreakpoint) : TsgcDashboardTileCell;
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
UnicodeString __fastcall DataTileKind();
void __fastcall DataTileColumns(TStrings * aList);
void __fastcall DoChartSeriesClick(TObject * Sender, const TsgcChartHitInfo &aHit);
TsgcDashboardDataSource * __fastcall DataTileSource();
UnicodeString __fastcall DataTileValueText();
void __fastcall GetDesignProperties(TsgcDashboardDesignProperties * aList);
bool __fastcall SetDesignProperty(const UnicodeString aName, const UnicodeString aValue);
TsgcDashboardCell __fastcall GetCell();
void __fastcall SetCell(const TsgcDashboardCell &aCell);
TsgcDashboardTileCell * __fastcall GetBreakpointCell(TsgcDashboardBreakpoint aBreakpoint);
static TsgcUIFMXPixelOrder __fastcall DetectPixelOrder(TBitmapData &aData);
static void __fastcall CopyToBitmapData(TsgcUIRasterizer * aRasterizer, TBitmapData &aData);
void __fastcall ContentChanged();
void __fastcall OverlayChanged();
TBiDiMode __fastcall ResolvedBiDiMode();
TPointF __fastcall LogicalPoint(float X, float Y);
TsgcUIAccElement * __fastcall GetAccRoot();
```

