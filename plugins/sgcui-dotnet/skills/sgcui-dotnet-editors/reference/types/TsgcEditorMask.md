# TsgcEditorMask

namespace: esegece.sgcEditors
assembly: esegece.sgcEditors

## Properties

| Property | Type |
| --- | --- |
| `char BlankChar { get; set; }` | `char` |
| `TsgcUINotifyEvent OnChange { get; set; }` | [TsgcUINotifyEvent](TsgcUINotifyEvent.md) |
| `bool SaveLiterals { get; set; }` | `bool` |

## Methods

| Method | Returns |
| --- | --- |
| `bool Active()` | `bool` |
| `void Clear()` | `void` |
| `bool DeleteBack(ref int aPos)` | `bool` |
| `bool DeleteForward(ref int aPos)` | `bool` |
| `void DeleteRange(int aStart, int aLength)` | `void` |
| `string EditText()` | `string` |
| `int FirstInputPos()` | `int` |
| `string GetText()` | `string` |
| `bool InsertChar(ref int aPos, char aChar)` | `bool` |
| `bool IsComplete()` | `bool` |
| `bool IsEmpty()` | `bool` |
| `bool IsLiteral(int aPos)` | `bool` |
| `bool IsRequired(int aPos)` | `bool` |
| `int LastInputPos()` | `int` |
| `int NextInputPos(int aPos)` | `int` |
| `int Paste(ref int aPos, string aText)` | `int` |
| `int PositionCount()` | `int` |
| `int PrevInputPos(int aPos)` | `int` |
| `void SetMask(string aMask, TsgcEditorMaskSyntax aSyntax, TsgcEditorFormatSettings aSettings)` | `void` |
| `void SetText(string aValue)` | `void` |

