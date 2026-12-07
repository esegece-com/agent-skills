# TsgcPDFDocumentInfo

kind: class
unit: sgcPDF_Document

## Properties

| Delphi | Type |
| --- | --- |
| `Title: TsgcPDFAnsiString` | `TsgcPDFAnsiString` |
| `Author: TsgcPDFAnsiString` | `TsgcPDFAnsiString` |
| `Subject: TsgcPDFAnsiString` | `TsgcPDFAnsiString` |
| `Keywords: TsgcPDFAnsiString` | `TsgcPDFAnsiString` |
| `Creator: TsgcPDFAnsiString` | `TsgcPDFAnsiString` |
| `Producer: TsgcPDFAnsiString` | `TsgcPDFAnsiString` |
| `CustomProperties[const AName: TsgcPDFAnsiString]: TsgcPDFAnsiString` | `TsgcPDFAnsiString` |

## Methods

```pascal
function CustomPropertyCount: Integer;
function GetCustomPropertyName(AIndex: Integer): TsgcPDFAnsiString;
function GetCustomProperty(const AName: TsgcPDFAnsiString): TsgcPDFAnsiString;
procedure SetCustomProperty(const AName, AValue: TsgcPDFAnsiString);
function HasCustomProperty(const AName: TsgcPDFAnsiString): Boolean;
procedure DeleteCustomProperty(const AName: TsgcPDFAnsiString);
procedure ClearCustomProperties;
```

