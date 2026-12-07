# TsgcFMXToastManager

unit: sgcNavigation_Toast_FMX

Add `sgcNavigation_Toast_FMX` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Overview

**Unit:** sgcNavigation_Toast_FMX. **Package:** sgcNavigationFMX (runtime), on the **SGC Navigation** palette page. .NET: TsgcWpfToastManager and TsgcAvaloniaToastManager.

The FireMonkey toast manager, from Delphi XE6: a non visual component that shows short pop-up messages (toasts) stacked at a corner of its form. It has the behaviour of TsgcVCLToastManager: countdown, pause on hover, fade, queue above MaxVisible, up to two action buttons, and the toasts of a TsgcNotificationModel in Model. See Toasts for the behaviour in detail.

The toast manager is in every edition of sgcNavigation, Community included.

FireMonkey has no portable window that shows without activation, so the toasts live in an overlay inside the form: a layout aligned to the client area of the form that lets every click outside a toast reach the form. This works on Windows, macOS, Linux, iOS and Android, and there is no Anchor property: the toasts always stack in the client area of the form. The form of the manager is the first form in its Owner chain, else Application.MainForm. Each toast is a TsgcFMXToastView that never takes the focus.

### Mouse, touch and accessibility

A tap or click on the body closes the toast (tcrClick) and, with MarkReadOnClick, marks its notification read; the close button closes it with tcrUser and an action button with tcrAction. The focus never changes when a toast appears or is clicked. Each toast view is the accessible root of its toast, and the title and body are announced as a live region when it appears, assertively for warnings and errors. The work area is the client area of the form at its scene scale, and the direction is the BiDiMode of the form; a resize of the form lays the toasts out again. See Accessibility.

### Example

Toasts at the top centre of a form, warnings and errors that stay until closed, and a close button that marks the notification read:

```pascal
uses
  System.Classes, FMX.Forms,
  sgcNavigation_Notification, sgcNavigation_Toast, sgcNavigation_Toast_FMX;

type
  TMainForm = class(TForm)
  private
    FModel: TsgcNotificationModel;
    FToasts: TsgcFMXToastManager;
    procedure ToastClose(Sender: TObject; aToast: TsgcToast;
      aReason: TsgcToastCloseReason);
  public
    procedure CreateToasts;
    procedure DocumentSaved;
    procedure SyncFailed;
  end;

procedure TMainForm.CreateToasts;
begin
  FModel := TsgcNotificationModel.Create(Self);
  // the toasts show in an overlay of this form
  FToasts := TsgcFMXToastManager.Create(Self);
  FToasts.Model := FModel;
  FToasts.Position := tpsTopCenter;
  FToasts.Width := 320;
  // warnings and errors stay until the user closes them
  FToasts.StickySeverities := [nsvWarning, nsvError];
  FToasts.OnToastClose := ToastClose;
end;

procedure TMainForm.DocumentSaved;
begin
  // a standalone toast with the default Duration, not a notification
  FToasts.Show('Saved', 'The document was saved.', nsvSuccess);
end;

procedure TMainForm.SyncFailed;
begin
  // a notification: AutoShow shows its toast
  FModel.Add('Sync failed', 'The server did not answer.', nsvWarning, 'sync');
end;

procedure TMainForm.ToastClose(Sender: TObject; aToast: TsgcToast;
  aReason: TsgcToastCloseReason);
begin
  // closing a toast never dismisses its notification
  if (aReason = tcrUser) and (aToast.NotificationId <> '') then
    FModel.MarkRead(aToast.NotificationId);
end;
```

