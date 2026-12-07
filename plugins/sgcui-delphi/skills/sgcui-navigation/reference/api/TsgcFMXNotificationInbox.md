# TsgcFMXNotificationInbox

unit: sgcNavigation_Inbox_FMX

Add `sgcNavigation_Inbox_FMX` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Overview

**Unit:** sgcNavigation_Inbox_FMX. **Package:** sgcNavigationFMX (runtime), on the **SGC Navigation** palette page. .NET: TsgcWpfNotificationInbox and TsgcAvaloniaNotificationInbox.

The FireMonkey notification inbox, from Delphi XE6: the notifications of a TsgcNotificationModel, newest first and grouped by local day, under a header with the title, the All and Unread tabs and a "Mark all as read" button. It shows and behaves like TsgcVCLNotificationInbox, owns the same framework neutral TsgcNotificationInboxModel (public in InboxModel) and follows the model at once. See Notification Inbox.

The notification inbox is in every edition of sgcNavigation, Community included.

The control descends from TsgcUIFMXControl. A vertical TScrollBar child shows while the list scrolls; in right to left it moves to the left edge. Besides the properties of the table it publishes Align, Anchors, CanFocus (True by default), Enabled, Height, HitTest, Margins, Opacity, Position, Size, TabOrder, TabStop, Visible, Width, ParentShowHint and ShowHint.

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

### Mouse, touch and keyboard

The tabs, the "Mark all as read" button, the rows, the read dot, the dismiss button and the action buttons work as in TsgcVCLNotificationInbox, and so do the keys: Up, Down, Home, End, PageUp and PageDown move the focus, Enter activates, Space toggles read and Delete dismisses. The wheel and the scroll bar scroll the list. Right to left (BiDiMode bdRightToLeft) mirrors the canvas, the pointer, the accessible bounds and the scroll bar. The accessible root is a list with one element per row, and a filter change is announced politely. See Accessibility.

### Example

An inbox that fills a form, with its own title and empty text, and handlers for the tabs and the rows:

```pascal
uses
  System.Classes, FMX.Types, FMX.Forms,
  sgcNavigation_Notification, sgcNavigation_Inbox, sgcNavigation_Inbox_FMX;

type
  TMainForm = class(TForm)
  private
    FInbox: TsgcFMXNotificationInbox;
    procedure InboxFilterChange(Sender: TObject);
    procedure InboxItemClick(Sender: TObject; aItem: TsgcNotificationItem);
  public
    procedure CreateInbox(aModel: TsgcNotificationModel);
  end;

procedure TMainForm.CreateInbox(aModel: TsgcNotificationModel);
begin
  FInbox := TsgcFMXNotificationInbox.Create(Self);
  FInbox.Parent := Self;
  FInbox.Align := TAlignLayout.Client;
  FInbox.Title := 'Activity';
  FInbox.EmptyText := 'You are up to date';
  FInbox.Model := aModel;
  FInbox.OnFilterChange := InboxFilterChange;
  FInbox.OnItemClick := InboxItemClick;
end;

procedure TMainForm.InboxFilterChange(Sender: TObject);
begin
  if FInbox.Filter = ifiUnread then
    Caption := 'Unread notifications'
  else
    Caption := 'All notifications';
end;

procedure TMainForm.InboxItemClick(Sender: TObject;
  aItem: TsgcNotificationItem);
begin
  // the inbox marked the item read before this event
  Caption := aItem.Title;
end;
```

```cpp
#include <fmx.h>
#include "sgcNavigation_Notification.hpp"
#include "sgcNavigation_Inbox.hpp"
#include "sgcNavigation_Inbox_FMX.hpp"

class TMainForm : public TForm
{
private:
  TsgcFMXNotificationInbox *FInbox;
  void __fastcall InboxFilterChange(TObject *Sender);
  void __fastcall InboxItemClick(TObject *Sender, TsgcNotificationItem *aItem);
public:
  __fastcall TMainForm(TComponent *aOwner) : TForm(aOwner, 0) {}
  void CreateInbox(TsgcNotificationModel *aModel);
};

void TMainForm::CreateInbox(TsgcNotificationModel *aModel)
{
  FInbox = new TsgcFMXNotificationInbox(this);
  FInbox->Parent = this;
  FInbox->Align = TAlignLayout::Client;
  FInbox->Title = "Activity";
  FInbox->EmptyText = "You are up to date";
  FInbox->Model = aModel;
  FInbox->OnFilterChange = InboxFilterChange;
  FInbox->OnItemClick = InboxItemClick;
}

void __fastcall TMainForm::InboxFilterChange(TObject *Sender)
{
  if (FInbox->Filter == ifiUnread)
    Caption = "Unread notifications";
  else
    Caption = "All notifications";
}

void __fastcall TMainForm::InboxItemClick(TObject *Sender,
  TsgcNotificationItem *aItem)
{
  // the inbox marked the item read before this event
  Caption = aItem->Title;
}
```

