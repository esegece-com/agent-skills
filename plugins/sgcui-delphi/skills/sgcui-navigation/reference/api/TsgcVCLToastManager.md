# TsgcVCLToastManager

unit: sgcNavigation_Toast_VCL

Add `sgcNavigation_Toast_VCL` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Overview

**Unit:** sgcNavigation_Toast_VCL. **Package:** sgcNavigationVCL (runtime), on the **SGC Navigation** palette page. .NET: TsgcWinFormsToastManager.

The VCL toast manager, Windows only: a non visual component that shows short pop-up messages (toasts) stacked at a corner of the form or of its monitor. A toast counts down and closes by itself, pauses while the pointer is over it, fades in and out and carries up to two action buttons and a close button. With a TsgcNotificationModel in Model, every new unread notification shows a toast, and a toast closes when its notification is read or dismissed elsewhere, for example in an inbox. Show displays a toast that is not a notification. See Toasts for the behaviour in detail.

The toast manager is in every edition of sgcNavigation, Community included.

Each toast is a top level tool window owned by the form of the manager: it stays above that form, has no taskbar button and never activates, so the active window and the focus do not change when a toast appears or is clicked. The window is layered for the fade and clipped to the rounded card of the theme. The form of the manager is the first form in its Owner chain, else Application.MainForm. The stacking, the countdown and the queue are done by a framework neutral TsgcToastController, public in Controller and shared with TsgcFMXToastManager.

### Mouse, keyboard and accessibility

The pointer over a toast highlights its close and action buttons and pauses the countdowns. A click on the body, the close button or an action button closes the toast with tcrClick, tcrUser or tcrAction. Toasts never take the focus, so they have no keyboard of their own; put an inbox in the form to let keyboard users act on notifications. Each toast is a UI Automation element, and its title and body are read by the screen reader when it appears, assertively for warnings and errors and politely for the rest. The scale follows the per monitor DPI of the form and the direction its BiDiMode; the manager lays the toasts out again when the work area, the scale or the direction changes. See Accessibility.

### Example

Toasts at the top right of the monitor, errors that stay until they are closed, a standalone toast and a notification with a Retry button:

```pascal
uses
  Classes, Forms,
  sgcNavigation_Notification, sgcNavigation_Toast, sgcNavigation_Toast_VCL;

type
  TMainForm = class(TForm)
  private
    FModel: TsgcNotificationModel;
    FToasts: TsgcVCLToastManager;
    procedure ToastAction(Sender: TObject; aToast: TsgcToast;
      const aActionId: string);
  public
    procedure CreateToasts;
    procedure DocumentSaved;
    procedure BackupFailed;
  end;

procedure TMainForm.CreateToasts;
begin
  FModel := TsgcNotificationModel.Create(Self);
  FToasts := TsgcVCLToastManager.Create(Self);
  // every new unread notification of the model shows a toast
  FToasts.Model := FModel;
  // the top right corner of the monitor of the form
  FToasts.Anchor := tanScreen;
  FToasts.Position := tpsTopRight;
  FToasts.Duration := 6000;
  FToasts.MaxVisible := 4;
  // errors stay until the user closes them
  FToasts.StickySeverities := [nsvError];
  FToasts.OnAction := ToastAction;
end;

procedure TMainForm.DocumentSaved;
begin
  // a standalone toast for 3 seconds, not a notification
  FToasts.Show('Saved', 'The document was saved.', nsvSuccess, 3000);
end;

procedure TMainForm.BackupFailed;
var
  oItem: TsgcNotificationItem;
begin
  // a notification: AutoShow shows its toast, the inbox keeps it
  oItem := FModel.Add('Backup failed', 'The disk of the server is full.',
    nsvError, 'system');
  oItem.Actions.Add('retry', 'Retry');
end;

procedure TMainForm.ToastAction(Sender: TObject; aToast: TsgcToast;
  const aActionId: string);
begin
  // then the model raises OnAction and the toast closes
  if aActionId = 'retry' then
    BackupFailed;
end;
```

