# TsgcAvaloniaNavigationTabbedWindow

namespace: esegece.sgcNavigation
assembly: esegece.sgcNavigation.Avalonia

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
| `Border Root { get; }` | `Border` |
| `bool ShowCaption { get; set; }` | `bool` |
| `bool ShowIcon { get; set; }` | `bool` |
| `TsgcAvaloniaNavigationTabs Tabs { get; set; }` | `TsgcAvaloniaNavigationTabs` |
| `bool TabsInTitleBar { get; }` | `bool` |
| `TsgcAvaloniaNavigationTearOffMode TearOffMode { get; set; }` | [TsgcAvaloniaNavigationTearOffMode](TsgcAvaloniaNavigationTearOffMode.md) |
| `TsgcUITheme Theme { get; set; }` | [TsgcUITheme](TsgcUITheme.md) |
| `TsgcAvaloniaFormTitleBar TitleBar { get; }` | [TsgcAvaloniaFormTitleBar](TsgcAvaloniaFormTitleBar.md) |
| `object TitleBarContent { get; set; }` | `object` |
| `double TitleBarContentWidth { get; set; }` | `double` |
| `int TitleBarHeight { get; set; }` | `int` |
| `TsgcAvaloniaNavigationTabbedTitleHost TitleHost { get; }` | `TsgcAvaloniaNavigationTabbedTitleHost` |
| `Window Window { get; }` | `Window` |

## Events

| Event | Handler |
| --- | --- |
| `CreateTearOffWindow` | `EventHandler<TsgcAvaloniaNavigationCreateTearOffWindowEventArgs>` |
| `HitTest` | [TsgcUIFrameHitTestEvent](TsgcUIFrameHitTestEvent.md) |

## Methods

| Method | Returns |
| --- | --- |
| `void Detach()` | `void` |
| `void Dispose()` | `void` |
| `TsgcUIFrameHit HitTestPoint(double aX, double aY)` | [TsgcUIFrameHit](TsgcUIFrameHit.md) |
| `int InsertIndexAt(PixelPoint aScreen)` | `int` |
| `bool MoveTab(int aIndex, TsgcAvaloniaNavigationTabbedWindow aTarget, int aInsertIndex)` | `bool` |
| `bool PerformButton(TsgcUIFrameButton aButton)` | `bool` |
| `bool StripContains(PixelPoint aScreen)` | `bool` |
| `bool TabsHitTest(double aX, double aY)` | `bool` |
| `bool TearOff(int aIndex, PixelPoint aScreenPoint)` | `bool` |

