# TsgcWinFormsToastManager

namespace: esegece.sgcNavigation
assembly: esegece.sgcNavigation.WinForms
host: WinForms
delphi: TsgcVCLToastManager, TsgcFMXToastManager (unit sgcNavigation_Toast_VCL)

Add `using esegece.sgcNavigation;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Overview

**Unit:** sgcNavigation_Toast_VCL. **Package:** sgcNavigationVCL (runtime), on the **SGC Navigation** palette page. .NET: TsgcWinFormsToastManager.

The VCL toast manager, Windows only: a non visual component that shows short pop-up messages (toasts) stacked at a corner of the form or of its monitor. A toast counts down and closes by itself, pauses while the pointer is over it, fades in and out and carries up to two action buttons and a close button. With a TsgcNotificationModel in Model, every new unread notification shows a toast, and a toast closes when its notification is read or dismissed elsewhere, for example in an inbox. Show displays a toast that is not a notification. See Toasts for the behaviour in detail.

The toast manager is in every edition of sgcNavigation, Community included.

Each toast is a top level tool window owned by the form of the manager: it stays above that form, has no taskbar button and never activates, so the active window and the focus do not change when a toast appears or is clicked. The window is layered for the fade and clipped to the rounded card of the theme. The form of the manager is the first form in its Owner chain, else Application.MainForm. The stacking, the countdown and the queue are done by a framework neutral TsgcToastController, public in Controller and shared with TsgcFMXToastManager.

### Mouse, keyboard and accessibility

The pointer over a toast highlights its close and action buttons and pauses the countdowns. A click on the body, the close button or an action button closes the toast with tcrClick, tcrUser or tcrAction. Toasts never take the focus, so they have no keyboard of their own; put an inbox in the form to let keyboard users act on notifications. Each toast is a UI Automation element, and its title and body are read by the screen reader when it appears, assertively for warnings and errors and politely for the rest. The scale follows the per monitor DPI of the form and the direction its BiDiMode; the manager lays the toasts out again when the work area, the scale or the direction changes. See Accessibility.

### .NET

The WinForms class is **TsgcWinFormsToastManager**, with TsgcToastAnchor, in the esegece.sgcNavigation namespace: one owned borderless form per toast that shows without activation. WPF and Avalonia use TsgcWpfToastManager and TsgcAvaloniaToastManager, see TsgcFMXToastManager and .NET Classes.

## Properties

| Property | Type | Description |
| --- | --- | --- |
| `TsgcToastAnchor Anchor { get; set; }` | [TsgcToastAnchor](../types/TsgcToastAnchor.md) | tanForm (default) stacks the toasts in the client area of the form, tanScreen in the work area of the monitor of the form. |
| `bool Animate { get; set; }` | `bool` | The 150 ms fade and the slide of the stack. Default True. Both are skipped when Windows reports reduced motion. |
| `bool AutoShow { get; set; }` | `bool` | A new unread notification of Model shows a toast. Default True. With False, call ShowNotification. |
| `TsgcToastController Controller { get; }` | [TsgcToastController](../types/TsgcToastController.md) | Public, read only. The visible toasts (Count, Toasts[i]), the queue (QueueCount, Queued[i]), FindByNotification(aId) and Paused. |
| `int Duration { get; set; }` | `int` | Milliseconds a toast shows. 0 shows it until it is closed. Default 5000. |
| `ImageList Images { get; set; }` | `ImageList` | The images of the ImageIndex of a notification or of Show. Without an image the severity glyph is painted. |
| `int Margin { get; set; }` | `int` | Logical pixels from the edges of the anchor area (default 16) and between toasts (default 8). |
| `bool MarkReadOnClick { get; set; }` | `bool` | A click on the body of a toast marks its notification read. Default True. |
| `int MaxVisible { get; set; }` | `int` | The most toasts on screen. Further toasts wait in a first in, first out queue. Default 3. |
| `TsgcNotificationModel Model { get; set; }` | `TsgcNotificationModel` | The notifications that show toasts. Notifications that exist when Model is set show nothing. |
| `TsgcToastActionEvent OnAction { get; set; }` | [TsgcToastActionEvent](../types/TsgcToastActionEvent.md) | TsgcToastActionEvent(Sender, aToast, aActionId). An action button. For a notification the model raises its OnAction next, then the toast closes (tcrAction). |
| `TsgcToastEvent OnToastClick { get; set; }` | [TsgcToastEvent](../types/TsgcToastEvent.md) | TsgcToastEvent. A click on the body of a toast. The toast then closes (tcrClick) and, with MarkReadOnClick, its notification is marked read. |
| `TsgcToastCloseEvent OnToastClose { get; set; }` | [TsgcToastCloseEvent](../types/TsgcToastCloseEvent.md) | TsgcToastCloseEvent(Sender, aToast, aReason). A toast closed, with the reason below. |
| `TsgcToastEvent OnToastShow { get; set; }` | [TsgcToastEvent](../types/TsgcToastEvent.md) | TsgcToastEvent(Sender, aToast). A toast appeared. |
| `Form OwnerForm { get; set; }` | `Form` | |
| `bool PauseOnHover { get; set; }` | `bool` | Every countdown pauses while the pointer is over a toast and resumes with at least one second left. Default True. |
| `TsgcToastPosition Position { get; set; }` | [TsgcToastPosition](../types/TsgcToastPosition.md) | tpsBottomRight (default), tpsBottomLeft, tpsTopRight, tpsTopLeft, tpsTopCenter or tpsBottomCenter. In right to left the left and right corners swap. |
| `TsgcNotificationPreferences Preferences { get; set; }` | `TsgcNotificationPreferences` | When set, a notification whose Group has the pop-up channel (nchToast) off shows no toast. See TsgcNotificationPreferences. |
| `bool ShowClose { get; set; }` | `bool` | A close button on each toast. Default True. |
| `int Spacing { get; set; }` | `int` | Logical pixels from the edges of the anchor area (default 16) and between toasts (default 8). |
| `TsgcNotificationSeverities StickySeverities { get; set; }` | [TsgcNotificationSeverities](../types/TsgcNotificationSeverities.md) | Toasts of these severities never time out. Default []. |
| `TsgcUITheme Theme { get; set; }` | [TsgcUITheme](../types/TsgcUITheme.md) | utDefault by default, the application theme. |
| `int Width { get; set; }` | `int` | The width of a toast in logical pixels. The height follows the text, up to three body lines. Default 360. |

## Methods

| Method | Returns | Description |
| --- | --- | --- |
| `void Close(TsgcToast aToast, TsgcToastCloseReason aReason)` | `void` | Closes a toast. aReason is tcrCode by default. Closing a toast never dismisses its notification. |
| `void CloseAll()` | `void` | Closes every toast and empties the queue. |
| `TsgcToast Show(string aTitle, string aBody, TsgcNotificationSeverity aSeverity, int aDuration, int aImageIndex)` | [TsgcToast](../types/TsgcToast.md) | A standalone toast that is not a notification. aSeverity is nsvInfo, aDuration -1 (the Duration property) and aImageIndex -1 by default. Queued above MaxVisible. Returns the TsgcToast. |
| `TsgcToast ShowNotification(TsgcNotificationItem aItem)` | [TsgcToast](../types/TsgcToast.md) | A toast of a notification of Model, with its title, body, severity, image and actions. Returns the toast already showing it when there is one, and nil when Preferences has the pop-up channel off for its group. |