```cpp
#include <vcl.h>
#include "sgcNavigation_Notification.hpp"
#include "sgcNavigation_Toast.hpp"
#include "sgcNavigation_Toast_VCL.hpp"

class TMainForm : public TForm
{
private:
  TsgcNotificationModel *FModel;
  TsgcVCLToastManager *FToasts;
  void __fastcall ToastAction(TObject *Sender, TsgcToast *aToast,
    const UnicodeString aActionId);
public:
  __fastcall TMainForm(TComponent *aOwner) : TForm(aOwner, 0) {}
  void CreateToasts();
  void DocumentSaved();
  void BackupFailed();
};

void TMainForm::CreateToasts()
{
  FModel = new TsgcNotificationModel(this);
  FToasts = new TsgcVCLToastManager(this);
  // every new unread notification of the model shows a toast
  FToasts->Model = FModel;
  // the top right corner of the monitor of the form
  FToasts->Anchor = tanScreen;
  FToasts->Position = tpsTopRight;
  FToasts->Duration = 6000;
  FToasts->MaxVisible = 4;
  // errors stay until the user closes them
  FToasts->StickySeverities = TsgcNotificationSeverities() << nsvError;
  FToasts->OnAction = ToastAction;
}

void TMainForm::DocumentSaved()
{
  // a standalone toast for 3 seconds, not a notification
  FToasts->Show("Saved", "The document was saved.", nsvSuccess, 3000);
}

void TMainForm::BackupFailed()
{
  // a notification: AutoShow shows its toast, the inbox keeps it
  TsgcNotificationItem *oItem = FModel->Add("Backup failed",
    "The disk of the server is full.", nsvError, "system");
  oItem->Actions->Add("retry", "Retry");
}

void __fastcall TMainForm::ToastAction(TObject *Sender, TsgcToast *aToast,
  const UnicodeString aActionId)
{
  // then the model raises OnAction and the toast closes
  if (aActionId == "retry")
    BackupFailed();
}
```

## Properties

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `Controller: TsgcToastController (read-only)` | [TsgcToastController](../types/TsgcToastController.md) | `__property TsgcToastController * Controller /* read-only */;` | Public, read only. The visible toasts (Count, Toasts[i]), the queue (QueueCount, Queued[i]), FindByNotification(aId) and Paused. |
| `Anchor: TsgcToastAnchor` | [TsgcToastAnchor](../types/TsgcToastAnchor.md) | `__property TsgcToastAnchor Anchor;` | tanForm (default) stacks the toasts in the client area of the form, tanScreen in the work area of the monitor of the form. |
| `Animate: Boolean` | `Boolean` | `__property bool Animate;` | The 150 ms fade and the slide of the stack. Default True. Both are skipped when Windows reports reduced motion. |
| `AutoShow: Boolean` | `Boolean` | `__property bool AutoShow;` | A new unread notification of Model shows a toast. Default True. With False, call ShowNotification. |
| `Duration: Integer` | `Integer` | `__property int Duration;` | Milliseconds a toast shows. 0 shows it until it is closed. Default 5000. |
| `Images: TCustomImageList` | `TCustomImageList` | `__property TCustomImageList * Images;` | The images of the ImageIndex of a notification or of Show. Without an image the severity glyph is painted. |
| `Margin: Integer` | `Integer` | `__property int Margin;` | Logical pixels from the edges of the anchor area (default 16) and between toasts (default 8). |
| `MarkReadOnClick: Boolean` | `Boolean` | `__property bool MarkReadOnClick;` | A click on the body of a toast marks its notification read. Default True. |
| `MaxVisible: Integer` | `Integer` | `__property int MaxVisible;` | The most toasts on screen. Further toasts wait in a first in, first out queue. Default 3. |
| `Model: TsgcNotificationModel` | [TsgcNotificationModel](../types/TsgcNotificationModel.md) | `__property TsgcNotificationModel * Model;` | The notifications that show toasts. Notifications that exist when Model is set show nothing. |
| `PauseOnHover: Boolean` | `Boolean` | `__property bool PauseOnHover;` | Every countdown pauses while the pointer is over a toast and resumes with at least one second left. Default True. |
| `Position: TsgcToastPosition` | [TsgcToastPosition](../types/TsgcToastPosition.md) | `__property TsgcToastPosition Position;` | tpsBottomRight (default), tpsBottomLeft, tpsTopRight, tpsTopLeft, tpsTopCenter or tpsBottomCenter. In right to left the left and right corners swap. |
| `Preferences: TsgcNotificationPreferences` | [TsgcNotificationPreferences](../types/TsgcNotificationPreferences.md) | `__property TsgcNotificationPreferences * Preferences;` | When set, a notification whose Group has the pop-up channel (nchToast) off shows no toast. See TsgcNotificationPreferences. |
| `ShowClose: Boolean` | `Boolean` | `__property bool ShowClose;` | A close button on each toast. Default True. |
| `Spacing: Integer` | `Integer` | `__property int Spacing;` | Logical pixels from the edges of the anchor area (default 16) and between toasts (default 8). |
| `StickySeverities: TsgcNotificationSeverities` | `TsgcNotificationSeverities` | `__property TsgcNotificationSeverities StickySeverities;` | Toasts of these severities never time out. Default []. |
| `Theme: TsgcUITheme` | [TsgcUITheme](../types/TsgcUITheme.md) | `__property TsgcUITheme Theme;` | utDefault by default, the application theme. |
| `Width: Integer` | `Integer` | `__property int Width;` | The width of a toast in logical pixels. The height follows the text, up to three body lines. Default 360. |

