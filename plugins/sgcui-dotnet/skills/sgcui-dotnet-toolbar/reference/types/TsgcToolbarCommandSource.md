# TsgcToolbarCommandSource

namespace: esegece.sgcToolbar
assembly: esegece.sgcToolbar

## Properties

| Property | Type |
| --- | --- |
| `TsgcToolbarModel Model { get; }` | [TsgcToolbarModel](TsgcToolbarModel.md) |
| `TsgcToolbarItemIndexProc OnExecuteItem { get; set; }` | `TsgcToolbarItemIndexProc` |
| `TsgcToolbarItemTextFunc OnGetShortCut { get; set; }` | `TsgcToolbarItemTextFunc` |

## Methods

| Method | Returns |
| --- | --- |
| `int CommandCount()` | `int` |
| `bool ExecuteCommand(int aIndex)` | `bool` |
| `bool GetCommand(int aIndex, ref TsgcUICommandInfo aInfo)` | `bool` |
| `bool GetCommandImage(int aIndex, out TsgcUIARGBBuffer aImage)` | `bool` |
| `bool IsCommandItem(TsgcToolbarItem aItem)` | `bool` |
| `int ItemIndexOf(int aIndex)` | `int` |
| `void UpdateCommands()` | `void` |

