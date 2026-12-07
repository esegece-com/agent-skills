# TsgcPivotEngine

namespace: esegece.sgcPivotGrid
assembly: esegece.sgcPivotGrid

## Overview

**Unit:** sgcPivotGrid_Engine

**TsgcPivotEngine** holds the source rows in a typed column store, the layout, and the calculated result. The grids own one, published as Pivot, and it also works on its own, without any UI. It descends from TPersistent, implements IsgcUITable without reference counting, and is created with `Create(aOwner: TPersistent = nil)`. In C++ pass NULL explicitly.

## Properties

| Property | Type | Description |
| --- | --- | --- |
| `bool AsyncCalculation { get; set; }` | `bool` | When True, the automatic recalculations run in a background thread. Default False. Advanced edition. See Async calculation. |
| `bool AutoRecalculate { get; set; }` | `bool` | Recalculates after every change of the data or the layout, once per bracket. When False, call Recalculate. Default True. |
| `string BlankCaption { get; set; }` | `string` | The label of the empty member. Default (blank). |
| `bool BlankRowAfterItem { get; set; }` | `bool` | Public. Default False. Set by the grids: adds a blank row (item kind pvkBlank) after every group of an outer row level, after its subtotal. A view change like RowLayout, so the data is not aggregated again. |
| `TsgcPivotCalculatedFields CalculatedFields { get; set; }` | [TsgcPivotCalculatedFields](TsgcPivotCalculatedFields.md) | The calculated fields. Advanced edition. |
| `bool Calculating { get; }` | `bool` | True while a background calculation is running. Advanced edition. |
| `CancellationToken CalculationToken { get; }` | `CancellationToken` | |
| `TsgcPivotColumnCaptions ColumnCaptions { get; set; }` | [TsgcPivotColumnCaptions](TsgcPivotColumnCaptions.md) | The display captions of the source columns, one Name=Caption line per column. The column name match is not case sensitive. It works for every source, including TsgcPivotSource_Table and data loaded in code, and an entry wins over the caption given by the source. On the grids it is designable as Pivot.ColumnCaptions. See Column captions. |
| `bool ColumnGrandTotals { get; set; }` | `bool` | Show the grand total row and the grand total column. Default True. |
| `string EmptyText { get; set; }` | `string` | The text of a data cell that has no value, empty by default. The grids, the renderer, the HTML export and ResultTable show it, and OnGetCellText receives it and can replace it. SaveToCSV writes an empty field and SaveToJSON null. A change republishes the view without a recalculation. |
| `TsgcPivotFields Fields { get; set; }` | [TsgcPivotFields](TsgcPivotFields.md) | The fields of the layout, in the four areas. |
| `string GrandTotalCaption { get; set; }` | `string` | The caption of the grand totals. Default Grand Total. |
| `int MaxCells { get; set; }` | `int` | The largest number of cells a layout may create. A recalculation that needs more raises EsgcPivotError. Default 5,000,000. |
| `int MaxThreads { get; set; }` | `int` | Number of worker threads of the parallel calculation. Default 0, one per logical CPU. Capped at 64. 4 to 8 is recommended. Registered edition. |
| `TsgcPivotCalculateErrorEvent OnCalculateError { get; set; }` | [TsgcPivotCalculateErrorEvent](TsgcPivotCalculateErrorEvent.md) | (Sender, aMessage): a calculated item formula or a calculated measure Formula that does not compile, or names an unknown or a text column, its cells stay empty and the calculation goes on. Always on the main thread. Advanced edition. See Calculated items and Calculated measures. |
| `TsgcUINotifyEvent OnCalculated { get; set; }` | [TsgcUINotifyEvent](TsgcUINotifyEvent.md) | After a new result was published. On the thread that recalculated, and on the main thread after a background calculation (AsyncCalculation). |
| `TsgcPivotCustomAggregateEvent OnCustomAggregate { get; set; }` | [TsgcPivotCustomAggregateEvent](TsgcPivotCustomAggregateEvent.md) | For every cell of a data field with pvfCustom that has at least one value: aField, aRowMembers, aColumnMembers, aValues and var aValue (NaN keeps the cell empty). See Aggregations. With AsyncCalculation it runs in the background thread and must be thread safe. |
| `TsgcPivotFilterRowEvent OnFilterRow { get; set; }` | [TsgcPivotFilterRowEvent](TsgcPivotFilterRowEvent.md) | For every source row while assigned: aRow and var aAccept. See Filters. With AsyncCalculation it runs in the background thread and must be thread safe. |
| `TsgcUINotifyEvent OnLayoutChange { get; set; }` | [TsgcUINotifyEvent](TsgcUINotifyEvent.md) | After the fields or the layout settings changed. |
| `TsgcUINotifyEvent OnLoadData { get; set; }` | [TsgcUINotifyEvent](TsgcUINotifyEvent.md) | |
| `TsgcPivotMemberStoreEvent OnMemberStore { get; set; }` | [TsgcPivotMemberStoreEvent](TsgcPivotMemberStoreEvent.md) | |
| `TsgcUINotifyEvent OnPrefilterChange { get; set; }` | [TsgcUINotifyEvent](TsgcUINotifyEvent.md) | After the Prefilter tree or PrefilterEnabled changed, after the recalculation. See Prefilter. |
| `TsgcUINotifyEvent OnPrepareData { get; set; }` | [TsgcUINotifyEvent](TsgcUINotifyEvent.md) | |
| `TsgcPivotSourceDrillDownEvent OnSourceDrillDown { get; set; }` | [TsgcPivotSourceDrillDownEvent](TsgcPivotSourceDrillDownEvent.md) | |
| `string OthersCaption { get; set; }` | `string` | The label of the Others member of Top N. Default Others. Advanced edition. |
| `object Owner { get; }` | `object` | |
| `bool ParallelCalculation { get; set; }` | `bool` | When True, a store of ParallelThreshold rows or more is accumulated on several worker threads and merged in chunk order. Default False. Registered edition, not saved in the layout. See Performance. |
| `int ParallelThreshold { get; set; }` | `int` | Minimum number of rows of the store for the parallel calculation. Default 1000000. Below it the single pass runs. Registered edition. |
| `bool PreAggregated { get; }` | `bool` | Public, read only. True when the rows of the store are groups and not source rows: the engine is in server mode (TsgcPivotSource_SQL), or a store column still holds partial aggregates, which stay after the source is deactivated until the next reload. The native PivotTable export is refused while it is True. Always False in the Community edition. |
| `TsgcUIFilter Prefilter { get; set; }` | [TsgcUIFilter](TsgcUIFilter.md) | Published. The source level filter tree, applied to the source rows before the aggregation. Assigning copies the tree in one change, so there is one recalculation, and clears its Fields; nil clears it. It is saved in the layout JSON. ClearLayout keeps it. See Prefilter. |
| `bool PrefilterEnabled { get; set; }` | `bool` | Published. Default True. False keeps the Prefilter but does not apply it. |
| `bool RepeatItemLabels { get; set; }` | `bool` | Public. Default False. Set by the grids: the label of an outer item is repeated on every row of its group in the tabular and outline layouts, in the exports and in the native PivotTable (fillDownLabels). It does not recalculate. |
| `TsgcPivotResult Result { get; }` | [TsgcPivotResult](TsgcPivotResult.md) | Public, read only. The current snapshot, nil before the first calculation. Read it only between Lock and Unlock. |
| `TsgcPivotResultTable ResultTable { get; }` | [TsgcPivotResultTable](TsgcPivotResultTable.md) | Public, read only. The IsgcUITable view of the result. See Export. |
| `bool RowGrandTotals { get; set; }` | `bool` | Show the grand total row and the grand total column. Default True. |
| `TsgcPivotRowLayout RowLayout { get; set; }` | [TsgcPivotRowLayout](TsgcPivotRowLayout.md) | Public. Set by the grids: in the compact and outline layouts a parent item comes before its children (pvlCompact, pvlTabular, pvlOutline). See Report layouts. |
| `TsgcPivotStore Store { get; }` | [TsgcPivotStore](TsgcPivotStore.md) | Public, read only. The column store, used by the sources. |
| `TsgcPivotSubtotalPosition SubtotalPosition { get; set; }` | [TsgcPivotSubtotalPosition](TsgcPivotSubtotalPosition.md) | pvpTop (default) or pvpBottom. See Totals. |

