# TsgcGridFormatRule

kind: class
unit: sgcGrid_Format

## Overview

A conditional format rule, an item of TsgcGridFormatRules, in the unit sgcGrid_Format.

### Example

```pascal
uses
  Windows, SysUtils, Classes, Variants, Forms, Controls, DB,
  sgcUICore_Canvas, sgcUICore_Theme, sgcUICore_Table, sgcGrid_Columns,
  sgcGrid_Data, sgcGrid_Format, sgcGrid_Render, sgcGrid_IO,
  sgcGrid_Source_DataSet, sgcGrid_VCL;

procedure SetupRules(Grid: TsgcVCLGrid; Handlers: TGridHandlers);
var
  oRule: TsgcGridFormatRule;
begin
  // red text for a negative change
  Grid.FormatRules.Add('Change', gfoLess, '0', 0,
    sgcUIARGB($FF, $D0, $30, $30));
  // the whole row tinted when a symbol is halted
  oRule := Grid.FormatRules.Add('Halted', gfoEqual, 'true',
    sgcUIARGB($40, $F0, $A0, $20));
  oRule.ApplyToRow := True;
  // bold prices between 100 and 200, and no later rule for that cell
  oRule := Grid.FormatRules.Add;
  oRule.FieldName := 'Price';
  oRule.Operator := gfoBetween;
  oRule.Value := '100';
  oRule.Value2 := '200';
  oRule.Bold := True;
  oRule.StopOnMatch := True;
  // the last word, per painted cell
  Grid.OnGetCellStyle := Handlers.GetCellStyle;
end;
```

## Properties

| Delphi | Type | Description |
| --- | --- | --- |
| `RangeMin: Double (read-only)` | `Double` | Public, read only. The range used for the last paint, and whether it could be found. |
| `RangeMid: Double (read-only)` | `Double` | Public, read only. The range used for the last paint, and whether it could be found. |
| `RangeMax: Double (read-only)` | `Double` | Public, read only. The range used for the last paint, and whether it could be found. |
| `RangeValid: Boolean (read-only)` | `Boolean` | Public, read only. The range used for the last paint, and whether it could be found. |
| `Kind: TsgcGridFormatRuleKind` | [TsgcGridFormatRuleKind](./TsgcGridFormatRuleKind.md) | gfkValue (default) compares the value with Operator, Value and Value2. gfkDataBar draws a bar and gfkColorScale a background colour that follow the value of every numeric cell of the column, see Data Bars and Colour Scales. |
| `FieldName: string` | `string` | The column whose value is tested. |
| `Value: string` | `string` | The value to compare with, and the upper bound of gfoBetween (inclusive). |
| `Value2: string` | `string` | The value to compare with, and the upper bound of gfoBetween (inclusive). |
| `BackColor: TsgcUIColor` | `TsgcUIColor` | The colours of a matching cell; 0 leaves them unchanged. |
| `ForeColor: TsgcUIColor` | `TsgcUIColor` | The colours of a matching cell; 0 leaves them unchanged. |
| `Bold: Boolean` | `Boolean` | Bold text for a matching cell. |
| `Italic: Boolean` | `Boolean` | Italic, underlined and struck out text for a matching cell. False by default. |
| `Underline: Boolean` | `Boolean` | Italic, underlined and struck out text for a matching cell. False by default. |
| `StrikeOut: Boolean` | `Boolean` | Italic, underlined and struck out text for a matching cell. False by default. |
| `ApplyToRow: Boolean` | `Boolean` | Style every cell of the row when the value of FieldName matches. |
| `Enabled: Boolean` | `Boolean` | True by default. |
| `StopOnMatch: Boolean` | `Boolean` | A match ends the evaluation for that cell. |
| `Icon: TsgcGridFormatIcon` | [TsgcGridFormatIcon](./TsgcGridFormatIcon.md) | A built in icon drawn at the start of a matching cell: gfiArrowUp, gfiArrowRight, gfiArrowDown, gfiCircleGreen, gfiCircleAmber, gfiCircleRed, gfiFlagGreen, gfiFlagAmber, gfiFlagRed, gfiCheck, gfiExclamation or gfiCross. gfiNone by default. A rule with ApplyToRow shows its icon only in its own column. |
| `IconColor: TsgcUIColor` | `TsgcUIColor` | The colour of the icon; 0 (default) uses its built in green, amber or red. High contrast themes draw it in the text colour. |
| `ImageIndex: Integer` | `Integer` | A CellImages image drawn instead of the built in icon, -1 by default. |
| `IconOnly: Boolean` | `Boolean` | Hides the cell text and shows only the icon or image. False by default. |
| `MinType: TsgcGridScaleValueType` | [TsgcGridScaleValueType](./TsgcGridScaleValueType.md) | How the ends and the middle point of the range are found: gsvAutomatic (default) from the data, gsvNumber from MinValue, MidValue or MaxValue, gsvPercentile from that percentile of the data. |
| `MinValue: Double` | `Double` | The number or the percentile (0 to 100) of each end. 0 by default. |
| `MidType: TsgcGridScaleValueType` | [TsgcGridScaleValueType](./TsgcGridScaleValueType.md) | How the ends and the middle point of the range are found: gsvAutomatic (default) from the data, gsvNumber from MinValue, MidValue or MaxValue, gsvPercentile from that percentile of the data. |
| `MidValue: Double` | `Double` | The number or the percentile (0 to 100) of each end. 0 by default. |
| `MaxType: TsgcGridScaleValueType` | [TsgcGridScaleValueType](./TsgcGridScaleValueType.md) | How the ends and the middle point of the range are found: gsvAutomatic (default) from the data, gsvNumber from MinValue, MidValue or MaxValue, gsvPercentile from that percentile of the data. |
| `MaxValue: Double` | `Double` | The number or the percentile (0 to 100) of each end. 0 by default. |
| `MinColor: TsgcUIColor` | `TsgcUIColor` | The colours of a colour scale. MidColor 0 (default) makes a two colour scale. |
| `MidColor: TsgcUIColor` | `TsgcUIColor` | The colours of a colour scale. MidColor 0 (default) makes a two colour scale. |
| `MaxColor: TsgcUIColor` | `TsgcUIColor` | The colours of a colour scale. MidColor 0 (default) makes a two colour scale. |
| `BarColor: TsgcUIColor` | `TsgcUIColor` | The colours of the bar for a value of 0 or more and for a negative value. 0 (default) uses the blue and the red of Excel. |
| `BarNegativeColor: TsgcUIColor` | `TsgcUIColor` | The colours of the bar for a value of 0 or more and for a negative value. 0 (default) uses the blue and the red of Excel. |
| `BarGradient: Boolean` | `Boolean` | Fades the bar to a light tint at its tip. False (solid) by default. |
| `BarAxis: TsgcGridBarAxis` | [TsgcGridBarAxis](./TsgcGridBarAxis.md) | Where the bars start when the range has negative values: gbaAutomatic (default) at 0, gbaMidpoint in the middle of the cell, gbaNone from the start of the cell. |
| `ShowValue: Boolean` | `Boolean` | False hides the cell text of a data bar. True by default. |

