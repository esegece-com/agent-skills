# TsgcPropertyGridRow

kind: class
unit: sgcEditors_PropertyGrid

## Properties

| Delphi | Type |
| --- | --- |
| `Inspector: TsgcPropertyGridInspector (read-only)` | [TsgcPropertyGridInspector](./TsgcPropertyGridInspector.md) |
| `Parent: TsgcPropertyGridRow (read-only)` | [TsgcPropertyGridRow](./TsgcPropertyGridRow.md) |
| `Id: Integer (read-only)` | `Integer` |
| `Kind: TsgcPropertyGridRowKind (read-only)` | [TsgcPropertyGridRowKind](./TsgcPropertyGridRowKind.md) |
| `ValueKind: TsgcPropertyGridValueKind (read-only)` | [TsgcPropertyGridValueKind](./TsgcPropertyGridValueKind.md) |
| `Name: string (read-only)` | `string` |
| `Path: string (read-only)` | `string` |
| `DisplayName: string (read-only)` | `string` |
| `Category: string (read-only)` | `string` |
| `Value: string (read-only)` | `string` |
| `DisplayText: string (read-only)` | `string` |
| `ReadOnly: Boolean (read-only)` | `Boolean` |
| `Mixed: Boolean (read-only)` | `Boolean` |
| `Expandable: Boolean (read-only)` | `Boolean` |
| `Expanded: Boolean (read-only)` | `Boolean` |
| `HasButton: Boolean (read-only)` | `Boolean` |
| `Choices: TStrings (read-only)` | `TStrings` |
| `ChoicesExclusive: Boolean (read-only)` | `Boolean` |
| `MinValue: Int64 (read-only)` | `Int64` |
| `MaxValue: Int64 (read-only)` | `Int64` |
| `TypeInfo: PTypeInfo (read-only)` | `PTypeInfo` |
| `PropInfo: PPropInfo (read-only)` | `PPropInfo` |
| `Tag: Integer` | `Integer` |

## Methods

```pascal
function ChildCount: Integer;
function Child(aIndex: Integer): TsgcPropertyGridRow;
function Level: Integer;
function IsCustom: Boolean;
function InstanceCount: Integer;
function Instance(aIndex: Integer): TObject;
```

