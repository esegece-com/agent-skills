# TsgcHTMLComponent_Presence

kind: class
unit: sgcHTML_Component_Presence

## Properties

| Delphi | Type |
| --- | --- |
| `Users: TsgcHTMLPresenceUsers` | [TsgcHTMLPresenceUsers](./TsgcHTMLPresenceUsers.md) |
| `PresenceID: string` | `string` |
| `Layout: TsgcHTMLPresenceLayout` | [TsgcHTMLPresenceLayout](./TsgcHTMLPresenceLayout.md) |
| `MaxVisible: Integer` | `Integer` |
| `ShowStatusText: Boolean` | `Boolean` |
| `ShowCount: Boolean` | `Boolean` |
| `Title: string` | `string` |
| `AvatarSize: Integer` | `Integer` |
| `EmptyText: string` | `string` |
| `HTML: string (read-only)` | `string` |
| `ColumnWidthSet: Boolean (read-only)` | `Boolean` |
| `PageBuilder: TsgcHTMLPageBuilder` | [TsgcHTMLPageBuilder](./TsgcHTMLPageBuilder.md) |
| `Section: string` | `string` |
| `SectionTitle: string` | `string` |
| `SectionOrder: Integer` | `Integer` |
| `ColumnWidth: TsgcHTMLColWidth` | [TsgcHTMLColWidth](./TsgcHTMLColWidth.md) |
| `RowGroup: Integer` | `Integer` |
| `ComponentVisible: Boolean` | `Boolean` |
| `DataSource: TDataSource` | `TDataSource` |
| `DataAutoRefresh: Boolean` | `Boolean` |
| `HTMXEngine: TComponent` | `TComponent` |
| `ElementID: string` | `string` |
| `CSSClass: string` | `string` |
| `Style: string` | `string` |
| `Attributes: string` | `string` |
| `Slot: string` | `string` |
| `AriaLabel: string` | `string` |
| `AriaRole: string` | `string` |
| `AriaDescribedBy: string` | `string` |
| `Left` |  |
| `Top` |  |
| `Width` |  |
| `Height` |  |
| `Align` |  |
| `Anchors: TAnchors` | `TAnchors` |
| `Constraints: TSizeConstraints` | `TSizeConstraints` |
| `Hint: string` | `string` |
| `ShowHint: Boolean` | `Boolean` |
| `PopupMenu` |  |
| `Version: String (read-only)` | `String` |

## Events

| Delphi | Type |
| --- | --- |
| `OnDataChanged: TNotifyEvent` | `TNotifyEvent` |
| `OnBeforeRefresh: TNotifyEvent` | `TNotifyEvent` |
| `OnAfterRefresh: TNotifyEvent` | `TNotifyEvent` |
| `OnClick: TNotifyEvent` | `TNotifyEvent` |
| `OnDblClick: TNotifyEvent` | `TNotifyEvent` |

## Methods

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

