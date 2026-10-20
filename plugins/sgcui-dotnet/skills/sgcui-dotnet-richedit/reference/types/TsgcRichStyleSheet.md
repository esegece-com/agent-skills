# TsgcRichStyleSheet

namespace: esegece.sgcRichEdit
assembly: esegece.sgcRichEdit

## Properties

| Property | Type |
| --- | --- |
| `int Count { get; }` | `int` |
| `TsgcRichStyle this[int aIndex] { get; }` | `TsgcRichStyle` |
| `TsgcUINotifyEvent OnChange { get; set; }` | [TsgcUINotifyEvent](TsgcUINotifyEvent.md) |
| `int Version { get; }` | `int` |

## Methods

| Method | Returns |
| --- | --- |
| `TsgcRichStyle Add(string aName, TsgcRichStyleKind aKind)` | `TsgcRichStyle` |
| `void AddBuiltIns()` | `void` |
| `void Assign(TsgcRichStyleSheet aSource)` | `void` |
| `void BeginUpdate()` | `void` |
| `void Clear()` | `void` |
| `void Delete(int aIndex)` | `void` |
| `void EndUpdate()` | `void` |
| `TsgcRichStyle Find(string aName)` | `TsgcRichStyle` |
| `int IndexOf(string aName)` | `int` |
| `void Rename(TsgcRichStyle aStyle, string aNewName)` | `void` |
| `TsgcRichCharFormat ResolveCharFormat(string aParaStyle, TsgcRichCharFormat aDirect)` | [TsgcRichCharFormat](TsgcRichCharFormat.md) |
| `TsgcRichParaFormat ResolveParaFormat(string aStyle, TsgcRichDirection aDirection)` | [TsgcRichParaFormat](TsgcRichParaFormat.md) |
| `TsgcRichTableBorders ResolveTableBorders(string aStyle)` | [TsgcRichTableBorders](TsgcRichTableBorders.md) |

