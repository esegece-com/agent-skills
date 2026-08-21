# TsgcHTMLComponent_JobProgress

unit: sgcHTML_Component_JobProgress
Edition: All-Access

Add `sgcHTML_Component_JobProgress` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Properties

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `Jobs: TsgcHTMLJobItems` | [TsgcHTMLJobItems](../types/TsgcHTMLJobItems.md) | `__property TsgcHTMLJobItems * Jobs;` |
| `JobsID: string` | `string` | `__property UnicodeString JobsID;` |
| `ShowCompleted: Boolean` | `Boolean` | `__property bool ShowCompleted;` |
| `AutoRemoveCompleted: Boolean` | `Boolean` | `__property bool AutoRemoveCompleted;` |
| `Title: string` | `string` | `__property UnicodeString Title;` |
| `EmptyText: string` | `string` | `__property UnicodeString EmptyText;` |
| `ShowCancelButton: Boolean` | `Boolean` | `__property bool ShowCancelButton;` |
| `CancelCaption: string` | `string` | `__property UnicodeString CancelCaption;` |
| `CancelAction: string` | `string` | `__property UnicodeString CancelAction;` |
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
function AddJob(const aId, aName: string; const aDescription: string = '') : TsgcHTMLJobItem;
procedure UpdateJob(const aId: string; aPercent: Integer; aStatus: TsgcHTMLJobStatus; const aStatusText: string = '');
procedure RemoveJob(const aId: string);
function GetJobFragmentHTML(const aId: string): string;
function GetJobAppendFragmentHTML(const aId: string): string;
function GetEmptyFragmentHTML: string;
```

C++Builder

```cpp
TsgcHTMLJobItem * __fastcall AddJob(const UnicodeString aId, const UnicodeString aName, const UnicodeString aDescription = '');
void __fastcall UpdateJob(const UnicodeString aId, int aPercent, TsgcHTMLJobStatus * aStatus, const UnicodeString aStatusText = '');
void __fastcall RemoveJob(const UnicodeString aId);
UnicodeString __fastcall GetJobFragmentHTML(const UnicodeString aId);
UnicodeString __fastcall GetJobAppendFragmentHTML(const UnicodeString aId);
UnicodeString __fastcall GetEmptyFragmentHTML();
```

