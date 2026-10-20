# TsgcEditorsPainter

namespace: esegece.sgcEditors
assembly: esegece.sgcEditors

## Properties

| Property | Type |
| --- | --- |
| `uint AccentColor { get; }` | `uint` |
| `TsgcEditorsColors Colors { get; }` | `TsgcEditorsColors` |
| `bool Enabled { get; }` | `bool` |
| `double FrameRadius { get; }` | `double` |
| `double Scale { get; }` | `double` |
| `TsgcUITheme Theme { get; }` | [TsgcUITheme](TsgcUITheme.md) |

## Methods

| Method | Returns |
| --- | --- |
| `void DrawButtonFace(TsgcUICanvas aCanvas, TsgcUIRect aRect, bool aHot, bool aPressed)` | `void` |
| `void DrawButtonGlyph(TsgcUICanvas aCanvas, TsgcUIRect aRect, TsgcEditorButtonKind aKind, uint aColor)` | `void` |
| `void DrawChevron(TsgcUICanvas aCanvas, TsgcUIRect aRect, TsgcEditorChevron aDirection, uint aColor)` | `void` |
| `void DrawErrorFrame(TsgcUICanvas aCanvas, TsgcUIRect aRect, double aRadius)` | `void` |
| `void DrawFocusRing(TsgcUICanvas aCanvas, TsgcUIRect aRect, double aRadius)` | `void` |
| `void DrawFrame(TsgcUICanvas aCanvas, TsgcUIRect aRect, bool aHot, bool aFocused)` | `void` |
| `void DrawSpinArrows(TsgcUICanvas aCanvas, TsgcUIRect aRect, int aHotButton, int aPressedButton)` | `void` |
| `double Px(double aValue)` | `double` |
| `void Setup(TsgcUITheme aTheme, uint aAccentColor, bool aEnabled, double aScale)` | `void` |

