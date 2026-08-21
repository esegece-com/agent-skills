# TsgcHTMLComponent_ActivityFeed

unit: sgcHTML_Component_ActivityFeed
Edition: All-Access

Add `sgcHTML_Component_ActivityFeed` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Properties

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `Items: TsgcHTMLActivityItems` | [TsgcHTMLActivityItems](../types/TsgcHTMLActivityItems.md) | `__property TsgcHTMLActivityItems * Items;` |
| `FeedID: string` | `string` | `__property UnicodeString FeedID;` |
| `MaxItems: Integer` | `Integer` | `__property int MaxItems;` |
| `ShowRelativeTime: Boolean` | `Boolean` | `__property bool ShowRelativeTime;` |
| `Compact: Boolean` | `Boolean` | `__property bool Compact;` |
| `Title: string` | `string` | `__property UnicodeString Title;` |
| `EmptyText: string` | `string` | `__property UnicodeString EmptyText;` |
| `TimeFormat: string` | `string` | `__property UnicodeString TimeFormat;` |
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
function AddActivity(const aActor, aAction, aTarget: string; aColor: TsgcHTMLColor = hcPrimary; const aIcon: string = ''; const aActorAvatarURL: string = ''): TsgcHTMLActivityItem;
function GetItemFragmentHTML(aIndex: Integer): string;
function GetLastItemFragmentHTML: string;
function GetEmptyFragmentHTML: string;
```

C++Builder

```cpp
TsgcHTMLActivityItem * __fastcall AddActivity(const UnicodeString aActor, const UnicodeString aAction, const UnicodeString aTarget, TsgcHTMLColor * aColor = hcPrimary, const UnicodeString aIcon = '', const UnicodeString aActorAvatarURL = '');
UnicodeString __fastcall GetItemFragmentHTML(int aIndex);
UnicodeString __fastcall GetLastItemFragmentHTML();
UnicodeString __fastcall GetEmptyFragmentHTML();
```

