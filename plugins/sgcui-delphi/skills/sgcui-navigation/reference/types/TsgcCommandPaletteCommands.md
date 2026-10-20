# TsgcCommandPaletteCommands

kind: class
unit: sgcNavigation_Palette

## Properties

| Delphi | Type |
| --- | --- |
| `Items[Index: Integer]: TsgcCommandPaletteCommand` | [TsgcCommandPaletteCommand](./TsgcCommandPaletteCommand.md) |

## Methods

```pascal
function Add: TsgcCommandPaletteCommand;
function AddCommand(const aCaption: string; const aCategory: string = ''; const aShortCutText: string = ''): TsgcCommandPaletteCommand;
function IndexOfId(const aId: string): Integer;
```

