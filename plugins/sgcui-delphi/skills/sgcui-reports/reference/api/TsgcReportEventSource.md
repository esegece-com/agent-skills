# TsgcReportEventSource

unit: sgcReports_Data

Add `sgcReports_Data` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Overview

**Unit:** sgcReports_Data

Data source driven entirely by events, for records that have no `TDataSet` or JSON form, for example a paged REST response fetched on demand. Without an `OnEof` handler the source has no records.

### Example

`OnFirst`, `OnNext`, `OnEof` and `OnGetValue` are method pointer events (declared `of object`), so they take named methods of a form or a class, not anonymous procedures. This example uses two fields, `FIndex` and `FRows`, declared on the enclosing form together with the four handler methods below.

```pascal
procedure TForm1.DoFirst(Sender: TObject);
begin
  FIndex := -1;
end;

procedure TForm1.DoNext(Sender: TObject);
begin
  Inc(FIndex);
end;

procedure TForm1.DoEof(Sender: TObject; var aEof: Boolean);
begin
  aEof := FIndex >= High(FRows);
end;

procedure TForm1.DoGetValue(Sender: TObject; const aFieldName: string;
  var aValue: Variant);
begin
  if aFieldName = 'region' then aValue := FRows[FIndex][0]
  else if aFieldName = 'amount' then aValue := StrToFloat(FRows[FIndex][1]);
end;

procedure TForm1.SetupEventSource;
begin
  FRows[0] := ['North', '1200.5'];
  FRows[1] := ['South', '340'];
  FIndex := -1;

  srcEvt.FieldNames.CommaText := 'region,amount';
  srcEvt.OnFirst := DoFirst;
  srcEvt.OnNext := DoNext;
  srcEvt.OnEof := DoEof;
  srcEvt.OnGetValue := DoGetValue;
end;
```

`FRows` is declared as `array [0..1] of TArray<string>`. This pattern works on every supported Delphi version, Delphi 7 through Delphi 13, since it assigns ordinary method pointers rather than anonymous methods.

## Properties

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `FieldNames: TStrings` | `TStrings` | `__property TStrings * FieldNames;` | The field names this source exposes, since there is no dataset or JSON object to discover them from. |
| `Active: Boolean` | `Boolean` | `__property bool Active;` |  |
| `Buffered: Boolean (read-only)` | `Boolean` | `__property bool Buffered /* read-only */;` |  |
| `Eof: Boolean (read-only)` | `Boolean` | `__property bool Eof /* read-only */;` |  |
| `RecNo: Integer (read-only)` | `Integer` | `__property int RecNo /* read-only */;` |  |
| `RecordCount: Integer (read-only)` | `Integer` | `__property int RecordCount /* read-only */;` |  |
| `FieldCount: Integer (read-only)` | `Integer` | `__property int FieldCount /* read-only */;` |  |
| `SourceName: string` | `string` | `__property UnicodeString SourceName;` |  |
| `MasterSource: TsgcReportDataSource` | [TsgcReportDataSource](../types/TsgcReportDataSource.md) | `__property TsgcReportDataSource * MasterSource;` |  |
| `MasterFields: string` | `string` | `__property UnicodeString MasterFields;` |  |
| `DetailFields: string` | `string` | `__property UnicodeString DetailFields;` |  |

## Events

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `OnFirst: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnFirst;` | Fired to reset iteration to the first record. |
| `OnNext: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnNext;` | Fired to advance to the next record. |
| `OnEof: TsgcReportEofEvent` | [TsgcReportEofEvent](../types/TsgcReportEofEvent.md) | `__property TsgcReportEofEvent OnEof;` | `procedure(Sender: TObject; var aEof: Boolean) of object`. Set aEof to True when there are no more records. |
| `OnGetValue: TsgcReportGetValueEvent` | [TsgcReportGetValueEvent](../types/TsgcReportGetValueEvent.md) | `__property TsgcReportGetValueEvent OnGetValue;` | `procedure(Sender: TObject; const aFieldName: string; var aValue: Variant) of object`. Returns the value of one field of the current record. |

## Methods

Delphi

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

C++Builder

```cpp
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

