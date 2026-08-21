# TsgcHTMLComponent_LogViewer

unit: sgcHTML_Component_LogViewer
Edition: All-Access

Add `sgcHTML_Component_LogViewer` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Properties

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `Lines: TsgcHTMLLogLines` | [TsgcHTMLLogLines](../types/TsgcHTMLLogLines.md) | `__property TsgcHTMLLogLines * Lines;` |
| `LogID: string` | `string` | `__property UnicodeString LogID;` |
| `MaxLines: Integer` | `Integer` | `__property int MaxLines;` |
| `AutoScroll: Boolean` | `Boolean` | `__property bool AutoScroll;` |
| `ShowAutoScrollToggle: Boolean` | `Boolean` | `__property bool ShowAutoScrollToggle;` |
| `ShowTimestamps: Boolean` | `Boolean` | `__property bool ShowTimestamps;` |
| `ShowLevelFilter: Boolean` | `Boolean` | `__property bool ShowLevelFilter;` |
| `ShowSearch: Boolean` | `Boolean` | `__property bool ShowSearch;` |
| `CSSHeight: string` | `string` | `__property UnicodeString CSSHeight;` |
| `WrapLines: Boolean` | `Boolean` | `__property bool WrapLines;` |
| `Theme: TsgcHTMLLogTheme` | [TsgcHTMLLogTheme](../types/TsgcHTMLLogTheme.md) | `__property TsgcHTMLLogTheme * Theme;` |
| `Title: string` | `string` | `__property UnicodeString Title;` |
| `EmptyText: string` | `string` | `__property UnicodeString EmptyText;` |
| `SearchPlaceholder: string` | `string` | `__property UnicodeString SearchPlaceholder;` |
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
procedure AddLine(aLevel: TsgcHTMLLogLevel; const aText: string; const aSource: string = '');
procedure Clear;
function GetLineFragmentHTML(aIndex: Integer): string;
function GetLastLineFragmentHTML: string;
function GetEmptyFragmentHTML: string;
```

C++Builder

```cpp
void __fastcall AddLine(TsgcHTMLLogLevel * aLevel, const UnicodeString aText, const UnicodeString aSource = '');
void __fastcall Clear();
UnicodeString __fastcall GetLineFragmentHTML(int aIndex);
UnicodeString __fastcall GetLastLineFragmentHTML();
UnicodeString __fastcall GetEmptyFragmentHTML();
```

