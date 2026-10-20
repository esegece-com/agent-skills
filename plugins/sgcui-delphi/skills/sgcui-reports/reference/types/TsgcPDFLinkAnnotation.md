# TsgcPDFLinkAnnotation

kind: class
unit: sgcPDF_Annotations

## Properties

| Delphi | Type |
| --- | --- |
| `DestPage: Integer (read-only)` | `Integer` |
| `DestPageRef: Integer` | `Integer` |
| `AnnotType: TsgcPDFAnnotationType (read-only)` | [TsgcPDFAnnotationType](./TsgcPDFAnnotationType.md) |
| `Rect: TsgcPDFRect` | [TsgcPDFRect](./TsgcPDFRect.md) |
| `Contents: TsgcPDFWideString` | `TsgcPDFWideString` |
| `Author: TsgcPDFWideString` | `TsgcPDFWideString` |
| `Opacity: Double` | `Double` |
| `PageIndex: Integer` | `Integer` |
| `Flags: Integer` | `Integer` |
| `ModDate: TDateTime` | `TDateTime` |
| `CreationDate: TDateTime` | `TDateTime` |
| `CustomEntries: TsgcPDFDictionary (read-only)` | [TsgcPDFDictionary](./TsgcPDFDictionary.md) |
| `Name: TsgcPDFAnsiString` | `TsgcPDFAnsiString` |
| `InReplyTo: TsgcPDFAnnotation` | [TsgcPDFAnnotation](./TsgcPDFAnnotation.md) |
| `ReplyType: TsgcPDFAnsiString` | `TsgcPDFAnsiString` |
| `BorderWidth: Double` | `Double` |
| `HasColor: Boolean (read-only)` | `Boolean` |
| `ColorR: Double (read-only)` | `Double` |
| `ColorG: Double (read-only)` | `Double` |
| `ColorB: Double (read-only)` | `Double` |
| `WriteObjectNumber: Integer` | `Integer` |
| `Modified: Boolean (read-only)` | `Boolean` |
| `SourceDictionary: TsgcPDFDictionary (read-only)` | [TsgcPDFDictionary](./TsgcPDFDictionary.md) |
| `SourceObjectNumber: Integer (read-only)` | `Integer` |

## Methods

```pascal
procedure SetDestination(APageIndex: Integer; ATop: Double);
procedure SetURI(const AURI: TsgcPDFAnsiString);
function CreatePDFDictionary(APageRef: Integer): TsgcPDFDictionary;
procedure SetColor(R, G, B: Double);
procedure SetRect(ALeft, ABottom, ARight, ATop: Double);
procedure MoveBy(ADX, ADY: Double);
function CreateAppearanceStream: TsgcPDFStream;
function IsReply: Boolean;
function ChangedSinceLoad: Boolean;
function MergeInto(ADict: TsgcPDFDictionary; APageRef: Integer; out ANewAppearance: TsgcPDFStream): Boolean;
```

