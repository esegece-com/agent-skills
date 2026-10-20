# TsgcStatusBarModel

namespace: esegece.sgcToolbar
assembly: esegece.sgcToolbar

## Properties

| Property | Type |
| --- | --- |
| `uint AccentColor { get; set; }` | `uint` |
| `TsgcUIRect GripRect { get; }` | [TsgcUIRect](TsgcUIRect.md) |
| `TsgcUINotifyEvent OnChange { get; set; }` | [TsgcUINotifyEvent](TsgcUINotifyEvent.md) |
| `object Owner { get; set; }` | `object` |
| `TsgcStatusBarPanels Panels { get; set; }` | [TsgcStatusBarPanels](TsgcStatusBarPanels.md) |
| `bool SizeGrip { get; set; }` | `bool` |
| `TsgcUITheme Theme { get; set; }` | [TsgcUITheme](TsgcUITheme.md) |

## Methods

| Method | Returns |
| --- | --- |
| `void Assign(object Source)` | `void` |
| `void BeginUpdate()` | `void` |
| `void EndUpdate()` | `void` |
| `uint GetAccent()` | `uint` |
| `uint GetIndicatorColor(TsgcStatusIndicatorState aState)` | `uint` |
| `int HitTest(double aX, double aY)` | `int` |
| `void Layout(int aWidth, int aHeight, double aScale, TsgcUICanvas aCanvas)` | `void` |
| `void Layout(int aWidth, int aHeight, double aScale, TsgcToolbarMeasureEvent aMeasure)` | `void` |
| `void Lock()` | `void` |
| `void Render(TsgcUICanvas aCanvas, int aWidth, int aHeight, double aScale)` | `void` |
| `void SaveToSVG(Stream aStream, int aWidth, int aHeight, double aScale)` | `void` |
| `void SaveToSVG(string aFileName, int aWidth, int aHeight, double aScale)` | `void` |
| `void SetIndicator(int aIndex, TsgcStatusIndicatorState aState)` | `void` |
| `void SetPanelText(int aIndex, string aText)` | `void` |
| `void SetPanelVisible(int aIndex, bool aValue)` | `void` |
| `void SetProgress(int aIndex, int aValue)` | `void` |
| `void Unlock()` | `void` |

