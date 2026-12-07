# TsgcGridServerProvider

namespace: esegece.sgcGrid
assembly: esegece.sgcGrid

## Overview

The base class of the server mode providers, and TsgcGridServerProvider_Callback, the provider served by events. Both are in the unit sgcGrid_Server (no VCL or FMX dependency), Registered edition only (SGC_GRID_ADVANCED). For an SQL database see TsgcGridServerProvider_DataSet.

### TsgcGridServerQuery

The query snapshot of a request, built on the UI thread and never changed afterwards, so it can be read on any thread. Columns are addressed by their Columns index.

| Member | Description |
| --- | --- |
| Version | The query version (Data.ServerQueryVersion when it was built). |
| KeyField | The KeyField of the provider. |
| Sorts[i], SortCount | TsgcGridServerSort records (Col, FieldName, Descending): the grouped columns first, then the sort columns by SortIndex. KeyField is not listed; add it as the last sort key. |
| GroupCount | The first GroupCount Sorts are the grouped columns, one per group level. |
| Filters[i], FilterCount | TsgcGridServerColumnFilter records: Col, FieldName, DataType, ValuesMode, Values (the value list read back to the column DataType), Blanks, Condition1, Join and Condition2. A condition (TsgcGridServerCondition) has Operator, Value and ValueTo; a date period is resolved to the range [Value, ValueTo) of whole days. |
| FilterText, FindText | The filter row text and the find text, trimmed. |
| SearchCols[i], SearchColCount | The columns searched by FilterText and FindText: the visible text columns and the visible numeric columns (exact match). |
| Fields[i], DataTypes[i], FieldCount | The FieldName and the DataType of every column. |
| Signature | Identifies the rows and their order. Two snapshots with the same Signature return the same rows. |
| WithoutFilter(aCol) | A copy without the filter of the column aCol, for cascading filter values. The caller frees it. |

### TsgcGridServerRequest

| Member | Description |
| --- | --- |
| Query, First, Count | The snapshot, the first view row of the page and the rows asked. |
| AddRow(aKey, aValues) | Adds the next row: its key text and its values by Columns index of Query. |
| TotalCount, TotalExact | Optional: the total rows of the query when the source knows it (-1 by default). |
| Error | Set it to fail the page with this message. |
| Cancelled | The query changed or the grid went away: the rows are discarded. Complete must still be called. |
| Complete | Exactly once, from any thread, also when Cancelled. It frees the request. |

Return fewer rows than Count only at the end of the rows: a short page fixes the row count. A provider that raises from Fetch must not call Complete; the cache completes the request with the exception message as Error.

### TsgcGridServerGroupRequest

| Member | Description |
| --- | --- |
| Query, Level | The snapshot and the group level asked; its column is Query.Sorts[Level]. |
| ParentValues[i] | The members of the levels 0 to Level - 1 of the parent group, Null for the blank member. |
| SummaryCols[i], SummaryTypes[i], SummaryCount | The group summaries asked: Columns index and type. |
| Max | Groups asked at most: MaxGroups + 1. |
| AddGroup(aValue, aRowCount, aSummaries) | Adds the next group in display order: its member (Null for blank), its rows and one summary value per slot. |
| More, Error, Cancelled, Complete | More tells that further groups exist; Error, Cancelled and Complete work as in TsgcGridServerRequest. |

### TsgcGridServerProvider_Callback

A provider served by events, for a REST service, an own thread or an own connection. OnFetchRows and OnFetchGroups may complete the request at once or later from any thread. The other events run on the UI thread and answer at once.

| Event | Description |
| --- | --- |
| OnFetchRows(Sender, aRequest) | One page, see TsgcGridServerRequest. Not assigned: every page is empty. |
| OnGetRowCount(Sender, aQuery, var aCount, var aExact) | The row count of the query. aCount arrives -1 (unknown) and aExact True. |
| OnGetSummaries(Sender, aQuery, aCols, aTypes, var aValues) | The footer summaries, as GetSummaries. |
| OnGetFilterValues(Sender, aQuery, aCol, aList, var aMore) | The values of the filter popup, as GetFilterValues. |
| OnWriteRow(Sender, aKey, aFields, aValues, var aError, var aResult) | Writes an edit. aResult arrives True; set it to False and aError to refuse. Not assigned: read only. |
| OnInsertRow(Sender, var aKey, var aError, var aResult) | Inserts a row. Not assigned: read only. |
| OnDeleteRow(Sender, aKey, var aError, var aResult) | Deletes a row. Not assigned: read only. |
| OnFetchGroups(Sender, aRequest) | The groups of one level under one parent, see TsgcGridServerGroupRequest. Not assigned: the rows stay flat. |

## Properties

| Property | Type | Description |
| --- | --- | --- |
| `bool Active { get; set; }` | `bool` | Links the provider to the data of the grid: Data.ServerMode becomes True and the rows are asked from the provider. False by default. |
| `int CacheBlocks { get; set; }` | `int` | Blocks of PageSize rows kept in memory, 20 by default. The least recently used block goes first; a block on screen is never dropped. |
| `TsgcGridServerCountMode CountMode { get; set; }` | [TsgcGridServerCountMode](TsgcGridServerCountMode.md) | gscExact (default) asks GetRowCount once per query. gscEstimated grows the count while the pages come back full; a short page fixes the exact count. |
| `object Grid { get; set; }` | `object` | The grid to serve, a component that owns a TsgcGridData (TsgcVCLGrid, TsgcFMXGrid). See IsgcGridDataHost. |
| `TsgcGridData GridData { get; set; }` | [TsgcGridData](TsgcGridData.md) | A data to serve instead of a grid. Public; wins over Grid. |
| `string KeyField { get; set; }` | `string` | The field that identifies a row. Required: it is the last sort key of every page and the key of the writes. |
| `int MaxFilterValues { get; set; }` | `int` | Values listed in the filter popup of a column, 1000 by default. |
| `int MaxGroups { get; set; }` | `int` | Groups listed per parent group in server grouping, 5000 by default. The further groups are not listed and the text of the parent group ends with an ellipsis. |
| `TsgcGridServerErrorEvent OnFetchError { get; set; }` | [TsgcGridServerErrorEvent](TsgcGridServerErrorEvent.md) | A page, a group list, the count or the summaries failed. Raised on the UI thread with the message; Data.ServerRefresh retries. |
| `int PageSize { get; set; }` | `int` | Rows per request, 100 by default. |
| `int PrefetchBlocks { get; set; }` | `int` | Blocks read ahead on each side of the visible rows, in the scroll direction first, 1 by default. |
| `int Timeout { get; set; }` | `int` | Milliseconds of a blocking wait for a page (exports, print, copy), 30000 by default. |

## Methods

| Method | Returns | Description |
| --- | --- | --- |
| `void Dispose()` | `void` | |

