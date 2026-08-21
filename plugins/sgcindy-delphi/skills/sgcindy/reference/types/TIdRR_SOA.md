# TIdRR_SOA

kind: class
unit: IdDNSCommon

## Properties

| Delphi | Type |
| --- | --- |
| `MName: String` | `String` |
| `RName: String` | `String` |
| `Serial: String` | `String` |
| `Refresh: String` | `String` |
| `Retry: String` | `String` |
| `Expire: String` | `String` |
| `Minimum: String` | `String` |
| `TypeCode: Integer (read-only)` | `Integer` |
| `RRName: string` | `string` |
| `RRDatas: TStrings` | `TStrings` |
| `TTL: integer` | `integer` |
| `TimeOut: string` | `string` |

## Methods

```pascal
function BinQueryRecord(AFullName : string) : TIdBytes;
function TextRecord(AFullName : string) : string;
constructor CreateInit(const ARRName: String; ATypeCode: Integer);
function ifAddFullName(AFullName: string; AGivenName: string = ''): boolean;
function GetValue(const AName: String): String;
procedure SetValue(const AName: String; const AValue: String);
function ItemCount : Integer;
procedure ClearAnswer;
```

