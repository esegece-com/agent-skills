# TsgcVCLDashboard

kind: class
unit: sgcDashboard_VCL

## Properties

| Delphi | Type |
| --- | --- |
| `SelectedTile: TsgcVCLDashboardTile` | [TsgcVCLDashboardTile](./TsgcVCLDashboardTile.md) |
| `FilterBar: TsgcVCLDashboardFilterBar (read-only)` | [TsgcVCLDashboardFilterBar](./TsgcVCLDashboardFilterBar.md) |
| `ActiveBreakpoint: TsgcDashboardBreakpoint (read-only)` | [TsgcDashboardBreakpoint](./TsgcDashboardBreakpoint.md) |
| `Layout: TsgcDashboardLayout (read-only)` | [TsgcDashboardLayout](./TsgcDashboardLayout.md) |
| `HTMLOptions: TsgcDashboardHTMLOptions` | [TsgcDashboardHTMLOptions](./TsgcDashboardHTMLOptions.md) |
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
| `BiDiMode: TBiDiMode` | `TBiDiMode` |
| `ParentBiDiMode: Boolean` | `Boolean` |
| `AllowDrag: Boolean` | `Boolean` |
| `AllowResize: Boolean` | `Boolean` |
| `Align` |  |
| `Anchors: TAnchors` | `TAnchors` |
| `Constraints: TSizeConstraints` | `TSizeConstraints` |
| `Enabled: Boolean` | `Boolean` |
| `ParentShowHint: Boolean` | `Boolean` |
| `PopupMenu` |  |
| `ShowHint: Boolean` | `Boolean` |
| `TabOrder: TTabOrder` | `TTabOrder` |
| `TabStop: Boolean` | `Boolean` |
| `AccessibleName: string` | `string` |
| `AccessibleDescription: string` | `string` |
| `Visible: Boolean` | `Boolean` |

## Events

| Delphi | Type |
| --- | --- |
| `OnBreakpointChanged: TNotifyEvent` | `TNotifyEvent` |
| `OnTileAdded: TsgcVCLDashboardTileEvent` | [TsgcVCLDashboardTileEvent](./TsgcVCLDashboardTileEvent.md) |
| `OnFilterChanged: TsgcVCLDashboardFilterEvent` | [TsgcVCLDashboardFilterEvent](./TsgcVCLDashboardFilterEvent.md) |
| `OnSelectionChanged: TNotifyEvent` | `TNotifyEvent` |
| `OnTileRemoving: TsgcVCLDashboardTileRemovingEvent` | [TsgcVCLDashboardTileRemovingEvent](./TsgcVCLDashboardTileRemovingEvent.md) |
| `OnLayoutChanged: TNotifyEvent` | `TNotifyEvent` |
| `OnClick: TNotifyEvent` | `TNotifyEvent` |
| `OnDblClick: TNotifyEvent` | `TNotifyEvent` |
| `OnMouseDown: TMouseEvent` | `TMouseEvent` |
| `OnMouseMove: TMouseMoveEvent` | `TMouseMoveEvent` |
| `OnMouseUp: TMouseEvent` | `TMouseEvent` |
| `OnResize: TNotifyEvent` | `TNotifyEvent` |

## Methods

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
procedure ExportToPDF(aStream: TStream);
function AsHTML(aOptions: TsgcDashboardHTMLOptions = nil): string;
procedure SaveToHTML(const aFileName: string; aOptions: TsgcDashboardHTMLOptions = nil);
procedure SaveToHTMLStream(aStream: TStream; aOptions: TsgcDashboardHTMLOptions = nil);
procedure FillHTMLWriter(aWriter: TsgcDashboardHTMLWriter);
```

