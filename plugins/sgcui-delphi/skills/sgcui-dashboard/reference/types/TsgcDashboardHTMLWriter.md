# TsgcDashboardHTMLWriter

kind: class
unit: sgcDashboard_HTML

## Properties

| Delphi | Type |
| --- | --- |
| `Options: TsgcDashboardHTMLOptions` | [TsgcDashboardHTMLOptions](./TsgcDashboardHTMLOptions.md) |
| `Filters: TStrings` | `TStrings` |
| `Columns: Integer` | `Integer` |
| `RowHeight: Integer` | `Integer` |
| `Gap: Integer` | `Integer` |
| `Padding: Integer` | `Integer` |
| `BreakpointsEnabled: Boolean` | `Boolean` |
| `CompactWidth: Integer` | `Integer` |
| `MediumWidth: Integer` | `Integer` |
| `CompactColumns: Integer` | `Integer` |
| `MediumColumns: Integer` | `Integer` |
| `TileCount: Integer (read-only)` | `Integer` |
| `Tiles[Index: Integer]: TsgcDashboardHTMLTile (read-only)` | [TsgcDashboardHTMLTile](./TsgcDashboardHTMLTile.md) |

## Methods

```pascal
function AddTile: TsgcDashboardHTMLTile;
procedure Clear;
procedure SetGrid(aColumns, aRowHeight, aGap, aPadding: Integer);
procedure SetBreakpoints(aBreakpoints: TsgcDashboardBreakpoints);
function AsHTML: string;
procedure SaveToStream(aStream: TStream);
procedure SaveToFile(const aFileName: string);
```

