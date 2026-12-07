# TsgcPivotField

namespace: esegece.sgcPivotGrid
assembly: esegece.sgcPivotGrid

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

| Property | Type | Description |
| --- | --- | --- |
| `TsgcPivotAggregation Aggregation { get; set; }` | [TsgcPivotAggregation](TsgcPivotAggregation.md) | The function of a data field, pvfSum by default. The values are pvfSum, pvfCount, pvfAverage, pvfMin, pvfMax, pvfCountDistinct, pvfStdDev, pvfVar, pvfProduct, pvfCountNumbers, pvfStdDevP, pvfVarP, pvfMedian, pvfPercentile, pvfMode and pvfCustom. See Aggregations. |
| `TsgcPivotArea Area { get; set; }` | [TsgcPivotArea](TsgcPivotArea.md) | pvaRow (default), pvaColumn, pvaData or pvaFilter. See Areas. |
| `int AreaIndex { get; set; }` | `int` | The position in the area. For a data field it is the measure index. |
| `TsgcPivotCalculatedItems CalculatedItems { get; set; }` | `TsgcPivotCalculatedItems` | Members computed by a Formula from the sibling members of this level, shown after them, when the field is in the Rows or the Columns area. Totals do not include them. Add one with `CalculatedItems.Add('East+West', '[East] + [West]')`. Advanced edition. See Calculated items. |
| `string Caption { get; set; }` | `string` | The caption of the level or the measure. Empty uses DisplayCaption. |
| `TsgcPivotFields Collection { get; }` | [TsgcPivotFields](TsgcPivotFields.md) | |
| `TsgcPivotDateGrouping DateGrouping { get; set; }` | [TsgcPivotDateGrouping](TsgcPivotDateGrouping.md) | pvdNone (default), pvdYear, pvdQuarter, pvdMonth, pvdWeek or pvdDay. When it is not pvdNone, DisplayCaption adds the grouping in parentheses. See Date grouping. |
| `string DisplayCaption { get; }` | `string` | Public, read only. Caption when it is set, shown as is. Otherwise a data field shows the aggregation text with the column caption, for example Sum of Valor Total, and follows a change of the aggregation. A field in Rows, Columns or Filters shows the column caption, with the date grouping in parentheses when DateGrouping is not pvdNone, for example Data da Solda (Month). The grouping names are localized. The column caption is TsgcPivotEngine.SourceColumnCaption, the column name when no caption is set. |
| `string DisplayFormat { get; set; }` | `string` | A FormatDateTime or FormatFloat picture for the member labels, or for the values of a data field. |
| `string DisplayName { get; }` | `string` | |
| `bool Expanded { get; set; }` | `bool` | The initial expanded state of the members of this level. Default True. |
| `string FieldName { get; set; }` | `string` | The source column or the calculated field. |
| `bool FilterExclude { get; set; }` | `bool` | FilterValues lists the members to leave out. Default False. |
| `TsgcPivotFilterValues FilterValues { get; set; }` | `TsgcPivotFilterValues` | The member filter. See Filters. |
| `bool GroupAutoEnd { get; set; }` | `bool` | True (default) ends the ranges at the largest value of the column. |
| `bool GroupAutoStart { get; set; }` | `bool` | True (default) starts the ranges at the smallest value of the column. |
| `double GroupEnd { get; set; }` | `double` | The last value covered by the ranges, used when GroupAutoEnd is False. Default 0. |
| `double GroupInterval { get; set; }` | `double` | 0 (default) or the size of a numeric range. Above 0 groups an integer or float field into ranges. See Numeric ranges and manual groups. |
| `double GroupStart { get; set; }` | `double` | The first value of the ranges, used when GroupAutoStart is False. Default 0. |
| `TsgcPivotFieldGroups Groups { get; set; }` | `TsgcPivotFieldGroups` | The manual groups, each with a Caption and its Members. Add(aCaption, aMembers) adds one and IndexOfMember(aMember) finds the group of a member. |
| `int Index { get; }` | `int` | |
| `TsgcPivotLabelFilter LabelFilter { get; set; }` | `TsgcPivotLabelFilter` | Operator, Value and Value2 on the member labels. |
| `double Percentile { get; set; }` | `double` | The percentile of pvfPercentile, from 0 to 1 (clamped), 0.5 by default. No other aggregation reads it. |
| `TsgcPivotShowAs ShowAs { get; set; }` | `TsgcPivotShowAs` | Show values as: pvwValue, pvwPercentOfRow, pvwPercentOfColumn, pvwPercentOfGrandTotal, pvwRunningTotal, pvwDifferenceFrom, pvwRank, pvwPercentOfParentRow, pvwPercentOfParentColumn, pvwPercentOfParent, pvwPercentOf, pvwPercentDifferenceFrom, pvwPercentRunningTotal, pvwRankAscending and pvwIndex. Advanced edition. See Show values as. |
| `TsgcPivotAxisKind ShowAsAxis { get; set; }` | [TsgcPivotAxisKind](TsgcPivotAxisKind.md) | Show values as: pvwValue, pvwPercentOfRow, pvwPercentOfColumn, pvwPercentOfGrandTotal, pvwRunningTotal, pvwDifferenceFrom, pvwRank, pvwPercentOfParentRow, pvwPercentOfParentColumn, pvwPercentOfParent, pvwPercentOf, pvwPercentDifferenceFrom, pvwPercentRunningTotal, pvwRankAscending and pvwIndex. Advanced edition. See Show values as. |
| `string ShowAsBaseItem { get; set; }` | `string` | Show values as: pvwValue, pvwPercentOfRow, pvwPercentOfColumn, pvwPercentOfGrandTotal, pvwRunningTotal, pvwDifferenceFrom, pvwRank, pvwPercentOfParentRow, pvwPercentOfParentColumn, pvwPercentOfParent, pvwPercentOf, pvwPercentDifferenceFrom, pvwPercentRunningTotal, pvwRankAscending and pvwIndex. Advanced edition. See Show values as. |
| `TsgcPivotSortBy SortBy { get; set; }` | `TsgcPivotSortBy` | pvsLabel (default) sorts the members by label, numbers and dates by value, pvsValue by their total. |
| `int SortMeasure { get; set; }` | `int` | The data field, by AreaIndex, of a value sort and of Top N. Default 0. |
| `TsgcPivotSortOrder SortOrder { get; set; }` | `TsgcPivotSortOrder` | pvoAscending (default) or pvoDescending. |
| `bool Subtotals { get; set; }` | `bool` | Shows the subtotals of the members. Default True. |
| `int TopN { get; set; }` | `int` | Top N with an optional Others member. TopN is the N of every mode. Advanced edition. See Top N. |
| `bool TopNBottom { get; set; }` | `bool` | True keeps the smallest members instead of the largest (Bottom N). Default False. Advanced edition. |
| `TsgcPivotTopNMode TopNMode { get; set; }` | `TsgcPivotTopNMode` | What TopN means: pvnItems (default, a number of members), pvnPercent (the members that make that percent of the total) or pvnSum (members until their total reaches the value). Advanced edition. See Top N. |
| `bool TopNOthers { get; set; }` | `bool` | Top N with an optional Others member. TopN is the N of every mode. Advanced edition. See Top N. |
| `TsgcPivotValueFilter ValueFilter { get; set; }` | `TsgcPivotValueFilter` | Operator, Value, Value2 and Measure on the member totals. |

## Methods

| Method | Returns | Description |
| --- | --- | --- |
| `void Assign(object Source)` | `void` | Copies every property, Area and AreaIndex included. |
| `void MoveTo(TsgcPivotArea aArea, int aAreaIndex)` | `void` | Moves the field with one change notification. MaxInt is the end of the area. |

