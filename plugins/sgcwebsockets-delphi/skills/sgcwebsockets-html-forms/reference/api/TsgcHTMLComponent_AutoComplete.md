# TsgcHTMLComponent_AutoComplete

unit: sgcHTML_Component_AutoComplete
Edition: All-Access

Add `sgcHTML_Component_AutoComplete` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Properties

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `Results: TStringList (read-only)` | `TStringList` | `__property TStringList * Results /* read-only */;` |
| `LastQuery: string (read-only)` | `string` | `__property UnicodeString LastQuery /* read-only */;` |
| `ElementName: string` | `string` | `__property UnicodeString ElementName;` |
| `Label_: string` | `string` | `__property UnicodeString Label_;` |
| `Placeholder: string` | `string` | `__property UnicodeString Placeholder;` |
| `Value: string` | `string` | `__property UnicodeString Value;` |
| `Items: TStringList` | `TStringList` | `__property TStringList * Items;` |
| `AutoCompleteID: string` | `string` | `__property UnicodeString AutoCompleteID;` |
| `MinLength: Integer` | `Integer` | `__property int MinLength;` |
| `Mode: TsgcHTMLAutoCompleteMode` | [TsgcHTMLAutoCompleteMode](../types/TsgcHTMLAutoCompleteMode.md) | `__property TsgcHTMLAutoCompleteMode Mode;` |
| `DebounceMs: Integer` | `Integer` | `__property int DebounceMs;` |
| `NoResultsText: string` | `string` | `__property UnicodeString NoResultsText;` |
| `LoadingText: string` | `string` | `__property UnicodeString LoadingText;` |
| `MaxResults: Integer` | `Integer` | `__property int MaxResults;` |
| `HighlightMatch: Boolean` | `Boolean` | `__property bool HighlightMatch;` |
| `SearchURL: string` | `string` | `__property UnicodeString SearchURL;` |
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
| `OnSearch: TsgcHTMLAutoCompleteSearchEvent` | [TsgcHTMLAutoCompleteSearchEvent](../types/TsgcHTMLAutoCompleteSearchEvent.md) | `__property TsgcHTMLAutoCompleteSearchEvent OnSearch;` |
| `OnDataChanged: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnDataChanged;` |
| `OnBeforeRefresh: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnBeforeRefresh;` |
| `OnAfterRefresh: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnAfterRefresh;` |
| `OnClick: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnClick;` |
| `OnDblClick: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnDblClick;` |

## Methods

Delphi

```pascal
procedure LoadFromDataSet(aDataSet: TDataSet; const aItemField: string);
procedure ProcessSearch(const aQuery: string);
function GetResultsHTML: string;
function GetResultsFragmentHTML: string;
function DispatchComponentEvent(const aEvent: string; const aParams: TStrings; var aResponse: string): Boolean;
function ServesComponentFiles: Boolean;
function MaxComponentEventBody: Int64;
function DispatchComponentFile(const aParams: TStrings; var aStatus: Integer; var aContentType: string; const aHeaders: TStrings; var aStream: TStream): Boolean;
```

C++Builder

```cpp
void __fastcall LoadFromDataSet(TDataSet * aDataSet, const UnicodeString aItemField);
void __fastcall ProcessSearch(const UnicodeString aQuery);
UnicodeString __fastcall GetResultsHTML();
UnicodeString __fastcall GetResultsFragmentHTML();
bool __fastcall DispatchComponentEvent(const UnicodeString aEvent, TStrings * const aParams, UnicodeString &aResponse);
bool __fastcall ServesComponentFiles();
long long __fastcall MaxComponentEventBody();
bool __fastcall DispatchComponentFile(TStrings * const aParams, int &aStatus, UnicodeString &aContentType, TStrings * const aHeaders, TStream * &aStream);
```

