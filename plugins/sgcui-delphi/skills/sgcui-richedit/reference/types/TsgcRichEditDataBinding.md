# TsgcRichEditDataBinding

kind: class
unit: sgcRichEdit_Data

## Properties

| Delphi | Type |
| --- | --- |
| `Ops: TsgcRichEditOps (read-only)` | [TsgcRichEditOps](./TsgcRichEditOps.md) |
| `Link: TsgcRichEditFieldLink (read-only)` | [TsgcRichEditFieldLink](./TsgcRichEditFieldLink.md) |
| `Field: TField (read-only)` | `TField` |
| `DataSource: TDataSource` | `TDataSource` |
| `DataField: string` | `string` |
| `FieldFormat: TsgcRichEditFormat` | [TsgcRichEditFormat](./TsgcRichEditFormat.md) |
| `FieldEncoding: TsgcRichFieldEncoding` | [TsgcRichFieldEncoding](./TsgcRichFieldEncoding.md) |
| `AutoDisplay: Boolean` | `Boolean` |
| `ReadOnly: Boolean` | `Boolean` |
| `CanModify: Boolean (read-only)` | `Boolean` |
| `DocumentLoaded: Boolean (read-only)` | `Boolean` |
| `LoadedFormat: TsgcRichEditFormat (read-only)` | [TsgcRichEditFormat](./TsgcRichEditFormat.md) |
| `Modified: Boolean (read-only)` | `Boolean` |

## Methods

```pascal
procedure LoadDocument;
procedure Reset;
procedure Commit;
function StorageFormat: TsgcRichEditFormat;
```

