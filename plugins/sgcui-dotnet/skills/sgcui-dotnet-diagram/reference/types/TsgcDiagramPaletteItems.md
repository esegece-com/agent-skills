# TsgcDiagramPaletteItems

namespace: esegece.sgcDiagram
assembly: esegece.sgcDiagram

## Properties

| Property | Type |
| --- | --- |
| `int Count { get; }` | `int` |
| `TsgcDiagramPaletteItem this[int aIndex] { get; }` | [TsgcDiagramPaletteItem](TsgcDiagramPaletteItem.md) |
| `TsgcDiagramPaletteModel Model { get; }` | [TsgcDiagramPaletteModel](TsgcDiagramPaletteModel.md) |
| `object Owner { get; }` | `object` |

## Methods

| Method | Returns |
| --- | --- |
| `TsgcDiagramPaletteItem Add()` | [TsgcDiagramPaletteItem](TsgcDiagramPaletteItem.md) |
| `TsgcDiagramPaletteItem AddFragment(string aCategory, string aCaption, string aFragment)` | [TsgcDiagramPaletteItem](TsgcDiagramPaletteItem.md) |
| `TsgcDiagramPaletteItem AddShape(string aCategory, string aCaption, TsgcDiagramShape aShape, double aWidth, double aHeight, string aText)` | [TsgcDiagramPaletteItem](TsgcDiagramPaletteItem.md) |
| `void Assign(object Source)` | `void` |
| `void BeginUpdate()` | `void` |
| `void Clear()` | `void` |
| `void Delete(int aIndex)` | `void` |
| `void EndUpdate()` | `void` |
| `IEnumerator<TsgcDiagramPaletteItem> GetEnumerator()` | `IEnumerator<TsgcDiagramPaletteItem>` |

