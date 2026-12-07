# TsgcReportDataSource

namespace: esegece.sgcReports
assembly: esegece.sgcReports

## Properties

| Property | Type |
| --- | --- |
| `bool Active { get; set; }` | `bool` |
| `bool Buffered { get; }` | `bool` |
| `string DetailFields { get; set; }` | `string` |
| `bool Eof { get; }` | `bool` |
| `int FieldCount { get; }` | `int` |
| `string MasterFields { get; set; }` | `string` |
| `TsgcReportDataSource MasterSource { get; set; }` | [TsgcReportDataSource](TsgcReportDataSource.md) |
| `string Name { get; set; }` | `string` |
| `Component Owner { get; }` | `Component` |
| `int RecNo { get; }` | `int` |
| `int RecordCount { get; }` | `int` |
| `string SourceName { get; set; }` | `string` |

## Methods

| Method | Returns |
| --- | --- |
| `bool BindParameter(string aName, object aValue)` | `bool` |
| `int BufferRecords()` | `int` |
| `void ClearBuffer()` | `void` |
| `void Close()` | `void` |
| `bool FieldExists(string aName)` | `bool` |
| `string FieldNames(int Index)` | `string` |
| `void First()` | `void` |
| `object GetFieldValue(string aName)` | `object` |
| `void Next()` | `void` |
| `void Open()` | `void` |
| `void SetBufferOrder(int[] aOrder)` | `void` |

