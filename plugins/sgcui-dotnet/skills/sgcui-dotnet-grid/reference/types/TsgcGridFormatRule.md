# TsgcGridFormatRule

namespace: esegece.sgcGrid
assembly: esegece.sgcGrid

## Overview

A conditional format rule, an item of TsgcGridFormatRules, in the unit sgcGrid_Format.

## Properties

| Property | Type | Description |
| --- | --- | --- |
| `bool ApplyToRow { get; set; }` | `bool` | Style every cell of the row when the value of FieldName matches. |
| `uint BackColor { get; set; }` | `uint` | The colours of a matching cell; 0 leaves them unchanged. |
| `TsgcGridBarAxis BarAxis { get; set; }` | `TsgcGridBarAxis` | Where the bars start when the range has negative values: gbaAutomatic (default) at 0, gbaMidpoint in the middle of the cell, gbaNone from the start of the cell. |
| `uint BarColor { get; set; }` | `uint` | The colours of the bar for a value of 0 or more and for a negative value. 0 (default) uses the blue and the red of Excel. |
| `bool BarGradient { get; set; }` | `bool` | Fades the bar to a light tint at its tip. False (solid) by default. |
| `uint BarNegativeColor { get; set; }` | `uint` | The colours of the bar for a value of 0 or more and for a negative value. 0 (default) uses the blue and the red of Excel. |
| `bool Bold { get; set; }` | `bool` | Bold text for a matching cell. |
| `TsgcGridFormatRules Collection { get; }` | [TsgcGridFormatRules](TsgcGridFormatRules.md) | |
| `string DisplayName { get; }` | `string` | |
| `bool Enabled { get; set; }` | `bool` | True by default. |
| `string FieldName { get; set; }` | `string` | The column whose value is tested. |
| `uint ForeColor { get; set; }` | `uint` | The colours of a matching cell; 0 leaves them unchanged. |
| `TsgcGridFormatIcon Icon { get; set; }` | `TsgcGridFormatIcon` | A built in icon drawn at the start of a matching cell: gfiArrowUp, gfiArrowRight, gfiArrowDown, gfiCircleGreen, gfiCircleAmber, gfiCircleRed, gfiFlagGreen, gfiFlagAmber, gfiFlagRed, gfiCheck, gfiExclamation or gfiCross. gfiNone by default. A rule with ApplyToRow shows its icon only in its own column. |
| `uint IconColor { get; set; }` | `uint` | The colour of the icon; 0 (default) uses its built in green, amber or red. High contrast themes draw it in the text colour. |
| `bool IconOnly { get; set; }` | `bool` | Hides the cell text and shows only the icon or image. False by default. |
| `int ImageIndex { get; set; }` | `int` | A CellImages image drawn instead of the built in icon, -1 by default. |
| `int Index { get; set; }` | `int` | |
| `bool Italic { get; set; }` | `bool` | Italic, underlined and struck out text for a matching cell. False by default. |
| `TsgcGridFormatRuleKind Kind { get; set; }` | `TsgcGridFormatRuleKind` | gfkValue (default) compares the value with Operator, Value and Value2. gfkDataBar draws a bar and gfkColorScale a background colour that follow the value of every numeric cell of the column, see Data Bars and Colour Scales. |
| `uint MaxColor { get; set; }` | `uint` | The colours of a colour scale. MidColor 0 (default) makes a two colour scale. |
| `TsgcGridScaleValueType MaxType { get; set; }` | `TsgcGridScaleValueType` | How the ends and the middle point of the range are found: gsvAutomatic (default) from the data, gsvNumber from MinValue, MidValue or MaxValue, gsvPercentile from that percentile of the data. |
| `double MaxValue { get; set; }` | `double` | The number or the percentile (0 to 100) of each end. 0 by default. |
| `uint MidColor { get; set; }` | `uint` | The colours of a colour scale. MidColor 0 (default) makes a two colour scale. |
| `TsgcGridScaleValueType MidType { get; set; }` | `TsgcGridScaleValueType` | How the ends and the middle point of the range are found: gsvAutomatic (default) from the data, gsvNumber from MinValue, MidValue or MaxValue, gsvPercentile from that percentile of the data. |
| `double MidValue { get; set; }` | `double` | The number or the percentile (0 to 100) of each end. 0 by default. |
| `uint MinColor { get; set; }` | `uint` | The colours of a colour scale. MidColor 0 (default) makes a two colour scale. |
| `TsgcGridScaleValueType MinType { get; set; }` | `TsgcGridScaleValueType` | How the ends and the middle point of the range are found: gsvAutomatic (default) from the data, gsvNumber from MinValue, MidValue or MaxValue, gsvPercentile from that percentile of the data. |
| `double MinValue { get; set; }` | `double` | The number or the percentile (0 to 100) of each end. 0 by default. |
| `TsgcGridFormatOperator Operator { get; set; }` | [TsgcGridFormatOperator](TsgcGridFormatOperator.md) | gfoEqual, gfoNotEqual, gfoGreater, gfoGreaterEqual, gfoLess, gfoLessEqual, gfoBetween, gfoContains, gfoStartsWith or gfoIsEmpty. |
| `double RangeMax { get; }` | `double` | Public, read only. The range used for the last paint, and whether it could be found. |
| `double RangeMid { get; }` | `double` | Public, read only. The range used for the last paint, and whether it could be found. |
| `double RangeMin { get; }` | `double` | Public, read only. The range used for the last paint, and whether it could be found. |
| `bool RangeValid { get; }` | `bool` | Public, read only. The range used for the last paint, and whether it could be found. |
| `bool ShowValue { get; set; }` | `bool` | False hides the cell text of a data bar. True by default. |
| `bool StopOnMatch { get; set; }` | `bool` | A match ends the evaluation for that cell. |
| `bool StrikeOut { get; set; }` | `bool` | Italic, underlined and struck out text for a matching cell. False by default. |
| `bool Underline { get; set; }` | `bool` | Italic, underlined and struck out text for a matching cell. False by default. |
| `string Value { get; set; }` | `string` | The value to compare with, and the upper bound of gfoBetween (inclusive). |
| `string Value2 { get; set; }` | `string` | The value to compare with, and the upper bound of gfoBetween (inclusive). |

## Methods

| Method | Returns | Description |
| --- | --- | --- |
| `void Assign(object Source)` | `void` | |
| `bool BarSpan(double aValue, out double aFrom, out double aTo, out double aAxis)` | `bool` | The start, the end and the axis of the bar of a value, as fractions of the cell width from the start of the cell; aAxis is -1 when there is none. |
| `bool Matches(object aValue, TsgcGridDataType aDataType)` | `bool` | Tests a value. |
| `uint ScaleColor(double aValue)` | `uint` | The colour of a value on the colour scale, 0 when the range is not valid. |

