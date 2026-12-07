# TsgcVCLNotificationInbox

unit: sgcNavigation_Inbox_VCL

Add `sgcNavigation_Inbox_VCL` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Overview

**Unit:** sgcNavigation_Inbox_VCL. **Package:** sgcNavigationVCL (runtime), on the **SGC Navigation** palette page. .NET: TsgcWinFormsNotificationInbox.

The VCL notification inbox, Windows only: a list of the notifications of a TsgcNotificationModel, newest first, with a header line before each local day (Today, Yesterday, then the long date of the locale). A header on top holds the title, the All and Unread filter tabs and a "Mark all as read" button. Each row shows the image or severity glyph, the title, the first body line, the local time, a read dot and up to two action buttons; the dismiss button shows on the hot or focused row. The list follows the model at once, so a notification added, read or dismissed anywhere, for example from a toast or a live message, shows without a refresh. See Notification Inbox.

The notification inbox is in every edition of sgcNavigation, Community included.

The control descends from TsgcUIVCLControl and owns a framework neutral TsgcNotificationInboxModel, public in InboxModel, which keeps the rows, the filters, the layout, the hit test and the keyboard; TsgcFMXNotificationInbox uses the same view model. It publishes the properties and events of the tables below plus Align, Anchors, BiDiMode, Enabled, Font, ParentBiDiMode, TabOrder, TabStop (True by default) and Visible.

### TsgcInboxTab

Each tab of Tabs is a TsgcInboxTab. A tab never lists dismissed items, except a tab of kind itkDismissed, which lists only them. Mark all as read works on the items of the active tab. Screen readers announce every tab and the restore button of a row.

| Property | Type | Description |
| --- | --- | --- |
| Caption | string | The text of the tab. Empty shows the translated name of the Kind. |
| Kind | TsgcInboxTabKind | itkAll (default), itkUnread, itkDismissed or itkCustom. itkAll, itkUnread and itkCustom never show dismissed items, itkDismissed shows only dismissed items. |
| ShowCounter | Boolean | A pill with the unread count of the tab, hidden at 0. Default False. |
| Groups | TStrings | The groups shown, one per line and case sensitive: the Group of the item must match a line. Empty shows every group. |
| Severities | TsgcNotificationSeverities | Only the notifications of these severities. Default every severity. |
| RowButton | TsgcInboxRowButton | irbDefault (default) is Restore in a dismissed tab and Dismiss in the others. Also irbNone, irbDismiss, irbRestore and irbCustom, which raises OnRowButtonClick. Dismiss shows nothing for items with CanDismiss False. |

### Mouse and keyboard

A click on a tab switches Filter, a click on "Mark all as read" marks the filtered notifications read, a click on a row marks it read and raises OnItemClick, a click on the read dot toggles the read state, the dismiss button dismisses the notification from the model, and an action button calls ExecuteAction of the model, which raises its OnAction. The wheel and the vertical scroll bar scroll the list. Up, Down, Home, End, PageUp and PageDown move the focus between rows, Enter activates the focused row, Space toggles its read state and Delete dismisses it, after which the focus moves to the next row. The focus ring and the dismiss button of the focused row show while the inbox has the focus, unless a click gave it the focus and no key was used since.

Right to left layouts (BiDiMode bdRightToLeft) are mirrored by the base control. The inbox is a UI Automation list with one element per row, and a filter change is announced politely. The texts of the tabs, the button, the day headers and the empty list come from the sgcNavigation language packs, see Accessibility and Localization.

### Example

An inbox docked at the right of a form, a method that shows only the urgent orders, and a click handler that uses the Url of the notification:

```pascal
uses
  Classes, Controls, Forms, Dialogs,
  sgcNavigation_Notification, sgcNavigation_Inbox, sgcNavigation_Inbox_VCL;

type
  TMainForm = class(TForm)
  private
    FInbox: TsgcVCLNotificationInbox;
    procedure InboxItemClick(Sender: TObject; aItem: TsgcNotificationItem);
  public
    procedure CreateInbox(aModel: TsgcNotificationModel);
    procedure ShowUrgentOrders;
  end;

procedure TMainForm.CreateInbox(aModel: TsgcNotificationModel);
begin
  FInbox := TsgcVCLNotificationInbox.Create(Self);
  FInbox.Parent := Self;
  FInbox.Align := alRight;
  FInbox.Width := 380;
  FInbox.Title := 'Notifications';
  FInbox.Model := aModel;
  FInbox.OnItemClick := InboxItemClick;
end;

procedure TMainForm.ShowUrgentOrders;
begin
  // the unread warnings and errors of the orders group
  FInbox.Filter := ifiUnread;
  FInbox.GroupFilter := 'orders';
  FInbox.Severities := [nsvWarning, nsvError];
end;

procedure TMainForm.InboxItemClick(Sender: TObject;
  aItem: TsgcNotificationItem);
begin
  // the inbox marked the item read before this event
  if aItem.Url <> '' then
    ShowMessage('Open ' + aItem.Url);
end;
```