## Events

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `OnAction: TsgcToastActionEvent` | [TsgcToastActionEvent](../types/TsgcToastActionEvent.md) | `__property TsgcToastActionEvent OnAction;` | TsgcToastActionEvent(Sender, aToast, aActionId). An action button. For a notification the model raises its OnAction next, then the toast closes (tcrAction). |
| `OnToastClick: TsgcToastEvent` | [TsgcToastEvent](../types/TsgcToastEvent.md) | `__property TsgcToastEvent OnToastClick;` | TsgcToastEvent. A click on the body of a toast. The toast then closes (tcrClick) and, with MarkReadOnClick, its notification is marked read. |
| `OnToastClose: TsgcToastCloseEvent` | [TsgcToastCloseEvent](../types/TsgcToastCloseEvent.md) | `__property TsgcToastCloseEvent OnToastClose;` | TsgcToastCloseEvent(Sender, aToast, aReason). A toast closed, with the reason below. |
| `OnToastShow: TsgcToastEvent` | [TsgcToastEvent](../types/TsgcToastEvent.md) | `__property TsgcToastEvent OnToastShow;` | TsgcToastEvent(Sender, aToast). A toast appeared. |

## Methods

Delphi

```pascal
function Show(const aTitle, aBody: string; aSeverity: TsgcNotificationSeverity = nsvInfo; aDuration: Integer = -1; aImageIndex: Integer = -1): TsgcToast;
function ShowNotification(aItem: TsgcNotificationItem): TsgcToast;
procedure Close(aToast: TsgcToast; aReason: TsgcToastCloseReason = tcrCode);
procedure CloseAll;
```

C++Builder

```cpp
TsgcToast * __fastcall Show(const UnicodeString aTitle, const UnicodeString aBody, TsgcNotificationSeverity aSeverity = nsvInfo, int aDuration = -1, int aImageIndex = -1);
TsgcToast * __fastcall ShowNotification(TsgcNotificationItem * aItem);
void __fastcall Close(TsgcToast * aToast, TsgcToastCloseReason aReason = tcrCode);
void __fastcall CloseAll();
```

| Methods | Description |
| --- | --- |
| `Show` | A standalone toast that is not a notification. aSeverity is nsvInfo, aDuration -1 (the Duration property) and aImageIndex -1 by default. Queued above MaxVisible. Returns the TsgcToast. |
| `ShowNotification` | A toast of a notification of Model, with its title, body, severity, image and actions. Returns the toast already showing it when there is one, and nil when Preferences has the pop-up channel off for its group. |
| `Close` | Closes a toast. aReason is tcrCode by default. Closing a toast never dismisses its notification. |
| `CloseAll` | Closes every toast and empties the queue. |

## Method details

### Show

A standalone toast that is not a notification. aSeverity is nsvInfo, aDuration -1 (the Duration property) and aImageIndex -1 by default. Queued above MaxVisible. Returns the TsgcToast.

```pascal
function Show(const aTitle, aBody: string; aSeverity: TsgcNotificationSeverity = nsvInfo; aDuration: Integer = -1; aImageIndex: Integer = -1): TsgcToast;
```

```cpp
TsgcToast * __fastcall Show(const UnicodeString aTitle, const UnicodeString aBody, TsgcNotificationSeverity aSeverity = nsvInfo, int aDuration = -1, int aImageIndex = -1);
```

### ShowNotification

A toast of a notification of Model, with its title, body, severity, image and actions. Returns the toast already showing it when there is one, and nil when Preferences has the pop-up channel off for its group.

```pascal
function ShowNotification(aItem: TsgcNotificationItem): TsgcToast;
```

```cpp
TsgcToast * __fastcall ShowNotification(TsgcNotificationItem * aItem);
```

### Close

Closes a toast. aReason is tcrCode by default. Closing a toast never dismisses its notification.

```pascal
procedure Close(aToast: TsgcToast; aReason: TsgcToastCloseReason = tcrCode);
```

```cpp
void __fastcall Close(TsgcToast * aToast, TsgcToastCloseReason aReason = tcrCode);
```

### CloseAll

Closes every toast and empties the queue.

```pascal
procedure CloseAll;
```

```cpp
void __fastcall CloseAll();
```

