# TsgcHTMLComponent_UserManagement

unit: sgcHTML_Component_UserManagement
Edition: All-Access

Add `sgcHTML_Component_UserManagement` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Properties

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `Users: TsgcHTMLUsers` | [TsgcHTMLUsers](../types/TsgcHTMLUsers.md) | `__property TsgcHTMLUsers * Users;` |
| `TableID: string` | `string` | `__property UnicodeString TableID;` |
| `ShowSearch: Boolean` | `Boolean` | `__property bool ShowSearch;` |
| `ShowAddButton: Boolean` | `Boolean` | `__property bool ShowAddButton;` |
| `AddCaption: string` | `string` | `__property UnicodeString AddCaption;` |
| `SearchPlaceholder: string` | `string` | `__property UnicodeString SearchPlaceholder;` |
| `ShowRoles: Boolean` | `Boolean` | `__property bool ShowRoles;` |
| `ShowStatus: Boolean` | `Boolean` | `__property bool ShowStatus;` |
| `ShowLastLogin: Boolean` | `Boolean` | `__property bool ShowLastLogin;` |
| `ShowActions: Boolean` | `Boolean` | `__property bool ShowActions;` |
| `AllowImpersonate: Boolean` | `Boolean` | `__property bool AllowImpersonate;` |
| `AllowDelete: Boolean` | `Boolean` | `__property bool AllowDelete;` |
| `PageSize: Integer` | `Integer` | `__property int PageSize;` |
| `Striped: Boolean` | `Boolean` | `__property bool Striped;` |
| `Bordered: Boolean` | `Boolean` | `__property bool Bordered;` |
| `Hover: Boolean` | `Boolean` | `__property bool Hover;` |
| `EmptyText: string` | `string` | `__property UnicodeString EmptyText;` |
| `IdField: string` | `string` | `__property UnicodeString IdField;` |
| `UserNameField: string` | `string` | `__property UnicodeString UserNameField;` |
| `DisplayNameField: string` | `string` | `__property UnicodeString DisplayNameField;` |
| `EmailField: string` | `string` | `__property UnicodeString EmailField;` |
| `AvatarURLField: string` | `string` | `__property UnicodeString AvatarURLField;` |
| `RolesField: string` | `string` | `__property UnicodeString RolesField;` |
| `StatusField: string` | `string` | `__property UnicodeString StatusField;` |
| `LastLoginField: string` | `string` | `__property UnicodeString LastLoginField;` |
| `EnabledField: string` | `string` | `__property UnicodeString EnabledField;` |
| `RequiredRole: string` | `string` | `__property UnicodeString RequiredRole;` |
| `AccessDeniedText: string` | `string` | `__property UnicodeString AccessDeniedText;` |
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
| `OnUserAction: TsgcHTMLUserActionEvent` | [TsgcHTMLUserActionEvent](../types/TsgcHTMLUserActionEvent.md) | `__property TsgcHTMLUserActionEvent OnUserAction;` |
| `OnDataChanged: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnDataChanged;` |
| `OnBeforeRefresh: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnBeforeRefresh;` |
| `OnAfterRefresh: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnAfterRefresh;` |
| `OnClick: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnClick;` |
| `OnDblClick: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnDblClick;` |

## Methods

Delphi

```pascal
procedure Clear;
function AddUser(const aId, aUserName, aEmail: string): TsgcHTMLUser;
procedure LoadFromDataSet(aDataSet: TDataSet; const aIdField, aUserNameField, aEmailField: string; const aRolesField: string = ''; const aStatusField: string = '');
procedure ProcessUserAction(const aAction, aUserId: string);
function DispatchComponentEvent(const aEvent: string; const aParams: TStrings; var aResponse: string): Boolean;
function ServesComponentFiles: Boolean;
function MaxComponentEventBody: Int64;
function DispatchComponentFile(const aParams: TStrings; var aStatus: Integer; var aContentType: string; const aHeaders: TStrings; var aStream: TStream): Boolean;
```

C++Builder

```cpp
void __fastcall Clear();
TsgcHTMLUser * __fastcall AddUser(const UnicodeString aId, const UnicodeString aUserName, const UnicodeString aEmail);
void __fastcall LoadFromDataSet(TDataSet * aDataSet, const UnicodeString aIdField, const UnicodeString aUserNameField, const UnicodeString aEmailField, const UnicodeString aRolesField = '', const UnicodeString aStatusField = '');
void __fastcall ProcessUserAction(const UnicodeString aAction, const UnicodeString aUserId);
bool __fastcall DispatchComponentEvent(const UnicodeString aEvent, TStrings * const aParams, UnicodeString &aResponse);
bool __fastcall ServesComponentFiles();
long long __fastcall MaxComponentEventBody();
bool __fastcall DispatchComponentFile(TStrings * const aParams, int &aStatus, UnicodeString &aContentType, TStrings * const aHeaders, TStream * &aStream);
```