```cpp
#include <vcl.h>
#include "sgcNavigation_Notification.hpp"
#include "sgcNavigation_Inbox.hpp"
#include "sgcNavigation_Inbox_VCL.hpp"

class TMainForm : public TForm
{
private:
  TsgcVCLNotificationInbox *FInbox;
  void __fastcall InboxItemClick(TObject *Sender, TsgcNotificationItem *aItem);
public:
  __fastcall TMainForm(TComponent *aOwner) : TForm(aOwner, 0) {}
  void CreateInbox(TsgcNotificationModel *aModel);
  void ShowUrgentOrders();
};

void TMainForm::CreateInbox(TsgcNotificationModel *aModel)
{
  FInbox = new TsgcVCLNotificationInbox(this);
  FInbox->Parent = this;
  FInbox->Align = alRight;
  FInbox->Width = 380;
  FInbox->Title = "Notifications";
  FInbox->Model = aModel;
  FInbox->OnItemClick = InboxItemClick;
}

void TMainForm::ShowUrgentOrders()
{
  // the unread warnings and errors of the orders group
  FInbox->Filter = ifiUnread;
  FInbox->GroupFilter = "orders";
  FInbox->Severities = TsgcNotificationSeverities() << nsvWarning << nsvError;
}

void __fastcall TMainForm::InboxItemClick(TObject *Sender,
  TsgcNotificationItem *aItem)
{
  // the inbox marked the item read before this event
  if (aItem->Url != "")
    ShowMessage("Open " + aItem->Url);
}
```

## Properties

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `InboxModel: TsgcNotificationInboxModel (read-only)` | [TsgcNotificationInboxModel](../types/TsgcNotificationInboxModel.md) | `__property TsgcNotificationInboxModel * InboxModel /* read-only */;` | Public, read only. The view model: RowCount, RowItem(aRow), UnreadCount (of the filtered list), ScrollY, FocusedRow, MarkAllRead, Refresh and the rectangles of the last layout. It also has RowOf(aItem), which finds the row of an item, RestoreRow(aRow) and TabUnreadCount(aTab). |
| `Align` |  | `__property Align;` |  |
| `Anchors: TAnchors` | `TAnchors` | `__property TAnchors Anchors;` |  |
| `BiDiMode: TBiDiMode` | `TBiDiMode` | `__property TBiDiMode BiDiMode;` |  |
| `Enabled: Boolean` | `Boolean` | `__property bool Enabled;` |  |
| `Font: TFont` | `TFont` | `__property TFont * Font;` |  |
| `ParentBiDiMode: Boolean` | `Boolean` | `__property bool ParentBiDiMode;` |  |
| `TabOrder: TTabOrder` | `TTabOrder` | `__property TTabOrder TabOrder;` |  |
| `TabStop: Boolean` | `Boolean` | `__property bool TabStop;` |  |
| `Visible: Boolean` | `Boolean` | `__property bool Visible;` |  |
| `EmptyText: string` | `string` | `__property UnicodeString EmptyText;` | The text of an empty list. Empty uses the localized text of the filter. |
| `Filter: TsgcInboxFilter` | [TsgcInboxFilter](../types/TsgcInboxFilter.md) | `__property TsgcInboxFilter Filter;` | ifiAll (default) or ifiUnread. Activates the first tab of that kind. It is not stored, the tabs are in Tabs. |
| `Tabs: TsgcInboxTabs` | [TsgcInboxTabs](../types/TsgcInboxTabs.md) | `__property TsgcInboxTabs * Tabs;` | TsgcInboxTabs. The tabs of the header. By default All and Unread, with the counter on Unread, so existing forms look the same. See TsgcInboxTab below. |
| `ActiveTab: Integer` | `Integer` | `__property int ActiveTab;` | The index of the selected tab. Set it to switch tab from code. Default 0. |
| `GroupFilter: string` | `string` | `__property UnicodeString GroupFilter;` | Only the notifications of this Group, case sensitive. Empty shows every group. |
| `Images: TCustomImageList` | `TCustomImageList` | `__property TCustomImageList * Images;` | The images of the ImageIndex of the notifications. Without an image the severity glyph is painted. |
| `ItemHeight: Integer` | `Integer` | `__property int ItemHeight;` | The height of a row in logical pixels, fixed so the list is virtualized. Default 64. |
| `Model: TsgcNotificationModel` | [TsgcNotificationModel](../types/TsgcNotificationModel.md) | `__property TsgcNotificationModel * Model;` | The notifications shown. Not owned; several views share one model. |
| `Severities: TsgcNotificationSeverities` | `TsgcNotificationSeverities` | `__property TsgcNotificationSeverities Severities;` | Only the notifications of these severities. Default every severity. |
| `ShowDayHeaders: Boolean` | `Boolean` | `__property bool ShowDayHeaders;` | A header line per local day. Default True. |
| `ShowHeader: Boolean` | `Boolean` | `__property bool ShowHeader;` | The header with the title, the tabs and the button. Default True. |
| `ShowMarkAllRead: Boolean` | `Boolean` | `__property bool ShowMarkAllRead;` | The "Mark all as read" button. It marks read the unread notifications that pass GroupFilter and Severities. Default True. |
| `Theme: TsgcUITheme` | [TsgcUITheme](../types/TsgcUITheme.md) | `__property TsgcUITheme Theme;` | utDefault by default, the application theme. |
| `Title: string` | `string` | `__property UnicodeString Title;` | The title of the header. Empty uses the localized "Notifications". |
| `FrameCount: Cardinal (read-only)` | `Cardinal` | `__property unsigned int FrameCount /* read-only */;` |  |
| `OverlayFrameCount: Cardinal (read-only)` | `Cardinal` | `__property unsigned int OverlayFrameCount /* read-only */;` |  |
| `MaxFPS: Integer` | `Integer` | `__property int MaxFPS;` |  |
| `AccessibleName: string` | `string` | `__property UnicodeString AccessibleName;` |  |
| `AccessibleDescription: string` | `string` | `__property UnicodeString AccessibleDescription;` |  |

