# TsgcUIPageSource

namespace: esegece.sgcUICore
assembly: esegece.sgcUICore

## Properties

| Property | Type |
| --- | --- |
| `bool Active { get; }` | `bool` |
| `string Description { get; }` | `string` |
| `int PageCount { get; }` | `int` |
| `TsgcUIPageSettings Settings { get; }` | [TsgcUIPageSettings](TsgcUIPageSettings.md) |
| `string Title { get; }` | `string` |

## Methods

| Method | Returns |
| --- | --- |
| `void BeginDocument(TsgcUIPageSettings aSettings)` | `void` |
| `void EndDocument()` | `void` |
| `double LayoutScale(double aNaturalWidth, double aNaturalHeight)` | `double` |
| `void RenderPage(int aIndex, TsgcUICanvas aCanvas, double aScale)` | `void` |

