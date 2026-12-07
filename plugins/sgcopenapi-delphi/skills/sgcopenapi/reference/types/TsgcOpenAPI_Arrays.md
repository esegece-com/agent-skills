# TsgcOpenAPI_Arrays

kind: class
unit: sgcOpenAPI_Parser_Client

## Properties

| Delphi | Type |
| --- | --- |
| `_Ref: string` | `string` |
| `Extensions: TStringList (read-only)` | `TStringList` |

## Methods

```pascal
function MatchesName(const aName: string): Boolean;
function ExistsName(const aName: string): Boolean;
procedure Read(const aObject: TJSONArray);
procedure Read(const aObject: TJSONObject);
procedure ClearItems;
```

