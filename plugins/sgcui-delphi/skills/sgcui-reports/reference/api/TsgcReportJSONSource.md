# TsgcReportJSONSource

unit: sgcReports_Data

Add `sgcReports_Data` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Overview

**Unit:** sgcReports_Data

Data source that reads records from a JSON array of objects, given as a string, a file name or a stream. Descends from `TsgcReportDataSource`, so it also supports `MasterSource`, `MasterFields` and `DetailFields`.

### Example

sales.json, an array under "sales":

```pascal
{"sales": [
  {"region": "North", "customer": "Acme", "amount": 1200.50},
  {"region": "North", "customer": "Globex", "amount": 340.00}
]}
```

```pascal
srcSales := TsgcReportJSONSource.Create(Self);
srcSales.SourceName := 'Sales';
srcSales.FileName := 'sales.json';
srcSales.RecordsPath := 'sales';
sgcEngine.AddDataSource(srcSales);
```

See How to: a grouped report with totals.

## Properties

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `JSON: string` | `string` | `__property UnicodeString JSON;` | The JSON text, when set directly. |
| `FileName: string` | `string` | `__property UnicodeString FileName;` | A file to read the JSON from. |
| `RecordsPath: string` | `string` | `__property UnicodeString RecordsPath;` | Dotted path to the records array; empty when the JSON root itself is the array. |
| `Active: Boolean` | `Boolean` | `__property bool Active;` |  |
| `Buffered: Boolean (read-only)` | `Boolean` | `__property bool Buffered /* read-only */;` |  |
| `Eof: Boolean (read-only)` | `Boolean` | `__property bool Eof /* read-only */;` |  |
| `RecNo: Integer (read-only)` | `Integer` | `__property int RecNo /* read-only */;` |  |
| `RecordCount: Integer (read-only)` | `Integer` | `__property int RecordCount /* read-only */;` |  |
| `FieldCount: Integer (read-only)` | `Integer` | `__property int FieldCount /* read-only */;` |  |
| `FieldNames[Index: Integer]: string (read-only)` | `string` | `__property UnicodeString FieldNames[Index: Integer] /* read-only */;` |  |
| `SourceName: string` | `string` | `__property UnicodeString SourceName;` |  |
| `MasterSource: TsgcReportDataSource` | [TsgcReportDataSource](../types/TsgcReportDataSource.md) | `__property TsgcReportDataSource * MasterSource;` |  |
| `MasterFields: string` | `string` | `__property UnicodeString MasterFields;` |  |
| `DetailFields: string` | `string` | `__property UnicodeString DetailFields;` |  |

## Methods

Delphi

```pascal
procedure LoadFromStream(aStream: TStream);
procedure Open;
procedure Close;
procedure First;
procedure Next;
function FieldExists(const aName: string): Boolean;
function GetFieldValue(const aName: string): Variant;
function BindParameter(const aName: string; const aValue: Variant): Boolean;
function BufferRecords: Integer;
procedure SetBufferOrder(const aOrder: array of Integer);
procedure ClearBuffer;
```

C++Builder

```cpp
void __fastcall LoadFromStream(TStream * aStream);
void __fastcall Open();
void __fastcall Close();
void __fastcall First();
void __fastcall Next();
bool __fastcall FieldExists(const UnicodeString aName);
System::Variant __fastcall GetFieldValue(const UnicodeString aName);
bool __fastcall BindParameter(const UnicodeString aName, const System::Variant &aValue);
int __fastcall BufferRecords();
void __fastcall SetBufferOrder(const int *aOrder, const NativeInt aOrder_High);
void __fastcall ClearBuffer();
```

| Methods | Description |
| --- | --- |
| `LoadFromStream` | Parses UTF-8 JSON from the stream now; replaces JSON and FileName until either changes. |

## Method details

### LoadFromStream

Parses UTF-8 JSON from the stream now; replaces JSON and FileName until either changes.

```pascal
procedure LoadFromStream(aStream: TStream);
```

```cpp
void __fastcall LoadFromStream(TStream * aStream);
```

