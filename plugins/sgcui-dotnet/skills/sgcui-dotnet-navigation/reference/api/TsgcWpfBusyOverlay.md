# TsgcWpfBusyOverlay

namespace: esegece.sgcNavigation
assembly: esegece.sgcNavigation.Wpf
host: Wpf
delphi: TsgcVCLBusyOverlay, TsgcFMXBusyOverlay (unit sgcNavigation_Busy_VCL)

Add `using esegece.sgcNavigation;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Overview

**Unit:** sgcNavigation_Busy_VCL. **Package:** sgcNavigationVCL (runtime), on the **SGC Navigation** palette page. .NET: TsgcWinFormsBusyOverlay.

The VCL busy overlay, Windows only: a non visual component that dims a control or the whole form, blocks its input and shows a spinner or a progress ring with a message and an optional Cancel button. See Busy Overlay for the behaviour in detail.

The busy overlay is in every edition of sgcNavigation, Community included.

The overlay is two tool windows owned by the form, over the screen rectangle of the target: a dim window and above it a rounded card that paints the spinner, the message and Cancel. They never activate and have no taskbar button. The window of the target is disabled while the overlay shows, without a change of its Enabled property, so the target does not grey out. When the focus was inside the target it moves to the next control of the form outside it, or to the form, and comes back at the end. The windows follow the moves and resizes of the target and of the form. Other forms stay usable.

### Modal mode

Modal mode is new in version 2026.12.0. With Modal True the overlay is modal for the form, or for Control when it is set. The dim window covers the target and takes the clicks, as before, in DimColor at DimOpacity. The card takes the keyboard focus of the active form, also when the target is a control and wherever the focus was. Tab pressed in the form gives the focus back to the card, and Tab on the card stays there. The keys of the covered controls, and the dialog keys and access keys of the form (the default button, the Cancel button and the Alt shortcuts), are dropped. No modal message loop runs, so timers, worker threads and other forms keep running.

With ShowCancel True, Esc on the card or in the form cancels once. When the overlay hides, the control that had the focus before it showed gets it back. Because the card holds the keyboard focus, a screen reader reads its message at once. Dim False still turns the dim off, Modal or not. A change of Modal while the overlay shows colours the dim again at once; the focus handling starts at the next show.

### .NET

The WinForms class is **TsgcWinFormsBusyOverlay** in the esegece.sgcNavigation namespace, with the same two window technique, Busy(aMessage) for a using block and RunAsync. See .NET Classes.

## Properties

| Property | Type | Description |
| --- | --- | --- |
| `bool Animate { get; set; }` | `bool` | Fades in and out and turns the spinner. True by default. |
| `bool Cancelled { get; }` | `bool` | Public and thread safe. The message, -1 for the spinner or 0 to 100 for the ring, and whether the user cancelled. |
| `TsgcBusyOverlayController Controller { get; }` | [TsgcBusyOverlayController](../types/TsgcBusyOverlayController.md) | Public, read only. The framework neutral controller and the two windows of the overlay. |
| `int Delay { get; set; }` | `int` | Milliseconds before the overlay appears, 400 by default, 0 at once. |
| `bool Dim { get; set; }` | `bool` | Darkens the target. True by default. |
| `string Message { get; set; }` | `string` | Public and thread safe. The message, -1 for the spinner or 0 to 100 for the ring, and whether the user cancelled. |
| `TsgcUINotifyEvent OnCancel { get; set; }` | [TsgcUINotifyEvent](../types/TsgcUINotifyEvent.md) | TNotifyEvent. The user clicked Cancel or pressed Esc. |
| `TsgcUINotifyEvent OnHide { get; set; }` | [TsgcUINotifyEvent](../types/TsgcUINotifyEvent.md) | TNotifyEvent. The overlay appeared after its delay, or hid. |
| `TsgcUINotifyEvent OnShow { get; set; }` | [TsgcUINotifyEvent](../types/TsgcUINotifyEvent.md) | TNotifyEvent. The overlay appeared after its delay, or hid. |
| `int Progress { get; set; }` | `int` | Public and thread safe. The message, -1 for the spinner or 0 to 100 for the ring, and whether the user cancelled. |
| `bool ShowCancel { get; set; }` | `bool` | Shows a Cancel button. False by default. |
| `FrameworkElement Target { get; set; }` | `FrameworkElement` | |
| `TsgcUITheme Theme { get; set; }` | [TsgcUITheme](../types/TsgcUITheme.md) | utDefault (default) follows the application theme and preset. |
| `TsgcWpfBusyView View { get; }` | `TsgcWpfBusyView` | |

## Methods

| Method | Returns | Description |
| --- | --- | --- |
| `int BeginBusy(string aMessage)` | `int` | Adds one busy level with its message and returns the count. |
| `IDisposable Busy(string aMessage)` | `IDisposable` | |
| `void Dispose()` | `void` | |
| `int EndBusy()` | `int` | Removes one level and returns the count left. The overlay hides at 0. |
| `bool IsBusy()` | `bool` | True while the count is above 0. |
| `void Reset()` | `void` | |
| `Task<bool> RunAsync(Func<TsgcBusyOverlayController, Task> aWork, string aMessage)` | `Task<bool>` | |

