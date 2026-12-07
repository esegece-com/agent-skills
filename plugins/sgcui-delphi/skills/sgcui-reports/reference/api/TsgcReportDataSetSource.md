# TsgcReportDataSetSource

unit: sgcReports_Data

Add `sgcReports_Data` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Overview

**Unit:** sgcReports_Data

Data source that reads records from any `TDataSet` (`TClientDataSet`, FireDAC, dbExpress, and so on). Descends from `TsgcReportDataSource`, which supplies the common `MasterSource`, `MasterFields` and `DetailFields` master-detail properties, see Data sources.

### Example

```pascal
srcInvoices := TsgcReportDataSetSource.Create(Self);
srcInvoices.SourceName := 'Invoices';
srcInvoices.DataSet := cdsInvoices;

srcLines := TsgcReportDataSetSource.Create(Self);
srcLines.SourceName := 'Lines';
srcLines.DataSet := cdsLines;
srcLines.MasterSource := srcInvoices;
srcLines.MasterFields := 'Number';
srcLines.DetailFields := 'Invoice';
```

See How to: invoice with master-detail data for the complete report that uses this pair of sources.

The binding is done by `BindParameter(const aName: string; const aValue: Variant): Boolean`, a virtual method of `TsgcReportDataSource` that returns False in the base class and True here when a parameter of the data set got the value. Multi value parameters are not bound, because an SQL parameter takes one value. See How To: Filter a Report with Parameters for a FireDAC query filtered by a date range.

## Properties

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `DataSet: TDataSet` | `TDataSet` | `__property TDataSet * DataSet;` | The dataset to read. Left unopened, it is opened and closed by the source around a run; already open, its state and position are restored afterward. |
| `BindParameters: Boolean` | `Boolean` | `__property bool BindParameters;` | True (default): before the report runs, the engine gives the value of every single value report parameter to the item of the same name in the `Params` collection of DataSet (else its `Parameters` collection), ignoring case and a leading `:`. A closed data set only gets the values; an open data set whose value changes is closed and opened again. False leaves the parameters of the data set unchanged. See Report parameters. |
| `Active: Boolean` | `Boolean` | `__property bool Active;` |  |
| `Buffered: Boolean (read-only)` | `Boolean` | `__property bool Buffered /* read-only */;` |  |
| `Eof: Boolean (read-only)` | `Boolean` | `__property bool Eof /* read-only */;` |  |
| `RecNo: Integer (read-only)` | `Integer` | `__property int RecNo /* read-only */;` |  |
| `RecordCount: Integer (read-only)` | `Integer` | `__property int RecordCount /* read-only */;` |  |
| `FieldCount: Integer (read-only)` | `Integer` | `__property int FieldCount /* read-only */;` |  |
| `FieldNames[Index: Integer]: string (read-only)` | `string` | `__property UnicodeString FieldNames[Index: Integer] /* read-only */;` |  |
| `SourceName: string` | `string` | `__property UnicodeString SourceName;` | Inherited. The name band expressions use as Source.Field; independent of the component's Name. |
| `MasterSource: TsgcReportDataSource` | [TsgcReportDataSource](../types/TsgcReportDataSource.md) | `__property TsgcReportDataSource * MasterSource;` | Inherited. The master source this one is a detail of. |
| `MasterFields: string` | `string` | `__property UnicodeString MasterFields;` | Inherited. Semicolon separated master field names. |
| `DetailFields: string` | `string` | `__property UnicodeString DetailFields;` | Inherited. Semicolon separated detail field names, same count as MasterFields. |

## Methods

Delphi

```pascal
function BindParameter(const aName: string; const aValue: Variant): Boolean;
procedure Open;
procedure Close;
procedure First;
procedure Next;
function FieldExists(const aName: string): Boolean;
function GetFieldValue(const aName: string): Variant;
function BufferRecords: Integer;
procedure SetBufferOrder(const aOrder: array of Integer);
procedure ClearBuffer;
```

C++Builder

```cpp
bool __fastcall BindParameter(const UnicodeString aName, const System::Variant &aValue);
void __fastcall Open();
void __fastcall Close();
void __fastcall First();
void __fastcall Next();
bool __fastcall FieldExists(const UnicodeString aName);
System::Variant __fastcall GetFieldValue(const UnicodeString aName);
int __fastcall BufferRecords();
void __fastcall SetBufferOrder(const int *aOrder, const NativeInt aOrder_High);
void __fastcall ClearBuffer();
```

