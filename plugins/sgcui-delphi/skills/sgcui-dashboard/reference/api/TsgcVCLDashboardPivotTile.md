# TsgcVCLDashboardPivotTile

unit: sgcDashboardPivotGrid_Tile_VCL

Add `sgcDashboardPivotGrid_Tile_VCL` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Properties

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `Pivot: TsgcVCLPivotGrid (read-only)` | [TsgcVCLPivotGrid](../types/TsgcVCLPivotGrid.md) | `__property TsgcVCLPivotGrid * Pivot /* read-only */;` |
| `RowField: string` | `string` | `__property UnicodeString RowField;` |
| `ColumnField: string` | `string` | `__property UnicodeString ColumnField;` |
| `ValueField: string` | `string` | `__property UnicodeString ValueField;` |
| `Aggregate: TsgcDashboardAggregate` | [TsgcDashboardAggregate](../types/TsgcDashboardAggregate.md) | `__property TsgcDashboardAggregate Aggregate;` |
| `View: TsgcDashboardDataView (read-only)` | [TsgcDashboardDataView](../types/TsgcDashboardDataView.md) | `__property TsgcDashboardDataView * View /* read-only */;` |
| `DataSource: TsgcDashboardDataSource` | [TsgcDashboardDataSource](../types/TsgcDashboardDataSource.md) | `__property TsgcDashboardDataSource * DataSource;` |
| `CrossFilterSource: Boolean` | `Boolean` | `__property bool CrossFilterSource;` |
| `CrossFilterTarget: Boolean` | `Boolean` | `__property bool CrossFilterTarget;` |
| `DesignTile: Boolean (read-only)` | `Boolean` | `__property bool DesignTile /* read-only */;` |
| `Dashboard: TsgcVCLDashboard (read-only)` | [TsgcVCLDashboard](../types/TsgcVCLDashboard.md) | `__property TsgcVCLDashboard * Dashboard /* read-only */;` |
| `Title: string` | `string` | `__property UnicodeString Title;` |
| `ShowHeader: Boolean` | `Boolean` | `__property bool ShowHeader;` |
| `Col: Integer` | `Integer` | `__property int Col;` |
| `Row: Integer` | `Integer` | `__property int Row;` |
| `ColSpan: Integer` | `Integer` | `__property int ColSpan;` |
| `RowSpan: Integer` | `Integer` | `__property int RowSpan;` |
| `CompactCell: TsgcDashboardTileCell` | [TsgcDashboardTileCell](../types/TsgcDashboardTileCell.md) | `__property TsgcDashboardTileCell * CompactCell;` |
| `MediumCell: TsgcDashboardTileCell` | [TsgcDashboardTileCell](../types/TsgcDashboardTileCell.md) | `__property TsgcDashboardTileCell * MediumCell;` |
| `ParentTheme: Boolean` | `Boolean` | `__property bool ParentTheme;` |
| `Theme: TsgcUITheme` | [TsgcUITheme](../types/TsgcUITheme.md) | `__property TsgcUITheme Theme;` |
| `Locked: Boolean` | `Boolean` | `__property bool Locked;` |
| `Constraints: TSizeConstraints` | `TSizeConstraints` | `__property TSizeConstraints * Constraints;` |
| `Enabled: Boolean` | `Boolean` | `__property bool Enabled;` |
| `Hint: string` | `string` | `__property UnicodeString Hint;` |
| `ParentShowHint: Boolean` | `Boolean` | `__property bool ParentShowHint;` |
| `PopupMenu` |  | `__property PopupMenu;` |
| `ShowHint: Boolean` | `Boolean` | `__property bool ShowHint;` |
| `Visible: Boolean` | `Boolean` | `__property bool Visible;` |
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
| `OnCellClick: TsgcVCLPivotHitEvent` | [TsgcVCLPivotHitEvent](../types/TsgcVCLPivotHitEvent.md) | `__property TsgcVCLPivotHitEvent OnCellClick;` |
| `OnClick: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnClick;` |
| `OnContextPopup: TContextPopupEvent` | `TContextPopupEvent` | `__property TContextPopupEvent OnContextPopup;` |
| `OnDblClick: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnDblClick;` |
| `OnMouseDown: TMouseEvent` | `TMouseEvent` | `__property TMouseEvent OnMouseDown;` |
| `OnMouseMove: TMouseMoveEvent` | `TMouseMoveEvent` | `__property TMouseMoveEvent OnMouseMove;` |
| `OnMouseUp: TMouseEvent` | `TMouseEvent` | `__property TMouseEvent OnMouseUp;` |
| `OnResize: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnResize;` |

## Methods

Delphi

```pascal
function DataTileKind: string;
procedure DataTileColumns(aList: TStrings);
procedure DoPivotCellClick(Sender: TObject; const aHit: TsgcPivotHitInfo);
procedure AfterConstruction;
function DataTileSource: TsgcDashboardDataSource;
function DataTileValueText: string;
procedure GetDesignProperties(aList: TsgcDashboardDesignProperties);
function SetDesignProperty(const aName, aValue: string): Boolean;
procedure SetBounds(aLeft, aTop, aWidth, aHeight: Integer);
function GetCell: TsgcDashboardCell;
procedure SetCell(const aCell: TsgcDashboardCell);
procedure ContentChanged;
procedure OverlayChanged;
function ClientToLogical(const aPoint: TPoint): TPoint;
function LogicalToClient(const aRect: TRect): TRect;
function GetAccRoot: TsgcUIAccElement;
```

C++Builder

```cpp
UnicodeString __fastcall DataTileKind();
void __fastcall DataTileColumns(TStrings * aList);
void __fastcall DoPivotCellClick(TObject * Sender, const TsgcPivotHitInfo &aHit);
void __fastcall AfterConstruction();
TsgcDashboardDataSource * __fastcall DataTileSource();
UnicodeString __fastcall DataTileValueText();
void __fastcall GetDesignProperties(TsgcDashboardDesignProperties * aList);
bool __fastcall SetDesignProperty(const UnicodeString aName, const UnicodeString aValue);
void __fastcall SetBounds(int aLeft, int aTop, int aWidth, int aHeight);
TsgcDashboardCell __fastcall GetCell();
void __fastcall SetCell(const TsgcDashboardCell &aCell);
void __fastcall ContentChanged();
void __fastcall OverlayChanged();
TPoint __fastcall ClientToLogical(const TPoint &aPoint);
TRect __fastcall LogicalToClient(const TRect &aRect);
TsgcUIAccElement * __fastcall GetAccRoot();
```

