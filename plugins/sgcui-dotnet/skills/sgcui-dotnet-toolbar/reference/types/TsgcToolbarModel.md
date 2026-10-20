# TsgcToolbarModel

namespace: esegece.sgcToolbar
assembly: esegece.sgcToolbar

## Properties

| Property | Type |
| --- | --- |
| `uint AccentColor { get; set; }` | `uint` |
| `int ButtonSize { get; set; }` | `int` |
| `TsgcToolbarCommandSource CommandSource { get; }` | [TsgcToolbarCommandSource](TsgcToolbarCommandSource.md) |
| `int FocusedIndex { get; set; }` | `int` |
| `bool HasOverflow { get; }` | `bool` |
| `int HotIndex { get; set; }` | `int` |
| `TsgcToolbarItems Items { get; set; }` | [TsgcToolbarItems](TsgcToolbarItems.md) |
| `TsgcUINotifyEvent OnChange { get; set; }` | [TsgcUINotifyEvent](TsgcUINotifyEvent.md) |
| `TsgcToolbarImageEvent OnGetImage { get; set; }` | [TsgcToolbarImageEvent](TsgcToolbarImageEvent.md) |
| `int OverflowCount { get; }` | `int` |
| `TsgcUIRect OverflowRect { get; }` | [TsgcUIRect](TsgcUIRect.md) |
| `object Owner { get; set; }` | `object` |
| `int Padding { get; set; }` | `int` |
| `int PressedIndex { get; set; }` | `int` |
| `bool ShowCaptions { get; set; }` | `bool` |
| `int Spacing { get; set; }` | `int` |
| `TsgcUITheme Theme { get; set; }` | [TsgcUITheme](TsgcUITheme.md) |

## Methods

| Method | Returns |
| --- | --- |
| `void Assign(object Source)` | `void` |
| `void BeginUpdate()` | `void` |
| `void EndUpdate()` | `void` |
| `uint GetAccent()` | `uint` |
| `bool HasIcon(TsgcToolbarItem aItem)` | `bool` |
| `int HitTest(double aX, double aY)` | `int` |
| `void Layout(int aWidth, int aHeight, double aScale, TsgcUICanvas aCanvas)` | `void` |
| `void Layout(int aWidth, int aHeight, double aScale, TsgcToolbarMeasureEvent aMeasure)` | `void` |
| `TsgcToolbarItem OverflowItem(int Index)` | [TsgcToolbarItem](TsgcToolbarItem.md) |
| `void Render(TsgcUICanvas aCanvas, int aWidth, int aHeight, double aScale)` | `void` |
| `void SaveToSVG(Stream aStream, int aWidth, int aHeight, double aScale)` | `void` |
| `void SaveToSVG(string aFileName, int aWidth, int aHeight, double aScale)` | `void` |
| `bool ShowsCaption(TsgcToolbarItem aItem)` | `bool` |

