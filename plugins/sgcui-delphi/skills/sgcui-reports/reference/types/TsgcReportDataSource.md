# TsgcReportDataSource

kind: class
unit: sgcReports_Data

## Properties

| Delphi | Type |
| --- | --- |
| `Active: Boolean` | `Boolean` |
| `Buffered: Boolean (read-only)` | `Boolean` |
| `Eof: Boolean (read-only)` | `Boolean` |
| `RecNo: Integer (read-only)` | `Integer` |
| `RecordCount: Integer (read-only)` | `Integer` |
| `FieldCount: Integer (read-only)` | `Integer` |
| `FieldNames[Index: Integer]: string (read-only)` | `string` |
| `SourceName: string` | `string` |
| `MasterSource: TsgcReportDataSource` | [TsgcReportDataSource](./TsgcReportDataSource.md) |
| `MasterFields: string` | `string` |
| `DetailFields: string` | `string` |

## Methods

```pascal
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

