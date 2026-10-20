# TsgcDiagramItem

namespace: esegece.sgcDiagram
assembly: esegece.sgcDiagram

## Properties

| Property | Type |
| --- | --- |
| `TsgcDiagramCollection Collection { get; }` | [TsgcDiagramCollection](TsgcDiagramCollection.md) |
| `string Data { get; set; }` | `string` |
| `TsgcDiagramDocument Document { get; }` | [TsgcDiagramDocument](TsgcDiagramDocument.md) |
| `string Id { get; set; }` | `string` |
| `int Index { get; set; }` | `int` |
| `string Layer { get; set; }` | `string` |
| `bool Locked { get; set; }` | `bool` |
| `TsgcDiagramRect RouteOldBounds { get; }` | [TsgcDiagramRect](TsgcDiagramRect.md) |
| `bool Selected { get; set; }` | `bool` |
| `int Slot { get; }` | `int` |
| `TsgcDiagramStyle Style { get; set; }` | [TsgcDiagramStyle](TsgcDiagramStyle.md) |
| `int Tag { get; set; }` | `int` |

## Methods

| Method | Returns |
| --- | --- |
| `void Assign(object Source)` | `void` |
| `void Free()` | `void` |
| `bool IsLocked()` | `bool` |
| `bool IsVisible()` | `bool` |
| `TsgcDiagramRect ItemBounds()` | [TsgcDiagramRect](TsgcDiagramRect.md) |

