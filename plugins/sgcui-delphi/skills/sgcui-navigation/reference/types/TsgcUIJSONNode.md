# TsgcUIJSONNode

kind: class
unit: sgcUICore_JSON

## Properties

| Delphi | Type |
| --- | --- |
| `Count: Integer (read-only)` | `Integer` |
| `Items[aIndex: Integer]: TsgcUIJSONNode (read-only)` | [TsgcUIJSONNode](./TsgcUIJSONNode.md) |
| `Kind: TsgcUIJSONKind (read-only)` | [TsgcUIJSONKind](./TsgcUIJSONKind.md) |
| `Name: string (read-only)` | `string` |
| `Value: string (read-only)` | `string` |

## Methods

```pascal
function Find(const aName: string): TsgcUIJSONNode;
function Path(const aPath: string): TsgcUIJSONNode;
function IsScalar: Boolean;
```

