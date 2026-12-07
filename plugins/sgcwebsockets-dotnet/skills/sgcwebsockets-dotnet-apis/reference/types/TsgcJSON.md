# TsgcJSON

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets

## Properties

| Property | Type |
| --- | --- |
| `int Count { get; }` | `int` |
| `bool EscapeStrings { get; set; }` | `bool` |
| `bool IsArray { get; set; }` | `bool` |
| `string LastError { get; }` | `string` |
| `bool StrictMode { get; set; }` | `bool` |
| `string Text { get; set; }` | `string` |
| `bool Valid { get; }` | `bool` |

## Methods

| Method | Returns |
| --- | --- |
| `IsgcObjectJSON AddArray(string aName, string aValue)` | [IsgcObjectJSON](IsgcObjectJSON.md) |
| `IsgcObjectJSON AddObject(string aName, string aValue)` | [IsgcObjectJSON](IsgcObjectJSON.md) |
| `IsgcObjectJSON AddPair(string aName, string aValue, bool aObjectAsString)` | [IsgcObjectJSON](IsgcObjectJSON.md) |
| `IsgcObjectJSON AddPair(string aName, int aValue)` | [IsgcObjectJSON](IsgcObjectJSON.md) |
| `IsgcObjectJSON AddPair(string aName, long aValue)` | [IsgcObjectJSON](IsgcObjectJSON.md) |
| `IsgcObjectJSON AddPair(string aName, double aValue)` | [IsgcObjectJSON](IsgcObjectJSON.md) |
| `IsgcObjectJSON AddPair(string aName, bool aValue)` | [IsgcObjectJSON](IsgcObjectJSON.md) |
| `IsgcObjectJSON AddPair(string aName)` | [IsgcObjectJSON](IsgcObjectJSON.md) |
| `void Clear()` | `void` |
| `int GetCount()` | `int` |
| `bool GetEscapeStrings()` | `bool` |
| `bool GetIsArray()` | `bool` |
| `IsgcObjectJSON GetItem(int i)` | [IsgcObjectJSON](IsgcObjectJSON.md) |
| `string GetLastError()` | `string` |
| `IsgcObjectJSON GetNode(string aName)` | [IsgcObjectJSON](IsgcObjectJSON.md) |
| `bool GetStrictMode()` | `bool` |
| `string GetText()` | `string` |
| `bool GetValid()` | `bool` |
| `IsgcObjectJSON Item(int i)` | [IsgcObjectJSON](IsgcObjectJSON.md) |
| `IsgcObjectJSON Node(string aName)` | [IsgcObjectJSON](IsgcObjectJSON.md) |
| `void Read(string aText)` | `void` |
| `bool ReadEx(string aText)` | `bool` |
| `void SaveToFile(string aFilename)` | `void` |
| `void SetEscapeStrings(bool Value)` | `void` |
| `void SetIsArray(bool Value)` | `void` |
| `void SetItem(int i, IsgcObjectJSON aValue)` | `void` |
| `void SetNode(string aName, IsgcObjectJSON aValue)` | `void` |
| `void SetStrictMode(bool Value)` | `void` |