## Properties

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `InboxModel: TsgcNotificationInboxModel (read-only)` | [TsgcNotificationInboxModel](../types/TsgcNotificationInboxModel.md) | `__property TsgcNotificationInboxModel * InboxModel /* read-only */;` | Public, read only. The view model with the rows, the scroll position and the focus. It also has RowOf(aItem), which finds the row of an item, RestoreRow(aRow) and TabUnreadCount(aTab). |
| `Align` |  | `__property Align;` |  |
| `Anchors: TAnchors` | `TAnchors` | `__property TAnchors Anchors;` |  |
| `CanFocus` |  | `__property CanFocus;` |  |
| `Enabled: Boolean` | `Boolean` | `__property bool Enabled;` |  |
| `Height` |  | `__property Height;` |  |
| `HitTest` |  | `__property HitTest;` |  |
| `Margins` |  | `__property Margins;` |  |
| `Opacity` |  | `__property Opacity;` |  |
| `Position` |  | `__property Position;` |  |
| `Size` |  | `__property Size;` |  |
| `TabOrder: TTabOrder` | `TTabOrder` | `__property TTabOrder TabOrder;` |  |
| `TabStop: Boolean` | `Boolean` | `__property bool TabStop;` |  |
| `Visible: Boolean` | `Boolean` | `__property bool Visible;` |  |
| `Width` |  | `__property Width;` |  |
| `ParentShowHint: Boolean` | `Boolean` | `__property bool ParentShowHint;` |  |
| `ShowHint: Boolean` | `Boolean` | `__property bool ShowHint;` |  |
| `EmptyText: string` | `string` | `__property UnicodeString EmptyText;` | The header title and the text of an empty list. Empty uses the localized texts. |
| `Filter: TsgcInboxFilter` | [TsgcInboxFilter](../types/TsgcInboxFilter.md) | `__property TsgcInboxFilter Filter;` | ifiAll (default) or ifiUnread. Activates the first tab of that kind. It is not stored, the tabs are in Tabs. |
| `Tabs: TsgcInboxTabs` | [TsgcInboxTabs](../types/TsgcInboxTabs.md) | `__property TsgcInboxTabs * Tabs;` | TsgcInboxTabs. The tabs of the header. By default All and Unread, with the counter on Unread, so existing forms look the same. See TsgcInboxTab below. |
| `ActiveTab: Integer` | `Integer` | `__property int ActiveTab;` | The index of the selected tab. Set it to switch tab from code. Default 0. |
| `GroupFilter: string` | `string` | `__property UnicodeString GroupFilter;` | Only the notifications of this Group. Empty shows every group. |
| `Images: TCustomImageList` | `TCustomImageList` | `__property TCustomImageList * Images;` | From Delphi XE8. The images of the ImageIndex of the notifications. |
| `ItemHeight: Integer` | `Integer` | `__property int ItemHeight;` | The height of a row in logical units. Default 64. |
| `Model: TsgcNotificationModel` | [TsgcNotificationModel](../types/TsgcNotificationModel.md) | `__property TsgcNotificationModel * Model;` | The notifications shown. Not owned. |
| `Severities: TsgcNotificationSeverities` | `TsgcNotificationSeverities` | `__property TsgcNotificationSeverities Severities;` | Only the notifications of these severities. Default every severity. |
| `ShowDayHeaders: Boolean` | `Boolean` | `__property bool ShowDayHeaders;` | The header, the "Mark all as read" button and the day header lines. All True by default. |
| `ShowHeader: Boolean` | `Boolean` | `__property bool ShowHeader;` | The header, the "Mark all as read" button and the day header lines. All True by default. |
| `ShowMarkAllRead: Boolean` | `Boolean` | `__property bool ShowMarkAllRead;` | The header, the "Mark all as read" button and the day header lines. All True by default. |
| `Theme: TsgcUITheme` | [TsgcUITheme](../types/TsgcUITheme.md) | `__property TsgcUITheme Theme;` | utDefault by default, the application theme. |
| `Title: string` | `string` | `__property UnicodeString Title;` | The header title and the text of an empty list. Empty uses the localized texts. |
| `FrameCount: Cardinal (read-only)` | `Cardinal` | `__property unsigned int FrameCount /* read-only */;` |  |
| `OverlayFrameCount: Cardinal (read-only)` | `Cardinal` | `__property unsigned int OverlayFrameCount /* read-only */;` |  |
| `MaxFPS: Integer` | `Integer` | `__property int MaxFPS;` |  |
| `BiDiMode: TBiDiMode` | `TBiDiMode` | `__property TBiDiMode BiDiMode;` |  |
| `ParentBiDiMode: Boolean` | `Boolean` | `__property bool ParentBiDiMode;` |  |
| `AccessibleName: string` | `string` | `__property UnicodeString AccessibleName;` |  |
| `AccessibleDescription: string` | `string` | `__property UnicodeString AccessibleDescription;` |  |