```cpp
#include <fmx.h>
#include "sgcNavigation_Notification.hpp"
#include "sgcNavigation_Toast.hpp"
#include "sgcNavigation_Toast_FMX.hpp"

class TMainForm : public TForm
{
private:
  TsgcNotificationModel *FModel;
  TsgcFMXToastManager *FToasts;
  void __fastcall ToastClose(TObject *Sender, TsgcToast *aToast,
    TsgcToastCloseReason aReason);
public:
  __fastcall TMainForm(TComponent *aOwner) : TForm(aOwner, 0) {}
  void CreateToasts();
  void DocumentSaved();
  void SyncFailed();
};

void TMainForm::CreateToasts()
{
  FModel = new TsgcNotificationModel(this);
  // the toasts show in an overlay of this form
  FToasts = new TsgcFMXToastManager(this);
  FToasts->Model = FModel;
  FToasts->Position = tpsTopCenter;
  FToasts->Width = 320;
  // warnings and errors stay until the user closes them
  FToasts->StickySeverities = TsgcNotificationSeverities() << nsvWarning
    << nsvError;
  FToasts->OnToastClose = ToastClose;
}

void TMainForm::DocumentSaved()
{
  // a standalone toast with the default Duration, not a notification
  FToasts->Show("Saved", "The document was saved.", nsvSuccess);
}

void TMainForm::SyncFailed()
{
  // a notification: AutoShow shows its toast
  FModel->Add("Sync failed", "The server did not answer.", nsvWarning, "sync");
}

void __fastcall TMainForm::ToastClose(TObject *Sender, TsgcToast *aToast,
  TsgcToastCloseReason aReason)
{
  // closing a toast never dismisses its notification
  if ((aReason == tcrUser) && (aToast->NotificationId != ""))
    FModel->MarkRead(aToast->NotificationId);
}
```

## Properties

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `Controller: TsgcToastController (read-only)` | [TsgcToastController](../types/TsgcToastController.md) | `__property TsgcToastController * Controller /* read-only */;` | Public, read only. The visible toasts, the queue and FindByNotification(aId). |
| `Animate: Boolean` | `Boolean` | `__property bool Animate;` | As in the VCL manager. All True by default. |
| `AutoShow: Boolean` | `Boolean` | `__property bool AutoShow;` | A new unread notification of Model shows a toast. Default True. |
| `Duration: Integer` | `Integer` | `__property int Duration;` | Milliseconds a toast shows; 0 until it is closed. Default 5000. |
| `Images: TCustomImageList` | `TCustomImageList` | `__property TCustomImageList * Images;` | From Delphi XE8. The images of the ImageIndex of a notification or of Show. |
| `Margin: Integer` | `Integer` | `__property int Margin;` | Logical units: the width of a toast (default 360), the distance from the edges of the client area (default 16) and between toasts (default 8). |
| `MarkReadOnClick: Boolean` | `Boolean` | `__property bool MarkReadOnClick;` | As in the VCL manager. All True by default. |
| `MaxVisible: Integer` | `Integer` | `__property int MaxVisible;` | The most toasts on screen, the rest wait in a queue. Default 3. |
| `Model: TsgcNotificationModel` | [TsgcNotificationModel](../types/TsgcNotificationModel.md) | `__property TsgcNotificationModel * Model;` | The notifications that show toasts. Notifications that exist when Model is set show nothing. |
| `PauseOnHover: Boolean` | `Boolean` | `__property bool PauseOnHover;` | As in the VCL manager. All True by default. |
| `Position: TsgcToastPosition` | [TsgcToastPosition](../types/TsgcToastPosition.md) | `__property TsgcToastPosition Position;` | tpsBottomRight (default), tpsBottomLeft, tpsTopRight, tpsTopLeft, tpsTopCenter or tpsBottomCenter. In right to left the left and right corners swap. |
| `Preferences: TsgcNotificationPreferences` | [TsgcNotificationPreferences](../types/TsgcNotificationPreferences.md) | `__property TsgcNotificationPreferences * Preferences;` | When set, a notification whose Group has the pop-up channel (nchToast) off shows no toast. |
| `ShowClose: Boolean` | `Boolean` | `__property bool ShowClose;` | As in the VCL manager. All True by default. |
| `Spacing: Integer` | `Integer` | `__property int Spacing;` | Logical units: the width of a toast (default 360), the distance from the edges of the client area (default 16) and between toasts (default 8). |
| `StickySeverities: TsgcNotificationSeverities` | `TsgcNotificationSeverities` | `__property TsgcNotificationSeverities StickySeverities;` | Toasts of these severities never time out. Default []. |
| `Theme: TsgcUITheme` | [TsgcUITheme](../types/TsgcUITheme.md) | `__property TsgcUITheme Theme;` | utDefault by default, the application theme. |
| `Width: Integer` | `Integer` | `__property int Width;` | Logical units: the width of a toast (default 360), the distance from the edges of the client area (default 16) and between toasts (default 8). |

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

