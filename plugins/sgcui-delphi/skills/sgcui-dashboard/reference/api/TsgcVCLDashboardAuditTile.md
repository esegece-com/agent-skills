# TsgcVCLDashboardAuditTile

unit: sgcDashboard_ActivityTile_VCL

Add `sgcDashboard_ActivityTile_VCL` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Properties

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `Feed: TsgcVCLAuditTrail (read-only)` | [TsgcVCLAuditTrail](../types/TsgcVCLAuditTrail.md) | `__property TsgcVCLAuditTrail * Feed /* read-only */;` |
| `Model: TsgcDashboardActivityModel` | [TsgcDashboardActivityModel](../types/TsgcDashboardActivityModel.md) | `__property TsgcDashboardActivityModel * Model;` |
| `Images: TCustomImageList` | `TCustomImageList` | `__property TCustomImageList * Images;` |
| `Compact: Boolean` | `Boolean` | `__property bool Compact;` |
| `GroupByDay: Boolean` | `Boolean` | `__property bool GroupByDay;` |
| `TimeStyle: TsgcDashboardActivityTimeStyle` | [TsgcDashboardActivityTimeStyle](../types/TsgcDashboardActivityTimeStyle.md) | `__property TsgcDashboardActivityTimeStyle TimeStyle;` |
| `ShowSearch: Boolean` | `Boolean` | `__property bool ShowSearch;` |
| `FilterActorId: string` | `string` | `__property UnicodeString FilterActorId;` |
| `FilterVerbs: string` | `string` | `__property UnicodeString FilterVerbs;` |
| `FilterObjectType: string` | `string` | `__property UnicodeString FilterObjectType;` |
| `FilterText: string` | `string` | `__property UnicodeString FilterText;` |
| `Columns: TsgcDashboardAuditColumns` | `TsgcDashboardAuditColumns` | `__property TsgcDashboardAuditColumns Columns;` |
| `Striped: Boolean` | `Boolean` | `__property bool Striped;` |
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
function DataTileValueText: string;
procedure AfterConstruction;
function DataTileSource: TsgcDashboardDataSource;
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
UnicodeString __fastcall DataTileValueText();
void __fastcall AfterConstruction();
TsgcDashboardDataSource * __fastcall DataTileSource();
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

