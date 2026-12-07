# TsgcHTMLComponent_Select

unit: sgcHTML_Component_Select
Edition: All-Access

Add `sgcHTML_Component_Select` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Properties

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `Options: TsgcHTMLSelectOptions` | [TsgcHTMLSelectOptions](../types/TsgcHTMLSelectOptions.md) | `__property TsgcHTMLSelectOptions * Options;` |
| `ElementName: string` | `string` | `__property UnicodeString ElementName;` |
| `Label_: string` | `string` | `__property UnicodeString Label_;` |
| `Placeholder: string` | `string` | `__property UnicodeString Placeholder;` |
| `Multiple: Boolean` | `Boolean` | `__property bool Multiple;` |
| `Size: TsgcHTMLSelectSize` | [TsgcHTMLSelectSize](../types/TsgcHTMLSelectSize.md) | `__property TsgcHTMLSelectSize Size;` |
| `SelectID: string` | `string` | `__property UnicodeString SelectID;` |
| `Required: Boolean` | `Boolean` | `__property bool Required;` |
| `Disabled: Boolean` | `Boolean` | `__property bool Disabled;` |
| `VisibleItems: Integer` | `Integer` | `__property int VisibleItems;` |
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
| `OnChange: TsgcHTMLSelectChangeEvent` | [TsgcHTMLSelectChangeEvent](../types/TsgcHTMLSelectChangeEvent.md) | `__property TsgcHTMLSelectChangeEvent OnChange;` |
| `OnDataChanged: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnDataChanged;` |
| `OnBeforeRefresh: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnBeforeRefresh;` |
| `OnAfterRefresh: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnAfterRefresh;` |
| `OnClick: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnClick;` |
| `OnDblClick: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnDblClick;` |

## Methods

Delphi

```pascal
procedure AddOption(const aValue, aText: string; aSelected: Boolean = False);
procedure AddOptionGroup(const aGroup, aValue, aText: string);
procedure LoadFromDataSet(aDataSet: TDataSet; const aValueField, aTextField: string; const aGroupField: string = '');
function ProcessChange(const aValues: TStrings): string;
function DispatchComponentEvent(const aEvent: string; const aParams: TStrings; var aResponse: string): Boolean;
function ServesComponentFiles: Boolean;
function MaxComponentEventBody: Int64;
function DispatchComponentFile(const aParams: TStrings; var aStatus: Integer; var aContentType: string; const aHeaders: TStrings; var aStream: TStream): Boolean;
```

C++Builder

```cpp
void __fastcall AddOption(const UnicodeString aValue, const UnicodeString aText, bool aSelected = False);
void __fastcall AddOptionGroup(const UnicodeString aGroup, const UnicodeString aValue, const UnicodeString aText);
void __fastcall LoadFromDataSet(TDataSet * aDataSet, const UnicodeString aValueField, const UnicodeString aTextField, const UnicodeString aGroupField = '');
UnicodeString __fastcall ProcessChange(TStrings * const aValues);
bool __fastcall DispatchComponentEvent(const UnicodeString aEvent, TStrings * const aParams, UnicodeString &aResponse);
bool __fastcall ServesComponentFiles();
long long __fastcall MaxComponentEventBody();
bool __fastcall DispatchComponentFile(TStrings * const aParams, int &aStatus, UnicodeString &aContentType, TStrings * const aHeaders, TStream * &aStream);
```