## Events

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `OnFilterChange: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnFilterChange;` | TNotifyEvent. The All or Unread tab was selected. |
| `OnItemClick: TsgcInboxItemEvent` | [TsgcInboxItemEvent](../types/TsgcInboxItemEvent.md) | `__property TsgcInboxItemEvent OnItemClick;` | TsgcInboxItemEvent(Sender, aItem). A tap or click on a row, or Enter on the focused row. The item is marked read before the event. |
| `OnTabChange: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnTabChange;` | TNotifyEvent. The selected tab changed. |
| `OnFilterItem: TsgcInboxFilterItemEvent` | [TsgcInboxFilterItemEvent](../types/TsgcInboxFilterItemEvent.md) | `__property TsgcInboxFilterItemEvent OnFilterItem;` | (Sender, aTab: TsgcInboxTab, aItem: TsgcNotificationItem, var aAccept: Boolean). Decides whether an item is listed in a tab. Set aAccept to False to hide it. |
| `OnDismissQuery: TsgcInboxItemQueryEvent` | [TsgcInboxItemQueryEvent](../types/TsgcInboxItemQueryEvent.md) | `__property TsgcInboxItemQueryEvent OnDismissQuery;` | (Sender, aItem: TsgcNotificationItem, var aAllow: Boolean). Asked before an item is dismissed, by the X button, the Delete key or DismissRow. Set aAllow to False to keep the item. |
| `OnMarkReadQuery: TsgcInboxItemQueryEvent` | [TsgcInboxItemQueryEvent](../types/TsgcInboxItemQueryEvent.md) | `__property TsgcInboxItemQueryEvent OnMarkReadQuery;` | (Sender, aItem: TsgcNotificationItem, var aAllow: Boolean). Asked before an item is marked read, by a click or Enter on the row, the read dot, Space and, for each item, Mark all as read. When it is denied on a click or Enter the item stays unread, but OnItemClick is still raised. |
| `OnRowButtonClick: TsgcInboxItemEvent` | [TsgcInboxItemEvent](../types/TsgcInboxItemEvent.md) | `__property TsgcInboxItemEvent OnRowButtonClick;` | TsgcInboxItemEvent(Sender, aItem). The row button of a tab with RowButton irbCustom was clicked. |

## Methods

Delphi

```pascal
class function DetectPixelOrder(var aData: TBitmapData): TsgcUIFMXPixelOrder;
class procedure CopyToBitmapData(aRasterizer: TsgcUIRasterizer; var aData: TBitmapData);
procedure ContentChanged;
procedure OverlayChanged;
function ResolvedBiDiMode: TBiDiMode;
function LogicalPoint(X, Y: Single): TPointF;
function GetAccRoot: TsgcUIAccElement;
```

C++Builder

```cpp
static TsgcUIFMXPixelOrder __fastcall DetectPixelOrder(TBitmapData &aData);
static void __fastcall CopyToBitmapData(TsgcUIRasterizer * aRasterizer, TBitmapData &aData);
void __fastcall ContentChanged();
void __fastcall OverlayChanged();
TBiDiMode __fastcall ResolvedBiDiMode();
TPointF __fastcall LogicalPoint(float X, float Y);
TsgcUIAccElement * __fastcall GetAccRoot();
```

