# TsgcPivotField

kind: class
unit: sgcPivotGrid_Fields

## Overview

**Unit:** sgcPivotGrid_Fields

**TsgcPivotField** is an item of TsgcPivotEngine.Fields (TsgcPivotFields), one field of the layout. The same FieldName may appear in several fields.

### TsgcPivotFields

| Method | Returns | Description |
| --- | --- | --- |
| Add | TsgcPivotField | Adds a field. |
| AddCalculatedMeasure(aCaption, aFormula) | TsgcPivotField | Adds a calculated measure, a data field with that Caption and Formula, at the end of the Values area. Advanced edition. See Calculated measures. |
| AreaCount(aArea) | Integer | The number of fields in an area. |
| FieldAt(aArea, aAreaIndex) | TsgcPivotField | The field at a position of an area. |
| Items[aIndex] | TsgcPivotField | The fields in collection order. |

Inside BeginUpdate and EndUpdate, and while a form loads, AreaIndex values are kept as given. EndUpdate renumbers every area by AreaIndex, then by collection order.

## Properties

| Delphi | Type | Description |
| --- | --- | --- |
| `DisplayCaption: string (read-only)` | `string` | Public, read only. Caption when it is set, shown as is. Otherwise a data field shows the aggregation text with the column caption, for example Sum of Valor Total, and follows a change of the aggregation. A field in Rows, Columns or Filters shows the column caption, with the date grouping in parentheses when DateGrouping is not pvdNone, for example Data da Solda (Month). The grouping names are localized. The column caption is TsgcPivotEngine.SourceColumnCaption, the column name when no caption is set. |
| `FieldName: string` | `string` | The source column or the calculated field. |
| `Caption: string` | `string` | The caption of the level or the measure. Empty uses DisplayCaption. |
| `Area: TsgcPivotArea` | [TsgcPivotArea](./TsgcPivotArea.md) | pvaRow (default), pvaColumn, pvaData or pvaFilter. See Areas. |
| `AreaIndex: Integer` | `Integer` | The position in the area. For a data field it is the measure index. |
| `DateGrouping: TsgcPivotDateGrouping` | [TsgcPivotDateGrouping](./TsgcPivotDateGrouping.md) | pvdNone (default), pvdYear, pvdQuarter, pvdMonth, pvdWeek or pvdDay. When it is not pvdNone, DisplayCaption adds the grouping in parentheses. See Date grouping. |
| `DisplayFormat: string` | `string` | A FormatDateTime or FormatFloat picture for the member labels, or for the values of a data field. |
| `Aggregation: TsgcPivotAggregation` | [TsgcPivotAggregation](./TsgcPivotAggregation.md) | The function of a data field, pvfSum by default. The values are pvfSum, pvfCount, pvfAverage, pvfMin, pvfMax, pvfCountDistinct, pvfStdDev, pvfVar, pvfProduct, pvfCountNumbers, pvfStdDevP, pvfVarP, pvfMedian, pvfPercentile, pvfMode and pvfCustom. See Aggregations. |
| `Percentile: Double` | `Double` | The percentile of pvfPercentile, from 0 to 1 (clamped), 0.5 by default. No other aggregation reads it. |
| `SortBy: TsgcPivotSortBy` | [TsgcPivotSortBy](./TsgcPivotSortBy.md) | pvsLabel (default) sorts the members by label, numbers and dates by value, pvsValue by their total. |
| `SortOrder: TsgcPivotSortOrder` | [TsgcPivotSortOrder](./TsgcPivotSortOrder.md) | pvoAscending (default) or pvoDescending. |
| `SortMeasure: Integer` | `Integer` | The data field, by AreaIndex, of a value sort and of Top N. Default 0. |
| `Subtotals: Boolean` | `Boolean` | Shows the subtotals of the members. Default True. |
| `Expanded: Boolean` | `Boolean` | The initial expanded state of the members of this level. Default True. |
| `FilterValues: TStrings` | `TStrings` | The member filter. See Filters. |
| `FilterExclude: Boolean` | `Boolean` | FilterValues lists the members to leave out. Default False. |
| `LabelFilter: TsgcPivotLabelFilter` | [TsgcPivotLabelFilter](./TsgcPivotLabelFilter.md) | Operator, Value and Value2 on the member labels. |
| `ValueFilter: TsgcPivotValueFilter` | [TsgcPivotValueFilter](./TsgcPivotValueFilter.md) | Operator, Value, Value2 and Measure on the member totals. |
| `GroupInterval: Double` | `Double` | 0 (default) or the size of a numeric range. Above 0 groups an integer or float field into ranges. See Numeric ranges and manual groups. |
| `GroupStart: Double` | `Double` | The first value of the ranges, used when GroupAutoStart is False. Default 0. |
| `GroupEnd: Double` | `Double` | The last value covered by the ranges, used when GroupAutoEnd is False. Default 0. |
| `GroupAutoStart: Boolean` | `Boolean` | True (default) starts the ranges at the smallest value of the column. |
| `GroupAutoEnd: Boolean` | `Boolean` | True (default) ends the ranges at the largest value of the column. |
| `Groups: TsgcPivotFieldGroups` | [TsgcPivotFieldGroups](./TsgcPivotFieldGroups.md) | The manual groups, each with a Caption and its Members. Add(aCaption, aMembers) adds one and IndexOfMember(aMember) finds the group of a member. |
| `TopN: Integer` | `Integer` | Top N with an optional Others member. TopN is the N of every mode. Advanced edition. See Top N. |
| `TopNOthers: Boolean` | `Boolean` | Top N with an optional Others member. TopN is the N of every mode. Advanced edition. See Top N. |
| `TopNMode: TsgcPivotTopNMode` | [TsgcPivotTopNMode](./TsgcPivotTopNMode.md) | What TopN means: pvnItems (default, a number of members), pvnPercent (the members that make that percent of the total) or pvnSum (members until their total reaches the value). Advanced edition. See Top N. |
| `TopNBottom: Boolean` | `Boolean` | True keeps the smallest members instead of the largest (Bottom N). Default False. Advanced edition. |
| `ShowAs: TsgcPivotShowAs` | [TsgcPivotShowAs](./TsgcPivotShowAs.md) | Show values as: pvwValue, pvwPercentOfRow, pvwPercentOfColumn, pvwPercentOfGrandTotal, pvwRunningTotal, pvwDifferenceFrom, pvwRank, pvwPercentOfParentRow, pvwPercentOfParentColumn, pvwPercentOfParent, pvwPercentOf, pvwPercentDifferenceFrom, pvwPercentRunningTotal, pvwRankAscending and pvwIndex. Advanced edition. See Show values as. |
| `ShowAsAxis: TsgcPivotAxisKind` | [TsgcPivotAxisKind](./TsgcPivotAxisKind.md) | Show values as: pvwValue, pvwPercentOfRow, pvwPercentOfColumn, pvwPercentOfGrandTotal, pvwRunningTotal, pvwDifferenceFrom, pvwRank, pvwPercentOfParentRow, pvwPercentOfParentColumn, pvwPercentOfParent, pvwPercentOf, pvwPercentDifferenceFrom, pvwPercentRunningTotal, pvwRankAscending and pvwIndex. Advanced edition. See Show values as. |
| `ShowAsBaseItem: string` | `string` | Show values as: pvwValue, pvwPercentOfRow, pvwPercentOfColumn, pvwPercentOfGrandTotal, pvwRunningTotal, pvwDifferenceFrom, pvwRank, pvwPercentOfParentRow, pvwPercentOfParentColumn, pvwPercentOfParent, pvwPercentOf, pvwPercentDifferenceFrom, pvwPercentRunningTotal, pvwRankAscending and pvwIndex. Advanced edition. See Show values as. |
| `CalculatedItems: TsgcPivotCalculatedItems` | [TsgcPivotCalculatedItems](./TsgcPivotCalculatedItems.md) | Members computed by a Formula from the sibling members of this level, shown after them, when the field is in the Rows or the Columns area. Totals do not include them. Add one with `CalculatedItems.Add('East+West', '[East] + [West]')`. Advanced edition. See Calculated items. |

## Methods

```pascal
procedure Assign(Source: TPersistent);
procedure MoveTo(aArea: TsgcPivotArea; aAreaIndex: Integer);
```

| Methods | Description |
| --- | --- |
| `Assign` | Copies every property, Area and AreaIndex included. |
| `MoveTo` | Moves the field with one change notification. MaxInt is the end of the area. |

## Method details

### Assign

Copies every property, Area and AreaIndex included.

```pascal
procedure Assign(Source: TPersistent);
```

```cpp
void __fastcall Assign(TPersistent * Source);
```

### MoveTo

Moves the field with one change notification. MaxInt is the end of the area.

```pascal
procedure MoveTo(aArea: TsgcPivotArea; aAreaIndex: Integer);
```

```cpp
void __fastcall MoveTo(TsgcPivotArea aArea, int aAreaIndex);
```

