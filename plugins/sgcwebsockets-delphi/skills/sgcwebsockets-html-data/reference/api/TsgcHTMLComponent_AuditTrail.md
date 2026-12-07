# TsgcHTMLComponent_AuditTrail

unit: sgcHTML_Component_ActivityFeed
Edition: All-Access

Add `sgcHTML_Component_ActivityFeed` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Properties

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `Entries: TsgcHTMLAuditEntries` | [TsgcHTMLAuditEntries](../types/TsgcHTMLAuditEntries.md) | `__property TsgcHTMLAuditEntries * Entries;` |
| `AuditID: string` | `string` | `__property UnicodeString AuditID;` |
| `ShowFilter: Boolean` | `Boolean` | `__property bool ShowFilter;` |
| `ShowExport: Boolean` | `Boolean` | `__property bool ShowExport;` |
| `ExportURL: string` | `string` | `__property UnicodeString ExportURL;` |
| `ExportCaption: string` | `string` | `__property UnicodeString ExportCaption;` |
| `FilterPlaceholder: string` | `string` | `__property UnicodeString FilterPlaceholder;` |
| `PageSize: Integer` | `Integer` | `__property int PageSize;` |
| `Striped: Boolean` | `Boolean` | `__property bool Striped;` |
| `Bordered: Boolean` | `Boolean` | `__property bool Bordered;` |
| `Title: string` | `string` | `__property UnicodeString Title;` |
| `EmptyText: string` | `string` | `__property UnicodeString EmptyText;` |
| `TimeFormat: string` | `string` | `__property UnicodeString TimeFormat;` |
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
function AddEntry(const aUser, aAction, aResource, aIPAddress, aResult: string; const aDetails: string = ''): TsgcHTMLAuditEntry;
procedure LoadFromDataSet(aDataSet: TDataSet; const aTimestampField: string = 'Timestamp'; const aUserField: string = 'User'; const aActionField: string = 'Action'; const aResourceField: string = 'Resource'; const aIPField: string = 'IPAddress'; const aResultField: string = 'Result'; const aDetailsField: string = 'Details');
function DispatchComponentEvent(const aEvent: string; const aParams: TStrings; var aResponse: string): Boolean;
function ServesComponentFiles: Boolean;
function MaxComponentEventBody: Int64;
function DispatchComponentFile(const aParams: TStrings; var aStatus: Integer; var aContentType: string; const aHeaders: TStrings; var aStream: TStream): Boolean;
```

C++Builder

```cpp
TsgcHTMLAuditEntry * __fastcall AddEntry(const UnicodeString aUser, const UnicodeString aAction, const UnicodeString aResource, const UnicodeString aIPAddress, const UnicodeString aResult, const UnicodeString aDetails = '');
void __fastcall LoadFromDataSet(TDataSet * aDataSet, const UnicodeString aTimestampField = 'Timestamp', const UnicodeString aUserField = 'User', const UnicodeString aActionField = 'Action', const UnicodeString aResourceField = 'Resource', const UnicodeString aIPField = 'IPAddress', const UnicodeString aResultField = 'Result', const UnicodeString aDetailsField = 'Details');
bool __fastcall DispatchComponentEvent(const UnicodeString aEvent, TStrings * const aParams, UnicodeString &aResponse);
bool __fastcall ServesComponentFiles();
long long __fastcall MaxComponentEventBody();
bool __fastcall DispatchComponentFile(TStrings * const aParams, int &aStatus, UnicodeString &aContentType, TStrings * const aHeaders, TStream * &aStream);
```

