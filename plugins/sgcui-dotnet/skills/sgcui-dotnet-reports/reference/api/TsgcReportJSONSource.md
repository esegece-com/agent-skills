# TsgcReportJSONSource

namespace: esegece.sgcReports
assembly: esegece.sgcReports
host: none (model, shared by every host)
delphi: TsgcReportJSONSource (unit sgcReports_Data)

Add `using esegece.sgcReports;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Properties

| Property | Type |
| --- | --- |
| `bool Active { get; set; }` | `bool` |
| `string DetailFields { get; set; }` | `string` |
| `bool Eof { get; }` | `bool` |
| `int FieldCount { get; }` | `int` |
| `string FileName { get; set; }` | `string` |
| `string JSON { get; set; }` | `string` |
| `string MasterFields { get; set; }` | `string` |
| `TsgcReportDataSource MasterSource { get; set; }` | [TsgcReportDataSource](../types/TsgcReportDataSource.md) |
| `string Name { get; set; }` | `string` |
| `Component Owner { get; }` | `Component` |
| `int RecNo { get; }` | `int` |
| `int RecordCount { get; }` | `int` |
| `string RecordsPath { get; set; }` | `string` |
| `string SourceName { get; set; }` | `string` |

## Methods

| Method | Returns |
| --- | --- |
| `void Close()` | `void` |
| `bool FieldExists(string aName)` | `bool` |
| `string FieldNames(int Index)` | `string` |
| `void First()` | `void` |
| `object GetFieldValue(string aName)` | `object` |
| `void LoadFromStream(Stream aStream)` | `void` |
| `void Next()` | `void` |
| `void Open()` | `void` |

