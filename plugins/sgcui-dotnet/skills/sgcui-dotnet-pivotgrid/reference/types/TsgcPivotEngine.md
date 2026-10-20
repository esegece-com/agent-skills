# TsgcPivotEngine

namespace: esegece.sgcPivotGrid
assembly: esegece.sgcPivotGrid

## Properties

| Property | Type |
| --- | --- |
| `bool AsyncCalculation { get; set; }` | `bool` |
| `bool AutoRecalculate { get; set; }` | `bool` |
| `string BlankCaption { get; set; }` | `string` |
| `TsgcPivotCalculatedFields CalculatedFields { get; set; }` | [TsgcPivotCalculatedFields](TsgcPivotCalculatedFields.md) |
| `bool Calculating { get; }` | `bool` |
| `bool ColumnGrandTotals { get; set; }` | `bool` |
| `string EmptyText { get; set; }` | `string` |
| `TsgcPivotFields Fields { get; set; }` | [TsgcPivotFields](TsgcPivotFields.md) |
| `string GrandTotalCaption { get; set; }` | `string` |
| `int MaxCells { get; set; }` | `int` |
| `TsgcPivotCalculateErrorEvent OnCalculateError { get; set; }` | [TsgcPivotCalculateErrorEvent](TsgcPivotCalculateErrorEvent.md) |
| `TsgcUINotifyEvent OnCalculated { get; set; }` | [TsgcUINotifyEvent](TsgcUINotifyEvent.md) |
| `TsgcPivotFilterRowEvent OnFilterRow { get; set; }` | [TsgcPivotFilterRowEvent](TsgcPivotFilterRowEvent.md) |
| `TsgcUINotifyEvent OnLayoutChange { get; set; }` | [TsgcUINotifyEvent](TsgcUINotifyEvent.md) |
| `string OthersCaption { get; set; }` | `string` |
| `object Owner { get; }` | `object` |
| `TsgcPivotResult Result { get; }` | [TsgcPivotResult](TsgcPivotResult.md) |
| `TsgcPivotResultTable ResultTable { get; }` | [TsgcPivotResultTable](TsgcPivotResultTable.md) |
| `bool RowGrandTotals { get; set; }` | `bool` |
| `TsgcPivotRowLayout RowLayout { get; set; }` | [TsgcPivotRowLayout](TsgcPivotRowLayout.md) |
| `TsgcPivotStore Store { get; }` | [TsgcPivotStore](TsgcPivotStore.md) |
| `TsgcPivotSubtotalPosition SubtotalPosition { get; set; }` | [TsgcPivotSubtotalPosition](TsgcPivotSubtotalPosition.md) |

## Methods

| Method | Returns |
| --- | --- |
| `TsgcPivotField AddDataField(string aFieldName, TsgcPivotAggregation aAggregation)` | [TsgcPivotField](TsgcPivotField.md) |
| `TsgcPivotField AddField(string aFieldName, TsgcPivotArea aArea, TsgcPivotDateGrouping aGrouping)` | [TsgcPivotField](TsgcPivotField.md) |
| `int AppendRow(object[] aValues)` | `int` |
| `void Assign(object Source)` | `void` |
| `void BeginLoad(bool aClear)` | `void` |
| `void BeginUpdate()` | `void` |
| `void CancelCalculation()` | `void` |
| `int ChartTableCount()` | `int` |
| `TsgcPivotChartTable ChartTables(int aIndex)` | `TsgcPivotChartTable` |
| `void ClearData()` | `void` |
| `void ClearLayout()` | `void` |
| `void CollapseAll(TsgcPivotAxisKind aAxis)` | `void` |
| `void CollapseLevel(TsgcPivotAxisKind aAxis, int aLevel)` | `void` |
| `int DefineColumn(string aName)` | `int` |
| `int DefineColumn(string aName, TsgcPivotDataType aType)` | `int` |
| `void Dispose()` | `void` |
| `TsgcPivotSourceView DrillDown(int aRowItem, int aDataCol)` | [TsgcPivotSourceView](TsgcPivotSourceView.md) |
| `void EndLoad()` | `void` |
| `void EndUpdate()` | `void` |
| `void ExpandAll(TsgcPivotAxisKind aAxis)` | `void` |
| `void ExpandLevel(TsgcPivotAxisKind aAxis, int aLevel)` | `void` |
| `void GetExpandState(TsgcPivotAxisKind aAxis, IList<string> aState)` | `void` |
| `void GetMemberLabels(TsgcPivotField aField, IList<string> aList)` | `void` |
| `int GetSourceRows(int aRowItem, int aDataCol, out int[] aRows)` | `int` |
| `void LoadFromTable(IsgcUITable aTable)` | `void` |
| `void LoadLayoutFromFile(string aFileName)` | `void` |
| `void LoadLayoutFromString(string aJSON)` | `void` |
| `void Lock()` | `void` |
| `void MoveField(TsgcPivotField aField, TsgcPivotArea aArea, int aIndex)` | `void` |
| `void Recalculate()` | `void` |
| `Task<bool> RecalculateAsync()` | `Task<bool>` |
| `Task<bool> RecalculateAsync(CancellationToken aToken)` | `Task<bool>` |
| `void RemoveField(TsgcPivotField aField)` | `void` |
| `void SaveLayoutToFile(string aFileName)` | `void` |
| `string SaveLayoutToString()` | `string` |
| `void SaveToCSV(Stream aStream)` | `void` |
| `void SaveToCSV(string aFileName)` | `void` |
| `void SaveToHTML(Stream aStream)` | `void` |
| `void SaveToHTML(string aFileName)` | `void` |
| `void SaveToJSON(Stream aStream)` | `void` |
| `void SaveToJSON(string aFileName)` | `void` |
| `void SaveToXLSX(Stream aStream, string aSheetName)` | `void` |
| `void SaveToXLSX(string aFileName, string aSheetName)` | `void` |
| `void SetExpandState(TsgcPivotAxisKind aAxis, IList<string> aState)` | `void` |
| `void SetExpanded(TsgcPivotAxisKind aAxis, int aItem, bool aValue)` | `void` |
| `int SourceColumnCount()` | `int` |
| `string SourceColumnName(int aIndex)` | `string` |
| `int SourceRowCount()` | `int` |
| `object SourceValue(int aRow, int aCol)` | `object` |
| `void TableAddListener(TsgcUINotifyEvent aListener)` | `void` |
| `int TableColCount()` | `int` |
| `string TableColName(int aCol)` | `string` |
| `void TableLock()` | `void` |
| `void TableRemoveListener(TsgcUINotifyEvent aListener)` | `void` |
| `int TableRowCount()` | `int` |
| `string TableText(int aRow, int aCol)` | `string` |
| `void TableUnlock()` | `void` |
| `object TableValue(int aRow, int aCol)` | `object` |
| `uint TableVersion()` | `uint` |
| `void ToggleExpanded(TsgcPivotAxisKind aAxis, int aItem)` | `void` |
| `void Unlock()` | `void` |
| `bool WaitForCalculation(int millisecondsTimeout)` | `bool` |

