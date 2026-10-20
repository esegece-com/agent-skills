# TsgcReportJSONSource

unit: sgcReports_Data

Add `sgcReports_Data` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Properties

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `JSON: string` | `string` | `__property UnicodeString JSON;` |
| `FileName: string` | `string` | `__property UnicodeString FileName;` |
| `RecordsPath: string` | `string` | `__property UnicodeString RecordsPath;` |
| `Active: Boolean` | `Boolean` | `__property bool Active;` |
| `Eof: Boolean (read-only)` | `Boolean` | `__property bool Eof /* read-only */;` |
| `RecNo: Integer (read-only)` | `Integer` | `__property int RecNo /* read-only */;` |
| `RecordCount: Integer (read-only)` | `Integer` | `__property int RecordCount /* read-only */;` |
| `FieldCount: Integer (read-only)` | `Integer` | `__property int FieldCount /* read-only */;` |
| `FieldNames[Index: Integer]: string (read-only)` | `string` | `__property UnicodeString FieldNames[Index: Integer] /* read-only */;` |
| `SourceName: string` | `string` | `__property UnicodeString SourceName;` |
| `MasterSource: TsgcReportDataSource` | [TsgcReportDataSource](../types/TsgcReportDataSource.md) | `__property TsgcReportDataSource * MasterSource;` |
| `MasterFields: string` | `string` | `__property UnicodeString MasterFields;` |
| `DetailFields: string` | `string` | `__property UnicodeString DetailFields;` |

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
```

