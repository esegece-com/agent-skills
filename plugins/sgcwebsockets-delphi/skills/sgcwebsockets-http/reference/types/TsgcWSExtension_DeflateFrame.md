# TsgcWSExtension_DeflateFrame

kind: class
unit: sgcWebSocket_Extension_DeflateFrame

## Properties

| Delphi | Type |
| --- | --- |
| `MessageCompressed: Boolean (read-only)` | `Boolean` |
| `MaxDecompressedSize: Int64` | `Int64` |
| `WindowBits: Integer` | `Integer` |
| `Mode: TwsApplicationMode` | `TwsApplicationMode` |
| `Active: Boolean` | `Boolean` |
| `Enabled: Boolean` | `Boolean` |

## Methods

```pascal
function DecodeExtension(const aExtension: string): Boolean;
procedure Assign(aSource: TPersistent);
procedure DecodeHeader(aByte: Byte);
procedure EncodeHeader(var aByte: Byte);
function GetName: String;
procedure DeflateFrame(var AStream: TStream);
procedure InflateFrame(var AStream: TStream);
function GetHeaderExtension: String;
```

