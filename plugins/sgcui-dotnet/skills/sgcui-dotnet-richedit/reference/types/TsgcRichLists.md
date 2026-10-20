# TsgcRichLists

namespace: esegece.sgcRichEdit
assembly: esegece.sgcRichEdit

## Properties

| Property | Type |
| --- | --- |
| `int Count { get; }` | `int` |
| `TsgcRichList this[int aIndex] { get; }` | `TsgcRichList` |
| `TsgcUINotifyEvent OnChange { get; set; }` | [TsgcUINotifyEvent](TsgcUINotifyEvent.md) |

## Methods

| Method | Returns |
| --- | --- |
| `TsgcRichList Add(int aId)` | `TsgcRichList` |
| `TsgcRichList AddBullets()` | `TsgcRichList` |
| `TsgcRichList AddNumbers()` | `TsgcRichList` |
| `void Assign(TsgcRichLists aSource)` | `void` |
| `void Clear()` | `void` |
| `void Delete(int aIndex)` | `void` |
| `TsgcRichList Find(int aId)` | `TsgcRichList` |
| `int IndexOf(int aId)` | `int` |

