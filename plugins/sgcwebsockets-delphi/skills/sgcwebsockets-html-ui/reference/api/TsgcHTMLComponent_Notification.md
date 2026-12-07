# TsgcHTMLComponent_Notification

unit: sgcHTML_Component_Notification
Edition: All-Access

Add `sgcHTML_Component_Notification` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Properties

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `UnreadCount: Integer (read-only)` | `Integer` | `__property int UnreadCount /* read-only */;` |
| `LastFragmentHTML: string (read-only)` | `string` | `__property UnicodeString LastFragmentHTML /* read-only */;` |
| `Items: TsgcHTMLNotificationItems` | [TsgcHTMLNotificationItems](../types/TsgcHTMLNotificationItems.md) | `__property TsgcHTMLNotificationItems * Items;` |
| `NotificationID: string` | `string` | `__property UnicodeString NotificationID;` |
| `Title: string` | `string` | `__property UnicodeString Title;` |
| `EmptyText: string` | `string` | `__property UnicodeString EmptyText;` |
| `MaxVisible: Integer` | `Integer` | `__property int MaxVisible;` |
| `BellIcon: string` | `string` | `__property UnicodeString BellIcon;` |
| `ShowBadge: Boolean` | `Boolean` | `__property bool ShowBadge;` |
| `Presence: TsgcHTMLComponent_Presence` | [TsgcHTMLComponent_Presence](../types/TsgcHTMLComponent_Presence.md) | `__property TsgcHTMLComponent_Presence * Presence;` |
| `WebPush: TsgcHTMLWebPush` | [TsgcHTMLWebPush](../types/TsgcHTMLWebPush.md) | `__property TsgcHTMLWebPush * WebPush;` |
| `HTML: string (read-only)` | `string` | `__property UnicodeString HTML /* read-only */;` |
| `ColumnWidthSet: Boolean (read-only)` | `Boolean` | `__property bool ColumnWidthSet /* read-only */;` |
| `PageBuilder: TsgcHTMLPageBuilder` | [TsgcHTMLPageBuilder](../types/TsgcHTMLPageBuilder.md) | `__property TsgcHTMLPageBuilder * PageBuilder;` |
| `Section: string` | `string` | `__property UnicodeString Section;` |
| `SectionTitle: string` | `string` | `__property UnicodeString SectionTitle;` |
| `SectionOrder: Integer` | `Integer` | `__property int SectionOrder;` |
| `ColumnWidth: TsgcHTMLColWidth` | [TsgcHTMLColWidth](../types/TsgcHTMLColWidth.md) | `__property TsgcHTMLColWidth ColumnWidth;` |
| `RowGroup: Integer` | `Integer` | `__property int RowGroup;` |
| `ComponentVisible: Boolean` | `Boolean` | `__property bool ComponentVisible;` |
| `DataSource: TDataSource` | `TDataSource` | `__property TDataSource * DataSource;` |
| `DataAutoRefresh: Boolean` | `Boolean` | `__property bool DataAutoRefresh;` |
| `HTMXEngine: TComponent` | `TComponent` | `__property TComponent * HTMXEngine;` |
| `ElementID: string` | `string` | `__property UnicodeString ElementID;` |
| `CSSClass: string` | `string` | `__property UnicodeString CSSClass;` |
| `Style: string` | `string` | `__property UnicodeString Style;` |
| `Attributes: string` | `string` | `__property UnicodeString Attributes;` |
| `Slot: string` | `string` | `__property UnicodeString Slot;` |
| `AriaLabel: string` | `string` | `__property UnicodeString AriaLabel;` |
| `AriaRole: string` | `string` | `__property UnicodeString AriaRole;` |
| `AriaDescribedBy: string` | `string` | `__property UnicodeString AriaDescribedBy;` |
| `Left` |  | `__property Left;` |
| `Top` |  | `__property Top;` |
| `Width` |  | `__property Width;` |
| `Height` |  | `__property Height;` |
| `Align` |  | `__property Align;` |
| `Anchors: TAnchors` | `TAnchors` | `__property TAnchors Anchors;` |
| `Constraints: TSizeConstraints` | `TSizeConstraints` | `__property TSizeConstraints * Constraints;` |
| `Hint: string` | `string` | `__property UnicodeString Hint;` |
| `ShowHint: Boolean` | `Boolean` | `__property bool ShowHint;` |
| `PopupMenu` |  | `__property PopupMenu;` |
| `Version: String (read-only)` | `String` | `__property UnicodeString Version /* read-only */;` |

