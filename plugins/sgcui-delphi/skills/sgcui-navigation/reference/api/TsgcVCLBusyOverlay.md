# TsgcVCLBusyOverlay

unit: sgcNavigation_Busy_VCL

Add `sgcNavigation_Busy_VCL` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Overview

**Unit:** sgcNavigation_Busy_VCL. **Package:** sgcNavigationVCL (runtime), on the **SGC Navigation** palette page. .NET: TsgcWinFormsBusyOverlay.

The VCL busy overlay, Windows only: a non visual component that dims a control or the whole form, blocks its input and shows a spinner or a progress ring with a message and an optional Cancel button. See Busy Overlay for the behaviour in detail.

The busy overlay is in every edition of sgcNavigation, Community included.

The overlay is two tool windows owned by the form, over the screen rectangle of the target: a dim window and above it a rounded card that paints the spinner, the message and Cancel. They never activate and have no taskbar button. The window of the target is disabled while the overlay shows, without a change of its Enabled property, so the target does not grey out. When the focus was inside the target it moves to the next control of the form outside it, or to the form, and comes back at the end. The windows follow the moves and resizes of the target and of the form. Other forms stay usable.

### Modal mode

Modal mode is new in version 2026.12.0. With Modal True the overlay is modal for the form, or for Control when it is set. The dim window covers the target and takes the clicks, as before, in DimColor at DimOpacity. The card takes the keyboard focus of the active form, also when the target is a control and wherever the focus was. Tab pressed in the form gives the focus back to the card, and Tab on the card stays there. The keys of the covered controls, and the dialog keys and access keys of the form (the default button, the Cancel button and the Alt shortcuts), are dropped. No modal message loop runs, so timers, worker threads and other forms keep running.

With ShowCancel True, Esc on the card or in the form cancels once. When the overlay hides, the control that had the focus before it showed gets it back. Because the card holds the keyboard focus, a screen reader reads its message at once. Dim False still turns the dim off, Modal or not. A change of Modal while the overlay shows colours the dim again at once; the focus handling starts at the next show.

```pascal
sgcBusy.Modal := True;
sgcBusy.ShowCancel := True;
sgcBusy.DimOpacity := 128;
sgcBusy.BeginBusy('Saving the document');
try
  // work that pumps messages, or Run(...)
finally
  sgcBusy.EndBusy;
end;
```

### Example

An anonymous method, from Delphi 2010:

```pascal
uses
  Classes, Forms, Controls,
  sgcNavigation_Busy, sgcNavigation_Busy_VCL;

procedure TMainForm.btnImportClick(Sender: TObject);
begin
  sgcBusy.Control := grdOrders;
  sgcBusy.ShowCancel := True;
  if sgcBusy.Run(
    procedure(const aBusy: TsgcBusyOverlayController)
    var
      i: Integer;
    begin
      // a worker thread: never touch the controls here
      for i := 1 to 10 do
      begin
        if aBusy.Cancelled then
          Exit;
        aBusy.Message := 'Importing file ' + IntToStr(i) + ' of 10';
        ImportFile(i);
        aBusy.Progress := i * 10;
      end;
    end, 'Importing') then
    grdOrders.Refresh;
end;
```

For C++Builder and Delphi 7 to 2009 pass a method of type TsgcBusyWorkEvent, see Busy Overlay.

