# TIdTextModeResourceRecord

kind: class
unit: IdDNSCommon

## Properties

| Delphi | Type |
| --- | --- |
| `TypeCode: Integer (read-only)` | `Integer` |
| `RRName: string` | `string` |
| `RRDatas: TStrings` | `TStrings` |
| `TTL: integer` | `integer` |
| `TimeOut: string` | `string` |

## Methods

```pascal
constructor CreateInit(const ARRName: String; ATypeCode: Integer);
function ifAddFullName(AFullName: string; AGivenName: string = ''): boolean;
function GetValue(const AName: String): String;
procedure SetValue(const AName: String; const AValue: String);
function ItemCount : Integer;
function BinQueryRecord(AFullName: string): TIdBytes;
function TextRecord(AFullName: string): string;
procedure ClearAnswer;
```

