# TsgcUIFilterSQLParams

kind: class
unit: sgcUICore_Filter_SQL

## Properties

| Delphi | Type |
| --- | --- |
| `Names[aIndex: Integer]: string (read-only)` | `string` |
| `Values[aIndex: Integer]: Variant (read-only)` | `Variant` |
| `DataTypes[aIndex: Integer]: TsgcUIFilterFieldType (read-only)` | [TsgcUIFilterFieldType](./TsgcUIFilterFieldType.md) |

## Methods

```pascal
procedure Clear;
function Add(const aValue: Variant; aType: TsgcUIFilterFieldType; const aName: string): Integer;
function Count: Integer;
```