## Properties

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `Controller: TsgcBusyOverlayController (read-only)` | [TsgcBusyOverlayController](../types/TsgcBusyOverlayController.md) | `__property TsgcBusyOverlayController * Controller /* read-only */;` | Public, read only. The framework neutral controller and the two windows of the overlay. |
| `Message: string` | `string` | `__property UnicodeString Message;` | Public and thread safe. The message, -1 for the spinner or 0 to 100 for the ring, and whether the user cancelled. |
| `Progress: Integer` | `Integer` | `__property int Progress;` | Public and thread safe. The message, -1 for the spinner or 0 to 100 for the ring, and whether the user cancelled. |
| `Cancelled: Boolean (read-only)` | `Boolean` | `__property bool Cancelled /* read-only */;` | Public and thread safe. The message, -1 for the spinner or 0 to 100 for the ring, and whether the user cancelled. |
| `DimWindow: TsgcVCLBusyDimWindow (read-only)` | [TsgcVCLBusyDimWindow](../types/TsgcVCLBusyDimWindow.md) | `__property TsgcVCLBusyDimWindow * DimWindow /* read-only */;` | Public, read only. The framework neutral controller and the two windows of the overlay. |
| `CardWindow: TsgcVCLBusyCardWindow (read-only)` | [TsgcVCLBusyCardWindow](../types/TsgcVCLBusyCardWindow.md) | `__property TsgcVCLBusyCardWindow * CardWindow /* read-only */;` | Public, read only. The framework neutral controller and the two windows of the overlay. |
| `Animate: Boolean` | `Boolean` | `__property bool Animate;` | Fades in and out and turns the spinner. True by default. |
| `Control: TWinControl` | `TWinControl` | `__property TWinControl * Control;` | The control to cover. nil (default) covers the owner form. |
| `Delay: Integer` | `Integer` | `__property int Delay;` | Milliseconds before the overlay appears, 400 by default, 0 at once. |
| `Dim: Boolean` | `Boolean` | `__property bool Dim;` | Darkens the target. True by default. |
| `ShowCancel: Boolean` | `Boolean` | `__property bool ShowCancel;` | Shows a Cancel button. False by default. |
| `Theme: TsgcUITheme` | [TsgcUITheme](../types/TsgcUITheme.md) | `__property TsgcUITheme Theme;` | utDefault (default) follows the application theme and preset. |

## Events

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `OnCancel: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnCancel;` | TNotifyEvent. The user clicked Cancel or pressed Esc. |
| `OnHide: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnHide;` | TNotifyEvent. The overlay appeared after its delay, or hid. |
| `OnShow: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnShow;` | TNotifyEvent. The overlay appeared after its delay, or hid. |

## Methods

Delphi

```pascal
function BeginBusy(const aMessage: string = ''): Integer;
function EndBusy: Integer;
function IsBusy: Boolean;
function Run(aWork: TsgcBusyWorkEvent; const aMessage: string = ''): Boolean;
function Run(const aWork: TsgcBusyWorkProc; const aMessage: string = ''): Boolean;
```

C++Builder

```cpp
int __fastcall BeginBusy(const UnicodeString aMessage = '');
int __fastcall EndBusy();
bool __fastcall IsBusy();
bool __fastcall Run(TsgcBusyWorkEvent aWork, const UnicodeString aMessage = '');
bool __fastcall Run(const TsgcBusyWorkProc aWork, const UnicodeString aMessage = '');
```

| Methods | Description |
| --- | --- |
| `BeginBusy` | Adds one busy level with its message and returns the count. |
| `EndBusy` | Removes one level and returns the count left. The overlay hides at 0. |
| `IsBusy` | True while the count is above 0. |
| `Run` | Runs aWork in a worker thread while the overlay shows, keeps the application responsive until it ends, and raises again in the main thread an exception of the work. Returns True when it was not cancelled. aWork is a TsgcBusyWorkEvent, procedure(Sender: TObject; aBusy: TsgcBusyOverlayController) of object, or from Delphi 2010 an anonymous method, TsgcBusyWorkProc. |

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

Runs aWork in a worker thread while the overlay shows, keeps the application responsive until it ends, and raises again in the main thread an exception of the work. Returns True when it was not cancelled. aWork is a TsgcBusyWorkEvent, procedure(Sender: TObject; aBusy: TsgcBusyOverlayController) of object, or from Delphi 2010 an anonymous method, TsgcBusyWorkProc.

```pascal
function Run(aWork: TsgcBusyWorkEvent; const aMessage: string = ''): Boolean;
function Run(const aWork: TsgcBusyWorkProc; const aMessage: string = ''): Boolean;
```

```cpp
bool __fastcall Run(TsgcBusyWorkEvent aWork, const UnicodeString aMessage = '');
bool __fastcall Run(const TsgcBusyWorkProc aWork, const UnicodeString aMessage = '');
```

