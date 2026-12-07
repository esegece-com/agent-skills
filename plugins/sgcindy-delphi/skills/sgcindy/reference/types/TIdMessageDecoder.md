# TIdMessageDecoder

kind: class
unit: IdMessageCoder

## Properties

| Delphi | Type |
| --- | --- |
| `Filename: string (read-only)` | `string` |
| `FreeSourceStream: Boolean` | `Boolean` |
| `Headers: TStrings (read-only)` | `TStrings` |
| `PartType: TIdMessageCoderPartType (read-only)` | [TIdMessageCoderPartType](./TIdMessageCoderPartType.md) |
| `SourceStream: TStream` | `TStream` |
| `WorkTarget: TIdComponent` | [TIdComponent](./TIdComponent.md) |
| `Version: string (read-only)` | `string` |

## Events

| Delphi | Type |
| --- | --- |
| `OnStatus: TIdStatusEvent` | [TIdStatusEvent](./TIdStatusEvent.md) |

## Methods

```pascal
function ReadBody(ADestStream: TStream; var AMsgEnd: Boolean): TIdMessageDecoder;
procedure ReadHeader;
function ReadLn(const ATerminator: string = LF; AByteEncoding: IIdTextEncoding = nil; ADestEncoding: IIdTextEncoding = nil): string;
function ReadLnRFC(var VMsgEnd: Boolean; AByteEncoding: IIdTextEncoding = nil; ADestEncoding: IIdTextEncoding = nil): String;
function ReadLnRFC(var VMsgEnd: Boolean; const ALineTerminator: String; const ADelim: String = '.'; AByteEncoding: IIdTextEncoding = nil; ADestEncoding: IIdTextEncoding = nil): String;
procedure BeginWork(AWorkMode: TWorkMode; const ASize: Int64 = 0);
procedure DoWork(AWorkMode: TWorkMode; const ACount: Int64);
procedure EndWork(AWorkMode: TWorkMode);
procedure RemoveFreeNotification(AComponent: TComponent);
```

