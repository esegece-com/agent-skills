# TsgcFMXDashboard

unit: sgcDashboard_FMX

Add `sgcDashboard_FMX` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Properties

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `FilterBar: TsgcFMXDashboardFilterBar (read-only)` | [TsgcFMXDashboardFilterBar](../types/TsgcFMXDashboardFilterBar.md) | `__property TsgcFMXDashboardFilterBar * FilterBar /* read-only */;` |
| `CanUndo: Boolean (read-only)` | `Boolean` | `__property bool CanUndo /* read-only */;` |
| `CanRedo: Boolean (read-only)` | `Boolean` | `__property bool CanRedo /* read-only */;` |
| `SelectedTile: TsgcFMXDashboardTile` | [TsgcFMXDashboardTile](../types/TsgcFMXDashboardTile.md) | `__property TsgcFMXDashboardTile * SelectedTile;` |
| `ActiveBreakpoint: TsgcDashboardBreakpoint (read-only)` | [TsgcDashboardBreakpoint](../types/TsgcDashboardBreakpoint.md) | `__property TsgcDashboardBreakpoint ActiveBreakpoint /* read-only */;` |
| `Layout: TsgcDashboardLayout (read-only)` | [TsgcDashboardLayout](../types/TsgcDashboardLayout.md) | `__property TsgcDashboardLayout * Layout /* read-only */;` |
| `AccessibleName: string` | `string` | `__property UnicodeString AccessibleName;` |
| `AccessibleDescription: string` | `string` | `__property UnicodeString AccessibleDescription;` |
| `CanFocus` |  | `__property CanFocus;` |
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
| `AllowDrag: Boolean` | `Boolean` | `__property bool AllowDrag;` |
| `AllowResize: Boolean` | `Boolean` | `__property bool AllowResize;` |

## Events

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `OnBreakpointChanged: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnBreakpointChanged;` |
| `OnTileAdded: TsgcFMXDashboardTileEvent` | [TsgcFMXDashboardTileEvent](../types/TsgcFMXDashboardTileEvent.md) | `__property TsgcFMXDashboardTileEvent OnTileAdded;` |
| `OnTileRemoving: TsgcFMXDashboardTileRemovingEvent` | [TsgcFMXDashboardTileRemovingEvent](../types/TsgcFMXDashboardTileRemovingEvent.md) | `__property TsgcFMXDashboardTileRemovingEvent OnTileRemoving;` |
| `OnFilterChanged: TsgcFMXDashboardFilterEvent` | [TsgcFMXDashboardFilterEvent](../types/TsgcFMXDashboardFilterEvent.md) | `__property TsgcFMXDashboardFilterEvent OnFilterChanged;` |
| `OnSelectionChanged: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnSelectionChanged;` |
| `OnLayoutChanged: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnLayoutChanged;` |

## Methods

Delphi

```pascal
procedure Arrange;
function AddTile(const aKind: string): TsgcFMXDashboardTile;
procedure RemoveTile(aTile: TsgcFMXDashboardTile);
procedure ClearFilters;
procedure Undo;
procedure Redo;
procedure NotifyDesignChange;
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
function GetAccRoot: TsgcUIAccElement;
```

C++Builder

```cpp
void __fastcall Arrange();
TsgcFMXDashboardTile * __fastcall AddTile(const UnicodeString aKind);
void __fastcall RemoveTile(TsgcFMXDashboardTile * aTile);
void __fastcall ClearFilters();
void __fastcall Undo();
void __fastcall Redo();
void __fastcall NotifyDesignChange();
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
TsgcUIAccElement * __fastcall GetAccRoot();
```

