# TsgcPDFParser

kind: class
unit: sgcPDF_Parser

## Properties

| Delphi | Type |
| --- | --- |
| `Trailer: TsgcPDFDictionary (read-only)` | [TsgcPDFDictionary](./TsgcPDFDictionary.md) |
| `ObjectCount: Integer (read-only)` | `Integer` |
| `Version: TsgcPDFAnsiString (read-only)` | `TsgcPDFAnsiString` |
| `Repaired: Boolean (read-only)` | `Boolean` |
| `Size: Int64 (read-only)` | `Int64` |
| `StreamBacked: Boolean (read-only)` | `Boolean` |
| `SourceFileName: string (read-only)` | `string` |
| `MemoryThreshold: Int64` | `Int64` |

## Events

| Delphi | Type |
| --- | --- |
| `OnDecryptString: TsgcPDFDecryptStringEvent` | [TsgcPDFDecryptStringEvent](./TsgcPDFDecryptStringEvent.md) |
| `OnDecryptStream: TsgcPDFDecryptStreamEvent` | [TsgcPDFDecryptStreamEvent](./TsgcPDFDecryptStreamEvent.md) |

## Methods

```pascal
procedure LoadFromFile(const AFileName: string);
procedure LoadFromBytes(const AData: TBytes);
procedure LoadFromStream(AStream: TStream);
procedure LoadFromStream(AStream: TStream; AOwnsStream: Boolean);
procedure Parse;
function ReadSourceBytes(AOffset: Int64; ACount: Integer): TBytes;
procedure SaveSourceToStream(AStream: TStream);
function StartXRef: Int64;
function IsSourceFile(const AFileName: string): Boolean;
procedure ReopenSource(const AFileName: string);
procedure CloseSource;
procedure MoveSource(const ANewFileName: string);
function GetObject(AObjNum, AGenNum: Integer): TsgcPDFObject;
function ResolveReference(AObj: TsgcPDFObject): TsgcPDFObject;
```

