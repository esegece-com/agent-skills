# TsgcPDFFormField

kind: class
unit: sgcPDF_Forms

## Properties

| Delphi | Type |
| --- | --- |
| `FieldName: TsgcPDFAnsiString (read-only)` | `TsgcPDFAnsiString` |
| `FullName: TsgcPDFAnsiString (read-only)` | `TsgcPDFAnsiString` |
| `FieldType: TsgcPDFFieldType (read-only)` | [TsgcPDFFieldType](./TsgcPDFFieldType.md) |
| `Value: TsgcPDFWideString` | `TsgcPDFWideString` |
| `DefaultValue: TsgcPDFWideString` | `TsgcPDFWideString` |
| `Rect: TsgcPDFRect` | [TsgcPDFRect](./TsgcPDFRect.md) |
| `PageIndex: Integer` | `Integer` |
| `Flags: Integer` | `Integer` |
| `ReadOnly: Boolean` | `Boolean` |
| `Required: Boolean` | `Boolean` |
| `MaxLen: Integer` | `Integer` |
| `Options: TStringList (read-only)` | `TStringList` |
| `FontName: TsgcPDFAnsiString` | `TsgcPDFAnsiString` |
| `FontSize: Double` | `Double` |
| `Alignment: Integer` | `Integer` |
| `ExportValue: TsgcPDFAnsiString` | `TsgcPDFAnsiString` |
| `IsChecked: Boolean` | `Boolean` |
| `Children: TObjectList (read-only)` | [TObjectList](./TObjectList.md) |
| `Flatten: Boolean` | `Boolean` |
| `Flattened: Boolean (read-only)` | `Boolean` |

## Methods

```pascal
procedure SetValue(const AValue: TsgcPDFWideString);
function GetValue: TsgcPDFWideString;
procedure SetValues(const AValues: array of TsgcPDFWideString);
function ValueCount: Integer;
function GetValues(AIndex: Integer): TsgcPDFWideString;
procedure SetChecked(AChecked: Boolean);
function GetChecked: Boolean;
function GetSelectedIndex: Integer;
procedure SetSelectedIndex(AIndex: Integer);
function CreateFieldDictionary(APageRef: Integer): TsgcPDFDictionary;
function CreateAppearanceStream: TsgcPDFStream;
function GetFlattenContent: TsgcPDFAnsiString;
```

