# TsgcGridFilterValueList

kind: class
unit: sgcGrid_Filter

## Properties

| Delphi | Type |
| --- | --- |
| `Keys[aIndex: Integer]: string (read-only)` | `string` |
| `Values[aIndex: Integer]: Variant (read-only)` | `Variant` |
| `Captions[aIndex: Integer]: string` | `string` |
| `Counts[aIndex: Integer]: Integer (read-only)` | `Integer` |
| `BlankCount: Integer (read-only)` | `Integer` |
| `CountsKnown: Boolean` | `Boolean` |

## Methods

```pascal
procedure Clear(aColumn: TsgcGridColumn);
function NeedsText: Boolean;
procedure Add(const aValue: Variant; const aText: string);
procedure Sort;
function Count: Integer;
function IndexOfKey(const aKey: string): Integer;
```

