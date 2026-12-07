# TsgcReportEventSource

namespace: esegece.sgcReports
assembly: esegece.sgcReports
host: none (model, shared by every host)
delphi: TsgcReportEventSource (unit sgcReports_Data)

Add `using esegece.sgcReports;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Overview

**Unit:** sgcReports_Data

Data source driven entirely by events, for records that have no `TDataSet` or JSON form, for example a paged REST response fetched on demand. Without an `OnEof` handler the source has no records.

## Properties

| Property | Type | Description |
| --- | --- | --- |
| `bool Active { get; set; }` | `bool` | |
| `bool Buffered { get; }` | `bool` | |
| `string DetailFields { get; set; }` | `string` | |
| `bool Eof { get; }` | `bool` | |
| `int FieldCount { get; }` | `int` | |
| `TsgcStringList FieldNames { get; set; }` | [TsgcStringList](../types/TsgcStringList.md) | The field names this source exposes, since there is no dataset or JSON object to discover them from. |
| `string MasterFields { get; set; }` | `string` | |
| `TsgcReportDataSource MasterSource { get; set; }` | [TsgcReportDataSource](../types/TsgcReportDataSource.md) | |
| `string Name { get; set; }` | `string` | |
| `TsgcReportEofEvent OnEof { get; set; }` | [TsgcReportEofEvent](../types/TsgcReportEofEvent.md) | `procedure(Sender: TObject; var aEof: Boolean) of object`. Set aEof to True when there are no more records. |
| `TNotifyEvent OnFirst { get; set; }` | [TNotifyEvent](../types/TNotifyEvent.md) | Fired to reset iteration to the first record. |
| `TsgcReportGetValueEvent OnGetValue { get; set; }` | [TsgcReportGetValueEvent](../types/TsgcReportGetValueEvent.md) | `procedure(Sender: TObject; const aFieldName: string; var aValue: Variant) of object`. Returns the value of one field of the current record. |
| `TNotifyEvent OnNext { get; set; }` | [TNotifyEvent](../types/TNotifyEvent.md) | Fired to advance to the next record. |
| `Component Owner { get; }` | `Component` | |
| `int RecNo { get; }` | `int` | |
| `int RecordCount { get; }` | `int` | |
| `string SourceName { get; set; }` | `string` | |

## Methods

| Method | Returns | Description |
| --- | --- | --- |
| `bool BindParameter(string aName, object aValue)` | `bool` | |
| `int BufferRecords()` | `int` | |
| `void ClearBuffer()` | `void` | |
| `void Close()` | `void` | |
| `bool FieldExists(string aName)` | `bool` | |
| `string FieldNames(int Index)` | `string` | The field names this source exposes, since there is no dataset or JSON object to discover them from. |
| `void First()` | `void` | |
| `object GetFieldValue(string aName)` | `object` | |
| `void Next()` | `void` | |
| `void Open()` | `void` | |
| `void SetBufferOrder(int[] aOrder)` | `void` | |

