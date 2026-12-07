# TsgcHTMLComponent_Presence

unit: sgcHTML_Component_Presence
Edition: All-Access

Add `sgcHTML_Component_Presence` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Properties

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `Users: TsgcHTMLPresenceUsers` | [TsgcHTMLPresenceUsers](../types/TsgcHTMLPresenceUsers.md) | `__property TsgcHTMLPresenceUsers * Users;` |
| `PresenceID: string` | `string` | `__property UnicodeString PresenceID;` |
| `Layout: TsgcHTMLPresenceLayout` | [TsgcHTMLPresenceLayout](../types/TsgcHTMLPresenceLayout.md) | `__property TsgcHTMLPresenceLayout Layout;` |
| `MaxVisible: Integer` | `Integer` | `__property int MaxVisible;` |
| `ShowStatusText: Boolean` | `Boolean` | `__property bool ShowStatusText;` |
| `ShowCount: Boolean` | `Boolean` | `__property bool ShowCount;` |
| `Title: string` | `string` | `__property UnicodeString Title;` |
| `AvatarSize: Integer` | `Integer` | `__property int AvatarSize;` |
| `EmptyText: string` | `string` | `__property UnicodeString EmptyText;` |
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
| `OnDataChanged: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnDataChanged;` |
| `OnBeforeRefresh: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnBeforeRefresh;` |
| `OnAfterRefresh: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnAfterRefresh;` |
| `OnClick: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnClick;` |
| `OnDblClick: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnDblClick;` |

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
function DispatchComponentEvent(const aEvent: string; const aParams: TStrings; var aResponse: string): Boolean;
function ServesComponentFiles: Boolean;
function MaxComponentEventBody: Int64;
function DispatchComponentFile(const aParams: TStrings; var aStatus: Integer; var aContentType: string; const aHeaders: TStrings; var aStream: TStream): Boolean;
```

C++Builder

```cpp
TsgcHTMLPresenceUser * __fastcall AddUser(const UnicodeString aId, const UnicodeString aDisplayName, TsgcHTMLPresenceStatus aStatus = psOnline, const UnicodeString aAvatarURL = '', const UnicodeString aStatusText = '');
void __fastcall SetUserStatus(const UnicodeString aId, TsgcHTMLPresenceStatus aStatus, const UnicodeString aStatusText = '');
void __fastcall RemoveUser(const UnicodeString aId);
UnicodeString __fastcall GetUserFragmentHTML(const UnicodeString aId);
UnicodeString __fastcall GetCountFragmentHTML();
UnicodeString __fastcall GetMoreFragmentHTML();
UnicodeString __fastcall GetEmptyFragmentHTML();
int __fastcall GetOnlineCount();
bool __fastcall DispatchComponentEvent(const UnicodeString aEvent, TStrings * const aParams, UnicodeString &aResponse);
bool __fastcall ServesComponentFiles();
long long __fastcall MaxComponentEventBody();
bool __fastcall DispatchComponentFile(TStrings * const aParams, int &aStatus, UnicodeString &aContentType, TStrings * const aHeaders, TStream * &aStream);
```

