# TsgcPDFWriter

kind: class
unit: sgcPDF_Writer

## Properties

| Delphi | Type |
| --- | --- |
| `Version: TsgcPDFAnsiString` | `TsgcPDFAnsiString` |
| `CompressObjects: Boolean` | `Boolean` |
| `CompressStreams: Boolean` | `Boolean` |
| `NextObjectNumber: Integer` | `Integer` |
| `ObjectCount: Integer (read-only)` | `Integer` |
| `IndirectObjects[AIndex: Integer]: TsgcPDFIndirectObject (read-only)` | [TsgcPDFIndirectObject](./TsgcPDFIndirectObject.md) |
| `OwnsObjects: Boolean` | `Boolean` |

## Events

| Delphi | Type |
| --- | --- |
| `OnEncryptStream: TsgcPDFWriterEncryptEvent` | [TsgcPDFWriterEncryptEvent](./TsgcPDFWriterEncryptEvent.md) |

## Methods

```pascal
function AddObject(AObj: TsgcPDFObject): Integer;
function AddObjectWithNumber(AObj: TsgcPDFObject; AObjNum: Integer): Integer;
procedure SaveToStream(AStream: TStream; ATrailerDict: TsgcPDFDictionary);
procedure SaveToFile(const AFileName: string; ATrailerDict: TsgcPDFDictionary);
procedure SaveIncrementalToStream(AStream: TStream; const AOriginal: TBytes; ATrailerDict: TsgcPDFDictionary; APrevXRef: Int64; APrevSize: Integer; AXRefStream: Boolean);
procedure SaveIncrementalToStream(AStream: TStream; AOriginalStart: Int64; AEndsWithEOL: Boolean; ATrailerDict: TsgcPDFDictionary; APrevXRef: Int64; APrevSize: Integer; AXRefStream: Boolean);
```

