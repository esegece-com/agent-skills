# TsgcVCLDashboardFilterBar

kind: class
unit: sgcDashboard_VCL

## Properties

| Delphi | Type |
| --- | --- |
| `FocusedChip: Integer` | `Integer` |
| `Dashboard: TsgcVCLDashboard (read-only)` | [TsgcVCLDashboard](./TsgcVCLDashboard.md) |

## Methods

```pascal
procedure Rebuild;
function ChipAt(X, Y: Integer): Integer;
procedure RemoveChip(aIndex: Integer);
function ChipCount: Integer;
function ChipText(aIndex: Integer): string;
function ChipSource(aIndex: Integer): TsgcDashboardDataSource;
function ChipField(aIndex: Integer): string;
```

