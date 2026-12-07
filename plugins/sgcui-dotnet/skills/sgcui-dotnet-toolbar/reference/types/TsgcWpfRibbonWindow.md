# TsgcWpfRibbonWindow

namespace: esegece.sgcToolbar
assembly: esegece.sgcToolbar.Wpf

## Properties

| Property | Type |
| --- | --- |
| `TsgcUIFrameCaptionAlignment CaptionAlignment { get; set; }` | [TsgcUIFrameCaptionAlignment](TsgcUIFrameCaptionAlignment.md) |
| `object ClientContent { get; }` | `object` |
| `bool Enabled { get; set; }` | `bool` |
| `bool IsApplied { get; }` | `bool` |
| `bool IsDisposed { get; }` | `bool` |
| `bool IsHooked { get; }` | `bool` |
| `TsgcUIFormFrameModel Model { get; }` | [TsgcUIFormFrameModel](TsgcUIFormFrameModel.md) |
| `bool QATInTitleBar { get; }` | `bool` |
| `TsgcWpfRibbon Ribbon { get; set; }` | `TsgcWpfRibbon` |
| `Border Root { get; }` | `Border` |
| `bool ShowCaption { get; set; }` | `bool` |
| `bool ShowIcon { get; set; }` | `bool` |
| `TsgcUITheme Theme { get; set; }` | [TsgcUITheme](TsgcUITheme.md) |
| `TsgcWpfFormTitleBar TitleBar { get; }` | [TsgcWpfFormTitleBar](TsgcWpfFormTitleBar.md) |
| `object TitleBarContent { get; set; }` | `object` |
| `double TitleBarContentWidth { get; set; }` | `double` |
| `int TitleBarHeight { get; set; }` | `int` |
| `TsgcWpfRibbonTitleBarQAT TitleBarQAT { get; }` | `TsgcWpfRibbonTitleBarQAT` |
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

