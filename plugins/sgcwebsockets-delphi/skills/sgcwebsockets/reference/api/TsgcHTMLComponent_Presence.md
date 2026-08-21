# TsgcHTMLComponent_Presence

unit: sgcHTML_Component_Presence
Edition: All-Access

Add `sgcHTML_Component_Presence` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Properties

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `Users: TsgcHTMLPresenceUsers` | [TsgcHTMLPresenceUsers](../types/TsgcHTMLPresenceUsers.md) | `__property TsgcHTMLPresenceUsers * Users;` |
| `PresenceID: string` | `string` | `__property UnicodeString PresenceID;` |
| `Layout: TsgcHTMLPresenceLayout` | [TsgcHTMLPresenceLayout](../types/TsgcHTMLPresenceLayout.md) | `__property TsgcHTMLPresenceLayout * Layout;` |
| `MaxVisible: Integer` | `Integer` | `__property int MaxVisible;` |
| `ShowStatusText: Boolean` | `Boolean` | `__property bool ShowStatusText;` |
| `ShowCount: Boolean` | `Boolean` | `__property bool ShowCount;` |
| `Title: string` | `string` | `__property UnicodeString Title;` |
| `AvatarSize: Integer` | `Integer` | `__property int AvatarSize;` |
| `EmptyText: string` | `string` | `__property UnicodeString EmptyText;` |
| `HTML: string (read-only)` | `string` | `__property UnicodeString HTML /* read-only */;` |
| `PageBuilder: TsgcHTMLPageBuilder` | [TsgcHTMLPageBuilder](../types/TsgcHTMLPageBuilder.md) | `__property TsgcHTMLPageBuilder * PageBuilder;` |
| `Section: string` | `string` | `__property UnicodeString Section;` |
| `SectionTitle: string` | `string` | `__property UnicodeString SectionTitle;` |
| `SectionOrder: Integer` | `Integer` | `__property int SectionOrder;` |
| `ColumnWidth: TsgcHTMLColWidth` | [TsgcHTMLColWidth](../types/TsgcHTMLColWidth.md) | `__property TsgcHTMLColWidth * ColumnWidth;` |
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
| `Left` |  | `__property Left;` |
| `Top` |  | `__property Top;` |
| `Width` |  | `__property Width;` |
| `Height` |  | `__property Height;` |
| `Align` |  | `__property Align;` |
| `Anchors` |  | `__property Anchors;` |
| `Constraints` |  | `__property Constraints;` |
| `Hint` |  | `__property Hint;` |
| `ShowHint` |  | `__property ShowHint;` |
| `PopupMenu` |  | `__property PopupMenu;` |
| `Version: String (read-only)` | `String` | `__property UnicodeString Version /* read-only */;` |

## Events

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `OnDataChanged: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnDataChanged;` |
| `OnBeforeRefresh: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnBeforeRefresh;` |
| `OnAfterRefresh: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnAfterRefresh;` |
| `OnClick: string` | `string` | `__property UnicodeString OnClick;` |
| `OnDblClick` |  | `__property OnDblClick;` |

## Methods

Delphi

```pascal
function AddUser(const aId, aDisplayName: string; aStatus: TsgcHTMLPresenceStatus = psOnline; const aAvatarURL: string = ''; const aStatusText: string = ''): TsgcHTMLPresenceUser;
procedure SetUserStatus(const aId: string; aStatus: TsgcHTMLPresenceStatus; const aStatusText: string = '');
procedure RemoveUser(const aId: string);
function GetUserFragmentHTML(const aId: string): string;
function GetCountFragmentHTML: string;
function GetMoreFragmentHTML: string;
function GetEmptyFragmentHTML: string;
function GetOnlineCount: Integer;
```

C++Builder

```cpp
TsgcHTMLPresenceUser * __fastcall AddUser(const UnicodeString aId, const UnicodeString aDisplayName, TsgcHTMLPresenceStatus * aStatus = psOnline, const UnicodeString aAvatarURL = '', const UnicodeString aStatusText = '');
void __fastcall SetUserStatus(const UnicodeString aId, TsgcHTMLPresenceStatus * aStatus, const UnicodeString aStatusText = '');
void __fastcall RemoveUser(const UnicodeString aId);
UnicodeString __fastcall GetUserFragmentHTML(const UnicodeString aId);
UnicodeString __fastcall GetCountFragmentHTML();
UnicodeString __fastcall GetMoreFragmentHTML();
UnicodeString __fastcall GetEmptyFragmentHTML();
int __fastcall GetOnlineCount();
```

