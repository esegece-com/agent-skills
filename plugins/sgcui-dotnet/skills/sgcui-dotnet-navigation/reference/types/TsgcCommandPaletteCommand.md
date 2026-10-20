# TsgcCommandPaletteCommand

namespace: esegece.sgcNavigation
assembly: esegece.sgcNavigation

## Properties

| Property | Type |
| --- | --- |
| `string Caption { get; set; }` | `string` |
| `string Category { get; set; }` | `string` |
| `TsgcCommandPaletteCommands Collection { get; }` | [TsgcCommandPaletteCommands](TsgcCommandPaletteCommands.md) |
| `ICommand Command { get; set; }` | `ICommand` |
| `object CommandParameter { get; set; }` | `object` |
| `bool Enabled { get; set; }` | `bool` |
| `string Hint { get; set; }` | `string` |
| `int ImageIndex { get; set; }` | `int` |
| `int Index { get; }` | `int` |
| `string Keywords { get; set; }` | `string` |
| `string Name { get; set; }` | `string` |
| `TsgcUINotifyEvent OnExecute { get; set; }` | [TsgcUINotifyEvent](TsgcUINotifyEvent.md) |
| `string ShortCutText { get; set; }` | `string` |
| `bool Visible { get; set; }` | `bool` |

## Methods

| Method | Returns |
| --- | --- |
| `void Assign(object Source)` | `void` |
| `bool Execute()` | `bool` |
| `void GetInfo(ref TsgcUICommandInfo aInfo)` | `void` |
| `string Id()` | `string` |
| `void InitiateAction()` | `void` |
| `string ToString()` | `string` |