## Events

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `OnFilterChange: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnFilterChange;` | TNotifyEvent. The All or Unread tab was selected. |
| `OnItemClick: TsgcInboxItemEvent` | [TsgcInboxItemEvent](../types/TsgcInboxItemEvent.md) | `__property TsgcInboxItemEvent OnItemClick;` | TsgcInboxItemEvent(Sender, aItem). A click on a row, or Enter on the focused row. The item is marked read before the event. |
| `OnTabChange: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnTabChange;` | TNotifyEvent. The selected tab changed. |
| `OnFilterItem: TsgcInboxFilterItemEvent` | [TsgcInboxFilterItemEvent](../types/TsgcInboxFilterItemEvent.md) | `__property TsgcInboxFilterItemEvent OnFilterItem;` | (Sender, aTab: TsgcInboxTab, aItem: TsgcNotificationItem, var aAccept: Boolean). Decides whether an item is listed in a tab. Set aAccept to False to hide it. |
| `OnDismissQuery: TsgcInboxItemQueryEvent` | [TsgcInboxItemQueryEvent](../types/TsgcInboxItemQueryEvent.md) | `__property TsgcInboxItemQueryEvent OnDismissQuery;` | (Sender, aItem: TsgcNotificationItem, var aAllow: Boolean). Asked before an item is dismissed, by the X button, the Delete key or DismissRow. Set aAllow to False to keep the item. |
| `OnMarkReadQuery: TsgcInboxItemQueryEvent` | [TsgcInboxItemQueryEvent](../types/TsgcInboxItemQueryEvent.md) | `__property TsgcInboxItemQueryEvent OnMarkReadQuery;` | (Sender, aItem: TsgcNotificationItem, var aAllow: Boolean). Asked before an item is marked read, by a click or Enter on the row, the read dot, Space and, for each item, Mark all as read. When it is denied on a click or Enter the item stays unread, but OnItemClick is still raised. |
| `OnRowButtonClick: TsgcInboxItemEvent` | [TsgcInboxItemEvent](../types/TsgcInboxItemEvent.md) | `__property TsgcInboxItemEvent OnRowButtonClick;` | TsgcInboxItemEvent(Sender, aItem). The row button of a tab with RowButton irbCustom was clicked. |

## Methods

Delphi

```pascal
procedure ContentChanged;
procedure OverlayChanged;
function ClientToLogical(const aPoint: TPoint): TPoint;
function LogicalToClient(const aRect: TRect): TRect;
function GetAccRoot: TsgcUIAccElement;
```

C++Builder

```cpp
void __fastcall ContentChanged();
void __fastcall OverlayChanged();
TPoint __fastcall ClientToLogical(const TPoint &aPoint);
TRect __fastcall LogicalToClient(const TRect &aRect);
TsgcUIAccElement * __fastcall GetAccRoot();
```

