# TsgcHTMLComponent_RolesPermissions

unit: sgcHTML_Component_RolesPermissions
Edition: All-Access

Add `sgcHTML_Component_RolesPermissions` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Properties

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `Roles: TsgcHTMLRoles` | [TsgcHTMLRoles](../types/TsgcHTMLRoles.md) | `__property TsgcHTMLRoles * Roles;` |
| `Permissions: TsgcHTMLPermissions` | [TsgcHTMLPermissions](../types/TsgcHTMLPermissions.md) | `__property TsgcHTMLPermissions * Permissions;` |
| `MatrixID: string` | `string` | `__property UnicodeString MatrixID;` |
| `ReadOnly: Boolean` | `Boolean` | `__property bool ReadOnly;` |
| `ShowDescriptions: Boolean` | `Boolean` | `__property bool ShowDescriptions;` |
| `ShowCategories: Boolean` | `Boolean` | `__property bool ShowCategories;` |
| `Striped: Boolean` | `Boolean` | `__property bool Striped;` |
| `Bordered: Boolean` | `Boolean` | `__property bool Bordered;` |
| `Compact: Boolean` | `Boolean` | `__property bool Compact;` |
| `StickyHeader: Boolean` | `Boolean` | `__property bool StickyHeader;` |
| `EmptyText: string` | `string` | `__property UnicodeString EmptyText;` |
| `PermissionCaption: string` | `string` | `__property UnicodeString PermissionCaption;` |
| `MaxHeight: string` | `string` | `__property UnicodeString MaxHeight;` |
| `FieldName: string` | `string` | `__property UnicodeString FieldName;` |
| `GrantRoleField: string` | `string` | `__property UnicodeString GrantRoleField;` |
| `GrantPermissionField: string` | `string` | `__property UnicodeString GrantPermissionField;` |
| `GrantGrantedField: string` | `string` | `__property UnicodeString GrantGrantedField;` |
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
| `OnGrantChanged: TsgcHTMLGrantChangedEvent` | [TsgcHTMLGrantChangedEvent](../types/TsgcHTMLGrantChangedEvent.md) | `__property TsgcHTMLGrantChangedEvent OnGrantChanged;` |
| `OnDataChanged: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnDataChanged;` |
| `OnBeforeRefresh: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnBeforeRefresh;` |
| `OnAfterRefresh: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnAfterRefresh;` |
| `OnClick: string` | `string` | `__property UnicodeString OnClick;` |
| `OnDblClick` |  | `__property OnDblClick;` |

## Methods

Delphi

```pascal
procedure Clear;
procedure ClearGrants;
function AddRole(const aId, aName: string): TsgcHTMLRole;
function AddPermission(const aId, aName: string; const aCategory: string = ''): TsgcHTMLPermission;
procedure SetGrant(const aRoleId, aPermissionId: string; aGranted: Boolean);
function GetGrant(const aRoleId, aPermissionId: string): Boolean;
procedure LoadRolesFromDataSet(aDataSet: TDataSet; const aIdField, aNameField: string; const aDescriptionField: string = '');
procedure LoadPermissionsFromDataSet(aDataSet: TDataSet; const aIdField, aNameField: string; const aDescriptionField: string = ''; const aCategoryField: string = '');
procedure LoadGrantsFromDataSet(aDataSet: TDataSet; const aRoleIdField, aPermissionIdField: string; const aGrantedField: string = '');
procedure ProcessGrantChanged(const aRoleId, aPermissionId: string; aGranted: Boolean);
```

C++Builder

```cpp
void __fastcall Clear();
void __fastcall ClearGrants();
TsgcHTMLRole * __fastcall AddRole(const UnicodeString aId, const UnicodeString aName);
TsgcHTMLPermission * __fastcall AddPermission(const UnicodeString aId, const UnicodeString aName, const UnicodeString aCategory = '');
void __fastcall SetGrant(const UnicodeString aRoleId, const UnicodeString aPermissionId, bool aGranted);
bool __fastcall GetGrant(const UnicodeString aRoleId, const UnicodeString aPermissionId);
void __fastcall LoadRolesFromDataSet(TDataSet * aDataSet, const UnicodeString aIdField, const UnicodeString aNameField, const UnicodeString aDescriptionField = '');
void __fastcall LoadPermissionsFromDataSet(TDataSet * aDataSet, const UnicodeString aIdField, const UnicodeString aNameField, const UnicodeString aDescriptionField = '', const UnicodeString aCategoryField = '');
void __fastcall LoadGrantsFromDataSet(TDataSet * aDataSet, const UnicodeString aRoleIdField, const UnicodeString aPermissionIdField, const UnicodeString aGrantedField = '');
void __fastcall ProcessGrantChanged(const UnicodeString aRoleId, const UnicodeString aPermissionId, bool aGranted);
```

