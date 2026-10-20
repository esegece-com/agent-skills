# TsgcVCLDashboard

unit: sgcDashboard_VCL

Add `sgcDashboard_VCL` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Properties

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `SelectedTile: TsgcVCLDashboardTile` | [TsgcVCLDashboardTile](../types/TsgcVCLDashboardTile.md) | `__property TsgcVCLDashboardTile * SelectedTile;` |
| `FilterBar: TsgcVCLDashboardFilterBar (read-only)` | [TsgcVCLDashboardFilterBar](../types/TsgcVCLDashboardFilterBar.md) | `__property TsgcVCLDashboardFilterBar * FilterBar /* read-only */;` |
| `ActiveBreakpoint: TsgcDashboardBreakpoint (read-only)` | [TsgcDashboardBreakpoint](../types/TsgcDashboardBreakpoint.md) | `__property TsgcDashboardBreakpoint ActiveBreakpoint /* read-only */;` |
| `Layout: TsgcDashboardLayout (read-only)` | [TsgcDashboardLayout](../types/TsgcDashboardLayout.md) | `__property TsgcDashboardLayout * Layout /* read-only */;` |
| `PrintSettings: TsgcUIPageSettings` | [TsgcUIPageSettings](../types/TsgcUIPageSettings.md) | `__property TsgcUIPageSettings * PrintSettings;` |
| `Theme: TsgcUITheme` | [TsgcUITheme](../types/TsgcUITheme.md) | `__property TsgcUITheme Theme;` |
| `Columns: Integer` | `Integer` | `__property int Columns;` |
| `RowHeight: Integer` | `Integer` | `__property int RowHeight;` |
| `Gap: Integer` | `Integer` | `__property int Gap;` |
| `Padding: Integer` | `Integer` | `__property int Padding;` |
| `AutoFlow: Boolean` | `Boolean` | `__property bool AutoFlow;` |
| `Breakpoints: TsgcDashboardBreakpoints` | [TsgcDashboardBreakpoints](../types/TsgcDashboardBreakpoints.md) | `__property TsgcDashboardBreakpoints * Breakpoints;` |
| `ShowFilterBar: Boolean` | `Boolean` | `__property bool ShowFilterBar;` |
| `EditMode: Boolean` | `Boolean` | `__property bool EditMode;` |
| `BiDiMode: TBiDiMode` | `TBiDiMode` | `__property TBiDiMode BiDiMode;` |
| `ParentBiDiMode: Boolean` | `Boolean` | `__property bool ParentBiDiMode;` |
| `AllowDrag: Boolean` | `Boolean` | `__property bool AllowDrag;` |
| `AllowResize: Boolean` | `Boolean` | `__property bool AllowResize;` |
| `Align` |  | `__property Align;` |
| `Anchors: TAnchors` | `TAnchors` | `__property TAnchors Anchors;` |
| `Constraints: TSizeConstraints` | `TSizeConstraints` | `__property TSizeConstraints * Constraints;` |
| `Enabled: Boolean` | `Boolean` | `__property bool Enabled;` |
| `ParentShowHint: Boolean` | `Boolean` | `__property bool ParentShowHint;` |
| `PopupMenu` |  | `__property PopupMenu;` |
| `ShowHint: Boolean` | `Boolean` | `__property bool ShowHint;` |
| `TabOrder: TTabOrder` | `TTabOrder` | `__property TTabOrder TabOrder;` |
| `TabStop: Boolean` | `Boolean` | `__property bool TabStop;` |
| `AccessibleName: string` | `string` | `__property UnicodeString AccessibleName;` |
| `AccessibleDescription: string` | `string` | `__property UnicodeString AccessibleDescription;` |
| `Visible: Boolean` | `Boolean` | `__property bool Visible;` |

## Events

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `OnBreakpointChanged: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnBreakpointChanged;` |
| `OnTileAdded: TsgcVCLDashboardTileEvent` | [TsgcVCLDashboardTileEvent](../types/TsgcVCLDashboardTileEvent.md) | `__property TsgcVCLDashboardTileEvent OnTileAdded;` |
| `OnFilterChanged: TsgcVCLDashboardFilterEvent` | [TsgcVCLDashboardFilterEvent](../types/TsgcVCLDashboardFilterEvent.md) | `__property TsgcVCLDashboardFilterEvent OnFilterChanged;` |
| `OnSelectionChanged: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnSelectionChanged;` |
| `OnTileRemoving: TsgcVCLDashboardTileRemovingEvent` | [TsgcVCLDashboardTileRemovingEvent](../types/TsgcVCLDashboardTileRemovingEvent.md) | `__property TsgcVCLDashboardTileRemovingEvent OnTileRemoving;` |
| `OnLayoutChanged: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnLayoutChanged;` |
| `OnClick: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnClick;` |
| `OnDblClick: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnDblClick;` |
| `OnMouseDown: TMouseEvent` | `TMouseEvent` | `__property TMouseEvent OnMouseDown;` |
| `OnMouseMove: TMouseMoveEvent` | `TMouseMoveEvent` | `__property TMouseMoveEvent OnMouseMove;` |
| `OnMouseUp: TMouseEvent` | `TMouseEvent` | `__property TMouseEvent OnMouseUp;` |
| `OnResize: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnResize;` |

## Methods

Delphi

```pascal
procedure Arrange;
function AddTile(const aKind: string): TsgcVCLDashboardTile;
function RemoveTile(aTile: TsgcVCLDashboardTile): Boolean;
procedure ClearFilters;
procedure Undo;
procedure Redo;
function CanUndo: Boolean;
function CanRedo: Boolean;
procedure NotifyDesignChange;
function GetAccRoot: TsgcUIAccElement;
function SaveLayout: string;
procedure LoadLayout(const aJSON: string);
procedure SaveLayoutToFile(const aFileName: string);
procedure LoadLayoutFromFile(const aFileName: string);
procedure SaveLayoutToStream(aStream: TStream);
procedure LoadLayoutFromStream(aStream: TStream);
procedure ApplyTheme;
function CreatePrintSource: TsgcUIPageSource;
procedure Print(aShowDialog: Boolean = True);
function ShowPrintPreview: Boolean;
procedure ExportToPDF(const aFileName: string);
```

C++Builder

```cpp
void __fastcall Arrange();
TsgcVCLDashboardTile * __fastcall AddTile(const UnicodeString aKind);
bool __fastcall RemoveTile(TsgcVCLDashboardTile * aTile);
void __fastcall ClearFilters();
void __fastcall Undo();
void __fastcall Redo();
bool __fastcall CanUndo();
bool __fastcall CanRedo();
void __fastcall NotifyDesignChange();
TsgcUIAccElement * __fastcall GetAccRoot();
UnicodeString __fastcall SaveLayout();
void __fastcall LoadLayout(const UnicodeString aJSON);
void __fastcall SaveLayoutToFile(const UnicodeString aFileName);
void __fastcall LoadLayoutFromFile(const UnicodeString aFileName);
void __fastcall SaveLayoutToStream(TStream * aStream);
void __fastcall LoadLayoutFromStream(TStream * aStream);
void __fastcall ApplyTheme();
TsgcUIPageSource * __fastcall CreatePrintSource();
void __fastcall Print(bool aShowDialog = True);
bool __fastcall ShowPrintPreview();
void __fastcall ExportToPDF(const UnicodeString aFileName);
```

