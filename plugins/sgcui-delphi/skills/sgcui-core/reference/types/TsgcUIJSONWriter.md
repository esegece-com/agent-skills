# TsgcUIJSONWriter

kind: class
unit: sgcUICore_JSON

## Properties

| Delphi | Type |
| --- | --- |
| `Text: string (read-only)` | `string` |

## Methods

```pascal
procedure Clear;
procedure BeginObject;
procedure EndObject;
procedure BeginArray;
procedure EndArray;
procedure Name(const aName: string);
procedure Value(const aValue: string);
procedure Value(aValue: Double);
procedure Value(aValue: Integer);
procedure Value(aValue: Boolean);
procedure ValueNull;
```

