# TsgcAMQP1DescribedListFields

kind: class
unit: sgcAMQP1_Classes

## Properties

| Delphi | Type |
| --- | --- |
| `AsJSON: string (read-only)` | `string` |
| `IsArray: Boolean` | `Boolean` |

## Methods

```pascal
procedure Clear;
function IndexOf(const aValue: string): Integer;
procedure AddField(const aName: string; aValue: UInt64);
procedure AddString(const aName, aValue: string);
procedure AddSymbol(const aName, aValue: string);
procedure AddInteger(const aName: string; aValue: Int64);
procedure AddUInteger(const aName: string; aValue: UInt64);
procedure AddBinary(const aName: string; const aValue: TBytes);
procedure AddSymbolMultiple(const aName, aValue: string);
procedure AddMap(const aName, aValue: string);
procedure AddBoolean(const aName: string; aValue: Boolean);
procedure AddObject(const aName: string);
function GetField(const aName: string): TsgcAMQP1DescribedListField;
```

