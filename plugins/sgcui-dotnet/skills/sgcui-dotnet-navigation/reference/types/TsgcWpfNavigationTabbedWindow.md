# TsgcWpfNavigationTabbedWindow

namespace: esegece.sgcNavigation
assembly: esegece.sgcNavigation.Wpf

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
| `Border Root { get; }` | `Border` |
| `bool ShowCaption { get; set; }` | `bool` |
| `bool ShowIcon { get; set; }` | `bool` |
| `TsgcWpfNavigationTabs Tabs { get; set; }` | `TsgcWpfNavigationTabs` |
| `bool TabsInTitleBar { get; }` | `bool` |
| `TsgcWpfNavigationTearOffMode TearOffMode { get; set; }` | [TsgcWpfNavigationTearOffMode](TsgcWpfNavigationTearOffMode.md) |
| `TsgcUITheme Theme { get; set; }` | [TsgcUITheme](TsgcUITheme.md) |
| `TsgcWpfFormTitleBar TitleBar { get; }` | [TsgcWpfFormTitleBar](TsgcWpfFormTitleBar.md) |
| `object TitleBarContent { get; set; }` | `object` |
| `double TitleBarContentWidth { get; set; }` | `double` |
| `int TitleBarHeight { get; set; }` | `int` |
| `TsgcWpfNavigationTabbedTitleHost TitleHost { get; }` | `TsgcWpfNavigationTabbedTitleHost` |
| `Window Window { get; }` | `Window` |

## Events

| Event | Handler |
| --- | --- |
| `CreateTearOffWindow` | `EventHandler<TsgcWpfNavigationCreateTearOffWindowEventArgs>` |
| `HitTest` | [TsgcUIFrameHitTestEvent](TsgcUIFrameHitTestEvent.md) |

## Methods

| Method | Returns |
| --- | --- |
| `void Detach()` | `void` |
| `void Dispose()` | `void` |
| `TsgcUIFrameHit HitTestPoint(double aX, double aY)` | [TsgcUIFrameHit](TsgcUIFrameHit.md) |
| `int InsertIndexAt(Point aScreen)` | `int` |
| `bool MoveTab(int aIndex, TsgcWpfNavigationTabbedWindow aTarget, int aInsertIndex)` | `bool` |
| `bool PerformButton(TsgcUIFrameButton aButton)` | `bool` |
| `bool StripContains(Point aScreen)` | `bool` |
| `bool TabsHitTest(double aX, double aY)` | `bool` |
| `bool TearOff(int aIndex, Point aScreenPoint)` | `bool` |

