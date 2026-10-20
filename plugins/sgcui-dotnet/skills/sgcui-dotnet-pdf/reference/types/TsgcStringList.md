# TsgcStringList

namespace: esegece.sgcPDF
assembly: esegece.sgcPDF

## Properties

| Property | Type |
| --- | --- |
| `bool CaseSensitive { get; set; }` | `bool` |
| `int Count { get; }` | `int` |
| `TDuplicates Duplicates { get; set; }` | [TDuplicates](TDuplicates.md) |
| `string this[int AIndex] { get; set; }` | `string` |
| `char NameValueSeparator { get; set; }` | `char` |
| `bool Sorted { get; set; }` | `bool` |
| `string Text { get; set; }` | `string` |

## Methods

| Method | Returns |
| --- | --- |
| `int Add(string S)` | `int` |
| `int AddObject(string S, object AObject)` | `int` |
| `void Clear()` | `void` |
| `void Delete(int AIndex)` | `void` |
| `void Exchange(int AIndex1, int AIndex2)` | `void` |
| `bool Find(string S, out int AIndex)` | `bool` |
| `object GetObject(int AIndex)` | `object` |
| `string GetValue(string AName)` | `string` |
| `int IndexOf(string S)` | `int` |
| `int IndexOfName(string AName)` | `int` |
| `int IndexOfObject(object AObject)` | `int` |
| `void Insert(int AIndex, string S)` | `void` |
| `string Names(int AIndex)` | `string` |
| `void SetObject(int AIndex, object AObject)` | `void` |
| `void SetValue(string AName, string AValue)` | `void` |
| `void Sort()` | `void` |
| `string Strings(int AIndex)` | `string` |
| `List<string> ToList()` | `List<string>` |
| `string ValueFromIndex(int AIndex)` | `string` |

