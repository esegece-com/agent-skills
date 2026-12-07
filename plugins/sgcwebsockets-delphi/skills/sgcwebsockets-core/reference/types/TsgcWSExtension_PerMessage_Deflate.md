# TsgcWSExtension_PerMessage_Deflate

kind: class
unit: sgcWebSocket_Extension_PerMessage_Deflate

## Properties

| Delphi | Type |
| --- | --- |
| `MessageCompressed: Boolean (read-only)` | `Boolean` |
| `MaxDecompressedSize: Int64` | `Int64` |
| `ClientMaxWindowBits: Integer` | `Integer` |
| `ClientNoContextTakeOver: Boolean` | `Boolean` |
| `MemLevel: Integer` | `Integer` |
| `ServerMaxWindowBits: Integer` | `Integer` |
| `ServerNoContextTakeOver: Boolean` | `Boolean` |
| `Mode: TwsApplicationMode` | `TwsApplicationMode` |
| `Active: Boolean` | `Boolean` |
| `Enabled: Boolean` | `Boolean` |

## Methods

```pascal
function DecodeExtension(const aExtension: string): Boolean;
procedure Assign(aSource: TPersistent);
procedure DecodeHeader(aByte: Byte);
procedure EncodeHeader(var aByte: Byte);
function GetHeaderExtension: String;
function GetName: String;
procedure DeflateFrame(var AStream: TStream);
procedure InflateFrame(var AStream: TStream);
```

