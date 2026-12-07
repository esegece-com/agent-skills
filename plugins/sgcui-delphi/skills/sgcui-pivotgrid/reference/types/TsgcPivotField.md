# TsgcPivotField

kind: class
unit: sgcPivotGrid_Fields

## Properties

| Delphi | Type |
| --- | --- |
| `DisplayCaption: string (read-only)` | `string` |
| `FieldName: string` | `string` |
| `Caption: string` | `string` |
| `Area: TsgcPivotArea` | [TsgcPivotArea](./TsgcPivotArea.md) |
| `AreaIndex: Integer` | `Integer` |
| `DateGrouping: TsgcPivotDateGrouping` | [TsgcPivotDateGrouping](./TsgcPivotDateGrouping.md) |
| `DisplayFormat: string` | `string` |
| `Aggregation: TsgcPivotAggregation` | [TsgcPivotAggregation](./TsgcPivotAggregation.md) |
| `Percentile: Double` | `Double` |
| `SortBy: TsgcPivotSortBy` | [TsgcPivotSortBy](./TsgcPivotSortBy.md) |
| `SortOrder: TsgcPivotSortOrder` | [TsgcPivotSortOrder](./TsgcPivotSortOrder.md) |
| `SortMeasure: Integer` | `Integer` |
| `Subtotals: Boolean` | `Boolean` |
| `Expanded: Boolean` | `Boolean` |
| `FilterValues: TStrings` | `TStrings` |
| `FilterExclude: Boolean` | `Boolean` |
| `LabelFilter: TsgcPivotLabelFilter` | [TsgcPivotLabelFilter](./TsgcPivotLabelFilter.md) |
| `ValueFilter: TsgcPivotValueFilter` | [TsgcPivotValueFilter](./TsgcPivotValueFilter.md) |
| `GroupInterval: Double` | `Double` |
| `GroupStart: Double` | `Double` |
| `GroupEnd: Double` | `Double` |
| `GroupAutoStart: Boolean` | `Boolean` |
| `GroupAutoEnd: Boolean` | `Boolean` |
| `Groups: TsgcPivotFieldGroups` | [TsgcPivotFieldGroups](./TsgcPivotFieldGroups.md) |
| `TopN: Integer` | `Integer` |
| `TopNOthers: Boolean` | `Boolean` |
| `TopNMode: TsgcPivotTopNMode` | [TsgcPivotTopNMode](./TsgcPivotTopNMode.md) |
| `TopNBottom: Boolean` | `Boolean` |
| `ShowAs: TsgcPivotShowAs` | [TsgcPivotShowAs](./TsgcPivotShowAs.md) |
| `ShowAsAxis: TsgcPivotAxisKind` | [TsgcPivotAxisKind](./TsgcPivotAxisKind.md) |
| `ShowAsBaseItem: string` | `string` |
| `CalculatedItems: TsgcPivotCalculatedItems` | [TsgcPivotCalculatedItems](./TsgcPivotCalculatedItems.md) |

## Methods

```pascal
procedure Assign(Source: TPersistent);
procedure MoveTo(aArea: TsgcPivotArea; aAreaIndex: Integer);
```

