# TsgcRichLinkPool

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
| `int Add(string aURL, string aTitle, string aTarget)` | `int` |
| `void AddRef(int aId)` | `void` |
| `void CheckId(int aId)` | `void` |
| `void Clear()` | `void` |
| `TsgcRichLink Get(int aId)` | `TsgcRichLink` |
| `bool IsValid(int aId)` | `bool` |
| `int Purge()` | `int` |
| `int RefCount(int aId)` | `int` |
| `void Release(int aId)` | `void` |

