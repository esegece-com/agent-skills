# TsgcReportEventSource

namespace: esegece.sgcReports
assembly: esegece.sgcReports
host: none (model, shared by every host)
delphi: TsgcReportEventSource (unit sgcReports_Data)

Add `using esegece.sgcReports;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Properties

| Property | Type |
| --- | --- |
| `bool Active { get; set; }` | `bool` |
| `string DetailFields { get; set; }` | `string` |
| `bool Eof { get; }` | `bool` |
| `int FieldCount { get; }` | `int` |
| `TsgcStringList FieldNames { get; set; }` | [TsgcStringList](../types/TsgcStringList.md) |
| `string MasterFields { get; set; }` | `string` |
| `TsgcReportDataSource MasterSource { get; set; }` | [TsgcReportDataSource](../types/TsgcReportDataSource.md) |
| `string Name { get; set; }` | `string` |
| `TsgcReportEofEvent OnEof { get; set; }` | [TsgcReportEofEvent](../types/TsgcReportEofEvent.md) |
| `TNotifyEvent OnFirst { get; set; }` | [TNotifyEvent](../types/TNotifyEvent.md) |
| `TsgcReportGetValueEvent OnGetValue { get; set; }` | [TsgcReportGetValueEvent](../types/TsgcReportGetValueEvent.md) |
| `TNotifyEvent OnNext { get; set; }` | [TNotifyEvent](../types/TNotifyEvent.md) |
| `Component Owner { get; }` | `Component` |
| `int RecNo { get; }` | `int` |
| `int RecordCount { get; }` | `int` |
| `string SourceName { get; set; }` | `string` |

## Methods

| Method | Returns |
| --- | --- |
| `void Close()` | `void` |
| `bool FieldExists(string aName)` | `bool` |
| `string FieldNames(int Index)` | `string` |
| `void First()` | `void` |
| `object GetFieldValue(string aName)` | `object` |
| `void Next()` | `void` |
| `void Open()` | `void` |

