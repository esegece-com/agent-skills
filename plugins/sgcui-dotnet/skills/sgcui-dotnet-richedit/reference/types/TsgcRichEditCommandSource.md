# TsgcRichEditCommandSource

namespace: esegece.sgcRichEdit
assembly: esegece.sgcRichEdit

## Properties

| Property | Type |
| --- | --- |
| `TsgcRichEditCommands Commands { get; }` | [TsgcRichEditCommands](TsgcRichEditCommands.md) |

## Methods

| Method | Returns |
| --- | --- |
| `int CommandCount()` | `int` |
| `bool CommandOf(int aIndex, out TsgcRichEditCommand aCommand)` | `bool` |
| `bool ExecuteCommand(int aIndex)` | `bool` |
| `bool GetCommand(int aIndex, ref TsgcUICommandInfo aInfo)` | `bool` |
| `bool GetCommandImage(int aIndex, out TsgcUIARGBBuffer aImage)` | `bool` |
| `void UpdateCommands()` | `void` |

