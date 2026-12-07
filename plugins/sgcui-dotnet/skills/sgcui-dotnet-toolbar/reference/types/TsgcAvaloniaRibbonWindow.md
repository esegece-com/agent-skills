# TsgcAvaloniaRibbonWindow

namespace: esegece.sgcToolbar
assembly: esegece.sgcToolbar.Avalonia

## Properties

| Property | Type |
| --- | --- |
| `TsgcUIFrameCaptionAlignment CaptionAlignment { get; set; }` | [TsgcUIFrameCaptionAlignment](TsgcUIFrameCaptionAlignment.md) |
| `object ClientContent { get; }` | `object` |
| `bool Enabled { get; set; }` | `bool` |
| `TsgcUIARGBBuffer Icon { get; set; }` | [TsgcUIARGBBuffer](TsgcUIARGBBuffer.md) |
| `bool IsApplied { get; }` | `bool` |
| `bool IsDisposed { get; }` | `bool` |
| `TsgcUIFormFrameModel Model { get; }` | [TsgcUIFormFrameModel](TsgcUIFormFrameModel.md) |
| `bool QATInTitleBar { get; }` | `bool` |
| `TsgcAvaloniaRibbon Ribbon { get; set; }` | `TsgcAvaloniaRibbon` |
| `Border Root { get; }` | `Border` |
| `bool ShowCaption { get; set; }` | `bool` |
| `bool ShowIcon { get; set; }` | `bool` |
| `TsgcUITheme Theme { get; set; }` | [TsgcUITheme](TsgcUITheme.md) |
| `TsgcAvaloniaFormTitleBar TitleBar { get; }` | [TsgcAvaloniaFormTitleBar](TsgcAvaloniaFormTitleBar.md) |
| `object TitleBarContent { get; set; }` | `object` |
| `double TitleBarContentWidth { get; set; }` | `double` |
| `int TitleBarHeight { get; set; }` | `int` |
| `TsgcAvaloniaRibbonTitleBarQAT TitleBarQAT { get; }` | `TsgcAvaloniaRibbonTitleBarQAT` |
| `Window Window { get; }` | `Window` |

## Events

| Event | Handler |
| --- | --- |
| `HitTest` | [TsgcUIFrameHitTestEvent](TsgcUIFrameHitTestEvent.md) |

## Methods

| Method | Returns |
| --- | --- |
| `void Detach()` | `void` |
| `void Dispose()` | `void` |
| `TsgcUIFrameHit HitTestPoint(double aX, double aY)` | [TsgcUIFrameHit](TsgcUIFrameHit.md) |
| `bool PerformButton(TsgcUIFrameButton aButton)` | `bool` |

