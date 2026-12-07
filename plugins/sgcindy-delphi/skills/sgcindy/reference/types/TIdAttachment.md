# TIdAttachment

kind: class
unit: IdAttachment

## Properties

| Delphi | Type |
| --- | --- |
| `IsEncoded: Boolean (read-only)` | `Boolean` |
| `MessageParts: TIdMessageParts (read-only)` | [TIdMessageParts](./TIdMessageParts.md) |
| `OwnerMessage: TPersistent (read-only)` | `TPersistent` |
| `Headers: TIdHeaderList (read-only)` | [TIdHeaderList](./TIdHeaderList.md) |
| `CharSet: string` | `string` |
| `ContentDescription: string` | `string` |
| `ContentDisposition: string` | `string` |
| `ContentID: string` | `string` |
| `ContentLocation: string` | `string` |
| `ContentTransfer: string` | `string` |
| `ContentType: string` | `string` |
| `ExtraHeaders: TIdHeaderList` | [TIdHeaderList](./TIdHeaderList.md) |
| `FileName: String` | `String` |
| `Name: String` | `String` |
| `ParentPart: integer` | `integer` |

## Events

| Delphi | Type |
| --- | --- |
| `OnGetMessagePartStream: TOnGetMessagePartStream` | [TOnGetMessagePartStream](./TOnGetMessagePartStream.md) |

## Methods

```pascal
function OpenLoadStream: TStream;
procedure CloseLoadStream;
function PrepareTempStream: TStream;
procedure FinishTempStream;
procedure LoadFromFile(const FileName: String);
procedure LoadFromStream(AStream: TStream);
procedure SaveToFile(const FileName: String);
procedure SaveToStream(AStream: TStream);
class function PartType: TIdMessagePartType;
procedure Assign(Source: TPersistent);
function GetCharSet(AHeader: string): String;
function ResolveContentType(AContentType: string): string;
```

