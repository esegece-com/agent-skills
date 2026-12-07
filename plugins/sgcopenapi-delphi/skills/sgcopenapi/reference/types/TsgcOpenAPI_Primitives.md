# TsgcOpenAPI_Primitives

kind: class
unit: sgcOpenAPI_Parser_Client

## Properties

| Delphi | Type |
| --- | --- |
| `_Ref: string` | `string` |
| `Extensions: TStringList (read-only)` | `TStringList` |

## Methods

```pascal
function FindName(const aName: string): TsgcOpenAPI_Primitive;
function ExistsName(const aName: string): Boolean;
procedure Read(const aObject: TJSONArray);
procedure Read(const aObject: TJSONObject);
procedure ClearItems;
```

