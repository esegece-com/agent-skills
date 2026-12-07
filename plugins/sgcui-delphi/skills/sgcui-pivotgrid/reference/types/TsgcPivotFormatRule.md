# TsgcPivotFormatRule

kind: class
unit: sgcPivotGrid_Format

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

### Example

```pascal
uses
  sgcPivotGrid_Types, sgcPivotGrid_Format, sgcPivotGrid_VCL;

procedure AddRules(aGrid: TsgcVCLPivotGrid);
var
  oRule: TsgcPivotFormatRule;
begin
  // a colour scale over the member cells of the first measure
  oRule := aGrid.FormatRules.Add;
  oRule.Kind := pvrColorScale;
  oRule.Measure := 0;
  oRule.MinColor := $FFFFFFFF;
  oRule.MaxColor := $FF2E7D32;

  // negative values in red and bold, on the cells and the totals
  oRule := aGrid.FormatRules.Add;
  oRule.Kind := pvrValue;
  oRule.Operator := pvcLess;
  oRule.Value := 0;
  oRule.ForeColor := $FFC62828;
  oRule.Bold := True;
  oRule.Scope := [pveCells, pveTotals];
end;
```

## Properties

| Delphi | Type | Description |
| --- | --- | --- |
| `Kind: TsgcPivotFormatRuleKind` | [TsgcPivotFormatRuleKind](./TsgcPivotFormatRuleKind.md) | pvrValue (default), a value rule, pvrColorScale, pvrDataBar or pvrIconSet. |
| `Measure: Integer` | `Integer` | The data field, by AreaIndex, the rule applies to. -1 (default) applies to every measure. |
| `Value: Double` | `Double` | The condition, with the operators of the filters. pvcNone matches every value that is not empty. A colour scale also uses it to select its values. |
| `Value2: Double` | `Double` | The condition, with the operators of the filters. pvcNone matches every value that is not empty. A colour scale also uses it to select its values. |
| `BackColor: TsgcUIColor` | `TsgcUIColor` | The $AARRGGBB colours of a matching cell. 0 (default) keeps the colour. A colour scale uses only ForeColor. |
| `ForeColor: TsgcUIColor` | `TsgcUIColor` | The $AARRGGBB colours of a matching cell. 0 (default) keeps the colour. A colour scale uses only ForeColor. |
| `Bold: Boolean` | `Boolean` | Draws a matching cell in bold. Default False. |
| `MinColor: TsgcUIColor` | `TsgcUIColor` | The colours of a scale at the smallest and the largest value of the member cells of the measure. A transparent MinColor fades in MaxColor. |
| `MaxColor: TsgcUIColor` | `TsgcUIColor` | The colours of a scale at the smallest and the largest value of the member cells of the measure. A transparent MinColor fades in MaxColor. |
| `Scope: TsgcPivotFormatScopes` | `TsgcPivotFormatScopes` | The cells the rule applies to: pveCells (default, member cells), pveTotals and pveGrandTotals. |
| `Enabled: Boolean` | `Boolean` | Default True. |
| `StopOnMatch: Boolean` | `Boolean` | A match ends the evaluation of the rules for that cell. Default False. |
| `BarMinType: TsgcPivotBarValueType` | [TsgcPivotBarValueType](./TsgcPivotBarValueType.md) | How the ends of a data bar are found: pbvAutomatic (default), pbvExtreme, pbvNumber, pbvPercent or pbvPercentile. |
| `BarMinValue: Double` | `Double` | The number, percent or percentile of pbvNumber, pbvPercent and pbvPercentile. Defaults 0 and 100. |
| `BarMaxType: TsgcPivotBarValueType` | [TsgcPivotBarValueType](./TsgcPivotBarValueType.md) | How the ends of a data bar are found: pbvAutomatic (default), pbvExtreme, pbvNumber, pbvPercent or pbvPercentile. |
| `BarMaxValue: Double` | `Double` | The number, percent or percentile of pbvNumber, pbvPercent and pbvPercentile. Defaults 0 and 100. |
| `BarColor: TsgcUIColor` | `TsgcUIColor` | The $AARRGGBB colours of a data bar. 0 (default) uses $FF638EC6 for BarColor, $FFFF0000 for BarNegativeColor and no border for BarBorderColor. |
| `BarNegativeColor: TsgcUIColor` | `TsgcUIColor` | The $AARRGGBB colours of a data bar. 0 (default) uses $FF638EC6 for BarColor, $FFFF0000 for BarNegativeColor and no border for BarBorderColor. |
| `BarBorderColor: TsgcUIColor` | `TsgcUIColor` | The $AARRGGBB colours of a data bar. 0 (default) uses $FF638EC6 for BarColor, $FFFF0000 for BarNegativeColor and no border for BarBorderColor. |
| `BarGradient: Boolean` | `Boolean` | Fades the bar to a light tint at its tip. Default True, False draws a solid bar. |
| `BarAxis: TsgcPivotBarAxis` | [TsgcPivotBarAxis](./TsgcPivotBarAxis.md) | Where negative bars start: pbaAutomatic (default, at the zero position), pbaMidpoint (middle of the cell) or pbaNone (no axis). |
| `IconSet: TsgcPivotIconSet` | [TsgcPivotIconSet](./TsgcPivotIconSet.md) | The icons of an icon set rule, one of 11 sets. Default pisArrows3. |
| `IconValueType: TsgcPivotIconValueType` | [TsgcPivotIconValueType](./TsgcPivotIconValueType.md) | How IconThresholds are read: pivPercent (default), pivNumber or pivPercentile. |
| `IconThresholds: string` | `string` | The limits between the icons, separated by semicolons, as many as the icons of the set minus one, for example '33;67'. Empty (default) uses the Excel limits. |
| `IconReverse: Boolean` | `Boolean` | Reverses the order of the icons. Default False. |
| `ShowValue: Boolean` | `Boolean` | Default True. False shows only the bar or the icon, without the value text. |

## Methods

```pascal
procedure Assign(Source: TPersistent);
function Matches(aValue: Double): Boolean;
function InScope(aKind: TsgcPivotItemKind): Boolean;
function ScaleColor(aValue, aMin, aMax: Double): TsgcUIColor;
function BarRange(const aSorted: array of Double; out aMin, aMax: Double): Boolean;
function BarSpan(aValue, aMin, aMax: Double; out aFrom, aTo, aAxis: Double): Boolean;
function IconCount: Integer;
function IconThreshold(aIndex: Integer; const aSorted: array of Double): Double;
function IconIndex(aValue: Double; const aSorted: array of Double): Integer;
```

