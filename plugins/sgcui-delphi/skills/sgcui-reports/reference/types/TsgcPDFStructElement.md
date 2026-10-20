# TsgcPDFStructElement

kind: class
unit: sgcPDF_Tagged

## Properties

| Delphi | Type |
| --- | --- |
| `Parent: TsgcPDFStructElement (read-only)` | [TsgcPDFStructElement](./TsgcPDFStructElement.md) |
| `StructType: TsgcPDFStructType (read-only)` | [TsgcPDFStructType](./TsgcPDFStructType.md) |
| `TypeName: TsgcPDFAnsiString (read-only)` | `TsgcPDFAnsiString` |
| `ElementCount: Integer (read-only)` | `Integer` |
| `Elements[AIndex: Integer]: TsgcPDFStructElement (read-only)` | [TsgcPDFStructElement](./TsgcPDFStructElement.md) |
| `Title: TsgcPDFWideString` | `TsgcPDFWideString` |
| `Alt: TsgcPDFWideString` | `TsgcPDFWideString` |
| `ActualText: TsgcPDFWideString` | `TsgcPDFWideString` |
| `Expansion: TsgcPDFWideString` | `TsgcPDFWideString` |
| `Lang: TsgcPDFAnsiString` | `TsgcPDFAnsiString` |
| `ID: TsgcPDFAnsiString` | `TsgcPDFAnsiString` |
| `Scope: TsgcPDFTableScope` | [TsgcPDFTableScope](./TsgcPDFTableScope.md) |
| `RowSpan: Integer` | `Integer` |
| `ColSpan: Integer` | `Integer` |
| `Headers: TStringList (read-only)` | `TStringList` |
| `ListNumbering: TsgcPDFAnsiString` | `TsgcPDFAnsiString` |

## Methods

```pascal
procedure AddAnnotation(AAnnotation: TObject);
procedure SetBBox(ALeft, ABottom, ARight, ATop: Double);
```

