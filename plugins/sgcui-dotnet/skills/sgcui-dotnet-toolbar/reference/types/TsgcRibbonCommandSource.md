# TsgcRibbonCommandSource

namespace: esegece.sgcToolbar
assembly: esegece.sgcToolbar

## Properties

| Property | Type |
| --- | --- |
| `TsgcRibbonModel Model { get; }` | [TsgcRibbonModel](TsgcRibbonModel.md) |
| `TsgcRibbonBackstageCommandProc OnExecuteBackstageCommand { get; set; }` | `TsgcRibbonBackstageCommandProc` |
| `TsgcRibbonItemProc OnExecuteItem { get; set; }` | `TsgcRibbonItemProc` |
| `TsgcRibbonItemTextFunc OnGetShortCut { get; set; }` | `TsgcRibbonItemTextFunc` |
| `TsgcRibbonGalleryItemProc OnSelectGalleryItem { get; set; }` | `TsgcRibbonGalleryItemProc` |

## Methods

| Method | Returns |
| --- | --- |
| `int CommandCount()` | `int` |
| `bool ExecuteCommand(int aIndex)` | `bool` |
| `bool FindCommand(int aIndex, out TsgcRibbonCommandRef aRef)` | `bool` |
| `bool GetCommand(int aIndex, ref TsgcUICommandInfo aInfo)` | `bool` |
| `bool GetCommandImage(int aIndex, out TsgcUIARGBBuffer aImage)` | `bool` |
| `bool IsCommandItem(TsgcRibbonItem aItem)` | `bool` |
| `void UpdateCommands()` | `void` |

