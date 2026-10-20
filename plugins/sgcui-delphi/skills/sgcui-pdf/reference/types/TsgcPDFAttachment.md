# TsgcPDFAttachment

kind: class
unit: sgcPDF_Attachments

## Properties

| Delphi | Type |
| --- | --- |
| `Name: TsgcPDFWideString (read-only)` | `TsgcPDFWideString` |
| `Description: TsgcPDFWideString` | `TsgcPDFWideString` |
| `MimeType: TsgcPDFAnsiString` | `TsgcPDFAnsiString` |
| `Relationship: TsgcPDFAFRelationship` | [TsgcPDFAFRelationship](./TsgcPDFAFRelationship.md) |
| `CreationDate: TDateTime` | `TDateTime` |
| `ModDate: TDateTime` | `TDateTime` |
| `Size: Int64 (read-only)` | `Int64` |

## Methods

```pascal
procedure SetData(const AData: TBytes);
function GetBytes: TBytes;
function CheckSum: TBytes;
procedure SaveToStream(AStream: TStream);
procedure SaveToFile(const AFileName: string);
```

