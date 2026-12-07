# TsgcFMXBusyOverlay

unit: sgcNavigation_Busy_FMX

Add `sgcNavigation_Busy_FMX` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Overview

**Unit:** sgcNavigation_Busy_FMX. **Package:** sgcNavigationFMX (runtime), on the **SGC Navigation** palette page. .NET: TsgcWpfBusyOverlay and TsgcAvaloniaBusyOverlay.

The FireMonkey busy overlay: a non visual component that dims a control or the whole form, blocks its input and shows a spinner or a progress ring with a message and an optional Cancel button. See Busy Overlay for the behaviour in detail.

The busy overlay is in every edition of sgcNavigation, Community included.

The overlay is a layer in the form over the target that eats the pointer. The target gets Enabled False while the overlay shows, and its state comes back at the end. When the target is the form, every child of the form except the overlay is disabled. When the focus was inside the target it moves to the overlay.

### Example

```pascal
uses
  System.Classes, FMX.Forms,
  sgcNavigation_Busy, sgcNavigation_Busy_FMX;

procedure TMainForm.btnLoadClick(Sender: TObject);
begin
  sgcBusy.Control := lstOrders;
  sgcBusy.ShowCancel := True;
  sgcBusy.RunAsync(
    procedure(const aBusy: TsgcBusyOverlayController)
    var
      i: Integer;
    begin
      // a worker thread: never touch the controls here
      for i := 1 to 100 do
      begin
        if aBusy.Cancelled then
          Exit;
        FetchPage(i);
        aBusy.Progress := i;
      end;
    end,
    procedure(aCompleted: Boolean)
    begin
      if aCompleted then
        ShowOrders;
    end, 'Loading the orders');
end;
```

## Properties

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `Controller: TsgcBusyOverlayController (read-only)` | [TsgcBusyOverlayController](../types/TsgcBusyOverlayController.md) | `__property TsgcBusyOverlayController * Controller /* read-only */;` | Public, read only. The framework neutral controller and the overlay layer. |
| `Layer: TsgcFMXBusyLayer (read-only)` | [TsgcFMXBusyLayer](../types/TsgcFMXBusyLayer.md) | `__property TsgcFMXBusyLayer * Layer /* read-only */;` | Public, read only. The framework neutral controller and the overlay layer. |
| `Message: string` | `string` | `__property UnicodeString Message;` | Public and thread safe. The message, -1 for the spinner or 0 to 100 for the ring, and whether the user cancelled. |
| `Progress: Integer` | `Integer` | `__property int Progress;` | Public and thread safe. The message, -1 for the spinner or 0 to 100 for the ring, and whether the user cancelled. |
| `Cancelled: Boolean (read-only)` | `Boolean` | `__property bool Cancelled /* read-only */;` | Public and thread safe. The message, -1 for the spinner or 0 to 100 for the ring, and whether the user cancelled. |
| `Control: TControl` | `TControl` | `__property TControl * Control;` | The control to cover. nil (default) covers the owner form. |
| `Animate: Boolean` | `Boolean` | `__property bool Animate;` | Fades in and out and turns the spinner. True by default. |
| `Delay: Integer` | `Integer` | `__property int Delay;` | Milliseconds before the overlay appears, 400 by default, 0 at once. |
| `Dim: Boolean` | `Boolean` | `__property bool Dim;` | Darkens the target. True by default. |
| `ShowCancel: Boolean` | `Boolean` | `__property bool ShowCancel;` | Shows a Cancel button. False by default. |
| `Theme: TsgcUITheme` | [TsgcUITheme](../types/TsgcUITheme.md) | `__property TsgcUITheme Theme;` | utDefault (default) follows the application theme and preset. |

## Events

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `OnCancel: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnCancel;` | TNotifyEvent. The user clicked Cancel or pressed Esc. |
| `OnShow: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnShow;` | TNotifyEvent. The overlay appeared after its delay, or hid. |
| `OnHide: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnHide;` | TNotifyEvent. The overlay appeared after its delay, or hid. |

## Methods

Delphi

```pascal
function BeginBusy(const aMessage: string = ''): Integer;
function EndBusy: Integer;
function IsBusy: Boolean;
function Run(const aWork: TsgcBusyWorkProc; const aMessage: string = ''): Boolean;
procedure RunAsync(const aWork: TsgcBusyWorkProc; const aOnDone: TsgcBusyDoneProc; const aMessage: string = '');
```

C++Builder

```cpp
int __fastcall BeginBusy(const UnicodeString aMessage = '');
int __fastcall EndBusy();
bool __fastcall IsBusy();
bool __fastcall Run(const TsgcBusyWorkProc aWork, const UnicodeString aMessage = '');
void __fastcall RunAsync(const TsgcBusyWorkProc aWork, const TsgcBusyDoneProc aOnDone, const UnicodeString aMessage = '');
```

| Methods | Description |
| --- | --- |
| `BeginBusy` | Adds one busy level with its message and returns the count. |
| `EndBusy` | Removes one level and returns the count left. The overlay hides at 0. |
| `IsBusy` | True while the count is above 0. |
| `Run` | Runs aWork, a TsgcBusyWorkProc, in a worker thread while the overlay shows, and waits. Returns True when it was not cancelled. Windows, macOS and Linux; raises EsgcBusyOverlayError on Android and iOS. |
| `RunAsync` | Runs aWork in a worker thread and returns at once, on every platform. aOnDone, a TsgcBusyDoneProc, procedure(aCompleted: Boolean), runs in the main thread at the end. When the work raises, aOnDone(False) runs, then Application.HandleException. |

## Method details

### BeginBusy

Adds one busy level with its message and returns the count.

```pascal
function BeginBusy(const aMessage: string = ''): Integer;
```

```cpp
int __fastcall BeginBusy(const UnicodeString aMessage = '');
```

### EndBusy

Removes one level and returns the count left. The overlay hides at 0.

```pascal
function EndBusy: Integer;
```

```cpp
int __fastcall EndBusy();
```

### IsBusy

True while the count is above 0.

```pascal
function IsBusy: Boolean;
```

```cpp
bool __fastcall IsBusy();
```

### Run

Runs aWork, a TsgcBusyWorkProc, in a worker thread while the overlay shows, and waits. Returns True when it was not cancelled. Windows, macOS and Linux; raises EsgcBusyOverlayError on Android and iOS.

```pascal
function Run(const aWork: TsgcBusyWorkProc; const aMessage: string = ''): Boolean;
```

```cpp
bool __fastcall Run(const TsgcBusyWorkProc aWork, const UnicodeString aMessage = '');
```

### RunAsync

Runs aWork in a worker thread and returns at once, on every platform. aOnDone, a TsgcBusyDoneProc, procedure(aCompleted: Boolean), runs in the main thread at the end. When the work raises, aOnDone(False) runs, then Application.HandleException.

```pascal
procedure RunAsync(const aWork: TsgcBusyWorkProc; const aOnDone: TsgcBusyDoneProc; const aMessage: string = '');
```

```cpp
void __fastcall RunAsync(const TsgcBusyWorkProc aWork, const TsgcBusyDoneProc aOnDone, const UnicodeString aMessage = '');
```

