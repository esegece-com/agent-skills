# TsgcEditorStrings

namespace: esegece.sgcEditors
assembly: esegece.sgcEditors

## Properties

| Property | Type |
| --- | --- |
| `int Count { get; }` | `int` |
| `string this[int Index] { get; set; }` | `string` |
| `TsgcUINotifyEvent OnChange { get; set; }` | [TsgcUINotifyEvent](TsgcUINotifyEvent.md) |

## Methods

| Method | Returns |
| --- | --- |
| `int Add(string aValue)` | `int` |
| `int AddObject(string aValue, object aObject)` | `int` |
| `void AddStrings(IEnumerable<string> aValues)` | `void` |
| `void Assign(IEnumerable<string> Source)` | `void` |
| `void BeginUpdate()` | `void` |
| `void Clear()` | `void` |
| `void Delete(int Index)` | `void` |
| `void EndUpdate()` | `void` |
| `IEnumerator<string> GetEnumerator()` | `IEnumerator<string>` |
| `object GetObject(int Index)` | `object` |
| `int IndexOf(string aValue)` | `int` |
| `void Insert(int Index, string aValue)` | `void` |
| `void PutObject(int Index, object aObject)` | `void` |
| `string[] ToArray()` | `string[]` |

