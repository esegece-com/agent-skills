# TsgcGridWorkbook

namespace: esegece.sgcGrid
assembly: esegece.sgcGrid

## Properties

| Property | Type |
| --- | --- |
| `bool DynamicArrays { get; set; }` | `bool` |
| `TsgcGridSheet this[int aIndex] { get; }` | [TsgcGridSheet](TsgcGridSheet.md) |
| `TsgcGridNames Names { get; }` | [TsgcGridNames](TsgcGridNames.md) |
| `TsgcUINotifyEvent OnChange { get; set; }` | [TsgcUINotifyEvent](TsgcUINotifyEvent.md) |
| `object XLSXExtension { get; set; }` | `object` |

## Methods

| Method | Returns |
| --- | --- |
| `int Add(string aName)` | `int` |
| `void AdjustReferences(int aSheet, bool aRows, int aAt, int aCount)` | `void` |
| `int Count()` | `int` |
| `bool Delete(int aIndex)` | `bool` |
| `void Dispose()` | `void` |
| `int IndexOf(string aName)` | `int` |
| `int Insert(int aIndex, string aName)` | `int` |
| `bool Move(int aFrom, int aTo)` | `bool` |
| `void Recalculate()` | `void` |
| `bool Rename(int aIndex, string aName)` | `bool` |
| `void Reset()` | `void` |

