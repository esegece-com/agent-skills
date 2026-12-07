# TsgcAvaloniaFormFrame

namespace: esegece.sgcUICore
assembly: esegece.sgcUICore.Avalonia

## Properties

| Property | Type |
| --- | --- |
| `TsgcUIFrameCaptionAlignment CaptionAlignment { get; set; }` | [TsgcUIFrameCaptionAlignment](TsgcUIFrameCaptionAlignment.md) |
| `object ClientContent { get; }` | `object` |
| `bool Enabled { get; set; }` | `bool` |
| `TsgcUIARGBBuffer Icon { get; set; }` | [TsgcUIARGBBuffer](TsgcUIARGBBuffer.md) |
| `bool IsApplied { get; }` | `bool` |
| `TsgcUIFormFrameModel Model { get; }` | [TsgcUIFormFrameModel](TsgcUIFormFrameModel.md) |
| `Border Root { get; }` | `Border` |
| `bool ShowCaption { get; set; }` | `bool` |
| `bool ShowIcon { get; set; }` | `bool` |
| `TsgcUITheme Theme { get; set; }` | [TsgcUITheme](TsgcUITheme.md) |
| `TsgcAvaloniaFormTitleBar TitleBar { get; }` | `TsgcAvaloniaFormTitleBar` |
| `object TitleBarContent { get; set; }` | `object` |
| `double TitleBarContentWidth { get; set; }` | `double` |
| `int TitleBarHeight { get; set; }` | `int` |
| `Window Window { get; }` | `Window` |

## Events

| Event | Handler |
| --- | --- |
| `HitTest` | [TsgcUIFrameHitTestEvent](TsgcUIFrameHitTestEvent.md) |

## Methods

| Method | Returns |
| --- | --- |
| `void Detach()` | `void` |
| `TsgcUIFrameHit HitTestPoint(double aX, double aY)` | [TsgcUIFrameHit](TsgcUIFrameHit.md) |
| `bool PerformButton(TsgcUIFrameButton aButton)` | `bool` |

