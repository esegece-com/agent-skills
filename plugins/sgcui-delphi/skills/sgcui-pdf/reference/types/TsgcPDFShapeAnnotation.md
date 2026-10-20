# TsgcPDFShapeAnnotation

kind: class
unit: sgcPDF_Annotations

## Properties

| Delphi | Type |
| --- | --- |
| `HasInteriorColor: Boolean (read-only)` | `Boolean` |
| `InteriorR: Double (read-only)` | `Double` |
| `InteriorG: Double (read-only)` | `Double` |
| `InteriorB: Double (read-only)` | `Double` |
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
procedure SetInteriorColor(R, G, B: Double);
function CreatePDFDictionary(APageRef: Integer): TsgcPDFDictionary;
function CreateAppearanceStream: TsgcPDFStream;
procedure SetColor(R, G, B: Double);
procedure SetRect(ALeft, ABottom, ARight, ATop: Double);
procedure MoveBy(ADX, ADY: Double);
function IsReply: Boolean;
function ChangedSinceLoad: Boolean;
function MergeInto(ADict: TsgcPDFDictionary; APageRef: Integer; out ANewAppearance: TsgcPDFStream): Boolean;
```

