# TsgcBusyOverlayController

namespace: esegece.sgcNavigation
assembly: esegece.sgcNavigation

## Properties

| Property | Type |
| --- | --- |
| `bool Animate { get; set; }` | `bool` |
| `int BusyCount { get; }` | `int` |
| `bool Cancelled { get; }` | `bool` |
| `int Delay { get; set; }` | `int` |
| `bool Dim { get; set; }` | `bool` |
| `IsgcBusyOverlayHost Host { get; }` | [IsgcBusyOverlayHost](IsgcBusyOverlayHost.md) |
| `TsgcBusyOverlayPart Hot { get; }` | [TsgcBusyOverlayPart](TsgcBusyOverlayPart.md) |
| `TsgcBusyOverlayLayout Layout { get; }` | [TsgcBusyOverlayLayout](TsgcBusyOverlayLayout.md) |
| `string Message { get; set; }` | `string` |
| `TsgcUINotifyEvent OnCancel { get; set; }` | [TsgcUINotifyEvent](TsgcUINotifyEvent.md) |
| `TsgcUINotifyEvent OnHide { get; set; }` | [TsgcUINotifyEvent](TsgcUINotifyEvent.md) |
| `TsgcUINotifyEvent OnShow { get; set; }` | [TsgcUINotifyEvent](TsgcUINotifyEvent.md) |
| `double Opacity { get; }` | `double` |
| `double Phase { get; }` | `double` |
| `int Progress { get; set; }` | `int` |
| `bool ShowCancel { get; set; }` | `bool` |
| `int TimerInterval { get; }` | `int` |
| `bool Visible { get; }` | `bool` |

## Methods

| Method | Returns |
| --- | --- |
| `void AssignLayout(TsgcBusyOverlayLayout aLayout)` | `void` |
| `int BeginBusy(string aMessage)` | `int` |
| `IDisposable Busy(string aMessage)` | `IDisposable` |
| `void Cancel()` | `void` |
| `string DisplayMessage()` | `string` |
| `void Dispose()` | `void` |
| `int EndBusy()` | `int` |
| `TsgcBusyOverlayPart HitTest(int X, int Y)` | [TsgcBusyOverlayPart](TsgcBusyOverlayPart.md) |
| `bool IsBusy()` | `bool` |
| `bool KeyDown(TsgcBusyOverlayKey aKey)` | `bool` |
| `void PointerDown(int X, int Y)` | `void` |
| `void PointerLeave()` | `void` |
| `void PointerMove(int X, int Y)` | `void` |
| `void PointerUp(int X, int Y)` | `void` |
| `void Reset()` | `void` |
| `Task<bool> RunAsync(Func<TsgcBusyOverlayController, Task> aWork, string aMessage)` | `Task<bool>` |
| `void Tick(uint aNowMs)` | `void` |
| `bool UseAnimation()` | `bool` |

