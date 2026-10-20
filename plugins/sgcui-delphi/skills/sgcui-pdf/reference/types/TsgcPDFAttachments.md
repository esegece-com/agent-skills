# TsgcPDFAttachments

kind: class
unit: sgcPDF_Attachments

## Properties

| Delphi | Type |
| --- | --- |
| `Count: Integer (read-only)` | `Integer` |
| `Items[AIndex: Integer]: TsgcPDFAttachment (read-only)` | [TsgcPDFAttachment](./TsgcPDFAttachment.md) |
| `PDFALevel: TsgcPDFALevel` | [TsgcPDFALevel](./TsgcPDFALevel.md) |
| `PDFACompliantFiles: Boolean` | `Boolean` |
| `ShowAttachmentsPanel: Boolean` | `Boolean` |
| `FacturX: Boolean (read-only)` | `Boolean` |
| `FacturXProfile: TsgcPDFFacturXProfile (read-only)` | [TsgcPDFFacturXProfile](./TsgcPDFFacturXProfile.md) |
| `FacturXFileName: TsgcPDFWideString (read-only)` | `TsgcPDFWideString` |

## Events

| Delphi | Type |
| --- | --- |
| `OnPDFA3Required: TNotifyEvent` | `TNotifyEvent` |

## Methods

```pascal
function AddFromBytes(const AName: TsgcPDFWideString; const AData: TBytes; const AMimeType: TsgcPDFAnsiString = ''; const ADescription: TsgcPDFWideString = ''; ARelationship: TsgcPDFAFRelationship = afrUnspecified): TsgcPDFAttachment;
function AddFromStream(const AName: TsgcPDFWideString; AStream: TStream; const AMimeType: TsgcPDFAnsiString = ''; const ADescription: TsgcPDFWideString = ''; ARelationship: TsgcPDFAFRelationship = afrUnspecified): TsgcPDFAttachment;
function AddFromFile(const AFileName: string; const AMimeType: TsgcPDFAnsiString = ''; const ADescription: TsgcPDFWideString = ''; ARelationship: TsgcPDFAFRelationship = afrUnspecified): TsgcPDFAttachment;
function AddFacturX(const AXML: TBytes; AProfile: TsgcPDFFacturXProfile; const AFileName: TsgcPDFWideString = ''; const AVersion: TsgcPDFAnsiString = '1.0'): TsgcPDFAttachment;
procedure Delete(AIndex: Integer);
procedure Clear;
function IndexOf(const AName: TsgcPDFWideString): Integer;
procedure CheckPDFALevel(ALevel: TsgcPDFALevel);
procedure LoadFromParser(AParser: TsgcPDFParser; ACatalog: TsgcPDFDictionary);
procedure WriteToWriter(AWriter: TsgcPDFWriter; ACatalog: TsgcPDFDictionary);
function GetXMPExtension: TsgcPDFAnsiString;
```

