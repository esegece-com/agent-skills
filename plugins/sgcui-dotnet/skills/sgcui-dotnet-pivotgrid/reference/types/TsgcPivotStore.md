# TsgcPivotStore

namespace: esegece.sgcPivotGrid
assembly: esegece.sgcPivotGrid

## Properties

| Property | Type |
| --- | --- |
| `int ColumnCount { get; }` | `int` |
| `bool Loading { get; }` | `bool` |
| `int RowCount { get; }` | `int` |
| `int Version { get; }` | `int` |

## Methods

| Method | Returns |
| --- | --- |
| `int AddRow()` | `int` |
| `int AppendRow(object[] aValues)` | `int` |
| `double AsFloat(int aCol, int aRow)` | `double` |
| `void BeginLoad(bool aClear)` | `void` |
| `void Clear()` | `void` |
| `string ColumnName(int aCol)` | `string` |
| `TsgcPivotDataType ColumnType(int aCol)` | [TsgcPivotDataType](TsgcPivotDataType.md) |
| `int DefineColumn(string aName)` | `int` |
| `int DefineColumn(string aName, TsgcPivotDataType aType)` | `int` |
| `void EndLoad()` | `void` |
| `double[] FloatData(int aCol)` | `double[]` |
| `int IndexOfColumn(string aName)` | `int` |
| `bool IsNull(int aCol, int aRow)` | `bool` |
| `void SetDate(int aCol, int aRow, double aValue)` | `void` |
| `void SetFloat(int aCol, int aRow, double aValue)` | `void` |
| `void SetNull(int aCol, int aRow)` | `void` |
| `void SetText(int aCol, int aRow, string aValue)` | `void` |
| `void SetValue(int aCol, int aRow, object aValue)` | `void` |
| `int TextCount(int aCol)` | `int` |
| `int TextId(int aCol, int aRow)` | `int` |
| `int[] TextIdData(int aCol)` | `int[]` |
| `string TextOf(int aCol, int aId)` | `string` |
| `object ValueAsVariant(int aCol, int aRow)` | `object` |