## Events

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `OnGetChannel: TsgcHTMLNotificationGetChannelEvent` | [TsgcHTMLNotificationGetChannelEvent](../types/TsgcHTMLNotificationGetChannelEvent.md) | `__property TsgcHTMLNotificationGetChannelEvent OnGetChannel;` |
| `OnDataChanged: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnDataChanged;` |
| `OnBeforeRefresh: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnBeforeRefresh;` |
| `OnAfterRefresh: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnAfterRefresh;` |
| `OnClick: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnClick;` |
| `OnDblClick: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnDblClick;` |

## Methods

Delphi

```pascal
procedure AddNotification(const aTitle, aMessage: string; aColor: TsgcHTMLColor = hcPrimary; const aTimestamp: string = '');
function AddNotification(const aId, aTitle, aMessage: string; aColor: TsgcHTMLColor = hcPrimary; const aTimestamp: string = ''): TsgcHTMLNotificationItem;
function AddNotification(const aUserID, aId, aTitle, aMessage: string; const aCategory: string = ''; aColor: TsgcHTMLColor = hcPrimary; const aTimestamp: string = ''; const aURL: string = ''; const aIcon: string = ''): TsgcHTMLNotificationItem;
function IsUserConnected(const aUserID: string): Boolean;
procedure MarkAsRead(const aId: string);
function GetUnreadCount: Integer;
function GetNotificationFragmentHTML(const aId: string): string;
function GetBadgeFragmentHTML: string;
function GetBadgeHTML: string;
function DispatchComponentEvent(const aEvent: string; const aParams: TStrings; var aResponse: string): Boolean;
function ServesComponentFiles: Boolean;
function MaxComponentEventBody: Int64;
function DispatchComponentFile(const aParams: TStrings; var aStatus: Integer; var aContentType: string; const aHeaders: TStrings; var aStream: TStream): Boolean;
```

C++Builder

```cpp
void __fastcall AddNotification(const UnicodeString aTitle, const UnicodeString aMessage, TsgcHTMLColor aColor = hcPrimary, const UnicodeString aTimestamp = '');
TsgcHTMLNotificationItem * __fastcall AddNotification(const UnicodeString aId, const UnicodeString aTitle, const UnicodeString aMessage, TsgcHTMLColor aColor = hcPrimary, const UnicodeString aTimestamp = '');
TsgcHTMLNotificationItem * __fastcall AddNotification(const UnicodeString aUserID, const UnicodeString aId, const UnicodeString aTitle, const UnicodeString aMessage, const UnicodeString aCategory = '', TsgcHTMLColor aColor = hcPrimary, const UnicodeString aTimestamp = '', const UnicodeString aURL = '', const UnicodeString aIcon = '');
bool __fastcall IsUserConnected(const UnicodeString aUserID);
void __fastcall MarkAsRead(const UnicodeString aId);
int __fastcall GetUnreadCount();
UnicodeString __fastcall GetNotificationFragmentHTML(const UnicodeString aId);
UnicodeString __fastcall GetBadgeFragmentHTML();
UnicodeString __fastcall GetBadgeHTML();
bool __fastcall DispatchComponentEvent(const UnicodeString aEvent, TStrings * const aParams, UnicodeString &aResponse);
bool __fastcall ServesComponentFiles();
long long __fastcall MaxComponentEventBody();
bool __fastcall DispatchComponentFile(TStrings * const aParams, int &aStatus, UnicodeString &aContentType, TStrings * const aHeaders, TStream * &aStream);
```