## Methods

```pascal
procedure Assign(Source: TPersistent);
function Matches(const aValue: Variant; aDataType: TsgcGridDataType): Boolean;
function ScaleColor(aValue: Double): TsgcUIColor;
function BarSpan(aValue: Double; out aFrom, aTo, aAxis: Double): Boolean;
```

| Methods | Description |
| --- | --- |
| `Matches` | Tests a value. |
| `ScaleColor` | The colour of a value on the colour scale, 0 when the range is not valid. |
| `BarSpan` | The start, the end and the axis of the bar of a value, as fractions of the cell width from the start of the cell; aAxis is -1 when there is none. |

## Method details

### Matches

Tests a value.

```pascal
function Matches(const aValue: Variant; aDataType: TsgcGridDataType): Boolean;
```

```cpp
bool __fastcall Matches(const System::Variant &aValue, TsgcGridDataType aDataType);
```

**Returns:** Boolean

### ScaleColor

The colour of a value on the colour scale, 0 when the range is not valid.

```pascal
function ScaleColor(aValue: Double): TsgcUIColor;
```

```cpp
TsgcUIColor __fastcall ScaleColor(double aValue);
```

**Returns:** TsgcUIColor

### BarSpan

The start, the end and the axis of the bar of a value, as fractions of the cell width from the start of the cell; aAxis is -1 when there is none.

```pascal
function BarSpan(aValue: Double; out aFrom, aTo, aAxis: Double): Boolean;
```

```cpp
bool __fastcall BarSpan(double aValue, double &aFrom, double &aTo, double &aAxis);
```

**Returns:** Boolean

