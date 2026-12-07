# TsgcGridData

namespace: esegece.sgcGrid
assembly: esegece.sgcGrid

## Properties

| Property | Type |
| --- | --- |
| `bool AutoInsert { get; set; }` | `bool` |
| `TsgcCalcGraph CalcGraph { get; }` | [TsgcCalcGraph](TsgcCalcGraph.md) |
| `TsgcGridCellFormats CellFormats { get; }` | [TsgcGridCellFormats](TsgcGridCellFormats.md) |
| `TsgcGridColumns Columns { get; }` | [TsgcGridColumns](TsgcGridColumns.md) |
| `bool DynamicArrays { get; set; }` | `bool` |
| `IsgcGridEditSink EditSink { get; set; }` | [IsgcGridEditSink](IsgcGridEditSink.md) |
| `string FilterText { get; set; }` | `string` |
| `string FindFilterText { get; set; }` | `string` |
| `int FirstDayOfWeek { get; set; }` | `int` |
| `TsgcGridFormatSettings FormatSettings { get; set; }` | [TsgcGridFormatSettings](TsgcGridFormatSettings.md) |
| `bool Formulas { get; set; }` | `bool` |
| `uint LayoutVersion { get; }` | `uint` |
| `int MaxRows { get; set; }` | `int` |
| `TsgcGridChangeEvent OnChange { get; set; }` | [TsgcGridChangeEvent](TsgcGridChangeEvent.md) |
| `TsgcGridFilterRowEvent OnFilterRow { get; set; }` | [TsgcGridFilterRowEvent](TsgcGridFilterRowEvent.md) |
| `TsgcGridGetTickEvent OnGetTick { get; set; }` | [TsgcGridGetTickEvent](TsgcGridGetTickEvent.md) |
| `TsgcGridGetValueEvent OnGetValue { get; set; }` | [TsgcGridGetValueEvent](TsgcGridGetValueEvent.md) |
| `TsgcGridResolveSheetEvent OnResolveSheet { get; set; }` | [TsgcGridResolveSheetEvent](TsgcGridResolveSheetEvent.md) |
| `bool ServerCountExact { get; }` | `bool` |
| `IsgcGridServerHost ServerHost { get; set; }` | [IsgcGridServerHost](IsgcGridServerHost.md) |
| `bool ServerLoading { get; }` | `bool` |
| `bool ServerMode { get; }` | `bool` |
| `TsgcGridServerProvider ServerProvider { get; }` | [TsgcGridServerProvider](TsgcGridServerProvider.md) |
| `uint ServerQueryVersion { get; }` | `uint` |
| `bool Virtual { get; set; }` | `bool` |
| `int VirtualRowCount { get; set; }` | `int` |

## Methods

| Method | Returns |
| --- | --- |
| `int AppendRow(string aKey, object[] aValues)` | `int` |
| `void BeginServerReads()` | `void` |
| `void BeginUpdate()` | `void` |
| `bool CanMoveStoreRows()` | `bool` |
| `TsgcGridCellChange CellChange(int aRow, int aCol, long aNow)` | [TsgcGridCellChange](TsgcGridCellChange.md) |
| `TsgcGridCellChange CellChange(int aRow, int aCol)` | [TsgcGridCellChange](TsgcGridCellChange.md) |
| `int CellClearedFormatId(int aRow, int aCol)` | `int` |
| `TsgcGridCellFormat CellFormat(int aRow, int aCol)` | [TsgcGridCellFormat](TsgcGridCellFormat.md) |
| `int CellFormatId(int aRow, int aCol)` | `int` |
| `int CellFormatIdByKey(string aKey, string aField)` | `int` |
| `string CellText(int aRow, int aCol)` | `string` |
| `object Cells(int aRow, int aCol)` | `object` |
| `void Clear()` | `void` |
| `void ClearCellFormats()` | `void` |
| `void ClearFilterCondition()` | `void` |
| `bool ColumnFiltersActive()` | `bool` |
| `bool DeleteRow(string aKey)` | `bool` |
| `bool EditDeleteRow(string aKey, out string aError)` | `bool` |
| `bool EditInsertRow(out string aKey, out string aError)` | `bool` |
| `bool EditWriteRow(string aKey, string[] aFields, object[] aValues, out string aError)` | `bool` |
| `void EndServerReads()` | `void` |
| `void EndUpdate()` | `void` |
| `void GetFilterCondition(TsgcUIFilter aFilter)` | `void` |
| `void GetFilterValues(int aCol, TsgcGridFilterValueList aList, bool aCascade)` | `void` |
| `long GetTick()` | `long` |
| `int GetViewKeys(int aFirst, int aLast, string[] aKeys)` | `int` |
| `bool HasCellFormats()` | `bool` |
| `bool HasFilterCondition()` | `bool` |
| `int InsertRow(int aStoreIndex, string aKey, object[] aValues)` | `int` |
| `void InvalidateView()` | `void` |
| `bool IsFormula(int aRow, int aCol)` | `bool` |
| `bool IsSpilled(int aRow, int aCol)` | `bool` |
| `bool IsUpdating()` | `bool` |
| `string KeyOf(int aRow)` | `string` |
| `void Lock()` | `void` |
| `bool MoveRow(string aKey, int aStoreIndex)` | `bool` |
| `bool MoveRowByKey(string aKey, int aStoreIndex)` | `bool` |
| `object RawCells(int aRow, int aCol)` | `object` |
| `void Recalculate()` | `void` |
| `int RowCount()` | `int` |
| `int RowOfKey(string aKey)` | `int` |
| `bool ServerEnsureRows(int aFirst, int aLast, bool aWait)` | `bool` |
| `void ServerProcess()` | `void` |
| `void ServerRefresh()` | `void` |
| `bool ServerRowFailed(int aRow)` | `bool` |
| `bool ServerRowLoaded(int aRow)` | `bool` |
| `object ServerSummary(int aCol)` | `object` |
| `void SetCellFormat(int aRow, int aCol, TsgcGridCellFormat aFormat)` | `void` |
| `void SetCellFormatId(int aRow, int aCol, int aId)` | `void` |
| `bool SetCellFormatIdByKey(string aKey, string aField, int aId)` | `bool` |
| `bool SetFilterCondition(TsgcUIFilter aFilter)` | `bool` |
| `void SetLayoutFields(string[] aFields)` | `void` |
| `void ShareLock(TsgcGridData aOwner)` | `void` |
| `bool SortActive()` | `bool` |
| `int StoreCellFormatId(int aStoreRow, int aCol)` | `int` |
| `object StoreCells(int aStoreRow, int aCol)` | `object` |
| `int StoreIndexOfKey(string aKey)` | `int` |
| `string StoreKeyOf(int aStoreRow)` | `string` |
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
| `void Unlock()` | `void` |
| `void UpdateCell(string aKey, string aField, object aValue)` | `void` |
| `void UpdateRow(string aKey, string[] aFields, object[] aValues)` | `void` |
| `void UseInvariantFormat()` | `void` |
| `int ViewCount()` | `int` |
| `int ViewRow(int aRow)` | `int` |

