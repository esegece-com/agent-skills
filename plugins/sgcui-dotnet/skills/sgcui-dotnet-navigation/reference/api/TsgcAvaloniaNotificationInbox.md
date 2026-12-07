# TsgcAvaloniaNotificationInbox

namespace: esegece.sgcNavigation
assembly: esegece.sgcNavigation.Avalonia
host: Avalonia
delphi: TsgcVCLNotificationInbox, TsgcFMXNotificationInbox (unit sgcNavigation_Inbox_VCL)

Add `using esegece.sgcNavigation;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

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

### .NET

The WinForms class is **TsgcWinFormsNotificationInbox**, with the view model TsgcNotificationInboxModel, in the esegece.sgcNavigation namespace. See .NET Classes.

## XAML

Declare the namespace on the root element of the `.axaml` file, then the control:

```xml
xmlns:sgc="https://www.esegece.com/sgcui"

<sgc:TsgcAvaloniaNotificationInbox x:Name="AvaloniaNotificationInbox1" />
```

Properties listed below can be set as XAML attributes when their type has a
text form (numbers, strings, booleans, enums); the others are set in code.

## Bindable properties

Avalonia properties, the targets of bindings, styles and animations:

| Field | Property type | Owner |
| --- | --- | --- |
| `EmptyTextProperty` | `string` | `TsgcAvaloniaNotificationInbox` |
| `FilterProperty` | `TsgcInboxFilter` | `TsgcAvaloniaNotificationInbox` |
| `GroupFilterProperty` | `string` | `TsgcAvaloniaNotificationInbox` |
| `ItemHeightProperty` | `int` | `TsgcAvaloniaNotificationInbox` |
| `SeveritiesProperty` | `TsgcNotificationSeverities` | `TsgcAvaloniaNotificationInbox` |
| `ShowDayHeadersProperty` | `bool` | `TsgcAvaloniaNotificationInbox` |
| `ShowHeaderProperty` | `bool` | `TsgcAvaloniaNotificationInbox` |
| `ShowMarkAllReadProperty` | `bool` | `TsgcAvaloniaNotificationInbox` |
| `ThemeProperty` | `TsgcUITheme` | `TsgcAvaloniaNotificationInbox` |
| `TitleProperty` | `string` | `TsgcAvaloniaNotificationInbox` |

## Properties

| Property | Type | Description |
| --- | --- | --- |
| `string EmptyText { get; set; }` | `string` | The text of an empty list. Empty uses the localized text of the filter. |
| `TsgcInboxFilter Filter { get; set; }` | [TsgcInboxFilter](../types/TsgcInboxFilter.md) | ifiAll (default) or ifiUnread. Activates the first tab of that kind. It is not stored, the tabs are in Tabs. |
| `uint FrameCount { get; }` | `uint` | |
| `string GroupFilter { get; set; }` | `string` | Only the notifications of this Group, case sensitive. Empty shows every group. |
| `IList<IImage> Images { get; set; }` | `IList<IImage>` | The images of the ImageIndex of the notifications. Without an image the severity glyph is painted. |
| `TsgcNotificationInboxModel InboxModel { get; }` | [TsgcNotificationInboxModel](../types/TsgcNotificationInboxModel.md) | Public, read only. The view model: RowCount, RowItem(aRow), UnreadCount (of the filtered list), ScrollY, FocusedRow, MarkAllRead, Refresh and the rectangles of the last layout. It also has RowOf(aItem), which finds the row of an item, RestoreRow(aRow) and TabUnreadCount(aTab). |
| `int ItemHeight { get; set; }` | `int` | The height of a row in logical pixels, fixed so the list is virtualized. Default 64. |
| `int MaxFPS { get; set; }` | `int` | |
| `TsgcNotificationModel Model { get; set; }` | `TsgcNotificationModel` | The notifications shown. Not owned; several views share one model. |
| `TsgcUINotifyEvent OnFilterChange { get; set; }` | [TsgcUINotifyEvent](../types/TsgcUINotifyEvent.md) | TNotifyEvent. The All or Unread tab was selected. |
| `TsgcInboxItemEvent OnItemClick { get; set; }` | [TsgcInboxItemEvent](../types/TsgcInboxItemEvent.md) | TsgcInboxItemEvent(Sender, aItem). A click on a row, or Enter on the focused row. The item is marked read before the event. |
| `uint OverlayFrameCount { get; }` | `uint` | |
| `TsgcNotificationSeverities Severities { get; set; }` | [TsgcNotificationSeverities](../types/TsgcNotificationSeverities.md) | Only the notifications of these severities. Default every severity. |
| `bool ShowDayHeaders { get; set; }` | `bool` | A header line per local day. Default True. |
| `bool ShowHeader { get; set; }` | `bool` | The header with the title, the tabs and the button. Default True. |
| `bool ShowMarkAllRead { get; set; }` | `bool` | The "Mark all as read" button. It marks read the unread notifications that pass GroupFilter and Severities. Default True. |
| `TsgcUITheme Theme { get; set; }` | [TsgcUITheme](../types/TsgcUITheme.md) | utDefault by default, the application theme. |
| `string Title { get; set; }` | `string` | The title of the header. Empty uses the localized "Notifications". |

## Methods

| Method | Returns | Description |
| --- | --- | --- |
| `Point ClientToLogical(Point aPoint)` | `Point` | |
| `void ContentChanged()` | `void` | |
| `void Dispose()` | `void` | |
| `TsgcUIAccElement GetAccRoot()` | [TsgcUIAccElement](../types/TsgcUIAccElement.md) | |
| `bool HitTest(Point point)` | `bool` | |
| `Rect LogicalToClient(Rect aRect)` | `Rect` | |
| `void OverlayChanged()` | `void` | |
| `void Render(DrawingContext context)` | `void` | |
| `bool RenderPrint(TsgcUICanvas aCanvas, int aWidth, int aHeight, double aScale)` | `bool` | |

