# TsgcPivotAILayout

kind: class
unit: sgcPivotGrid_AI

## Properties

| Delphi | Type |
| --- | --- |
| `Rows: TsgcPivotAIAxisItems (read-only)` | [TsgcPivotAIAxisItems](./TsgcPivotAIAxisItems.md) |
| `Columns: TsgcPivotAIAxisItems (read-only)` | [TsgcPivotAIAxisItems](./TsgcPivotAIAxisItems.md) |
| `Data: TsgcPivotAIDataItems (read-only)` | [TsgcPivotAIDataItems](./TsgcPivotAIDataItems.md) |
| `Filters: TsgcPivotAIFilterItems (read-only)` | [TsgcPivotAIFilterItems](./TsgcPivotAIFilterItems.md) |
| `Sorts: TsgcPivotAISortItems (read-only)` | [TsgcPivotAISortItems](./TsgcPivotAISortItems.md) |
| `TopN: TsgcPivotAITopItems (read-only)` | [TsgcPivotAITopItems](./TsgcPivotAITopItems.md) |
| `Explanation: string` | `string` |

## Methods

```pascal
procedure Assign(Source: TPersistent);
procedure Clear;
function IsEmpty: Boolean;
function ToJSON: string;
function ToText: string;
```

