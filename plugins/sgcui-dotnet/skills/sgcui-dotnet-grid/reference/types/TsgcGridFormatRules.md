# TsgcGridFormatRules

namespace: esegece.sgcGrid
assembly: esegece.sgcGrid

## Properties

| Property | Type |
| --- | --- |
| `int Count { get; }` | `int` |
| `TsgcGridFormatRule this[int Index] { get; set; }` | [TsgcGridFormatRule](TsgcGridFormatRule.md) |
| `TsgcUINotifyEvent OnChange { get; set; }` | [TsgcUINotifyEvent](TsgcUINotifyEvent.md) |
| `object Owner { get; }` | `object` |

## Methods

| Method | Returns |
| --- | --- |
| `TsgcGridFormatRule Add()` | [TsgcGridFormatRule](TsgcGridFormatRule.md) |
| `TsgcGridFormatRule Add(string aFieldName, TsgcGridFormatOperator aOperator, string aValue, uint aBackColor, uint aForeColor, bool aBold)` | [TsgcGridFormatRule](TsgcGridFormatRule.md) |
| `TsgcGridFormatRule AddColorScale(string aFieldName, uint aMinColor, uint aMaxColor, uint aMidColor)` | [TsgcGridFormatRule](TsgcGridFormatRule.md) |
| `TsgcGridFormatRule AddDataBar(string aFieldName, uint aBarColor)` | [TsgcGridFormatRule](TsgcGridFormatRule.md) |
| `TsgcGridFormatRule AddIconSet(string aFieldName, TsgcGridIconSet aSet, string aHigh, string aLow)` | [TsgcGridFormatRule](TsgcGridFormatRule.md) |
| `bool ApplyToCell(int aCol, ref uint aBack, ref uint aFore, ref bool aBold)` | `bool` |
| `bool ApplyToCell(int aCol, ref TsgcGridRuleStyle aStyle)` | `bool` |
| `void Assign(TsgcGridFormatRules Source)` | `void` |
| `void BeginUpdate()` | `void` |
| `void Clear()` | `void` |
| `void Delete(int Index)` | `void` |
| `void EndUpdate()` | `void` |
| `void EvaluateRow(TsgcGridData aData, int aRow)` | `void` |
| `int IndexOf(TsgcGridFormatRule aItem)` | `int` |
| `bool Prepare(TsgcGridColumns aColumns)` | `bool` |

