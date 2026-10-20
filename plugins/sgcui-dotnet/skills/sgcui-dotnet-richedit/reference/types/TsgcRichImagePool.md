# TsgcRichImagePool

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
| `int Add(string aMime, byte[] aData, int aPixelWidth, int aPixelHeight)` | `int` |
| `void AddRef(int aId)` | `void` |
| `void CheckId(int aId)` | `void` |
| `void Clear()` | `void` |
| `TsgcRichImage Get(int aId)` | `TsgcRichImage` |
| `bool IsValid(int aId)` | `bool` |
| `int Purge()` | `int` |
| `int RefCount(int aId)` | `int` |
| `void Release(int aId)` | `void` |

