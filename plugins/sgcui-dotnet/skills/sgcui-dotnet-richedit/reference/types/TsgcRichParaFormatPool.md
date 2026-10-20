# TsgcRichParaFormatPool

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
| `TsgcRichParaFormat Get(int aId)` | [TsgcRichParaFormat](TsgcRichParaFormat.md) |
| `int Intern(TsgcRichParaFormat aFormat)` | `int` |
| `bool IsValid(int aId)` | `bool` |
| `int Purge()` | `int` |
| `int RefCount(int aId)` | `int` |
| `void Release(int aId)` | `void` |

