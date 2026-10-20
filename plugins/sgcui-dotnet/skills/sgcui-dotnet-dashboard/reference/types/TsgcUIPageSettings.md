# TsgcUIPageSettings

namespace: esegece.sgcUICore
assembly: esegece.sgcUICore

## Properties

| Property | Type |
| --- | --- |
| `double CustomHeight { get; set; }` | `double` |
| `double CustomWidth { get; set; }` | `double` |
| `string FooterText { get; set; }` | `string` |
| `uint HeaderColor { get; set; }` | `uint` |
| `double HeaderFontSize { get; set; }` | `double` |
| `string HeaderText { get; set; }` | `string` |
| `string Language { get; set; }` | `string` |
| `double MarginBottom { get; set; }` | `double` |
| `double MarginLeft { get; set; }` | `double` |
| `double MarginRight { get; set; }` | `double` |
| `double MarginTop { get; set; }` | `double` |
| `TsgcUIPageOrientation Orientation { get; set; }` | [TsgcUIPageOrientation](TsgcUIPageOrientation.md) |
| `TsgcUIPaperKind Paper { get; set; }` | [TsgcUIPaperKind](TsgcUIPaperKind.md) |
| `int RasterDPI { get; set; }` | `int` |
| `int ScalePercent { get; set; }` | `int` |
| `TsgcUIPageScaling Scaling { get; set; }` | [TsgcUIPageScaling](TsgcUIPageScaling.md) |
| `string Title { get; set; }` | `string` |

## Events

| Event | Handler |
| --- | --- |
| `Changed` | `EventHandler` |

## Methods

| Method | Returns |
| --- | --- |
| `void Assign(TsgcUIPageSettings aSource)` | `void` |
| `TsgcUIRect ContentRect()` | [TsgcUIRect](TsgcUIRect.md) |
| `string ExpandTokens(string aText, int aPage, int aPages, string aTitle)` | `string` |
| `double PageHeightMM()` | `double` |
| `int PageHeightPx(double aDPI)` | `int` |
| `double PageWidthMM()` | `double` |
| `int PageWidthPx(double aDPI)` | `int` |

