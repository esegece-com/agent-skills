# TsgcAvaloniaLayoutItem

namespace: esegece.sgcEditors
assembly: esegece.sgcEditors.Avalonia

## Properties

| Property | Type |
| --- | --- |
| `int ActiveTab { get; set; }` | `int` |
| `string Badge { get; set; }` | `string` |
| `TsgcUIRect Bounds { get; set; }` | [TsgcUIRect](TsgcUIRect.md) |
| `string Caption { get; set; }` | `string` |
| `TsgcLayoutCaptionPosition CaptionPosition { get; set; }` | [TsgcLayoutCaptionPosition](TsgcLayoutCaptionPosition.md) |
| `TsgcUIRect CaptionRect { get; set; }` | [TsgcUIRect](TsgcUIRect.md) |
| `TsgcLayoutItems Collection { get; set; }` | [TsgcLayoutItems](TsgcLayoutItems.md) |
| `int ColumnSpan { get; set; }` | `int` |
| `int Columns { get; set; }` | `int` |
| `Control Control { get; set; }` | `Control` |
| `TsgcUIRect ControlRect { get; set; }` | [TsgcUIRect](TsgcUIRect.md) |
| `TsgcLayoutDirection Direction { get; set; }` | [TsgcLayoutDirection](TsgcLayoutDirection.md) |
| `string DisplayName { get; }` | `string` |
| `TsgcLayoutHAlign HAlign { get; set; }` | [TsgcLayoutHAlign](TsgcLayoutHAlign.md) |
| `TsgcUIRect HeaderRect { get; set; }` | [TsgcUIRect](TsgcUIRect.md) |
| `int Height { get; set; }` | `int` |
| `int Index { get; set; }` | `int` |
| `bool IsShown { get; set; }` | `bool` |
| `TsgcLayoutItems Items { get; }` | [TsgcLayoutItems](TsgcLayoutItems.md) |
| `TsgcLayoutItemKind Kind { get; set; }` | [TsgcLayoutItemKind](TsgcLayoutItemKind.md) |
| `TsgcAvaloniaLayoutControl Layout { get; }` | `TsgcAvaloniaLayoutControl` |
| `int MaxHeight { get; set; }` | `int` |
| `int MaxWidth { get; set; }` | `int` |
| `int MinHeight { get; set; }` | `int` |
| `int MinWidth { get; set; }` | `int` |
| `TsgcLayoutModel Model { get; }` | [TsgcLayoutModel](TsgcLayoutModel.md) |
| `string Name { get; set; }` | `string` |
| `TsgcLayoutItem Parent { get; }` | [TsgcLayoutItem](TsgcLayoutItem.md) |
| `bool Required { get; set; }` | `bool` |
| `bool ShowBorder { get; set; }` | `bool` |
| `bool UserHidden { get; set; }` | `bool` |
| `TsgcLayoutVAlign VAlign { get; set; }` | [TsgcLayoutVAlign](TsgcLayoutVAlign.md) |
| `bool Visible { get; set; }` | `bool` |
| `int Width { get; set; }` | `int` |

## Methods

| Method | Returns |
| --- | --- |
| `void Assign(TsgcLayoutItem aSource)` | `void` |
| `void DoMeasureControl(out double aWidth, out double aHeight)` | `void` |
| `bool HasControl()` | `bool` |
| `bool IsContainer()` | `bool` |
| `string ToString()` | `string` |

