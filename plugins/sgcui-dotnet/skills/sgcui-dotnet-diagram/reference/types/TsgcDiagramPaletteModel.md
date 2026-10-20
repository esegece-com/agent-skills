# TsgcDiagramPaletteModel

namespace: esegece.sgcDiagram
assembly: esegece.sgcDiagram

## Properties

| Property | Type |
| --- | --- |
| `int CategoryCount { get; }` | `int` |
| `int CellHeight { get; }` | `int` |
| `int CellWidth { get; }` | `int` |
| `int Columns { get; }` | `int` |
| `int ContentHeight { get; }` | `int` |
| `bool Dragging { get; }` | `bool` |
| `int Height { get; }` | `int` |
| `TsgcDiagramPaletteHit Hover { get; }` | [TsgcDiagramPaletteHit](TsgcDiagramPaletteHit.md) |
| `int HoverIndex { get; }` | `int` |
| `int IconSize { get; set; }` | `int` |
| `int ItemIndex { get; set; }` | `int` |
| `TsgcDiagramPaletteItems Items { get; set; }` | [TsgcDiagramPaletteItems](TsgcDiagramPaletteItems.md) |
| `string[] Libraries { get; set; }` | `string[]` |
| `TsgcUINotifyEvent OnChange { get; set; }` | [TsgcUINotifyEvent](TsgcUINotifyEvent.md) |
| `TsgcDiagramPaletteItemEvent OnItemClick { get; set; }` | [TsgcDiagramPaletteItemEvent](TsgcDiagramPaletteItemEvent.md) |
| `TsgcDiagramPaletteDragEvent OnStartDrag { get; set; }` | [TsgcDiagramPaletteDragEvent](TsgcDiagramPaletteDragEvent.md) |
| `TsgcDiagramPainter Painter { get; }` | [TsgcDiagramPainter](TsgcDiagramPainter.md) |
| `double Scale { get; set; }` | `double` |
| `int ScrollOffset { get; set; }` | `int` |
| `string SearchText { get; set; }` | `string` |
| `bool ShowCaptions { get; set; }` | `bool` |
| `TsgcUITheme Theme { get; set; }` | [TsgcUITheme](TsgcUITheme.md) |
| `int VisibleItemCount { get; }` | `int` |
| `int Width { get; }` | `int` |

## Methods

| Method | Returns |
| --- | --- |
| `string GetCategory(int aIndex)` | `string` |
| `bool GetCollapsed(string aCategory)` | `bool` |
| `TsgcDiagramRect HeaderBounds(string aCategory)` | [TsgcDiagramRect](TsgcDiagramRect.md) |
| `TsgcDiagramPaletteHit HitTest(double aX, double aY)` | [TsgcDiagramPaletteHit](TsgcDiagramPaletteHit.md) |
| `bool IconReady(int aIndex)` | `bool` |
| `TsgcDiagramRect ItemBounds(int aIndex)` | [TsgcDiagramRect](TsgcDiagramRect.md) |
| `void LoadDefaultItems()` | `void` |
| `void LoadLibrary(string aLibrary)` | `void` |
| `int MaxScroll()` | `int` |
| `void MouseDown(double aX, double aY)` | `void` |
| `void MouseLeave()` | `void` |
| `void MouseMove(double aX, double aY)` | `void` |
| `void MouseUp(double aX, double aY)` | `void` |
| `void Paint(TsgcUICanvas aCanvas)` | `void` |
| `void PaintIcon(TsgcUICanvas aCanvas, int aIndex, int aLeft, int aTop, int aSize)` | `void` |
| `string Payload(int aIndex)` | `string` |
| `void ScrollBy(int aDelta)` | `void` |
| `void SetCollapsed(string aCategory, bool aValue)` | `void` |
| `void SetSize(int aWidth, int aHeight)` | `void` |
| `void ToggleCategory(string aCategory)` | `void` |

