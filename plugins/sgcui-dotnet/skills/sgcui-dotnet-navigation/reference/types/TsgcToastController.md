# TsgcToastController

namespace: esegece.sgcNavigation
assembly: esegece.sgcNavigation

## Properties

| Property | Type |
| --- | --- |
| `bool Animate { get; set; }` | `bool` |
| `bool AutoShow { get; set; }` | `bool` |
| `int Duration { get; set; }` | `int` |
| `TsgcToast this[int aIndex] { get; }` | [TsgcToast](TsgcToast.md) |
| `int Margin { get; set; }` | `int` |
| `bool MarkReadOnClick { get; set; }` | `bool` |
| `int MaxVisible { get; set; }` | `int` |
| `TsgcNotificationModel Model { get; set; }` | `TsgcNotificationModel` |
| `TsgcToastActionEvent OnAction { get; set; }` | [TsgcToastActionEvent](TsgcToastActionEvent.md) |
| `TsgcToastEvent OnToastClick { get; set; }` | [TsgcToastEvent](TsgcToastEvent.md) |
| `TsgcToastCloseEvent OnToastClose { get; set; }` | [TsgcToastCloseEvent](TsgcToastCloseEvent.md) |
| `TsgcToastEvent OnToastShow { get; set; }` | [TsgcToastEvent](TsgcToastEvent.md) |
| `bool PauseOnHover { get; set; }` | `bool` |
| `bool Paused { get; }` | `bool` |
| `TsgcToastPosition Position { get; set; }` | [TsgcToastPosition](TsgcToastPosition.md) |
| `TsgcNotificationPreferences Preferences { get; set; }` | `TsgcNotificationPreferences` |
| `bool ShowClose { get; set; }` | `bool` |
| `int Spacing { get; set; }` | `int` |
| `TsgcNotificationSeverities StickySeverities { get; set; }` | [TsgcNotificationSeverities](TsgcNotificationSeverities.md) |
| `int TimerInterval { get; }` | `int` |
| `int Width { get; set; }` | `int` |

## Methods

| Method | Returns |
| --- | --- |
| `void Click(TsgcToast aToast, int X, int Y)` | `void` |
| `void Close(TsgcToast aToast, TsgcToastCloseReason aReason)` | `void` |
| `void CloseAll()` | `void` |
| `int Count()` | `int` |
| `void Dispose()` | `void` |
| `void ExecuteAction(TsgcToast aToast, int aIndex)` | `void` |
| `TsgcToast FindByNotification(string aId)` | [TsgcToast](TsgcToast.md) |
| `TsgcToastHit HitTest(TsgcToast aToast, int X, int Y)` | [TsgcToastHit](TsgcToastHit.md) |
| `void Layout()` | `void` |
| `void PointerLeave(TsgcToast aToast)` | `void` |
| `void PointerMove(TsgcToast aToast, int X, int Y)` | `void` |
| `int QueueCount()` | `int` |
| `TsgcToast Queued(int aIndex)` | [TsgcToast](TsgcToast.md) |
| `TsgcToast Show(string aTitle, string aBody, TsgcNotificationSeverity aSeverity, int aDuration, int aImageIndex)` | [TsgcToast](TsgcToast.md) |
| `TsgcToast ShowNotification(TsgcNotificationItem aItem)` | [TsgcToast](TsgcToast.md) |
| `void Tick(uint aNowMs)` | `void` |

