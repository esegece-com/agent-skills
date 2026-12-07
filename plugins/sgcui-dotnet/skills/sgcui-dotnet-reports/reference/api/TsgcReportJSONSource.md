# TsgcReportJSONSource

namespace: esegece.sgcReports
assembly: esegece.sgcReports
host: none (model, shared by every host)
delphi: TsgcReportJSONSource (unit sgcReports_Data)

Add `using esegece.sgcReports;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Overview

**Unit:** sgcReports_Data

Data source that reads records from a JSON array of objects, given as a string, a file name or a stream. Descends from `TsgcReportDataSource`, so it also supports `MasterSource`, `MasterFields` and `DetailFields`.

## Properties

| Property | Type | Description |
| --- | --- | --- |
| `bool Active { get; set; }` | `bool` | |
| `bool Buffered { get; }` | `bool` | |
| `string DetailFields { get; set; }` | `string` | |
| `bool Eof { get; }` | `bool` | |
| `int FieldCount { get; }` | `int` | |
| `string FileName { get; set; }` | `string` | A file to read the JSON from. |
| `string JSON { get; set; }` | `string` | The JSON text, when set directly. |
| `string MasterFields { get; set; }` | `string` | |
| `TsgcReportDataSource MasterSource { get; set; }` | [TsgcReportDataSource](../types/TsgcReportDataSource.md) | |
| `string Name { get; set; }` | `string` | |
| `Component Owner { get; }` | `Component` | |
| `int RecNo { get; }` | `int` | |
| `int RecordCount { get; }` | `int` | |
| `string RecordsPath { get; set; }` | `string` | Dotted path to the records array; empty when the JSON root itself is the array. |
| `string SourceName { get; set; }` | `string` | |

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
| `void LoadFromStream(Stream aStream)` | `void` | Parses UTF-8 JSON from the stream now; replaces JSON and FileName until either changes. |
| `void Next()` | `void` | |
| `void Open()` | `void` | |
| `void SetBufferOrder(int[] aOrder)` | `void` | |

