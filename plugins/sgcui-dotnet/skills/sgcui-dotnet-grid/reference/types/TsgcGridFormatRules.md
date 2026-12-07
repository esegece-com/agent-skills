# TsgcGridFormatRules

namespace: esegece.sgcGrid
assembly: esegece.sgcGrid

## Overview

The collection of TsgcGridFormatRule items, published as FormatRules by the grids and by TsgcGridRenderOptions.

## Properties

| Property | Type | Description |
| --- | --- | --- |
| `int Count { get; }` | `int` | |
| `TsgcGridFormatRule this[int Index] { get; set; }` | [TsgcGridFormatRule](TsgcGridFormatRule.md) | |
| `TsgcUINotifyEvent OnChange { get; set; }` | [TsgcUINotifyEvent](TsgcUINotifyEvent.md) | A rule changed. |
| `object Owner { get; }` | `object` | |

## Methods

| Method | Returns | Description |
| --- | --- | --- |
| `TsgcGridFormatRule Add()` | [TsgcGridFormatRule](TsgcGridFormatRule.md) | Adds an empty rule. |
| `TsgcGridFormatRule Add(string aFieldName, TsgcGridFormatOperator aOperator, string aValue, uint aBackColor, uint aForeColor, bool aBold)` | [TsgcGridFormatRule](TsgcGridFormatRule.md) | Adds an empty rule. |
| `TsgcGridFormatRule AddColorScale(string aFieldName, uint aMinColor, uint aMaxColor, uint aMidColor)` | [TsgcGridFormatRule](TsgcGridFormatRule.md) | Adds a colour scale rule (Kind gfkColorScale) on one column; aMidColor is optional, 0 makes a two colour scale. |
| `TsgcGridFormatRule AddDataBar(string aFieldName, uint aBarColor)` | [TsgcGridFormatRule](TsgcGridFormatRule.md) | Adds a data bar rule (Kind gfkDataBar) on one column; aBarColor is optional, 0 uses the blue of Excel. See Data Bars and Colour Scales. |
| `TsgcGridFormatRule AddIconSet(string aFieldName, TsgcGridIconSet aSet, string aHigh, string aLow)` | [TsgcGridFormatRule](TsgcGridFormatRule.md) | Adds three StopOnMatch rules with the icons of aSet (gisArrows3, gisTrafficLights3, gisFlags3, gisSymbols3): values from aHigh get the first icon, values from aLow the second and lower values the third. Returns the first rule. |
| `bool ApplyToCell(int aCol, ref uint aBack, ref uint aFore, ref bool aBold)` | `bool` | Used by the renderer while it paints. The ApplyToCell overload with a TsgcGridRuleStyle also returns the font styles and the icon of the last matching rule. |
| `bool ApplyToCell(int aCol, ref TsgcGridRuleStyle aStyle)` | `bool` | Used by the renderer while it paints. The ApplyToCell overload with a TsgcGridRuleStyle also returns the font styles and the icon of the last matching rule. |
| `void Assign(TsgcGridFormatRules Source)` | `void` | |
| `void BeginUpdate()` | `void` | |
| `void Clear()` | `void` | |
| `void Delete(int Index)` | `void` | |
| `void EndUpdate()` | `void` | |
| `void EvaluateRow(TsgcGridData aData, int aRow)` | `void` | Used by the renderer while it paints. The ApplyToCell overload with a TsgcGridRuleStyle also returns the font styles and the icon of the last matching rule. |
| `int IndexOf(TsgcGridFormatRule aItem)` | `int` | |
| `bool Prepare(TsgcGridColumns aColumns)` | `bool` | Used by the renderer while it paints. The ApplyToCell overload with a TsgcGridRuleStyle also returns the font styles and the icon of the last matching rule. |

