# TsgcPDFArray

kind: class
unit: sgcPDF_Types

## Properties

| Delphi | Type |
| --- | --- |
| `Count: Integer (read-only)` | `Integer` |

## Methods

```pascal
procedure Add(AObj: TsgcPDFObject);
function Get(AIndex: Integer): TsgcPDFObject;
procedure Delete(AIndex: Integer);
function GetString(AIndex: Integer): TsgcPDFAnsiString;
function GetInteger(AIndex: Integer): Int64;
function GetReal(AIndex: Integer): Double;
function GetNumber(AIndex: Integer): Double;
```

