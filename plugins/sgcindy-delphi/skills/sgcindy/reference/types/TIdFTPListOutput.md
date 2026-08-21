# TIdFTPListOutput

kind: class
unit: IdFTPListOutput

## Properties

| Delphi | Type |
| --- | --- |
| `Items[AIndex[AIndex: Integer]: TIdFTPListOutputItem` | [TIdFTPListOutputItem](./TIdFTPListOutputItem.md) |
| `DirFormat: TIdDirOutputFormat` | [TIdDirOutputFormat](./TIdDirOutputFormat.md) |
| `Switches: String` | `String` |
| `Output: String` | `String` |
| `ExportTotalLine: Boolean` | `Boolean` |

## Methods

```pascal
function Add: TIdFTPListOutputItem;
function IndexOf(AItem: TIdFTPListOutputItem): Integer;
procedure LISTOutputDir(AOutput : TStrings);
procedure MLISTOutputDir(AOutput : TStrings; AMLstOpts : TIdFTPFactOutputs);
procedure NLISTOutputDir(AOutput : TStrings);
```