## Methods

| Method | Returns | Description |
| --- | --- | --- |
| `TsgcPivotField AddDataField(string aFieldName, TsgcPivotAggregation aAggregation)` | [TsgcPivotField](TsgcPivotField.md) | Adds a measure. |
| `TsgcPivotField AddField(string aFieldName, TsgcPivotArea aArea, TsgcPivotDateGrouping aGrouping)` | [TsgcPivotField](TsgcPivotField.md) | Adds a row, column, filter or data field at the end of its area. |
| `int AppendRow(object[] aValues)` | `int` | Appends a row of Variant values in column order. Null and values that cannot be converted are empty. |
| `void Assign(object Source)` | `void` | Copies the layout and the settings of another engine, not its data. |
| `void BeginLoad(bool aClear)` | `void` | A load bracket. aClear empties the store first. The engine recalculates once, at the outermost EndLoad. |
| `void BeginUpdate()` | `void` | A layout bracket with one recalculation at EndUpdate. |
| `double CalculatedValue(int aIndex, int aRow)` | `double` | The value of the calculated field aIndex (in the order of CalculatedFields) in the source row aRow, as of the last calculation. NaN when the cell is empty or not calculated. The native PivotTable export uses it to fill the calculated field columns of the Data sheet. Advanced edition. |
| `void CancelCalculation()` | `void` | Cancels the running calculation. The previous result stays on screen and the engine is marked dirty. Advanced edition. |
| `int ChartTableCount()` | `int` | |
| `TsgcPivotChartTable ChartTables(int aIndex)` | `TsgcPivotChartTable` | |
| `void CheckCancelled()` | `void` | |
| `void ClearData()` | `void` | Removes every row and column. |
| `void ClearLayout()` | `void` | Removes one field, or every field. |
| `void CollapseAll(TsgcPivotAxisKind aAxis)` | `void` | Expands or collapses every member of pvxRows or pvxColumns. |
| `void CollapseLevel(TsgcPivotAxisKind aAxis, int aLevel)` | `void` | Expands or collapses every member of one level. |
| `string ColumnCaptionOf(string aColumnName)` | `string` | The display text of a column by name, with the same rule as SourceColumnCaption. |
| `int DefineColumn(string aName)` | `int` | Adds a column. Without a type, the first value that is not empty decides it. Names are unique, ignoring case. aCaption is the display text of the column, see SourceColumnCaption. |
| `int DefineColumn(string aName, TsgcPivotDataType aType)` | `int` | Adds a column. Without a type, the first value that is not empty decides it. Names are unique, ignoring case. aCaption is the display text of the column, see SourceColumnCaption. |
| `int DefineColumn(string aName, TsgcPivotDataType aType, string aCaption)` | `int` | Adds a column. Without a type, the first value that is not empty decides it. Names are unique, ignoring case. aCaption is the display text of the column, see SourceColumnCaption. |
| `void Dispose()` | `void` | |
| `TsgcPivotSourceView DrillDown(int aRowItem, int aDataCol)` | [TsgcPivotSourceView](TsgcPivotSourceView.md) | The same rows as an IsgcUITable with every store column. The caller frees it, before the engine. It has no rows after the data changes. |
| `void EndLoad()` | `void` | A load bracket. aClear empties the store first. The engine recalculates once, at the outermost EndLoad. |
| `void EndUpdate()` | `void` | A layout bracket with one recalculation at EndUpdate. |
| `void ExpandAll(TsgcPivotAxisKind aAxis)` | `void` | Expands or collapses every member of pvxRows or pvxColumns. |
| `void ExpandLevel(TsgcPivotAxisKind aAxis, int aLevel)` | `void` | Expands or collapses every member of one level. |
| `void GetExpandState(TsgcPivotAxisKind aAxis, IList<string> aState)` | `void` | The explicit expanded state of an axis as a string list. Advanced edition. |
| `void GetMemberLabels(TsgcPivotField aField, IList<string> aList)` | `void` | The member labels a member filter of aField compares with, in display order, with BlankCaption last when a value is empty. |
| `void GetPrefilterFields(TsgcUIFilterFields aFields)` | `void` | Clears aFields (TsgcUIFilterFields) and fills it with one field per source column, then one float field per calculated field. The editor of the prefilter uses it. |
| `int GetSourceRows(int aRowItem, int aDataCol, out int[] aRows)` | `int` | The source rows behind a cell, in row order. aDataCol -1 takes every column, and a total takes every row below it. |
| `void LoadFromTable(IsgcUITable aTable)` | `void` | Loads every column and row of an IsgcUITable. |
| `void LoadLayoutFromFile(string aFileName)` | `void` | The layout as JSON. Advanced edition. See Layout persistence. |
| `void LoadLayoutFromString(string aJSON)` | `void` | The layout as JSON. Advanced edition. See Layout persistence. |
| `void Lock()` | `void` | Protect the snapshot while Result is read. |
| `string MemberLabelOf(TsgcPivotField aField, int aRow)` | `string` | |
| `void MoveField(TsgcPivotField aField, TsgcPivotArea aArea, int aIndex)` | `void` | Moves a field to another area or position. |
| `bool PrefilterActive()` | `bool` | PrefilterEnabled is True and the Prefilter has a condition. |
| `bool PrefilterRows(out int[] aRows)` | `bool` | The source rows that pass the prefilter, in order. False when the prefilter is not active, in server mode, or without rows. Do not call it while a calculation runs. In C# the parameter is `out int[]`. |
| `string PrefilterText()` | `string` | The Prefilter as readable text with the column captions, empty when there is none. |
| `void Recalculate()` | `void` | Recalculates now. |
| `Task<bool> RecalculateAsync()` | `Task<bool>` | Starts a background calculation and returns at once, cancelling and waiting for a running one first. It returns False only during destroy or when called from the worker thread. Advanced edition. See Async calculation. |
| `Task<bool> RecalculateAsync(CancellationToken aToken)` | `Task<bool>` | Starts a background calculation and returns at once, cancelling and waiting for a running one first. It returns False only during destroy or when called from the worker thread. Advanced edition. See Async calculation. |
| `void RemoveField(TsgcPivotField aField)` | `void` | Removes one field, or every field. |
| `void SaveLayoutToFile(string aFileName)` | `void` | The layout as JSON. Advanced edition. See Layout persistence. |
| `string SaveLayoutToString()` | `string` | The layout as JSON. Advanced edition. See Layout persistence. |
| `void SaveToCSV(Stream aStream)` | `void` | The current view, file or stream. See Export. |
| `void SaveToCSV(string aFileName)` | `void` | The current view, file or stream. See Export. |
| `void SaveToHTML(Stream aStream)` | `void` | The current view, file or stream. See Export. |
| `void SaveToHTML(string aFileName)` | `void` | The current view, file or stream. See Export. |
| `void SaveToJSON(Stream aStream)` | `void` | The current view, file or stream. See Export. |
| `void SaveToJSON(string aFileName)` | `void` | The current view, file or stream. See Export. |
| `void SaveToXLSX(Stream aStream, string aSheetName)` | `void` | The current view as an Excel workbook with the RowLayout of the engine. With aPivotTable True it writes a live Excel PivotTable with the source rows instead. Advanced edition. See Export to XLSX. |
| `void SaveToXLSX(Stream aStream, string aSheetName, bool aPivotTable)` | `void` | The current view as an Excel workbook with the RowLayout of the engine. With aPivotTable True it writes a live Excel PivotTable with the source rows instead. Advanced edition. See Export to XLSX. |
| `void SaveToXLSX(string aFileName, string aSheetName)` | `void` | The current view as an Excel workbook with the RowLayout of the engine. With aPivotTable True it writes a live Excel PivotTable with the source rows instead. Advanced edition. See Export to XLSX. |
| `void SaveToXLSX(string aFileName, string aSheetName, bool aPivotTable)` | `void` | The current view as an Excel workbook with the RowLayout of the engine. With aPivotTable True it writes a live Excel PivotTable with the source rows instead. Advanced edition. See Export to XLSX. |
| `void SetExpandState(TsgcPivotAxisKind aAxis, IList<string> aState)` | `void` | The explicit expanded state of an axis as a string list. Advanced edition. |
| `void SetExpanded(TsgcPivotAxisKind aAxis, int aItem, bool aValue)` | `void` | Changes one item of the current snapshot. The expanded state is kept per member path, so it survives a recalculation. See Expand and collapse. |
| `string SourceColumnCaption(int aIndex)` | `string` | The display text of a column: its ColumnCaptions entry, else the caption given when the column was defined, else the column name. |
| `int SourceColumnCount()` | `int` | The size of the store. |
| `string SourceColumnName(int aIndex)` | `string` | The name of a column. |
| `int SourceRowCount()` | `int` | The size of the store. |
| `object SourceValue(int aRow, int aCol)` | `object` | A stored value, Null when empty. |
| `void TableAddListener(TsgcUINotifyEvent aListener)` | `void` | |
| `int TableColCount()` | `int` | |
| `string TableColName(int aCol)` | `string` | |
| `void TableLock()` | `void` | |
| `void TableRemoveListener(TsgcUINotifyEvent aListener)` | `void` | |
| `int TableRowCount()` | `int` | |
| `string TableText(int aRow, int aCol)` | `string` | |
| `void TableUnlock()` | `void` | |
| `object TableValue(int aRow, int aCol)` | `object` | |
| `uint TableVersion()` | `uint` | |
| `void ToggleExpanded(TsgcPivotAxisKind aAxis, int aItem)` | `void` | Changes one item of the current snapshot. The expanded state is kept per member path, so it survives a recalculation. See Expand and collapse. |
| `void Unlock()` | `void` | Protect the snapshot while Result is read. |
| `bool WaitForCalculation(int millisecondsTimeout)` | `bool` | Waits for the running calculation to end, pumping CheckSynchronize on the main thread. Returns False on timeout. Advanced edition. |

