# TsgcGridNames

namespace: esegece.sgcGrid
assembly: esegece.sgcGrid

## Properties

| Property | Type |
| --- | --- |
| `TsgcGridName this[int aIndex] { get; }` | `TsgcGridName` |

## Methods

| Method | Returns |
| --- | --- |
| `int Add(string aName, string aDefinition, int aSheet)` | `int` |
| `void Clear()` | `void` |
| `int Count()` | `int` |
| `bool Delete(int aIndex)` | `bool` |
| `int IndexOf(string aName, int aSheet)` | `int` |
| `bool Rename(int aIndex, string aNewName)` | `bool` |
| `bool Resolve(TsgcGridSheet aSheet, string aName, out string aDefinition)` | `bool` |
| `bool SetDefinition(int aIndex, string aDefinition)` | `bool` |

