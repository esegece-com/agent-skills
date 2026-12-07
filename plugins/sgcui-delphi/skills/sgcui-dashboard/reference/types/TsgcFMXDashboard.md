# TsgcFMXDashboard

kind: class
unit: sgcDashboard_FMX

## Properties

| Delphi | Type |
| --- | --- |
| `FilterBar: TsgcFMXDashboardFilterBar (read-only)` | [TsgcFMXDashboardFilterBar](./TsgcFMXDashboardFilterBar.md) |
| `CanUndo: Boolean (read-only)` | `Boolean` |
| `CanRedo: Boolean (read-only)` | `Boolean` |
| `SelectedTile: TsgcFMXDashboardTile` | [TsgcFMXDashboardTile](./TsgcFMXDashboardTile.md) |
| `ActiveBreakpoint: TsgcDashboardBreakpoint (read-only)` | [TsgcDashboardBreakpoint](./TsgcDashboardBreakpoint.md) |
| `Layout: TsgcDashboardLayout (read-only)` | [TsgcDashboardLayout](./TsgcDashboardLayout.md) |
| `HTMLOptions: TsgcDashboardHTMLOptions` | [TsgcDashboardHTMLOptions](./TsgcDashboardHTMLOptions.md) |
| `AccessibleName: string` | `string` |
| `AccessibleDescription: string` | `string` |
| `CanFocus` |  |
| `PrintSettings: TsgcUIPageSettings` | [TsgcUIPageSettings](./TsgcUIPageSettings.md) |
| `Theme: TsgcUITheme` | [TsgcUITheme](./TsgcUITheme.md) |
| `Columns: Integer` | `Integer` |
| `RowHeight: Integer` | `Integer` |
| `Gap: Integer` | `Integer` |
| `Padding: Integer` | `Integer` |
| `AutoFlow: Boolean` | `Boolean` |
| `Breakpoints: TsgcDashboardBreakpoints` | [TsgcDashboardBreakpoints](./TsgcDashboardBreakpoints.md) |
| `ShowFilterBar: Boolean` | `Boolean` |
| `EditMode: Boolean` | `Boolean` |
| `AllowDrag: Boolean` | `Boolean` |
| `AllowResize: Boolean` | `Boolean` |

## Events

| Delphi | Type |
| --- | --- |
| `OnBreakpointChanged: TNotifyEvent` | `TNotifyEvent` |
| `OnTileAdded: TsgcFMXDashboardTileEvent` | [TsgcFMXDashboardTileEvent](./TsgcFMXDashboardTileEvent.md) |
| `OnTileRemoving: TsgcFMXDashboardTileRemovingEvent` | [TsgcFMXDashboardTileRemovingEvent](./TsgcFMXDashboardTileRemovingEvent.md) |
| `OnFilterChanged: TsgcFMXDashboardFilterEvent` | [TsgcFMXDashboardFilterEvent](./TsgcFMXDashboardFilterEvent.md) |
| `OnSelectionChanged: TNotifyEvent` | `TNotifyEvent` |
| `OnLayoutChanged: TNotifyEvent` | `TNotifyEvent` |

## Methods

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
procedure ExportToPDF(aStream: TStream);
function AsHTML(aOptions: TsgcDashboardHTMLOptions = nil): string;
procedure SaveToHTML(const aFileName: string; aOptions: TsgcDashboardHTMLOptions = nil);
procedure SaveToHTMLStream(aStream: TStream; aOptions: TsgcDashboardHTMLOptions = nil);
procedure FillHTMLWriter(aWriter: TsgcDashboardHTMLWriter);
function GetAccRoot: TsgcUIAccElement;
```

