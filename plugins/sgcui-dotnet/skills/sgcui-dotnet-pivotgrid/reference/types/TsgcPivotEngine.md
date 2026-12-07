# TsgcPivotEngine

namespace: esegece.sgcPivotGrid
assembly: esegece.sgcPivotGrid

## Properties

| Property | Type |
| --- | --- |
| `bool AsyncCalculation { get; set; }` | `bool` |
| `bool AutoRecalculate { get; set; }` | `bool` |
| `string BlankCaption { get; set; }` | `string` |
| `bool BlankRowAfterItem { get; set; }` | `bool` |
| `TsgcPivotCalculatedFields CalculatedFields { get; set; }` | [TsgcPivotCalculatedFields](TsgcPivotCalculatedFields.md) |
| `bool Calculating { get; }` | `bool` |
| `CancellationToken CalculationToken { get; }` | `CancellationToken` |
| `TsgcPivotColumnCaptions ColumnCaptions { get; set; }` | [TsgcPivotColumnCaptions](TsgcPivotColumnCaptions.md) |
| `bool ColumnGrandTotals { get; set; }` | `bool` |
| `string EmptyText { get; set; }` | `string` |
| `TsgcPivotFields Fields { get; set; }` | [TsgcPivotFields](TsgcPivotFields.md) |
| `string GrandTotalCaption { get; set; }` | `string` |
| `int MaxCells { get; set; }` | `int` |
| `int MaxThreads { get; set; }` | `int` |
| `TsgcPivotCalculateErrorEvent OnCalculateError { get; set; }` | [TsgcPivotCalculateErrorEvent](TsgcPivotCalculateErrorEvent.md) |
| `TsgcUINotifyEvent OnCalculated { get; set; }` | [TsgcUINotifyEvent](TsgcUINotifyEvent.md) |
| `TsgcPivotCustomAggregateEvent OnCustomAggregate { get; set; }` | [TsgcPivotCustomAggregateEvent](TsgcPivotCustomAggregateEvent.md) |
| `TsgcPivotFilterRowEvent OnFilterRow { get; set; }` | [TsgcPivotFilterRowEvent](TsgcPivotFilterRowEvent.md) |
| `TsgcUINotifyEvent OnLayoutChange { get; set; }` | [TsgcUINotifyEvent](TsgcUINotifyEvent.md) |
| `TsgcUINotifyEvent OnLoadData { get; set; }` | [TsgcUINotifyEvent](TsgcUINotifyEvent.md) |
| `TsgcPivotMemberStoreEvent OnMemberStore { get; set; }` | [TsgcPivotMemberStoreEvent](TsgcPivotMemberStoreEvent.md) |
| `TsgcUINotifyEvent OnPrefilterChange { get; set; }` | [TsgcUINotifyEvent](TsgcUINotifyEvent.md) |
| `TsgcUINotifyEvent OnPrepareData { get; set; }` | [TsgcUINotifyEvent](TsgcUINotifyEvent.md) |
| `TsgcPivotSourceDrillDownEvent OnSourceDrillDown { get; set; }` | [TsgcPivotSourceDrillDownEvent](TsgcPivotSourceDrillDownEvent.md) |
| `string OthersCaption { get; set; }` | `string` |
| `object Owner { get; }` | `object` |
| `bool ParallelCalculation { get; set; }` | `bool` |
| `int ParallelThreshold { get; set; }` | `int` |
| `bool PreAggregated { get; }` | `bool` |
| `TsgcUIFilter Prefilter { get; set; }` | [TsgcUIFilter](TsgcUIFilter.md) |
| `bool PrefilterEnabled { get; set; }` | `bool` |
| `bool RepeatItemLabels { get; set; }` | `bool` |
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
| `double CalculatedValue(int aIndex, int aRow)` | `double` |
| `void CancelCalculation()` | `void` |
| `int ChartTableCount()` | `int` |
| `TsgcPivotChartTable ChartTables(int aIndex)` | `TsgcPivotChartTable` |
| `void CheckCancelled()` | `void` |
| `void ClearData()` | `void` |
| `void ClearLayout()` | `void` |
| `void CollapseAll(TsgcPivotAxisKind aAxis)` | `void` |
| `void CollapseLevel(TsgcPivotAxisKind aAxis, int aLevel)` | `void` |
| `string ColumnCaptionOf(string aColumnName)` | `string` |
| `int DefineColumn(string aName)` | `int` |
| `int DefineColumn(string aName, TsgcPivotDataType aType)` | `int` |
| `int DefineColumn(string aName, TsgcPivotDataType aType, string aCaption)` | `int` |
| `void Dispose()` | `void` |
| `TsgcPivotSourceView DrillDown(int aRowItem, int aDataCol)` | [TsgcPivotSourceView](TsgcPivotSourceView.md) |
| `void EndLoad()` | `void` |
| `void EndUpdate()` | `void` |
| `void ExpandAll(TsgcPivotAxisKind aAxis)` | `void` |
| `void ExpandLevel(TsgcPivotAxisKind aAxis, int aLevel)` | `void` |
| `void GetExpandState(TsgcPivotAxisKind aAxis, IList<string> aState)` | `void` |
| `void GetMemberLabels(TsgcPivotField aField, IList<string> aList)` | `void` |
| `void GetPrefilterFields(TsgcUIFilterFields aFields)` | `void` |
| `int GetSourceRows(int aRowItem, int aDataCol, out int[] aRows)` | `int` |
| `void LoadFromTable(IsgcUITable aTable)` | `void` |
| `void LoadLayoutFromFile(string aFileName)` | `void` |
| `void LoadLayoutFromString(string aJSON)` | `void` |
| `void Lock()` | `void` |
| `string MemberLabelOf(TsgcPivotField aField, int aRow)` | `string` |
| `void MoveField(TsgcPivotField aField, TsgcPivotArea aArea, int aIndex)` | `void` |
| `bool PrefilterActive()` | `bool` |
| `bool PrefilterRows(out int[] aRows)` | `bool` |
| `string PrefilterText()` | `string` |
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
| `void SaveToXLSX(Stream aStream, string aSheetName, bool aPivotTable)` | `void` |
| `void SaveToXLSX(string aFileName, string aSheetName)` | `void` |
| `void SaveToXLSX(string aFileName, string aSheetName, bool aPivotTable)` | `void` |
| `void SetExpandState(TsgcPivotAxisKind aAxis, IList<string> aState)` | `void` |
| `void SetExpanded(TsgcPivotAxisKind aAxis, int aItem, bool aValue)` | `void` |
| `string SourceColumnCaption(int aIndex)` | `string` |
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

