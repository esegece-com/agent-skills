# TsgcGridBands

namespace: esegece.sgcGrid
assembly: esegece.sgcGrid

## Properties

| Property | Type |
| --- | --- |
| `int Count { get; }` | `int` |
| `TsgcGridBand this[int Index] { get; set; }` | `TsgcGridBand` |
| `TsgcUINotifyEvent OnChange { get; set; }` | [TsgcUINotifyEvent](TsgcUINotifyEvent.md) |
| `object Owner { get; }` | `object` |
| `uint Version { get; }` | `uint` |

## Methods

| Method | Returns |
| --- | --- |
| `TsgcGridBand Add()` | `TsgcGridBand` |
| `TsgcGridBand Add(string aCaption, int aParentBand)` | `TsgcGridBand` |
| `void Assign(TsgcGridBands Source)` | `void` |
| `void BeginUpdate()` | `void` |
| `void Clear()` | `void` |
| `void Delete(int Index)` | `void` |
| `void EndUpdate()` | `void` |
| `int IndexOf(TsgcGridBand aItem)` | `int` |
| `bool IsAncestor(int aAncestor, int aBand)` | `bool` |
| `int Level(int aBand)` | `int` |
| `int LevelCount()` | `int` |

