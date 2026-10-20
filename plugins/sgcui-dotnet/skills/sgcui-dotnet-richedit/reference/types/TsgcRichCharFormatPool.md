# TsgcRichCharFormatPool

namespace: esegece.sgcRichEdit
assembly: esegece.sgcRichEdit

## Properties

| Property | Type |
| --- | --- |
| `int Count { get; }` | `int` |
| `int HighId { get; }` | `int` |

## Methods

| Method | Returns |
| --- | --- |
| `void AddRef(int aId)` | `void` |
| `void CheckId(int aId)` | `void` |
| `void Clear()` | `void` |
| `TsgcRichCharFormat Get(int aId)` | [TsgcRichCharFormat](TsgcRichCharFormat.md) |
| `int Intern(TsgcRichCharFormat aFormat)` | `int` |
| `bool IsValid(int aId)` | `bool` |
| `int Purge()` | `int` |
| `int RefCount(int aId)` | `int` |
| `void Release(int aId)` | `void` |

