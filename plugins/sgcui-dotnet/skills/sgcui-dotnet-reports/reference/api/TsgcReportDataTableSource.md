# TsgcReportDataTableSource

namespace: esegece.sgcReports
assembly: esegece.sgcReports
host: none (model, shared by every host)
delphi: TsgcReportDataSetSource (unit sgcReports_Data)

Add `using esegece.sgcReports;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Overview

**Unit:** sgcReports_Data

Data source that reads records from any `TDataSet` (`TClientDataSet`, FireDAC, dbExpress, and so on). Descends from `TsgcReportDataSource`, which supplies the common `MasterSource`, `MasterFields` and `DetailFields` master-detail properties, see Data sources.

## Properties

| Property | Type | Description |
| --- | --- | --- |
| `bool Active { get; set; }` | `bool` | |
| `bool Buffered { get; }` | `bool` | |
| `DataTable DataTable { get; set; }` | `DataTable` | |
| `DataView DataView { get; set; }` | `DataView` | |
| `string DetailFields { get; set; }` | `string` | Inherited. Semicolon separated detail field names, same count as MasterFields. |
| `bool Eof { get; }` | `bool` | |
| `int FieldCount { get; }` | `int` | |
| `string MasterFields { get; set; }` | `string` | Inherited. Semicolon separated master field names. |
| `TsgcReportDataSource MasterSource { get; set; }` | [TsgcReportDataSource](../types/TsgcReportDataSource.md) | Inherited. The master source this one is a detail of. |
| `string Name { get; set; }` | `string` | |
| `Component Owner { get; }` | `Component` | |
| `int RecNo { get; }` | `int` | |
| `int RecordCount { get; }` | `int` | |
| `string SourceName { get; set; }` | `string` | Inherited. The name band expressions use as Source.Field; independent of the component's Name. |

## Methods

| Method | Returns | Description |
| --- | --- | --- |
| `bool BindParameter(string aName, object aValue)` | `bool` | |
| `int BufferRecords()` | `int` | |
| `void ClearBuffer()` | `void` | |
| `void Close()` | `void` | |
| `bool FieldExists(string aName)` | `bool` | |
| `string FieldNames(int Index)` | `string` | |
| `void First()` | `void` | |
| `object GetFieldValue(string aName)` | `object` | |
| `void Next()` | `void` | |
| `void Open()` | `void` | |
| `void SetBufferOrder(int[] aOrder)` | `void` | |

