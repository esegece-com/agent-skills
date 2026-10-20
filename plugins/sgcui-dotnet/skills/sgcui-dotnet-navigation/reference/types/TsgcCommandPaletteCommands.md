# TsgcCommandPaletteCommands

namespace: esegece.sgcNavigation
assembly: esegece.sgcNavigation

## Properties

| Property | Type |
| --- | --- |
| `int Count { get; }` | `int` |
| `TsgcCommandPaletteCommand this[int Index] { get; set; }` | [TsgcCommandPaletteCommand](TsgcCommandPaletteCommand.md) |
| `TsgcCommandPaletteModel Owner { get; }` | [TsgcCommandPaletteModel](TsgcCommandPaletteModel.md) |

## Methods

| Method | Returns |
| --- | --- |
| `TsgcCommandPaletteCommand Add()` | [TsgcCommandPaletteCommand](TsgcCommandPaletteCommand.md) |
| `TsgcCommandPaletteCommand AddCommand(string aCaption, string aCategory, string aShortCutText)` | [TsgcCommandPaletteCommand](TsgcCommandPaletteCommand.md) |
| `void Assign(TsgcCommandPaletteCommands Source)` | `void` |
| `void BeginUpdate()` | `void` |
| `void Clear()` | `void` |
| `void Delete(int Index)` | `void` |
| `void EndUpdate()` | `void` |
| `int IndexOf(TsgcCommandPaletteCommand aItem)` | `int` |
| `int IndexOfId(string aId)` | `int` |

