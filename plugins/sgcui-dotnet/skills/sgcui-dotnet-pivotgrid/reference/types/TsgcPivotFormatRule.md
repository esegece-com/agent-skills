# TsgcPivotFormatRule

namespace: esegece.sgcPivotGrid
assembly: esegece.sgcPivotGrid

## Overview

**Unit:** sgcPivotGrid_Format

**TsgcPivotFormatRule** is an item of the FormatRules (TsgcPivotFormatRules) of the grids and of the renderer: a value rule that colours the cells whose value matches a condition, a colour scale between two colours, a data bar or an icon set. The Conditional formatting topic explains the data bars and icon sets in detail.

### Evaluation

- The rules run in collection order. Every matching enabled rule applies its colours that are not 0, so a later match overrides an earlier one, and Bold accumulates.
- An empty cell matches no rule and is never coloured.
- The range of a colour scale is taken over the member cells, so totals outside it get the end colours.
- A data bar or icon set rule needs the same Operator, Measure, Scope and Enabled to match, and never sets BackColor. The last matching rule of each kind wins. ForeColor, Bold and StopOnMatch work as for the other rules.
- The range of a data bar and the percent and percentile limits of an icon set are taken over the member cells of the measure, like the colour scale.
- OnGetCellStyle runs after the rules and can change the result.

## Properties

| Property | Type | Description |
| --- | --- | --- |
| `uint BackColor { get; set; }` | `uint` | The $AARRGGBB colours of a matching cell. 0 (default) keeps the colour. A colour scale uses only ForeColor. |
| `TsgcPivotBarAxis BarAxis { get; set; }` | `TsgcPivotBarAxis` | Where negative bars start: pbaAutomatic (default, at the zero position), pbaMidpoint (middle of the cell) or pbaNone (no axis). |
| `uint BarBorderColor { get; set; }` | `uint` | The $AARRGGBB colours of a data bar. 0 (default) uses $FF638EC6 for BarColor, $FFFF0000 for BarNegativeColor and no border for BarBorderColor. |
| `uint BarColor { get; set; }` | `uint` | The $AARRGGBB colours of a data bar. 0 (default) uses $FF638EC6 for BarColor, $FFFF0000 for BarNegativeColor and no border for BarBorderColor. |
| `bool BarGradient { get; set; }` | `bool` | Fades the bar to a light tint at its tip. Default True, False draws a solid bar. |
| `TsgcPivotBarValueType BarMaxType { get; set; }` | `TsgcPivotBarValueType` | How the ends of a data bar are found: pbvAutomatic (default), pbvExtreme, pbvNumber, pbvPercent or pbvPercentile. |
| `double BarMaxValue { get; set; }` | `double` | The number, percent or percentile of pbvNumber, pbvPercent and pbvPercentile. Defaults 0 and 100. |
| `TsgcPivotBarValueType BarMinType { get; set; }` | `TsgcPivotBarValueType` | How the ends of a data bar are found: pbvAutomatic (default), pbvExtreme, pbvNumber, pbvPercent or pbvPercentile. |
| `double BarMinValue { get; set; }` | `double` | The number, percent or percentile of pbvNumber, pbvPercent and pbvPercentile. Defaults 0 and 100. |
| `uint BarNegativeColor { get; set; }` | `uint` | The $AARRGGBB colours of a data bar. 0 (default) uses $FF638EC6 for BarColor, $FFFF0000 for BarNegativeColor and no border for BarBorderColor. |
| `bool Bold { get; set; }` | `bool` | Draws a matching cell in bold. Default False. |
| `TsgcPivotFormatRules Collection { get; }` | [TsgcPivotFormatRules](TsgcPivotFormatRules.md) | |
| `string DisplayName { get; }` | `string` | |
| `bool Enabled { get; set; }` | `bool` | Default True. |
| `uint ForeColor { get; set; }` | `uint` | The $AARRGGBB colours of a matching cell. 0 (default) keeps the colour. A colour scale uses only ForeColor. |
| `bool IconReverse { get; set; }` | `bool` | Reverses the order of the icons. Default False. |
| `TsgcPivotIconSet IconSet { get; set; }` | `TsgcPivotIconSet` | The icons of an icon set rule, one of 11 sets. Default pisArrows3. |
| `string IconThresholds { get; set; }` | `string` | The limits between the icons, separated by semicolons, as many as the icons of the set minus one, for example '33;67'. Empty (default) uses the Excel limits. |
| `TsgcPivotIconValueType IconValueType { get; set; }` | `TsgcPivotIconValueType` | How IconThresholds are read: pivPercent (default), pivNumber or pivPercentile. |
| `int Index { get; }` | `int` | |
| `TsgcPivotFormatRuleKind Kind { get; set; }` | `TsgcPivotFormatRuleKind` | pvrValue (default), a value rule, pvrColorScale, pvrDataBar or pvrIconSet. |
| `uint MaxColor { get; set; }` | `uint` | The colours of a scale at the smallest and the largest value of the member cells of the measure. A transparent MinColor fades in MaxColor. |
| `int Measure { get; set; }` | `int` | The data field, by AreaIndex, the rule applies to. -1 (default) applies to every measure. |
| `uint MinColor { get; set; }` | `uint` | The colours of a scale at the smallest and the largest value of the member cells of the measure. A transparent MinColor fades in MaxColor. |
| `TsgcPivotFilterOperator Operator { get; set; }` | `TsgcPivotFilterOperator` | The condition, with the operators of the filters. pvcNone matches every value that is not empty. A colour scale also uses it to select its values. |
| `TsgcPivotFormatScopes Scope { get; set; }` | `TsgcPivotFormatScopes` | The cells the rule applies to: pveCells (default, member cells), pveTotals and pveGrandTotals. |
| `bool ShowValue { get; set; }` | `bool` | Default True. False shows only the bar or the icon, without the value text. |
| `bool StopOnMatch { get; set; }` | `bool` | A match ends the evaluation of the rules for that cell. Default False. |
| `double Value { get; set; }` | `double` | The condition, with the operators of the filters. pvcNone matches every value that is not empty. A colour scale also uses it to select its values. |
| `double Value2 { get; set; }` | `double` | The condition, with the operators of the filters. pvcNone matches every value that is not empty. A colour scale also uses it to select its values. |

## Methods

| Method | Returns | Description |
| --- | --- | --- |
| `void Assign(object Source)` | `void` | |
| `bool BarRange(double[] aSorted, out double aMin, out double aMax)` | `bool` | |
| `bool BarSpan(double aValue, double aMin, double aMax, out double aFrom, out double aTo, out double aAxis)` | `bool` | |
| `int IconCount()` | `int` | |
| `int IconIndex(double aValue, double[] aSorted)` | `int` | |
| `double IconThreshold(int aIndex, double[] aSorted)` | `double` | |
| `bool InScope(TsgcPivotItemKind aKind)` | `bool` | |
| `bool Matches(double aValue)` | `bool` | |
| `uint ScaleColor(double aValue, double aMin, double aMax)` | `uint` | |

